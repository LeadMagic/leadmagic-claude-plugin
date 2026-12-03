# Contributing to LeadMagic for Claude

This repository is the public Claude plugin package. It declares one hosted, OAuth-authenticated business connector and supplies the prompts that use it. The hosted LeadMagic service defines the tools, arguments, and returned results. Use the [public Claude setup and privacy guide](https://leadmagic.io/docs/mcp/setup#claude-setup-and-privacy) and current service contract when evaluating a package change.

## Source layout

| File or directory | Contract |
| --- | --- |
| [.claude-plugin/plugin.json](.claude-plugin/plugin.json) | Plugin identity, version, publisher, listing metadata, and privacy policy. |
| [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) | The `leadmagic-plugins` marketplace installs the `leadmagic` entry from the repository root. The marketplace metadata and entry versions match the plugin manifest. |
| [.mcp.json](.mcp.json) | One HTTP server named `leadmagic-business`, at the public Claude-specific MCP URL. Claude uses browser OAuth. |
| [commands/](commands/) and [skills/](skills/) | Three commands and two skills. Each declares scalar YAML frontmatter and denies local tools. Paid lookup prompts use `preview_cost` and obtain approval before using the lookup tool. |
| [README.md](README.md), [CHANGELOG.md](CHANGELOG.md), and [PUBLICATION.md](PUBLICATION.md) | User install and listing copy, version history, and release procedure. |

Keep the plugin's components in their default directories. GitHub Actions performs contributor checks from its workflow YAML. The distributed plugin consists of manifest, prompt, documentation, and image files. Changes to the supported command or skill list require a matching update to its validation contract and documentation.

## Test a checkout

Use Claude Code from [Anthropic’s supported installation](https://code.claude.com/docs/en/overview) and run these commands from the repository root. The version used by CI is declared in [the workflow](.github/workflows/validate-plugin.yml).

```sh
claude plugin validate --strict .
claude plugin validate --strict --profile directory .
git diff --check
```

The first command checks what Claude Code can load. The second enforces the local directory-profile checks. Anthropic runs additional validation, safety scanning, and review in the developer portal. [Claude Code validator](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory) · [Directory checklist](https://claude.com/docs/plugins/pre-submission-checklist)

For a user-visible change, start Claude Code with `claude --plugin-dir .`. Confirm the three `/leadmagic:…` commands, the two skills and the `leadmagic-business` connection. Use `/reload-plugins` after editing the checkout. For an authorized connection smoke, authenticate through Claude Code and run the credit balance command. Verify that paid lookup instructions show the cost and ask for approval. Use synthetic input for examples and keep live customer records and credentials out of PR evidence. [Develop without a marketplace](https://code.claude.com/docs/en/plugins/create#develop-without-a-marketplace)

## GitHub checks

| Check | What it verifies | Local follow-up |
| --- | --- | --- |
| [Validate plugin](.github/workflows/validate-plugin.yml) | JSON, canonical IDs, privacy URL, root marketplace source, exact hosted MCP configuration, expected prompts, frontmatter and tool restrictions, and relative Markdown targets. Runs a pinned Claude Code CLI in both strict validation modes. | Read the first failing step, fix the named file, and rerun both strict commands. Use `actionlint` when editing a workflow. |
| [Public file safety](.github/workflows/public-files.yml) | The checked-out Git commit's tracked tree, file modes and types, file count and text sizes, approved listing icon, publisher, license, and version parity. | Review `git ls-tree -r HEAD` and commit a candidate before reproducing a tracked-tree failure. Update all three manifest version fields together for a release. |
| CodeQL and GitHub secret scanning | GitHub surfaces code scanning separately. Secret scanning and push protection cover credential exposure. | Check the Security tab or the failing run. Report a potential exposure through [SECURITY.md](SECURITY.md). |

Both repository workflows run for PRs targeting `main`, pushes to `main`, and manual dispatch. New commits supersede older runs of the same PR. Main and manual runs use their own run IDs. The jobs use a read-only repository token. CI runs package checks without a LeadMagic login or model API key. It produces validation logs. The developer portal and hosted service have separate release evidence.

## Open and land a change

1. Scope the PR to the package, workflows, or docs in this repo. For a hosted MCP change, use the owning runtime release process and compare the resulting contract before updating the plugin.
2. Include the local checks you ran and what changed for users and reviewers. Use a release version and changelog entry when changing the distributed behavior or listing. For a documentation or workflow maintenance change, record the change under Unreleased.
3. Verify the PR's exact head. The normal `main` protection requires both named checks, a current base, one approving review, and resolved review conversations. Main uses linear history. Review the new checks after any change to the PR head.
4. Check the committed content and Actions run on `main` after merge. For a package release, follow the [publication guide](PUBLICATION.md) and record the marketplace and directory state separately.

If a required status is missing, inspect the PR's target and the triggering workflow before retrying. For a catalog rejection, use the portal's exact revision and finding. A successful GitHub run establishes package validation on its commit. Anthropic establishes directory approval and publication.
