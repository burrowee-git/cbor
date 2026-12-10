# AGENTS.md - cbor (Burrowee fork)

## What this is

`github.com/burrowee-git/cbor/v2` is a public fork of
[`fxamacker/cbor`](https://github.com/fxamacker/cbor) at v2.10.0. Burrowee core
and the sdk encode every protocol and data-plane control message with it. The
only changes from upstream are:

- the module path, in `go.mod` and the four `_test.go` imports
  (`example_test.go`, `example_transcoding_test.go`, `json_test.go`,
  `example_embedded_json_tag_for_cbor_test.go`);
- `github.com/burrowee-git/float16` in place of `github.com/x448/float16`, in
  the `require`, `go.sum` and the four source imports (`encode.go`,
  `decode.go`, `valid.go`, `diagnose.go`);
- the README's install and import lines, and one README note naming the fork;
- the removal of `.github/workflows/` and `.github/dependabot.yml`: no GitHub
  Actions run here;
- this manual, its `CLAUDE.md` symlink, and `.gitattributes` marking upstream's
  files vendored.

Upstream URLs and names in comments, `.golangci.yml`, `.gitignore`,
`CONTRIBUTING.md`, `SECURITY.md` and the README's badges and links stay as
upstream wrote them. `.github/ISSUE_TEMPLATE/` and
`.github/pull_request_template.md` stay as upstream files.

- gh.account: `burrowee-git` (never bare `gh`; use the account-scoped wrapper,
  and pass `-R burrowee-git/cbor`: the clone's `upstream` remote is
  `fxamacker/cbor`).
- Branches: `main` (cut origin) and `dev` (integration); project branches cut
  from `dev`.

## Fork rules

- **Upstream comments and `LICENSE` stay.** Registry `Comments: keep`: the
  comment strip never runs here, and no new comments are added to Go source.
- **Keep the diff against upstream minimal.** Anything beyond the changes
  listed above needs a project that names it.
- **Tags:** upstream tags are never imported. The fork's series is
  `v2.10.0-burrowee.N`, from `.1`, cut by the main session on the land's merge
  commit, after float16's own tag is pinned. A newer upstream base starts a new
  series named for it.
- **Vendored marking.** Every upstream-origin path is named in `.gitattributes`
  as `linguist-vendored` (`.github/**` by pattern, every other upstream file by
  name), so `size-lint` and `comment-lint` skip it and upstream's comments and
  long test functions stay. Files of ours (`AGENTS.md`, `CLAUDE.md`,
  `.gitattributes`) are not marked, carry no comments, and keep to 1000 lines
  per file and 50 per function. A new upstream file brought in by a later
  merge is added to `.gitattributes` in the same merge.
- **Never force-push a pushed project branch:** core and the sdk pin its
  head's pseudo-version before the land.

## Tests

Upstream's own tests, package `cbor`; benchmarks are not run. Never `go test`
on the macOS workstation: run them on the dev box with
`dev-test run --feature <feature dir>`, and on the CI box with `ci-test` (no
`ci/run-tests.sh` ships here).

## Files

- `encode*.go`, `decode*.go`, `structfields.go`, `cache.go`, `common.go`:
  the encoder and decoder.
- `valid.go`, `stream.go`, `diagnose.go`, `tag.go`, `simplevalue.go`,
  `bytestring.go`: well-formedness checks, streaming, diagnostic notation, tags,
  simple values and byte strings.
- `*_test.go`: upstream tests, examples and benchmarks.
