

## User Profile
The user is a **municipal accessibility officer** working in the urban infrastructure department of a local government.  
The user is responsible for resolving reported accessibility problems in public spaces and documenting completed improvements in the system.

---

## Goals
The user wants to:
- Review accessibility issues reported by citizens.
- Fix reported problems in public infrastructure.
- Upload official post-repair photos as proof of resolution.
- Publish verified updates so citizens can review and confirm the accuracy of the fix.

---

## Pre-Conditions
- The municipality user is registered and logged into the system.
- Accessibility issues have been reported by citizens and are visible on the map.
- The municipality user has authority to mark issues as resolved.
- Citizens have access to the system to review and rate resolved issues.

---

## Main Flow
1. The municipality user logs into the Neighborhood Accessibility Mapper system.
2. The system displays a map containing accessibility issues reported by citizens.
3. The municipality user selects a reported issue from the map.
4. The system displays issue details, including location, description, and citizen-submitted photos.
5. The municipality schedules and completes the required repair in the real world.
6. After the repair is completed, the municipality user takes an official photo showing the fixed and accessible infrastructure.
7. The municipality user uploads the post-repair photo to the system.
8. The municipality user marks the issue status as **“Resolved – Awaiting Validation.”**
9. The system publishes the updated issue and notifies citizens.
10. Citizens review the municipality-uploaded photo and rate the accuracy of the fix.
11. The system calculates a validation score based on citizen ratings.
12. If the validation score meets the required threshold, the system marks the issue as **“Confirmed Resolved.”**

---

## Criteria
- **1.1.1** Municipality user shall be able to view reported accessibility issues on a map.
- **1.1.2** Municipality user shall be able to upload official post-repair photos.
- **1.2.1** Municipality user shall be able to change issue status to **“Resolved – Awaiting Validation.”**
- **1.3.1** Citizens shall be able to rate the accuracy of municipality-uploaded fixes.
- **1.3.2** System shall calculate and store validation scores based on citizen feedback.
- **1.4.1** System shall confirm resolution only after sufficient user validation.

---

## Mock-up
- Map view showing issue status (**Reported / Awaiting Validation / Confirmed**).
- Issue detail page with before-and-after photos.
- Citizen rating interface (accuracy / confirmation score).
