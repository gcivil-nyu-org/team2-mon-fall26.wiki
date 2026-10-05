# Connect NYC — High-Level Context Analysis

Connect NYC helps people find public Wi-Fi in New York City and use community feedback to decide which hotspot to try. It combines official hotspot records with separately identified user ratings, reviews, public community discussions and, in planned enhancements, availability reports.

**Status:** Requirements draft for team review · **Updated:** October 5, 2026. Publication of this page does not mean team approval or completed implementation.

[ZenHub workspace](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board) · [Original team context sketch](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Home)

## Sprint Goal

[Sprint Goal card — #13](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/13) · [GitHub record](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/13)

Collaborate as a team to review project documents and produce agreed-upon project requirements in the form of user stories.

For this requirements sprint, identify the main personas and epics, show their relationships in a context diagram, and refine user stories for **one epic only: E01 — Finding a Wi-Fi Hotspot**. The current ZenHub sprint is September 28–October 11, 2026; this page does not set a separate class deadline.

## High-Level Context Diagram

The diagram shows three main relationships: users access product features, administrators manage data and community content, and NYC Open Data supplies official hotspot records. “User” includes visitors and registered contributors; contribution actions require sign-in. E01–E05 and E08 are MVP capabilities; E06 and E07 are planned MLP enhancements.

<img width="590" height="721" alt="Screenshot 2026-10-05 at 3 16 44 PM" src="https://github.com/user-attachments/assets/74eda9d0-0561-4cd5-a939-d20341d7f36e" />



## Main User Personas

| Persona | Need / goal | Related epics |
| --- | --- | --- |
| Student | Find accessible public Wi-Fi for study and coursework. | E01; E03; E08; planned E06/E07 |
| Remote worker | Compare hotspots and community experiences before choosing a place to work. | E01; E03; E08; planned E06/E07 |
| Job seeker | Locate public internet access for job searches and applications. | E01; E08; planned E06 |
| Tourist / visitor | Find Wi-Fi around an unfamiliar location or landmark. | E01; E03; E08 |
| Resident without reliable internet | Locate useful public connectivity and revisit frequently used hotspots. | E01; E08; planned E06/E07 |
| Community administrator | Maintain official records and moderate inappropriate community content. | E04; E05; E08 |

Personas describe users' needs. The diagram groups visitors and registered contributors as **User** for clarity. Their **permission roles** remain distinct: a visitor can search and read hotspot information, reviews and public discussions without signing in; a registered contributor can submit and manage their own contributions and participate in forum discussions; an administrator maintains data and moderates reviews and forum content. Students, tourists and other personas do not require different account types. NYC Open Data is an external data source, not a user persona.

## Epics and ZenHub Traceability

Each row maps one diagram node to its corresponding Epic requirement and GitHub issue. Open the ZenHub workspace to demonstrate the Epic cards; the links below provide their readable GitHub records.

| ID | Epic / card | Scope | Intended outcome |
| --- | --- | --- | --- |
| E01 | [Finding a Wi-Fi Hotspot — #1](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1) | MVP · first epic for stories | Browse/search/filter official hotspots and inspect hotspot profiles with clearly identified community feedback. |
| E02 | [Account Registration & Access — #2](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/2) | MVP | Sign up and sign in to contribute while keeping discovery and reading accessible to visitors. |
| E03 | [Rate & Review Hotspots — #3](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/3) | MVP; helpful votes are MLP | Create ratings/reviews, read community experiences, and edit/delete one's own contributions. |
| E04 | [Maintain Official Hotspot Data — #4](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/4) | MVP support | Import, update and remove official hotspot records with administrator controls. |
| E05 | [Moderate Community Content — #5](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/5) | MVP support | Allow administrators to review and moderate inappropriate community content. |
| E06 | [Report Availability & Assess Reliability — #6](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/6) | Planned MLP | Submit Working/Unavailable reports and interpret recent activity and community-derived reliability. |
| E07 | [Follow Hotspots & Receive Updates — #7](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/7) | Planned MLP | Follow frequently used hotspots, access a personal list and receive relevant updates. |
| E08 | [Discussion Forum & Community Interaction — #14](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/14) | MVP | Read public discussions; registered users create posts, comments and replies, upvote helpful contributions and report content; administrators moderate forum content. Private messaging is outside scope. |

MVP means the essential usable product. MLP enhancements make it more useful and appealing after the core experience works; they are not all commitments for this sprint. Accessibility/seating tags, reliability sorting and helpful votes on hotspot reviews remain MLP enhancements to refine with their related epics. AI/MCP and advanced analytics remain future scope.

### Relationship to the original team sketch

- “Search & Browse WiFi Hotspots” and “View Hotspot Information” are combined into E01 because they form one discovery goal.
- Account registration maps to E02; ratings/reviews map to E03.
- Data import and administrator data management are combined into E04; moderation maps to E05.
- Availability reporting maps to planned E06. E07 captures the PRD's planned follow/notification capability.
- E08 maps to the public discussion forum and community interaction capability documented on Home. It complements hotspot-specific ratings/reviews in E03 and uses the moderation capability in E05; private messaging is outside scope.
- The [original sketch remains on Home](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Home) for comparison. The team should confirm this consolidation during review.

## One Epic for Detailed User Stories

**Selected epic: [E01 — Finding a Wi-Fi Hotspot](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1).** Discovery provides the first useful end-to-end experience and establishes the hotspot data/profile foundation for later contribution features. It needs an initial official dataset from E04, but public browsing does not depend on account registration.

**The team maintains the user-story cards in ZenHub.** Link the agreed stories to E01 and use those live cards as the authoritative story set. This Wiki does not duplicate or replace teammates' story drafts. Each story should identify the user, goal and benefit, with testable acceptance criteria and any dependencies. Story scope, estimates and ownership require team agreement. Other epics stay at a high level for this assignment.

## Decisions to Confirm Together

- Confirm the personas, eight-epic grouping and MVP/MLP boundary.
- Confirm the official dataset fields, including how neighborhood filtering is supported.
- Confirm E01's first development scope. Nearby-distance/list search shown in UX concepts is a proposed extension until the team includes it in an agreed story.
- Define reliability calculation, report freshness, tag provenance and notification delivery before implementing their MLP features. A listed hotspot or old positive report must not be presented as a guarantee of current availability.

## Sprint Demo Sequence

1. Explain the Sprint Goal and how the requirements work moved the project forward; show the Sprint Goal card in ZenHub.
2. Show this Wiki diagram and explain personas/roles and epics; then show the matching Epic cards in ZenHub.
3. Show and explain the user-story cards for **E01 only**, including their acceptance criteria and relationship to the epic.
4. Answer **Yes or No** to “Did the team achieve the Sprint Goal?” Use the live card/checklist and team review outcome as evidence. Draft publication alone is not agreement.

Assign speakers and review the story set together before the demo. The sprint is about agreed requirements; it does not imply these product features have already been implemented.

## Requirements Sprint

- [High Level Analysis — context diagram, personas and Epic mapping](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/High-Level-Analysis)
- [Sprint Goal card — #13](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/13)
- [ZenHub workspace](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

The original team sketch is preserved above. The diagram represents the current project scope and corresponds to the main ConnectNYC epics documented below. Following hotspots and receiving notifications is planned as a later feature and is therefore not shown in the current diagram.

## User Personas

### Students

Students need dependable public Wi-Fi for studying, completing assignments, attending online classes, and accessing educational resources. They may search for hotspots near their homes, campuses, libraries, or other study locations. They benefit from seeing hotspot reliability, availability, and information about whether a location is suitable for studying.

### Remote Workers

Remote workers need reliable public Wi-Fi when they are working outside their homes or do not have dependable internet access. They may search for hotspots based on location, reliability, accessibility, and other characteristics that affect their ability to work.

### Job Seekers

Job seekers may use ConnectNYC to find reliable internet access for completing online applications, communicating with employers, attending virtual interviews, and preparing employment materials. They need current information so they do not travel to a hotspot that is unavailable or unreliable.

### Tourists and Visitors

Tourists and visitors need convenient public Wi-Fi for navigation, communication, accessing travel information, and using online services while exploring New York City. They may search for hotspots by neighborhood, borough, or nearby location and may need to view hotspot information without creating an account.

### Community Administrators

Community administrators are responsible for maintaining official hotspot information and monitoring community-generated content. They may review hotspot data, moderate inappropriate or inaccurate reviews and discussion posts, and analyze community reports to identify areas with unreliable or limited public Wi-Fi access.

## Epics

### E01 (Finding a Wi-Fi Hotspot) - User

This epic allows users to find public Wi-Fi hotspots based on their location and preferred search criteria. It includes viewing hotspots on a map, searching by location and filtering results by relevant hotspot characteristics.

#### User Stories

- As a user, I want to view Wi-Fi hotspots on an interactive map, so that I can identify nearby locations.
- As a user, I want to search for hotspots by location, so that I can find Wi-Fi near a specific area.
- As a user, I want to filter hotspots by borough or neighborhood, so that I can narrow my search.
- As a user, I want to filter hotspots by provider, so that I can choose a preferred provider.
- As a user, I want to filter hotspots by hotspot type, so that I can find a location appropriate for my needs.

### E02 (Account Registration & Access) - User

This epic covers creating and accessing a ConnectNYC account for features that require authentication, such as submitting reviews, ratings, reports and discussion posts.

### E03 (Rate & Review Hotspots) - User

This epic allows users to rate and review Wi-Fi hotspots based on factors such as reliability, accessibility, availability and overall usefulness.

### E04 (Maintain Official Hotspot Data) - Administrator

This epic allows administrators to maintain accurate official hotspot information, including hotspot locations, providers, types and other relevant details.

### E05 (Moderate Community Content) - Administrator

This epic allows administrators to review and moderate user-generated content, including reviews, ratings, reports and discussion posts. Moderation helps keep the platform accurate, respectful and useful.

### E06 (Report Availability & Assess Reliability) - User & Administrator

This epic allows users to report whether hotspots are available and reliable. These reports help other users make informed decisions and help administrators identify inaccurate or outdated hotspot information.

### E07 (Follow Hotspots & Receive Updates) - User

This is a planned later feature. It would allow users to follow specific hotspots and receive updates or notifications about changes in availability, reliability or other hotspot information. It is not included in the current context diagram or current MVP scope.

### E08 (Discussion Forum & Community Interaction) - User & Administrator

This epic provides a public discussion forum where users can discuss hotspot reliability, accessibility, availability, crowding and other community concerns. Users may contribute posts, comments and replies, while administrators may moderate inappropriate or inaccurate content. Direct messaging between users is outside the current scope and may be considered as a later feature.
