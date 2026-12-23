# Pull Request

<!-- Read CONTRIBUTING.md first. Remove the lines that do not apply; do not delete a section, write "n/a" and why. -->

## Description

- What changes and why (link the issue: `Fixes #`).
- Dependencies: packages, other PRs, repositories that must change together.
- Which repository, sun (Sol, Sirius, Betelgeuse, Capella, Polaris, Canopus, Eirwen, Eliz, Priorus, Midra, Temple, ...) and tool this touches.

## Type of change

- [ ] **Bug fix** (non-breaking, fixes an issue)
- [ ] **New feature** (non-breaking, adds functionality)
- [ ] **Breaking change** (existing behaviour or installed systems change; describe the migration)
- [ ] **New package or repository** (own repository, see "Packaging" below)
- [ ] **Documentation**, **art** or **translation** only
- [ ] **Technical debt** (no behaviour change)

## Tests (required)

- [ ] I added or updated automated tests that fail without this change (unit tests on fake roots, container tests, or QEMU tests as fits).
- [ ] Tests run with a scratch `HOME` and fake roots: they never touch real `/etc`, real block devices, the user's real queue or credentials.
- [ ] The full suite of this repository passes locally. Paste the command and the summary line:

```
<command>
<result: N run, 0 failed>
```

- [ ] Anything failing already on a clean `main` is listed here with proof, not hidden.
- [ ] For installer, boot, update or system changes: I ran it in a VM (QEMU) and describe what I saw: ISO or commit, firmware (UEFI/BIOS), file system, result.
- [ ] I list what I did **not** test.

## Compatibility

- [ ] Works for every sun the change reaches. Arch-based suns keep **offline installation** (nothing they need is fetched at install time unless the network exists and the installer prefers it).
- [ ] Dependencies are declared as "this version or higher" and detected, not hardcoded (no pinned versions, names or paths that can be looked up).
- [ ] UEFI and BIOS, ext4 and Btrfs, encrypted and plain: checked or not affected.
- [ ] Upgrading an **existing installation** works (migration, config files, `.pacnew`); a fresh install works too.
- [ ] Non-Arch suns (NixOS, Gentoo, TempleOS bases): the matching tools repository is updated or the difference is documented (`docs/tools-matrix.md`).
- [ ] Repository order in `pacman.conf` stays: core, extra, multilib, chaotic-aur, sunshine, then others.
- [ ] No regression to Hyprland, Plasma, XFCE or other desktops the change touches (screenshots below).

## Integration with the distribution and its tools

- [ ] Sun definition (`pkgs/sunshine-starmap/flavors/*.json`), installer modules/hooks, the app catalogue (`catalogue.toml`) and the ISO package list agree with the change.
- [ ] `sunshine-update`, `sunshine-doctor`, restore points (snapshots), `bootguard` and `sunshine-repo` still work with it; the doctor reports problems this change can cause.
- [ ] Packaging policy respected: real upstream names, version lowered to n-1 when taking over an upstream package, no wrapper packages, metapackages hold only Sunshine packages, **a new package gets its own repository**.
- [ ] Signing: nothing signs or publishes from this PR; no keys, tokens, passwords or personal data in files, logs or screenshots.
- [ ] Licence: code GPL-3.0-or-later (network services AGPL-3.0-or-later; images under the SunshineOS Image License). Third-party material keeps its owner's licence and notice.
- [ ] Documentation updated: README (English and Ukrainian where both exist), the task hub in `TODO/tasks/`, the site if user-visible.

## Commits

- [ ] Commit messages follow `COMMIT_MESSAGE_GUIDELINES.md`.
- [ ] Commits carry the author's own identity (use the GitHub noreply address); no tool or assistant trailers.
- [ ] The PR is focused: no unrelated changes.

## Screenshots / output

(Required for anything visible: installer pages, themes, wallpapers, desktops, terminal output.)

## Additional context

