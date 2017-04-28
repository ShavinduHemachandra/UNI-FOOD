# UNI-FOOD
# Software Requirements Specification (SRS)
## Project: UNI-FOOD (Campus Food Directory & Live Status Platform)
**Version:** 1.0 (Baseline)  
**Author:** SI Hemachandra  
**Date:** December 2026  

---

## 1. Introduction

### 1.1 Purpose
This document defines the software requirements for **UNI-FOOD**, a mobile-first Progressive Web Application (PWA) built specifically for **students of the Faculty of Engineering, University of Ruhuna**. Its goal is to help students quickly discover open food shops, home-cooked meal providers, menus, price ranges, and direct contact details around **Hapugala**, especially during late-night study hours.

### 1.2 Problem Statement
Students studying late at night or residing in boarding houses near Hapugala frequently struggle to identify which nearby food shops are currently open, whether they offer delivery, and what meals are available. Calling multiple shops wastes time, while traditional campus directory apps often fail because shop owners stop updating them manually.

### 1.3 Proposed Solution (v1.0 MVP)
To prevent stale data without burdening shop owners with daily manual updates, **UNI-FOOD** uses a resilient **3-tier status priority system**:
1. **Admin Manual Override** (Highest Priority – emergencies, holidays, temporary closures).
2. **Community Verification** (Medium Priority – 3-Vote Majority Rule using verified university emails).
3. **Default Auto-Schedule** (Fallback – configured once by Admin, supporting overnight hours in `Asia/Colombo` time).

---

## 2. Scope

### 2.1 In-Scope (Version 1.0 MVP)
* **Target Audience:** Undergraduate students at the Faculty of Engineering, University of Ruhuna.
* **Initial Geographic Coverage:** Food shops and home-cooked meal providers around **Hapugala**.
* **Platform:** Mobile-first Progressive Web Application (PWA) accessible on Android, iOS, and desktop browsers.
* Public browsing of nearby shops, menus, price ranges, and opening hours without login.
* Search and quick-filter chips (`Open Now` enabled by default, food categories, `Delivery`, `Home-cooked`).
* Direct action buttons (`WhatsApp`, `Call`, `Google Maps`).
* University-email-authenticated status voting (`Open` / `Closed`) with strict consensus and anti-spam rules.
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

## 4. Core Business Logic

### 4.1 Shop Status Priority Order
The system must evaluate a shop's live display status using the following strict hierarchy:

```text
       Is there an active
        Admin Override?
       (not expired yet)
              |
        YES   |   NO
         |         |
   Use Override   Check Recent
      Status      Student Votes
                       |
                3 matching votes
                in last 30 mins?
                   /       \
                 YES        NO
                  |          |
             Use Voted    Use Default
               Status      Schedule
                         (Asia/Colombo)