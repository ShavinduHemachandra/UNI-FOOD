# UNI-FOOD
# Software Requirements Specification (SRS)
## Project: UNI-FOOD (Campus Food Directory & Live Status Platform)
**Version:** 1.0 (Final Baseline)  
**Author:** SI Hemachandra  
**Date:** December 2026  

---

## 1. Introduction

### 1.1 Purpose
This document specifies the software requirements for **UNI-FOOD**, a mobile-first Progressive Web Application (PWA) built specifically for **students of the Faculty of Engineering, University of Ruhuna**. It helps students quickly discover open food shops and available home-cooked meal providers around **Hapugala**, especially during late-night study hours.

### 1.2 Problem Statement
Students studying late at night or residing in boarding houses near Hapugala frequently struggle to identify which nearby food shops are currently open and which home-cooked meal providers have food available today. Traditional directory apps fail due to stale data and lack of consistent manual updates from shop owners, while home-cooked sellers rely on unstructured WhatsApp group messages.

### 1.3 Proposed Solution (Dual-Category v1.0 MVP)
**UNI-FOOD** separates food providers into two distinct categories with tailored logic:
1. **Regular Food Shops:** Managed via a **3-tier status priority system** (Admin Override → Community 3-Vote Consensus → Weekly Default Schedule in `Asia/Colombo` time).
2. **Home-Cooked Providers:** Managed via **Admin-updated daily menu & availability** (`Available Today`, `Sold Out`, `Contact to Confirm`) with direct WhatsApp contact. Student live voting is **intentionally excluded** for home-cooked providers.

---

## 2. Scope

### 2.1 In-Scope (Version 1.0 MVP)
* **Target Audience:** Undergraduate students at the Faculty of Engineering, University of Ruhuna.
* **Geographic Coverage:** Hapugala area.
* **Platform:** Mobile-first Progressive Web Application (PWA) accessible on Android, iOS, and desktop browsers.
* **2-Window Minimal UI:**
  * **Window 1 (Home Screen):** Top category tabs (`Shops` default active | `Home-Cooked`), search bar, quick-filter chips, and provider cards.
  * **Window 2 (Details Screen):** Full menu/price range, hours/availability, direct action buttons (`WhatsApp`, `Call`, `Google Maps`), and status verification (for Regular Shops only).
* Public browsing without login.
* University-email-authenticated status voting (`Open` / `Closed`) strictly for **Regular Food Shops**.
* Admin management directly via the cloud database console.

### 2.2 Out-of-Scope (Planned for Version 2.0)
* Dedicated Shop Owner / Home-Cook Self-Service Login & Dashboard.
* Dedicated Web Admin Panel UI.
* In-app online ordering, payment processing, and delivery rider tracking.
* User ratings, reviews, and personalized recommendations.

---

## 3. User Roles & Permissions

| Role | Description | Permissions |
| :--- | :--- | :--- |
| **Student (Guest)** | Any user accessing the platform without signing in. | Browse Shops & Home-Cooked tabs, search/filter, view details, use WhatsApp/Call/Map links. |
| **Student (Verified)** | User authenticated via a verified Google account (`@eng.ruh.ac.lk`). | All Guest permissions + submit `Open` / `Closed` status verification votes for **Regular Food Shops**. |
| **Admin** | System owner / developer. | Manage shop records, weekly schedules, home-cooked daily menus/availability, and manual overrides via the database console. |

---

## 4. Core Business Logic

### 4.1 Regular Food Shops: Status Priority Order
A shop's live display status must be evaluated using a single **trusted backend function** following this strict hierarchy:

