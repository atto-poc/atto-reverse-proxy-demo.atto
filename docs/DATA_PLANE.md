# Reverse proxy data plane

`src/data_plane.atto` is a reverse proxy for two fixed origins. It is a second program beside
`src/main.atto` and `src/serve_reverse.atto`, which still answer 501 for outside origins. It does not read the
YAML file.

## Status

**Works on all five backends, but not yet with a compiler from `main`.** It needs the host operations in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/docs/hosted-http-proxy-20270101/language/hosted-http-proxy-v1.md),
which are on the `feat/proxy-data-path-20270101` branches of the five compilers.

On Linux x64 all 20 wire checks of [proxy-lab](https://github.com/atto-lang/atto-platform-conformance/tree/feat/proxy-lab-20270101/tools/proxy-lab)
pass on LLVM, Cranelift, .NET, Java and Graal
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53197425319); that run is marked failed because its later speed step had a script error).
The worker was also replaced while 64 clients were loading the proxy, on all five backends, with no failed request and
no lost connection (Cranelift, .NET, Java and Graal on Linux, LLVM on macOS). .NET can do this only on its JIT, because
a NativeAOT program cannot load code.

The commits of this run: LLVM `ebc42963`, Cranelift `5aac6142`, .NET `daa83d87`, Java `ab0695f7`, Graal `5064d2b5`.

## Speed

Measured on a shared 4-core Linux runner with 64 clients, median of three rounds, no errors
([run](https://github.com/the1mills/atto-ci-mirror-test/actions/runs/53203700151)). The load program and the origins run on the same machine, so compare only numbers
from this table.

| Proxy | 1 KiB, requests/s | 64 KiB, requests/s |
|---|--:|--:|
| nginx, 4 workers | 87,045 | 29,921 |
| Pingora, 4 threads | 65,403 | 24,647 |
| LLVM | 45,869 | 28,285 |
| Cranelift | 44,848 | 28,413 |
| Java | 36,788 | 23,541 |
| .NET | 33,065 | 22,805 |
| Graal | 31,802 | 20,220 |

LLVM and Cranelift are ahead of Pingora for 64 KiB bodies and reach about 70% of it for 1 KiB. Small responses are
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
