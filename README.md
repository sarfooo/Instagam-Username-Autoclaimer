# Instagram Username Autoclaimer

A Go tool that monitors a list of Instagram usernames for changes and automatically attempts to claim a target username. Its performance goal is to keep the delay between detecting a change and making the claim attempt low, even while it checks other usernames. The program also rechecks the username’s account state so it can distinguish a confirmed change from a false detection.

## Low-latency features

| Feature | What the code does | Why it matters |
| --- | --- | --- |
| Batched username monitoring | Groups multiple username checks into a request. Goroutines run monitoring workers concurrently, and channels coordinate which names they check. | A batch shares request overhead across several names. Concurrent workers can keep making progress while another request waits on the network. |
| Pooled HTTP monitoring | Uses [fasthttp](https://github.com/valyala/fasthttp) with reusable connections and pooled request and response objects. | Reuse reduces connection setup and object allocation in a frequently repeated operation. |
| Separate TCP/TLS claim transport | Uses a custom TCP/TLS connection for claim attempts, with connection warm-up, keepalive, connection refresh, and buffered response reads. | A ready connection can avoid doing a TCP connection setup and TLS handshake during the claim attempt. |
| Prebuilt request data | Prepares monitoring payloads and serialized claim request data ahead of time. | That moves request formatting out of the time-sensitive path. |

## Verification and reporting

- **Account-state verification.** Follow-up lookups check whether an apparent username change actually occurred. The tool tracks outcomes such as swaps, deactivations, and false detections.
- **Discord notifications.** Webhooks report username events and confirmed claims.
- **Runtime counters.** The terminal reports request rate and active goroutines so you can see how much work the process is doing as it runs.

## How it differs from a basic claimer

A simple implementation might poll individual usernames in sequence and open a connection when it needs to submit a claim. This project treats monitoring throughput and claim latency as separate problems. Batched, concurrent checks help cover a watchlist, while the dedicated transport reduces the amount of work required to submit a claim attempt. The follow-up lookup also gives the tool a way to check whether a signal led to a real account-state change.

There are no published latency benchmarks or head-to-head results in this repository. The differences above describe the implementation and its intended performance advantages.
