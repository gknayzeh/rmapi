# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

rmapi is a Go CLI and interactive shell for the reMarkable Cloud API (sync 1.5). The Go module path is `github.com/juruen/rmapi` (the original upstream), so imports use that path even though the code lives in a fork.

## Commands

```sh
make build        # go build with version.Version set from `git describe --tags --always --dirty`
make test         # go test ./...
go test ./api/sync15 -run 'TestParseIndex$' -v    # single test
./rmapi version   # offline; prints the embedded version
./rmapi ls /      # any shell command runs non-interactively when passed as args
```

`go.mod` declares `go 1.23.0` and CI pins 1.23.1. Newer toolchains (1.27 tested) build and pass tests.

CI (`.github/workflows/go.yml`) runs only `go build` and `go test`. `gofmt` and `go vet` are not enforced: `gofmt -l .` lists 3 files and `go vet ./...` reports unkeyed struct literals in `api/auth.go` and `shell/mget.go`.

`cloud/client_test.go` has the `withauth` build tag and is skipped unless you pass `-tags withauth`.

## Releases

Pushing a `v*` tag triggers `.github/workflows/release.yml`, which cross-compiles six OS/arch targets with the same `-X .../version.Version` ldflag as the Makefile. A tag containing `-` (for example `v0.0.36-rc1`) is published as a prerelease and not marked latest. `script/prepare-release.sh` hardcodes the version into `version/version.go` (default `"dev"`) and `CHANGELOG.md` and creates the tag. The ldflag overrides that hardcoded value in every build.

## Architecture

Request path: `main.go` → `api.AuthHttpCtx` (token load/refresh, device registration prompt unless `-ni`) → `api.CreateApiCtx` → `sync15.CreateCtx` → `shell.RunShell`.

- `api.ApiCtx` is the interface the shell programs against. `sync15.ApiCtx` is its only implementation.
- `api/sync15` models the cloud as a content-addressed hash tree. The root index blob lists one entry per document. Each document's own index lists its files (`.metadata`, `.content`, `.pdf`, `.rm` pages and others) by hash. `HashTree.Mirror` pulls only blobs whose hashes changed, and the tree is cached at `os.UserCacheDir()/rmapi/tree.cache` (bump `cacheVersion` in `common.go` when the cached format changes).
- Every mutation goes through `sync15.Sync`: apply the operation to the local tree, upload the new root index, then `WriteRootIndex` with the current generation. On `transport.ErrWrongGeneration` it re-mirrors and reapplies the operation, up to 10 tries. New mutating operations must use this path.
- Root index serialization (`HashTree.IndexReader`) always writes schema v4 and sorts entries by document ID. The server rejects v3 root uploads and unsorted indexes with `400 invalid root schema`. `RMAPI_FORCE_SCHEMA_VERSION` exists for diagnosing that, not as a working mode.
- `filetree` is the path-addressable view (`FileTreeCtx`, `model.Node`) built from the hash tree, used by `cd`/`ls`/globbing.
- `archive` reads and writes the reMarkable zip document format. `encoding/rm` parses `.rm` page files (v3, v5, v6). `annotations` renders `.rm` strokes onto PDFs via unipdf for `geta`.
- `shell` holds one file per command on top of `abiosoft/ishell`. Commands are registered in `shell/shell.go`. `--json` node output is defined in `shell/output.go`.
- `config` resolves the token file path (`RMAPI_CONFIG`, else `~/.rmapi` if it exists, else `os.UserConfigDir()/rmapi/rmapi.conf`) and service URLs (`RMAPI_HOST`, `RMAPI_DOC`, `RMAPI_AUTH`). The README lists all `RMAPI_*` environment variables.
- `cloud` and `auth` are an alternative client library that the binary does not import (`auth` is used only by `cloud`'s `withauth` tests). Changes to CLI behaviour belong in `api/` and `shell/`.
