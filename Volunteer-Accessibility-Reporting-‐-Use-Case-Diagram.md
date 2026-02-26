# Volunteer Accessibility Reporting – Use Case Diagram

## Scenario: [Volunteer Accessibility Reporting](https://github.com/bounswe/bounswe2026group3/wiki/Scenerio-2-%E2%80%90-Volunteer-Accessibility-Reporting)

This page presents the **Use Case Diagram** for the *Volunteer Accessibility Reporting* scenario.

---

## 📝 Description

The diagram illustrates the chronological interaction between stakeholders—**Citizens**, **Municipal Users**, and **Administrators**—and the system's reporting and management engine. It follows a time-sensitive flow that begins the moment a user initiates a report, triggering background geospatial checks before allowing data entry.

The main objectives of this diagram are:

* **Defining System Boundaries:** Identifying where automated background services (GPS fetching and proximity querying) take over from user input.
* **Mapping Stakeholder Responsibilities:** Outlining the distinct roles of the **Citizen** (reporting and verifying), the **Municipal User** (authoritative reporting and resolution), and the **Administrator** (moderation and system integrity).
* **Visualizing Trust Logic:** Demonstrating how the system evaluates a user's **Trust Level** to determine if a report requires community verification or qualifies for instant "Auto-Verify" status.

---

## Assumptions

* **Connectivity & Hardware:** The user is equipped with a smartphone featuring active GPS and camera access, and a stable internet connection is available to reach the central database.
* **Geospatial Foundation:** The system already contains an existing repository of route data and active obstacle reports to perform proximity queries.
* **User Identification:** Users are logged into registered accounts so the system can track their **Trust Level** and verified report counts.
* **Role-Based Access:** **Municipal Users** and **Administrators** are pre-authenticated with specialized permissions to access dashboards and moderation tools.
* **Status Integrity:** All new citizen reports are assumed "Unverified" by default unless the user’s trust threshold triggers an override.

---

## 🗺️ Use Case Diagram

<img width="1084" height="622" alt="image" src="https://github.com/user-attachments/assets/95f70908-c1d5-4663-b99c-7a53fcf10e39" />

