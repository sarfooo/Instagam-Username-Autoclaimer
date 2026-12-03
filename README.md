# Instagram Username Autoclaimer

A Go command-line tool that watches Instagram usernames and repeatedly attempts to claim a selected handle. The watchlist tracks which account holds each name. The tool verifies apparent changes with a follow-up account lookup and reports what happened through the terminal and Discord.

## Features

- **Watchlist monitoring.** The monitor tracks usernames alongside account IDs. Checking the account ID helps distinguish a change in who holds the handle from an unexpected response.
- **Individual and batched checks.** Monitoring goroutines take work through channels. Some requests check one handle, while others check several together. Batching lets multiple handles share the overhead of one request.
- **Automatic claiming.** The worker in [spammer.go](spammer.go) repeatedly submits username-change requests for the target and counts its attempts. It runs independently of the watchlist workers and uses its own TCP/TLS connection.
- **Outcome verification.** A follow-up profile lookup checks who actually holds the handle. The program distinguishes a successful claim, a swap to another account, a deactivation, and a false detection.
- **Live reporting.** The terminal shows counts for watched names and active goroutines, along with request activity and claim attempts. Discord webhooks report supported username events and confirmed claims.

## How it works

At startup, [main.go](main.go) loads the local inputs and starts the workers. [state.go](state.go) builds the in-memory watchlist and prepares request data. From there, the monitor and claimer run concurrently. [bulk.go](bulk.go) and [graphql.go](graphql.go) handle the watchlist checks. [spammer.go](spammer.go) handles the username-change attempts, leaving [helper.go](helper.go) and [apis.go](apis.go) to look up the account state and report the outcome.

**Monitoring over HTTP.** [fasthttp.go](fasthttp.go) configures the HTTP clients, including connection limits, and allocates request and response objects from pools. The monitoring goroutines pass work through channels and hand requests to those clients. A batch can carry several username checks over one HTTP request, and a reusable connection can serve more than one request. Connection reuse reduces repeated network setup, while object pooling reduces Go heap allocations.

**Claiming over TCP/TLS.** [tls.go](tls.go) opens a TCP socket, enables keepalive and TCP_NODELAY, wraps the socket in TLS, and performs the handshake. The connection is warmed up and can be refreshed over its lifetime. The claim worker writes pre-serialized HTTP request bytes directly to the TLS stream. On the receive side, a buffered reader feeds the HTTP response parser. The TCP connection, TLS handshake, and request formatting have their own lifecycle, so an attempt can reuse a live connection and already prepared bytes.

A simple polling client can make one request per handle and send account changes through the same client. This project's design lets the monitoring workers cover a watchlist with batches while the claimer manages its own connection. It also distinguishes a request that was submitted from a claim that was confirmed. Published benchmarks would be needed to quantify the performance difference.

## Technical specification

| Component | Implementation |
| --- | --- |
| Language | Go 1.20, as declared in [go.mod](go.mod) |
| Interface | Command-line application |
| Monitoring client | [fasthttp](https://github.com/valyala/fasthttp) v1.52.0, configured in [fasthttp.go](fasthttp.go) |
| Claim transport | Go standard-library TCP and TLS, direct request writes, and buffered HTTP response parsing |
| Concurrency | Goroutines and channels for background workers and monitoring work |
| State | In-memory watchlist, account IDs, and prepared request data |
| Outputs | Terminal counters and Discord webhook notifications |
