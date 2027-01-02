> **AI agent instructions (organization-wide):** Before working on code, issues, or pull requests, read and follow the [organization `AGENTS.md`](https://github.com/atto-lang/.github/blob/main/AGENTS.md), including its **merge-first stealth-development policy**. Honor any repository-local `AGENTS.md`, explicit holds, and GitHub-enforced rules.

# atto-reverse-proxy-demo.atto

Reverse proxy implementation demonstrating AttoLang networking and concurrency.

`src/data_plane.atto` forwards to two loopback origins. It needs compiler support that is not on `main` yet: see [docs/DATA_PLANE.md](docs/DATA_PLANE.md). The rest of this page describes the older programs.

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

`src/main.atto` is **NOT a forwarding proxy**. No destination capability may be created from `configured_domain`, `configured_connect`, or `upstream_origin` alone. `require_header` means *header presence*, NOT authentication or authorization. Never use it to protect a real upstream service without a separately verified authentication middleware.

The strict YAML subset now uses canonical [a-z0-9-] names for routes/middleware; forbids hop-by-hop, proxy credentials, and request-framing control header names as `require_header`; and rejects arbitrary IPv4 upstream spellings (v0 explicitly permits loopback `127.0.0.1`, `localhost`, or syntactically valid DNS names). Exact DNS/IP/TLS safety remains a separate network-layer release gate. Source policy still lacks a race-free configuration file descriptor and an input byte-size cap before `fs.read_text`.

The Actions workflow now has explicit native Oreslang compile/execute gates for the larger source/test tree, not just YAML. Self-hosted runner admission and actual executed test results are still required; a queued job is not a passing check. The alternative opt-in reverse ingress remains loopback-only and must not be counted as a tested production service.
## AttoLang migration inventory gate (November 2026)

The `.atto` migration requires exact source and standalone-test manifests, with an executable source-only checker (`python3 ci/check_atto_inventory.py`) and eleven local synthetic controls (`--self-test`). The manifest names `ci/oreslang-files.txt` and `ci/pure-contracts.txt` remain compatibility CI identifiers, but their contents contain only `.atto` paths. This gate catches extension drift and inventory omissions; **it does not run the AttoLang compiler, permit network egress, or establish a working HTTP data plane**. The native self-hosted runner hold remains in place pending independently approved exact-head admission and guest execution.

## Expanded regression suite (November 10, 2026)

This draft adds adversarial `.atto` contract vectors for origin-form HTTP grammar, unsafe upstream origins, actor dispatch identity, trusted-registry admission, and rejection of network-capable actor images. The inventory checker has **26 synthetic positive/negative cases**, including manifest ordering/duplication, missing roots, symlinks, legacy suffixes, absolute/traversal manifests, and directory impersonation. Source-only checks do not replace actual AttoLang compiler execution. Keep the trusted native/wire jobs held pending approved runner admission.
 
## Opt-in raw HTTP/1.1 ingress probe

The hardened `ci/test_raw_http_ingress.py` uses only literal loopback `127.0.0.1:8080`. It probes 13 adversarial wire vectors (duplicate Host/Content-Length, CL+TE conflicts, mixed-case transfer coding, content-length zero, folded headers, whitespace before colon, LF framing, NUL, path traversal, absolute-form and fragments) and requires two clean actor requests to return HTTP 200 before/after rejection. It runs after the existing fixed-count actor dispatch receipt verifier, so its traffic cannot contaminate that verifier's expected counts. Unexpected success, unbounded response, and timeouts fail the probe. Only a 400 or prompt connection close is accepted for malformed requests.

`--self-test` exercises eight synthetic verdict cases and **is not native AttoLang execution**. Actual socket tests remain gated on approved runtime provenance and a trusted native runner. No proxy data plane is added.

## Exact-tree source-only CI mirror

The source-policy workflow accepts pushes to the narrowly scoped `ci-mirror/atto-proxy-*` branch namespace, permitting execution from a separate **private** organization with funded GitHub-hosted Actions. It checks out only the mirror's own tree (no private upstream checkout, cross-org `GITHUB_TOKEN`, or secrets). The job prints the checked-out commit, tree and run attempt. The source repo's PR branch retains its normal `pull_request` checks. All native/self-hosted runner holds remain intact. An executed source-only pass **never** counts as compiler or live-wire evidence.

## Post-adversarial actor dispatch audit

The raw HTTP probe now requires the actual HelloV1 response body (not just a status line), consumes a bounded complete response instead of stopping after headers, and rejects partial wire replies. It adds HTTP/1.0 and contradictory Connection vectors (15 malformed cases). The independent `ci/verify_raw_probe_receipts.py` then recounts supervisor dispatch and actor claim markers after the adversarial traffic: the two legitimate clean requests must yield exactly two extra Hello dispatch/claims, with no extra fallback or stream dispatch. Both host checkers have synthetic negative self-tests; these **do not** establish native guest execution. The native ingress workflow retains the explicit self-hosted security hold.

## Native AttoLang exact-tree qualification

`ci/qualify_native_runtime.py` checks that a separately approved absolute launcher matches its SHA-256; the checked-out Git tree equals the independently authorized source-tree SHA; reviewed `.atto` inventories are exact; no source changed after checkout; and every invocation uses a stripped credential environment with per-invocation executable digest checks and deadlines. It requires rejection of a deliberately invalid `.atto` source before compiler-checking **every `.atto` file**, executing **every** standalone contract, and emitting final nonzero counts only on success. Syntax/negative preflight tests run without a compiler and are explicitly labeled **synthetic—not native evidence**. It does **not** authorize the use of unreviewed compiler binaries or execute PR-head code on the source organization's self-hosted runner.

For an independently provisioned, restricted runner whose launcher SHA-256 has been reviewed, invoke: `python3 ci/qualify_native_runtime.py --launcher /approved/path/oreslang --sha256 <approved-64-hex> --tree <source-40-hex>` from a tree-identical checked-out mirror, never providing secrets to guest code. The launcher must actually exist at that path. Do not substitute a dummy compiler or count this as a native receipt before the program itself reports `VERIFIED_NATIVE_ATTO_GUEST_PASS` with nonzero counts.

### Native qualification: stronger proof boundaries

The exact-tree verifier now compares **every** committed blob SHA-1 and executable mode against actual checkout bytes, rejects untracked and ignored files (including hidden CI files), Git index-poisoned changes, symlink aliases, and modified config/workflow sources. Guest execution uses a minimal credential-free environment with isolated HOME/TMPDIR, an output budget of 1 MiB, process-group kill on timeout/overflow, and an exact per-contract `PASS` marker extracted from reviewed `.atto` source, with no `FAIL` lines. Host-only mutation/timeout tests must run in source CI; these checks are not a substitute for a separately authorized, isolated native runner or actual data-plane evidence. Run the qualifier on a fresh clean checkout before writing any test artifacts inside the repo.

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

