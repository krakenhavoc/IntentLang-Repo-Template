# IntentLang — Copilot Instructions

This project uses **IntentLang** (`.intent` files), a declarative specification language for defining system behavior through contracts. Humans write *what* and *what constraints*; agents handle *how*.

## Language Overview

IntentLang files define:
- **Entities** — domain objects with typed fields
- **Actions** — operations with preconditions (`requires`) and postconditions (`ensures`)
- **Invariants** — system-wide constraints that must always hold
- **Edge cases** — boundary condition handlers

## Quick Syntax Reference

```intent
module ModuleName

--- Documentation block (triple-dash)

use OtherModule            // full import
use OtherModule.Item       // selective import

entity EntityName {
  field: Type              // UUID, String, Int, Decimal(precision: N), Bool, DateTime
  optional_field: Type?    // optional
  status: A | B | C        // union type
  items: List<Item>        // collection: List<T>, Set<T>, Map<K,V>
}

action ActionName {
  param: Type

  requires {
    // preconditions — boolean expressions
    param.field > 0
  }

  ensures {
    // postconditions — use old() for pre-state
    param.field == old(param.field) + 1
  }

  properties {
    key: value             // metadata
  }
}

invariant Name {
  forall x: Entity => x.field >= 0
}

edge_cases {
  when condition => handler(args)
}
```

## Key Rules

- Every file starts with `module Name` (PascalCase)
- `old(expr)` is only valid in `ensures` blocks, never in `requires`
- Block order within actions: parameters, requires, ensures, properties
- Union variants (`A | B | C`) are labels, not type references
- `forall`/`exists` quantifiers must use entity or action types, not primitives
- Comments use `//`
- Documentation blocks use `---`

## CLI Commands

```sh
intent check <file>        # validate spec
intent render <file>       # render to Markdown
intent compile <file>      # lower to Agent IR
intent codegen <file> --lang <rust|typescript|python|go|java|csharp|swift>
intent implement <file> --lang <lang>   # AI-powered full implementation
intent generate "description"           # natural language to .intent
intent serve <file>        # run as HTTP server
```
