# Upstream Metadata Archive (`constantterm/gln`)

Snapshot exported on **2026-12-30 UTC** from [`constantterm/gln`](https://github.com/constantterm/gln) (Apache 2.0).

This orphan branch (`upstream-archive`) stores GitHub metadata that is not carried by a normal `git push`, keeping `main` as an exact bit-for-bit mirror of upstream `refs/heads/main` (`9924a353b78b2920c20fdf585ae0e302d6206451`, tree `67b01c7c25b2ab0d38bded4db7c131a31dd541ce`).

## Contents

- `metadata/repo.json` — Repository metadata from the GitHub REST API
- `metadata/issues.json` — All issues and PR records (`state=all`, 202 total: 191 issues, 11 PRs)
- `metadata/issue_comments.json` — All issue/PR conversation comments (85)
- `metadata/pulls.json` — All pull requests (`state=all`, 11)
- `metadata/pull_comments.json` — All PR inline review comments (1)
- `metadata/pull_reviews.json` — All PR reviews (2)
- `metadata/upstream_refs.txt` — Snapshot of all 21 upstream refs (`refs/heads/main` + 20 `refs/pull/*` refs)

## Mirrored Git Refs

- `main` → upstream `refs/heads/main`
- `upstream-pr/<number>/<head|merge>` → upstream `refs/pull/<number>/<head|merge>` (20 refs)
