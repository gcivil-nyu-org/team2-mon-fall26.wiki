# Week 8 — Sprint Retrospective

**Connect NYC · November 3–9, 2026**

[Sprint Plan and Results](Week-8-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/4) · [All Sprint Retrospectives](Sprint-Retrospectives)

**Outcome:** implemented E07 US27 notifications, fixed two concurrency defects, and merged the release into main through PRs #77, #79 and #78. All 266 MySQL tests passed locally, and both PR #79 Travis checks passed. Main and develop have identical file contents. Production delivery is still pending: later Travis builds were canceled for insufficient credits, and the production Inbox route returned 404 on November 9. E08 acceptance remains carryover work. The original planning forecast and estimates were not recorded.

| WHAT WAS GOOD | WHAT WAS DIFFICULT |
| --- | --- |
| Added the Inbox, unread summaries, preference controls and links to relevant hotspot content. | Notification behavior touches reviews, availability, discussions, moderation and hotspot retirement, so changes required checks across several components. |
| Reproduced duplicate summaries and repeated outage alerts with independent MySQL connections; fixed both using transactions and row locks. | The original sequential tests passed even though simultaneous requests could send duplicate notifications. |
| Passed all 266 MySQL tests and PR #79 CI, obtained independent approval, and promoted the reviewed code to main. | Travis credits ran out during subsequent builds, blocking the normal production deployment path. |
| Kept the weekly Wiki, milestone and Story records aligned with implementation and release evidence. | Missing planning estimates prevent an accurate forecast-versus-closed-points comparison; E08 acceptance also remains unfinished. |

| IDEAS | ACTIONS FOR THE NEXT SPRINT |
| --- | --- |
| Treat build capacity and production availability as part of release planning. | Resolve Travis capacity, rerun the main pipeline and verify the deployed revision and Inbox route. |
| Test interactions between requests, not just individual success cases. | Retain the two MySQL concurrency regressions when changing notification batching or alert thresholds. |
| Reserve time for the complete production user journey. | Verify notification delivery, preferences, ownership, read state and target links; complete E08 topics, replies and votes acceptance. |
| Record estimates before development and update the board as work moves. | Capture the next sprint's initial forecast, distinguish carryover from new scope, and close Stories only after acceptance. |
