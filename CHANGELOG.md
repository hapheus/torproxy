# Changelog

All notable changes to `torproxy` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [2.7.14] — 2026-12-30

### Changed
- **container**: Update the pinned `alpine:3.25` base image digest from `6944791` to `deacde4` (#167)
- **deps**: Bump `pyyaml` from 6.0.4 to 6.0.5, `ruff` from 0.17.7 to 0.17.8, and `mypy` from 2.4.1 to 2.5.0 (#168)
- **ci**: Bump the CodeQL actions from 4.39.6 to 4.39.7, `google/osv-scanner-action` from 2.7.1 to 2.8.1, `softprops/action-gh-release` from 3.0.6 to 3.1.1, and `peter-evans/dockerhub-description` from 5.0.0 to 5.0.1 (#169, #170)

## [2.7.13] — 2026-12-16

### Changed
- **deps**: Bump Ruff from 0.17.6 to 0.17.7 (#162)
- **ci**: Bump the CodeQL actions from 4.39.5 to 4.39.6 and `softprops/action-gh-release` from 3.0.5 to 3.0.6 (#164)

### Fixed
- **ci**: Verify the GeoIP download and active Tor configuration without waiting for a second Tor bootstrap (#165)

## [2.7.12] — 2026-12-09

### Changed
- **container**: Update the pinned Alpine base image from 3.24 to 3.25 (#159)
- **ci**: Update pinned GitHub Actions for CI and release workflows (#158, #160)

## [2.7.11] — 2026-11-24

### Fixed
- **ci**: Pin `ossf/scorecard-action` back to `v2.5.0` (`fa7117db83c52d787ae5a89f350999701505d78e`) in `.github/workflows/scorecard.yml` to resolve broken `v2.6.0` container manifest pull (`404 Not Found`) (#157)

### Changed
- **release**: Synchronize version `2.7.11` across `pyproject.toml`, `docker/Dockerfile`, `server.json`, `uv.lock`, `docs/releases.md`, and `CHANGELOG.md`

## [2.7.10] — 2026-11-24

### Changed
- **deps**: Bump `pyyaml` from `6.0.3` to `6.0.4` and `ruff` from `0.17.5` to `0.17.6` (#154)
- **ci**: Bump `github/codeql-action` (`4.39.3` -> `4.39.4`), `astral-sh/setup-uv` (`10.3.3` -> `10.4.0`), and `ossf/scorecard-action` (`2.5.0` -> `2.6.0`) (#155)
- **release**: Synchronize version `2.7.10` across `pyproject.toml`, `docker/Dockerfile`, `server.json`, `uv.lock`, `docs/releases.md`, and `CHANGELOG.md`

## [2.7.9] — 2026-11-17

### Changed
- **release**: Synchronize version `2.7.9` across `pyproject.toml`, `docker/Dockerfile`, `server.json`, `uv.lock`, `docs/releases.md`, and `CHANGELOG.md`

## [2.7.8] — 2026-11-17

### Changed
- **docker**: Bump `alpine:3.24` digest from `be26560` to `f59abe6` (#150)
- **deps**: Bump `ruff` from `0.17.4` to `0.17.5` (#151)
- **ci**: Bump `google/osv-scanner-action` from `2.7.0` to `2.7.1` (#152)

## [2.7.7] — 2026-11-13

### Fixed
- **mcp**: Support standalone stdio MCP mode (`mcp` / `torproxy mcp`) directly in `docker/start.sh` with daemon logs routed to `stderr`, and remove `--entrypoint torproxy` from `.mcp.json`, `smithery.yaml`, and `docs/mcp.md` (#147, #148)

## [2.7.6] — 2026-11-12

### Changed
- **docs**: Restructure README.md and DOCKERHUB.md with developer psychology, progressive disclosure, and 2-step quickstarts (#144, #145)
- **docs**: Add quick-reference endpoint matrix to `docs/api.md` and key variables callout to `docs/configuration.md` (#145)
- **docs**: Relocate MCP quickstart ahead of architecture details in `docs/mcp.md` (#145)
- **chore**: Synchronize version 2.7.6 across pyproject.toml, Dockerfile, server.json, and documentation contracts (#145)

## [2.7.5] — 2026-11-11

### Added
- **mcp**: Add root-level auto-discovery manifests `.mcp.json` (Cursor & cursor.directory) and `smithery.yaml` (Smithery.ai) for zero-config import and live healthcheck (#143)

## [2.7.4] — 2026-11-10

### Fixed
- **mcp**: Add required `io.modelcontextprotocol.server.name="io.github.hapheus/torproxy"` OCI label and annotations to Dockerfile and Docker Hub workflow (#141)
- **ci**: Add mid-window container restart fallback in live verification when Tor bootstrap stalls on a slow directory mirror (#141)

## [2.7.3] — 2026-11-10

### Fixed
- **ci**: Add SemVer `type=semver,pattern={{version}}` tagging to Docker Hub publishing workflow (#138)
- **ci**: Coordinate MCP Registry publish workflow to wait for OCI container image availability on Docker Hub (#138)

## [2.7.2] — 2026-11-10

### Added
- **ci**: Add automated GitHub Actions workflow to publish `server.json` to the official MCP Registry on release tags via GitHub OIDC (#134, #135)

## [2.7.1] — 2026-11-10

### Changed
- **deps**: Bump ruff to 0.17.4 (#130)
- **ci**: Bump GitHub Actions dependencies (CodeQL 4.39.3, docker/login-action 4.8.0, git-cliff-action 4.9.1, action-gh-release 3.0.4) (#131)

## [2.7.0] — 2026-11-10

### Added
- **mcp**: Add validated Model Context Protocol Registry manifest (`server.json`) under namespace `io.github.hapheus/torproxy` (#132)
- **contracts**: Enforce version synchronization between `server.json`, `pyproject.toml`, and Docker container labels (#132)

## [2.6.2] — 2026-11-10

### Fixed
- **ci**: Harden live image verification composite action with retry loops, backoff, and fallback IP verification for MCP (`torproxy_fetch`) and transparent gateway egress (#127, #128, #129)
- **ci**: Accept Tor bootstrap completion via `/health` (`progress == 100`) during GeoIP test container validation and dump container logs on failure (#128, #129)
- **gateway**: Support fallback IP reflection check with host IP leak detection in `verify_gateway.sh` (#127, #129)

## [2.6.1] — 2026-11-10

### Fixed
- **docker**: Install `/usr/local/bin/torproxy` CLI entrypoint in container image so `docker exec -i torproxy torproxy mcp` works as documented (#124, #125)
- **mcp**: Support MCP Streamable HTTP (`POST /mcp`, `POST /sse`, `POST /`), preserve query-token SSE session authentication, use `hmac.compare_digest`, and bind `AF_INET6` for IPv6 addresses (#124, #125)
- **gateway**: Exempt MCP port `2501` in transparent gateway netfilter rules (#124, #125)
- **mcp**: Negotiate `protocolVersion`, support `prompts/list` and `resources/templates/list`, accept `strict_nodes` alias, and block non-HTTP(S) redirects in `torproxy_fetch` (#124, #125)

## [2.6.0] — 2026-11-10

### Added
- **mcp**: Integrated Model Context Protocol (MCP) server on port 2501 and Stdio transport (ISSUE-122, #123)
- **mcp**: Zero-config `torproxy_fetch` tool for leak-free HTTP/HTTPS and `.onion` fetches
- **canary**: Add live MCP server and `torproxy_fetch` verification to canary and container tests

## [2.1.1] — 2026-11-07

### Fixed
- **docker**: Pin image Python to 3.14 and install into sysconfig purelib instead of dist-packages (ISSUE-15, #79, #98; original approach contributed by @Joffy-Maria in #93)

### CI
- **ci**: Extend hermetic unit-test matrix to Python 3.10/3.11/3.14 and verify image import in docker-smoke (ISSUE-15, #79, #98)

## [2.1.0] — 2026-11-06

Sprint 2 gateway security architecture release.

### Fixed
- **gateway**: Remove unrestricted ESTABLISHED accept from kill switch (ISSUE-02, #89)
- **gateway**: Scope WAN bypass to dedicated tor user via privilege-dropping init (ISSUE-03, #91)
- **gateway**: Make setup_gateway idempotent via -C probes (ISSUE-05, #92)

### CI
- **gateway**: Wait for API in hardened smoke step before verifying
- **gateway**: Allow SETUID/SETGID in hardened test and fix cookie perms under cap-drop
- **gateway**: Verify unprivileged daemons instead of container UID

### Chore
- **release**: Bump version to 2.1.0 and add Sprint 2 release notes (#94)

## [2.0.2] — 2026-11-06

Sprint 1 security & contract correctness release.

### Fixed
- **version**: Derive __version__ from pyproject.toml (single source of truth) (ISSUE-07, #85)
- **config**: Make TORPROXY_STRICT_NODES default strictly False (ISSUE-04, #84)
- **web**: Reject cross-origin mutations with 403 and restrict wildcard CORS (ISSUE-01, #83)

### Chore
- **release**: Update uv.lock for version 2.0.2
- **release**: Bump version to 2.0.2 and add Sprint 1 release notes
- **hygiene**: Ignore .mypy_cache and guard compiled artifacts in contract tests (ISSUE-16, #86)

## [2.0.1] — 2026-11-06

### Added
- **gateway**: Add compose pull policy, gateway observability and bump to v2.0.1 (#64)

## [2.0.0] — 2026-11-06

### Added
- **gateway**: Transparent Tor gateway for Docker and bump to v2.0.0 (#62)

## [1.7.1] — 2026-11-03

### CI
- **deps**: Bump astral-sh/setup-uv (#61)

### Chore
- **deps**: Bump the python-dependencies group with 3 updates (#60)

## [1.7.0] — 2026-10-31

### Added
- **api**: Add optional management API authentication and security hardening (#56) (#57)

### Documentation
- **security**: Refer neutrally to pinned Alpine Linux base image (#54) (#55)

### Chore
- **release**: Bump package and container version to 1.7.0 (#58) (#59)

## [1.6.1] — 2026-10-27

### Refactored
- **docker**: Remove historical shims and modernize daemon entrypoint (#53)

### CI
- **deps**: Bump the github-actions group with 6 updates (#50)

## [1.6.0] — 2026-10-26

### CI
- Restrict top-level workflow token permissions (closes #43) (#44)

### Chore
- **release**: Bump package and container version to 1.6.0 (#51) (#52)
- Add kuenstlichedummheit-sys and majorungustl to CODEOWNERS (#48) (#49)
- **deps**: Bump alpine (#47)
- **deps**: Set dependabot update schedule to tuesday (#45) (#46)

## [1.5.0] — 2026-10-23

### Added
- **cli**: Add --version and --help flags to runtime entrypoint (#42)
- **examples**: Add macOS Chrome incognito terminal example via torproxy (#41)

## [1.4.1] — 2026-10-23

### Performance
- **docker**: Minimize image size by migrating to alpine 3.21 (#37) (#38)

### Documentation
- Align CONTRIBUTING.md test and tooling instructions with uv and src/torproxy (#36)
- Add OpenSSF Best Practices badge to README (#35)

### CI
- **security**: Pin dependencies with uv.lock and setup-uv in workflows (#34)
- **scorecard**: Pin base image by SHA and replace curl installer with containerized trivy (#33)
- **scorecard**: Pin all action dependencies by SHA and introduce fuzzing harness (#32)
- **deps**: Bump the github-actions group with 13 updates (#31)

## [1.4.0] — 2026-10-23

### Added
- **architecture**: Decouple core proxy into SOLID package and align security scanners (#30)

### Documentation
- Clean up internal milestone and audit references for open source release (#29)

## [1.3.0] — 2026-10-18

### Added
- **country**: Support static and dynamic country-specific exit nodes (#28)

## [1.2.0] — 2026-10-18

### Added
- **supply-chain**: Implement predictable releases, automated scanning, SBOM provenance, and hardened runtime (Milestone 7) (#25)
- **observability**: Add diagnostics and prometheus metrics endpoints with privacy safeguards (M6) (#23)
- **test**: Comprehensive testing and CI enhancements (Milestone 3) (#17)
- **lifecycle**: Implement thread-safe caching, SOCKS5 probe, and signal handling (#14) (#15)

### Fixed
- **security**: Resolve critical correctness, control authentication, and exposure issues (#12) (#13)

### Documentation
- Add Quality Gate 10/10 audit report and link in README (Milestone 8) (#26)
- Overhaul README and add security policy, contributing guide, and templates (M5) (#21)
- **m0**: Establish baseline and contract test suite (#10) (#11)

### Testing
- Add automated compose and examples integrity validation suite (M4) (#19)

## [1.1.1] — 2026-10-11

### Fixed
- **canary**: Harden live image verification against exit node flapping (#8)

### Chore
- **devenv**: Lock inputs and configure git-hooks

## [1.1.0] — 2026-10-10

### Added
- **ci**: Add PR gate, daily live canary verification, and fix SOCKS port (#5)
- Add CRW and SearXNG Tor examples
- Add Browserless Tor proxy example

### Fixed
- **docker**: Authenticate Docker Hub before setup actions and chain canary verification (#6)
- Give Tor more time to bootstrap before the healthcheck fails.

## [1.0.0] — 2026-07-28

### Added
- Add SOCKS5 proxy access
- Improve Tor proxy control API
- Add RESTful control API and document proxy usage
- Establish torproxy project

### Fixed
- Generate Docker tag for main publishes

### Documentation
- Clarify Docker Tor proxy positioning

---

[Unreleased]: https://github.com/hapheus/torproxy/compare/v2.7.14...HEAD
[2.7.14]: https://github.com/hapheus/torproxy/compare/v2.7.13...v2.7.14
[2.7.13]: https://github.com/hapheus/torproxy/compare/v2.7.12...v2.7.13
[2.7.12]: https://github.com/hapheus/torproxy/compare/v2.7.11...v2.7.12
[2.7.11]: https://github.com/hapheus/torproxy/compare/v2.7.10...v2.7.11
[2.7.10]: https://github.com/hapheus/torproxy/compare/v2.7.9...v2.7.10
[2.7.9]: https://github.com/hapheus/torproxy/compare/v2.7.8...v2.7.9
[2.7.8]: https://github.com/hapheus/torproxy/compare/v2.7.7...v2.7.8
[2.7.7]: https://github.com/hapheus/torproxy/compare/v2.7.6...v2.7.7
[2.7.6]: https://github.com/hapheus/torproxy/compare/v2.7.5...v2.7.6
[2.7.5]: https://github.com/hapheus/torproxy/compare/v2.7.4...v2.7.5
[2.7.4]: https://github.com/hapheus/torproxy/compare/v2.7.3...v2.7.4
[2.7.3]: https://github.com/hapheus/torproxy/compare/v2.7.2...v2.7.3
[2.7.2]: https://github.com/hapheus/torproxy/compare/v2.7.1...v2.7.2
[2.7.1]: https://github.com/hapheus/torproxy/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/hapheus/torproxy/compare/v2.6.2...v2.7.0
[2.6.2]: https://github.com/hapheus/torproxy/compare/v2.6.1...v2.6.2
[2.6.1]: https://github.com/hapheus/torproxy/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/hapheus/torproxy/compare/v2.5.0...v2.6.0
[2.1.1]: https://github.com/hapheus/torproxy/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/hapheus/torproxy/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/hapheus/torproxy/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/hapheus/torproxy/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/hapheus/torproxy/compare/v1.7.1...v2.0.0
[1.7.1]: https://github.com/hapheus/torproxy/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/hapheus/torproxy/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/hapheus/torproxy/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/hapheus/torproxy/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/hapheus/torproxy/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/hapheus/torproxy/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/hapheus/torproxy/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/hapheus/torproxy/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/hapheus/torproxy/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/hapheus/torproxy/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/hapheus/torproxy/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/hapheus/torproxy/releases/tag/v1.0.0
