# Instagram Username Autoclaimer

Instagram Username Autoclaimer is a Go program that watches Instagram handles and attempts to acquire them for accounts it controls. A claim is a username-change request. When a check suggests a handle might be available, the monitor sends that request immediately, and a group of background workers already sending traffic switches to the same target. A follow-up lookup determines who ended up with the handle.

## Monitoring the watchlist

Each watchlist entry pairs a handle with the ID of the account last known to hold it. The program prepares the monitoring payloads and expected response patterns up front, then distributes watchlist indices to monitoring goroutines through a channel.

The default bulk mode checks up to 15 handles per HTTP request. A worker decompresses each successful response once and scans its bytes for the patterns used to detect changes. The project also supports single-handle monitoring, which checks one handle per request.

## Sending the claim

From startup, the background claim workers run continuously. Each worker has its own TLS connection and loops through a write followed by a response read. While there is no active target, each worker sends a dummy request.

When the monitor detects a possible release, it selects the prepared username-change request, sets it as the active request, and writes it directly to the monitor’s open TLS connection. The monitor sends the first request itself. Each background worker switches from the dummy request to the target the next time it reaches its write. At the end of the claim window, the monitor clears the active request and the workers return to dummy traffic.

## Networking and memory

- **Monitoring connections.** The monitoring clients reuse connections across checks. Batch mode covers multiple handles in one round trip and processes a single compressed response for the batch.
- **Request and response reuse.** Workers create their `fasthttp` request and response objects before entering the loop and reuse them across iterations. Prepared payloads and byte patterns move repeated construction out of the polling loop. Workers search the response bytes directly.
- **Time from detection to the first write.** The username-change request is already encoded, and the monitor’s claim connection has already completed the TCP and TLS handshakes. Detection selects the request bytes and triggers the write without waiting for a background worker or a follow-up ownership lookup.

## Verifying the result

In the default bulk mode, the scheduler pauses dispatching new batches during the claim and verification sequence. After the claim window, the program looks up the handle and compares the returned account ID with the one in the watchlist.

| Lookup result | What the program records |
| --- | --- |
| Original account ID | False detection |
| ID belonging to a claim account | Confirmed claim |
| Different account ID | Ownership change |
| Unknown owner | Deactivation event |

The program updates the watchlist when appropriate and rebuilds the monitoring state before dispatch resumes. Selected outcomes are also reported through Discord webhooks.

## Terminal output

Captured on a GTHOST bare-metal Ryzen server. **R/s** reports the per-second change in the monitoring request counter. **C/s** is calculated from **R/s × configured batch size** and represents nominal handle checks per second. Confirmed claims appear as separate log events.

**Batch monitoring**

![Batch monitoring terminal output](terminal_1.png)

**Watchlist activity and claim results**

![Watchlist activity and claim results](terminal_2.png)

**Single-handle monitoring**

![Single-handle monitoring terminal output](terminal_3.png)
