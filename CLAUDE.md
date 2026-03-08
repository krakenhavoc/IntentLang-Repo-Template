# CLAUDE.md — IntentLang Project

This project uses **IntentLang**, a declarative specification language for human-agent collaboration. Humans define *what* a system does and *what constraints* it must satisfy. AI agents handle the *how*.

## What Is IntentLang?

IntentLang is a four-layer system:

0. **Natural Language** — Describe what you want in plain English. `intent generate` translates it to a formal spec.
1. **Intent Layer** — Declarative `.intent` spec files defining entities, actions, contracts, and invariants.
2. **Agent IR** — Dense intermediate representation that agents generate and maintain.
3. **Audit Bridge** — Tooling that maps between layers so humans can review agent work at the spec level.

You primarily work in Layer 0 (natural language) and Layer 1 (`.intent` files).

## Project Structure

```
specs/              ← Your spec files go here
examples/           ← Reference examples
editors/vscode/     ← VSCode/Cursor extension (syntax, snippets, LSP)
```

## IntentLang Quick Reference

### File Structure

```intent
module ModuleName              // required, PascalCase, first line

--- Module documentation.
--- Multiple lines with triple-dash.

use OtherModule                // import whole module
use OtherModule.SpecificItem   // import specific item

// Then: entity, action, invariant, edge_cases (any order, any number)
```

### Entities — Domain Objects

```intent
entity Account {
  id: UUID
  balance: Decimal(precision: 2)
  status: Active | Frozen | Closed    // union type
  email: Email?                       // optional
  items: List<CartItem>               // collection
}
```

### Actions — Operations with Contracts

```intent
action Transfer {
  --- Documentation for the action.
  from: Account
  to: Account
  amount: Decimal(precision: 2)

  requires {                          // preconditions
    from.status == Active
    amount > 0
    from.balance >= amount
  }

  ensures {                           // postconditions
    from.balance == old(from.balance) - amount
    to.balance == old(to.balance) + amount
  }

  properties {                        // metadata
    idempotent: true
    atomic: true
  }
}
```

Block order: parameters, requires, ensures, properties.

### Invariants — System Constraints

```intent
invariant NoNegativeBalances {
  forall a: Account => a.balance >= 0
}
```

### Edge Cases

```intent
edge_cases {
  when amount > 10000.00 => require_approval(level: "manager")
  when from == to => reject("Cannot self-transfer")
}
```

### Types

| Category | Types |
|----------|-------|
| Primitives | `UUID`, `String`, `Int`, `Decimal(precision: N)`, `Bool`, `DateTime` |
| Domain | `Email`, `URL`, `CurrencyCode` |
| Collections | `List<T>`, `Set<T>`, `Map<K, V>` |
| Optional | `Type?` |
| Union | `A \| B \| C` (enum-like labels) |
| Entity ref | Any defined entity name |

### Operators

- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Logical: `&&`, `||`, `!`, `=>` (implies)
- Arithmetic: `+`, `-`
- Quantifiers: `forall x: Type => ...`, `exists x: Type => ...`
- Pre-state: `old(expr)` (only in `ensures`)

## CLI Commands

```sh
# Validate a spec
intent check <file>

# Render to Markdown or HTML
intent render <file>
intent render-html <file>

# Compile to Agent IR and verify
intent compile <file>
intent verify <file>

# Generate code
intent codegen <file> --lang <rust|typescript|python|go|java|csharp|swift>
intent implement <file> --lang <lang>    # AI-powered full implementation

# Natural language to spec (Layer 0)
intent generate "A user registration system with email verification"

# Run as HTTP server
intent serve <file>

# Format and scaffold
intent fmt <file>
intent init <name>
```

## Common Mistakes

- `old()` in `requires` — invalid, use only in `ensures`
- Quantifier over primitives — `forall x: String` is invalid, use entity/action types
- Wrong block order — must be: parameters, requires, ensures, properties
- Duplicate names — entities, actions, invariants must have unique names
- Missing `module` declaration — every file must start with `module Name`

## When Writing Specs

1. Start with entities — define your domain objects and their fields
2. Add actions — define operations with clear pre/postconditions
3. Add invariants — express system-wide rules that must always hold
4. Handle edge cases — think about boundary conditions
5. Validate with `intent check` — catch type errors, undefined references, contradictions
