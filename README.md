# Instagram Username Autoclaimer

A Go networking project built around a latency-sensitive username availability workflow. The code explores how connection setup, request allocation, and concurrent I/O affect responsiveness. It combines a pooled HTTP transport with a separate TCP/TLS transport implemented using Go’s standard library.

## Performance design

- **Concurrent I/O.** Goroutines run network work concurrently. Channels carry work and results between components so one outstanding request does not have to block unrelated work.
- **Connection management.** The custom transport opens TCP connections, performs TLS handshakes, and uses buffered readers and writers. The implementation includes keepalive and connection refresh logic. Reusing a live connection can avoid repeating setup work.
- **Request and response reuse.** The HTTP transport uses `fasthttp` request and response pools to reduce repeated allocations. Request construction, network I/O, and response handling are split into separate functions.
- **Work prepared ahead of I/O.** Parts of request construction and application state are prepared separately from network execution. This keeps some formatting and allocation work out of the I/O path.
- **Runtime visibility.** The program reports operational counters and goroutine counts. These are useful for spotting activity and concurrency changes during a run.

## Source map

| File | Responsibility |
| --- | --- |
| `main.go` | Program startup, goroutine coordination, and runtime status |
| `fasthttp.go` | HTTP client construction and pooled request and response objects |
| `tls.go` | TCP/TLS connection handling, buffered I/O, and connection lifecycle |
| `state.go` | State initialization and request preparation |
| `apis.go`, `bulk.go`, `graphql.go` | Application-specific request and response handling |
| `globals.go`, `helper.go`, `utils.go` | Shared types, settings, and utility functions |

## Measurement

The module targets Go 1.20 and uses `fasthttp` for part of its HTTP handling. The repository has no reproducible benchmark suite or published latency results. Runtime counters describe activity during a run. A controlled benchmark against a local test server could measure connection setup time, allocations per request, throughput, and p50, p95, and p99 latency separately.
