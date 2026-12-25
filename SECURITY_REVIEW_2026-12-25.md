# ARTEX Security Review

**Date:** 25 December 2026
**Reviewed:** upstream `BaaRai/ARTEX` at commit `339f198194df27b00d531078933fd82bae8f85b7` (main, 25 Dec 2026).
**Why this commit:** the folder you downloaded is `ARTEX-main`. GitHub names a ZIP after the
repository, and only upstream is spelled `ARTEX` (your fork `mdutton27/artex` is lowercase and
is more than 50 commits behind). If your download predates 25 Dec, the differences are small
relative to this review's conclusions, but re-check the "Verify your copy" section below.

## Verdict

**Safe to build and run, with the caveats below.** No malicious, deceptive or hidden behaviour was
found. The code does what the README says: a self-hosted, LLM-driven penetration-testing platform
(AGPL-3.0, community continuation of Autumn-27's ARTEX, maintained by BaaRai). It is an
*offensive-security* tool by design and must only be pointed at systems you own or are authorised
to test.

Hardening quality is unusually high for an open-source project of this size (about 249K lines of
Go plus a Next.js UI): fail-closed route permissions, AES-256-GCM secrets with AAD, constant-time
comparisons, digest-pinned base images and CI actions, SSRF guards that re-validate at dial time,
executor privilege drop to uid 10001 with a start-up self-test, `os.Root`-confined file tools,
Landlock on sandbox workers, and a candid SECURITY.md that documents its own residual risks.

## What was checked

| Area | Method | Result |
|---|---|---|
| Malicious / hidden behaviour | Grep sweep of all hosts, IPs, encoded blobs, eval, curl-pipe-sh, persistence, credential paths; read of every install/start/build script, Dockerfiles, CI workflows, `telemetry/`, `cmd/*`, skills | Clean. All egress is to operator-configured endpoints or explicitly opt-in |
| Supply chain | `go mod verify`, inspection of the `norma` replace directive and its module source, `package-lock.json` sources and install scripts, Dockerfile pinning, action pinning | Clean. 50/50 actions SHA-pinned, all base images digest-pinned, recon binaries sha256-verified |
| Build & static analysis | `go build ./...`, `go vet ./...`, gosec (628 raw hits, all triaged), `npm audit` | Build and vet clean. gosec hits are intentional or false positives (see below) |
| Known-vulnerable deps | `govulncheck` (blocked by this sandbox's network), `npm audit` | npm: 1 high, 1 moderate, both transitive, not reachable in the UI (see below). Run govulncheck locally |
| Authentication & sessions | Code review of `server/auth.go`, routes, CORS, CSRF, JWT, bcrypt, secrets at rest, rate limiting, setup token | Sound. No critical or high findings |
| Process isolation & sandbox | Code review of execpriv, isolation self-test, exec-wrap, Landlock, runner API, Docker worker spec, upload/archive handling, argv approval gate | Matches SECURITY.md. No sandbox escape found |
| SSRF / outbound | Code review of LLM endpoint guard, notify webhooks, MCP client, DNSLog/OOB, update check, CVE lookup, MITM CA handling | Sound. One medium (documented as accepted) |
| SQL injection | Every concatenated-SQL site in `db/` and `traffic/` traced to source | None. All identifiers from fixed maps, all values via placeholders |
| Frontend XSS | Grep for `dangerouslySetInnerHTML`, `innerHTML`, `eval`, iframe/srcdoc; react-markdown config; security headers | Sound. No raw HTML rendering of LLM/target data |

## Findings

No critical or high issues. Severity reflects the default Docker deployment (UI on
127.0.0.1:8787, single operator account).

### Medium

1. **Session JWT in `localStorage` with no script-restricting CSP.**
   `web/src/lib/auth.ts:37`, `server/security_headers.go:33`. The 7-day bearer token is readable
   by any script on the console origin, and the console renders a lot of attacker-influenced text.
   No XSS was found in the frontend, so this is defence-in-depth, not an exploitable bug. Logout
   does revoke the session server-side. Suggested: add `script-src 'self'` CSP and/or a shorter
   token lifetime.

2. **Notification webhooks may target RFC1918 addresses and echo 200 bytes of error body.**
   `notify/http.go:28-94`. Acknowledged in the code as an accepted trade-off. A hijacked operator
   session gets a half-blind read of LAN services. A prompt-injected LLM cannot reach this path.

### Low

3. **Recording MITM proxy on port 8788 is unauthenticated.** `traffic/capture.go:422-452`,
   `traffic/socks5.go:485`. Fine while bound to 127.0.0.1 (the default). Do not change `-proxy` to
   `:8788` on a host without network isolation.

4. **`python_interpreter` is settable by any authenticated panel user and is used to run LLM-written
   scripts.** `server/server.go:1310`, `server/customtool.go:715`. Moot with a single operator and
   with the privilege drop active (runs as uid 10001); matters only if the server is run as non-root
   with the drop disabled.

5. **Operator chat uploads can be redirected within the data directory by an executor-placed symlink.**
   `server/chatupload.go:117-160`. Acknowledged residual in SECURITY.md; blast radius is bounded
   to `<data>`, keys and config are outside it.

6. **`ARTEX_RUNNER_TOKEN` is not in the environment scrub list.** `server/env_scrub.go:24-34`.
   The executor (uid 10001) cannot read root's environ, so no practical exposure.

7. **Login rate limit is per source IP.** Behind NAT or a reverse proxy without
   `ARTEX_TRUSTED_PROXIES`, all users share one bucket (lockout DoS only, documented).

8. **Legacy JWTs without a session row are still accepted for up to 7 days after upgrade.**
   `server/auth.go:315-364`. Transitional code the authors already flag.

9. **Hardcoded install-time pins without hashes.** `Dockerfile:177-184` (pip) and `:307`
   (playwright npm) are version-pinned but not hash-pinned; sqlmap and nuclei-templates are cloned
   by tag then asserted to a pinned commit (good). `install.sh:159` runs `curl get.docker.com | sh`
   on supported distros only, as a convenience.

10. **npm audit (transitive, not reachable):** `es-toolkit` <1.53.1 (GHSA-mc5p-3gj7-h877, high;
    `compat/template` code injection, which the UI never calls) and `semver` ReDoS (moderate,
    build tooling). Both have fixes; run `npm audit fix` in `web/` before building.

11. **Browser extension stores the server URL and bearer token in `chrome.storage.local`** and does
    not validate the URL scheme. No `externally_connectable`, so a web page cannot trigger capture.

### Info

- OpenTelemetry export (`telemetry/`) and the GitHub update check are strictly opt-in via env vars.
- The `skills/edr-bypass-re` playbook (EDR telemetry analysis for purple-team labs) is the most
  sensitive content in the repo. It is text only, export-ignored from release archives, and
  scoped to authorised engagements. It is dual-use documentation, not malware.
- The `go.mod` replace of `Autumn-27/norma` to `BaaRai/Norma` is the maintainer's own fork of the
  agent runtime; checksums verified against the Go sum database; no telemetry or remote code
  loading inside it.
- The Docker socket is mounted only into the `artex-runner` container (cap_drop ALL + CHOWN,
  no-new-privileges). Any process with the Docker socket is host-root-equivalent; this is
  inherent to the sandbox design and documented.

## gosec triage (why the 628 hits are not findings)

227 unhandled-error, 92 log-injection and 77 "file inclusion via variable" are low-value pattern
hits. The 47 SQL-concatenation hits were each traced: identifiers come from fixed maps or arrays,
values are placeholders. Directory-mode hits (0755/0775) are the documented shared-workspace
layout. `InsecureSkipVerify` is set only for target probing and per-server opt-in MCP endpoints.
The template-injection hit is the operator's own prompt-template editor with an allowlist. The
"XSS" hits are attachment downloads and SSE JSON frames. Upload handlers all use
`http.MaxBytesReader`.

## Verify your copy

Your fork `mdutton27/artex` is stale (last push 28 Nov 2026, >50 commits behind). Before building,
confirm what you actually have:

```bash
cd <your ARTEX-main folder> && grep -m1 '^## ' CHANGELOG.md && head -c 200 go.mod
```

If it matches upstream main from late December 2026 (go 1.26.12, Norma v0.4.15), this review
applies. Alternatively discard the ZIP and clone upstream so you get signed releases and the
SBOM/provenance attestations that `release.yml` publishes.

## Recommended before running

1. Keep `ARTEX_BIND_ADDR=127.0.0.1` (default) or put it behind an authenticated reverse proxy with
   `ARTEX_TRUSTED_PROXIES` set.
2. Set a strong `POSTGRES_PASSWORD` and keep `./keys` on persistent storage (or set
   `ARTEX_SECRET_KEY`). Losing the key loses stored LLM credentials.
3. Run `npm audit fix` in `web/` and `govulncheck ./...` locally (this sandbox could not reach
   vuln.go.dev).
4. On Docker Desktop (macOS), use the `docker-compose.desktop.yml` overlay as the README says, or
   the isolation self-test will refuse to start.
5. Only ever add in-scope, authorised targets. The tool runs nuclei, sqlmap, ffuf, hydra, nmap and
   friends autonomously.
