# CLAUDE.md

Instructions for AI assistants working on Kestrel.

---

## Context

Kestrel = async networking runtime for Mojo, powered by Rust/Tokio.

**Read first:**
- `docs_mojo.md` — Mojo language reference
- `docs/architecture.md` — Design decisions
- `TODO.md` — Roadmap

---

## Principles

1. **Mojo idioms** — Code should feel native, not like a Rust port
2. **FFI is hidden** — Users never see handles, pointers, or `external_call`
3. **Traits as contracts** — All public types implement traits
4. **Migration-ready** — Easy to add `async/await` later

---

## Style

- `fn` over `def`
- Explicit ownership: `owned`, `mut`, `read`
- Return `Result[T, E]`, no exceptions
- PascalCase types, snake_case functions
- Private fields/functions: `_prefix`

---

## Structure

```
mojo/kestrel/
├── net/          # TcpStream, UdpSocket, etc
├── async/        # Runtime, Task, Channel
└── _internal/    # FFI, handles (private)
```

---

## Rules

- **Do** check `docs_mojo.md` for syntax questions
- **Do** follow patterns in existing code
- **Do** wrap FFI in clean Mojo types
- **Don't** expose raw pointers or handles
- **Don't** use `def` when `fn` works
- **Don't** add features not in TODO.md

---

## Commands

```bash
cd rust && cargo build --release
mojo test tests/
mojo run examples/echo_server.mojo
```