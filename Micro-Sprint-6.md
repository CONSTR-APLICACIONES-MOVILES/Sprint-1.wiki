# UI/UX Design Specification

**Product Name:** ParchApp
**Document Version:** 1.0 Unified Baseline   
**Logo:** 

![Icons](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/logo2.png)



**References:** [MS6 Activity Description PDF](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/1c2dd8b54746830be9135068f8a07e6c4fc83dab/micro-sprints/MS6/MS6%20activity%20description.pdf)

---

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

A second important differentiator is ParchApp's **privacy-aware schedule comparison**: users can understand whether their friends are available without needing to see the details of their private calendar events.

> **Design operating principle: Move the user from uncertainty to a coordinated plan with the fewest possible steps.**

---

## 2. Executive Summary & Problem Space

### 2.1 Problem Statement

University students navigate irregular, fractured schedules composed of lectures, labs, study pods, shift work, and spontaneous campus social gatherings ("parches"). Existing coordination mechanisms suffer from two major failure modes:

1. **Enterprise Calendar Tools (Google Calendar, Microsoft Outlook):** Rigid and professionalized. Sharing calendars compromises privacy by revealing exact personal appointment titles, or requires awkward permission management.
2. **Social Messaging Platforms (WhatsApp, Discord, Instagram):** Fast communication but lacking availability consensus algorithms. Organizing even a 3-person study session requires endless message volleys, manual timezone/hour checks, and high drop-off rates before a time is locked.

### 2.2 The ParchApp Solution

**ParchApp** is a privacy-first, social scheduling mobile app designed specifically for student life. It integrates university and personal calendars, automatically masks private event titles while computing mutual free slots, offers duration-based gap matching between classes, and provides real-time RSVP coordination with transparent attendance tracking.

---

## 3. Target Persona & User Journeys

### 3.1 Primary Persona: Alex Valenzuela

- **Demographics:** 21 years old, 6th-semester Systems Engineering student.
- **Campus Context:** Enrolled in heavy STEM coursework (Linear Algebra, Multivariable Calculus), active across 5 campus groups (Engineering 2026, Roomies Main St, Soccer Club).
- **Key Needs:**
  - Fast identification of common gaps between classes without manually polling friends.
  - Assurance that personal doctor visits, family events, and private appointments stay confidential.
  - A clear checklist for study session materials and venue logistics (e.g. room location, power outlets, Wi-Fi).

### 3.2 Core User Stories

- **US-01 (Authentication & Onboarding):** As a student, I want to authenticate via Google OAuth or my institutional email (`@university.edu`) so that I can immediately connect with verified classmates.
- **US-02 (Privacy-Preserved Free Slot Discovery):** As a student, I want to select 1 to 5 classmates and view an aggregated timeline where friends' commitments appear only as anonymized `Busy` blocks, highlighting mutual openings as emerald `Common Free` slots.
- **US-03 (Smart Duration Filtering):** As a group organizer, I want to filter schedule gaps by meeting length (30m, 45m, 1h, 1.5h, 2h, and a scrollable custom picker) so that I only see mutual slots that accommodate our exact study or lunch goals.
- **US-04 (Activity Lifecycle & RSVP Tracking):** As an organizer, I want to propose an event (e.g. "Linear Algebra & Calculus Prep"), tag campus logistics (Library Room 3B, 4 power plugs, Eduroam), assign study topic checklists, and track live attendee confirmations (`Confirmed`, `Pending`, `Can't attend`).
- **US-05 (Group Community Hubs):** As a member of persistent student circles (e.g. "Friday Plans" or "Engineering 2026"), I want a dedicated group overview with featured upcoming plans, member major badges, split confirmation ratios, and historical activity archives.
- **US-06 (Campus Discovery):** As an active student, I want to search and filter campus study groups, workshops, sports, and hangouts with instant category pills and search filtering.

---

## 4. UI/UX Design System

The prototype follows a **mobile-first approach based on Material Design 3 patterns**. The interface prioritizes clarity, consistency, fast access to the main coordination functions, and explicit system feedback.

### 4.1 Colour Palette

