# Reverse proxy data plane

`src/data_plane.atto` is a reverse proxy for two fixed origins. It is a second program beside
`src/main.atto` and `src/serve_reverse.atto`, which still answer 501 for outside origins. It does not read the
YAML file.

## Status

**Not yet runnable with a compiler from `main`.** The program uses host operations proposed in
[atto-spec `language/hosted-http-proxy-v1.md`](https://github.com/atto-lang/atto-spec/blob/docs/hosted-http-proxy-20270101/language/hosted-http-proxy-v1.md).
Support is being added on the `feat/proxy-data-path-20270101` branches of the LLVM, Cranelift, .NET,
Graal and Java compilers. Until a wire run on a backend is recorded here, treat that backend as unproven.

## What it does

| Path | Origin |
|---|---|
| `/a/...` | `127.0.0.1:18181` |
| `/b/...` | `127.0.0.1:18182` |
| anything else | each worker alternates between the two |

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

Every response carries `X-Proxy-Version`. A hot upgrade replaces the whole `ReverseWorker` actor and keeps
its state, here the turn counter. A worker switches only when it has no receive running, so responses in
progress finish on the code that started them.
