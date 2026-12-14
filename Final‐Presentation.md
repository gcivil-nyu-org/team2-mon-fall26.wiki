
# Final Presentation

**Connect NYC · Team 2 · Final Project Demo (December 14, 2026)**

[GitHub Repository](https://github.com/gcivil-nyu-org/team2-mon-fall26) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board) · [High Level Analysis](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis) · [High Level Design](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Design) · [Production Application](http://d2v6lryhh5uycr.cloudfront.net)

## 1. Project Overview

**Connect NYC** helps people in New York City find public Wi-Fi they can actually rely on.

**The problem:** NYC publishes thousands of official Wi-Fi hotspot locations, but the official data only says where a hotspot *is*, not whether it works, how good it is, or whether it is a good place to sit and work. People travel to a hotspot and find it down, slow or crowded.

**Our solution:** Connect NYC combines the official NYC Open Data hotspot records with clearly labeled community information: ratings and reviews, Working/Unavailable reports, a reliability score, discussions and nearby places to work or study. Users can search by place, find hotspots near them, ask an AI assistant in plain English, and follow hotspots to get notified when something changes.

**Who it is for:**

| User | Why they need it |
| --- | --- |
| Students | Dependable Wi-Fi for studying and online classes near campus, libraries and cafes. |
| Remote workers | Reliable connections and places to work outside the home. |
| Job seekers | Current information before travelling to complete applications or attend virtual interviews. |
| Tourists and visitors | Wi-Fi near landmarks, without needing an account. |
| Community administrators | Maintain official data and moderate community content. |

## 2. Continuous Integration and Test Coverage

**Main:** [![build](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=main)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds) [![coverage](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=main)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=main)

**Develop:** [![build](https://app.travis-ci.com/gcivil-nyu-org/team2-mon-fall26.svg?branch=develop)](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds) [![coverage](https://coveralls.io/repos/github/gcivil-nyu-org/team2-mon-fall26/badge.svg?branch=develop)](https://coveralls.io/github/gcivil-nyu-org/team2-mon-fall26?branch=develop)

- Every pull request and every push to develop and main runs on [Travis CI](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds): Black formatting, Flake8 linting, Django system and migration checks, and the full test suite on MySQL 8.4.
- The suite has over 430 Django tests, plus Node tests for the AI assistant service. Coverage is **99%**, well above the required 85%.
- A successful main build deploys automatically to AWS.

## 3. ZenHub and Sprint Performance

[ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board) · [Open Issues](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues?q=is%3Aissue+is%3Aopen) · [Closed Issues](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues?q=is%3Aissue+is%3Aclosed)

### Velocity

| Sprint | Focus | Forecast | Closed |
| --- | --- | --- | --- |
| Week 5 | E01 discovery | 19 points | 16 points (one 3-point acceptance task carried over) |
| Week 6 | E02 accounts, E03 reviews | 19 points | 19 points |
| Week 7 | E05 moderation, E06 availability | Not recorded | 11 points, 8 of 8 Stories |
| Weeks 8–11 | E07 notifications, testing-party fixes, extensions | Not estimated | All 31 User Stories closed |

**What we learned:** estimates were most accurate when the team estimated during Sprint Planning (Weeks 5–6). Later sprints mixed Stories, bug fixes and extensions that we did not estimate, which makes velocity harder to compare. That is one of our main process lessons.

## 4. Original Proposal and Final Implementation

[Original Project Definition Document (PRD)](https://docs.google.com/document/d/1Bpvyomq1KfOqbgKwaN3tcIswioq2IG5DRxG9ulynEm0/edit?usp=sharing) · [High Level Analysis](High-Level-Analysis) · [Project Status](Project-Status)

**Original vision (PRD):** a web platform that combines the official NYC Wi-Fi hotspot dataset with community reviews and reports, so users can see not only *where* hotspots are, but also *how reliable and usable* they are.

### 4.1 Original system context diagram

[Original High-Level Context Diagram](High-Level-Analysis#high-level-context-diagram)

<img width="590" height="721" alt="Original Connect NYC high-level context diagram" src="https://github.com/user-attachments/assets/74eda9d0-0561-4cd5-a939-d20341d7f36e" />

The original diagram has three parts: **users** (visitors and contributors) use the product, **administrators** manage data and community content, and **NYC Open Data** supplies official hotspot records. E01–E05 and E08 were MVP, E06 was a planned MLP enhancement, and E07 (following and notifications) was planned for later and not shown in the diagram.

| | Original diagram | Delivered system |
| --- | --- | --- |
| Users and roles | Visitors, contributors, administrators | Same three roles, plus public user profiles. |
| Official data | NYC Open Data hotspot records | Same, imported and maintained by administrators. |
| Community features | Ratings, reviews, discussions, moderation | All delivered, plus review replies, votes and automated moderation. |
| E06 availability | Planned enhancement | Delivered: Working/Unavailable reports and a reliability score. |
| E07 following and notifications | Planned for later, not in the diagram | Delivered: follow hotspots, Inbox, outage alerts and notification settings. |
| External data | NYC Open Data only | Also an OpenStreetMap nearby-places snapshot and NYC street data, both stored in our own database. |
| External services | None | Place lookup (OpenStreetMap Nominatim), the browser's location (Near me) and the DeepSeek AI model (AI assistant). |
| Deployment | Not covered | AWS, deployed automatically from Travis, with HTTPS through CloudFront. |

### 4.2 MVP — all 8 delivered

| PRD feature | Status | Delivered |
| --- | --- | --- |
| Interactive map of official NYC Wi-Fi hotspots | ✅ | All 3,319 official hotspots, with marker clustering. |
| Search/filter by borough, neighborhood and provider | ✅ | Plus access type, and search near a landmark or address. |
| Hotspot profile with official info | ✅ | Location, provider, type and source dates. |
| User accounts (sign up/login) | ✅ | Plus contributor/administrator roles and login cooldown. |
| Source labeling (official vs. community) | ✅ | Every profile separates official data from community feedback. |
| Users can rate hotspots | ✅ | 1–5 stars, one per user per hotspot, editable. |
| Users can leave reviews | ✅ | Written reviews with edit and delete. |
| Average ratings and reviews on profiles | ✅ | Average rating and community reviews on each profile. |

### 4.3 MLP — 6 of 7 delivered

| PRD feature | Status | Delivered, or why not |
| --- | --- | --- |
| "Report unavailable" / "report working" | ✅ | Contributors report Working or Unavailable on each hotspot. |
| Reliability score based on ratings and reviews | ✅ Design changed | The score uses recent availability reports instead of star ratings. A rating describes the experience, while a report says whether the Wi-Fi works, so a pleasant spot with broken Wi-Fi isn't scored as reliable. |
| Sort by rating or reliability | ✅ | Plus lowest rating and nearest to me. |
| Helpful/upvote for reviews | ✅ | Plus not-helpful votes and replies. |
| Recent activity indicators | ✅ | Latest report date and dated reviews on each profile. |
| Follow hotspots and receive notifications | ✅ | Follow, Inbox, outage alerts and per-category notification settings. |
| Accessibility and seating tags | ❌ Not built | Deprioritized for notifications and forum moderation, which more user journeys depended on. Other data sets are required to obtain information about seating and accessibility. For now, users describe seating and accessibility in reviews and discussions. |

### 4.4 Nice-to-haves — 1 of 4 delivered

| PRD feature | Status | Delivered, or why not |
| --- | --- | --- |
| AI assistant for natural-language search and recommendations | ✅ | Users ask in plain English; the assistant searches our hotspot and nearby-place data and shows results on a live map. |
| Advanced neighborhood-level analytics | ❌ Not built | Needs a large volume of real availability reports to be meaningful; we prioritized collecting reports first. |
| Read-only MCP server | ❌ Not built | The AI assistant covers the same goal, read-only hotspot search and comparison, inside the app. |
| Wi-Fi availability visualization by neighborhood | ❌ Not built | Same data dependency as analytics. Map clustering already shows where hotspots are concentrated. |

### 4.5 Personas and CRUD

| Persona (PRD) | Delivered|
| --- | --- |
| Students | Search near campus or home, reliability before commuting, outage reports, review comments, nearby libraries and cafes |
| Remote workers | Reliability scores, follow and outage alerts, nearby cafes |
| Job seekers | Reliability scores and recent reports |
| Tourists / visitors | Map search by borough or landmark, no login needed, icon- and rating-based interface, Near me |
| Community admins | Moderation of flagged content, data import, editing and retirement |

| Role | Create | Read | Update | Delete |
| --- | --- | --- | --- | --- |
| Admin | ✅ Import official hotspot data | ✅ Hotspots, ratings, reviews, flagged content | ✅ Update official records. Moderation approves or removes user content rather than editing it, so users' words are never changed. | ✅ Retire outdated hotspots and remove guideline violations |
| User | ✅ Account, ratings, reviews, replies, reports, discussions | ✅ Hotspots, ratings, reviews, profiles | ✅ Own reviews, ratings and posts | ✅ Own reviews, replies and posts |

### 4.6 Added beyond the original proposal

| Feature | Value to users |
| --- | --- |
| Discussion forum with shared moderation | Users ask for recommendations and help each other; one moderation workflow covers reviews and forum content. |
| Automated moderation | Blocks links and personal information, and holds suspicious content for a moderator, before it reaches the public. |
| Search near a place and Near me | Users think in landmarks and their own location, not boroughs. |
| Explore nearby places | Shows cafes, libraries and bookstores around a hotspot, so users can choose where to sit and work. |
| Review replies and not-helpful votes | Reviews become a conversation, and the most useful ones stand out. |
| Public profiles and badges | Shows who contributes and builds trust in community information. |
| Settings and dark mode | Users control their notifications and display. |

### 4.7 Why the scope changed

- **Moved up:** following and notifications (E07) were planned for later but delivered once the core features were stable, because they give returning users a reason to come back.
- **Deprioritized:** accessibility/seating tags, crowding reports and the analytics nice-to-haves. Each needed either new agreed definitions or a large volume of real report data, so we put the time into features users could use right away.
- **Added:** location-based search, nearby places and the AI assistant, which make finding a hotspot easier. All MVP features were delivered before any of these were started.

## 5. Application Walkthrough

**Scenario:** a student looking for reliable Wi-Fi near Bryant Park discovers a hotspot, contributes feedback, and interacts with another user and an administrator.

We use three browser windows side by side: **Visitor** (private window, not signed in), **Student** (contributor account), and **Admin** (administrator account). A second contributor account replies and flags.

| # | Window | Feature | Demonstration |
| --- | --- | --- | --- |
| 1 | Visitor | E01 Discovery | Map and clustering, search "Bryant Park", filters, a hotspot profile with official labels and average rating. Browsing needs no account. |
| 2 | Visitor | Search near a place, Near me | Search near a landmark; then Near me sorts hotspots nearest first. |
| 3 | Visitor | Explore nearby | Show cafes and libraries around the hotspot, change the radius, open directions. |
| 4 | Visitor | AI assistant | Ask: "quiet hotspot near Bryant Park with a bookstore nearby"; show the live search, cards and map. |
| 5 | Student | E02 Accounts | Sign up or log in; a visitor trying to contribute is sent to log in and returned. |
| 6 | Student | E03 Reviews | Rate and review the hotspot, edit it, and show the average update. |
| 7 | Student | E06 Availability | Report Working; show the reliability score and latest report. |
| 8 | Student | E07 Following | Follow the hotspot. |
| 9 | Second user | Replies and votes | Vote the student's review helpful and reply to it. |
| 10 | Student | Notifications, profile | The Inbox shows the reply; open the student's public profile and badges; show Settings and dark mode. |
| 11 | Student | E08 Discussions | Ask a question in the forum linked to the hotspot; the second user answers. |
| 12 | Second user | E05 Flagging | Flag an inappropriate reply. |
| 13 | Admin | E05 Moderation | Moderation queue: review the flag, remove the content with a reason, show the moderation log. |
| 14 | Admin | E04 Official data | Hotspot management list, edit a record, and the CSV import page. 

## 6. Conclusions, takeaways and lessons learned

[Sprint Retrospectives](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Sprint-Retrospectives) · [Testing Party Review](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Week-10-Testing-Party-Review)

| **Topic** | **Lesson Learned** |
|---|---|
| Agile development | Breaking down large features into manageable user stories and adjusting priorities based on sprint progress. |
| Sprint estimation | Understanding the importance of realistic story point estimates and accounting for dependencies between tasks. |
| Team collaboration | Communicating changes, reviewing pull requests and coordinating work across interconnected features. |
| Continuous integration | Using automated testing and linting to identify regressions before integrating changes. |
| Software testing | Testing edge cases, permissions and interactions between features rather than only testing individual components. |
| System design | Designing maintainable components that support additional functionality as the application grows. |
| Deployment | Understanding the differences between local development and production environments. |
| User feedback | Using feedback from testing parties to identify usability issues and improve the application. |
| Project management | Balancing new functionality with technical debt, testing and existing commitments. |

**Final takeaway:** Throughout the semester, we learned that software engineering involves much more than implementing individual features. Delivering a complete application requires planning, communication, testing, integration, deployment and continuously adapting to changing requirements.
