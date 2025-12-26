# TODO - mojo-async Development Roadmap

## Legend

- ⬜ Not started
- 🚧 In progress
- ✅ Complete
- ❌ Blocked
- 🧪 Needs testing

---

## Phase 0: Foundation

> Core infrastructure that everything else depends on.

### Rust Engine Setup

- ⬜ Initialize Cargo workspace
- ⬜ Configure `cdylib` crate type for shared library output
- ⬜ Set up CI/CD (GitHub Actions)
- ⬜ Add rustfmt and clippy configurations
- ⬜ Create Makefile for cross-platform builds

### FFI Core Types

- ⬜ `FFIResult<T>` - C-compatible Result type
- ⬜ `FFISlice` - Pointer + length for buffers
- ⬜ `FFIString` - C-compatible string with ownership semantics
- ⬜ Error code enum (standardized across all modules)

### Handle System

- ⬜ `HandleRegistry<T>` - Thread-safe handle storage
- ⬜ Atomic ID generation
- ⬜ Safe handle insertion/retrieval/removal
- ⬜ Handle validation (detect use-after-free)

### Mojo Core Types

- ⬜ `Handle[T]` - Opaque handle wrapper with RAII
- ⬜ `Result[T, E]` - If Mojo stdlib doesn't provide one
- ⬜ `Option[T]` - Optional value wrapper
- ⬜ FFI function declarations (`external_call` wrappers)

### Tests - Phase 0

- ⬜ **TEST:** Handle registry insert/get/remove
- ⬜ **TEST:** Handle registry concurrent access (multi-threaded)
- ⬜ **TEST:** FFIResult serialization/deserialization
- ⬜ **TEST:** Memory safety - no leaks on handle drop
- ⬜ **TEST:** Mojo can load shared library
- ⬜ **TEST:** Basic FFI call from Mojo to Rust

---

## Phase 1: Runtime & Event Loop

> Async execution infrastructure.

### Tokio Runtime (Rust)

- ⬜ Singleton runtime initialization
- ⬜ Multi-threaded executor configuration
- ⬜ Graceful shutdown mechanism
- ⬜ Runtime statistics (active tasks, queue depth)

### Event Queue (Rust)

- ⬜ Lock-free event queue (`crossbeam` or similar)
- ⬜ Event types enum (ReadReady, WriteReady, Error, Closed, etc.)
- ⬜ `push_event()` - Called by Tokio tasks
- ⬜ `poll_events()` - Called by Mojo (batch retrieval)
- ⬜ Event payload handling (bytes read, error codes)

### Runtime (Mojo)

- ⬜ `Runtime` struct - Manages backend lifecycle
- ⬜ `Runtime.init()` - Load library, start Tokio
- ⬜ `Runtime.shutdown()` - Graceful termination
- ⬜ `Runtime.poll()` - Retrieve pending events

### Event Loop (Mojo)

- ⬜ `EventLoop` struct - Main event dispatcher
- ⬜ Event handler registration
- ⬜ `run_once()` - Process one batch of events
- ⬜ `run_forever()` - Block until shutdown
- ⬜ `run_until()` - Block until condition met

### Tests - Phase 1

- ⬜ **TEST:** Runtime starts and stops cleanly
- ⬜ **TEST:** Runtime handles multiple init/shutdown cycles
- ⬜ **TEST:** Event queue push/poll correctness
- ⬜ **TEST:** Event queue performance (10k events/sec target)
- ⬜ **TEST:** No events lost under load
- ⬜ **TEST:** Event loop dispatches to correct handlers
- ⬜ **TEST:** Shutdown with pending events

---

## Phase 2: Basic Networking (TCP)

> TCP client and server functionality.

### TCP (Rust)

- ⬜ `TcpStream` wrapper over `tokio::net::TcpStream`
- ⬜ `TcpListener` wrapper over `tokio::net::TcpListener`
- ⬜ Connect with timeout
- ⬜ Non-blocking read/write
- ⬜ Proper error mapping to FFI error codes
- ⬜ Socket options (nodelay, keepalive, buffer sizes)

### TCP FFI Exports

