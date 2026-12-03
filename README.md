# Instagram Username Autoclaimer

A Go command-line tool that watches Instagram handles and repeatedly attempts to claim a selected username. The monitor checks whether a handle still belongs to the same account. The claim worker runs separately and submits username-change requests. A follow-up lookup verifies who holds the handle before the tool reports a successful claim.

## Features

| Feature | What it does |
| --- | --- |
| Watchlist | Tracks handles alongside account IDs so an apparent change can be checked against the account previously associated with the name. |
| Concurrent checks | Runs monitoring workers as goroutines. Channels coordinate the work, and the monitor supports individual and batched checks. |
| Automatic claiming | The worker in [spammer.go](spammer.go) submits repeated attempts for the target while monitoring continues on its own workers. |
| Event verification | Checks the account again to distinguish a confirmed claim, a username swap, an account deactivation, and a false detection. |
| Reporting | Displays request activity, goroutine counts, and claim attempts in the terminal. Discord webhooks report supported events and confirmed claims. |

## Networking design

There are two kinds of work in this tool. The watchlist needs throughput across many handles. A claim attempt needs to spend as little time as possible setting up a connection and building a request. The code handles each workload with a different transport.

**Monitoring.** [bulk.go](bulk.go) and [graphql.go](graphql.go) implement the monitoring workers. They use [fasthttp](https://github.com/valyala/fasthttp) clients configured in [fasthttp.go](fasthttp.go). The clients reuse HTTP connections and allocate request and response objects from pools. Batching lets multiple handle checks share an HTTP request. Workers check response bodies for expected byte patterns and flag apparent changes for verification. Connection reuse saves network setup, while object reuse cuts allocations in the Go process.

**Claiming.** [spammer.go](spammer.go) uses the TCP/TLS transport in [tls.go](tls.go). That transport enables keepalive and TCP_NODELAY, completes the TLS handshake, and manages connection warm-up and refresh. The worker writes serialized HTTP request bytes to the TLS stream. The transport uses a buffered reader for HTTP response parsing. A live connection and prebuilt request bytes save setup and formatting work during an attempt.

**Verification.** [helper.go](helper.go) and [apis.go](apis.go) check the observed account state and report the result. The terminal's attempt counter measures submissions. A separate lookup verifies ownership of the username.

## Technical details

| Component | Implementation |
| --- | --- |
| Language and runtime | Go 1.20, as declared in [go.mod](go.mod) |
| HTTP dependency | fasthttp v1.52.0 |
| Startup and shared state | [main.go](main.go) starts the workers. [state.go](state.go) builds the watchlist state and prepares request data. |
| Socket I/O | Go's standard-library TCP and TLS with direct writes and buffered reads |
| Outputs | Terminal status and Discord webhooks |

The design replaces some per-attempt work with work done ahead of time and uses batching to share network overhead. The repository has no comparative benchmark results, so there is no measured speedup to report.
