# Connect NYC — Current Project Status

**Updated November 16, 2026.** [Weekly Log](Home) · [Week 9 Results](Week-9-Sprint-Plan) · [Testing Guide](Testing-Guide) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

**All 31 existing User Stories are closed in GitHub.** US27–US30 closed on November 9, completing the Week 8 Story scope. This week's work improves existing features and prepares the project for testing and final delivery.

## Release and validation

| Item | Current evidence |
| --- | --- |
| Main | `ecb2093`: includes notifications and the reviewed concurrency fixes. |
| Develop | `5683888`: five commits ahead of main, including map clustering (PR #82) and forum moderation (PR #83). |
| Main CI | Build #69 / 279172372 passed on November 11: 266 tests and 99% reported coverage. The later November 12 build #70 was canceled for insufficient credits. |
| New increment | PR #82 reports 268 passing SQLite tests; PR #83's implementation commit reports 294, including 26 new forum-moderation tests. Current-develop CI and MySQL verification are not established by those reports. |
| Production observations, November 16 | Map and forum HTTP 200; API returns 3,319 hotspots; anonymous Inbox request redirects to login. The map does not yet load the new clustering plugin. These are public-route checks, not a complete interactive acceptance run. |
| Testing preparation | Completed 59-scenario Testing Document covering E01–E08; six supplemental map/forum-moderation cases are recorded in the Wiki. Manual execution results are still to be collected. |

## Epics and Stories

| Epic | Completed scope | Final follow-up |
| --- | --- | --- |
| E01 — Finding a Wi-Fi Hotspot | Map, search, filters and profiles; Epic and Stories closed. | Deploy and regression-test this week's map clustering. |
| E02 — Account Registration & Access | Registration, login/logout, contribution access and administrator permissions; closed. | Include permissions and invalid input in final regression testing. |
| E03 — Rate & Review Hotspots | Ratings, reviews, ownership, deletion and helpful votes; closed. | Preserve the distinction between experience ratings and availability. |
| E04 — Maintain Official Hotspot Data | Import, browse, edit, retirement and source labels; closed. | Recheck import validation and contribution preservation using test records. |
| E05 — Moderate Community Content | Review moderation Stories US19–US21 are closed. Shared forum moderation is now implemented and merged into develop through PR #83. | Promote, deploy and verify the forum integration; the wider Epic remains open for this release work. |
| E06 — Availability & Reliability | US22–US24 are closed: reports, reliability/recency and sorting. | Optional seating/accessibility tags remain unimplemented in the broader Epic scope. They are not part of the completed 31-Story baseline. |
| E07 — Follow Hotspots & Receive Updates | Epic and US25–US27 are closed; notifications are in main and the production Inbox route is available behind sign-in. | Recheck notification delivery, preferences and links during final regression testing. |
| E08 — Discussion Forum | Epic and US28–US30 are closed: topics, comments/replies and helpful votes. | Include the discussion journey in final testing; shared moderation remains owned by E05. |

## Final delivery priorities

Tracked in [Week 9 checklist #84](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/84).

1. Validate and promote the latest develop increment, confirm production deployment, and verify clustering and forum moderation.
2. Execute the prepared test scenarios, record actual outcomes and fix/retest high-impact defects.
3. Finalize the production demonstration and handoff documentation.

Week 6 retains 19 closed points; Week 7 retains 11. Week 8's four remaining Stories were unestimated and closed on November 9. No new estimated User Story points closed during November 10–16; improvements to earlier Stories are not counted twice.
