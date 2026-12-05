# Instagram Username Autoclaimer

Instagram Username Autoclaimer is a Go application that monitors a watchlist of Instagram handles, attempts to acquire a handle when its ownership appears to change, and verifies which account holds it afterward.

An Instagram username serves as both a public identity and an address: the same handle appears in profile URLs, mentions, and links shared outside the platform. For a creator or business already known by a particular name, acquiring its exact spelling lets people find the account using the identity they already recognize. Because only one account can hold a given handle, several people may be waiting for the same owner to rename an account.

That competition gives the project two distinct performance constraints. A release can go unnoticed until the next check of that particular handle, even while the monitor is processing thousands of other names. Once a change is detected, the outcome depends on how quickly a claim reaches Instagram relative to competing requests. Watchlist coverage, local processing time, and the server’s network path each affect a different part of that interval.

## Watchlist and change detection

The watchlist records a username alongside its last known account ID. This distinction matters when an account changes its name: the username can pass to another account, while the ID continues to identify the original owner. At startup, `buildState` groups watchlist entries into batches and prepares both the request data and the byte patterns expected in the responses. Each batch retains the indexes of its members, so a worker can associate a missing pattern with a specific handle. [Watchlist implementation](state.go)

The bulk monitor checks multiple handles in one network round trip. It decompresses the response once and searches the resulting bytes for each member of the batch. The single-handle monitor checks one entry per request. Both approaches reuse request and response objects across iterations, reducing repeated allocations in the polling loop. [Batch monitor](bulk.go) · [Single-handle monitor](graphql.go)

## Claim latency

When an expected match disappears, the bulk monitor selects the prepared HTTP request for that handle, makes it available to the claim workers, and writes it to an established TLS connection. The workers run in separate goroutines with their own connections and buffered readers. Request serialization, TCP connection setup, and TLS negotiation have already taken place by the time the monitor detects the change. [Claim workers](spammer.go) · [Transport](tls.go)

This design moves local setup costs outside the interval between detection and submission. Network transit and remote processing still contribute to the time until Instagram accepts a request. The terminal’s request counter describes monitoring activity. It cannot establish the elapsed time between a username’s release and its acquisition.

## Ownership verification

A change in a monitoring response is provisional. After the attempt, `isUsernameClaimed` resolves the username again and compares the returned account ID with the saved owner. An unchanged ID is logged as a false detection. If the handle now resolves to a different ID, the program checks it against the accounts participating in the run. Only a matching account produces a confirmed claim. [Verification logic](helper.go)

## Terminal output

The following examples show watchlist activity, batch monitoring, and single-handle checks from a deployment on a GTHOST Ryzen bare-metal server.

![Watchlist activity and claim results](terminal_2.png)

![Batch monitor output](terminal_1.png)

![Single-handle monitor output](terminal_3.png)
