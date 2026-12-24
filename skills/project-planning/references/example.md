# A filtered CSV export

> Plan a CSV export for the filtered orders view. The existing download ignores filters. Preserve existing access checks. No changes yet.

## Plan returned in chat

Goal: export matching orders visible to the signed-in user. Keep the current CSV columns and permissions. Exclude scheduled delivery.

D1 (Open). Before implementing pagination, the requester needs the result of a download capacity check. Decide whether to export the current page or all matching pages. Recommend all matching pages if the existing download can handle the volume. The requester owns this choice.

1. Inspect the list query, export handler and their tests. Check whether filtering happens in the browser. If so, identify a server-side equivalent before proposing query reuse. Check download limits before promising all pages.
2. Reuse the authorized server query where supported. Apply validated filters inside the user's access scope. Keep pagination only for a page export.
3. Seed two matching visible orders across two pages, one excluded by the filter and one inaccessible. For all pages expect exactly the two visible matches. Check an empty result and a cleared filter against the existing CSV format. Block release on any unauthorized row.

Recovery: revert the handler change if the previous version remains safe. Otherwise disable the export until access checks pass.

Review: independent reviewer unavailable. Self-review found a risk of trusting client-supplied row IDs. The server must compute access. Independent scrutiny remains open.

The agent proposed all pages. The requester has not accepted that proposal. Approval remains pending. Confirm scope and the review limitation before implementation.

## Resuming after a separate review

Suppose the saved record now says an independent reviewer completed the review and identified a download limit, with approval still pending. Carry that finding forward. Verify the limit before choosing all pages. Update the recommendation and request approval. Do not launch a second review or start coding.
