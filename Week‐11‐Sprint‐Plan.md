# Week 11 — Sprint Plan and Results

**Connect NYC · November 24 – December 7, 2026**

[Milestone — Sprint Goal](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/MILESTONE_NUMBER) · [Sprint Goal Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/ISSUE_NUMBER) · [Retrospectives](Sprint-Retrospectives) · [Current Project Status](Project-Status)

**Sprint result:** Explore nearby places is implemented, tested and merged into develop through PR #116. User profiles, Near me, notification settings and dark mode were released to production through PRs #113 and #114. Promoting develop to main and verifying production are the remaining release steps.

## 1. CI and Coverage — Scrum Master

**CI — main:** [![Travis main](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds)

**Coverage — develop:** [![Coveralls develop](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

The integrated develop code passed **401 automated tests on MySQL 8.4**, including 22 new nearby-place tests, plus Black, Flake8, Django system checks and migration consistency checks.

## 2. Travis Build History — Scrum Master

| Change | Result | Meaning |
| --- | --- | --- |
| [PR #116 — Explore nearby places](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/116) | Merged into develop, December 7 | Nearby places, the places data model and import, and the larger 5 km / 10 km radii. |
| [PR #113 — Profiles, Near me and Settings](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/113) | Merged into develop, November 23 | User profiles, Near me, notification settings, dark mode, review replies and votes. |
| [PR #114 — Production release](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/114) | Merged into main, November 23 | Released the #113 features and the first testing-party fixes. |

Show the corresponding builds in the [Travis build history](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds).

## 3. Sprint Goal — Product Owner

**Help users decide where to go around a Wi-Fi hotspot by showing nearby cafes, libraries, bookstores and arts venues, and complete the personal features — user profiles, Near me and notification settings — for the final demonstration.**

| Scope | Delivered implementation | Acceptance state |
| --- | --- | --- |
| E01 extension — Explore nearby | Nearby cafes, libraries, bookstores, galleries and museums from the map preview and hotspot profile. Category and 500 m–10 km radius filters, a distance-sorted list linked to map markers, and website, OpenStreetMap and directions links. | Merged into develop; production release pending. |
| Nearby-place data | 4,082 OpenStreetMap places in a separate `places` table, with an import command, documented provenance and attribution. No paid map API and no live third-party requests. | Merged into develop; production import to be confirmed. |
| User profiles | Public profile with contribution totals, badges and recent activity, linked from author names across the site. | Released to production. |
| Near me | Sort hotspots by distance from the user's location, with distances and a location marker on the map. | Released; needs HTTPS (#97) on production. |
| Notification settings and dark mode | Settings page with a switch for each notification category, and Light / Dark / Match my device themes. | Released to production. |

Delivery PRs: [#116 — Explore nearby](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/116), [#113 — profiles, Near me and Settings](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/113), [#114 — promotion to main](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/114).

**Project value:** Connect NYC now helps users plan around a hotspot, not just find one. They can see nearby places to work or study, find the hotspots closest to them, see who contributes, and control which updates they receive.

## 4. Production Live Demonstration — Product Owner

[Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/).

| Journey | Demonstration | Value |
| --- | --- | --- |
| Explore nearby | Select Bryant Park on the map, choose Explore nearby, switch between Cafes and Libraries, change the radius, and select a card to highlight its marker. | Users see places to work or study near a free hotspot. |
| Plan a visit | Open a venue's website or directions from the hotspot. | Connects discovery to an actual visit. |
| Near me | Select Near me and allow location access; the list re-sorts nearest first and the map shows the user's location. | Finds the closest free Wi-Fi without typing a location. |
| User profile | Open a contributor's profile from their review and show totals, badges and recent activity. | Builds trust in community contributions. |
| Settings | Turn off a notification category and switch to dark mode. | Users control their updates and display. |

Explore nearby is demonstrated after develop is promoted to main, or on localhost until then. Near me needs HTTPS on production (#97); use localhost otherwise.

## 5. Sprint Forecast — Scrum Master

**Original Sprint Planning forecast: not recorded.** This sprint contains unestimated extensions of existing Epics: Explore nearby (E01) and the personal features from #113.

The earlier closed points remain in their original sprints and are not counted again.

## 6. Points Actually Closed — Scrum Master

| Scope | Specific functionality | Current state |
| --- | --- | --- |
| Explore nearby (E01 extension) | Nearby places by category and radius, list and map, venue links and directions | Merged into develop; production pending. |
| User profiles | Public profiles with totals, badges and activity | Released. |
| Near me | Distance sorting from the user's location | Released; HTTPS pending. |
| Notification settings and dark mode | Per-category switches and theme choice | Released. |

**Implementation: complete for all listed functionality.** No new estimated points are recorded for Week 11; all 31 existing User Stories remain closed.

## 7. Lessons Learned — Scrum Master

[Cumulative Sprint Retrospectives](Sprint-Retrospectives).

- Storing third-party place data locally keeps pages fast and avoids paid APIs and rate limits; it needs documented provenance and a clear refresh process.
- Features that depend on deployment settings, such as Near me and HTTPS, need the deployment work planned alongside them.
- Keep merge, release and production verification as separate states in the board and Wiki.
- Record estimates during planning, rather than reconstructing them afterward.

## 8. Likely Next Sprint Goal — Product Owner

Prepare for final presentation