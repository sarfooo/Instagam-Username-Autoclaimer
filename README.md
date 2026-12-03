# Instagram Username Autoclaimer

Instagram Username Autoclaimer is a Go command-line program that watches Instagram usernames for changes and automatically attempts to claim a selected handle. It also checks whether a detected change was real and reports the outcome in the terminal or through Discord notifications.

The project has two main jobs. The monitor follows a watchlist and checks which Instagram account currently holds each name. The claimer handles username-change attempts for the target. A handle can move to another account, its original account can be deactivated, or a check can return an unexpected result that looks like a change. The program follows up on these signals to determine what happened.

## Features

- **Username watchlist.** Tracks multiple handles and associates them with account IDs. The account ID gives the program a second piece of information to compare when a name appears to change.
- **Concurrent monitoring.** Runs availability checks in Go goroutines and coordinates work through channels. The monitor supports both individual requests and batched checks across multiple usernames.
- **Automatic claim attempts.** The claim worker in [spammer.go](spammer.go) submits repeated username-change requests independently of the monitoring workers.
- **Reusable network connections.** The HTTP client uses connection and object pooling. The custom TCP/TLS transport handles handshakes, connection warm-up, keepalive, connection refresh, and buffered response reads.
- **Account-state verification.** Performs a follow-up profile lookup to distinguish a confirmed event from a false detection. It can report a username swap, a deactivation, or a successful claim.
- **Notifications and live status.** Sends supported events through Discord webhooks. The terminal displays the watchlist size, request activity, goroutine counts, and the number of attempts when the claim worker stops.

## How it works

1. **Initialize state.** The program loads its local inputs, builds the in-memory watchlist, and prepares reusable request data.
2. **Monitor the watchlist.** Monitoring workers check usernames concurrently and compare the responses with the state already recorded for each handle.
3. **Handle claim attempts.** A separate claim worker handles username-change requests for the target. Its transport manages the connection lifecycle independently of the watchlist workers.
4. **Verify and report.** Follow-up checks classify the observed change. The program logs the result and can send a Discord notification for a supported event.

## Claim worker (spammer.go)

[spammer.go](spammer.go) implements the claim worker. It sends repeated requests to change the username on a claiming account to the target handle. It uses a dedicated TCP/TLS connection and tracks attempts for the runtime status display. The monitoring workers continue checking the watchlist separately. A submitted request counts as an attempt, and a separate account lookup is used to verify who actually holds the handle.

## Technical specification

| Component | Implementation |
| --- | --- |
| Language | Go 1.20, as declared in [go.mod](go.mod) |
| Interface | Command-line program with terminal status reporting |
| Concurrency | Go goroutines and channels for monitoring work and background tasks |
| Monitoring transport | [fasthttp](https://github.com/valyala/fasthttp) v1.52.0 with pooled HTTP request and response objects |
| Claim transport | Go standard-library TCP and TLS with buffered response reads |
| State | In-memory username and account-ID tracking, plus prebuilt request data |
| Event outputs | Terminal reporting and Discord webhooks |

## Design differences

A basic polling client can assign one check to each username and submit an account change through the same HTTP client. This project separates those workloads. Batching reduces the number of network round trips needed to check a watchlist, while separating the claim worker lets it manage its own transport. The custom transport can reuse a connection that has completed its handshake, and prebuilt request data reduces the amount of formatting done during a claim attempt.

A monitoring response is an initial signal. The follow-up account lookup is what allows the program to distinguish an actual change from a false detection. The repository contains no published benchmark suite, so this comparison describes the design choices and their expected effects.

## Repository layout

| Source | Responsibility |
| --- | --- |
| [main.go](main.go) | Program startup, worker coordination, and terminal status |
| [state.go](state.go) | In-memory state and request preparation |
| [bulk.go](bulk.go) and [graphql.go](graphql.go) | Monitoring workers and response handling |
| [fasthttp.go](fasthttp.go) | HTTP client construction and pooled message objects |
| [spammer.go](spammer.go) | Claim worker that submits and counts username-change attempts |
| [tls.go](tls.go) | Custom TCP/TLS transport and connection lifecycle |
| [helper.go](helper.go) and [apis.go](apis.go) | Account lookups, outcome verification, and notifications |
| [globals.go](globals.go) and [utils.go](utils.go) | Shared state and utility functions |
