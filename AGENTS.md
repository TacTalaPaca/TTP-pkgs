# AGENTS.md - TTP pkgs

## 1. Scope

- This repository builds the public package repository at https://pkgs.tactalapaca.com.
- It hosts signed deb, rpm and Arch packages.
- AppImage and tarball builds stay on the upstream GitHub release page.
- The public source repository is `TTP-pkgs`. Package names follow upstream.
- Firegila is retired. Its old releases stay on the TTP-browser GitHub release page. Do not publish Firegila here.

## 2. Layout

```
pkgs/<app>/<version>/   active package archive, ignored by git
legacy/<app>/<version>/ retired package archive, ignored by git
repo/                   generated repository mirror, ignored by git
keys/                   public signing key
scripts/                publish, index, sign, sync and verify scripts
setup/                  install and uninstall templates
```

- `repo/` is generated from `pkgs/`. Do not commit it.
- `pkgs/` is the active publish tree.
- `legacy/` is the retired archive. It is never published.
- `README.md` is tracked and contains generated marker blocks.
- `AGENTS.md` is tracked and is the release rulebook.

## 3. Release rules

- Publish a package only after the upstream release exists and the source is committed and tagged.
- Use the package files from the upstream release. Do not rebuild them in this repository.
- TTP pkgs hosts only `.deb`, `.rpm` and `.pkg.tar.zst` files.
- Keep every active version in `pkgs/`.
- The published repository keeps the last `KEEP_VERSIONS` versions of each active package. The default is 2.
- `publish.sh` with no package directory rebuilds `repo/` from `pkgs/`. The result is a mirror of the active tree.
- A package moved out of `pkgs/` is removed from `repo/` on the next no-argument publish.
- Move retired packages to `legacy/`. Never leave a retired package in `pkgs/`.
- Never hand edit the package table in `README.md`.
- The table between `<!-- PACKAGES:START -->` and `<!-- PACKAGES:END -->` is generated from `repo/` by `scripts/gen-readme.sh`.
- The key block between `<!-- KEY:START -->` and `<!-- KEY:END -->` is generated too.
- The README package row must show the new upstream version after publishing. If it does not, the publish step did not complete.
- Sign every published package and index. Use `--unsigned` only for a local test and never for a live sync.
- Firegila 1.x is retired. Keep its GitHub releases and `legacy/firegila`. Do not add it back to `pkgs/` or `repo/`.

## 4. Publish a new version

Example for Varanis 2.0:

```sh
cd /home/danuja/TacTalaPaca/TTP-pkgs

# 1. Place the release packages in the ignored drop directory.
install -d pkgs/varanis/2.0
cp /home/danuja/TacTalaPaca/Code/TTP-Browser/dist/varanis_2.0_amd64.deb \
   /home/danuja/TacTalaPaca/Code/TTP-Browser/dist/varanis-2.0-1.x86_64.rpm \
   /home/danuja/TacTalaPaca/Code/TTP-Browser/dist/varanis-2.0-1-x86_64.pkg.tar.zst \
   pkgs/varanis/2.0/

# 2. Unlock the signing key for this session.
./scripts/unlock-key.sh

# 3. Rebuild the repository mirror from pkgs/, sign, and regenerate README.
./scripts/publish.sh

# 4. Verify metadata, signatures and README output.
./scripts/verify.sh
grep -A 4 'PACKAGES:START' README.md

# 5. Upload the verified tree to the live repository.
./scripts/sync-r2.sh
```

- The no-argument `publish.sh` is the release command. It rebuilds `repo/` from `pkgs/` and keeps the last two versions of each package.
- `publish.sh pkgs/<app>/<version>` is for a one-off local test only.
- `publish.sh --sync` does the publish and upload in one run. Prefer the separate verify step before a live upload.
- If the signing key is not available, stop. Do not sync an unsigned tree.
- After publishing, the README table must show the new version as latest.
- Example expected row for Varanis 2.0:

```
| `varanis` | **`2.0`** | `2.0` | deb, rpm, arch |
```

## 5. Retention and retirement

- `KEEP_VERSIONS` defaults to 2. The published repository keeps the last two versions of each active package.
- `pkgs/` may keep more active versions than the published repository.
- To inspect manual pruning:

```sh
./scripts/prune.sh --all --keep 2
```

- To retire a package, move it from `pkgs/<app>` to `legacy/<app>` and run the no-argument publish. Its files disappear from `repo/` and R2 on the next sync.
- Do not keep a retired package in `pkgs/`.
- Do not remove an active version that is still referenced by a supported release or a user pin without owner approval.

## 6. Verification

- `./scripts/verify.sh` must pass.
- Check the generated README row.
- Check that `repo/apt`, `repo/rpm` and `repo/arch` contain the expected files and refreshed indexes.
- Check that signatures exist for APT `InRelease`, RPM `repomd.xml` and Arch databases.
- Check that `repo/arch/*/ttp-pkgs.db` is a real file, not a symlink.
- Confirm retired packages are absent from all indexes and R2.
- Only then run `sync-r2.sh`.

## 7. Git

- Commit only tracked files such as `README.md`, `AGENTS.md`, `scripts/`, `setup/` and `keys/ttp-pkgs.asc`.
- Do not commit `repo/`, `pkgs/`, `legacy/`, `.tmp/`, logs or private keys.
- Keep commit subjects short and mechanical.
- Do not rewrite history without owner approval.
- Do not push until the owner approves.

## 8. Upstream release checklist

For every Varanis release:

1. Build and publish the upstream GitHub release first.
2. Confirm the upstream release commit and tag match the package version.
3. Copy only the deb, rpm and Arch package into `pkgs/varanis/<version>/`.
4. Run the no-argument publish and verify steps above.
5. Confirm the README Varanis row shows the new version.
6. Sync to R2 only after verification.
7. Leave the old Firegila GitHub releases untouched.
