# Connect NYC — Current Project Status

**Updated November 16, 2026.** [Weekly Log](Home) · [Week 9 Results](Week-9-Sprint-Plan) · [Testing Guide](Testing-Guide) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

**All 31 existing User Stories are closed in GitHub.** US27–US30 closed on November 9, completing the Week 8 Story scope. This week's work improves existing features and prepares the project for testing and final delivery.

## Release and validation

| Item | Current evidence |
| --- | --- |
| Main | `66c8c12`: PR #85 promotes map clustering and forum moderation; PR #86 repairs the manifest-aware asset test. |
| Develop | `5683888`: contains clustering and forum moderation; the main CI repair still needs synchronization. |
| Main CI | [Build #77 / 279201816](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279201816) passed on November 16: 294 tests and 98% reported coverage. Both PR #86 checks also passed. |
| New increment | All 294 tests pass locally on isolated MySQL 8.4 with production manifest storage; formatting, lint, migration consistency and static-file collection pass. |
| Production observations, November 16 | The map now serves the clustering script and stylesheet; the API returns 3,319 hotspots. Earlier public checks also verified the forum and anonymous Inbox sign-in redirect. These are public-route checks, not a complete interactive acceptance run. |
| Testing preparation | [Current Google Testing Document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing): seven test accounts and 57 scenarios across E01–E08. Six supplemental cases and testing boundaries are in the Wiki. Production account verification and manual execution results must be recorded. |

## Epics and Stories

| Epic | Completed scope | Final follow-up |
| --- | --- | --- |
| E01 — Finding a Wi-Fi Hotspot | Map, search, filters and profiles; Epic and Stories closed. All plotted main-map locations now participate in clustering. | Record production acceptance of cluster expansion, filtering, selected-pin reveal and shared-location choices. |
| E02 — Account Registration & Access | Registration, login/logout, contribution access and administrator permissions; closed. | Include permissions and invalid input in final regression testing. |
| E03 — Rate & Review Hotspots | Ratings, reviews, ownership, deletion and helpful votes; closed. | Preserve the distinction between experience ratings and availability. |
| E04 — Maintain Official Hotspot Data | Import, browse, edit, retirement and source labels; closed. | Recheck import validation and contribution preservation using test records. |
| E05 — Moderate Community Content | Review moderation Stories US19–US21 are closed. Shared forum moderation from PR #83 reached main in #85. | Verify the complete forum-moderation journey on production; the wider Epic remains open for this acceptance work. |
| E06 — Availability & Reliability | US22–US24 are closed: reports, reliability/recency and sorting. | Optional seating/accessibility tags remain unimplemented in the broader Epic scope. They are not part of the completed 31-Story baseline. |
| E07 — Follow Hotspots & Receive Updates | Epic and US25–US27 are closed; notifications are in main and the production Inbox route is available behind sign-in. | Recheck notification delivery, preferences and links during final regression testing. |
| E08 — Discussion Forum | Epic and US28–US30 are closed: topics, comments/replies and helpful votes. | Include the discussion journey in final testing; shared moderation remains owned by E05. |

## Final delivery priorities

Tracked in [Week 9 checklist #84](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/84).

1. Complete interactive production acceptance of clustering and forum moderation; synchronize the CI repair back to develop.
2. Execute the prepared test scenarios, record actual outcomes and fix/retest high-impact defects.
3. Finalize the production demonstration and handoff documentation.

Week 6 retains 19 closed points; Week 7 retains 11. Week 8's four remaining Stories were unestimated and closed on November 9. No new estimated User Story points closed during November 10–16; improvements to earlier Stories are not counted twice.
