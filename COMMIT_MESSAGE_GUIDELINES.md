[English](COMMIT_MESSAGE_GUIDELINES.md) | [Українська](COMMIT_MESSAGE_GUIDELINES.uk.md) | [Español](COMMIT_MESSAGE_GUIDELINES.es.md) | [Français](COMMIT_MESSAGE_GUIDELINES.fr.md)

# Commit message guidelines

- First line: what changed, in the imperative, at most about 72 characters. Name the component first: `sunshine-update: run the repository order check before syncing`.
- Optional body after a blank line: why, what you tested, what you did not.
- One logical change per commit; tests and documentation of that change go in the same commit.
- Reference issues with `Fixes #123`.
- Package changes name the package and version: `sunshine-base 0.9-97: ...`.
- Do not put secrets, personal data, local paths or screenshots of private data in messages.
- Author with your own identity; the GitHub noreply address is fine. No tool or assistant trailers.
- Never rewrite published history or move a published tag.
