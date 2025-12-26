# Mojo Library

> The public API for mojo-async.

## Overview

This is what users import and interact with. Everything here is designed to:

1. Feel native to Mojo
2. Follow Mojo/Rust idioms (ownership, traits, Result types)
3. Be backend-agnostic (Tokio today, native tomorrow)

## Structure

```
mojo/
├── std/              # Public API - what users import
│   ├── io/           # I/O traits and primitives
│   ├── net/          # Networking (TCP, UDP, etc.)
│   └── async/        # Concurrency primitives
│
├── _backend/         # Implementation details (private)
│   ├── tokio/        # Current: Rust/Tokio backend
│   └── native/       # Future: Native Mojo backend
│
└── _core/            # Internal utilities (private)
```

## Public Modules

### `std/io`

Basic I/O traits that networking types implement.

```mojo
from mojo_async.std.io import Reader, Writer, Buffer

# Traits
trait Reader:
    fn read(mut self, buf: Span[UInt8]) -> IOResult[Int]

trait Writer:
    fn write(mut self, data: Span[UInt8]) -> IOResult[Int]

trait Closer:
    fn close(owned self) -> IOResult[None]

# Types
struct Buffer:
    fn __init__(out self, capacity: Int)
    fn as_span(mut self) -> Span[UInt8]
    fn len(self) -> Int
```

### `std/net`

Networking types.

```mojo
from mojo_async.std.net import TcpStream, TcpListener, UdpSocket

# TCP Client
var stream = TcpStream.connect("example.com", 80).unwrap()
var n = stream.write(request).unwrap()
var n = stream.read(buffer).unwrap()
stream.close()

# TCP Server
var listener = TcpListener.bind("0.0.0.0", 8080).unwrap()
while True:
    var client = listener.accept().unwrap()
    handle_client(client^)

# UDP
var socket = UdpSocket.bind("0.0.0.0", 9000).unwrap()
socket.send_to(data, addr).unwrap()
var (n, sender) = socket.recv_from(buffer).unwrap()
```

### `std/async`

Concurrency primitives.

```mojo
from mojo_async.std.async import Runtime, Task, Channel

# Runtime (required initialization)
var rt = Runtime()

# Channels
var (tx, rx) = Channel[String].create()
tx.send("hello")
var msg = rx.recv().unwrap()

# Event loop
rt.run_until_complete(my_task)
```

## Private Modules

### `_backend/`

Backend implementations. Users never import from here.

**`_backend/tokio/`** - Current implementation using Rust/Tokio.

**`_backend/native/`** - Future implementation using Mojo native async (empty for now).

The active backend is selected via alias:

```mojo
# In std/net/__init__.mojo
alias _Backend = _backend.tokio

# Public types are aliases to backend types
alias TcpStream = _Backend.TcpStreamImpl
```

### `_core/`

Internal utilities.

**`handle.mojo`** - RAII wrapper for FFI handles.
**`ffi.mojo`** - FFI function declarations.
**`result.mojo`** - Result type (if not in Mojo stdlib).

## Design Principles

### 1. Traits Define the API

All public types implement traits. This ensures:
- Consistent interface across types
- Easy to swap implementations
- Clear documentation of capabilities

```mojo
# Good: depend on trait
fn copy_data[S: Stream](mut src: S, mut dst: S):
    ...

# Avoid: depend on concrete type
fn copy_data(mut src: TcpStream, mut dst: TcpStream):
    ...
```

### 2. Ownership is Explicit

Resources have single owners. Transfer ownership explicitly:

```mojo
fn process_stream(owned stream: TcpStream):
    # stream is owned here, will be closed when function returns
    ...

fn main():
    var s = TcpStream.connect(...).unwrap()
    process_stream(s^)  # transfer ownership
    # s is gone, can't use it
```

### 3. Errors are Values

No exceptions. Handle errors explicitly:

```mojo
# Option 1: unwrap (panics on error - use sparingly)
var stream = TcpStream.connect(...).unwrap()

# Option 2: match on result
var result = TcpStream.connect(...)
if result.is_err():
    print("Error:", result.error())
    return

# Option 3: unwrap_or with default
var stream = TcpStream.connect(...).unwrap_or(fallback_stream)

# Option 4: propagate with ? (when Mojo supports it)
var stream = TcpStream.connect(...)?
```

### 4. Zero-Cost Abstractions

Traits and generics should compile away:

```mojo
# This should be as fast as calling tcp_read directly
fn read_all[R: Reader](mut r: R) -> List[UInt8]:
    ...
```

## Backend Swap Guide

When Mojo gets native async, switch backends:

1. **Change alias** in `std/net/__init__.mojo`:
   ```mojo
   # Before
   alias _Backend = _backend.tokio
   
   # After
   alias _Backend = _backend.native
   ```

2. **Add async/await** to user code:
   ```mojo
   # Before
   var stream = TcpStream.connect(...).unwrap()
   
   # After
   var stream = await TcpStream.connect(...).unwrap()
   ```

3. **Update function signatures** (if returning async):
   ```mojo
   # Before
   fn fetch() -> String:
   
   # After
   async fn fetch() -> String:
   ```

The public API (trait methods, type names) stays the same.

## Testing

```bash
# Run all Mojo tests
mojo test tests/

# Run specific test file
mojo test tests/net/test_tcp.mojo

# Run with verbose output
mojo test tests/ -v
```

## Examples

See `/examples` directory for complete programs:

- `echo_server.mojo` - TCP echo server
- `http_client.mojo` - Simple HTTP GET
- `chat.mojo` - Multi-client chat server
- `concurrent.mojo` - Concurrent operations

---

## For Contributors

### Adding a New Type

1. Define trait in `std/<module>/traits.mojo`
2. Add implementation in `_backend/tokio/<type>_impl.mojo`
3. Export via alias in `std/<module>/__init__.mojo`
4. Add tests in `tests/<module>/`
5. Add example usage

### Code Style

- Follow Mojo style guide
- Use descriptive names
- Document public APIs
- Keep functions small
- Prefer composition over inheritance