- ⬜ `tcp_connect(host, port) -> handle`
- ⬜ `tcp_connect_timeout(host, port, timeout_ms) -> handle`
- ⬜ `tcp_read(handle, buf, len) -> bytes_read`
- ⬜ `tcp_write(handle, buf, len) -> bytes_written`
- ⬜ `tcp_close(handle)`
- ⬜ `tcp_listen(host, port, backlog) -> handle`
- ⬜ `tcp_accept(listener_handle) -> stream_handle`
- ⬜ `tcp_local_addr(handle) -> addr`
- ⬜ `tcp_remote_addr(handle) -> addr`

### TCP (Mojo)

- ⬜ `TcpStream` struct implementing `Stream` trait
- ⬜ `TcpListener` struct implementing `Listener` trait
- ⬜ `TcpStream.connect()` static method
- ⬜ `TcpListener.bind()` static method
- ⬜ Address parsing (IPv4, IPv6, hostname)

### IO Traits (Mojo)

- ⬜ `Reader` trait - `read(buf) -> Result[Int, IOError]`
- ⬜ `Writer` trait - `write(data) -> Result[Int, IOError]`
- ⬜ `Closer` trait - `close() -> Result[None, IOError]`
- ⬜ `ReadWriteCloser` trait - combines all three
- ⬜ `Stream` trait - extends `ReadWriteCloser` with addresses

### Net Traits (Mojo)

- ⬜ `Listener` trait - `accept() -> Result[Stream, IOError]`
- ⬜ `Dialer` trait - `dial(addr) -> Result[Stream, IOError]`
- ⬜ `Addr` trait - address abstraction

### Buffer (Mojo)

- ⬜ `Buffer` struct - growable byte buffer
- ⬜ `Buffer.as_span()` - get mutable slice
- ⬜ `Buffer.to_string()` - convert to string
- ⬜ Zero-copy where possible

### Tests - Phase 2

- ⬜ **TEST:** TCP connect to valid host
- ⬜ **TEST:** TCP connect to invalid host (error handling)
- ⬜ **TEST:** TCP connect timeout works
- ⬜ **TEST:** TCP read/write basic data
- ⬜ **TEST:** TCP read/write large data (1MB+)
- ⬜ **TEST:** TCP listener bind and accept
- ⬜ **TEST:** TCP multiple concurrent connections
- ⬜ **TEST:** TCP connection reset handling
- ⬜ **TEST:** TCP half-close (shutdown write, continue reading)
- ⬜ **TEST:** Address parsing (IPv4, IPv6, hostnames)
- ⬜ **TEST:** Echo server example works end-to-end

---

## Phase 3: UDP & DNS

> Datagram sockets and name resolution.

### UDP (Rust)

- ⬜ `UdpSocket` wrapper
- ⬜ Bind to local address
- ⬜ Send to / receive from
- ⬜ Connected UDP mode
- ⬜ Multicast support (optional)

### UDP FFI Exports

- ⬜ `udp_bind(host, port) -> handle`
- ⬜ `udp_send_to(handle, buf, len, addr) -> bytes_sent`
- ⬜ `udp_recv_from(handle, buf, len) -> (bytes_read, addr)`
- ⬜ `udp_connect(handle, addr)` - connected mode
- ⬜ `udp_send(handle, buf, len)` - for connected socket
- ⬜ `udp_recv(handle, buf, len)` - for connected socket

### UDP (Mojo)

- ⬜ `UdpSocket` struct
- ⬜ `UdpSocket.bind()` static method
- ⬜ `send_to()` / `recv_from()` methods
- ⬜ Connected mode support

### DNS (Rust)

- ⬜ Async DNS resolution (trust-dns or tokio built-in)
- ⬜ Resolve hostname to IP addresses
- ⬜ Reverse lookup (optional)
- ⬜ DNS caching (optional)

### DNS FFI Exports

- ⬜ `dns_resolve(hostname) -> [addresses]`
- ⬜ `dns_resolve_one(hostname) -> address`

### DNS (Mojo)

- ⬜ `resolve()` function
- ⬜ Integration with `TcpStream.connect()` for hostnames

### Tests - Phase 3

