# Connect NYC — Current Project Status

**Updated November 9, 2026.** [Weekly Project Log](Home) · [Week 8 Sprint](Week-8-Sprint-Plan) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## Release

- Main: `ecb2093`; develop: `0234449`. Their file contents match after PRs #79 and #78.
- Validation: 266 tests passed on MySQL 8.4; formatting, lint, system and migration checks passed. PR #79's branch and pull-request CI builds passed.
- Production: the map and forum return HTTP 200; `/inbox/` returns HTTP 404 as checked on November 9. Main build 279149355 was canceled for insufficient Travis credits. The notification release is merged but has not passed production acceptance.

## Epics and Stories

| Epic | Implementation / recorded closure | Remaining work |
| --- | --- | --- |
| E01 — Finding a Wi-Fi Hotspot | Map, search, filters and profiles implemented; Epic and its Stories closed. | Preserve discovery regressions. |
| E02 — Account Registration & Access | Account flows and permissions accepted and closed. | Preserve sign-in and ownership protections. |
| E03 — Rate & Review Hotspots | Ratings, written reviews, editing/deletion and helpful votes accepted and closed. | Preserve review visibility and moderation boundaries. |
| E04 — Maintain Official Hotspot Data | Import, browse, edit, retirement and source labels accepted and closed. | Preserve official/community labels and non-destructive retirement. |
| E05 — Moderate Community Content | US19–US21 closed for the implemented hotspot-review workflow. | The Epic's broader forum moderation integration remains separate; do not describe it as delivered. |
| E06 — Availability & Reliability | US22–US24 closed: status reports, reliability/recency and sorting. | Seating/accessibility tags in the wider Epic description are not implemented. |
| E07 — Follow Hotspots & Receive Updates | US25/US26 accepted and closed. US27 notification code, review and tests complete; merged into main. | Deploy and accept US27. E07 remains open. |
| E08 — Discussion Forum | US28–US30 implemented and merged in Week 7. | Complete production topic/reply/vote acceptance. All three Stories remain in Review/QA. |

The existing 31 User Stories have **27 closed and 4 open** (#37–#40). Epic child-story percentages do not establish delivery of requirements outside those Stories. The four open Stories are implemented; their remaining work is deployment/acceptance, not a second implementation.

## Immediate backlog

1. Resolve CI capacity and deploy the verified main release.
2. Accept US27's production notification journey, including preferences and access controls.
3. Accept E08 topics, comments/replies and vote add/remove in production.
4. Record estimates and the initial forecast before the next Sprint starts.

Previous sprint totals remain unchanged: Week 6 recorded 19 closed points; Week 7 recorded 11. Week 8 has no recorded planning forecast or story estimates. No retrospective points are assigned to merged PRs.
