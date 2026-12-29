# Exact-head AttoLang real-wire actor ingress acceptance

This is an *executable regression gate*, not an assertion of a successful run.
Use the native AttoLang launcher supplied by the trusted isolated
`oreslang-jdk25` GitHub Actions runner. Workflow:
`.github/workflows/actor-ingress-wire.yml`.


The candidate workflow is **manual-dispatch only from protected main**;
it does not accept PR-head source on a trusted self-hosted runner. A
source-free hosted preflight validates the live private repository
identity, current protected-`main` commit, and effective GitHub rules:
independent approval, stale-review dismissal, last-push approval,
resolved conversations, at least one required status check, and protections
against force-pushes and branch deletion. The native job repeats those live
checks before running guest code, because the protected branch's settings
may change after the hosted job passes. An independent administrator
must also restrict `oreslang-trusted-native` to this specifically approved
workflow, verify review/no-bypass settings, and approve the root-owned
`/opt/oreslang-approved/oreslang-runtime` runtime manifest. Neither
`main` branch protection nor runner provisioning is presently verified.

If those gates eventually pass, the job checks out the exact protected-main
commit, records its Git tree and the Oreslang runtime manifest plus launcher
digest, validates the embedded JDK25, checks both Oreslang programs, and
launches `src/serve_reverse.ores` in a subprocess on
`127.0.0.1:8080`, and calls `tests/actor_ingress_tcp_smoke.ores` as a
separate native Oreslang client. The client checks:
- HTTP 200 for the allowlisted statically compiled local Oreslang actor service, plus a separate streaming actor response with chunked HTTP/1.1 transfer framing, no conflicting Content-Length, both text body stages in order, and a terminal zero-length chunk

- HTTP 501 for an admitted but unimplemented outbound HTTP upstream
- HTTP 405 with an empty response body for HEAD on local actor and fallback upstream routes, before route or actor dispatch; the demo has no proven HEAD metadata/response-body suppression contract
- Raw-framing negative vectors (zero/empty Content-Length, conflicting duplicate Content-Length, Content-Length plus Transfer-Encoding, duplicate Host, mixed-case Transfer-Encoding) require HTTP 400 or a transport-initiated close, **never** local actor dispatch; a subsequent clean GET must still receive HTTP 200. The guest's scalar `exchange.header()` cannot itself validate duplicate raw fields, so these remain transport-level acceptance requirements until native execution proves them
- HTTP 400, or transport-initiated connection close, for actor GET requests declaring `Content-Length: 1` or `Transfer-Encoding: chunked`; source-level body-framing denial runs before route selection and actor dispatch
- HTTP 403 when the configured presence-check middleware fails
- HTTP 400 for a percent-encoded noncanonical traversal target and HTTP 404 for an unconfigured route, each tested through a separate loopback TCP connection
- Four clients that send a complete streaming request and immediately close their TCP connections, followed by a fresh local actor-service request that must still return HTTP 200

The trusted-native wire workflow is prepared to check fixed
`ORES_PROXY_TEST_DISPATCH_*` markers immediately before supervisor
handoff and separate `ORES_PROXY_TEST_CLAIM_*` markers emitted inside each
actor's receive handler **after** `http.claim`. Exactly three Hello
dispatches and three Hello claims, plus one fallback dispatch and one fallback
claim, are required. Streaming dispatches may range from one to five; at
least one stream must be claimed, and claims cannot exceed dispatches because
four abandoned streaming clients can cancel before actor claim. Unknown
receipt markers, extra/missing claims, symlinked logs, and logs over 1 MiB
are rejected by a source-free verifier with **24 synthetic test cases**.
The verifier also rejects an actor claim appearing before its corresponding
supervisor dispatch in the observed log, even if final counts match. This is
a log-order invariant, not a unique-request or cancellation proof.

**Markers prove the code reached the point after claim if the native job
actually runs and produces the receipts. They do not prove task retirement,
response teardown, quiescence, or physical resource reclamation. No native
guest execution has yet been verified.**

The disconnect sequence is **listener survivability evidence only** if it executes: it cannot prove that the abandoned stream's task was cancelled at a specific linearization point or that a receiver/state loan was physically retired. Those claims require actor-local continuation accounting, an observable quiescence barrier, scheduler/task-retirement instrumentation, and explicit bounded-retirement tests; none is present in this fixture.


