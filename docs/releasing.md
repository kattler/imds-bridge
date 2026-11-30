# Releasing

A release starts on a push to `main` that changes the version label in the Dockerfile, and skips a version that is already published. No release is tag-based.

| Artifact | Bump this | Published to |
| --- | --- | --- |
| Container image | `org.opencontainers.image.version` label in `Dockerfile` | `ghcr.io/kattler/imds-bridge` |

## Steps

1. Bump the version in `Cargo.toml` and the `Dockerfile` label together.
2. Add the release to `CHANGELOG.md`, headed by the version and the release date as `YYYY-MM-DD KST`.
3. Push to `main`.

The release runs these jobs in order, and a failing job stops the release before anything is pushed.

| Job | Gate |
| --- | --- |
| test | Formatting, clippy, tests, 70% line coverage, and `cargo audit` |
| build | Static musl binaries for both architectures with cargo-zigbuild |
| scan | Trivy on the lockfile and on both built images. Any CRITICAL or HIGH vulnerability fails the release, with or without a fix available |
| image | One multi-platform image tagged with the version and `latest` |

The image is `scratch` with a stripped static binary, so an image scanner sees no package inside it. The lockfile scan is the one that covers the Rust dependencies in `Cargo.lock`.

Third-party actions are pinned to a commit SHA. The scan job holds no registry write permission.

## Re-release

To rebuild a published version, run the Release workflow by hand with `force` enabled. It overwrites the tag.

## Toolchain pins

The build pins Rust 1.100.1, zig 0.15.2, and cargo-zigbuild 0.23.0. Statically linked musl binaries built with zig 0.16.0 grew their memory without bound at runtime, so bump zig only after watching the memory of a rebuilt image stay flat.

## Conclusion

A release needs one push to `main` that bumps the version in `Cargo.toml`, the `Dockerfile` label, and `CHANGELOG.md` together. Every gate runs before the image is pushed, so a failed test or scan leaves the published version untouched.
