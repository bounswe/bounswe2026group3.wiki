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
Each test below follows the **Given / When / Then** format and is traceable to a specific SRS requirement. Tests cover both happy paths (✅) and edge cases (⚠️).

---

### ET-01 — Ali Akkaya: Successful User Registration ✅ Happy Path
**Requirement:** SRS 1.1.1.3, 1.1.1.4
**Type:** Happy Path

| | |
|---|---|
| **Given** | A visitor has no existing account and is on the registration page |
| **When** | They enter full name `Ali Test`, email `ali.test@boun.edu.tr`, birth date `2000-05-15`, and password `Secure#2026`, then click "Register" |
| **Then** | The account is created, the user is redirected to the map view, and a success confirmation is displayed |

**Pass Condition:** User is redirected to the map and can immediately log in with the registered credentials.
**Fail Condition:** An error is shown, the account is not created, or the user is not redirected.

---

### ET-02 — Bora Aydemir: Obstacle Report Blocked Without Photo ⚠️ Edge Case
**Requirement:** SRS 1.1.5.4
**Type:** Edge Case

| | |
|---|---|
| **Given** | A registered user is logged in and has the obstacle reporting form open with GPS location set |
| **When** | They fill in category `Broken Ramp`, add a description, but submit the form **without uploading any photo** |
| **Then** | The submission is rejected and an error message is shown: *"At least one photo is required"* |

**Pass Condition:** Form does not submit; error message is clearly displayed.
**Fail Condition:** Report is created without a photo, or no error feedback is given.

---

### ET-03 — Ömer Belemir Delier: Route Avoids a Confirmed Obstacle ✅ Happy Path
**Requirement:** SRS 1.2.2.1, 1.2.3.3
**Type:** Happy Path

| | |
|---|---|
| **Given** | A confirmed obstacle exists on the direct path between South Gate and Kennedy Lodge, and the user has a Wheelchair mobility profile |
| **When** | The user requests a route from `South Gate` to `Kennedy Lodge` |
| **Then** | The returned route does not pass through the blocked segment and provides an accessible alternative path |

**Pass Condition:** Route visibly bypasses the obstacle segment; no stairs or blocked paths are included.
**Fail Condition:** Route passes through the confirmed obstacle, or no alternative is returned.

---

### ET-04 — Arif Evren: Trust Score Increments After Report Is Verified ✅ Happy Path
**Requirement:** SRS 1.2.5.2
**Type:** Happy Path

| | |
|---|---|
| **Given** | User `arif.test@boun.edu.tr` has a Trust Score of 0 and one report in "Unverified" status; the Verification Threshold is 3 |
| **When** | Three other registered users each upvote the report |
| **Then** | The report transitions to "Confirmed Obstacle", Arif's Trust Score increases by 1, and a push notification is sent to Arif |

**Pass Condition:** Trust Score = 1, report status = "Confirmed Obstacle", notification delivered.
**Fail Condition:** Score stays at 0, status does not change, or notification is not sent.

---

### ET-05 — Ulaş Sertan Kemeç: Resolve Issue Without Photo Is Blocked ⚠️ Edge Case
**Requirement:** SRS 1.1.7.4
**Type:** Edge Case

| | |
|---|---|
| **Given** | An Infrastructure Authority user is logged in and a verified obstacle report is open in the dashboard |
| **When** | The user clicks "Mark as Resolved" and attempts to confirm the status change **without uploading a post-repair photo** |
| **Then** | The status change is blocked and a warning is displayed: *"A post-repair photo is required to mark this issue as resolved"* |

**Pass Condition:** Issue status remains unchanged; warning message is shown.
**Fail Condition:** Issue is marked as resolved without a photo being attached.

---

### ET-06 — Ekin Kılıç: Passive Report Is Not Treated as an Obstacle in Routing ⚠️ Edge Case
**Requirement:** SRS 1.2.2.3, 1.2.3.2
**Type:** Edge Case

| | |
|---|---|
| **Given** | A report on a path segment has transitioned to "Passive" status (no interactions within the inactivity period), and it lies on the shortest route between North Campus Entrance and the Rectorate Building |
| **When** | A user requests a route between those two points |
| **Then** | The route uses the shortest path through the passive-report segment, since passive reports are excluded from the routing graph |

