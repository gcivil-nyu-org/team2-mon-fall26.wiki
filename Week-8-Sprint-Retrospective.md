# Week 8 — Sprint Retrospective

**Connect NYC · November 3–9, 2026**

**Sprint closing update, reconciled November 16:** the team closed US27–US30 on November 9. All four Week 8 Stories are closed and unestimated; no points are added retrospectively. The sections below preserve the earlier November 9 review snapshot. Main CI subsequently passed on November 10 and 11, and the production Inbox route was available behind sign-in on November 16. See [Current Project Status](Project-Status) for the latest release state.

[Sprint Plan and Results](Week-8-Sprint-Plan) · [Milestone](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/4) · [All Sprint Retrospectives](Sprint-Retrospectives)

**Outcome:** completed the notification development, review, regression testing and integration work. E07 US27 and two concurrency fixes are merged into main through PRs #77, #79 and #78. All 266 MySQL tests passed locally, and both PR #79 Travis checks passed. Main and develop have identical file contents. The remaining work is production rollout and acceptance, including the E08 carryover Stories.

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
