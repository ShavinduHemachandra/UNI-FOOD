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