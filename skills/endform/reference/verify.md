# Autonomous verification from Playwright checkpoints

`endform verify` runs one or more autonomous AI verification checks in parallel on Endform's remote infrastructure. Each check runs an existing Playwright test up to a checkpoint, then hands the live browser to an agent to test a hypothesis. Checks share `webServer`, `globalSetup`, and Playwright setup projects. Each reports a verdict (`pass`, `fail`, `inconclusive`, or `error`), findings, and a replay URL.

```bash
npx endform@latest verify '{"checks":[{"title":"Checkout discount","hypothesis":"Applying a valid discount code lowers the total.","instructions":"Use code SAVE10.","file":"tests/checkout.spec.ts","test":"Checkout > places an order","after":"await checkout.open()"}]}'
npx endform@latest verify plan.json
npx endform@latest verify - < plan.json
npx endform@latest verify --config playwright.config.ts --organization-id <organization-id> plan.json
```

- `<PLAN>` accepts `-` (stdin), a path to a JSON file, or inline JSON.
- `checks` (1 to 20 entries) specifies the checks to run in parallel. Each entry takes:
  - `title` (required): short check name, up to 120 characters.
  - `hypothesis` (required): the expected behavior to verify.
  - `file` (required): literal test file path relative to the working directory.
  - `test` (required): exact resolved leaf title or full `describe > test` path.
  - `instructions` (optional): guidance for the agent.
  - `after` (optional): copy a literal snippet unique to one top-level expression statement or variable declaration in the test body. The agent takes over after that whole statement runs. Omit it to start before the first body statement.
  - `project` (optional): one exact Playwright project name to disambiguate matches.
- Progress prints to stderr and the final structured JSON result (`verifyRunId`, `status`, `runUrl`, and per-check `verifyCheckId`, `title`, `hypothesis`, `instructions`, `checkUrl`, `verdict`, `summary`, `findings`) prints to stdout. The command exits 0 only when all checks pass.
- With the local MCP server, use `verify_start`, `verify_status`, and `verify_stop`.
