# Public release checklist (preview)

- Review the exact file list and new history; never import project history.
- Confirm the secret/data scan is clear and inspect all scanner exceptions manually.
- Confirm fixtures are synthetic, with no real IDs, names, emails, amounts, logs, SQLite or exports.
- MIT license and copyright notice are set to `Copyright (c) 2026 Oshino`; verify this exact notice is retained in the release archive.
- Review `THIRD-PARTY-NOTICES.md` and package metadata; add notices if dependencies or external source are introduced later.
- Review README, setup and safety limits.
- Run `npm test` and `npm run scan` from a clean checkout.
- Only after owner review, create the Public repository and publish the reviewed commit.

For a Notion workspace change, update [the reference definition](notion-workspace.json), the setup and acceptance steps, and the adopting deployment's private version mapping together. Verify all logical relations, targets, variables, formulas, and view filters resolve in a new environment. Reopen saved UI-only actions to compare their order and targets. Check the exact staged Public diff for workspace URLs, instance IDs, credentials, customer or business document data, and screenshots before publication. After publishing, read back the immutable commit and confirm it contains the same reviewed configuration. Repeat this process when the host trigger changes.
