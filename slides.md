---
# try also 'default' to start simple
theme: dracula
title: API First Development
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 35min
---

# API First Development

### `Apis` as the `First class Citizen`

---

# What?

The product itself starts by deciding what the `API` should look like.

`API`s here is defined using a standard like `OpenApi Spec`.

---

# Why?

- Improve documentation
- Parallel development
- Generate clients, server implementation and even mock servers

---

# Implementation

### The Flow

```mermaid
---
config:
  look: handDrawn
---
flowchart LR
    A["Backend"] -- Generate --> B("OpenAPI Spec")
    B --> D["TS ky client"] & E["Tanstack query Options"] & n2["Zod Schemas"]

    n2@{ shape: rect}
```

> Example of konnectcraft crm

---

# Expectations

- Decide on a API contract
- Generate Server boilerplates 🌟
- Generate Tests for api responses
- Generate Mock apis
- Generate Client sdk/api handlers 🌟
- Generate API response validators 🌟
