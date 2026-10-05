# Connect NYC — High-Level Context Analysis

Connect NYC helps people find public Wi-Fi in New York City and use community feedback to decide which hotspot to try. It combines official hotspot records with separately identified user ratings, reviews, public community discussions and, in planned enhancements, availability reports.

**Status:** Requirements draft for team review · **Updated:** October 5, 2026. Publication of this page does not mean team approval or completed implementation.

[ZenHub workspace](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board) · [Original team context sketch](https://github.com/gcivil-nyu-org/team2-mon-fall26/wiki/Home)

## Sprint Goal

- [Sprint Goal card — #13](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/issues/gh/gcivil-nyu-org/team2-mon-fall26/13)

Collaborate as a team to review project documents and produce agreed-upon project requirements in the form of user stories.

For this requirements sprint, identify the main personas and epics, show their relationships in a context diagram, and create user stories for each epics.

## High-Level Context Diagram

The diagram shows three main relationships: users access product features, administrators manage data and community content, and NYC Open Data supplies official hotspot records. “User” includes visitors and registered contributors; contribution actions require sign-in. E01–E05 and E08 are MVP capabilities; E06 and E07 are planned MLP enhancements.

<img width="590" height="721" alt="Screenshot 2026-10-05 at 3 16 44 PM" src="https://github.com/user-attachments/assets/74eda9d0-0561-4cd5-a939-d20341d7f36e" />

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

Personas describe users' needs. The diagram groups visitors and registered contributors as **User** for clarity. Their **permission roles** remain distinct: a visitor can search and read hotspot information, reviews and public discussions without signing in; a registered contributor can submit and manage their own contributions and participate in forum discussions; an administrator maintains data and moderates reviews and forum content. Students, tourists and other personas do not require different account types. NYC Open Data is an external data source, not a user persona.

## Epics and ZenHub Traceability

Each row maps one diagram node to its corresponding Epic requirement and GitHub issue. Open the ZenHub workspace to demonstrate the Epic cards; the links below provide their readable GitHub records.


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

#### User Stories

- As a visitor, I want to create an account, so that I can contribute ratings and reviews to ConnectNYC.
- As a registered contributor, I want to log in, so that I can access contribution features under my own identity.
- As a registered contributor, I want to log out, so that my account is protected when I finish using the site.
- As a visitor, I want to browse hotspots and read reviews without an account, so that I am only asked to sign in when I want to contribute.
- As an administrator, I want my account to have elevated permissions, so that I can manage official hotspot data and moderate content.

### E03 (Rate & Review Hotspots) - User

This epic allows users to rate and review Wi-Fi hotspots based on factors such as reliability, accessibility, availability and overall usefulness.

#### User Stories

- As a registered contributor, I want to submit a rating and written review for a hotspot, so that I can share my first-hand Wi-Fi experience with others.
- As a visitor, I want to see a hotspot's average rating, so that I can quickly judge the Wi-Fi quality before going there.
- As a registered contributor, I want to edit my own rating or review, so that I can correct mistakes or update my experience.
- As a registered contributor, I want to delete my own rating or review, so that I can remove content I no longer want to share.
- As a visitor, I want to mark helpful reviews with an upvote, so that the most useful community feedback is easier to identify. (MLP)

### E04 (Maintain Official Hotspot Data) - Administrator

This epic allows administrators to maintain accurate official hotspot information, including hotspot locations, providers, types and other relevant details.

#### User Stories

- As an administrator, I want to import official NYC Open Data hotspot records and view what is stored, so that the site has a complete catalog of public Wi-Fi hotspots.
- As an administrator, I want to update or remove hotspot records, so that visitors only see accurate, current hotspots.
- As a visitor, I want official hotspot data labeled separately from community content, so that I know which information comes from NYC and which comes from users.

### E05 (Moderate Community Content) - Administrator

This epic allows administrators to review and moderate user-generated content, including reviews, ratings, reports and discussion posts. Moderation helps keep the platform accurate, respectful and useful.

#### User Stories

- As an administrator, I want to review ratings, reviews and flagged content, so that I can find content that may violate community guidelines.
- As an administrator, I want to remove content that violates guidelines, so that the community stays useful and appropriate.
- As a registered contributor, I want to flag inappropriate or misleading content, so that administrators can review it.

### E06 (Report Availability & Assess Reliability) - User & Administrator

This epic allows users to report whether hotspots are available and reliable. These reports help other users make informed decisions and help administrators identify inaccurate or outdated hotspot information.

#### User Stories

- As a registered contributor, I want to report a hotspot as Working or Unavailable, so that others know its current status.
- As a visitor, I want to see a hotspot's reliability score and how recent the reports are, so that I can judge whether it is likely to work.
- As a visitor, I want to sort hotspots by rating or reliability, so that I can find the best options first.

### E07 (Follow Hotspots & Receive Updates) - User

This is a planned later feature. It would allow users to follow specific hotspots and receive updates or notifications about changes in availability, reliability or other hotspot information. It is not included in the current context diagram or current MVP scope.

#### User Stories

- As a registered contributor, I want to follow and unfollow hotspots, so that I can keep track of the ones I regularly use.
- As a registered contributor, I want to see a list of the hotspots I follow, so that I can quickly check on them.
- As a registered contributor, I want to be notified about new reports or reviews on hotspots I follow, so that I stay informed.

### E08 (Discussion Forum & Community Interaction) - User & Administrator

This epic provides a public discussion forum where users can discuss hotspot reliability, accessibility, availability, crowding and other community concerns. Users may contribute posts, comments and replies, while administrators may moderate inappropriate or inaccurate content. Direct messaging between users is outside the current scope and may be considered as a later feature.

#### User Stories

- As a user, I want to read and create discussion posts, so that I can share and learn about Wi-Fi connectivity experiences in NYC.
- As a registered contributor, I want to comment on posts and reply to other users, so that I can take part in the conversation.
- As a registered contributor, I want to upvote helpful contributions and report inappropriate ones, so that the forum stays useful and safe.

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