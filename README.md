> **AI agent instructions (organization-wide):** Before working on code, issues, or pull requests, read and follow the [organization `AGENTS.md`](https://github.com/atto-lang/.github/blob/main/AGENTS.md), including its **merge-first stealth-development policy**. Honor any repository-local `AGENTS.md`, explicit holds, and GitHub-enforced rules.

# atto-reverse-proxy-demo.atto

Reverse proxy implementation demonstrating AttoLang networking and concurrency.

## Naming migration and language authority

This repository is maintained at [atto-lang/atto-reverse-proxy-demo.atto](https://github.com/atto-lang/atto-reverse-proxy-demo.atto); use `https://github.com/atto-lang/atto-reverse-proxy-demo.atto.git` for Git remotes and canonical `.atto` source examples. The normative language contract is [atto-spec](https://github.com/atto-lang/atto-spec), with executable guest evidence tracked by [atto-platform-conformance](https://github.com/atto-lang/atto-platform-conformance). Follow current ownership, borrowing, effects, actor, and syntax rules there; do not infer implemented features from a README or unexecuted CI.

## Demonstration focus

Reverse proxy routing, forwarding, and connection lifecycle.

## Running the example

Inspect the checked-in source, project manifest, and workflows for supported compiler backends and actual run commands. Source files use the intended `.atto` extension for AttoLang; backend support must be confirmed rather than presumed.

## Expected verification

Examples should document their dependencies, expected output, negative/error cases, and exact compiler/runtime versions used to verify execution. Host-side tests do not establish AttoLang guest execution.

## Status

`src/serve_reverse.ores` is a separate **experimental** Java/Graal HTTP/1.1 entrypoint. It reads the YAML path from `ores_proxy_conf_yaml` exactly once, accepts only loopback port 8080, matches routes, and applies declarative `deny` / `require_header` middleware. The bounded 100-actor demonstration budget is split between a statically trusted local `HelloV1` actor pool and the unavailable-upstream pool. Only the exact trusted registry entry `hello-v1` may dispatch locally and return 200; arbitrary actor targets and all external HTTP upstreams remain unavailable/501 because there is no safe status/header/binary-stream-preserving upstream client. It does not forward any request off-process. Pool references remain declarative and return 501; no upstream socket is opened.

`tests/ingress_tcp_smoke.ores` is a **native Oreslang** TCP test client for the older ingress-only paths. `tests/actor_ingress_tcp_smoke.ores` separately covers the local actor-service candidate (200 local actor, 501 external upstream, 403 denied) while the experimental ingress is listening. Neither TCP client is executed by CI today. The application and test client both require explicitly scoped Oreslang network capabilities. These tests have not yet been executed on the current PR head; treat the 400 path test as an open semantic gate until real wire evidence exists.

`src/proxy_wire.ores`, `src/header_policy.ores`, `tests/wire_contract.ores`, and `tests/header_policy_contract.ores` define further strict HTTP request-target and safe-header predicates with separate native Oreslang contract tests. They do **not** implement full HTTP parsing or copying and never grant outbound network authority. Read `docs/WIRE_AND_INGRESS.md` for the release blockers.

## Security audit (reverse, October 22, 2026)

The runtime is **NOT a forwarding proxy**. No destination capability may be created from `configured_domain`, `configured_connect`, or `upstream_origin` alone. `require_header` means *header presence*, NOT authentication or authorization. Never use it to protect a real upstream service without a separately verified authentication middleware.

The strict YAML subset now uses canonical [a-z0-9-] names for routes/middleware; forbids hop-by-hop, proxy credentials, and request-framing control header names as `require_header`; and rejects arbitrary IPv4 upstream spellings (v0 explicitly permits loopback `127.0.0.1`, `localhost`, or syntactically valid DNS names). Exact DNS/IP/TLS safety remains a separate network-layer release gate. Source policy still lacks a race-free configuration file descriptor and an input byte-size cap before `fs.read_text`.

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
