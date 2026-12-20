# Contributing to MForce Enhanced Framework

We welcome bug fixes, compatibility improvements for Termux and Linux,
accessibility work, documentation, privacy reviews and focused new modules.

For your first pull request, see the [six-step checklist](START_HERE.md).
The [contributor guide](social/how_to_contribute.md) covers setup, testing
and the project layout.

## Good first issues

Start with an open issue labeled
[`good first issue`](https://github.com/GotUrBack-Public/MForce-Enhanced-Framework/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
Use the other labels to narrow your search.

- `up-for-grabs` means the issue is available to claim.
- `help wanted` means maintainers welcome help from contributors.
- `difficulty:easy` describes complexity. `size:small` describes scope.
- `type:docs` and `topic:docs` identify documentation work.

Choose an unassigned issue and check for an existing pull request. Read
the issue and the files it mentions, then leave a comment describing the
change you plan to make. Ask about unclear requirements before starting.

## From issue to pull request

1. Review the project’s security and conduct policies below.
2. Fork the repository and create a branch with a descriptive name.
3. Keep the change focused on one issue. Update tests and documentation
   to match the behavior.
4. Run `python3 -m unittest discover -s tests -v`.
5. Follow the [pull request checklist](.github/PULL_REQUEST_TEMPLATE.md).
   Link the issue, report test results and disclose material AI assistance.

Do not post secrets, private scan output or vulnerability details publicly.
For sensitive findings, follow [SECURITY.md](SECURITY.md). For project data
handling, consult [DSGVO/](DSGVO/README.md).

- [Contributor credits](social/contributors.md)
- [AI usage policy](social/ai_usage.txt)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [MIT License](LICENSE)
