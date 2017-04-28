# UNI-FOOD
# Software Requirements Specification (SRS)
## Project: UNI-FOOD (Campus Food Directory & Live Status Platform)
**Version:** 1.0 (MVP)  
**Author:** SI Hemachandra  
**Date:** December 2026  

---

## 1. Introduction

### 1.1 Purpose
This document specifies the software requirements for **UNI-FOOD**, a mobile-first Progressive Web Application (PWA) designed to help university students quickly find open food shops, home-cooked meal providers, menus, prices, and direct contact details around the campus area—especially during late-night hours.

### 1.2 Problem Statement
Students studying late at night or staying in boarding houses often struggle to know which nearby food shops are currently open, whether they offer delivery, and what meals are available. Calling multiple shops wastes time, while existing campus food directory apps frequently fail due to outdated data and lack of continuous updates from shop owners.

### 1.3 Proposed Solution (v1.0 MVP)
Instead of relying solely on shop owners to manually update their status every day, **UNI-FOOD** uses a resilient 3-tier status mechanism:
1. **Default Auto-Schedule** (configured once by Admin).
2. **Community Verification** (3-Vote Majority Rule using verified university emails).
3. **Manual Override** (for emergencies, holidays, or temporary closures).

---

## 2. Scope

### 2.1 In-Scope (Version 1.0 MVP)
* Mobile-first web application (PWA) accessible via any modern browser.
* Public browsing of nearby shops, menus, price ranges, and opening hours without login.
* Search and quick-filter chips (`Open Now`, food categories, `Delivery`, `Home-cooked`).
* Direct action buttons (`WhatsApp`, `Call`, `Google Maps`).
* University-email-authenticated status voting (`Open` / `Closed`) with a 3-vote consensus rule.
* Admin management directly via the cloud database console.

### 2.2 Out-of-Scope (Planned for Version 2.0)
* Dedicated Shop Owner Login & Self-Service Dashboard.
* Dedicated Web Admin Panel UI.
* In-app online ordering, payment processing, and delivery rider tracking.
* User ratings, reviews, and personalized recommendations.

---

## 3. User Roles & Permissions

| Role | Description | Permissions |
| :--- | :--- | :--- |
| **Student (Guest)** | Any user accessing the platform without signing in. | Browse shops, search/filter, view shop details, use WhatsApp/Call/Map links. |
| **Student (Verified)** | User authenticated via a valid university email (`@eng.ruh.ac.lk`). | All Guest permissions + submit `Open` / `Closed` status verification votes. |
| **Admin** | System owner / developer. | Manage shop records, default schedules, menus, and manual overrides via the database console. |

---

## 4. Functional Requirements (FR)

* **FR-01 (Shop Listing):** The system shall display a list of food shops around the campus area without requiring user login.
* **FR-02 (Auto-Schedule Status):** The system shall automatically calculate whether a shop is `Open` or `Closed` based on its configured `default_open` and `default_close` hours.
* **FR-03 (Search & Filtering):** Users shall be able to search by shop name or food item, and filter using quick chips (`Open Now` enabled by default, `Fried Rice`, `Kottu`, `Delivery`, `Home-cooked`).
* **FR-04 (Shop Details & Direct Actions):** Selecting a shop shall display its opening hours, menu/price range, last verified timestamp, and direct action buttons for WhatsApp (pre-filled message), Phone Call, and Google Maps.
* **FR-05 (Status Verification Voting):** Verified students shall be able to vote whether a shop is currently `Open` or `Closed`.
* **FR-06 (3-Vote Majority Consensus):** A shop's live status shall only update via crowdsourcing when **3 distinct verified university emails** submit the same status within a **30-minute window**.
* **FR-07 (Manual Override):** The Admin shall be able to manually override a shop's status (`OPEN` or `CLOSED`) with an expiration timestamp (`override_until`), after which it automatically reverts to the default schedule.

---

## 5. Non-Functional Requirements (NFR)

* **Performance:** The initial home screen shall load within 2–3 seconds on standard mobile data connections.
* **Usability:** The UI shall be mobile-first, support a late-night-friendly dark mode, and be installable to the home screen as a PWA.
* **Security & Anti-Sabotage:**
  * User authentication shall be handled via OAuth (Google Sign-In); the system shall not store user passwords.
  * Write access for voting shall be restricted to verified university email domains to prevent sabotage from competing shops.
  * Rate limiting shall prevent the same user from voting for the same shop more than once within 30 minutes.
* **Reliability:** Fallback to the default schedule ensures the platform remains usable even when no recent votes or owner updates exist.
* **Cost Efficiency:** The v1.0 architecture shall operate entirely within zero-cost free tiers for database, authentication, and hosting.

---

## 6. System Use Cases

* **UC-01: Finding an Open Shop at Night**
  1. Student opens the web app (`Open Now` filter is active by default).
  2. Student taps a quick filter chip (e.g., `Kottu`).
  3. Student selects an open shop and views its menu and price range.
  4. Student taps `WhatsApp` to confirm availability or `Map` to navigate.
* **UC-02: Reporting a Closed Shop**
  1. Student visits a shop listed as `Open` and discovers it is closed.
  2. Student signs in with their university email and taps `Report Closed`.
  3. Once 2 additional distinct verified students report the same status within 30 minutes, the shop badge automatically updates to `Closed`.
* **UC-03: Emergency / Holiday Override (Admin)**
  1. Admin updates `manual_override = "CLOSED"` and sets `override_until` in the database console.
  2. The app immediately displays the shop as `Closed` until the expiration time passes.

---

## 7. High-Level Technical Constraints & Stack (v1.0)
* **Frontend:** HTML/CSS/JavaScript or React (Mobile-First PWA)
* **Backend / Database / Auth:** Supabase (PostgreSQL) or Firebase (Firestore)
* **Hosting:** Vercel or Netlify (Free Tier)
* **Pilot Target:** 3–5 local shops and 15–20 student testers over a 1-week User Acceptance Testing (UAT) period.