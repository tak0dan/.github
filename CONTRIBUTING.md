[English](CONTRIBUTING.md) | [Українська](CONTRIBUTING.uk.md) | [Español](CONTRIBUTING.es.md) | [Français](CONTRIBUTING.fr.md)

# Contributing to Sunshine OS

Thank you for helping. This applies to every Sunshine OS repository (the distribution, the site, the tools, the packages and the art). A repository may add stricter rules of its own.

## Principles

1. **Tests first.** A change without a test that fails before and passes after is not finished. Say what you tested and what you did not.
2. **Compatibility.** Every sun, firmware mode, file system and an upgrade of an existing installation. Arch-based suns must install **offline**; the installer uses the network when it exists and falls back to what is on the image.
3. **Integration.** The distribution is one system: the installer, the Starmap, the update engine, the doctor, snapshots, the signed repositories, the site and the docs must agree after your change.
4. **No invented values.** Colours, spacing, sizes and timings come from formulas or detection, not constants picked by eye.
5. **Honest status.** Documents, the site and sun descriptions say what was tested. Untested means untested.

## Workflow

1. Fork the repository and branch from `main` (`feature/...`, `fix/...`, `docs/...`).
2. Make the change with its tests.
3. Run the repository's suite (see its README, usually `python3 -m unittest discover -s test` or the `test/` scripts) with a scratch `HOME`. Tests must never touch real `/etc`, real disks, credentials or the user's queue.
4. For system changes, run it in QEMU (a qcow2 disk, never a real block device) and write down what you saw.
5. Open a pull request using the template. Fill every section; write "n/a" with the reason where something does not apply.
6. Keep the PR small and focused. Answer review comments with commits, not rebases of reviewed work, unless asked.

## Requirements by area

- **Packages:** build from the original upstream source; take over an upstream name only with the real name and a lower version (n-1); no wrapper packages; metapackages (`sunshine-edition-*`, `sunshine-moon-*`) depend only on Sunshine packages; every new package has **its own repository**; dependencies as "this version or higher".
- **Repository order** in `pacman.conf`: core, extra, multilib, chaotic-aur, sunshine, then others (missing ones are skipped, the rest keep their order).
- **Suns:** a new or changed sun updates its definition, installer hook, art package, tools (for non-Arch bases the matching `sunshine-tools-*` repository), tests, and the docs. It stays `available: false` until an installation test passes.
- **Scripts:** `bash -n` and the repository's lint pass; no hardcoded user paths; detect, do not assume.
- **Security:** no secrets, keys, tokens, passwords, personal names, emails or dates in commits, logs, screenshots or test fixtures. Signing keys and publishing belong to the maintainer.
- **Art and text:** images follow the SunshineOS Image License; keep third-party licences and notices; keep English and Ukrainian in step where both exist.
- **Licences:** code is GPL-3.0-or-later; network services AGPL-3.0-or-later. By contributing you agree your work is released under the repository's licence.

## Commit messages

See `COMMIT_MESSAGE_GUIDELINES.md`. Use your own identity (the GitHub noreply address is fine) and no tool or assistant trailers.

## Review

A maintainer merges after: tests pass (CI where it exists and your own run), the checklist is complete, compatibility and integration items are answered, and the change does not weaken an existing guarantee (offline install, rollback, signed updates).

## Questions

Open a GitHub Discussion or an issue in the relevant repository.
