# Endform for Claude

[Endform](https://endform.dev) runs your existing Playwright suite in parallel, up to 10x faster, and helps you keep it healthy as it grows.

This plugin adds three skills and the Endform MCP server to Claude Code:

- [endform-playwright-setup](skills/endform-playwright-setup/SKILL.md): choose first journeys or connect an existing suite, CI and previews.
- [endform-playwright-verify-changes](skills/endform-playwright-verify-changes/SKILL.md): check a user-facing change from existing Playwright checkpoints and share replays.
- [endform-playwright-maintain-suite](skills/endform-playwright-maintain-suite/SKILL.md): investigate red CI, flakes, speed and gaps in assertions.

## Use

Ask Claude, for example:

- "Set up Endform so our tests run on it in CI"
- "Which of our e2e tests are flaky?"
- "The checkout test only fails in CI, can you look into it?"
- "Quarantine the flaky search test so it stops blocking our PRs"

## MCP server

The plugin adds the remote Endform MCP server at `https://endform.dev/mcp`. Run `/mcp` in Claude Code and sign in with your Endform account. You choose all your organizations or a single one when you connect.

## Data and privacy

Your agent may run the Endform CLI, the [`endform` package on npm](https://www.npmjs.com/package/endform). The CLI sends the Playwright tests you select, what they need to run, and their results to Endform.

By default, `endform verify` uses an AI model from OpenAI to run checks and write the results. You can also configure your own model.

The remote MCP server only uses data already in your Endform account. See our [privacy policy](https://endform.dev/privacy) for more details.

## License

[MIT](LICENSE)
