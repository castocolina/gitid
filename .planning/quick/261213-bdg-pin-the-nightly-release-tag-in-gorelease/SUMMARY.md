---
status: complete
---

# Pin the nightly release tag

`make release-nightly` now passes its pushed tag as `GORELEASER_CURRENT_TAG`. This keeps GoReleaser on the nightly tag when a higher-versioned release tag points at the same commit.

- `go test -count=1 -run '^TestMakefileReleaseNightlyPinsGoreleaserToTheNightlyTag$' ./cmd/gitid/` failed as expected against the original Makefile and passed with the fix.
- `go test -count=1 -v -run 'TestMakefile|TestNightlyWorkflow|TestSetupEnv|TestBuildCross|TestLdflags|TestGoreleaser' ./cmd/gitid/` passed all 18 matching top-level tests in Podman.
- `make release-nightly NIGHTLY_TAG=<fixture-tag> GORELEASER=<fixture-wrapper>` pushed the intended tag to a disposable local bare repository. The wrapper ran GoReleaser v2.17.0 with `--skip=homebrew,announce,publish`. With a release-candidate tag on the same commit, the original recipe produced release-candidate archives and the fixed recipe produced all four nightly archives and their checksum file.
- `scripts/podman-gates.sh unit` passed `make test` and `make lint` in Podman.
- Three focused release E2E tests passed under `go test -tags e2e -race -count=1 -v`. They cover nightly installation, release checksums, and local Homebrew formula generation.
- The visual gate reported the same 15 failures on the original and fixed versions in Podman, starting with an undeclared Global Git keybar difference.
- `scripts/podman-gates.sh e2e` reported failures in three shards, and the fourth was stopped after PTY cleanup stalled. Three of the reported PTY failures and a race between calls to `exec.Cmd.Wait` reproduced on the original `main` commit.
