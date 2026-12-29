# Fork / Derived Repository Notice

- **Upstream Repository:** https://github.com/minio/highwayhash
- **Original Authorship:** Original authorship belongs to the upstream authors.
- **What Differs:** Maintained fork/mirror with automated dependency and security scanning for the Dark Gravity ecosystem. Removed `macos-latest` from `.github/workflows/go.yml` due to repeated GitHub hosted macOS arm64 runner capacity cancellations while preserving full Go `1.18.x`–`1.20.x` (`default` + `noasm`) coverage on `ubuntu-latest` and `windows-latest` plus `golangci-lint`/`go vet`.
- **Sync Policy:** Tracked independently; all changes are submitted via Pull Requests for Human-in-the-Loop (HITL) review.
- **Maintainer:** @lgcorzo.
