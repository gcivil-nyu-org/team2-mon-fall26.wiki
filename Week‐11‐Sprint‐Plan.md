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
| E01 extension — Explore nearby | Nearby cafes, libraries, bookstores, galleries and museums from the map preview and hotspot profile. Category and 500 m–10 km radius filters, a distance-sorted list linked to map markers, and website, OpenStreetMap and directions links. | Released to production. |
| Nearby-place data | 4,082 OpenStreetMap places in a separate `places` table, with an import command, documented provenance and attribution. No paid map API and no live third-party requests. | Released to production. |
| User profiles | Public profile with contribution totals, badges and recent activity, linked from author names across the site. | Released to production. |
| Near me | Sort hotspots by distance from the user's location, with distances and a location marker on the map. | Released to production. |
| Notification settings and dark mode | Settings page with a switch for each notification category, and Light / Dark / Match my device themes. | Released to production. |

Delivery PRs: [#116 — Explore nearby](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/116), [#113 — profiles, Near me and Settings](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/113), [#114 — promotion to main](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/114).

**Project value:** Connect NYC now helps users plan around a hotspot, not just find one. They can see nearby places to work or study, find the hotspots closest to them, see who contributes, and control which updates they receive.

## 4. Production Live Demonstration — Product Owner

[Production application](https://d2v6lryhh5uycr.cloudfront.net/).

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

[Cumulative Sprint Retrospectives](Week‐11‐Sprint‐Retrospective).

- Storing third-party place data locally keeps pages fast and avoids paid APIs and rate limits; it needs documented provenance and a clear refresh process.
- Features that depend on deployment settings, such as Near me and HTTPS, need the deployment work planned alongside them.
- Keep merge, release and production verification as separate states in the board and Wiki.
- Record estimates during planning, rather than reconstructing them afterward.

## 8. Original PRD Review — MVP, MLP and Gaps — Product Owner

[Original Project Definition Document](https://docs.google.com/document/d/1Bpvyomq1KfOqbgKwaN3tcIswioq2IG5DRxG9ulynEm0/edit?usp=sharing)

**Summary:** we delivered **all 8 MVP features** and **5 of 7 MLP features in full**. One MLP feature is partially met, and one (accessibility and seating tags) was not built. We also delivered several features beyond the PRD, including a discussion forum, nearby places and Near me.

### MVP — Minimum Viable Product

| PRD feature | Status | What we delivered |
| --- | --- | --- |
| Interactive map of official NYC Wi-Fi hotspots | ✅ Achieved | Map of 3,319 official NYC Open Data hotspots, with clustering and separate choices for shared locations. |
| Search/filter by borough, neighborhood and provider | ✅ Achieved | Free-text search plus borough, neighborhood, provider and access-type filters. |
| Hotspot profile with official info | ✅ Achieved | Profile with location, provider, type and source dates. |
| User accounts (sign up/login) | ✅ Achieved | Sign up, log in, log out, contributor and administrator roles, login cooldown. |
| Source labeling (official vs. community) | ✅ Achieved | Official data and community feedback are visibly labeled on every profile. |
| Users can rate hotspots | ✅ Achieved | 1–5 star ratings, one per user per hotspot, editable. |
| Users can leave reviews | ✅ Achieved | Written reviews with edit and delete. |
| Average ratings and reviews on profiles | ✅ Achieved | Average rating, "No ratings yet" state, and community reviews on each profile. |

### MLP — Minimum Lovable Product

| PRD feature | Status | What we delivered |
| --- | --- | --- |
| "Report unavailable" / "report working" | ✅ Achieved | Contributors report Working or Unavailable on each hotspot. |
| Reliability score | ✅ Achieved, design changed | The score is based on recent availability reports (three or more people within 30 days) rather than ratings and reviews. Keeping it separate means a hotspot's experience rating doesn't distort whether it actually works. |
| Sort by rating or reliability | ✅ Achieved | Sort by highest rating, lowest rating, reliability, and nearest to me. |
| Helpful/upvote for reviews | ✅ Achieved | Helpful and not-helpful votes on reviews, plus replies. |
| Accessibility and seating tags | ❌ Not built | Deferred. Reviews and discussions can describe seating and accessibility, but there are no structured tags or filters. |
| Recent activity indicators | ⚠️ Partially met | Profiles show the latest availability report date and dated reviews, but there is no single "last reviewed" indicator. |
| Follow hotspots and get notifications | ✅ Achieved | Follow and unfollow, an Inbox with unread counts, outage alerts, and per-category notification settings. |

### Nice-to-Haves

| PRD feature | Status | Notes |
| --- | --- | --- |
| AI assistant for natural-language search | 🔄 In progress | An AI-assisted discovery prototype is in development and not yet merged. |
| Neighborhood-level connectivity analytics | ❌ Not built | Out of scope for this semester. |
| Read-only MCP server | ❌ Not built | Out of scope for this semester. |
| Wi-Fi availability visualization by neighborhood | ❌ Not built | Map clustering shows hotspot density, but there is no availability heat map. |

### CRUD Features

| Role | Create | Read | Update | Delete |
| --- | --- | --- | --- | --- |
| Admin | ✅ CSV import of official data | ✅ Hotspots, reviews and flagged content | ✅ Edit official hotspot fields. Moderation uses approve/remove instead of editing user text, to keep user content authentic. | ✅ Retire outdated hotspots (reviews kept) and remove violating content |
| User | ✅ Accounts, ratings, reviews, replies, reports, discussions | ✅ Hotspots, ratings, reviews, profiles | ✅ Own reviews, ratings and forum posts | ✅ Own reviews, replies and forum posts |

### Persona Gaps

| Persona | Covered | Gaps |
| --- | --- | --- |
| Students | Search, reliability, outage reports, review comments, nearby libraries and cafes | No crowding reports |
| Remote workers | Reliability scores, follow and outage alerts, nearby cafes | No seating or quiet tags, no crowding |
| Job seekers | Reliability scores, recent reports | No hotspot operating hours (not in the official dataset) |
| Tourists / visitors | Public browsing without login, borough and name search, Near me | No dedicated landmark search or translated interface |
| Community admins | Moderation queue, flags, data import and retirement | No neighborhood analytics or underserved-area export |

### Beyond the Original PRD

Features we added that the PRD did not plan:

- **Discussion forum** with topics, threaded replies and votes
- **Shared moderation** with automatic checks, community flags and an administrator queue for reviews, replies and forum content
- **Explore nearby:** cafes, libraries, bookstores and arts venues around each hotspot
- **Near me:** sort hotspots by distance from the user's location
- **Public user profiles** with badges and activity
- **Settings and dark mode**
- **Map clustering** for the full 3,319-hotspot dataset

**Main gaps for future work:** accessibility and seating tags, crowding reports, a "last reviewed" indicator, neighborhood analytics, and the AI assistant.

## 9. Likely Next Sprint Goal — Product Owner

Clean up our app and prepare for final presentation.