```text
Request Shop Status
        │
        ▼
Active Admin Override? ──(YES)──► Use Admin Status
        │ (NO)
        ▼
Valid Community Status? ──(YES)──► Use Community Status
(within 60-min TTL)
        │ (NO)
        ▼
Calculate Weekly Schedule ──────► Use Schedule Status
(Asia/Colombo, overnight-safe)

Override Expiration Behavior: When an Admin override expires, the system does not jump straight to the default schedule; it evaluates the next priority level (checks for a valid Community Status first, then falls back to the Weekly Schedule).


4.2 Voting, Consensus & Anti-Sabotage Rules (Regular Shops Only)
Rate Limit: A single verified student may submit at most 1 vote per shop per 30 minutes.

Strict Majority Consensus: A shop's community status updates only when:

At least 3 distinct verified students submit the same status (OPEN or CLOSED), AND

That status has strictly more votes than the opposing status (e.g., 3 OPEN vs 2 CLOSED → OPEN wins).

Rolling Window: Votes are counted within a rolling 30-minute window.

No Duplicate Counting: Duplicate votes from the same user account cannot count toward the 3-vote threshold.

Tie / Conflict Handling: If votes are tied (e.g., 3 OPEN vs 3 CLOSED), the system retains the previous confirmed status. If that status has expired, it falls back to the weekly schedule.

Community Status Expiration (TTL): Once confirmed by consensus, a community status remains valid for 60 minutes (community_status_expires_at = confirmed_at + 60 mins). After expiration, the system reverts to the weekly schedule unless a new consensus is reached.


4.3 Weekly Schedule, Split Hours & Timezone
All time calculations must use the Sri Lanka timezone (Asia/Colombo, UTC+05:30).

Each shop supports a weekly schedule allowing:

Multiple opening intervals per day (e.g., 08:00–13:00 and 17:00–22:00).

Closed days (e.g., Tuesday: Closed).

Overnight intervals crossing midnight (e.g., 18:00–02:00 evaluates as OPEN at 01:00).


4.4 Home-Cooked Providers Logic
Home-cooked providers do not use weekly schedules or student status voting.

Each listing displays: Provider name, today's menu items, approximate price range, delivery/pickup area, last_updated timestamp, and availability state (Available Today, Sold Out, or Contact to Confirm).

Updates in v1.0 are Admin-managed via the database console.


5. Functional Requirements (FR)
FR-01 (Dual-Category Browsing): Users can switch between Shops (default) and Home-Cooked tabs without logging in.

FR-02 (Weekly Schedule Engine): Automatically compute OPEN or CLOSED for regular shops using Asia/Colombo timezone, split intervals, and overnight hours.

FR-03 (Search & Filtering): Search by provider name or food item, and filter via quick chips (Open Now ON by default on the Shops tab, Fried Rice, Kottu, Delivery).

FR-04 (Provider Details & Direct Actions): Display full details and direct action buttons for WhatsApp (pre-filled message), Phone Call, and Google Maps.

FR-05 (Shop Status Voting): Allow verified @eng.ruh.ac.lk students to vote Open or Closed on regular shops.

FR-06 (Consensus & TTL Enforcement): Apply the strict 3-vote majority, rolling 30-minute window, conflict handling, and 60-minute TTL rules defined in Section 4.2.

FR-07 (Admin Manual Override): Allow Admin to set manual_override (OPEN or CLOSED) with override_until expiration, falling back through the priority chain upon expiration.

FR-08 (Home-Cooked Daily Listings): Display Admin-managed daily menus, availability tags, and last_updated timestamps for home-cooked providers.


6. Non-Functional Requirements (NFR)
Performance: Largest Contentful Paint (LCP) ≤ 2.5 seconds under a mobile Lighthouse Fast 3G test profile.

Usability: Mobile-first responsive UI with dark mode for late-night viewing. Installable as a PWA (noting that iOS requires manual "Add to Home Screen").

Security & Data Protection:

Google OAuth authentication; no passwords stored.

Server/database-side verification confirming Google authentication success, verified email flag, and exact domain match (eng.ruh.ac.lk).

Database Row-Level Security (RLS) enforces read-only public access, controlled voting for verified users, and Admin-only modification of provider records.

Secret keys (e.g., Supabase service_role key) must never be exposed in the frontend.

Reliability: Fallback to the weekly schedule ensures regular shop listings remain usable without recent votes.

Cost Realism: v1.0 targets free-tier cloud services. Quotas, usage limits, and potential future costs will be evaluated during architecture selection rather than assuming permanent guaranteed zero cost.


7. System Use Cases
UC-01: Finding an Open Shop at Night
Student opens PWA → Shops tab & Open Now filter active by default → taps Kottu → selects shop → taps WhatsApp or Map.

UC-02: Discovering Today's Home-Cooked Meals
Student opens PWA → taps Home-Cooked tab → sees Available Today providers → views menu & price range → taps WhatsApp to order.

UC-03: Reporting a Closed Shop (With Consensus & TTL)
Student signs in with @eng.ruh.ac.lk and votes Closed. When 3 distinct verified students vote Closed (strict majority) within 30 minutes, status changes to Closed for 60 minutes.

UC-04: Edge Case – Tied / Conflicting Votes
3 students vote Open and 3 vote Closed within 30 minutes → system retains the previous confirmed status (or falls back to the weekly schedule if expired).

UC-05: Edge Case – Admin Override Expires
Admin override expires → system checks for a valid Community Status → if none exists, evaluates the Weekly Schedule.


8. Pilot Target & Next Steps
Pilot Target: 3–5 local food shops + home-cooked providers around Hapugala and 15–20 student testers over a 1-week User Acceptance Testing (UAT) period.

Completed: Step [1] SRS Review & Final Baseline.

Next Step: Step [2] Technology Stack Selection (Supabase vs Firebase & React vs Vanilla JS).