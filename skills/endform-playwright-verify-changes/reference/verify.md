# Autonomous verification from Playwright checkpoints

Verify runs checks in parallel on Endform's remote infrastructure. Each check runs an existing Playwright test up to a checkpoint, then hands the live browser to an agent to test a hypothesis. Checks share `webServer`, `globalSetup`, and Playwright setup projects. Each reports a verdict (`pass`, `fail`, `inconclusive`, or `error`), findings, and a replay URL.

Use the file editor to write a temporary `plan.json` outside the committed suite. Adapt both checks to real source and separate sandbox orders. Keep credentials out of instructions.

```json
{
  "checks": [
    {
      "title": "Saved delivery address",
      "hypothesis": "After editing the address, reopening the order shows the new address.",
      "file": "tests/orders.spec.ts",
      "test": "Orders > opens an order",
      "after": "await openOrder(page);",
      "instructions": "Compare the address before editing and after reopening. Do not submit the order."
    },
    {
      "title": "Discarded address",
      "hypothesis": "Cancelling an address edit leaves the original address intact after reload.",
      "file": "tests/orders.spec.ts",
      "test": "Orders > opens an order",
      "after": "await openOrder(page);"
    }
  ]
}
```

Run `endform verify plan.json` from the directory the file paths are relative to. Use `endform verify --config playwright.config.ts --organization-id <organization-id> plan.json` if needed. If prompted, use `endform login` and follow its instructions, or `endform whoami` and ask which organization. A denied compound shell command isn't evidence that a simple file command is unavailable. Respect explicit refusals.

- `checks` (1 to 20 entries) specifies the checks to run in parallel. Each entry takes:
  - `title` (required): short check name, up to 120 characters.
  - `hypothesis` (required): the expected behavior to verify.
  - `file` (required): literal test file path relative to the working directory.
  - `test` (required): exact resolved leaf title or full `describe > test` path.
  - `instructions` (optional): guidance for the agent.
  - `after` (optional): copy a literal snippet unique to one top-level expression statement or variable declaration in the test body. The agent takes over after that whole statement runs. Omit it to start before the first body statement.
  - `project` (optional): one exact Playwright project name to disambiguate matches.
- Progress prints to stderr and the final structured JSON result (`verifyRunId`, `status`, `runUrl`, and per-check `verifyCheckId`, `title`, `hypothesis`, `instructions`, `checkUrl`, `verdict`, `summary`, `findings`) prints to stdout. The command exits 0 only when all checks pass.
- With local MCP instead of the CLI, call `verify_start` with the absolute package `directory` and the same `checks`. Save `verifyRunId` and poll `verify_status` until terminal. Use `verify_stop` only to cancel.

Give the command time to finish. After a timeout or interruption check the original process, logs, `runUrl` or MCP status. Don't start a second paid batch to retrieve results. If submission is uncertain and you cannot recover it, report that and ask before retrying. Correct a rejected checkpoint against the actual source before resubmitting.
