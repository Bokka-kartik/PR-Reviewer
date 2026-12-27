# From a signed webhook to one warning

[Walkthrough](walkthrough.html) · [System diagram](overview.svg) · Source snapshot [84d54352](https://github.com/Bokka-kartik/PR-Reviewer/commit/84d543524c574fa01f48d4247f37e91c0ddc784e)

Select a component to inspect its role and source. **Play** follows each transfer and **Pause** holds its position. With reduced motion enabled, follow the highlighted arrow and the sender and recipient named beneath it.

Open `walkthrough.html` locally after cloning the repository or using **Download raw file** on GitHub.
The simulation uses fixed messages. It makes no requests and needs no running services.
Choose a path, then select a step or use **Step**. **Play** toggles playback and **Reset** returns to
the first step of the selected path. Use Tab to reach controls and arrow keys to switch paths.

## What does a 202 mean?

[Express](../../backend/src/app.ts) verifies the signature over the raw body before dispatch.
The [webhook handler](../../backend/src/github/webhooks.ts) adds an installed app’s `pull_request.opened`
event to the [in-memory queue](../../backend/src/queue.ts). GitHub receives `202` without waiting for
the review. The [MongoDB store](../../backend/src/store/mongo.ts) claims the owner, repository, PR number
and head SHA together. A redelivery of a completed commit stops here.

For this example, the author is allowed and the PR targets the default branch. The
[review job](../../backend/src/review/orchestrator.ts) checks the current base and head, reads
`.pr-reviewer.yml` at the signed base and requests the diff between those two revisions.
The [filter](../../backend/src/review/filter.ts) drops lockfiles and binaries before the
[chunker](../../backend/src/review/chunk.ts) packs the numbered lines. Each chunk gets a
[structured Claude call](../../backend/src/review/anthropic.ts). The [validator](../../backend/src/review/validate.ts)
checks the location, severity, previous comments and limit before the job checks both revisions again.

## Where does the warning land?

The [sample diff](../../backend/test/fixtures/diffs.ts) adds `listen(port, host)` at `src/app.ts` line 12.
The [orchestrator tests](../../backend/test/orchestrator.test.ts) supply a warning about an unset host
and exercise all three outcomes with a fake model and GitHub client.

- **Inline.** The [GitHub client](../../backend/src/github/client.ts) sends a `COMMENT` review for the
  head commit. The warning appears on the new side of line 12. The job saves `completed`, the
  finding and token counts. The sample uses three reviewed files and one chunk.
- **422 retry.** If GitHub rejects the inline position, `postReview` checks the base and head again.
  With both unchanged, it puts `src/app.ts:12` and the warning in the review body and sends an empty
  inline list. The completed record still contains the validated finding.
- **New push.** The same rejection arrives after the head changes. The revision check fails,
  `postReview` returns false and the job saves `skipped` with reason `pull request revision changed`.
  There is no second post.

Opening [review detail](../../frontend/src/pages/ReviewDetail.tsx) uses the
[dashboard client](../../frontend/src/api.ts) to request `GET /api/reviews/:id`.
The [API router](../../backend/src/api/router.ts) reads the stored record. The relative links above
follow your checkout. The snapshot pins the code used for the simulation.