- ⬜ **TEST:** UDP bind and send/recv
- ⬜ **TEST:** UDP to localhost echo
- ⬜ **TEST:** UDP large datagrams (near MTU limit)
- ⬜ **TEST:** UDP connected mode
- ⬜ **TEST:** DNS resolve valid hostname
- ⬜ **TEST:** DNS resolve invalid hostname (error)
- ⬜ **TEST:** DNS resolve with multiple results
- ⬜ **TEST:** TCP connect with hostname (end-to-end DNS)

---

## Phase 4: Async Abstractions

> Higher-level concurrency primitives.

### Task System (Mojo)

- ⬜ `Task[T]` struct - represents async operation
- ⬜ Task state machine (Pending, Running, Complete, Cancelled)
- ⬜ `spawn()` - create new task
- ⬜ `Task.cancel()` - request cancellation
- ⬜ `Task.is_done()` - check completion
- ⬜ `Task.result()` - get result (blocks if not done)

### Channels (Mojo)

- ⬜ `Channel[T]` - MPSC channel
- ⬜ `Sender[T]` / `Receiver[T]` split types
- ⬜ `send()` - send value (may block/fail if full)
- ⬜ `recv()` - receive value (may block if empty)
- ⬜ `try_send()` / `try_recv()` - non-blocking variants
- ⬜ Bounded and unbounded variants

### Select (Mojo)

- ⬜ `select()` - wait on multiple events
- ⬜ Timeout support
- ⬜ First-ready semantics

### Timer (Mojo)

- ⬜ `sleep(duration)` - pause execution
- ⬜ `Timeout` wrapper - add timeout to any operation
- ⬜ `Interval` - periodic timer

### Tests - Phase 4

- ⬜ **TEST:** Task spawn and complete
- ⬜ **TEST:** Task cancellation
- ⬜ **TEST:** Multiple tasks concurrent execution
- ⬜ **TEST:** Channel send/recv single value
- ⬜ **TEST:** Channel multiple producers
- ⬜ **TEST:** Channel bounded buffer (backpressure)
- ⬜ **TEST:** Select with two channels
- ⬜ **TEST:** Select with timeout
- ⬜ **TEST:** Sleep accuracy (within 10ms)
- ⬜ **TEST:** Timeout triggers correctly

---

## Phase 5: TLS

> Secure connections.

### TLS (Rust)

- ⬜ Integration with `tokio-rustls`
- ⬜ Client mode (connect to TLS server)
- ⬜ Server mode (accept TLS connections)
- ⬜ Certificate loading (PEM files)
- ⬜ System certificate store support
- ⬜ SNI support
- ⬜ ALPN support (for HTTP/2)

### TLS FFI Exports

- ⬜ `tls_connect(host, port) -> handle`
- ⬜ `tls_connect_with_config(host, port, config) -> handle`
- ⬜ `tls_wrap_client(tcp_handle, hostname) -> tls_handle`
- ⬜ `tls_wrap_server(tcp_handle, cert, key) -> tls_handle`
- ⬜ `tls_read` / `tls_write` (same signature as TCP)

### TLS (Mojo)

- ⬜ `TlsStream` struct implementing `Stream` trait
- ⬜ `TlsConfig` for custom certificates
- ⬜ `TlsStream.connect()` - direct TLS connection
- ⬜ `TlsStream.wrap()` - upgrade existing TCP

### Tests - Phase 5

- ⬜ **TEST:** TLS connect to public HTTPS server
- ⬜ **TEST:** TLS certificate validation (reject invalid)
- ⬜ **TEST:** TLS with custom CA certificate
- ⬜ **TEST:** TLS server accept connection
- ⬜ **TEST:** TLS read/write data
- ⬜ **TEST:** TLS SNI works correctly
- ⬜ **TEST:** TLS upgrade from plain TCP

---

## Phase 6: Documentation & Polish

> Make it usable by others.

### Documentation

- ⬜ API reference (all public types and functions)
- ⬜ Getting started guide
- ⬜ Architecture overview
- ⬜ Migration guide (for future Mojo native async)
- ⬜ Examples with explanations
- ⬜ Troubleshooting guide

