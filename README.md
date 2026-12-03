# Instagram Username Autoclaimer

A Go CLI that monitors Instagram usernames and tries to claim a selected handle. The monitor checks a watchlist while a separate worker submits username-change requests. Follow-up account lookups distinguish confirmed claims from swaps, deactivations, and false detections. The terminal shows request activity and claim attempts, and Discord webhooks report selected events.

## Features

- **Single and batched checks.** A request can check one username or several. Goroutines run checks concurrently, and channels distribute the work. A batch shares request overhead across the names it covers.
- **Prepared state.** At startup, the program records the account ID associated with each watched username and builds monitoring request bodies and expected response patterns. Workers reuse those bodies and patterns across checks. A follow-up lookup compares the observed account against the stored ID.
- **Independent claim worker.** The worker in `spammer.go` submits attempts on its own connection while watchlist checks continue. The claim request is serialized ahead of time so the worker can send the prepared bytes.

## Networking

The monitor uses fasthttp to pool connections and reuse request and response objects. Connection reuse saves repeated network setup. Object reuse reduces allocations while the monitor builds requests and parses responses. [fasthttp.go](fasthttp.go)

The claim worker writes HTTP bytes directly to a TLS connection. The transport opens the TCP socket, sets keepalive and `TCP_NODELAY`, completes the TLS handshake, and manages connection warm-up and refresh. A buffered reader supplies the response parser. [tls.go](tls.go)

## Terminal output

**Username monitoring**

![Original terminal screenshot showing username changes and confirmed claims](terminal_2.png)

**Batch mode**

![Original terminal screenshot showing the confirmed @sm6 claim](terminal_1.png)

**Single-check mode mockup**

![Single-check terminal mockup showing @vanta, R/s 245,362 and C/s 0](terminal_3.png)

## Source guide

The module declares Go 1.20 and fasthttp v1.52.0. [go.mod](go.mod)

| Source | Responsibility |
| --- | --- |
| [main.go](main.go), [state.go](state.go) | Startup, watchlist state, request preparation, and counters |
| [bulk.go](bulk.go), [graphql.go](graphql.go) | Watchlist checks and response handling |
| [spammer.go](spammer.go), [tls.go](tls.go) | Claim worker and TCP/TLS transport |
| [helper.go](helper.go), [apis.go](apis.go) | Account lookups, verification, and notifications |