ParchApp uses blue as its main interaction colour, green for positive or available states, and neutral colours for supporting information.

| Token | Role | Colour | Approx. Hex | Usage | Swatch |
|---|---|---|---|---|---|
| Primary | Academic Blue | Blue | `#0047BA` | Main buttons, CTAs, selected navigation states, comparison, activity creation | ![0047BA](https://placehold.co/60x24/0047BA/0047BA.png) |
| Primary Deep | Deep Blue | Deep Blue | `#003D9B` | Main interaction colour, emphasized states | ![003D9B](https://placehold.co/60x24/003D9B/003D9B.png) |
| Primary Accent | Blue | Blue | `#0052CC` | Interactive components and emphasis | ![0052CC](https://placehold.co/60x24/0052CC/0052CC.png) |
| Success / Available | Emerald | Green | `#10B981` | Mutual availability, confirmed attendance, success states | ![10B981](https://placehold.co/60x24/10B981/10B981.png) |
| Light Availability | Light Green | Light Green | `#E8F8F0` | Common free-time blocks | ![E8F8F0](https://placehold.co/60x24/E8F8F0/E8F8F0.png) |
| Warning / Awaiting | Amber | Amber | `#F59E0B` | Pending responses, upcoming deadlines | ![F59E0B](https://placehold.co/60x24/F59E0B/F59E0B.png) |
| Destructive / Busy | Crimson | Red | `#EF4444` | Busy slots, conflict alerts, cancel actions | ![EF4444](https://placehold.co/60x24/EF4444/EF4444.png) |
| Neutral Busy | Slate | Grey | `#64748B` | Anonymized unavailable periods | ![64748B](https://placehold.co/60x24/64748B/64748B.png) |
| Background | Soft Neutral | Soft Neutral | `#F8F9FF` | Main application surface | ![F8F9FF](https://placehold.co/60x24/F8F9FF/F8F9FF.png) |
| Cards / Sheets | White | White | `#FFFFFF` | Forms, cards, panels and modal surfaces | ![FFFFFF](https://placehold.co/60x24/FFFFFF/FFFFFF.png) |
| Primary Text | Dark Navy | Dark Navy | `#0B1C30` | Headings and important text | ![0B1C30](https://placehold.co/60x24/0B1C30/0B1C30.png) |
| Secondary Text | Grey | Neutral grey | Neutral grey | Supporting information | ![9CA3AF](https://placehold.co/60x24/9CA3AF/9CA3AF.png) |


**Explicit restriction:** High-intensity yellow backgrounds and accents are strictly prohibited across all surfaces to maintain visual elegance and compliance with accessibility contrast standards.

#### Colour rationale

**Blue** establishes the main visual identity and is used consistently for primary actions such as sign-in, comparison, activity creation, and selected navigation states.

**Green** communicates positive states. In the scheduling interface it identifies common availability, while in confirmation screens it communicates successful actions.

**Grey / Slate** is deliberately used for other users' unavailable periods. These blocks remain visually secondary because the user only needs to understand that another person is unavailable, not why.

**Amber** signals pending or awaiting states, and **Crimson** communicates conflicts, busy slots, and cancellation actions.

The design avoids depending exclusively on colour. Text, icons, labels, position, and component state are also used to communicate meaning.

### 4.2 Typography (Fonts)

The prototype uses **Inter** as the main typeface (system font stack: `Inter`, `Roboto`, `SF Pro`, `-apple-system`, `sans-serif`).

Inter was selected because it is highly readable on mobile interfaces and provides a clean visual hierarchy for both dense scheduling information and simple onboarding screens.

<p align="center">
  <img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS6/tipograficas.png" width="550">
</p>

The hierarchy is intentionally simple so the interface remains readable even on information-dense screens such as Schedule and Alerts.

### 4.3 Icons and Images

![Icons](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/icons.png)

ParchApp uses a consistent icon language inspired by **Material Symbols**, rendered as **native inline SVG vectors only** (2px uniform stroke, rounded stroke-caps). No external raster dependencies for operational UI icons.

| Area | Examples |
|---|---|
| Navigation | Home, Groups, Schedule |
| Actions | Add, Back, Edit, Search, Settings |
| Scheduling | Calendar, availability, duration |
| Status | Confirmation, alert, notification |
| Account | User profile, logout |

Icons are generally combined with labels when their meaning could otherwise be ambiguous.

**Brand emblem:** ParchApp 3-layer overlapping rounded calendar mark with high-contrast typography.

**Images** are intentionally limited to functional content:

| Image type | Purpose |
|---|---|
| ParchApp logo | Brand recognition |
| User profile picture | Personal identification |
| Group/member avatars | Identify participants |

The product does not rely heavily on decorative imagery because the central experience is based on coordination and schedule visualization.

### 4.4 Layout, Overflow, and Touch Target Standards

- **Viewport Standard:** Mobile first (390px viewport width).
- **Scroll Hierarchy:** Full unconstrained vertical scrolling (`overflow-y: auto`, `min-h-screen`) paired with extensive bottom clearance padding (`pb-28` to `pb-36`) to ensure persistent navigation bars and floating buttons never occlude interactive content.
- **Touch Targets:** Minimum 44x44px bounding boxes for all interactive buttons, chips, and toggles with tactile feedback (`active:scale-95`).
- **Localization Standard:** Natural English UI terminology across all production screens.

---

## 5. UI Prototype & UX Flow Overview



The following UX flow represents the *core structure of ParchApp*. It connects the main product components and shows how the user moves from authentication to the central coordination experience and then to the different functional areas of the application.

The prototype was organized around this flow because the value proposition of ParchApp is not delivered by a single screen or feature. Instead, it emerges from the interaction between several connected components: account access, a central dashboard, schedule comparison, groups, alerts, profile management, and activity discovery.


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX%20parchapp.png)


The navigation model can be understood in three main levels:

1. *Authentication and onboarding*
2. *Home dashboard as the central coordination hub*
3. *Connected functional sections accessible from the dashboard and bottom navigation*

Together, these components support the main value proposition of ParchApp: reducing the effort and uncertainty involved in coordinating activities with other people.

---

## 5.1 Authentication


The authentication flow is the entry point to ParchApp and was designed to minimize the effort required to access the application while clearly separating the needs of new users and returning users.

The flow begins with a simple decision:

*New user -> Create account*  
*Registered user -> Sign in*

![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-auth.png)


###  Welcome Screen


The Welcome screen is the first interaction with ParchApp. Instead of presenting a login form immediately, the interface first communicates the product's main value proposition:

> *Find the time you share.*

The supporting message briefly explains the purpose of the application:

> *Find when everyone is free, make the plan, and spend less time coordinating.*

The screen then presents two clear actions:


### New User: Account Creation

Selecting *Get started* opens the account creation flow.

ParchApp provides two ways to register:

- *Continue with Google*
- *Create an account using email*

The Google option is presented first, while the email form remains available as an alternative.

The objective is to reduce the amount of information the user needs to enter before accessing the application. Using an existing Google account allows users to reuse an identity they already manage instead of creating and remembering another set of credentials.


### Returning User: Sign In

Selecting *I already have an account* opens the returning-user authentication flow. If ParchApp recognizes a previously used profile, the users can enter the application as quickly as possible. For this reason, the recognized profile is presented before the complete login form. Instead of requiring the user to enter the same credentials on every visit, ParchApp provides a direct continuation path. This reduces repeated interaction and makes the authentication experience more efficient.


---

## 5.2 Home Dashboard: The Central Coordination Hub

<img width="362" height="767" alt="image" src="https://github.com/user-attachments/assets/9af52cf8-fda4-4b1b-8f3d-a604f25cd8ec" />

After authentication, the user arrives at the *Home dashboard*.

Home is the central point of the application because it concentrates the information and actions that are most relevant for day-to-day coordination.

From this screen, the user can quickly understand:

- their current availability,
- their next free period,
- their next activity,
- today's plans,
- pending alerts,
- the main actions available.

### Header and Greeting

A personalized greeting opens the screen and summarizes the day:

> *Hello, Alex!*
> *You have 2 active plans today*

At the top right, three controls give access to *Search*, *Notifications* (with a red badge for pending actions), and the *Profile avatar*. A status pill indicates current availability:

> *FREE*

### Invite Friends to Sync

An invitation card lets classmates connect by copying a private synchronization link in one action:

> *Share your link so classmates can connect and sync calendars in seconds*
> `parchapp.me/u/alex-...`

A prominent *Copy Link* button makes sharing essentially a single step.

### Quick Status

The most prominent element of the page is the *Quick Status* card. It shows the current availability state, synchronized live with the user's calendar, and summarizes the day in two panels:

- *FREE UNTIL*: **4:00 PM**
- *NEXT ACTIVITY*: **Library Study**

Both values can be edited directly from the card.

At the bottom of the card is the most important action of the dashboard:

> *Compare Availability with Group*

This is intentionally placed as a highly visible action because availability comparison is one of the core mechanisms through which ParchApp creates value.

### Today's Plans

*Today's Plans* lists the day's commitments with their status at a glance. Each plan card shows whether it is **Confirmed** or **Voting pending**, its time and location, participant readiness, and a *Details* action. Pending invitations can be answered directly from the card (*Going / Maybe*), and a *View calendar* link opens the full schedule.

### Your Active Groups

A carousel of compact group cards shows the user's most relevant circles with member counts, recent activity, and a single shortcut per group (*Open chat* or *View status*). A *View all* link opens the complete list.

### Plus New Activity

A floating action button keeps the creation of new activities always accessible while scrolling.

### Value Provided

The dashboard reduces navigation effort by bringing the most relevant coordination information into a single place.

Instead of requiring the user to search through several screens before understanding what is happening, Home answers three basic questions:

> *What is happening?*  
> *What requires my attention?*  
> *What can I do next?*

This makes Home the bridge between passive information and active coordination.

---

# 5.3 Schedule Comparison



This section addresses one of the central problems identified during the project, which is manually comparing multiple schedules requires unnecessary time and repeated communication. Instead of asking each participant "When are you free?" ParchApp calculates the overlap directly. The feature transforms fragmented availability information into a clear coordination decision.

The complete flow is:

*Select participants -> Define duration -> Compare schedules -> Identify common availability ->> Select a suitable slot -> Create the activity -> Send invitations -> Receive confirmation*


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-schedule.png)


### Participant Selection

The coordination process begins by defining *who should participate in the activity. Instead of permanently displaying the complete friend list on the Schedule screen, ParchApp uses an **Add Friends control that opens a selectable list*. Users can select multiple friends, review the current selection, and remove participants at any moment while the comparison is active.

The friend list is presented through a contextual selector because displaying every contact permanently would consume valuable screen space and distract from the schedule, which is the main focus of this view.

This interaction applies the principle of *progressive disclosure*, the full list of friends is only displayed when the user needs to modify the group. Once selected, participants remain visible as compact chips. This allows the user to immediately understand who is currently included in the comparison without keeping the complete friend list open.


### Activity Duration

Before searching for mutual availability, the organizer specifies *how much time the activity requires*.

The interface provides quick duration options such as:

30 min · 45 min · 1 h · 2 h · Custom

The most frequent options are immediately available, while *Custom* opens an additional selector containing more specific durations.

A shared free period is only useful when it is long enough for the intended activity. A 30-minute overlap may work for a short coffee meeting but not for a two-hour study session. For this reason, duration is treated as an input to the availability calculation rather than something the user defines after selecting a slot. The predefined duration buttons support recognition rather than recall, instead of asking users to manually enter a time every time, common alternatives can be selected with one tap. At the same time, displaying every possible duration on the main screen would create unnecessary visual complexity. The Custom selector therefore uses progressive disclosure, less common options remain available without overloading the primary interface.


### Schedule Comparison

After selecting the participants and required duration, ParchApp combines the relevant schedules into a *ingle visual comparison.

The interface uses a deliberately simple visual hierarchy:

| Schedule information | Visual representation | Purpose |
|---|---|---|
| User's own activities | Blue | Display the user's calendar with detail |
| Friends' unavailable periods | Grey | Indicate that a participant is unavailable |
| Mutual free periods | Green | Highlight feasible coordination opportunities |

ParchApp also displays different levels of information depending on whose calendar is represented. The user's own activities can contain details such as the activity name, time, and location. Friends' unavailable periods, however, are intentionally simplified and only identify the participant.

The purpose of the screen is not to reproduce several complete calendars side by side. Its purpose is to help the organizer answer one question quickly:

> *When can everyone meet?*

Displaying full information from every participant would increase cognitive load and make the calendar harder to scan. ParchApp therefore reduces other users' schedules to the information required for coordination, which are whether they are available or unavailable. The use of three clearly differentiated visual states also allows the organizer to understand the schedule without reading every block individually.


This design provides:

- *Lower cognitive load*, because several schedules are consolidated into one view.
- *Fast visual scanning*, through consistent color roles.
- *Greater privacy*, by limiting unnecessary calendar information.
- *Immediate identification of feasible options*, through the green availability areas.


### Creating an Activity

Once a suitable common slot has been identified, the organizer can immediately transform it into an activity. The interaction follows a continuous flow: *Find a time -> Select a slot > Create the plan*

Users can start activity creation either from the Schedule action or directly from one of the available recommended slots. When the activity creation interface opens, information already established during the comparison such as participants, date, and selected time slot can be reused instead of being entered again.

#### Design rationale

Finding availability solves only the first part of the coordination problem. The group still needs a concrete proposal. If ParchApp stopped after identifying a common free period, the organizer would still need to move to another tool, recreate the plan, and communicate it manually to the participants. For this reason, activity creation is placed directly after schedule comparison. This reduces the distance between discovering an opportunity and acting on it. The creation interface is also presented contextually so the user does not lose the schedule that produced the recommendation. Information already known by the system is preserved whenever possible. This follows an important UX principle,  *Do not ask users to repeat information that the system already knows.*

---

# 5.4 Groups


The **Groups module** was designed to support recurring coordination between people who frequently organize activities together. Instead of treating every activity as an isolated event, ParchApp keeps each group as a persistent coordination space where users can see:

- Group members
- Upcoming activities
- Current activity status
- Confirmation progress
- Pending responses
- Recent and completed activities


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-groups.png)


### Group Overview

Each group is displayed as a card with key information such as the group name, members, next activity, and calendar synchronization status. The card format helps users quickly distinguish between different social circles and understand what is happening next without opening every group. This reduces repeated setup because users do not need to select the same participants every time they organize a new activity.

Users can create a group and invite participants through a link, QR code, or email. Different invitation methods provide flexibility depending on the context and reduce the effort required to add participants. Keeping invitations inside the creation flow also avoids unnecessary navigation.

Upcoming activities are prioritized at the top because they require more attention, while completed and previous activities remain available as history. This creates a clear information hierarchy, current and future coordination first, past activities second.

Additionally, users can quickly identify the status of each group through visual indicators such as activity levels, upcoming events, participant confirmations, pending responses, and calendar synchronization. This provides an at-a-glance understanding of which groups need attention and helps users prioritize their actions without having to open each group individually.

---

# 5.5 Alerts

The **Alerts module** was designed as a centralized coordination inbox where users can quickly understand what requires attention and take action without navigating through multiple screens. Instead of treating every notification with the same importance, ParchApp organizes alerts according to priority, type, and urgency.

![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-alerts.png)



All coordination-related updates are grouped in a single Alerts section.

This includes information such as:

- Activity reminders
- Invitations
- Schedule opportunities
- Pending actions
- Changes related to existing plans

When coordination happens through messaging applications, important information can become mixed with unrelated conversations. ParchApp separates these updates into a dedicated space so users do not need to search through previous messages to understand what requires attention.

Alert cards use different visual treatments depending on their purpose and urgency.

For example:

| Alert type | Visual treatment | Meaning |
|---|---|---|
| Urgent reminder | Red | Immediate attention required |
| Schedule opportunity | Green | Positive coordination opportunity |
| Invitation / general update | Blue / neutral | Informational or actionable update |


The color hierarchy helps users distinguish the nature of an alert before reading its complete content. However, color is not used alone. Each card also includes labels, titles, timestamps, and actions. This improves recognition while reducing the cognitive effort required to scan the screen.

---

# 5.6 Profile
<img width="362" height="771" alt="image" src="https://github.com/user-attachments/assets/0b8e4c15-42d3-4761-a093-40e2497c2af4" />

### Purpose

The Profile section centralizes the user's personal information and scheduling preferences.

The user can manage:

- academic profile information,
- availability,
- schedule settings,
- privacy rules,
- calendar synchronization,
- groups,
- application preferences.

### Value Provided

Profile settings allow ParchApp to personalize the coordination experience while giving users control over how their information is used.

This is particularly important for schedule privacy.

ParchApp does not need to expose the complete details of another person's calendar in order to coordinate availability.

---

# 5.7 Search and Discover
<img width="367" height="755" alt="image" src="https://github.com/user-attachments/assets/d39091d9-f059-464c-9c14-5bfd41613275" />

### Purpose

The Search / Discover section allows users to explore activities, sessions, groups, and opportunities.

### Value Provided

Schedule coordination answers:

> *When can we meet?*

Discovery can support the next question:

> *What can we do during that time?*

This extends ParchApp from schedule coordination toward activity planning without changing its main coordination purpose.

---

# 5.8 Availability Status
<img width="357" height="762" alt="image" src="https://github.com/user-attachments/assets/0fc44535-7182-4f4a-a22a-60fd4e7e651c" />

### Purpose

Users can communicate their current availability through contextual states such as:

- Available now
- In class
- Deep focus
- Busy / Personal
- Commute / Transit

### Value Provided

A calendar does not always represent a person's real willingness to participate at a specific moment.

Availability status adds lightweight contextual information that can complement calendar-based availability.

This allows the application to represent a more realistic coordination context.



## 6. Navigation Patterns

### 6.1 Persistent Bottom Navigation Bar

In accordance with streamlined mobile ergonomics, ParchApp employs an uncluttered **3-destination bottom navigation bar** utilizing native SVG vector geometry (0 raster icons). Alerts are centralized through the persistent notification bell, and History is provided as a per-group activity archive.

```
┌────────────────────────────────────────────────────────┐
│                      ParchApp                          │
│                                                        │
│                    [Active View]                       │
│                                                        │
├────────────────────────────────────────────────────────┤
│     [  Home]        [    Groups]       [    Schedule]  │
└────────────────────────────────────────────────────────┘
```
![Icons](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/icons.png)

1. **Home:** Central cockpit. Features the student status indicator ("Available now"), friend calendar sync card, today's active plans stack with countdowns, active groups carousel, and the "+ New Activity" primary FAB.
2. **Groups:** Directory of enrolled academic study pods and social circles, with active counts, member tags, and direct chat/schedule shortcuts.
3. **Schedule:** Interactive multi-friend timeline comparator, duration filter chips, privacy-masked schedule overlays, and modular common free slot detection.

### 6.2 Persistent Top App Bar Utilities
<img width="1000" height="150" alt="image" src="https://github.com/user-attachments/assets/d4ec8aed-8b4d-4b4b-ac65-138f1cc55fec" />

- **Brand Emblem & Wordmark:** Official ParchApp 3-layer overlapping rounded calendar mark with high-contrast typography.
- **Search Icon Button:** Quick trigger for global activity and peer discovery.
- **Notification Bell:** Real-time badge indicator for invite requests, status updates, and group RSVP alerts.
- **User Profile Avatar:** Instant access to university credential settings, schedule privacy rules, and availability status selectors.

### 6.3 Navigation Structure

```
New user ──► Create account (Google OAuth | email)
Registered user ──► Sign in (recognized profile fast-path)
        └──► Home Dashboard ──► Groups | Schedule | Alerts | Profile | Search
```

---

## 7. Key Screen Registry & Functional Specifications

| Screen ID | Screen Title | Device | Key Functional Requirements & Layout Behavior |
|---|---|---|---|
| **SCR-01** | **Welcome & Onboarding** | Mobile (390px) | ParchApp brand emblem, value message ("Find the time you share."), "Continue with Google" account chip selector, email registration fallback, "I already have an account" sign-in path, single-tap entry. |
| **SCR-02** | **Create Account & Registration** | Mobile (390px) | Full Name, University Email (`@*.edu`), Password, Confirm Password, primary full-width "Continue" CTA (`#0047BA`), inline link to Sign In. Unconstrained vertical scroll (`overflow-y: auto`). |
| **SCR-03** | **Sign In / Returning User** | Mobile (390px) | Credential input, show/hide password toggle, validation errors inline, direct toggle to registration. |
| **SCR-04** | **Home Dashboard** | Mobile (390px) | User greeting, Quick Status widget ("Available now", "In Library", "In Class"), "Invite Friends to Sync" card (`parchapp.me/u/...`), Today's Plans stack with confirmation progress, Active Groups carousel, "+ New Activity" FAB, sticky 3-destination bottom bar. |
| **SCR-05** | **Schedule & Multi-Friend Comparator** | Mobile (390px) | Friend selector pills (`Me`, `Sarah`, `Marcus`), Duration filter row (30m, 45m, 1h, 1.5h, 2h, Custom), scrollable Custom Duration bottom sheet, privacy-masked timeline (friends' events as anonymized `Busy`), emerald green `Common Free` blocks, sticky summary drawer ("4 common slots found"). |
| **SCR-06** | **Study Session Details** | Mobile (390px) | Subject tag, exam date indicator, campus location card (Central Library 3rd Floor Room 3B), route walking estimator (3 min walk), Eduroam Wi-Fi status, 4 power plugs, interactive study topics checklist (`PENDING` ⇄ `COMPLETED ✓`), live participant roster with attendance statuses (`Confirmed`, `Pending`, `Can't attend`), "Modify Session" & "Cancel Session" action footer. |
| **SCR-07** | **Group Details ("Friday Plans")** | Desktop/Tablet & Mobile | Featured upcoming plan card with 66% dual-color progress bar, member directory with semester/major tags, historical activity archive ("Afternoon Coffee & Study", "Blitz Soccer Tournament"), "+ Create Activity" bottom trigger. |
| **SCR-08** | **Activity Created & Confirmed** | Mobile (390px) | Celebratory confirmation state, calendar sync acknowledgement, invite dispatch feedback, "View in Schedule" primary CTA, "Back to Home" secondary shortcut. |
| **SCR-09** | **Search & Discover** | Mobile (390px) | Interactive category pills (`All`, `Study Groups`, `Workshops`, `Sports & Recreation`, `Campus Hangouts`), live instant search input, event cards with direct `Join Session`, `RSVP`, and peer `Connect` triggers. |
| **SCR-10** | **Availability Status Modal** | Mobile / Bottom Sheet | Status options: "Available now" (emerald), "In class / Lab" (amber), "In library / Silent" (purple), "Busy / Do not disturb" (rose), "Commuting" (blue). Duration expiration presets (1h, until 6 PM, until tomorrow). |

---



## 8. Engineering Roadmap & Key Performance Indicators (KPIs)

### 8.1 Quantitative Success Metrics

1. **Time-to-Plan:** Reduction of group coordination time from >15 minutes (chat group consensus) to under 90 seconds.
2. **RSVP Velocity:** Greater than 85% RSVP confirmation rate within 4 hours of activity creation.
3. **Calendar Integration Retention:** >75% of active users maintaining connected two-way calendar sync after 30 days.

### 8.2 Phased Roadmap

- **Phase 1 (Active Milestone):** High-fidelity interactive UI screens, design token stabilization, 3-destination navigation harmonization, and mobile scroll verification.
- **Phase 2 (Integration & Calendar Sync):** Google Calendar and Microsoft 365 OAuth integrations with client-side privacy hashing for schedule blocks.
- **Phase 3 (Smart Notification Service):** Webhook-driven push notifications for upcoming plan confirmations, conflict alerts, and friend status updates.
- **Phase 4 (Campus Indoor Logistics):** Integration of campus building floor plans and indoor walking estimations to library study rooms.


