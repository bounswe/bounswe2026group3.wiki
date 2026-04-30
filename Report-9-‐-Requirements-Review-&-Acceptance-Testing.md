# Lab 9 Report

## Requirements Review

After the MVP milestone, we revisited our original requirements and decided which ones to prioritize for the final delivery. The core flows (registration, login, map view, obstacle reporting, and route planning) are already in place, so for this phase we focused on the requirements that make the platform feel like a real community-driven accessibility tool rather than just a basic reporting app.

### Requirements we will cover for final delivery

- **Infrastructure Authority role** — A dedicated dashboard and resolve flow for authority users, so reported obstacles can be marked as "Resolved – Awaiting Validation" with a post-repair photo.
- **Richer obstacle reports** — More detailed report fields, including indoor context with building name and floor information for indoor obstacles.
- **Upvote and flag system** — Authenticated users can upvote reports they confirm and flag ones they suspect are spam. Reports auto-confirm once they reach the upvote threshold.
- **Trust Score and badges** — Users gain trust score when their reports get confirmed and lose it when their reports are deleted as spam. The "Trusted Contributor" badge is shown on the profile, and trusted contributors hit the auto-confirm threshold faster.
- **Spam reporting and moderation** — Flagged reports above a threshold appear in an admin moderation queue where they can be reviewed and deleted.
- **Passive reports and lifecycle** — Reports with no activity decay to PASSIVE automatically, and resolved reports move to CLOSED after community confirmation. The map filters these out by default.
- **Account suspension and banning** — Admins can suspend or ban accounts that abuse the system, with optional reason notes.
- **Push and in-app notifications** — Users get notified when their report is confirmed or marked as resolved by an authority.
- **Password reset** — Carried over from the MVP backlog, the full forgot-password and reset flow.

### Requirements we are deprioritizing

We are scoping down a few things to keep the timeline realistic. Real push delivery via FCM/APNs will likely stay as a stretch goal — for the final demo, in-app notifications stored in the backend should be enough to demonstrate the flow. Indoor obstacle support will be display-only (distinct icons, zoom-gated), since indoor reports are already excluded from routing on the backend and full indoor routing is out of scope.

### Plan to address remaining work

We split the remaining requirements into weekly chunks across the GitHub issues we opened:

— Password reset, trust score logic, and the trusted contributor threshold. These are foundational and unblock other features.
— Upvote and flag endpoints, the matching UI on the obstacle detail screen, indoor report fields, and the auto-decay job for stale reports. The authority resolve and list endpoints also start here.
— Authority dashboard UI, community resolution confirmation, indoor markers on the map, admin moderation API, and account suspend/ban endpoints.
— Admin moderation UI, notification system, CLOSED report exclusion from the map and routing, default active-only map view, and the test work (E2E smoke tests plus frontend coverage for auth and map).

Each issue has clear acceptance criteria and is assigned by area (backend, frontend, mobile). Backend items that other features depend on (like trust score and the upvote endpoint) are scheduled first so the frontend work in later weeks does not get blocked. We also added an E2E smoke test suite in the final week to catch integration issues before the demo rather than during it.


[13:30, 30.04.2026] Arif: # Acceptance Testing Strategy
## Neighborhood Accessibility Mapper — CMPE354 Group 3

---

## 1. Overview

Acceptance testing is the final validation gate before a system is released to its intended users. It answers the core question: "Did we build the right thing?" — confirming the system meets the expectations and requirements agreed upon with stakeholders, not merely that the internals work correctly.

For the *Neighborhood Accessibility Mapper*, acceptance testing is especially critical because the platform's primary users include people with mobility challenges who depend on the accuracy and reliability of accessibility data for safe navigation. A failure in this system has real-world consequences, so verifying correct behavior from the user's perspect…
[13:39, 30.04.2026] Arif: # Testing Strategy
## Neighborhood Accessibility Mapper — CMPE354 Group 3

---

## Acceptance Testing Strategy

## 1. Purpose

Acceptance testing answers the question: "Did we build the right thing?" It validates the system from the perspective of real users and stakeholders — confirming the platform meets their expectations as a whole, not just that individual components work in isolation. For the Neighborhood Accessibility Mapper, this is especially important because people with mobility challenges rely on the system for safe, real-world navigation.

