# Instagram Username Autoclaimer

A Go command-line tool for tracking Instagram handles and attempting to claim a target username. It stores the account ID last seen with each handle so an unexpected response can be checked against the account that currently owns the name.

## Features

**Watchlist state.** At startup, `state.go` prepares the request bodies and the byte patterns the monitor expects to find in responses. It also records which watchlist entries belong to each batch. That lets a worker select a prepared request and map the response back to individual handles without rebuilding the batch on every pass.

**Single and batched checks.** Monitoring workers receive an index over a Go channel. A single check uses the index to select one handle. A batch check uses it to select a request containing multiple handles. After receiving a response, the worker checks the relevant entries against their saved patterns. When a response suggests a change, the monitor sets the target for the claim workers before sending a claim request itself.

**Claim handoff.** The claim workers run in their own goroutines. They send a placeholder request while idle. When they see a target set by the monitor, they switch to the prepared request for that handle and begin submitting claim attempts. The monitor performs the ownership lookup after its own claim write.

**Ownership verification.** `helper.go` looks up the current account ID and compares it with the saved ID. If they match, it logs a false detection. If the owner changed or the handle could not be resolved, the helper checks the account state before classifying the event. The terminal reports detections and confirmed claims alongside the attempt counter. Discord webhooks report selected outcomes.

## Networking

**Monitoring.** A monitoring worker acquires its fasthttp request and response objects before entering the loop. It changes the request body as it moves through the watchlist and reuses the same objects. The client maintains a separate connection pool, so a worker can send the next check over an existing socket. [fasthttp.go](fasthttp.go) · [bulk.go](bulk.go) · [graphql.go](graphql.go)

**Claim attempts.** The worker in `spammer.go` writes a pre-serialized HTTP message to its TLS connection and reads the response through a buffered reader. `tls.go` owns socket setup, including keepalive and `TCP_NODELAY`, plus the TLS handshake, connection warm-up, and refresh. Preparing the request and opening the connection separately keeps both jobs out of the write itself. [spammer.go](spammer.go) · [tls.go](tls.go)

## Terminal output

**Username monitoring**

![Original terminal screenshot showing username changes and confirmed claims](terminal_2.png)

**Batch mode**

![Original terminal screenshot showing the confirmed @sm6 claim](terminal_1.png)

**Single-check mode**

![Sample single-check terminal output](terminal_3.png)

*Sample output.*

## Source guide

The module declares Go 1.20 and fasthttp v1.52.0. [go.mod](go.mod)

| Source | Responsibility |
| --- | --- |
| [main.go](main.go), [state.go](state.go) | Startup, watchlist state, request preparation, and counters |
| [bulk.go](bulk.go), [graphql.go](graphql.go) | Watchlist checks and response handling |
| [spammer.go](spammer.go), [tls.go](tls.go) | Claim worker and TCP/TLS transport |
| [helper.go](helper.go), [apis.go](apis.go) | Account lookups, verification, and notifications |