### Examples

- ⬜ Echo server (TCP)
- ⬜ Echo client
- ⬜ HTTP client (basic GET request)
- ⬜ Chat server (multiple clients)
- ⬜ Concurrent HTTP fetcher
- ⬜ UDP ping-pong
- ⬜ TLS client

### Polish

- ⬜ Error messages improvement
- ⬜ Performance profiling and optimization
- ⬜ Memory leak detection (valgrind)
- ⬜ Cross-platform testing (Linux, macOS)
- ⬜ Package/distribution setup

### Tests - Phase 6

- ⬜ **TEST:** All examples compile and run
- ⬜ **TEST:** Documentation code snippets are valid
- ⬜ **TEST:** No memory leaks (long-running test)
- ⬜ **TEST:** Performance benchmarks pass thresholds

---

## Phase 7: Future - Native Backend

> When Mojo Phase 2 arrives with native async.

### Investigation

- ⬜ Monitor Mojo async RFC/proposals
- ⬜ Evaluate native async primitives when available
- ⬜ Design native backend implementation
- ⬜ Identify API changes needed (if any)

### Native Backend Implementation

- ⬜ `_backend/native/runtime.mojo`
- ⬜ `_backend/native/tcp_impl.mojo`
- ⬜ `_backend/native/udp_impl.mojo`
- ⬜ `_backend/native/tls_impl.mojo` (may still use Rust for crypto)

### Migration

- ⬜ Update backend alias
- ⬜ Add `async`/`await` to public API signatures
- ⬜ Deprecate Tokio backend (but keep it working)
- ⬜ Migration guide for users

---

## Backlog (Nice to Have)

> Features that would be nice but aren't critical.

### Additional Protocols

- ⬜ Unix domain sockets
- ⬜ HTTP/1.1 client (basic)
- ⬜ WebSocket client
- ⬜ HTTP/2 support

### Advanced Features

- ⬜ Connection pooling
- ⬜ Automatic reconnection
- ⬜ Circuit breaker pattern
- ⬜ Rate limiting

### Platform Support

- ⬜ Windows support
- ⬜ ARM64 builds
- ⬜ Static linking option

### Developer Experience

- ⬜ Better debug output
- ⬜ Tracing/logging integration
- ⬜ Metrics export (Prometheus format)

---

## Test Infrastructure

### Required Test Dependencies

- ⬜ Test TCP echo server (Rust or external)
- ⬜ Test DNS server (for controlled testing)
- ⬜ TLS test certificates (self-signed)
- ⬜ Mock server for error injection

### Test Categories

| Category | Description | Target Coverage |
|----------|-------------|-----------------|
| Unit | Individual components | 80%+ |
| Integration | Cross-component | Key paths |
| E2E | Full examples | All examples |
| Stress | Load/concurrency | Critical paths |
| Platform | Linux/macOS | All tests |

### CI Pipeline

- ⬜ Build Rust engine
- ⬜ Build Mojo library
- ⬜ Run Rust unit tests
- ⬜ Run Mojo unit tests
- ⬜ Run integration tests
- ⬜ Run examples
- ⬜ Memory leak check
- ⬜ Upload artifacts

---

## Notes

### Design Decisions Log

Document important decisions here as they're made.

| Date | Decision | Rationale |
|------|----------|-----------|
| TBD | Use Tokio over async-std | Larger ecosystem, better maintained |
| TBD | MPSC channels only (no MPMC) | Simpler, covers most use cases |
| TBD | ... | ... |

### Open Questions

- [ ] Should we support io_uring on Linux?
- [ ] How to handle DNS resolution failures gracefully?
- [ ] What's the right buffer size default?
- [ ] Should TLS be a separate optional module?

### Resources

- [Mojo Documentation](https://docs.modular.com/mojo/)
- [Mojo Roadmap](https://docs.modular.com/mojo/roadmap)
- [Tokio Documentation](https://tokio.rs/)
- [Rust FFI Guide](https://doc.rust-lang.org/nomicon/ffi.html)
- [mojo-ffi examples](https://github.com/ihnorton/mojo-ffi)