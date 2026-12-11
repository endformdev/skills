# Autonomous verification from Playwright checkpoints

`endform verify` runs one or more autonomous AI verification checks in parallel on Endform's remote infrastructure. Each check boots an existing Playwright test (reusing your `webServer`, `globalSetup`, and Playwright setup projects once) up to a checkpoint line, hands the live browser over to an autonomous verification agent to verify a natural-language goal, and reports a structured verdict (`pass`, `fail`, `inconclusive`, or `error`), findings, and replay URLs.

No model configuration, API keys, or `playwright-intent` installation is required — `endform verify` uses Endform's managed default model out of the box (routed via Endform's proxy through Cloudflare AI Gateway / OpenAI). If the selected Playwright project configures `use.intent.model` (with credentials when using a gateway string model), your configured model takes precedence.

```bash
npx endform@latest verify '{"checks":[{"goal":"Verify checkout total updates after applying discount code","testFileFilters":["tests/checkout.spec.ts:47"],"line":72}]}'
npx endform@latest verify plan.json
npx endform@latest verify - < plan.json
npx endform@latest verify --config playwright.config.ts --organization-id <organization-id> plan.json
```

- `<PLAN>` accepts `-` (stdin), a path to a JSON file, or inline JSON.
- `checks` (1 to 20 entries) specifies the checks to run in parallel. Each entry takes:
  - `goal` (required): what the agent should verify from the checkpoint.
  - `testFileFilters`, `grep`, `grepInvert`, `project`: Playwright-style selectors that must resolve to a single test. A `testFileFilters` entry may include a declaration line like `tests/checkout.spec.ts:47`.
  - `line` (optional): 1-based source line to start verifying before; defaults to the first statement inside the test body.
  - `maxSteps` (optional, 1..=100, default 20): maximum agent steps.
  - `budgetSeconds` (optional, 1..=600, default 300): maximum wall-clock seconds.
- Progress prints to stderr and the final structured JSON result (`verifyRunId`, `status`, `runUrl`, and per-check `verifyCheckId`, `checkUrl`, `verdict`, `summary`, `findings`) prints to stdout. The command exits 0 only when all checks pass.
- With the local MCP server, use `verify_start`, `verify_status`, and `verify_stop`.