---

## 2. User Roles Involved

| Role | Who Tests |
|---|---|
| Guest User | Unregistered visitor — browses, views obstacles, plans routes |
| Registered User | Community member — reports obstacles, upvotes, plans routes with mobility profile |
| Infrastructure Authority | Municipal officer — reviews and resolves reported issues |
| Administrator | System admin — manages flagged content and abusive accounts |

Where possible, testers should be recruited users (e.g., students with mobility needs at Boğaziçi University campus) rather than developers, to avoid bias.

---

## 3. Acceptance Criteria

The system is accepted when actual behavior matches expected behavior across all critical and high-priority scenarios. Failures are classified as:

- *Critical:* System crash, data loss, route failures, incorrect lifecycle transitions — must be fixed before release.
- *High:* Missing features, wrong notifications, incorrect role behavior — should be fixed before release.
- *Medium/Low:* Minor UI inconsistencies — can be patched post-release.

---

## 4. Acceptance Test Scenarios

Each scenario is end-to-end and framed from a user's perspective. The goal is to verify the system works as a whole for its intended users.

### Scenario A1 — Disabled User Plans an Accessible Route on Campus
A wheelchair user opens the app, sets "Wheelchair" as their mobility aid, selects a start and destination on Boğaziçi University South Campus, and requests a route. The system generates a static visual path (Blueprint) that avoids stairs, steep slopes, and all confirmed obstacles. The user follows the route using the displayed distance and street summary. Indoor obstacles along the way do not affect the route.

Validates: SRS 1.1.2, 1.1.4, 1.2.2

### Scenario A2 — Volunteer Reports a Broken Ramp and the Community Confirms It
A registered user spots a broken ramp near the library entrance. They open the app, initiate a report at their GPS location, select "Outdoor" and "Broken Ramp", upload a photo, and submit. A temporary warning marker appears on the map. Other users passing by upvote the report. Once the Verification Threshold is met, the report transitions to "Confirmed Obstacle", the original reporter receives a notification, and the ramp is now avoided in route calculations.

Validates: SRS 1.1.5, 1.1.6, 1.2.3, 1.2.5, 1.2.6

### Scenario A3 — Municipality Officer Resolves a Reported Issue
An Infrastructure Authority user logs into the dashboard, filters for "Open" issues, and finds a confirmed broken ramp report. They perform the real-world repair, then upload a post-repair photo and mark the issue as "Resolved – Awaiting Validation." The reporter and all upvoters receive notifications. The warning marker remains on the map until enough citizens submit "Confirm Resolution" votes, after which the issue is closed and the marker is removed.

Validates: SRS 1.1.7, 1.2.4

### Scenario A4 — Guest User Browses Without an Account
A visitor opens the platform without registering. They can pan and zoom the map around campus, view obstacle pins and their details, and request a route with a temporary "Avoid Stairs" preference. They cannot submit a report. Their preference is not saved after the session ends.

Validates: SRS 1.1.1.1, 1.1.3, 1.1.4, 1.1.2.3

### Scenario A5 — Administrator Handles a Malicious Report
A community member flags a report as fake. The Admin reviews the flagged queue, determines the report is indeed malicious, deletes it permanently from the database, and suspends the submitting user's account. The marker disappears from the map and the user can no longer log in.

Validates: SRS 1.1.8

---

## 5. Acceptance Testing Process

1. *Define Acceptance Criteria* — Derived from the SRS (done above).
2. *Plan Acceptance Testing* — Schedule sessions, assign tester roles, prepare the deployed test environment.
3. *Derive Acceptance Tests* — The scenarios above; each maps to SRS requirement IDs.
4. *Run Acceptance Tests* — Execute in the target environment (deployed app + physical mobile devices on or near Boğaziçi University campus).
5. *Negotiate Test Results* — Log defects with severity; team and stakeholders agree on what must be fixed before release.
6. *Reject / Accept System* — System is accepted if all Critical and High scenarios pass; Medium/Low issues are scheduled for a patch.

---

## 6. Test Environment

