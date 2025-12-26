# Architecture

> Deep dive into how mojo-async works internally.

## High-Level Overview

mojo-async provides async I/O for Mojo by bridging to Tokio via FFI. The design prioritizes:

1. **Clean API** - Users see idiomatic Mojo code
2. **Swappable backend** - Can migrate to native async later
3. **Safety** - No memory leaks, no dangling pointers
4. **Performance** - Minimal overhead from FFI layer

```
┌─────────────────────────────────────────────────────────────┐
│                      User Code                              │
│                                                             │
│   var stream = TcpStream.connect("example.com", 80)         │
│   stream.write(data)                                        │
│   stream.read(buffer)                                       │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Public API Layer                         │
│                                                             │
│   Traits: Reader, Writer, Stream, Listener                  │
│   Types: TcpStream, TcpListener, UdpSocket                  │
│   (All are aliases to backend implementations)              │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend Layer                            │
│                                                             │
│   _backend/tokio/           │    _backend/native/           │
│   ┌─────────────────────┐   │    ┌─────────────────────┐   │
│   │ TcpStreamImpl       │   │    │ (future)            │   │
│   │ - Handle[TcpTag]    │   │    │                     │   │
│   │ - calls FFI funcs   │   │    │                     │   │
│   └─────────────────────┘   │    └─────────────────────┘   │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                      FFI Layer                              │
│                                                             │
│   DLHandle loads libmojo_async.so                           │
│   external_call invokes Rust functions                      │
│   Handles passed as u64 IDs                                 │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Rust Engine                              │
│                                                             │
│   HandleRegistry<TcpStream>  - stores actual sockets        │
│   EventQueue                 - notifications to Mojo        │
│   Tokio Runtime              - executes async operations    │
└─────────────────────────────────────────────────────────────┘
```

## Core Concepts

### 1. Handle-Based Resource Management

Resources (sockets, tasks, etc.) live in Rust. Mojo only holds opaque handle IDs.

**Why?**
- Mojo can't directly manage Rust objects
- Handles are just integers - trivial to pass via FFI
- Ownership is clear: Rust owns resources, Mojo owns handles

**How it works:**

```
                Mojo Side                    │           Rust Side
                                             │
┌─────────────────────────────────────┐      │   ┌─────────────────────────────────────┐
│                                     │      │   │                                     │
│   Handle[TcpTag]                    │      │   │   HandleRegistry<TcpStream>         │
│   ┌───────────┐                     │      │   │   ┌───────────────────────────────┐ │
│   │ id: 42    │ ───────────────────────────────▶  │ 42 → TcpStream { fd: 5, ... } │ │
│   │ drop_fn   │                     │      │   │   │ 43 → TcpStream { fd: 7, ... } │ │
│   └───────────┘                     │      │   │   │ 44 → TcpStream { fd: 9, ... } │ │
│                                     │      │   │   └───────────────────────────────┘ │
│   When Handle is dropped:           │      │   │                                     │
│   → calls drop_fn(42)               │      │   │   tcp_close(42):                    │
│   → Rust removes from registry      │      │   │   → registry.remove(42)             │
│   → TcpStream is dropped            │      │   │   → TcpStream dropped               │
│   → Socket is closed                │      │   │   → fd closed by OS                 │
│                                     │      │   │                                     │
└─────────────────────────────────────┘      │   └─────────────────────────────────────┘
```

### 2. Event-Driven I/O

I/O operations don't block. Instead:

1. Mojo initiates operation (e.g., `tcp_read`)
2. If data isn't ready, Rust returns `WouldBlock`
3. Tokio monitors the socket asynchronously
4. When ready, Tokio pushes event to queue
5. Mojo polls queue and retries operation

```
Timeline:

Mojo                           Event Queue                    Tokio
 │                                  │                           │
 │ tcp_read(handle, buf)            │                           │
 │ ─────────────────────────────────────────────────────────▶  │
 │                                  │                           │
 │ ◀─────────────────────────────── WouldBlock                 │
 │                                  │                           │
 │  (do other work)                 │                           │
 │                                  │           socket ready    │
 │                                  │ ◀─────────────────────────│
 │                                  │  Event{handle, ReadReady} │
 │                                  │                           │
 │ poll_events()                    │                           │
 │ ─────────────────────────▶      │                           │
 │                                  │                           │
 │ ◀─────────────────────────       │                           │
 │  [Event{handle, ReadReady}]      │                           │
 │                                  │                           │
 │ tcp_read(handle, buf)            │                           │
 │ ─────────────────────────────────────────────────────────▶  │
 │                                  │                           │
 │ ◀────────────────────────────── Ok(bytes_read)              │
 │                                  │                           │
```

### 3. The Backend Alias Pattern

All public types are aliases to backend implementations:

```mojo
# std/net/__init__.mojo

# This single line controls the entire backend
alias _Backend = _backend.tokio

# Public types are just aliases
alias TcpStream = _Backend.TcpStreamImpl
alias TcpListener = _Backend.TcpListenerImpl
alias UdpSocket = _Backend.UdpSocketImpl
```

To switch backends, change ONE line:

```mojo
alias _Backend = _backend.native  # Future
```

All user code continues working because:
- Type names unchanged
- Method signatures unchanged (same traits)
- Only internal implementation differs

### 4. Traits as Contracts

Traits define what operations exist. Backends must implement them.

