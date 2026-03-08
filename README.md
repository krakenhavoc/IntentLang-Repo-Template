# IntentLang Project Template

A starter template for projects using [IntentLang](https://github.com/krakenhavoc/IntentLang) — a declarative specification language where humans define *what* and *what constraints*, and AI agents handle *how*.

## What You Get

- **Editor support** — Syntax highlighting, snippets, and LSP integration for VS Code and Cursor
- **AI context** — Pre-configured prompts for Claude, Cursor, and GitHub Copilot so your AI assistant understands IntentLang syntax
- **Example specs** — Real-world examples (fund transfers, shopping cart) to learn from
- **Starter file** — `specs/my_app.intent` ready for your first spec
- **Dev container** — One-click setup that installs the IntentLang CLI automatically

## Quick Start

### 1. Install the IntentLang CLI

**From crates.io (requires Rust):**
```sh
cargo install intent-cli
```

**From source:**
```sh
git clone https://github.com/krakenhavoc/IntentLang.git
cd IntentLang
cargo install --path crates/intent-cli
```

**Via Docker:**
```sh
docker pull ghcr.io/krakenhavoc/intentlang:latest
docker run --rm -v $(pwd):/work -w /work ghcr.io/krakenhavoc/intentlang intent check specs/my_app.intent
```

### 2. Install Editor Support

#### VS Code / Cursor

The extension is bundled in `editors/vscode/`. To install it:

```sh
cd editors/vscode
npm install
npm run compile
```

Then in VS Code: `Ctrl+Shift+P` > "Developer: Install Extension from Location..." > select the `editors/vscode` directory.

**Or package as a .vsix:**
```sh
cd editors/vscode
npm install
npx vsce package
code --install-extension intentlang-0.1.0.vsix
```

This gives you:
- Syntax highlighting for `.intent` files
- 15 code snippets (type `module`, `entity`, `action`, etc.)
- LSP diagnostics (requires `intent-lsp` binary in PATH)

### 3. Write Your First Spec

Edit `specs/my_app.intent`:

```intent
module MyApp

--- A simple task management system.

entity Task {
  id: UUID
  title: String
  assignee: String?
  status: Open | InProgress | Done
  priority: Int
}

action AssignTask {
  task: Task
  assignee: String

  requires {
    task.status != Done
  }

  ensures {
    task.assignee == assignee
    task.status == InProgress
  }
}

invariant PriorityPositive {
  forall t: Task => t.priority > 0
}
```

### 4. Validate and Use

```sh
# Check for errors
intent check specs/my_app.intent

# Render as Markdown
intent render specs/my_app.intent

# Generate typed code skeletons
intent codegen specs/my_app.intent --lang typescript

# AI-powered full implementation (requires AI_API_KEY)
intent implement specs/my_app.intent --lang typescript

# Generate a spec from plain English
intent generate "A blog system with posts, comments, and moderation"

# Run as a live HTTP server
intent serve specs/my_app.intent
```

## Project Structure

```
.
├── specs/                  ← Your spec files
│   └── my_app.intent       ← Starter file
├── examples/               ← Reference examples
│   ├── transfer.intent     ← Fund transfer system
│   └── shopping_cart.intent← E-commerce cart
├── editors/
│   └── vscode/             ← VS Code / Cursor extension
├── .cursor/rules/          ← Cursor AI rules for .intent files
├── .github/
│   └── copilot-instructions.md  ← GitHub Copilot context
├── .vscode/                ← VS Code workspace settings
├── .devcontainer/          ← Dev container config
├── CLAUDE.md               ← Claude AI context
└── README.md               ← This file
```

## AI Assistant Setup

This template includes context files for three AI assistants:

| Assistant | Config File | What It Does |
|-----------|------------|--------------|
| **Claude** (Claude Code, claude.ai) | `CLAUDE.md` | Full language reference, CLI commands, best practices |
| **Cursor** | `.cursor/rules/intentlang-syntax.mdc` | Auto-activates on `.intent` files with syntax guide |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Syntax reference and CLI commands |

All three files teach the AI the IntentLang syntax so it can help you write and debug specs.

## CLI Reference

| Command | Description |
|---------|-------------|
| `intent check <file>` | Validate spec (types, references, contracts) |
| `intent render <file>` | Render to Markdown |
| `intent render-html <file>` | Render to HTML |
| `intent compile <file>` | Lower to Agent IR |
| `intent verify <file>` | Verify IR structural integrity |
| `intent codegen <file> --lang <lang>` | Generate typed code skeletons |
| `intent implement <file> --lang <lang>` | AI-powered full implementation |
| `intent generate "<description>"` | Natural language to `.intent` |
| `intent serve <file>` | Run as HTTP server |
| `intent fmt <file>` | Format a spec file |
| `intent init <name>` | Scaffold a new spec |
| `intent openapi <file>` | Generate OpenAPI spec |

**Supported languages:** Rust, TypeScript, Python, Go, Java, C#, Swift

## Learn More

- [IntentLang Repository](https://github.com/krakenhavoc/IntentLang)
- [Language Specification](https://github.com/krakenhavoc/IntentLang/blob/main/docs/SPEC.md)
- [Documentation](https://krakenhavoc.github.io/IntentLang/)

## License

MIT
