CLI 0.1.5-beta.6 lets `cw` upload build files and CI pipeline definitions when the server asks for them.

- Build files (IDX-004, #60): when the server's index capabilities report `build_files_enabled: true`, full scans use the server's discovery-only lists instead of the fixed build-file block. Manifests move to tier 2; `*.gradle.kts` stay in tier 1. Secret-named build files, local lockfiles and `settings.xml` stay excluded. Watch events stay conservative until capabilities are fetched.
- CI pipeline files (IDX-005, #61): when the server reports `pipeline_files_enabled: true`, complete scans and watch admit pipeline definitions under dot directories (GitHub Actions workflows and composite actions, GitLab CI, CircleCI, Buildkite, Azure Pipelines, Drone, Travis, Woodpecker, Tekton). Every other dot path stays excluded.
- With both fields absent or false (older servers, or flags off) file selection and ignore digests are byte-identical to beta.5. With a flag on, the digest gains `+build1` or `+pipeline1` once, so coverage is re-checked once.

The archive bundles MCP 0.1.5-beta.4 and SDK 0.1.8. Install it together with those archives.

Download the archive with its SHA256 file. This is a GitHub prerelease; npm publication is not claimed.
