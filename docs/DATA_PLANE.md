# Reverse proxy data plane

`src/data_plane.atto` is a reverse proxy for two fixed origins. It is a second program beside
`src/main.atto` and `src/serve_reverse.atto`, which still answer 501 for outside origins. It does not read the
YAML file.

## Status

**Works on all five backends with a compiler from `main`.** It uses the host operations in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/main/language/hosted-http-proxy-v1.md),
which reached `main` of the five compilers on 2027-01-02. Checked on Linux x64 with LLVM `5354cb64`, Cranelift `0cef332c`
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53258972310)), Java `042fa3fa`, Graal `db0e129a` ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53259335849)) and .NET `67d710eb`
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53259335834)): all 20 wire checks pass on each.

The results below are from the earlier run on the compiler branches.

On Linux x64 all 20 wire checks of [proxy-lab](https://github.com/atto-lang/atto-platform-conformance/tree/main/tools/proxy-lab)
pass on LLVM, Cranelift, .NET, Java and Graal ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53211102768)).
In the same run the worker was replaced while 64 clients were loading the proxy, on all five backends, with no failed
request and no lost connection. .NET can do this only on its JIT, because a NativeAOT program cannot load code. It was
tested with 1 KiB bodies, the others also with 64 KiB.

Commits of this run: Cranelift `5aac6142`, .NET `daa83d87`, Java `3c5bcb45`, Graal `89a57de1`, and LLVM `76561f7e`, which
is the proxy branch plus [atto-source.llvm #2940](https://github.com/atto-lang/atto-source.llvm/pull/2940). Cranelift programs use the same
LLVM runtime.

## Speed

Measured on a shared 4-core Linux runner with 64 clients, median of three rounds, no errors ([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53211102768)).
The load program and the origins run on the same machine, so compare only numbers from this table.

| Proxy | 1 KiB, requests/s | 64 KiB, requests/s |
|---|--:|--:|
| nginx, 4 workers | 88,835 | 29,190 |
| Pingora, 4 threads | 67,136 | 23,464 |
| Cranelift | 53,451 | 30,397 |
| LLVM | 52,703 | 30,436 |
| Java | 35,123 | 21,524 |
| .NET | 32,994 | 21,049 |
| Graal | 29,331 | 19,354 |

LLVM and Cranelift are 30% ahead of Pingora for 64 KiB bodies and reach about 80% of it for 1 KiB. Small responses are
the open gap, because the cost per request dominates there.

## What it does

| Path | Origin |
|---|---|
| `/a/...` | `127.0.0.1:18181` |
| `/b/...` | `127.0.0.1:18182` |
| anything else | the two in turn |

It listens on `127.0.0.1:18180` with 128 pooled worker actors and keeps up to 64 connections open per
origin. The source chooses the origin and the headers. The runtime copies the bytes, so no body byte becomes an
Atto value.

- Request and response bodies are streamed. A slow client slows the read from the origin.
- Hop-by-hop headers, and every header that `Connection` names, are dropped both ways.
- `X-Forwarded-Host`, `X-Forwarded-Proto` and `Via` are set by the source and replace what the client sent.
- An origin that fails before the response starts gives 502. One that fails later closes the client
  connection, so a cut body cannot look complete.
- A failed request is never repeated.

## Limits

No TLS, HTTP/2, caching, health checks or configuration file. Keep it on loopback.

## Changing the code while it runs

Every response carries `X-Proxy-Version`. A hot upgrade replaces the whole `ReverseWorker` actor. The
turn is kept by the accept loop, so balancing carries on. A worker switches only when it has no receive running, so responses in
progress finish on the code that started them.
