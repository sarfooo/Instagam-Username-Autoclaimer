# Instagram Username Autoclaimer

An Instagram handle is the unique `@name` used to mention an account or find its profile. Short handles and names that match a brand across platforms are especially desirable. When one becomes available, several people may already be watching for the chance to claim it. This Go program monitors a list of those handles and automatically requests a username change on one of its own accounts when it detects a possible release.

Competing for a handle involves two delays. The first is the time between its release and the monitor’s next check of that name. The second is the time from detection until Instagram receives the claim. A monitor can check a long list quickly and still lose a particular name to a competitor whose check landed sooner or whose request spent less time in transit.

## Monitoring the watchlist

Each watchlist entry contains a handle and the ID of the account last seen using it. If an account changes its handle, its ID stays the same. Keeping both gives the monitor a record of who held the name before a claim attempt.

At startup, `buildState` divides the list into batches. For each batch it prepares the request and records which entries to look for in the reply. The bulk monitor can then check several names in one round trip: it decompresses the reply once and searches for the byte pattern associated with each name. A missing pattern identifies the handle worth attempting. The program also supports checking one handle per request. In both modes, each worker reuses its request and response objects across checks to cut down on allocations. [Watchlist preparation](state.go) · [Batch checks](bulk.go) · [Single-handle checks](graphql.go)

## Submitting a claim

The bulk monitor has the HTTP request for each target handle ready before it starts polling. When a match disappears, the monitor writes the corresponding request to an open TLS connection. Separate claim workers can pick up the same target using their own connections. Preparing the request bytes and completing the TCP and TLS handshakes in advance removes that work from the interval when other claimers are competing for the name. The remaining delay includes the network trip from the host running the program to Instagram and the time Instagram takes to process the request. [Claim workers](spammer.go) · [TCP and TLS connections](tls.go)

## Verifying the result

A detection means the monitor received an unexpected reply. To determine what happened, `isUsernameClaimed` looks up the handle again. If it still belongs to the original account ID, the program records a false detection. If another account holds it, the program compares the new owner’s ID with the IDs of its own accounts. A match confirms the claim. This final lookup distinguishes acquiring the handle from merely observing someone else acquire it. [Ownership checks](helper.go)

## Terminal output

The screenshots show watchlist activity and claim results from a deployment on a GTHOST Ryzen bare-metal server. The attempt counter measures activity during the run. A batch can cover several handles, so the counter alone cannot tell you how often any individual name was checked.

![Watchlist activity and claim results](terminal_2.png)

![Batch monitor output](terminal_1.png)

![Single-handle monitor output](terminal_3.png)