The server receives `ores_proxy_conf_yaml` containing the canonical
absolute `config/worker-example.yaml` path; the runner only grants its
single configuration file as filesystem read authority, one named env variable
and loopback TCP port 8080. There is no `--allow-all` or remote outbound
network grant. All application and test code is native AttoLang; minimal Bash
is GitHub Actions process orchestration only, not a deployed proxy script.

Source uses the documented `handler.dispatch(rt borrow mut exchange)`
single-owner exchange handoff. The bounded readiness loop and EXIT cleanup
ensure the test fails explicitly instead of silently passing when the server
never starts. If runner admission is queued, **no program has executed**.

The native wire client explicitly separates headers from body and validates the chunk-size lines and CRLF boundaries for the two supported adapter shapes: one coalesced 0x14 (20-byte) chunk, or two stage-aligned 0x0a (10-byte) chunks. It requires the exact `stage-one\nstage-two\n` payload, a zero-length terminal chunk, an empty trailer section and EOF with no trailing bytes. The source-free Python model executes positive and malformed synthetic vectors for those same shapes; it is **not** a live AttoLang result. The native client accepts only exact size, payload, boundary and terminal lines (with at most the line API's single trailing CR); it does not trim or accept surrounding whitespace. It remains line-oriented and is **not** a general binary-safe RFC 9112 chunk parser: arbitrary chunk segmentation, trailers and chunk extensions are intentionally outside this narrow fixture contract.

The streaming proof exercises the existing server-side `exchange.start/write/finish` guest API and a separate native AttoLang TCP client. It does not turn the Java host-only outbound HTTP proof into a guest API. The test **does not** validate remote upstream HTTP streaming, authenticating
CONNECT, content framing under malicious inputs, true GraalVM AOT, or LLVM.
These remain separate transport acceptance gates. In particular, the
package-private Java host-only proof in `oreslang-source.java` PR #1943
does not make an AttoLang guest outbound request API available.

See `docs/WORKER_PARITY.md` for future HAProxy/NGINX/workerd goals.

## Security of the execution control plane

The previous actor-ingress workflow admitted same-repository `pull_request`
events on a generic self-hosted runner, even though the source remained
unreviewed and `main` was not protected. This is **not** an acceptable native
runner boundary for private source. The current PR removes that admission path,
requires `workflow_dispatch` on protected main, checks live private-repository identity, effective review/status/branch
integrity rules and the exact default-branch SHA before allocating a native
runner, and uses the approved `oreslang-trusted-native` runner group rather
than the default pool. A second live governance check on the native job
detects configuration drift before invoking any Oreslang guest code. The
effective-rules API does **not** prove the absence of administrator or
organization bypass exceptions; an independent administrator must verify
those privileges and the selected-workflow runner-group restriction.

The native step requires an unprivileged runner, root-owned and
non-group/world-writable runtime files, no symlinks or special objects, a
complete runtime manifest digest supplied by an administrator, embedded JDK25,
and an approved launcher SHA-256. Server and client invocation use the
digest-and-manifest checking wrapper. This is a **proposed** gate, not evidence
that the workflow has passed, that every runtime race has been eliminated,
or that the protected-main governance is configured.

The serving guest still uses the pre-migration `define isoactor` /
`receive(ActorMail<String>)` syntax. A compiler-backed migration to
`define isolated actor`, explicit `state` and `handle_state` with
`critical` state mutations is outstanding. Do not claim verified guest
syntax until an exact-head compiler check actually executes.

### Physical source-checkout identity gate

After the native runner rechecks private protected-main governance **before
checkout**, the pinned checkout is audited before any compiler invocation.
The check uses explicit `--git-dir` and `--work-tree` paths for the actual
job workspace and clears ambient Git object/index/repository routing variables.
The checkout's Git directory must be real, not a symbolic link.

Acceptance requires the exact `github.sha` HEAD, a canonical 40-hex tree
identity, identical index and tracked worktree contents, and **zero** extra
untracked files, including ignored files. `core.filemode=true` ensures
executable-bit changes are not hidden by runner Git configuration. A separate
frozen runtime manifest and launcher digest gate follows this source audit.

A local hermetic Git test on October 31, 2026 accepted the clean checkout and
an invocation with poisoned ambient Git routing, and rejected dirty tracked
bytes, staged modifications, ignored/untracked files, and chmod drift. These
checks only prove the standalone Bash identity predicate on a synthetic Git
repository. They are **not** a successful GitHub workflow run, native Oreslang
compile, or on-wire proxy receipt.

### Acceptance evidence ledger

- Admission: hosted preflight job has **nonzero steps** and binds current
  protected-main SHA; a missing hosted runner is NOT_EXECUTED.
- Native: runner-group access and manifest approvals are independently
  reviewed, nonzero steps prove approved JDK and launcher, and both programs
  compile at that exact SHA.
- Loopback: native server reaches readiness, the native client verifies
  authorized HTTP 200, denied HTTP 403, unimplemented HTTP 501, invalid
  HTTP 400, unknown HTTP 404, and bounded streaming receipts.
- Security: stale actor receipts, true cancellation/retirement, DNS-to-dial
  integrity, off-host upstream forwarding and CONNECT remain **not proven**
  by this local actor test.

## Source-free Bash audit and CI integration

This draft now replaces the obsolete Python source-only checker and legacy
native-workflow provenance tests with `ci/sourcefree_proxy_audit.sh` and
`ci/test_workflow_admission.sh`. The former defines 62 authored static
assertions plus complete reviewed source/contract inventory and lexical
C0/DEL checks; the latter defines nine adverse workflow mutations. These
assertions preserve critical actor-receipt, header, middleware, route, and
loopback constraints, but are **not** byte-for-byte or semantic replacements
for every historical Python assertion. Guest compiler and transport proof
remain separate mandatory gates.

`.github/workflows/sourcefree-proxy-security.yml` now uses Bash on a
GitHub-hosted `ubuntu-24.04` runner only. Its same-repository PR, manual-main,
and exact actor-branch push triggers require a pinned event checkout and
no privileged native runner. The committed branch has no tracked `.py`,
`.pyi`, or `.ipynb` files. This is compatible with the Python-source
prohibition in reverse control-plane PR #20.

PR #22 still targets the earlier actor-ingress feature branch rather than
`main`. The current `.github/workflows/native-contracts.yml` Git blob is
identical in #20 and #22 (`4f167ddefc97fcead03723f6b7f109663040942e`).
The source-only Bash audit and the protected-main native workflow are
complementary, but merging/rebasing stacked branches must preserve the
exact source inventories and rerun all checks on the new resulting head.

**Evidence:** source inspection and exact-tree/manifest comparisons only.
GitHub run #41228083823 failed with no reported executed steps, so the new
Bash suite is **NOT_EXECUTED** in Actions. No Oreslang compilation, HTTP
wire verification, approval, or merge readiness follows from the static
source-policy reconciliation.

## Exact checkout integrity: ignored files and index flags

The hosted source audit now invokes `ci/source_checkout_integrity.sh`
before inspecting Oreslang source. The gate independently scans ordinary
untracked files (`git ls-files --others --exclude-standard`) **and**
ignored untracked files (`git ls-files --others --ignored
--exclude-standard`). Git's plain `--others` command already includes
ignored files without exclusion options; this explicit split prevents a
future addition of `--exclude-standard` from silently narrowing coverage.

The same gate pins the real worktree and HEAD, rejects staged/unstaged
changes and executable mode drift, and rejects index entries carrying
`skip-worktree` or `assume-unchanged` flags that can hide changes from
normal Git diff inspections. Git source and index listings must complete
successfully; failures do not become empty pass conditions. Tracked
Python-source extensions are rejected.

### Host-only executed evidence (31 October 2026)

- `ci/test_source_checkout_integrity.sh`: **13/13 cases passed**
  in a disposable synthetic Git repository (clean, empty Git env,
  untracked ordinary and ignored files, dirty tracked bytes,
  staged changes, filemode-off chmod drift, untracked symlink,
  skip-worktree and assume-unchanged, wrong HEAD, poisoned Git routing,
  tracked Python). Both committed Bash blobs were verified to match the
  locally executed files using Git blob SHA.
- `ci/test_workflow_admission.sh`: **9/9 negative mutations passed**
  on a synthetic workflow fixture. The mutated PR trigger was inserted
  into the actual `on:` mapping; the test checks other downgrade
  attempts involving ref protection, runtime digest, runner group,
  hosted dependency and loopback permission.
- Remote, exact-head GitHub content inspection: **62/62 authored**
  source-structure assertions present; the reviewed manifests match
  **38** Oreslang source/test files and **17** standalone pure contract
  files. This is static inspection, **not** a Bash process exit receipt.

The complete source-free audit still needs to execute on the exact PR
checkout in GitHub Actions; runner admission has remained blocked. None
of these host-only results proves Oreslang compilation, network behavior,
branch protection, independent review, or merge readiness.
