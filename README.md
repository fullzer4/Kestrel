Kestrel is a pragmatic, high-performance networking/runtime layer for **Mojo** built on a **Rust** core (Tokio/mio) with a thin, ergonomic Mojo API.

**Goal:** give Mojo developers a production-grade foundation for **TCP/UDP, timers, tasks, channels, cancellation**, and **HTTP/WS/gRPC** — today — while staying ready to adopt Mojo’s official async model when it lands.

> Fast now. Compatible later.

---

## Why Kestrel?

Mojo is moving fast, but the ecosystem still lacks a mature, batteries-included async/networking runtime. Kestrel fills that gap by:
- using a proven Rust async core for correctness and performance,
- exposing a stable C-ABI for safe integration,
- keeping the Mojo surface area clean and migration-friendly.

---

## Key features

### Runtime & tasks
- `Runtime`: multi-threaded scheduler
- `spawn(fn) -> TaskHandle`
- `join()`, `detach()`
- cooperative cancellation (`CancelToken`)
- `timeout()`, `sleep()`

### Networking
- `TcpStream`, `TcpListener`
- `UdpSocket`
- DNS resolve helper

### Sync primitives
- bounded/unbounded channels
- async mutex / semaphore (if needed)

### Protocols
- HTTP client/server
- WebSockets
- gRPC

---

## Design goals

- **Linux-first**, but architecture should allow portability later.
- **FFI boundary is boring:** opaque handles + explicit lifetimes + no fancy ABI tricks.
- **Mojo API stays thin:** mirror concepts, not necessarily Tokio’s exact types.
- **Migration-ready:** when Mojo gets first-class async, Kestrel can map operations to `await` without rewriting the backend.

---

## Architecture (high level)

Mojo (public API)
  ↕ C-ABI (stable, small surface)
Rust core (Tokio/mio)
  - reactor (epoll / io_uring later)
  - scheduler (work-stealing)
  - timers, DNS, I/O drivers

---

## Status

🚧 **Early development / pre-alpha**  
Expect breaking changes until v0.1.

---

### “Mojo async integration” milestone
When Mojo ships its official async model:
- [ ] keep Rust backend
- [ ] replace callback façade with `async/await`-friendly Mojo API
- [ ] compatibility layer for older code (best-effort)
