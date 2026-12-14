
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

## 4. Original proposal and final implementation

[High Level Analysis](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis) · [High Level Design](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Design) · [Project Status](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Project-Status)

### 4.1 Original system context diagram

[Original High-Level Context Diagram](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis#high-level-context-diagram)

- Review the original project vision and system context diagram.
- Compare the proposed system with the final application.
- Discuss changes to system components, user interactions and external dependencies.

### 4.2 Proposed features and delivered features

| **Epic** | **Feature** | **Original Priority** | **Status** |
|---|---|---|---|
| [E01](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1) | Discover and browse hotspots | MVP | Implemented |
| [E02](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/2) | Account registration and access | MVP | Implemented |
| [E03](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/3) | Rate and review hotspots | MVP | Implemented |
| [E04](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/4) | Official hotspot data management | MVP | Implemented |
| [E05](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/5) | Community content moderation | MVP | Implemented |
| [E06](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/6) | Hotspot availability reporting | MLP | Implemented |
| [E07](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/7) | Following and notifications | MLP | Implemented |
| E08 | Community discussions | MVP | Implemented |

[Original Epics and User Stories](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis#epics) · [Final Implemented Features](https://github.com/gcivil-nyu-org/team2-mon-fall26#implemented-demo)

### 4.3 Additional features

Additional functionality developed throughout the semester includes:

- Dark mode.
- Public user profiles and badges.
- Nearby points of interest.
- User geolocation.
- Review replies.
- Notification preferences.

### 4.4 Changes in project scope

- Compare the original MVP, MLP and nice-to-have features with the delivered application.
- Discuss additional features introduced throughout the semester and their value to users.
- Review any incomplete or deprioritized user stories in ZenHub.
- Explain the reasoning behind changes in scope and sprint priorities.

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
