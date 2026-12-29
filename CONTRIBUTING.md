# Contributing

PRs that keep skills aligned with [docs.cartesia.ai](https://docs.cartesia.ai) and OpenAPI are welcome.

Prefer **links** over copying values that drift (version date lists, exact field names). **cartesia-api** covers REST/WebSocket + SDKs. **cartesia-agents** covers Managed Agents through the Cartesia MCP; link the [Managed Agents docs](https://docs.cartesia.ai/agents/introduction) instead of copying them, and leave tool arguments to the MCP tool descriptions.

## Releases

Versions, tags and the changelog are managed by [release-please](https://github.com/googleapis/release-please). Don't edit the `version` field in the plugin manifests by hand.

PRs are squash merged, so the PR title becomes the commit on `main`. Use a [Conventional Commits](https://www.conventionalcommits.org/) title, such as `feat: add cartesia-agents-testing skill` or `fix: correct the Cursor MCP config`. Titles without a type prefix are ignored by release-please.

Release-please keeps a `release: x.y.z` PR open on `main`. Merging it updates `CHANGELOG.md` and the versions in `.codex-plugin/plugin.json`, `.antigravity-plugin/plugin.json` and `.cursor-plugin/plugin.json`, then creates the tag and GitHub release.