```mojo
# std/io/traits.mojo

trait Reader:
    fn read(mut self, buf: Span[UInt8]) -> IOResult[Int]:
        ...

trait Writer:
    fn write(mut self, data: Span[UInt8]) -> IOResult[Int]:
        ...

# std/net/traits.mojo

trait Stream(Reader, Writer, Closer):
    fn local_addr(self) -> Addr:
        ...
    fn remote_addr(self) -> Addr:
        ...
```

Both backends implement these traits:

```mojo
# _backend/tokio/tcp_impl.mojo
struct TcpStreamImpl(Stream):
    fn read(...) -> IOResult[Int]:
        return _ffi_tcp_read(...)

# _backend/native/tcp_impl.mojo (future)
struct TcpStreamImpl(Stream):
    async fn read(...) -> IOResult[Int]:
        return await native_read(...)
```

## Data Flow Examples

### TCP Connect

```
User: TcpStream.connect("example.com", 80)

1. Mojo: Parse address, call _ffi_tcp_connect(host, port)
2. FFI:  Cross into Rust via external_call
3. Rust: 
   - Resolve hostname (async DNS)
   - Create TcpStream (async connect)
   - Store in HandleRegistry → get ID 42
   - Return 42 to Mojo
4. Mojo: Wrap ID in Handle[TcpTag], return TcpStreamImpl

Result: User has TcpStream backed by handle 42
```

### TCP Read

```
User: stream.read(buffer)

1. Mojo: Call _ffi_tcp_read(handle.id, buf.ptr, buf.len)
2. FFI:  Cross into Rust
3. Rust:
   - Look up handle 42 in registry → get TcpStream
   - Try to read from socket
   - If data available: copy to buffer, return byte count
   - If not ready: return WouldBlock error code
4. Mojo:
   - If got data: return Ok(n)
   - If WouldBlock: queue for retry or return to event loop
```

### Resource Cleanup

```
User: stream goes out of scope (or explicit close())

1. Mojo: Handle[TcpTag].__del__() called
2. Mojo: Calls _ffi_tcp_close(42)
3. FFI:  Cross into Rust
4. Rust:
   - registry.remove(42) → returns owned TcpStream
   - TcpStream dropped
   - Tokio closes underlying socket
5. Done: Resource fully cleaned up
```

## Memory Safety

### No Dangling Pointers

- Mojo never holds raw pointers to Rust memory
- Handles are validated on every use
- Invalid handles return errors, don't crash

### No Double-Free

- HandleRegistry removes entry atomically
- Second close() on same handle is a no-op (or error)
- Rust Drop trait handles cleanup exactly once

### No Leaks

- Every Handle has RAII semantics
- When Mojo value drops, cleanup FFI is called
- Rust registry entries removed, resources dropped

### Buffer Safety

- Buffers allocated on Mojo side
- Rust writes directly into Mojo-owned memory
- Mojo passes pointer + length, Rust respects bounds
- No allocations cross the FFI boundary

## Concurrency Model

### Current (Tokio Backend)

```
┌─────────────────────┐     ┌─────────────────────────────────┐
│     Mojo Thread     │     │        Tokio Runtime            │
│                     │     │  ┌─────────────────────────────┐│
│  - Single-threaded  │     │  │  Worker Thread 1            ││
│  - Runs event loop  │     │  │  - polls sockets            ││
│  - Processes events │     │  │  - pushes events to queue   ││
│  - Calls FFI funcs  │     │  └─────────────────────────────┘│
│                     │     │  ┌─────────────────────────────┐│
│                     │◀────▶  │  Worker Thread 2            ││
│     Event Queue     │     │  │  - polls sockets            ││
│   (lock-free MPSC)  │     │  │  - pushes events to queue   ││
│                     │     │  └─────────────────────────────┘│
└─────────────────────┘     │  ┌─────────────────────────────┐│
                            │  │  Worker Thread N            ││
                            │  │  ...                        ││
                            │  └─────────────────────────────┘│
                            └─────────────────────────────────┘
```

- Mojo code is single-threaded
- Tokio has multiple worker threads
- Communication via lock-free queue
- Mojo polls queue to get events

### Future (Native Backend)

When Mojo has native async:

- Mojo runtime manages coroutines
- No FFI boundary for I/O (direct syscalls)
- True async/await syntax
- Potentially multi-threaded Mojo

## Performance Considerations

### FFI Overhead

Each FFI call has cost:
- Function call overhead
- No inlining across boundary
- Potential memory barriers

**Mitigation:**
- Batch operations where possible
- Keep hot paths in same language
- Use polling to reduce call frequency

### Handle Lookup

Every operation looks up handle in registry:
- O(1) with DashMap (concurrent hashmap)
- Small constant overhead
- Worth it for safety

### Event Queue

Lock-free MPSC queue:
- No mutex contention
- Good for high-throughput
- Memory allocation on push

### Buffer Copies

We minimize copies:
- Mojo allocates buffers
- Rust writes directly
- No intermediate allocations

## Future Evolution

### Short Term

- Complete TCP/UDP implementation
- Add TLS support
- Performance optimization
- Better error messages

### Medium Term

- Evaluate native async when available
- Prototype native backend
- Benchmark comparison

### Long Term

- Migrate to native backend
- Keep Tokio as optional/fallback
- Support both single and multi-threaded Mojo

---

## References

- [Tokio Architecture](https://tokio.rs/tokio/tutorial)
- [Rust FFI Guide](https://doc.rust-lang.org/nomicon/ffi.html)
- [Mojo Manual](https://docs.modular.com/mojo/manual/)
- [mojo-ffi Examples](https://github.com/ihnorton/mojo-ffi)