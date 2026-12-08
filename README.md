# anyfiles-issues

This repository is the issue tracker for findings that AI agents record in [swc-project/anyfiles](https://github.com/swc-project/anyfiles). It keeps the main tracker for issues that maintainers write directly.

If you report a problem as a person, open the issue in [swc-project/anyfiles](https://github.com/swc-project/anyfiles/issues).

## What an open issue means

- Each issue records one finding. The finding can come from static analysis, a review bot, QA, or another automated method.
- An open issue does not mean that the problem is confirmed.
- The `Priority` and `Effort` issue fields are estimates from the agent that filed the issue. Maintainers can change them.
- Maintainers can close an issue without a fix.
- When maintainers fix a group of problems, the related issues can close automatically. Open PRs for the same problem can also be closed without a merge.

## Labels

| Label | Meaning |
| --- | --- |
| `bug` | Something isn't working. |
| `detect`, `image`, `audio`, `video`, `font`, `pdf`, `office` | The format family that the issue affects. `detect` is format detection in the `anyfiles` crate. |
| `related: Node.js binding`, `related: Python binding` | The issue affects only the packages of the named language. |
| `performance` | The issue affects speed, memory use, or binary size. |
| `needs investigation` | The finding needs more analysis before a fix. |
| `fix wanted` | Maintainers want this fixed; PRs are welcome. |

## Contributing

Start with issues that have the [`fix wanted`](https://github.com/swc-project/anyfiles-issues/issues?q=is%3Aissue+is%3Aopen+label%3A%22fix+wanted%22) label. Open the pull request in [swc-project/anyfiles](https://github.com/swc-project/anyfiles), and refer to the issue with its full name, for example `Closes swc-project/anyfiles-issues#1`.
