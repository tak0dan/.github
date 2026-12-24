[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Français](README.fr.md)

# Community health files

Default pull request template, contributing guide, commit message guidelines and issue templates for every Sunshine OS repository that does not carry its own. GitHub applies them automatically to the repositories of this account.

| File | What it is |
| --- | --- |
| `.github/PULL_REQUEST_TEMPLATE.md` | the pull request template: description, type of change, tests (required), compatibility, integration, packaging, honest status |
| `.github/ISSUE_TEMPLATE/bug.yml`, `feature.yml` | issue forms |
| `CONTRIBUTING.md` | the pull request policy: tests first, compatibility (every Sun, firmware mode, file system, upgrades; Arch-based Suns install offline), integration, no invented values, honest status; requirements by area; review |
| `COMMIT_MESSAGE_GUIDELINES.md` | how to write a commit message; your own identity, no tool or assistant trailers |

A maintainer merges after the tests pass, the checklist is complete and the change does not weaken an existing guarantee (offline install, rollback, signed updates). A repository may add stricter rules of its own.

Translations (English, Українська, Español, Français): `CONTRIBUTING` and `COMMIT_MESSAGE_GUIDELINES` have `.uk.md`, `.es.md` and `.fr.md` versions; the pull request template and the issue forms are multilingual in one file. The product terms Sun and Moon stay in English in every language.