**Pass Condition:** Route passes through the segment; passive report is not treated as a blockage.
**Fail Condition:** Route unnecessarily avoids the segment as if the passive report were an active obstacle.

---

### ET-07 — Baran Önder: Suspended User Cannot Log In ⚠️ Edge Case
**Requirement:** SRS 1.1.8.3
**Type:** Edge Case

| | |
|---|---|
| **Given** | An Admin has suspended the account `spammer@test.com` via the admin panel |
| **When** | The suspended user attempts to log in with their valid email and password |
| **Then** | Login is denied and a message is displayed: *"Your account has been suspended"* |

**Pass Condition:** Login fails with an informative suspension message; user cannot access any features.
**Fail Condition:** Suspended user is able to log in, or the error message is absent or misleading.

---

## Traceability Summary

| Test ID | Team Member | Feature | Path Type | SRS Requirement |
|---|---|---|---|---|
| ET-01 | Ali Akkaya | Registration | Happy Path | 1.1.1.3, 1.1.1.4 |
| ET-02 | Bora Aydemir | Obstacle Reporting | Edge Case | 1.1.5.4 |
| ET-03 | Ömer Belemir Delier | Route Planning | Happy Path | 1.2.2.1, 1.2.3.3 |
| ET-04 | Arif Evren | Trust & Gamification | Happy Path | 1.2.5.2 |
| ET-05 | Ulaş Sertan Kemeç | Infrastructure Authority | Edge Case | 1.1.7.4 |
| ET-06 | Ekin Kılıç | Routing / Report Lifecycle | Edge Case | 1.2.2.3, 1.2.3.2 |
| ET-07 | Baran Önder | Admin Operations | Edge Case | 1.1.8.3 |

---

## Individual Contributions

### Bora Aydemir

- Helped organize the Lab 9 documentation by opening the Wiki page and the main report issue [#197](https://github.com/bounswe/bounswe2026group3/issues/197)
- Contributed to writing the Data Strategy section of the Lab 9 Report [#205](https://github.com/bounswe/bounswe2026group3/issues/205)
- Drafted an example acceptance test for the Acceptance Testing section [#206](https://github.com/bounswe/bounswe2026group3/issues/206)

### Ekin Kılıç

- **Requirements Review** — I wrote the requirements review section for the milestone. I went through our original requirements together with the issue list we opened for this phase, decided which ones we will realistically cover for the final delivery (authority role, upvote/flag, trust score and badges, spam moderation, passive reports, suspend/ban), and noted the ones we are scoping down (real push delivery, full indoor routing). 

- **Example Acceptance Test** — I wrote an acceptance test (ET-06) covering the passive report behavior in the routing engine. It checks that a route between two campus points still uses the shortest path even when a passive report sits on that segment, confirming that passive reports are excluded from route calculations as specified in the SRS.

### Arif Evren

- **Example Acceptance Test** — I wrote an acceptance test (ET-04) covering the trust score behavior after a report is verified by the community. It checks that when three registered users upvote an unverified report, the reporter's Trust Score increments by 1 and the report transitions to "Confirmed Obstacle" status, confirming the gamification logic specified in SRS 1.2.5.2. [#206](https://github.com/bounswe/bounswe2026group3/issues/206)

- **Acceptance Testing Strategy** — I wrote the acceptance testing strategy section for the lab. I defined the acceptance criteria, identified the relevant user roles for testing, and derived five end-to-end acceptance test scenarios covering the core user journeys of the platform — including accessible route planning, obstacle reporting and community verification, municipality resolution workflow, guest user access, and admin moderation. Each scenario was traced back to the corresponding SRS requirements. [#202](https://github.com/bounswe/bounswe2026group3/issues/202)

- **Requirements Review** — I participated in the requirements review discussion, collaborating with the team to align on which requirements are in scope for the final delivery.

### Ömer Belemir Delier
- **Data Strategy** — Together with Bora Aydemir, I wrote the data strategy section. I outlined our approach to test data accumulation, discussed the trade-offs around manual versus programmatic data generation, and defined the validation methodologies to ensure test data reflects realistic usage scenarios.
