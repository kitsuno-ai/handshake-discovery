# Contributing to Kitsuno Handshake Discovery

Contributions take exactly one form: opening a pull request that adds, removes, or corrects an entry in `feeds.json`.

## Adding yourself

See [README.md](README.md#how-to-add-yourself).

## Correcting an existing entry

If your `well_known_url` changed, your `operator_name` changed, or there's a typo in your entry — open a PR with the correction. Same review criteria as adding: the URL must resolve and the document must validate.

## What's not accepted

- **Code changes.** This repository has no code. It's a JSON file and documentation.
- **Marketing copy in entries.** Operator description, capabilities, and verifier keys all live in the operator's own well-known doc. The registry deliberately doesn't duplicate them.
- **Adding operators on someone else's behalf** without their consent. If you want to list a third party, ask them to open the PR themselves. The registry is opt-in.
- **Editorial commentary** in the `feeds.json` file. Comments belong in PRs and discussion threads.

## Disagreements about inclusion

If you think an operator should not be in the list (impersonation, broken endpoints, abuse), open an issue. If you want a stricter inclusion policy than this list applies, fork the repository — that is the protocol-level answer, by design.

## Code of conduct

Be civil. Disagreements about technical details are normal and welcome. Personal attacks, harassment, or attempts to coerce maintainers are not.

## License

By contributing you agree your contribution is licensed under the Apache License 2.0.
