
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

[Original Project Definition Document](https://docs.google.com/document/d/1Bpvyomq1KfOqbgKwaN3tcIswioq2IG5DRxG9ulynEm0/edit?usp=sharing) · [High Level Analysis](High-Level-Analysis) · [Project Status](Project-Status)

### 4.1 Original system context diagram

[Original High-Level Context Diagram](High-Level-Analysis#high-level-context-diagram)
<img width="590" height="721" alt="Screenshot 2026-10-05 at 3 16 44 PM" src="https://github.com/user-attachments/assets/74eda9d0-0561-4cd5-a939-d20341d7f36e" />

The original diagram had three parts: **users** (visitors and contributors) use the product, **administrators** manage data and community content, and **NYC Open Data** supplies official hotspot records. E01–E05 and E08 were MVP, E06 was a planned MLP enhancement, and E07 (following and notifications) was not in the diagram at all.

| | Original diagram | Delivered system |
| --- | --- | --- |
| Users and roles | Visitors, contributors, administrators | Same three roles, plus public user profiles. |
| Official data | NYC Open Data hotspot records | Same, imported and maintained by administrators. |
| Community features | Ratings, reviews, discussions, moderation | All delivered, plus review replies, votes and automated moderation. |
| E06 availability | Planned enhancement | Delivered: Working/Unavailable reports and reliability score. |
| E07 following and notifications | Not in the diagram | Delivered: follow hotspots, Inbox, outage alerts and notification settings. |
| New external data | — | OpenStreetMap nearby-places snapshot and NYC street data, both stored in our own database. |
| New external services | — | Place lookup (OpenStreetMap Nominatim), the user's browser location (Near me), and the DeepSeek AI model (AI assistant). |
| Deployment | — | AWS, with automatic deployment from Travis and HTTPS through CloudFront. |

### 4.2 Proposed and delivered features

**MVP: all 8 delivered.**

| PRD feature | Status |
| --- | --- |
| Interactive map of official hotspots | ✅ All 3,319 official hotspots, with clustering |
| Search and filter by borough, neighborhood, provider | ✅ Plus access type, place and address search |
| Hotspot profile with official info | ✅ |
| User accounts | ✅ Plus contributor/administrator roles and login cooldown |
| Official vs. community source labels | ✅ |
| Rate hotspots | ✅ |
| Leave reviews | ✅ |
| Average rating and reviews on profiles | ✅ |

**MLP: 6 of 7 delivered.**

| PRD feature | Status | Notes |
| --- | --- | --- |
| Report Working / Unavailable | ✅ | |
| Reliability score | ✅ Design changed | Based on recent availability reports rather than star ratings, so a pleasant location with broken Wi-Fi isn't scored as reliable. |
| Sort by rating or reliability | ✅ | Plus lowest rating and nearest. |
| Helpful votes on reviews | ✅ | Plus not-helpful votes and replies. |
| Recent activity indicators | ✅ | Latest report date and dated reviews. |
| Follow hotspots and notifications | ✅ | Moved from "later" to delivered. |
| Accessibility and seating tags | ❌ Deprioritized | See the remaining backlog. |

**Nice-to-haves: 1 of 4 delivered.**

| PRD feature | Status |
| --- | --- |
| AI assistant for natural-language search | ✅ Delivered |
| Neighborhood analytics | ❌ Not built |
| Read-only MCP server | ❌ Replaced by the AI assistant's read-only tools |
| Availability visualization by neighborhood | ❌ Not built |

### 4.3 Added beyond the original proposal

| Feature | Why we added it |
| --- | --- |
| AI assistant | Lets users ask for a hotspot the way they would ask a person, e.g. "quiet hotspot near Bryant Park with a bookstore nearby". |
| Search near a place and Near me | Users think in landmarks and their own location, not boroughs. |
| Explore nearby places | Helps users choose where to sit and work around a hotspot. |
| Review replies and not-helpful votes | Testers wanted to respond to each other, not only post separate reviews. |
| Automated moderation | Keeps spam and personal information off the site before a moderator sees it. |
| Public profiles and badges | Builds trust in who is contributing. |
| Settings and dark mode | Users control their notifications and display. |

### 4.4 Changes in scope

- **Moved up:** following and notifications (E07) were added after the core features were stable, because returning users needed a reason to come back.
- **Deprioritized:** accessibility and seating tags, and the analytics nice-to-haves, in favor of features that testers and users asked for.
- **Design changes we made deliberately:** the reliability score uses availability reports, and review replies were added after the original analysis separated reviews from discussions. Both followed testing-party feedback.

## 5. Application walkthrough


**Demo scenario:** A student looking for a reliable public Wi-Fi hotspot discovers a location, contributes feedback and interacts with other members of the Connect NYC community.

The walkthrough will use multiple browser sessions to demonstrate interactions between visitors, registered users and administrators.

| **Application Link** |  [ConnectNYC](http://d2v6lryhh5uycr.cloudfront.net/) |

| **Feature** | **Demonstration** |
|---|---|
| E01 — Hotspot discovery | Interactive map, location search, filters, hotspot profiles and average ratings |
| E02 — Account access | Registration, login, logout and contribution permissions |
| E03 — Ratings and reviews | Create, edit and delete reviews, upvote reviews and reply to other users |
| E04 — Official data management | Official source labels, hotspot management and CSV imports |
| E05 — Content moderation | Flag content, review flagged content and demonstrate administrator actions |
| E06 — Availability reporting | Report hotspot availability and view community-reported status |
| E07 — Following and notifications | Follow hotspots, receive notifications and manage notification preferences |
| E08 — Community discussions | Create discussions, respond to posts and interact with other users |
| Additional features | Dark mode, public profiles, badges and nearby locations |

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
