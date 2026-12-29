> **AI agent instructions (organization-wide):** Before working on code, issues, or pull requests, read and follow the [organization `AGENTS.md`](https://github.com/atto-lang/.github/blob/main/AGENTS.md), including its **merge-first stealth-development policy**. Honor any repository-local `AGENTS.md`, explicit holds, and GitHub-enforced rules.

# atto-reverse-proxy-demo.atto

Reverse proxy implementation demonstrating AttoLang networking and concurrency.

## Naming migration and language authority

This repository is maintained at [atto-lang/atto-reverse-proxy-demo.atto](https://github.com/atto-lang/atto-reverse-proxy-demo.atto); use `https://github.com/atto-lang/atto-reverse-proxy-demo.atto.git` for Git remotes and canonical `.atto` source examples. The normative language contract is [atto-spec](https://github.com/atto-lang/atto-spec), with executable guest evidence tracked by [atto-platform-conformance](https://github.com/atto-lang/atto-platform-conformance). Follow current ownership, borrowing, effects, actor, and syntax rules there; do not infer implemented features from a README or unexecuted CI.

## Demonstration focus

Reverse proxy routing, forwarding, and connection lifecycle.

## Running the example

Inspect the checked-in source, project manifest, and workflows for supported compiler backends and actual run commands. Source files use the intended `.atto` extension for AttoLang; backend support must be confirmed rather than presumed.

The typed HTTP header enum refactor is staged in `src/header_policy.ores`.
See [the header-enum design and release gates](docs/HTTP_HEADER_ENUM.md);
nominal enum compiler support is still unverified and this is not a release.

## Native verification gate

The legacy [`.github/workflows/native-contracts.yml`](.github/workflows/native-contracts.yml) is **retired and deliberately fails closed**; it is not an active native compiler qualification. The proposed [trusted frozen-source workflow](.github/workflows/trusted-frozen-reverse-native.yml) is manual on independently protected `main` only and pins an older, frozen source tree; it **does not qualify this integration candidate**. The separate [actor ingress wire workflow](.github/workflows/actor-ingress-wire.yml) also requires protected `main`, a selected-workflow trusted runner group, and a root-owned approved runtime manifest. See [`docs/NATIVE_VALIDATION.md`](docs/NATIVE_VALIDATION.md) and [`docs/STACK_INTEGRATION_REVIEW_20261031.md`](docs/STACK_INTEGRATION_REVIEW_20261031.md). No executed native compiler or TCP proof exists for this PR; zero-step jobs are runner admission failures.

## Expected verification



`src/serve_reverse.ores` is an **experimental loopback-only** Java/Graal HTTP/1.1 entrypoint, not a production proxy. It loads `ores_proxy_conf_yaml` once, applies strict routes and declarative middleware, and bounds pooled actors to 100: 50 `HelloV1`, 25 `StreamV1`, and 25 unavailable-upstream handlers. A trusted supervisor registry admits only `hello-v1` (200 local response) and `stream-v1` (200 streamed response); an unregistered YAML actor image fails binding with 503. External HTTP and `pool://` upstreams return 501 because safe outbound transport is not implemented. No off-process forwarding is performed.

Examples should document their dependencies, expected output, negative/error cases, and exact compiler/runtime versions used to verify execution. Host-side tests do not establish AttoLang guest execution.

## Status

`src/serve_reverse.ores` is an **experimental loopback-only** Java/Graal HTTP/1.1 entrypoint, not a production proxy. It loads `ores_proxy_conf_yaml` once, applies strict routes and declarative middleware, and bounds pooled actors to 100: 50 `HelloV1`, 25 `StreamV1`, and 25 unavailable-upstream handlers. A trusted supervisor registry admits only `hello-v1` (200 local response) and `stream-v1` (200 streamed response); an unregistered YAML actor image fails binding with 503. External HTTP and `pool://` upstreams return 501 because safe outbound transport is not implemented. No off-process forwarding is performed.

`tests/ingress_tcp_smoke.ores` covers earlier native TCP ingress paths. `tests/actor_ingress_tcp_smoke.ores` additionally checks the local actor response (200), streamed actor body (200), unavailable upstream (501), missing required header (403), and unregistered code image (503). These are native Oreslang integration candidates requiring a separately launched loopback listener and scoped network capabilities; no current-head native execution has been verified.

`src/proxy_wire.ores`, `src/header_policy.ores`, `tests/wire_contract.ores`, and `tests/header_policy_contract.ores` define further strict HTTP request-target and safe-header predicates with separate native Oreslang contract tests. They do **not** implement full HTTP parsing or copying and never grant outbound network authority. Read `docs/WIRE_AND_INGRESS.md` for the release blockers.

## Security audit (reverse, October 22, 2026)

The runtime is **NOT a forwarding proxy**. No destination capability may be created from `configured_domain`, `configured_connect`, or `upstream_origin` alone. `require_header` means *header presence*, NOT authentication or authorization. Never use it to protect a real upstream service without a separately verified authentication middleware.

The strict YAML subset now uses canonical [a-z0-9-] names for routes/middleware; forbids hop-by-hop, proxy credentials, and request-framing control header names as `require_header`; and rejects arbitrary IPv4 upstream spellings (v0 explicitly permits loopback `127.0.0.1`, `localhost`, or syntactically valid DNS names). Exact DNS/IP/TLS safety remains a separate network-layer release gate. Source policy still lacks a race-free configuration file descriptor and an input byte-size cap before `fs.read_text`.

The Actions workflow now has explicit native Oreslang compile/execute gates for the larger source/test tree, not just YAML. Self-hosted runner admission and actual executed test results are still required; a queued job is not a passing check. The alternative opt-in reverse ingress remains loopback-only and must not be counted as a tested production service.
## Performance laboratory

See [bench/README.md](bench/README.md) for correctness-gated NGINX/HAProxy baselines, latency/throughput sweeps, provenance and native Oreslang policy workloads. Forwarding and CONNECT remain explicitly blocked until actual Oreslang transport gates pass.

Native Oreslang compile/execute gates for the larger source/test tree are provided by the trusted-frozen workflow, not by PR-head execution. The legacy PR-head native workflow is retired fail-closed (`native-contracts.yml`); self-hosted runner admission and actual executed test results are still required; a queued job is not a passing check. The alternative opt-in reverse ingress remains loopback-only and must not be counted as a tested production service.

- [AttoLang](https://github.com/atto-lang)
- [Specification](https://github.com/atto-lang/atto-spec)
- [Platform conformance](https://github.com/atto-lang/atto-platform-conformance)

## Repository ownership and contribution routing

**Belongs here:** An AttoLang reverse proxy demonstration with upstream selection, request forwarding, retries and graceful upstream failover.

**Belongs elsewhere:** Outbound forward proxy demonstration in atto-forward-proxy-demo.atto, general routing in atto-http-routing and production hosting in atto-co.

**Security and portability boundary:** Authenticate ingress where needed, bound requests and retries, defend header confusion/request smuggling, isolate upstream credentials and test cancel-vs-close.

AttoLang is the canonical project name; new source, examples and documentation use `.atto` and the `atto-lang` repository organization. This README defines scope, not feature readiness.

**Acceptance:** name exact source SHA/tree, runtime/toolchain, positive and negative checks and execution receipt before claiming support. Host-only tests and empty CI steps do not prove guest execution.

## Legacy migration provenance and gates

The original `ores-truffle-oreslang/oreslang-reverse-proxy-demo.ores` repository is archived; the current AttoLang repository has a separate numeric GitHub ID. Historical `.ores` files and CLI/package names are compatibility history, not evidence of current `.atto` execution. Reverse proxy routing/security policy and isolation acceptance belong here; production load balancing/control planes and unsupported full-forwarding claims do not.

[atto-lang](https://github.com/atto-lang) owns language, portable libraries, runtime/compiler contracts and demos; [atto-co](https://github.com/atto-co) owns managed production services, tenancy, billing and deployment. Any future original-ID transfer or commercial carve-out requires separate owner approval and security review. Inventory exact SHA/tree, numeric ID, protections, permissions, PRs, releases, packages, dependencies, runners, secrets, applications, webhooks, Pages and rollback owner; verify preservation and retest references after an actual transfer. Never mirror private code without authorization. Zero-step jobs are NOT_EXECUTED; host-only checks do not establish compiled guest execution or production networking behavior.

