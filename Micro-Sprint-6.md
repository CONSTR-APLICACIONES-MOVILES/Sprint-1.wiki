Description 
[MS6-Activity description.pdf](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/1c2dd8b54746830be9135068f8a07e6c4fc83dab/micro-sprints/MS6/MS6%20activity%20description.pdf)

# UI/UX Design

## 1. Value Proposition

> **ParchApp helps university students coordinate group activities with less effort and uncertainty by connecting availability comparison, group organization, activity creation, and notifications in one mobile experience.**

The main value of ParchApp is not simply showing a calendar. The application connects the different stages that usually happen across several tools: finding people, comparing schedules, deciding when to meet, creating a plan, notifying participants, and following its status.

Unlike personal calendars, which mainly support individual planning, or messaging applications, where coordination becomes fragmented across conversations, ParchApp provides a structured flow from **availability to action**.

### What makes ParchApp different?

| Alternative | Main strength | Limitation for group coordination |
|---|---|---|
| Messaging applications | Fast communication | Availability, confirmations, changes, and decisions are distributed across messages |
| Personal calendars | Individual schedule management | They are not primarily designed to coordinate several people |
| Polling tools | Support group voting | Users usually need to manually create the alternatives |
| **ParchApp** | **Integrated group coordination** | **Connects people, availability, plans, responses, and follow-up in the same experience** |

A second important differentiator is ParchApp's privacy-aware schedule comparison. Users can understand whether their friends are available without needing to see the details of their private calendar events.

---

# 2. UI/UX Design System

The current prototype follows a **mobile-first approach based on Material Design 3 patterns**.

The interface prioritizes clarity, consistency, fast access to the main coordination functions, and explicit system feedback.

The UX is organized around a simple principle:

> **Move the user from uncertainty to a coordinated plan with the fewest possible steps.**

---

## 2.1 Colour Palette

ParchApp uses blue as its main interaction colour, green for positive or available states, and neutral colours for supporting information.

| Role | Colour | Approx. Hex | Usage |
|---|---|---:|---|
| Primary | Deep Blue | `#003D9B` | Main buttons, navigation states, selected controls |
| Primary Accent | Blue | `#0052CC` | Interactive components and emphasis |
| Availability / Success | Green | `#10B981` | Mutual availability, success states, positive feedback |
| Light Availability | Light Green | `#E8F8F0` | Common free-time blocks |
| Background | Soft Neutral | `#F8F9FF` | Main application surface |
| Cards / Sheets | White | `#FFFFFF` | Forms, cards, panels and modal surfaces |
| Primary Text | Dark Navy | `#0B1C30` | Headings and important text |
| Secondary Text | Grey | Neutral grey | Supporting information |
| Alert / Conflict | Red | Red accent | Notifications, conflicts and attention states |

### Colour rationale

**Blue** establishes the main visual identity and is used consistently for primary actions such as sign-in, comparison, activity creation, and selected navigation states.

**Green** communicates positive states. In the scheduling interface it identifies common availability, while in confirmation screens it communicates successful actions.

**Grey** is deliberately used for other users' unavailable periods. These blocks remain visually secondary because the user only needs to understand that another person is unavailable, not why.

The design avoids depending exclusively on colour. Text, icons, labels, position, and component state are also used to communicate meaning.

---

## 2.2 Typography

The prototype uses **Inter** as the main typeface.

Inter was selected because it is highly readable on mobile interfaces and provides a clean visual hierarchy for both dense scheduling information and simple onboarding screens.

| UI Element | Typography Treatment |
|---|---|
| Main page title | Bold / large |
| Section title | Semibold |
| Activity title | Semibold |
| Body information | Regular |
| Supporting information | Regular / reduced emphasis |
| Buttons | Semibold |
| Status and chips | Medium / Semibold |

The hierarchy is intentionally simple so the interface remains readable even on information-dense screens such as Schedule and Alerts.

---

## 2.3 Icons and Images

ParchApp uses a consistent icon language inspired by **Material Symbols**.

The prototype includes icons for:

| Area | Examples |
|---|---|
| Navigation | Home, Groups, Schedule, Alerts, History |
| Actions | Add, Back, Edit, Search, Settings |
| Scheduling | Calendar, availability, duration |
| Status | Confirmation, alert, notification |
| Account | User profile, logout |

Icons are generally combined with labels when their meaning could otherwise be ambiguous.

### Images

Images are intentionally limited to functional content:

| Image type | Purpose |
|---|---|
| ParchApp logo | Brand recognition |
| User profile picture | Personal identification |
| Group/member avatars | Identify participants |

The product does not rely heavily on decorative imagery because the central experience is based on coordination and schedule visualization.

---

# 2.4 UI Prototype

The prototype represents the core journey from first access to active use of ParchApp.

## UX Flow Overview
