---
title: "ADR 0015: Pin the Go toolchain and builder image of each Go service"
description: "Build every backend Go service with one exact Go release by pinning it twice, in the go.mod toolchain directive and in the Dockerfile builder image tag, while keeping each module's go directive unchanged."
status: proposed
date: "2027-01-01"
owner: "Jo Hanjun"
decision_makers: []
supersedes: []
superseded_by: null
---

# ADR 0015: Pin the Go toolchain and builder image of each Go service

We build each backend Go service with one exact Go release. The release is pinned in two places that must match: the `toolchain` directive in the module's `go.mod` and the patch-level tag of the `golang` builder image in its Dockerfile. The `go` directive of each module is not raised with it.

This ADR records, after the fact, a decision made in [#3825](https://github.com/skkuding/codedang/pull/3825) (merged 2026-10-22) as part of an incident response, and kept in [#3881](https://github.com/skkuding/codedang/pull/3881) (merged 2026-11-25) when the incident's temporary checks were removed. Statements marked **Unconfirmed** are inferred and need confirmation in review, especially from the author of #3825 and #3881. It stays `proposed` until then.

## Context

### Go services

| Module | `go` directive | Builder image before #3825 | Pin after #3825 |
| --- | --- | --- | --- |
| `apps/iris` | 1.25.0 | `golang:1.25` | `toolchain go1.27.3`, `golang:1.27.3` |
| `apps/plag` | 1.23.0 | `golang:1.24` (`toolchain go1.24.5`) | `toolchain go1.27.3`, `golang:1.27.3` |
| `apps/runner/backend` | 1.22.0 | `golang:1.24-alpine` (`toolchain go1.22.3`) | `toolchain go1.27.3`, `golang:1.27.3-alpine` |
| `apps/runner/pod-manager` | 1.24.0 | `golang:1.24-alpine`, then `apk add go` | `toolchain go1.27.3`, `golang:1.27.3-alpine` |

Before #3825, the builder images used minor-version tags. The Go patch release inside a shipped binary depended on when the image was built, and the `toolchain` lines that existed did not match the images.

### Why the pin was introduced

The private keys of eight eMudhra intermediate CAs were disclosed on 2026-10-17 (CVE-2026-111943). Go's default TLS verification does not check revocation, so the services could trust the affected chains until they were built with a Go release that rejects them. #3825 confirmed that Go 1.25.9 accepted the chains and Go 1.27.3 rejected them. A security fix in Go reaches a service only when its binary is rebuilt with the fixed release, so the team had to know, and control, which release each binary was built with.

### How Go chooses the toolchain

- The `go` directive of the main module sets the default `GODEBUG` settings of the binary. Raising it can change runtime behavior, not only the compiler. [Go, GODEBUG](https://go.dev/doc/godebug)
- The `toolchain` directive selects the Go release when `GOTOOLCHAIN` is `auto`, the default of the `go` command. [Go toolchains](https://go.dev/doc/toolchain)
- The official `golang` images set `GOTOOLCHAIN=local`, so a Docker build uses the Go release of the image and does not switch to the `toolchain` line. [docker-library/golang](https://github.com/docker-library/golang)

## Decision drivers

- A security fix in Go must reach every shipped binary, and reviewers must be able to tell from the repository which Go release that is.
- Updating the compiler must not change runtime behavior through new `GODEBUG` defaults.
- (**Unconfirmed**) Local, CI, and image builds of a module use the same Go release.

## Considered options

| Option | Benefit | Cost or limitation | Result |
| --- | --- | --- | --- |
| Keep minor-version image tags (former state) | No version to maintain | The patch release depends on the build time and cannot be read from the repository | Replaced in #3825 |
| Raise the `go` directive to 1.27.3 | One line per module selects the release | Changes the default `GODEBUG` settings and so runtime behavior | Not chosen; #3825 states this reason |
| Pin only the `toolchain` directive | One place to change | Docker builds ignore it because the image sets `GOTOOLCHAIN=local` | Not chosen (**Unconfirmed**: inferred, not stated in #3825) |
| Pin both the `toolchain` directive and the builder image tag | Every build uses the same release; `GODEBUG` defaults stay | Two places per module to keep in step | **Accepted** |

### Out of scope

| Item | Decision |
| --- | --- |
| Node.js version pin | #3825 also pinned Node.js to 22.23.4. It is not covered here. |
| `ca-certificates` in runtime images | The packages are still installed; the minimum-version checks were removed in #3881. |
| x509 regression tests and CD version checks | Added in #3825 as temporary checks and removed in #3881. |

## Decision

For every backend Go service (`apps/iris`, `apps/plag`, `apps/runner/backend`, and `apps/runner/pod-manager`), we use **one exact Go release, pinned in both the `toolchain` directive of `go.mod` and the patch-level tag of the `golang` builder image.** Today this release is Go 1.27.3.

- A change of the Go release updates the `toolchain` line and the Dockerfile tag of every module in the same pull request.
- The `go` directive of a module changes only when the module needs a newer language version or newer `GODEBUG` defaults, in a separate change that states why.
- (**Unconfirmed**) All Go services use the same release. #3825 pinned all four to one release, but no rule requires it.

## Consequences

- **Positive**: The Go release of every shipped binary can be read from the repository and checked with `go version -m` on the binary.
- **Positive**: A Go security fix is applied by changing one version in a known set of files.
- **Negative**: Go patch releases are no longer picked up by rebuilding. Someone must notice a release and bump the pin.
- **Negative**: No check keeps the two pins in step. #3825 added one (`scripts/verify-go-toolchain-pins.sh`), and #3881 removed it with the temporary checks.
- **Negative**: Renovate disables Go version updates (`golang-version`) but its recommended preset updates Dockerfile base images, so a Renovate pull request could raise the builder image alone. This is inferred from `renovate.json` and has not been observed.
- **Follow-up**: Decide whether to restore a CI check that the `toolchain` line and the builder tag match, and whether Renovate should update both together or neither.

## Verification

- Each module's `go.mod` has `toolchain go1.27.3`, and each Dockerfile builds from `golang:1.27.3` or `golang:1.27.3-alpine`.
- In review, a pull request that changes either pin changes both, for every Go service.
- `go version -m <binary>` in a built image reports the pinned release.

## Links and change history

- Related pull requests: [#3825](https://github.com/skkuding/codedang/pull/3825) (pin, TAS-3095), [#3826](https://github.com/skkuding/codedang/pull/3826) (CD fixes after the pin), [#3881](https://github.com/skkuding/codedang/pull/3881) (removal of the temporary checks, TAS-3164)
- 2026-10-22 — tasoo-oos — Pinned the Go toolchain and builder images in #3825.
- 2026-11-25 — tasoo-oos — Removed the temporary checks and kept the pin in #3881.
- 2027-01-01 — Jo Hanjun — Proposed this ADR as an after-the-fact record.
