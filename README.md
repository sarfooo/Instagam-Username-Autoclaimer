# Instagram Username Autoclaimer

A Go command-line tool that watches Instagram usernames and attempts to claim a selected handle. The monitor checks which account holds each name on a watchlist. A separate worker submits username-change requests for the target while monitoring continues. When a response suggests that a handle changed hands, a follow-up lookup verifies the result.

## Features

- **Single and batched monitoring.** Single checks inspect one username at a time. Batched checks put several usernames in one HTTP request, so the checks share request overhead. Go channels distribute work among monitoring goroutines.
- **Independent claim worker.** The worker in `spammer.go` makes repeated claim attempts over its own TCP/TLS connection.
- **Account-state verification.** The program can report a confirmed claim, a username swap, a deactivation, or a false detection. It shows activity and attempt counters in the terminal and can publish selected events to Discord.

## State and request preparation

The watchlist associates each username with an account ID. Comparing the stored ID with a follow-up lookup helps the program distinguish a real account change from an unexpected monitoring response.

During initialization, `state.go` prepares request bodies and the byte patterns used to recognize expected responses. The monitor reuses that data across checks. The claim path prepares a complete HTTP message ahead of time. The worker can write those bytes to the TLS connection with the request fields already serialized.

## Networking

Both paths send HTTP requests. The monitor hands its requests to an HTTP client, while the claim worker manages its socket directly.

| Design choice | What the code does |
| --- | --- |
| Reuse HTTP connections | `fasthttp.go` configures the monitoring clients and their connection limits. A live connection can serve several checks without another TCP setup and TLS handshake for each request. |
| Reuse request and response objects | The monitor takes HTTP message objects from fasthttp pools and reuses them across checks. This reduces allocations while requests are built and responses are parsed. |
| Manage a separate TCP/TLS connection | `tls.go` opens the claim worker’s TCP socket, completes the TLS handshake, and handles warm-up and refresh. The socket uses keepalive and `TCP_NODELAY`. |
| Write directly and buffer reads | The claim worker writes serialized HTTP bytes to the TLS stream. A buffered reader feeds the HTTP response parser. |

Batching shares request overhead across multiple handles, and the separate claim connection lets a write proceed independently of the monitoring client. The repository has no controlled benchmark comparing these choices with other implementations.

## Terminal output

The first two panels are transcribed excerpts from the supplied screenshots.

**Watchlist detections and confirmed claims**

![Transcribed terminal excerpt showing watchlist detections and confirmed claims](terminal-monitor-log.svg)

**Confirmed claim for @sm6**

![Transcribed terminal excerpt showing the sm6 claim and its status counters](terminal-claim-log.svg)

**Single-check display example**

![Illustrative single-check display with R/s 200,000 and C/S 0](terminal-single-check-example.svg)

The third panel shows example values. In the current source, the terminal derives `R/s` from the change in the attempt counter over a sampling interval and computes `C/s` using the configured batch size.

## Source guide

The module declares Go 1.20 and uses fasthttp v1.52.0. [Module definition](go.mod)

| Files | Responsibility |
| --- | --- |
| [main.go](main.go), [state.go](state.go) | Input loading, watchlist state, prebuilt request data, worker startup, and counters |
| [bulk.go](bulk.go), [graphql.go](graphql.go), [fasthttp.go](fasthttp.go) | Watchlist checks and pooled HTTP client setup |
| [spammer.go](spammer.go), [tls.go](tls.go) | Claim worker and TCP/TLS connection lifecycle |
| [helper.go](helper.go), [apis.go](apis.go) | Account lookups, outcome verification, and notifications |
