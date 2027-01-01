# AGENTS.md - TTP pkgs

## Scope

- This repository builds and publishes the public package repository at https://pkgs.tactalapaca.com.
- It hosts signed deb, rpm, and Arch packages. AppImage and tarball builds stay on the upstream GitHub release page.
- The public source repository is `ttp-pkgs`. Package names follow upstream.
- Packaged projects are currently Varanis and VerbaQ.
- Firegila is retired. Its old releases stay on the ttp-varanis GitHub release page and stay untouched. Do not publish Firegila here.

## Layout

- `pkgs/<app>/<version>/` is the active publish tree, ignored by git.
- `legacy/<app>/<version>/` is the retired package archive, ignored by git and never published.
- `repo/` is the generated repository mirror, ignored by git. Never commit it.
- `keys/` holds the public signing key.
- `scripts/` holds publish, index, sign, sync, prune, README generation, and verify scripts.
- `setup/` holds install and uninstall templates.
- `README.md` is tracked and contains generated marker blocks. `AGENTS.md` is tracked and is the release rulebook.

## Build and checks

- Use the package files from the upstream release. Do not rebuild them in this repository.
- Host only `.deb`, `.rpm`, and `.pkg.tar.zst` files.
- Sign every published package and index.
- If the signing key is not available, stop. Do not sync an unsigned tree.
- `scripts/unlock-key.sh` caches the signing passphrase for the current session.
- `scripts/publish.sh` with no package directory rebuilds `repo/` from `pkgs/` and keeps the last `KEEP_VERSIONS` versions of each active package. `KEEP_VERSIONS` defaults to 2 and lives in `scripts/config.sh`.
- `scripts/publish.sh --sync` publishes and uploads in one run. Prefer the separate verify step before a live upload.
- `scripts/gen-readme.sh` generates the README package table between `<!-- PACKAGES:START -->` and `<!-- PACKAGES:END -->` and the key block between `<!-- KEY:START -->` and `<!-- KEY:END -->`. Never hand edit those blocks.
- `scripts/prune.sh` performs manual pruning.
- `scripts/verify.sh` must pass. Check the generated README row, expected files and refreshed indexes in `repo/apt`, `repo/rpm`, and `repo/arch`, signatures for APT `InRelease`, RPM `repomd.xml`, and Arch databases, real Arch database files instead of symlinks, and absence of retired packages from all indexes.
- Run `scripts/sync-r2.sh` only after `scripts/verify.sh` passes.

## Version and release

- Publish a package only after the upstream release exists and the source is committed and tagged.
- Every upstream release of a packaged project (currently Varanis and VerbaQ) requires these steps:
  1. Commit the new upstream version, build the new packages, and publish the upstream GitHub release.
  2. Confirm the upstream release commit and tag match the package version.
  3. Copy only the `.deb`, `.rpm`, and `.pkg.tar.zst` package files into `ttp-pkgs/pkgs/<app>/<version>/`.
  4. Run `scripts/unlock-key.sh` if the signing key is locked, then run the no-argument `scripts/publish.sh`.
  5. Pass `scripts/verify.sh` and confirm the generated README row shows the new version as latest.
  6. Run `scripts/sync-r2.sh` only after verification passes.
- The README package row must show the new upstream version after publishing. If it does not, the publish step did not complete.
- Keep every active version in `pkgs/`. `pkgs/` may keep more active versions than the published repository.
- The published repository keeps the last `KEEP_VERSIONS` versions of each active package.
- A package moved out of `pkgs/` is removed from `repo/` on the next no-argument publish.
- Never leave a retired package in `pkgs/`. Move retired packages to `legacy/`. Never publish a retired package.

## Project rules

- Commit only tracked files: `README.md`, `AGENTS.md`, `scripts/`, `setup/`, and `keys/ttp-pkgs.asc`.
- Do not commit `repo/`, `pkgs/`, `legacy/`, `.tmp/`, logs, or private keys.
- Keep commit subjects short and mechanical.
- Do not rewrite history without owner approval.
- Do not push until the owner approves.
- Do not remove an active version that is still referenced by a supported release or a user pin without owner approval.
- Leave old upstream GitHub releases untouched.

## Exceptions

- `--unsigned` is an exception for local testing only. Never use it for a live sync.
- `scripts/publish.sh pkgs/<app>/<version>` is an exception for a one-off local test only. Use the no-argument publish for releases.
