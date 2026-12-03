# Instagram Username Autoclaimer

A Go command-line program that watches Instagram handles and tries to claim a selected username. It can track a list of handles while a separate worker submits username-change requests for the target. When a check suggests that a handle has changed hands, the program looks up the account again to verify the result.

## Features

- **Watchlist checks.** The monitor keeps an account ID for each watched handle. It supports single-handle and batched checks, with goroutines taking work from Go channels. A batch puts several checks in one HTTP request.
- **Claim attempts.** The worker in `spammer.go` sends repeated username-change requests for the selected handle and counts its attempts. It uses its own connection, so a batch of watchlist checks can be in flight at the same time.
- **Verification and notifications.** A follow-up lookup helps distinguish a successful claim, a move to another account, a deactivation, and a false detection. The terminal reports request activity and goroutine counts, and Discord webhooks report selected events.

## Networking

Both workers send HTTP requests. The monitor lets fasthttp manage its connections. The claim worker manages its TCP/TLS connection directly.

**Monitor.** `fasthttp.go` configures the HTTP clients and their connection limits. The clients can reuse connections between checks. Request and response objects also come from pools, which avoids allocating a new pair for every check. Batching reduces the number of requests needed for a watchlist, while goroutines allow other checks to continue when a request is waiting for a response.

**Claim worker.** `tls.go` opens the TCP socket, sets keepalive and TCP_NODELAY, and completes the TLS handshake. It also handles connection warm-up and refresh. `spammer.go` writes already serialized HTTP requests to the TLS connection, and the transport uses a buffered reader for responses. With a connection already open and the request bytes prepared, a claim attempt can skip opening a socket, negotiating TLS, and formatting the request again.

## Source guide

The module declares Go 1.20 and depends on fasthttp v1.52.0. [go.mod](go.mod)

| Files | Where to look |
| --- | --- |
| [main.go](main.go), [state.go](state.go) | Startup, worker creation, watchlist state, and request preparation |
| [bulk.go](bulk.go), [graphql.go](graphql.go), [fasthttp.go](fasthttp.go) | Watchlist checks and the pooled HTTP client |
| [spammer.go](spammer.go), [tls.go](tls.go) | The claim loop and its TCP/TLS connection |
| [helper.go](helper.go), [apis.go](apis.go) | Follow-up account lookups, event classification, and notifications |
