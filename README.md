# Instagram Username Autoclaimer

I built this Go program to watch Instagram usernames and try to claim one when its owner changes it. A handle is the unique `@name` people type to find or mention an account. A short word is easy to remember. A name that matches a brand or someone's identity across platforms can be worth more to them than a dozen close variations. On Instagram, only one account can hold that exact spelling at a time.

That makes a release a race. Two people can watch the same handle, notice the same change, and get different results. One monitor may have checked the name a moment earlier. The other may already have its request ready and a shorter network round trip. I cared about two different timings here: how long a change goes unnoticed, and how much work is left once the program sees it. A high request count alone tells you very little about the second one.

## Watching a list without rebuilding it on every pass

The watchlist pairs each username with the last account ID seen using it. The name can move while the ID still identifies the original account. In [state.go](state.go), `buildState` splits those pairs into parallel slices, groups the indexes into batches, and prepares the request data and expected response patterns. An index ties all of that back to the same handle.

[bulk.go](bulk.go) shows what that buys on a busy loop. A worker takes a batch index, uses its prepared body, decompresses the response, then checks the returned bytes for each expected match. Several handles can share one round trip. The tradeoff is that a larger response takes more work to decompress and scan. [graphql.go](graphql.go) also has a single-handle path. The workers allocate their fasthttp request and response objects before the loop and reuse them on subsequent checks, reducing the allocation work Go has to clean up.

## What happens when a name appears to move

In the default bulk monitor, a missing match triggers an attempt. The monitor selects the prepared HTTP request for that handle and writes it to an existing TLS connection. It also exposes that request to the claim workers in [spammer.go](spammer.go). Those goroutines already have their own connections and buffered readers. They can pick up the target without waiting for the monitor to finish its ownership lookup.

[tls.go](tls.go) shows the difference between starting a connection and using one. Opening TCP, completing the TLS handshake, and warming the connection all happen before the claim write. The code enables TCP keepalive and sets `TCP_NODELAY` on the socket. Preparing the HTTP bytes ahead of time also removes request formatting from that write. The server still matters: the process has to get CPU time, the packet has to reach Instagram, and Instagram has to accept the change. A warm socket saves setup time. It can't guarantee the handle.

## How a claim gets counted

A missing match is enough to try. Counting a win takes stronger evidence. In [helper.go](helper.go), `isUsernameClaimed` looks up the handle again and compares the resulting ID with the saved one. If the same account still owns it, the program logs a false detection. If ownership changed, it checks whether the new ID belongs to one of its own accounts before logging a successful claim. This is why the terminal can show plenty of attempts and detections without the confirmed claim count moving.

## Terminal output

Monitoring a watchlist:

![Username changes and claim results](terminal_2.png)

Batch and single-check examples:

![Batch monitor output](terminal_1.png)

![Single-check output](terminal_3.png)

The deployment shown used a GTHOST bare-metal Ryzen server. The counters show what the program observed during a run. Measuring end-to-end claim latency would also require timestamps for the release, detection, and accepted change.
