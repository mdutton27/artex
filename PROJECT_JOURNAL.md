# Project Journal: ARTEX code safety review

Read this first in any later session on this project.

## Session 1: 25 December 2026

### Request
"Review the downloaded ARTEX-main folder and ensure this code is safe."

### Discoveries
- The Mac path is not reachable from the cloud session and no computer folder is attachable.
  ARTEX exists as a fork in the user's GitHub account (`mdutton27/artex`, lowercase, forked from
  `BaaRai/ARTEX`). Because GitHub ZIPs are named after the repository and only upstream is spelled
  `ARTEX`, the download is almost certainly upstream main, so upstream main at commit
  `339f198` (25 Dec 2026) was reviewed. The fork is stale: last push 28 Nov 2026, more than 50
  commits behind, 2146 files differ.
- ARTEX is an AGPL self-hosted LLM-driven penetration-testing platform: Go server (about 249K
  lines non-test), embedded Next.js 16 UI, Chrome MV3 extension, Docker/Helm deploy with a
  separate sandbox runner holding the Docker socket. Maintainer BaaRai; original author Autumn-27
  (repos gone). Agent runtime is Norma (BaaRai fork via go.mod replace).

### Method
- Own pass: fork vs upstream diff, every install/start/build script, Dockerfiles, CI workflows,
  host/IP/blob/eval grep sweep, telemetry and update-check opt-in verification, compose hardening.
- Tooling: `go mod verify` (ok), `go build` and `go vet` (clean), gosec (628 hits, triaged to
  nothing actionable), `npm audit` (2 transitive, unreachable), govulncheck (blocked by sandbox
  network: vuln.go.dev not allowed).
- Four parallel read-only reviewer agents: (1) auth/session/CSRF/CORS/secrets, (2) exec/privilege
  drop/filesystem confinement/sandbox, (3) SSRF/egress/MITM CA/SQL injection, (4) supply chain,
  frontend XSS, malicious-behaviour sweep.

### Conclusions
- Nothing malicious or deceptive. Safe to build and run as an offensive-security tool against
  authorised targets.
- No critical or high findings. 2 medium (JWT in localStorage without script CSP; webhook SSRF to
  RFC1918 with 200-byte error echo, acknowledged by authors), 9 low, several info. Full detail in
  `SECURITY_REVIEW_2026-12-25.md` beside this file.

### Deliverables
- `SECURITY_REVIEW_2026-12-25.md` (this directory): the full report.
- `PROJECT_JOURNAL.md` (this file).
- Scratch logs (ephemeral): gosec JSON and go tooling log under the session scratchpad.

### Design decisions
- Reviewed upstream rather than the fork, for the naming reason above. Told the user how to confirm
  which copy they have (CHANGELOG heading, go.mod `go` line and Norma version).
- Did not modify or push anything: read-only review, repo cloned anonymously.

### Later in session 1
- User chose "Sync fork with upstream". The fork `mdutton27/artex` main was fast-forwarded from
  `becc47a` (28 Nov 2026) to upstream `339f198` (25 Dec 2026), 1745 commits, no force push.
  The GitHub merge-upstream API is blocked through the session proxy, so it was done with
  `git push origin upstream/main:main` after confirming ancestry with full history.
- The review docs were pushed on branch `claude/artex-security-review` and a draft PR opened:
  https://github.com/mdutton27/artex/pull/1 (docs only, rebased onto the synced main).
- A memory note (`project-artex-security-review`) records the verdict and this journal's location.

### Open items / next steps
- User to confirm the downloaded ZIP matches upstream late-Dec 2026 (command in the report).
- Run `govulncheck ./...` and `npm audit fix` locally.
- Merge or close the draft PR; the journal lives on that branch until merged.
- Findings 1-6 could be reported to the project via its private advisory form if the user wishes.
