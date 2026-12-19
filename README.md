# DNS Resolver

A Go command-line tool that resolves a hostname to an IPv4 address. It builds DNS packets by hand, sends them over UDP, and prints each nameserver it queries. You can follow a lookup from the DNS root to the server that supplies the answer.

## Run a lookup

Use Go 1.23 or newer on a network that allows direct DNS queries over UDP port 53.

```sh
git clone https://github.com/Khush-Ojha/DNS-Resolver.git
cd DNS-Resolver
go run main.go google.com
```

Pass a bare hostname without a URL scheme, path, or trailing dot. A successful run ends with a `FINAL RESULT` line and the elapsed time.

## Read the trace

Here is one run, with the timing omitted. The servers and answer can change.

```text
Querying 198.41.0.4 for google.com...
Querying 192.41.162.30 for google.com...
Querying 216.239.34.10 for google.com...

FINAL RESULT: google.com -> 192.178.177.139
```

| Server | What the resolver learned |
| --- | --- |
| Root · `198.41.0.4` | Where to ask about `.com` |
| Registry · `192.41.162.30` | Where to ask about `google.com` |
| Authoritative · `216.239.34.10` | An IPv4 address for `google.com` |

If a server answers with a `CNAME`, the resolver starts again at the root with the alias target. Try `go run main.go www.facebook.com`. The screenshots below show earlier runs, including an alias that required a second trip through the hierarchy.

<details>
<summary>See the original terminal traces</summary>

![Root, .com, and authoritative queries for google.com](images/Screenshot%202026-01-01%20231006.png)

![The resolver follows a CNAME for www.facebook.com and restarts at the root](images/Screenshot%202026-01-02%20092158.png)

</details>

## How it works

- **Packets.** [The DNS codec](dns/message.go#L41) encodes an A-record question in network byte order. Its [name decoder](dns/message.go#L171) follows compression pointers in replies.
- **Referrals.** [The lookup loop](main.go#L70) uses the first IPv4 address in the additional records when the reply includes an authority section. It stops if it cannot find a usable address. It does not look up a missing nameserver address separately.
- **Caching.** [The cache](main.go#L24) serves an address until its record’s time to live (TTL) expires. Each command performs one lookup and exits, so each run starts with an empty cache.

The [cache test and reproduction steps](https://github.com/Khush-Ojha/Khush-Ojha/blob/2a764b0c1640a0f2245a8a3c5f0cf9955e82a0f3/evidence/README.md#dns-cache) check a miss, a hit, and an expired entry in one process.

## Troubleshooting

Each [UDP read](main.go#L134) has a two-second deadline. If the first query times out while your browser still works, check whether your network permits direct queries to `198.41.0.4`. This resolver sends its own packets instead of using the system DNS service.
