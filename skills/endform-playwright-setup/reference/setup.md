# Set up Endform in a repository

Run `npx endform@latest setup` in the suite package to install `endform` as a dev dependency and add the project skills. If there's no Playwright config yet, create it and the first tests, then resume setup. Follow prompts to sign in and choose a suite or organization. Setup doesn't run tests.

If setup suggests a testing rule, review the project instructions and imports. Skip equivalent or conflicting rules. Ask before adding it.

For a requested first run, use the installed `endform test` from the same directory (for example `pnpm exec endform test`). Repeat the same `--config` path and `--organization-id` if specified during setup. If an older setup already started the suite, follow that run instead of starting another. Wait for the result and share the dashboard link.

Check what setup actually installed. If an older version only ran tests, use the project package manager to add the missing `endform` dev dependency and update the lockfile. Ask before installing missing project skills, and name them. Report any gaps.

## Scope

Check permission for project changes before setup. If a run is prohibited, confirm the CLI won't run the suite before proceeding. For a non-default suite, pair `npx endform@latest setup --config playwright.checkout.config.ts` with `pnpm exec endform test --config playwright.checkout.config.ts` when a run is requested. Use the actual config and package manager.

For manual installation, add the dependency in the suite package (for example `npm install --save-dev endform`). If the skills aren't available, name all three skills in the command below, ask for permission to install them, and wait for a yes. Then run this command at the project root and select the project's agent:

```bash
npx skills add endformdev/skills --skill endform-playwright-setup endform-playwright-verify-changes endform-playwright-maintain-suite
```

Check the project's existing instructions before adding the convention from the setup skill. Don't overwrite team rules or grant permissions.

For CI or previews alone, skip project setup. Use the project and config steps below, then follow the relevant integration instructions. An existing suite can run for the first time in CI.

If organization selection is required and the organization isn't specified, use `endform whoami`, ask which organization and pass `--organization-id <organization-id>`.

## Steps

1. If authentication is required, run `endform login` and show the approval URL. If prompted for two steps, keep `endform login --resume-pending` running until complete.
2. Find the Playwright project:
   - If this repository already has one, use it and leave its tests as they are.
   - If not, add `@playwright/test` as a dev dependency, create `playwright.config.ts` with a test directory, a Chromium project, a working `baseURL` and appropriate server startup. Ignore `test-results/` and `playwright-report/`. Identify release-critical journeys from the app and confirm uncertain expectations. Use isolated synthetic fixtures on a safe target and assert the real outcome.
   - Use the repository's package manager to run the installed CLI. For a CI or preview integration that needs the CLI, add `endform` as a dev dependency if missing and update the lockfile. Validate new tests with `endform test --organization-id <organization-id>` on a safe target unless already run. Omit the flag for a single organization.
   - In both cases, do not install browsers; Endform provides them. Run Endform from the directory that contains `playwright.config.ts`, and in CI set the job's working directory there.
3. For an existing suite, preserve explicit settings, including retries and parallelism. If unset, add `trace: "retain-on-failure"` and enable `fullyParallel: true` only after confirming tests can run independently. For a new suite, start with:
   ```ts
   export default defineConfig({
     fullyParallel: true,
     retries: 0,
     use: {
       baseURL: process.env.BASE_URL || "<the URL the suite uses today>",
       trace: "retain-on-failure",
     },
   });
   ```
   - `fullyParallel: true` lets Endform run every test in parallel. Endform only reads `fullyParallel` per project, so `test.describe.configure({ mode: "serial" })` and `test.describe.serial` do not keep tests together. If tests in a file share `beforeAll` state or worker fixtures, move those files to a project with `fullyParallel: false` and exclude them from the other projects with `testIgnore`. Each file in that project then runs on one machine, in order. A retry reruns only the failed tests, so setup that one test leaves for the next belongs in `beforeAll` or a fixture.
   - Endform retries only as often as `retries` allows. Keep the value if the config already sets one.
   - If the config starts a dev server through `webServer`, leave `webServer` and `baseURL` as they are, unless the tests will run against Vercel or Netlify previews. Otherwise read `baseURL` from `BASE_URL`, falling back to the URL the suite uses today, and if none is in the repo, ask whether to add a `webServer` that starts the local dev server or to use a deployed URL such as staging or a Vercel or Netlify preview.
   - `trace: "retain-on-failure"` gives failed tests a trace in the Endform dashboard.
4. Some suites need an Endform config for one of these reasons. Endform transfers imported files and the environment variables tests reference automatically, so do not add one up front. Add the narrowest setting that fixes an observed failure. `endform test --debug --organization-id <organization-id>` shows which files and environment variables are sent to the runners:
   - a test reads files without importing them: `additionalFiles` (globs).
   - a test needs environment variables it does not reference through `process.env`: `environmentVariables` (regexes).
   - the tests target a localhost server that is neither started through `webServer` nor the `baseURL` host, such as an API on a second port: `proxyNetworkHosts: ["<loopback>"]`, which sends that traffic through the local machine. Endform already proxies a `baseURL` on `localhost` without it.
   - tests fail or time out under load because the target cannot handle many tests at once, such as a local server, a staging database, or a payment sandbox: `concurrentTestLimits`, for example `[{ scope: "within-suite-run", limit: 40 }]`, or with `label: "tag:@checkout"` to limit only the tests that hit the bottleneck.
   - To add a setting, use the repository's existing Endform config, in this directory or a parent up to the repository root.
   - Convert a legacy `endform.jsonc` or `endform.json` with `endform migrate-config` first, since a new `endform.config.ts` next to it silently replaces it.
   - If there is none, create `endform.config.ts` next to `playwright.config.ts` using `defineEndformConfig` from `"endform"`, for example `export default defineEndformConfig({ additionalFiles: ["user-state/*"] });`, with only the settings listed above.
5. For a requested run, pass `--organization-id <organization-id>` when needed. Allow time to finish: stopping the command cancels the run. Resolve setup errors and report unrelated failures without changing tests. If only setting up, report the changes, not a test result.

## Requirements

- Playwright in TypeScript or JavaScript, one of the latest three minor versions. Node 22.15 or newer locally.
- Each test must set up what it needs itself, and not depend on an earlier test to do it. With `fullyParallel: true`, every test runs on a separate machine. With `fullyParallel: false`, every file runs on a separate machine, and its tests run in order. When a test fails, the retry runs only that test, not the tests before it. To share setup between tests in a file, use `beforeAll` or a worker fixture.
- Each test is limited to 4 minutes, each file to 15 minutes when `fullyParallel` is false.
- `.only()` does not limit which tests run. Use file paths or `--grep` instead.

## CI

To run Endform in CI as well, continue with [ci.md](ci.md).
