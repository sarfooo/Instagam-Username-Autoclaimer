# Instagram Username Autoclaimer

A Go command-line tool for tracking Instagram handles and attempting to claim a target username. It stores the account ID last seen with each handle so an unexpected response can be checked against the account that currently owns the name.

## Features

**Watchlist state.** At startup, `state.go` prepares the request bodies and the byte patterns the monitor expects to find in responses. It also records which watchlist entries belong to each batch. That lets a worker select a prepared request and map the response back to individual handles without rebuilding the batch on every pass.

**Single and batched checks.** Single-check mode sends a prepared request URI for one handle. Batch modes send a prepared URI or body for several handles and check the response against the entries in that batch.

**Claim handoff.** The claim workers run in their own goroutines. They send a placeholder request while idle. When a check detects a candidate, the monitor sets the target before its own claim write. As soon as the workers observe the target, they switch to the prepared request for that handle and begin submitting attempts. The monitor performs the ownership lookup after its own claim write.

**Ownership verification.** `helper.go` looks up the current account ID and compares it with the saved ID. If they match, it logs a false detection. If the owner changed or the handle could not be resolved, the helper checks the account state before classifying the event. The terminal reports detections and confirmed claims alongside the attempt counter. Discord webhooks report selected outcomes.

## Networking

**Monitoring.** Each worker acquires its fasthttp request and response objects before the loop and reuses them across checks. That reduces per-check allocations and pressure on Go’s garbage collector. The client pools connections separately, so checks can reuse an established TLS connection. [fasthttp.go](fasthttp.go) · [bulk.go](bulk.go) · [graphql.go](graphql.go)

**Claim attempts.** For low latency, the worker writes pre-serialized HTTP bytes directly to an established TLS connection. That keeps HTTP request construction, client dispatch, and the TCP/TLS handshake out of the send path. `tls.go` handles keepalive, `TCP_NODELAY`, connection warm-up and refresh, and buffered response reads. [spammer.go](spammer.go) · [tls.go](tls.go)

## Terminal output

**Username monitoring**

![Original terminal screenshot showing username changes and confirmed claims](terminal_2.png)

**Batch mode**

![Original terminal screenshot showing the confirmed @sm6 claim](terminal_1.png)

**Single-check mode**

![Sample single-check terminal output](terminal_3.png)

*Sample output.*

Deployed on a GTHOST Bare Metal Ryzen Server.

## Source guide

The module declares Go 1.20 and fasthttp v1.52.0. [go.mod](go.mod)

| Source | Responsibility |
| --- | --- |
| [main.go](main.go), [state.go](state.go) | Startup, watchlist state, request preparation, and counters |
| [bulk.go](bulk.go), [graphql.go](graphql.go) | Watchlist checks and response handling |
| [spammer.go](spammer.go), [tls.go](tls.go) | Claim worker and TCP/TLS transport |
| [helper.go](helper.go), [apis.go](apis.go) | Account lookups, verification, and notifications |
