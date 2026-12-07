# Connect NYC — Weekly Project Log

This page records each week's sprint goal and provides links to the team's work.

- [Daily Scrum Notes](https://docs.google.com/spreadsheets/d/1Yp4W8BOdUJ5yKbNnxlUhwDWMsM6uHoPWwEsIgHyb_u8/edit?gid=0#gid=0)
- [Current Project Status — Epics, Stories and Release](Project-Status)
- [Testing Guide — Scenario Coverage and Final Validation](Testing-Guide)
- [Testing Document — Google Docs for the Class](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing)

## Week 3 — Requirements & User Stories

### Sprint Goal

Collaborate as a team to review project documents and produce agreed-upon project requirements in the form of user stories.

### Links

- [Sprint Goal Card](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/13)
- [High Level Analysis — Context Diagram, Personas & Epics](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis)
- [ZenHub Board — Epics & User Stories](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## Week 4 — High Level Design & Backlog Grooming

### Sprint Goal

Produce the high-level design for E01 — Finding a Wi-Fi Hotspot, explain the use of UML, and groom high-value user stories with clear acceptance criteria and a Definition of Done for development in the next sprint.

### Links

- [Week 4 Sprint Goal — To-do Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/45)
- [High Level Design — Components, Sequence Diagrams & Deployment](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Design)
- [Week 4 Sprint Plan — Backlog Priorities & Definition of Done](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-4-Sprint-Plan)
- [Week 4 Retrospective](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-4-Retrospective)
- [ZenHub Board — Product Backlog & Next Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## Week 5 — E01 Implementation Sprint (October 13–19)

### Sprint Goal

Deliver the full E01 experience. Without signing in, a visitor can browse official NYC hotspot markers, search by location/address or landmark, filter by borough/neighborhood, provider or hotspot type, and open a profile showing official information, existing written reviews and average ratings with clear source labels.

### Links

- [Integration demo](http://connectnyc-integration.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)
- [Week 5 Sprint Goal — To-do Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/49)
- [Week 5 Sprint Plan — Forecast, Results & Next Sprint Goal](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-5-Sprint-Plan)
- [Week 5 Retrospective](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-5-Sprint-Retrospective)
- [ZenHub Board — Week 5 Milestone](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## Week 6 — Account Access and Hotspot Reviews (October 20–26)

### Sprint Goal

Enable visitors to become contributors: sign up, log in and log out, then rate and review hotspots, manage their own contributions, and mark other reviews as helpful. Keep public discovery open and administrator access restricted.

### Progress

**Week 6 is 100% complete.** The Sprint Goal and all current-sprint work are complete, including E02 account access, E03 hotspot reviews and the additional E04 administrator tools. Boqing confirmed production acceptance on October 26. The three Epics and **11 of 11 stories are closed**. The nine estimated stories account for **19 forecast points, 19 closed and 0 remaining**; the other two E04 stories are unestimated and excluded from point totals. Reviewed, merged code, local functional checks and **114 passing CI tests** support this delivery.

### Links

- [Week 6 Milestone — Sprint Goal and Scope](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/2)
- [Week 6 Sprint Plan — Forecast, Results and Next Goal](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-6-Sprint-Plan)
- [Week 6 Retrospective](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-6-Sprint-Retrospective)
- [E04 — Official Data Management (additional October 26 work)](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/E04-Official-Data-Management)
- [Travis CI — Main Build and Deployment Step](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279062478)
- [ZenHub — Week 6 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTQ5)
- [Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)

## Week 7 — Moderation, Availability, Following and Discussions (October 27–November 2)

### Sprint Goal

Give contributors a way to flag inappropriate hotspot reviews and administrators a protected workflow to inspect reports and remove guideline violations. Availability/reliability, following, discussions and CI improvements were additional work this week.

### Progress

E05, E06, E07 US25/US26 and E08 US28–US30 are merged into main. The integrated main CI build passed **223 tests**. The milestone now has **8 of 8 Stories closed and 11 recorded closed points**. Production acceptance of follow/unfollow, the personal list, profile navigation and the empty state passed on November 2; US25/US26 are closed. They remain unestimated, so the point total is unchanged. The original forecast was not recorded. E08 is additional implementation outside this milestone; its three Stories remain in Review/QA.

### Links

- [Week 7 Presentation — Required Eight-Part Sequence](Week-7-Sprint-Plan)
- [Week 7 Milestone — Sprint Goal and Scope](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/3)
- [CI Build History](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds) · [Passing Main Build](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279108564)
- [Coverage — develop](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)
- [Week 7 Retrospective](Week-7-Sprint-Retrospective)
- [Sprint Retrospectives — Weekly Archive](Sprint-Retrospectives)
- [ZenHub — Week 7 Sprint](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUw)
- [Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/)

## Week 8 — Followed Hotspot Notifications (November 3–9)

### Sprint Goal

Enable contributors to receive relevant in-app updates for followed hotspots and open the related review, availability report or discussion. Carry forward E08 production acceptance.

### Progress

**Development, review, testing and integration are complete.** US27 notifications and two concurrency fixes are merged into main through PRs #77, #79 and #78. The 266-test MySQL suite and both PR #79 CI checks passed. The team closed US27 and E08 US28–US30 on November 9. All four Week 8 Stories are closed and unestimated. Main and develop matched at the Week 8 release; [current status](Project-Status) records subsequent changes.

### Links

- [Week 8 Milestone — Sprint Goal and To-do Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/4)
- [Week 8 Presentation — Required Eight-Part Sequence](Week-8-Sprint-Plan)
- [Week 8 Retrospective](Week-8-Sprint-Retrospective)
- [E07 — Following and Notifications](E07-Following-and-Notifications)
- [Current Project Status](Project-Status)
- [ZenHub — Week 8 Sprint and Story Status](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUx)
- [ZenHub Board — Product Backlog](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)
- [Sprint Retrospectives — Weekly Archive](Sprint-Retrospectives)

## Week 9 — Testing Party Preparation and Final Integration (November 10–16)

### Sprint Goal

Prepare Connect NYC for the testing party and final delivery by documenting the full user journey, improving map readability with the complete NYC dataset, and extending shared moderation to discussion content.

### Progress

**This week we improved the full NYC map with clustering:** all plotted locations participate in numbered groups, which expand as users zoom in. Search, filters and individual hotspot selection remain available across the 3,319-record dataset. Clustering (PR #82) and forum moderation (PR #83) reached main through PR #85; PR #86 repaired the static-asset test. Main build #77 passes **294 tests with 98% reported coverage**, and production now loads clustering.

The current Google Testing Document lists **seven test accounts and 57 scenarios** across all eight Epics. This week's presentation follows the Testing Party sequence: PO-led production demonstration and testing instructions, supported by Scrum Master forecast, closed points, velocity and retrospective. The format is **12 minutes plus 3 minutes of Q&A**, and main coverage is **98%**, above the required **85%**. All 31 existing User Stories are closed. Final work focuses on account readiness, interactive acceptance, recording test results and resolving feedback.

### Links

- [Week 9 Milestone — Sprint Goal and Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/5)
- [Week 9 Sprint Goal and Final-Delivery To-do List](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/84)
- [ZenHub — Week 9 Sprint, Completed PRs and Remaining Checklist](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/burndown?milestoneId=Z2lkOi8vcmFwdG9yL1NwcmludC81MzIyOTUy)
- [Testing Document — Application, Repository, Test Accounts and Scenarios](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing)
- [Week 9 Presentation — Testing Party Sequence and Page Links](Week-9-Sprint-Plan)
- [Map Clustering — Full NYC Map and User Interaction](Week-9-Sprint-Plan#map-clustering--e01--us01)
- [Week 9 Retrospective](Week-9-Sprint-Retrospective)
- [Testing Guide — Coverage and Supplemental Cases](Testing-Guide)
- [Testing Scope — What to Test and What Not to Test](Testing-Guide#what-to-test)
- [ZenHub — Team Velocity](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/reports/velocity)
- [Current Project Status](Project-Status)
- [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## Week 10 — Testing Party Feedback and Fixes (November 17–23)

### Sprint Goal

Improve Connect NYC from Testing Party feedback by fixing reported defects, evaluating usability suggestions against the product scope, and verifying the resulting changes.

### Progress

We reviewed 22 reports. Seventeen are completed, two duplicates are linked to the neighborhood-filter fix, and three reports record the HTTPS deployment handoff, the accepted registration trade-off, and deferred suggestions. The combined fixes passed 380 MySQL tests and were verified on integration. The report records the production release status and the three selected Kudos.

### Links

- [Week 10 Testing Party Review — Bugs, Fixes, Product Decisions and Kudos](Week-10-Testing-Party-Review)
- [Verified Develop Build](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279246746)
- [Testing Document — Application, Test Accounts and Scenarios](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing)

## Week 11 — Explore Nearby Places and Personal Features (November 24–December 7)

### Sprint Goal

Help users decide where to go around a Wi-Fi hotspot by showing nearby cafes, libraries, bookstores and arts venues, and complete the personal features — user profiles, Near me and notification settings — for the final demonstration.

### Progress

**This week we added Explore nearby to every hotspot:** from the map preview or a hotspot profile, users can browse nearby cafes, libraries, bookstores, and galleries and museums within 500 m to 10 km, compare them on a list and map, and open each venue's website, its OpenStreetMap entry or directions from the hotspot. The places come from a documented OpenStreetMap snapshot of 4,082 locations stored in our own database, so no paid map service or live third-party request is needed. Explore nearby merged into develop through PR #116, and the full suite passes **401 tests on MySQL 8.4**.

Users can also open **public profiles** with contributions, badges and recent activity, sort hotspots with **Near me** by distance from their location, and control each **notification category** and **light/dark mode** from a Settings page. These features, together with review replies and helpful/not-helpful votes, were released through PRs #113 and #114. All 31 existing User Stories remain closed; this week's work extends existing Epics.

### Links

- [Week 11 Milestone — Sprint Goal and Scope](https://github.com/gcivil-nyu-org/team2-mon-fall26/milestone/6)
- [Week 11 Sprint Goal — To-do Checklist](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/120)
- [Week 11 Sprint Plan — Results and Next Goal](Week‐11‐Sprint‐Plan)
- [Sprint Retrospectives — Weekly Archive](Week‐11‐Sprint‐Retrospective)
