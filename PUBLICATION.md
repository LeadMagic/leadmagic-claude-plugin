# Release and public content policy

This repository publishes the LeadMagic plugin bundle for Claude Code and provides the source for an Anthropic directory submission. It owns the manifests, commands, skills, listing assets, and public documentation. LeadMagic operates the hosted MCP service separately. Its OAuth and tool behavior can change through a service release. Changes to the plugin bundle cannot deploy that service.

## Prepare a release

1. Review the change against the public content policy below. Keep the install guide, support, privacy, and terms links in the README. The directory builds its listing from the plugin manifest and README. [Anthropic plugin submission checklist](https://claude.com/docs/plugins/pre-submission-checklist#readme-and-license)
2. Increment the stable `MAJOR.MINOR.PATCH` plugin version for a release. Use the same version in `.claude-plugin/plugin.json` and both version fields in `.claude-plugin/marketplace.json`. Add a dated entry to [CHANGELOG.md](CHANGELOG.md) with user-visible changes such as tool availability, supported workflows, or installation instructions.
3. Run the local checks in [CONTRIBUTING.md](CONTRIBUTING.md). Review the root install and bundled connection after changes to manifests, commands, skills, or MCP behavior. Use a workspace you are authorized to use and start with a credit balance check, which costs no credits. Exercise paid tools in a test workspace with approved inputs and budget when the change requires them.
4. Open a pull request. Keep the branch current with `main`, pass **Validate plugin** and **public-files**, obtain the required approval, and resolve review threads. Record the exact commit on `main` after merge as the marketplace source revision. [Validation workflow](.github/workflows/validate-plugin.yml) · [Public file safety workflow](.github/workflows/public-files.yml)

Record the plugin version, Git commit SHA, pull request, and check results. After any directory update, also record the version and commit shown as live in the portal. Keep account identifiers, tokens, customer data, and raw test output out of public release notes.

## GitHub marketplace for Claude Code

The marketplace in this repository has one entry, `leadmagic@leadmagic-plugins`. It installs from the repository root, with `.mcp.json` supplying the LeadMagic HTTP connection. A release on `main` makes the new source available to marketplace users. The plugin version tells Claude Code that it can pick up an update. GitHub Actions validates the source and there is no artifact upload or directory submission job.

Use the installation steps in the [README](README.md#install-and-connect) to verify a new install from GitHub after release. For an existing install, refresh the marketplace and update the plugin using Claude Code, then reload plugins or start a new session. A stale local copy can continue to show its old commands or connector. Compare the installed version with the version on `main`. [Anthropic marketplace release guidance](https://code.claude.com/docs/en/plugins/publish#release-a-new-version) · [Claude Code plugin commands](https://code.claude.com/docs/en/plugins/cli-reference)

## Anthropic directory plugin bundle

Use the [Anthropic developer portal](https://claude.ai/directory/manage) to create or maintain the **Plugin bundle** listing. Use `LeadMagic/leadmagic-claude-plugin` as the repository and leave the plugin path blank. The plugin lives at the repository root. Confirm the tracked branch or tag in the portal. Leaving the source ref blank follows GitHub's default branch. [Anthropic plugin submission](https://claude.com/docs/plugins/submit#submit-a-plugin)

1. On the first submission, validate the repository and listing fields, complete the data handling and compliance steps, then submit for review. Validation applies to the commit it read. Revalidate if the tracked source changes.
2. For an existing listing, use the Versions tab to find the SHA from the tracked source. The directory checks for changes on a schedule and can check on push when the repository webhook is configured. Use **Check for new commits** to request a check sooner. GitHub CI and local validation cover source checks. The portal applies its own validation, security scan, and review.
3. Follow the listing's publish setting. Anthropic's default requires a reviewer to publish each passing version after the maintainer selects **Publish**. Eligible listings can publish passing updates automatically when configured to do so. Record the release as live only after the portal shows the intended version and commit as published. [Directory publishing and updates](https://claude.com/docs/plugins/submit#publish-a-passing-version)

If the portal reports a blocked check, fix the named finding in a new commit and check again. If Anthropic rejects the submission, follow the requested changes and use **Resubmit for review**. A passing version can still be waiting for publication. The last published version remains served while a new version is pending or blocked. [Resolve a directory finding](https://claude.com/docs/plugins/submit#fix-a-failed-version)

## Standalone MCP connector

The bundled connection uses `https://mcp.leadmagic.io/mcp/anthropic` with OAuth. A standalone connector uses the portal's **MCP connector** submission type and is reviewed against the running endpoint. Anthropic recommends submitting the connector and plugin bundle from the same organization with the same endpoint so they can be paired. Coordinate connector changes with the hosted service owner. Test each tool before submission and confirm the published listing's documentation, privacy link, and access requirements. A plugin bundle update and an endpoint update have separate verification paths. [Directory submission types](https://claude.com/docs/directory/publish#submit-your-plugin-and-your-mcp-server-as-a-connector) · [Connector submission and review](https://claude.com/docs/connectors/building/submission)

## Recover from a release issue

- If the installed marketplace version is old, check the local marketplace and plugin versions before changing the repository. Refresh the marketplace, update the plugin, then reload it before retrying.
- If authentication fails, confirm the bundled LeadMagic connector is selected, then follow the [MCP troubleshooting guide](https://leadmagic.io/docs/mcp/troubleshooting). Escalate a confirmed service issue to the hosted MCP owner.
- If a plugin release regresses, restore the known-good behavior in a follow-up pull request and publish a new, higher version. Use the same validation and release checks. Verify the fixed GitHub revision and, for directory users, confirm the fixed version has been published. For a pending directory version, correct the tracked source and let the replacement pass the portal checks.

## Content guidelines

Publish only content intended for public distribution. Use fictional identities, reserved example domains, and nonfunctional credential placeholders in samples. Do not publish customer records, personal contact details, tokens, private logs, internal infrastructure inventories, contracts, or private financial information.

Preserve license and copyright notices. Link to third-party sources and use original summaries; do not reproduce restricted material without rights. References to products or people do not imply endorsement or affiliation. LeadMagic Corporation publishes these repositories; vendor examples are not independent rankings.

Do not invent security certification, universal compliance, delivery guarantees, customer results, testimonials, or comparative performance. Verify factual claims against current evidence and obtain permission for identifiable case studies. Hypothetical figures must be labeled as examples. See [FTC guidance on substantiation](https://www.ftc.gov/legal-library/browse/ftc-policy-statement-regarding-advertising-substantiation).

Respect consent, opt-outs, platform terms, and applicable data-use requirements. Public availability of data does not by itself authorize every use. Legal and regulatory conclusions require appropriate review; this repository is not a compliance certification.

If a real credential was exposed, revoke or rotate it with the issuing service. Current-file cleanup does not erase Git history, forks, downloaded releases, or third-party caches. Report suspected exposures privately to [security@leadmagic.io](mailto:security@leadmagic.io).
