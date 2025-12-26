# Rust Engine

> The invisible async powerhouse behind mojo-async.

## Overview

This crate provides the async I/O engine for mojo-async. It wraps [Tokio](https://tokio.rs/) and exposes a C-compatible FFI that Mojo can consume.

**Users of mojo-async should never interact with this crate directly.** It's an implementation detail.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Mojo (caller)                    │
└─────────────────────┬───────────────────────────────┘
                      │ FFI calls
                      ▼
┌─────────────────────────────────────────────────────┐
│                  exports/ (C ABI)                   │
│   runtime_ffi.rs │ tcp_ffi.rs │ udp_ffi.rs │ ...   │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────┐
│                     core/                           │
│      HandleRegistry │ FFIResult │ FFISlice          │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────┐
│               Domain Modules                        │
│   executor/    │    net/    │    (future: tls/)    │
│   - runtime    │    - tcp   │                       │
│   - queue      │    - udp   │                       │
│   - waker      │    - dns   │                       │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│                     Tokio                           │
└─────────────────────────────────────────────────────┘
```

## Module Responsibilities

### `core/`

Foundation types shared across all modules.

- **`handle.rs`** - `HandleRegistry<T>` for managing opaque handles. Thread-safe, lock-free where possible.
- **`result.rs`** - `FFIResult<T>` for returning results across FFI boundary.
- **`slice.rs`** - `FFISlice` for passing buffers without copying.

### `executor/`

Tokio runtime management and event dispatching.

- **`runtime.rs`** - Singleton Tokio runtime. Lazy initialization, graceful shutdown.
- **`queue.rs`** - Lock-free event queue. Tokio pushes events, Mojo polls them.
- **`waker.rs`** - Notification system for waking blocked Mojo code.

### `net/`

Networking primitives.

- **`tcp.rs`** - TCP streams and listeners.
- **`udp.rs`** - UDP sockets.
- **`dns.rs`** - Async DNS resolution.

### `exports/`

C ABI exports. This is the only module Mojo "sees".

- **`types_ffi.rs`** - Shared type definitions (`#[repr(C)]` structs).
- **`runtime_ffi.rs`** - `runtime_init()`, `runtime_shutdown()`, `poll_events()`.
- **`tcp_ffi.rs`** - `tcp_connect()`, `tcp_read()`, `tcp_write()`, etc.

## FFI Conventions

### Handle Pattern

Resources are never passed directly. Instead:

1. Rust creates the resource and stores it in a `HandleRegistry`
2. Returns a `u64` handle ID to Mojo
3. Mojo passes handle ID back for operations
4. When done, Mojo calls a `*_close()` function
5. Rust removes from registry, drops the resource

```rust
// Creating a resource
#[no_mangle]
pub extern "C" fn tcp_connect(host: *const c_char, port: u16) -> u64 {
    let stream = /* ... create TcpStream ... */;
    TCP_REGISTRY.insert(stream)  // Returns handle ID
}

// Using a resource
#[no_mangle]
pub extern "C" fn tcp_read(handle: u64, buf: *mut u8, len: usize) -> FFIResult<usize> {
    let stream = TCP_REGISTRY.get_mut(handle)?;
    /* ... read from stream ... */
}

// Releasing a resource
#[no_mangle]
pub extern "C" fn tcp_close(handle: u64) {
    TCP_REGISTRY.remove(handle);  // Drops TcpStream
}
```

### Error Handling

Never panic across FFI. Always return `FFIResult`:

```rust
#[repr(C)]
pub struct FFIResult<T> {
    pub ok: bool,
    pub value: T,
    pub error_code: i32,
    pub error_msg_ptr: *const u8,
    pub error_msg_len: usize,
}
```

### Blocking Behavior

FFI functions must **not block** for I/O. Use one of:

1. **Immediate** - Return result now (handle creation, simple queries)
2. **Polling** - Return `WouldBlock`, caller polls event queue later
3. **Block on runtime** - For simple cases, `runtime.block_on()` internally

## Building

```bash
# Debug build
cargo build

# Release build (optimized, for distribution)
cargo build --release

# Run tests
cargo test

# Check FFI exports
cargo build --release
nm -D target/release/libmojo_async.so | grep " T "
```

## Output

Produces `libmojo_async.so` (Linux) or `libmojo_async.dylib` (macOS).

This shared library must be:
1. In Mojo's library search path, OR
2. Loaded explicitly via `DLHandle` with absolute path

## Testing

```bash
# Unit tests
cargo test

# Integration tests (requires test infrastructure)
cargo test --test integration

# With logging
RUST_LOG=debug cargo test
```

## Dependencies

| Crate | Purpose |
|-------|---------|
| `tokio` | Async runtime |
| `crossbeam` | Lock-free data structures |
| `dashmap` | Concurrent HashMap for handles |
| `parking_lot` | Faster mutexes where needed |
| `tracing` | Logging/diagnostics |

## Safety

This code is inherently unsafe due to FFI. We minimize risk by:

- Validating all handle IDs before use
- Never returning raw pointers to internal data
- Using `catch_unwind` at FFI boundaries
- Extensive testing of edge cases

## Performance Considerations

- Handle lookup is O(1) via DashMap
- Event queue is lock-free (crossbeam SegQueue)
- Buffer operations avoid copies where possible
- Tokio's work-stealing scheduler handles load balancing

---

**Remember:** This is an implementation detail. The Mojo API is the public contract.