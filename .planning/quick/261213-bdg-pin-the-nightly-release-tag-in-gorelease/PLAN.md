---
id: 261213-bdg
slug: pin-the-nightly-release-tag-in-gorelease
phase: quick-261213-bdg
plan: 01
status: complete
type: execute
files_modified:
  - Makefile
  - cmd/gitid/nightly_yml_test.go
---

# Quick 261213-bdg: pin the nightly release tag in goreleaser

**Goal:** `make release-nightly` publishes the `v0.0.0-nightly.<ts>.<sha>` tag it just pushed,
so the scheduled nightly workflow turns green again.

**Hypothesis**

`release-nightly` lets goreleaser discover the release tag for HEAD. With several tags on one
commit goreleaser takes the highest version, so `v0.1.0-rc.10` beats `v0.0.0-nightly.*`.
Passing `GORELEASER_CURRENT_TAG="$(NIGHTLY_TAG)"` pins the release to the nightly tag.
`VERSION` is only the ldflags build stamp and does not select the release.

**Observed failure**

- All 15 recent scheduled runs pushed a fresh nightly tag, then GoReleaser v2.17.0 selected
  `v0.1.0-rc.10` on the same HEAD and GitHub rejected the duplicate assets with `422 already_exists`.
- On the unmodified recipe, `make -n release-nightly` showed a goreleaser line with no tag pin.
- The orchestrator verified with the pinned binary, publishing skipped, that `GORELEASER_CURRENT_TAG`
  set to the nightly tag selects it and names the archives correctly.

**Test-first steps**

1. RED: add `TestMakefileReleaseNightlyPinsGoreleaserToTheNightlyTag` to `cmd/gitid/nightly_yml_test.go`.
   It runs `make -n release-nightly NIGHTLY_TAG=<fixed tag> GORELEASER=goreleaser` (print-only) and
   asserts the release recipe line passes that same tag as `GORELEASER_CURRENT_TAG`. It must fail on
   the unmodified Makefile.
2. GREEN: add `GORELEASER_CURRENT_TAG="$(NIGHTLY_TAG)"` to the goreleaser line in the Makefile's
   `release-nightly` recipe, with a one-line comment. Change nothing else: Homebrew stays skipped,
   the tag namespace, metadata, cleanup, `release` and `release-snapshot` are untouched.
3. Re-run the focused test, `gofmt -l`, and `git diff --check`.

**Verification**

- `go test -count=1 -run 'TestMakefileReleaseNightlyPinsGoreleaserToTheNightlyTag$' ./cmd/gitid/`
  fails before the Makefile edit and passes after it.
- Verify tag creation, a local push, and the four archives plus checksums in Podman with publishing
  disabled.
