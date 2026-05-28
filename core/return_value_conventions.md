# Return Value Conventions in Elixir/Phoenix

---
Phoenix Version: 1.7+
Complexity: Beginner
Prerequisites: Basic Elixir pattern matching
---

## Prerequisites & Related Recipes

### Related Recipes
- **Contexts**: [Phoenix Contexts](phoenix_contexts.md) - Where `{:ok}/{:error}` tuples appear most often
- **Error handling**: [Supervisor Tree](supervisor_tree.md) - Why "let it crash" is safe
- **Testing**: [Comprehensive Testing Guide](../testing/comprehensive_testing_guide.md) - Testing both tuple and direct-return functions

## Overview

Elixir has two distinct return styles and choosing the wrong one produces either noisy defensive code or silent bugs. The rule is simple: **use a tuple when the caller must handle failure; return the value directly when failure is a programmer error.**

---

## The Two Styles

### 1. Tagged tuples — `{:ok, value}` / `{:error, reason}`

Use when the operation can legitimately fail at runtime and the caller needs to branch on the result.

```elixir
# DB write — can fail on constraint violations
case Repo.insert(changeset) do
  {:ok, user} -> redirect(conn, to: ~p"/dashboard")
  {:error, changeset} -> render(conn, :new, changeset: changeset)
end

# External API — can fail on network/auth
case PaymentGateway.charge(token, amount) do
  {:ok, receipt} -> confirm_order(receipt)
  {:error, :card_declined} -> show_error("Card declined")
  {:error, :network_timeout} -> show_error("Try again")
end
```

Ecto follows this consistently:
- `Repo.insert/2`, `Repo.update/2`, `Repo.delete/2` → `{:ok, struct}` / `{:error, changeset}`
- `Repo.transaction/2` → `{:ok, result}` / `{:error, reason}`

### 2. Direct return — value or `nil`

Use when failure is impossible in correct code, or when "not found" is just information.

```elixir
# Lookup — not finding a record is not an error
user = Repo.get(User, id)   # returns %User{} or nil

# Deriving a value from a known struct
def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name

# Pure transformation
def full_name(%User{first_name: first, last_name: last}), do: "#{first} #{last}"
```

---

## Decision Table

| Situation | Return style | Reason |
|---|---|---|
| `Repo.insert` / `Repo.update` | `{:ok, struct}` / `{:error, changeset}` | Can fail on DB constraints |
| `Repo.get` / `Repo.get_by` | `struct` or `nil` | Not found is information, not failure |
| External API / HTTP call | `{:ok, result}` / `{:error, reason}` | Network can always fail |
| File I/O | `{:ok, content}` / `{:error, reason}` | File may not exist |
| Deriving value from a preloaded struct | value directly | Caller controls preloading |
| String formatting / pure transformation | value directly | Cannot fail |
| Parsing untrusted input | `{:ok, value}` / `{:error, reason}` | Input may be malformed |

---

## Let It Crash

When a function only fails due to a programming mistake — wrong struct type, missing preload, unexpected nil — **do not add a defensive fallback**. Let the function clause mismatch crash.

```elixir
# Good — crashes clearly if polity not preloaded
def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name

# Bad — hides the preload bug, propagates nil into the UI
def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name
def polity_name(%UserCommunity{}), do: nil
```

A `FunctionClauseError` crash points directly at the calling code that forgot to preload. A silent `nil` propagates through the UI, often surfacing as a confusing display bug far from the actual mistake.

This philosophy comes from Erlang/OTP: processes are cheap and supervisors restart them. A fast crash with a clear error message is more useful than defensive code that produces wrong results quietly.

---

## Common Anti-Patterns

### Wrapping always-ok functions in tuples

```elixir
# Bad — adds pattern matching noise for no reason
def full_name(user) do
  {:ok, "#{user.first_name} #{user.last_name}"}
end

# Good
def full_name(user), do: "#{user.first_name} #{user.last_name}"
```

### Using `{:error, nil}` for not-found

```elixir
# Bad — conflates "not found" with "operation failed"
def find_user(id) do
  case Repo.get(User, id) do
    nil -> {:error, :not_found}
    user -> {:ok, user}
  end
end

# Good — unless your API layer needs a uniform tuple interface
def find_user(id), do: Repo.get(User, id)
```

The tuple wrapper is justified at controller/LiveView boundaries where you want uniform error handling, but not inside contexts where callers can simply check for `nil`.

### Silent nil fallbacks for programmer errors

```elixir
# Bad — polity not preloaded is a bug, not a runtime condition
def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name
def polity_name(_), do: "Unknown"

# Good — crash, fix the preload
def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name
```

---

## Template Access and Struct Helpers

A related convention: **templates must not chain more than one dot-access deep**.

```heex
<%!-- Bad — couples component to two struct shapes, hides preload requirement --%>
<%= @community.polity.name %>

<%!-- Good — single access, derivation lives on the schema --%>
<%= UserCommunity.polity_name(@community) %>
```

Add a helper on the schema module for any value derived from an association:

```elixir
defmodule Middling.Geo.UserCommunity do
  # ...

  def polity_name(%UserCommunity{polity: %Polity{name: name}}), do: name
end
```

This keeps preload requirements explicit and component templates free of data-layer knowledge.

---

## Summary

- **`{:ok}/{:error}`** — the caller must handle two outcomes; failure is a runtime condition
- **Direct value** — derivation or lookup; failure means the calling code is wrong
- **`nil`** — "not found" is valid information, not an error
- **Let it crash** — programmer errors should produce loud failures, not silent fallbacks