- *Web:* Deployed application (not localhost), tested on Chrome, Firefox, Safari, and Edge.
- *Mobile:* Physical iOS and Android devices (current and recent OS versions).
- *Accounts:* Pre-configured test accounts for each role (Guest, Registered User, Trusted Contributor, Infrastructure Authority, Admin).
- *Location:* Real GPS coordinates on/near Boğaziçi University campus (MVP scope), or mocked coordinates for controlled testing.

---




## 3. Data Strategy

### 3.1 Test Data Accumulation Strategy

The test data strategy is layered across three sources, each serving a different testing need:

#### 3.1.1 Pre-Seeded Synthetic Data (Primary)

Before running tests, a team member will manually populate the database with a representative set of users, reports, and obstacles to ensure the necessary pre-conditions are in place. This includes accounts covering all defined roles and reports spanning all obstacle categories and lifecycle states.

For data that does not depend on real-world photos — such as user accounts with varying Trust Score values or reports already in a specific lifecycle state — it may be feasible to generate these programmatically to save time. However, for obstacle reports specifically, since the system requires at least one real photograph as evidence, a fully automated approach is unlikely to be practical. In that case, team members will manually submit a set of representative reports through the app using real photos taken in the field, and these will serve as the baseline test dataset.

#### 3.1.2 Live Data from Dev Team Contributions

During the weeks before the final milestone demo, all team members will actively use the deployed app to submit real obstacle reports using their own devices and GPS locations across a wider area. This produces organic, realistic data that reflects actual usage patterns — including varied photo quality, real GPS coordinate precision drift, and natural obstacle distribution across different urban environments.

#### 3.1.3 Automated Test Fixtures

For the automated backend test suite, each test module creates its own isolated fixtures using framework-level scoping. This prevents test interference and ensures tests remain fully independent of one another.

---

### 3.2 Synthetic vs. Existing Datasets

Synthetic data is the primary approach because accessibility obstacle data, by definition, must be crowdsourced and cannot be sourced from a pre-existing dataset. The routing engine uses OpenStreetMap data for the street network, which is the one real-world dataset incorporated directly. All obstacle, user, and interaction data is generated specifically for the test environment to guarantee coverage of edge cases and lifecycle states that may not appear organically in a short testing window.

To test the community verification and Trust Score flows, team members will manually log in as separate test user accounts and upvote reports one by one until the verification threshold is reached. This manual approach ensures the behavior of the system is observed as a real user would experience it. For simpler data attributes — such as pre-assigning a user a specific reputation score — direct database edits or a helper script may be used to set up the required state without going through the full interaction flow each time.

---

### 3.3 Test Data Validation Methodologies

The following methods are used to validate that test data reflects realistic usage scenarios:

- **Coordinate validation:** All seeded obstacle coordinates are manually verified against satellite imagery to ensure they fall on actual pathways, ramps, or building entrances rather than in the middle of buildings or off-road areas.
- **Category and role completeness:** Every defined obstacle category and every user role must have at least one representative entry in the seed dataset. Tests that depend on a specific category or role will fail at setup rather than silently pass on missing data.
- **Lifecycle state coverage:** At least one report exists in every lifecycle state so that tests exercising state transitions always have a valid pre-condition.
- **Photo fixture authenticity:** Test photos are real photographs rather than placeholder images, ensuring the photo upload and storage pipeline tests exercise realistic file sizes and MIME types.
- **Geographic distribution check:** Seeded obstacle coordinates are reviewed to confirm they are spread across different sub-areas of the test region, avoiding artificial clustering that would not reflect real-world usage.

## Example Acceptance Tests
[Write your acceptance tests]

## Individual Contributions

### Ekin Kılıç

- **Requirements Review** — I wrote the requirements review section for the milestone. I went through our original requirements together with the issue list we opened for this phase, decided which ones we will realistically cover for the final delivery (authority role, upvote/flag, trust score and badges, spam moderation, passive reports, suspend/ban), and noted the ones we are scoping down (real push delivery, full indoor routing). 

- **Example Acceptance Test** — I wrote my acceptance test in the format introduced in the lecture.

### Ömer Belemir Delier
- **Data Strategy** — Together with Bora Aydemir, I wrote the data strategy section. I outlined our approach to test data accumulation, discussed the trade-offs around manual versus programmatic data generation, and defined the validation methodologies to ensure test data reflects realistic usage scenarios.