# Run code inside a live test

A live test pauses one test on Endform at a chosen line and keeps its browser running, so you can run JavaScript in the test's scope again and again, with fixtures such as `page`, and read a fresh ARIA snapshot of the page after each step. Use it to see why a step fails only in CI, to find locators that work on the real page, or to try the next steps of a new test before writing them.

Live tests started for the same project share a background live session (reusing `webServer`, `globalSetup`, and Playwright setup projects across multiple sequential or parallel live tests). Each paused live test has a 10-minute timeout, and an idle session automatically tears down after 90 seconds with no running live tests. Stop individual live tests when done, or pass `--kill-session` to tear down the session immediately.

```bash
npx endform@latest live-test start tests/checkout.spec.ts:47 --line 72
npx endform@latest live-test start tests/admin.spec.ts:12 --session admin
npx endform@latest live-test run <liveTestId> --code 'await page.getByRole("button", { name: "Pay" }).click(); console.log(await page.title());'
npx endform@latest live-test run <liveTestId> - < snippet.js
npx endform@latest live-test status <liveTestId>
npx endform@latest live-test stop <liveTestId>
npx endform@latest live-test stop <liveTestId> --kill-session
npx endform@latest live-test stop --kill-session --session admin
```

- `start` takes Playwright-style test file filters, optionally with a declaration line, plus `--grep`, `--grep-invert`, `--project`, `--config`, and `--session` (defaults to `default`). The selection must resolve to one test. `--line` is the 1-based source line to pause before and defaults to the first statement of the test body. It prints the live test id (`liveTestId`), the live session id (`liveSessionId`), the checkpoint location, a `results:` directory for the test, and the path of the initial page snapshot. If the target's setup/teardown project family differs from an already-running session of the same name, pass a different `--session` name to start a separate session.
- `run` takes the code with `--code` or from stdin when the last argument is `-`. The code can be several statements and use `await`. It prints the code's stdout and stderr and exits non-zero when the code threw. The live test stays paused, so you can call it again. The page snapshot after each run and any new artifacts, such as screenshots, are saved in the test's results directory.
- `status` prints JSON with `liveTestId`, `liveSessionId`, and `status`: `starting`, `paused`, `running`, `ended`, or `stale`. While the live test is paused or running it also has `snapshotPath`, the latest page snapshot; read that file to see the page.
- `stop` stops one live test while keeping the underlying live session warm for 90 seconds so subsequent `start` calls reuse setup. Pass `--kill-session` to close the entire live session immediately (running Playwright teardown projects, `globalTeardown`, and stopping `webServer`). You can also omit `<liveTestId>` and pass `--kill-session` (with optional `--session`) to shut down a warm session directly.
