# Find and fix failing, flaky, and slow tests

Contents: [analytics](#analytics), [samples](#samples), [test-attempt](#test-attempt), [Filters](#filters), [Reading the output](#reading-the-output), [Diagnose setup and performance](#diagnose-setup-and-performance), [Fix a failing or flaky test](#fix-a-failing-or-flaky-test), [Quarantine a test](#quarantine-a-test), [Limit concurrency](#limit-concurrency).

`analytics` and `samples` print JSON and use the active login or `ENDFORM_API_KEY`. If prompted, run `endform login` and follow the instructions. For several organizations use `endform whoami`, ask which one and pass `--organization-id <id>`. Confirm the organization matches when combining CLI and MCP evidence.

Both MCP servers offer `analytics_query`, `samples_query`, `test_attempt_inspect`, `test_attempt_step`, `test_attempt_replay` and quarantine tools. Only local MCP can execute suites: follow `suite_run_start` with `suite_run_status`. If evidence or execution is unavailable, state the gap rather than inferring a result.

Two datasets: `suite-runs` is one Endform run of a suite, `test-runs` is one test inside a suite run. Use `analytics` to find a trend, `samples` to inspect the matching executions, and `test-attempt` to see what one attempt did.

## analytics

`--metric` is `count`, `pass-rate`, or `average-duration`. `--group-by` is `outcome`, `branch`, `test`, or `project`. Suite runs cannot group by test or project. The response has an `interval`, a `unit`, and one series per group. When grouped by test, `group` is the test ID and `test` gives its file, describes, and name.

```bash
endform analytics suite-runs --metric count --group-by outcome
endform analytics suite-runs --metric pass-rate --group-by branch --period 2W
endform analytics test-runs --metric pass-rate --group-by test --where 'branch = main'
endform analytics test-runs --metric count --group-by test --where 'branch = main, testRun.outcome = pass, testRun.testAttemptsCount > 1'
endform analytics test-runs --metric average-duration --group-by test --period 7D
endform analytics test-runs --metric average-duration --group-by project --period 24H --ending-at <iso-timestamp>
```

## samples

`--limit` defaults to 10, maximum 50. When the response has `nextCursor`, pass it to `--cursor` for the next page. Test-run samples include every attempt in order with error message, error location, and OpenTelemetry trace id when available.

```bash
endform samples test-runs --where 'testRun.outcome = fail'
endform samples test-runs --where 'testRun.outcome = pass, testRun.testAttemptsCount > 1' --period 30D --limit 25
endform samples test-runs --where 'testRun.durationSeconds > 30' --limit 10
endform samples test-runs --where 'suiteRun.id = sr_123, testRun.outcome = fail'
```

When a check fails, filter by the commit the check ran on:

```bash
endform samples test-runs --where 'commitSha = <head-sha>, testRun.outcome = fail' --period 30D
```

When `analytics` or `samples` finds nothing, the response includes `organizationHasRuns`: `true` means the organization has runs but none match, and `false` means it has never run its own tests.

## test-attempt

Each test-run sample lists its attempts in `testAttempts`, and an attempt's `id` is the test attempt ID.

```bash
endform test-attempt inspect <testAttemptId>
endform test-attempt step <testAttemptId> --span-id b970cda23596ca62
endform test-attempt replay <testAttemptId> --highlight "b970cda23596ca62 Pay button stays disabled"
```

- `inspect` lists every step with its span ID and says whether the attempt behaved as the test usually does, and what changed if not. For a failed or changed attempt it also shows a reference run, a recent passing run of the same test. It downloads both traces and prints where they are.
- `step` shows screenshots at the start and end of a span, and the requests, console messages, and errors in between. Repeat `--span-id`, up to 10 times, to cover a range. Pass the reference run's attempt ID to see what the passing run did.
- `replay` prints links that play the attempt beside its reference run, opened on the failed step or the first `--highlight`. Each highlight is one quoted value: a span ID, optionally `:start`, and a caption.

To tell whether a change caused a failure, inspect the latest attempts on its branch (`--where 'branch = <name>'`, the head branch for a pull request). A failure can come from the change, a flaky test, or the default branch. Give a replay with the answer so the user can check it.

## Filters

`--where` takes comma-separated `key operator value` clauses. Run `endform samples --help` for the complete list of keys and operators. The keys map directly to response paths, so a filter on `testRun.outcome` reads the same field in the output. Suite run outcomes are `pass` or `fail`, test run and attempt outcomes can also be `skip`, durations are seconds.

`--period` is an integer followed by `H`, `D`, `W`, or `M`, default `7D`. `--ending-at` fixes the end of the window.

## Reading the output

Filter to failures and keep limits small. Summarize an error to its first meaningful frame instead of pasting the whole stack. When several tests fail with the same error message, report the shared cause once.

## Diagnose setup and performance

Compare slow samples with earlier passes. Separate repeated fixture cost, retries, long individual steps and time waiting for a shared service. Compare suite wall time separately: parallel test durations don't add up to elapsed time. Check `fullyParallel` per project and independent fixtures before increasing parallelism. A file with `fullyParallel: false` runs together, but a retry cannot depend on earlier tests. Measure again with comparable inputs.

For missing files or variables, inspect `endform test --debug` for the affected selection. Merge the narrowest `additionalFiles` globs or `environmentVariables` patterns into the existing Endform config, looking up to the repository root. Use `endform migrate-config` for legacy `endform.jsonc` or `endform.json` rather than shadowing it with a second config. Keep secrets out of reports.

## Fix a failing or flaky test

1. For a known failure, start with the actual attempt or find it in `samples`. Read the error message and location of each attempt, including failures before a passing retry.
2. Compare the failed step with a passing reference using `test-attempt inspect` and `step`. Use the reference attempt's own span IDs. If none exists, say so and look for a comparable passing sample.
3. Use `analytics` to check when the pattern started and which branches and projects it affects. Test a suspected race or state leak with independent fixtures. For failures under load see [Limit concurrency](#limit-concurrency).
4. Fix the test or the app. Wait for what the test needs instead of adding `page.waitForTimeout()` or `force: true`: use web-first assertions such as `await expect(page.getByRole("button", { name: "Pay" })).toBeEnabled()`, which retry until they pass, wait for a request with `page.waitForResponse()`, and find elements by role, label, or text instead of CSS selectors.
5. Check the fix on Endform. Choose a repeat count appropriate to the cost and flake rate:

   ```bash
   endform test tests/checkout.spec.ts:12 --repeat-each 20 --retries 0
   ```

   With the local MCP server, call `suite_run_start` with the absolute suite `directory`, `testFileFilters: ["tests/checkout.spec.ts:12"]`, `repeatEach: 20`, and `retries: 0`.

## Quarantine a test

A quarantined test still runs on every suite run, but its failures no longer fail the suite. It runs once without retries, and its real outcomes stay in `samples` and `analytics`. Use it for a failing or flaky test while it is being fixed. Prefer it over `test.skip()`, `test.fixme()`, or deleting the test, which stop the results that show when the test recovers.

```bash
endform quarantine list
endform quarantine create --suite-id <suiteId> --test-id <testId> --branch main --reason "Flaky payment step" --ends-at <future-iso-timestamp>
endform quarantine deactivate <ruleId>
```

`--suite-id` and `--test-id` are the exact `suite.id` and `test.id` from `samples test-runs`. A rule needs at least one of `--test-id`, `--project`, or `--branch`, and a scope flag left out matches every value, so a rule with only `--branch` quarantines every test in the suite on that branch. Scope rules to the test with `--test-id`, and add `--reason` and `--ends-at` so the rule does not outlive the fix. `update <ruleId>` replaces all of a rule's settings: a scope flag you leave out then widens the rule, and a left-out `--reason` or `--ends-at` is cleared. Check the rule with `quarantine list` and pass every setting you keep. The suite cannot change, and inactive rules cannot be updated. A rule changes your team's shared settings, so ask the user before creating, updating, or deactivating one.

- Rules match the test id, which changes when the test is renamed, moved, or its describe blocks change, so a renamed test is no longer quarantined.
- When several active rules match a test, the oldest applies. Check `quarantine list` before deactivating, since another matching rule keeps the test quarantined.
- A quarantined failure in a setup project still fails the suite, because the projects that depend on it cannot run.

To judge whether a quarantined test has recovered, read its runs since the fix. They ran without retries, so a pass there is a pass without retries. With permission, deactivate the rule once the test passes across several runs, then verify the next unquarantined result; a passing suite alone shows nothing about it.

```bash
endform samples test-runs --where 'test.id = <testId>' --period 7D --limit 20
```

## Limit concurrency

When tests fail only under load, such as timeouts, rate limits, or tests changing the same account at once, limit how many run at the same time with `concurrentTestLimits` in the Endform config instead of making the suite serial. First isolate mutable records and accounts. Use limits only for a demonstrated shared bottleneck.

```ts
export default defineEndformConfig({
  concurrentTestLimits: [
    { scope: "within-suite-run", label: "tag:@checkout", limit: 3 },
    { scope: "across-all-runs", label: "tag:@writes-to-staging", limit: 10 },
  ],
});
```

- `label` is `tag:<tag>`, `project:<name>`, or `lock:<name>`. Without a label, the limit covers every test. A test must fit within every limit it matches.
- `within-suite-run` counts one suite run. `across-all-runs` also counts the organization's other runs, such as parallel CI jobs against the same staging environment.
- Tests that share a Playwright 1.63 test lock never run at the same time. A `lock:<name>` label changes that lock's limit or applies it across all runs.
- Prefer the narrowest label: limiting one tag to 3 keeps the rest of the suite parallel.
