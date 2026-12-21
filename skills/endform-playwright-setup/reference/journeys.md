# From an unfamiliar app to first coverage

Trace one core action from the entry point to its lasting effect. For a booking app, look for availability, the reservation and who can see or cancel it. A page load or a toast alone doesn't show that a booking survived.

1. Establish a safe starting state. Check server commands, migrations, seeds and auth. Use a disposable environment, synthetic accounts with the right roles and isolated records per parallel check. Stub external purchases and messages. Stop and ask if the target or permission is unclear.
2. With no existing checkpoint, start with a small navigation test after arranging fixtures. Once the config and test exist, finish [project setup](setup.md) if needed. Validate the checkpoint with `endform test` unless an older setup already ran it. For example:

   ```ts
   import { test } from "@playwright/test";

   test("open bookings", async ({ page }) => {
     await page.goto("/bookings");
   });
   ```

3. If the flow is unfamiliar, explore the intended outcome and a consequential alternative with Verify. Copy the actual file relative to the suite directory, exact title, project if ambiguous and a unique top-level statement to finish before handover. For `tests/start.spec.ts` above, write a temporary `plan.json`:

   ```json
   {
     "checks": [
       {
         "title": "Booking survives reload",
         "hypothesis": "Reserving an available bike adds that bike and time to My bookings after reload.",
         "file": "tests/start.spec.ts",
         "test": "open bookings",
         "after": "await page.goto(",
         "instructions": "Use the seeded sandbox member. Compare the chosen slot with the saved reservation."
       }
     ]
   }
   ```

   Run `endform verify plan.json`. Verify validates the plan. With local MCP instead, pass the same checks and absolute package directory to `verify_start`, then follow `verifyRunId` with `verify_status`. Read each verdict, findings and `checkUrl` even on nonzero exit. If interrupted, check the existing run before any resubmission. Report unexpected behavior rather than encoding it as correct. If blocked, say what was not run and why; don't guess at UI or commit speculative tests.

4. Choose the few failures that should block release, such as a lost booking, incorrect amount or unauthorized change. Replace a temporary smoke test with real journeys. Arrange unrelated state through fixtures. For tests outside the auth flow, prefer a fixture that creates a fresh signed-in user through the API. Clean up the user afterwards. Use Playwright Intent (`ai.do`) for actions when configured, otherwise use Playwright roles and labels. Verify doesn't configure Intent. Assert exact invariants with `expect`, for example the chosen bike and slot after reopening as the member.
5. Run the new tests with `endform test` and confirm they work together from clean state. Fix fixture leaks, not symptoms. Report which outcomes are protected, replay links from exploration and any remaining gaps.
