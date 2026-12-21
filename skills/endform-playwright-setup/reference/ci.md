# Set up Endform in CI

1. Validate new tests with `endform test`. For an existing suite requested only in CI, its first CI run can validate the integration. Use the project’s installed CLI from the suite package after installing dependencies. If login is required, run `endform login`, show the approval URL and follow any `endform login --resume-pending` instructions. Ask before connecting accounts, creating keys or storing secrets.
2. Find which CI system this repository uses from its config, such as `.github/workflows`, `.gitlab-ci.yml`, `.circleci`, `azure-pipelines.yml`, or `bitbucket-pipelines.yml`. If there is none, ask which one to use.
3. Decide what the tests run against in CI. Pick the option the repository clearly uses. If more than one fits, for example a `webServer` in an app that deploys to Vercel, ask which one to use.
   - A local server started in CI through `webServer`: no `BASE_URL` needed.
   - A remote server such as staging: set `BASE_URL` in the CI config to its URL, and ask for it if it is not in the repo.
   - The Vercel preview of each pull request, on GitHub Actions only: follow [vercel.md](vercel.md) instead of the remaining steps.
   - The Netlify Deploy Preview of each pull request: the Endform Netlify extension runs the tests, so follow [netlify.md](netlify.md) instead of the remaining steps and add no CI job.
4. Keep the triggers of a CI config that already runs Playwright. If it runs on only pull requests or only pushes to the default branch, say so in your summary. A new CI config runs on both pull requests and pushes to the default branch.
5. If it is GitHub Actions:
   - After the other changes, ask which authentication to use, and recommend the GitHub App. The Endform GitHub App needs no secret and is required for Vercel previews, but someone has to be able to install GitHub Apps on the repository. An API key is stored as the `ENDFORM_API_KEY` secret; with it, Vercel previews are not available, so the tests run against a staging URL instead.
   - If a workflow already runs `playwright test`, directly or through a package script such as `pnpm test:e2e`, replace that command in the CI config with `npx endform test`, or the package manager's equivalent such as `pnpm exec endform test`, and leave the package script as it is. Keep the other steps, and drop what Endform replaces: browser installs and caches, `--shard` matrix jobs, and the job that merges their blob reports. Endform runs the whole suite in parallel in one job. Create `.github/workflows/endform-e2e.yml` only if no workflow runs Playwright, with this shape, using the repository's package manager and keeping any setup its server needs:
     ```yaml
     name: End-to-end tests
     on:
       pull_request:
       push:
         branches: [main]
     permissions:
       contents: read
       id-token: write
     jobs:
       e2e:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v7
           - uses: actions/setup-node@v7
           - run: npm ci
           - run: npx endform test
             working-directory: .
     ```
     With the GitHub App, authentication uses OIDC: add `id-token: write` to the workflow's permissions and keep `contents: read`, since listing any permission removes the ones not listed. With an API key, set `ENDFORM_API_KEY: ${{ secrets.ENDFORM_API_KEY }}` in the job's environment.
   - With the GitHub App, connect it with `endform connect github --organization-id <organization-id>`. It prints a URL where the install is finished in the browser: show the URL. If it says connecting runs in two steps, then run the same command with `--wait` and keep it running until it is connected.
   - With an API key, create it with `endform api-key create --name "GitHub Actions" --organization-id <organization-id> | gh secret set ENDFORM_API_KEY` so the key is never shown. If the pipeline fails, check whether a key was created before trying again. Reference the secret, never write its value.
6. For any other CI system:
   - If a job already runs `playwright test`, directly or through a package script such as `pnpm test:e2e`, replace that command in the CI config with `npx endform test`, or the package manager's equivalent such as `pnpm exec endform test`, and leave the package script as it is. Keep the other steps, and drop what Endform replaces: browser installs and caches, `--shard` parallel jobs, and the job that merges their blob reports. Endform runs the whole suite in parallel in one job. Otherwise add a job that installs dependencies and runs `npx endform test`.
   - Authentication uses the `ENDFORM_API_KEY` variable; reference it, never write its value. Create the key with `endform api-key create --name "<CI system name>" --organization-id <organization-id>`, which prints only the key. If the CI system's CLI is installed and logged in, pipe the key straight into it to set the variable without showing the key, for example `endform api-key create --name "GitLab CI" --organization-id <organization-id> | glab variable set ENDFORM_API_KEY --masked` for GitLab CI. If the pipeline fails, check whether a key was created before trying again. Otherwise stop and give the command to run and the variable to add.
7. If the tests read other environment variables, such as app credentials, list them and ask for them to be added as CI secrets. Reference them in the job, never write their values.
