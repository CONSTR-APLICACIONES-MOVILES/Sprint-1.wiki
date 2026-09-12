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



## UX Flow Overview


The following UX flow represents the **core structure of ParchApp**. It connects the main product components and shows how the user moves from authentication to the central coordination experience and then to the different functional areas of the application.

The prototype was organized around this flow because the value proposition of ParchApp is not delivered by a single screen or feature. Instead, it emerges from the interaction between several connected components: account access, a central dashboard, schedule comparison, groups, alerts, profile management, and activity discovery.


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX%20parchapp.png)


The navigation model can be understood in three main levels:

1. **Authentication and onboarding**
2. **Home dashboard as the central coordination hub**
3. **Connected functional sections accessible from the dashboard and bottom navigation**

Together, these components support the main value proposition of ParchApp: reducing the effort and uncertainty involved in coordinating activities with other people.

---

## 1. Authentication and Onboarding

The first part of the flow corresponds to user access.

ParchApp distinguishes between two types of users:

- **New users**, who create a ParchApp account.
- **Returning users**, who sign in to an existing account.

### New User Flow

The user starts from the Welcome screen and selects:

> **Get started**

This opens the account creation process, where the user can create a ParchApp account using Google or an email-based registration flow.

### Returning User Flow

Returning users select:

> **I already have an account**

The application then provides a simplified sign-in experience, including the possibility of continuing with a previously recognized profile.

### Value Provided

This authentication structure reduces entry friction while maintaining a clear separation between onboarding and daily use.

It also allows ParchApp to associate each user with:

- their profile,
- groups,
- schedule information,
- preferences,
- activity history,
- alerts.

This information is required to provide personalized coordination later in the experience.

---

## 2. Home Dashboard — The Central Coordination Hub

After authentication, the user arrives at the **Home dashboard**.

Home is the central point of the application because it concentrates the information and actions that are most relevant for day-to-day coordination.

From this screen, the user can quickly understand:

- their current availability,
- their next free period,
- their next activity,
- today's plans,
- pending alerts,
- the main actions available.

The dashboard also provides direct access to the most important ParchApp functionality:

> **Compare Availability with Group**

This is intentionally placed as a highly visible action because availability comparison is one of the core mechanisms through which ParchApp creates value.

### Value Provided

The dashboard reduces navigation effort by bringing the most relevant coordination information into a single place.

Instead of requiring the user to search through several screens before understanding what is happening, Home answers three basic questions:

> **What is happening?**  
> **What requires my attention?**  
> **What can I do next?**

This makes Home the bridge between passive information and active coordination.

---

# 3. Main Navigation

The authenticated experience uses a persistent bottom navigation bar.

This provides direct access to the main functional areas of ParchApp.

The navigation is designed so that the user can move between the core coordination tasks without returning through multiple intermediate screens.

The main sections are:

- **Home**
- **Groups**
- **Schedule**
- **Alerts**
- **History**, when available in the current context

Each section contributes differently to the overall value proposition.

---

# 3.1 Home

### Purpose

Home provides a summary of the user's current coordination context.

### Main Elements

- Current availability status
- Next free period
- Next activity
- Today's plans
- Compare Availability action
- Search
- Profile access
- Notifications

### Value Provided

Home reduces the time required to understand the user's current planning situation.

It acts as a coordination dashboard rather than only a navigation screen.

---

# 3.2 Schedule Comparison

### Purpose


This section addresses one of the central problems identified during the project, which is manually comparing multiple schedules requires unnecessary time and repeated communication. Instead of asking each participant "When are you free?" ParchApp calculates the overlap directly. The feature transforms fragmented availability information into a clear coordination decision.

The complete flow is:

**Select participants → Define duration → Compare schedules → Identify common availability → Select a suitable slot → Create the activity → Send invitations → Receive confirmation**


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-schedule.png)



### 1. Participant Selection

The coordination process begins by defining who should be included in the activity. The user can open the friend selector, choose multiple participants, and modify the selection while the comparison is active.

#### Design rationale

Group participation is not always fixed. An organizer may initially plan with several friends and later decide to continue with a smaller group. For this reason, participant selection remains editable instead of being treated as a one-time configuration step. If a participant is removed, ParchApp recalculates availability using only the remaining users.

### 2. Activity Duration

Before searching for mutual availability, the user specifies the amount of time required for the activity. The prototype provides quick duration options such as `30 min` · `45 min` · `1 h` · `2 h` · `Custom`

#### Design rationale

A shared free period is only useful if it is long enough for the intended activity. For example, 30 minutes may be sufficient for a short meeting but not for a two-hour study session. Therefore, ParchApp does not only identify overlapping free time, it identifies overlapping time that satisfies the duration requirement.

The Custom option allows users to choose durations that are not included among the predefined shortcuts. This gives the scheduling engine more flexibility while keeping the main interface simple.


### 4. Schedule Comparison

After selecting participants and duration, ParchApp compares the relevant schedules in a single visualization. The interface distinguishes the information using a simple visual hierarchy:

| Schedule information | Visual representation | Purpose |
|---|---|---|
| User's own activities | Blue | Show the user's calendar with detail |
| Friends' unavailable periods | Grey | Indicate that a participant is unavailable |
| Mutual free periods | Green | Highlight feasible coordination opportunities |

#### Design rationale

The research showed that group coordination often requires users to manually compare calendars, screenshots, and messages. This becomes more difficult as more participants are added. The Schedule module consolidates that information into one visual comparison.


### 5. Privacy-Aware Schedule Visualization

ParchApp intentionally displays different levels of information depending on whose calendar is being viewed. For the current user, blue activity blocks can contain relevant information such as activity or class name, time and additional details. For another participant, the interface only communicates that the person is unavailable.


#### Design rationale

The coordination decision requires knowing whether a participant is available, but it does not require knowing the contents of that person's private calendar. Showing event titles, locations, or descriptions would introduce unnecessary information and privacy concerns without improving the scheduling decision.


### 6. Mutual Free Slots

When all selected participants are available for the required duration, ParchApp highlights the corresponding time range in green.

The green areas are intentionally simple and do not contain unnecessary text. Their position in the calendar already communicates the time and duration of the opportunity.

#### Design rationale

The most important result of the comparison is the answer to **When can everyone meet?** This information should therefore be immediately recognizable.


### 9. Creating an Activity

Once a suitable slot has been selected, the user can directly transform it into an activity. The scheduling flow therefore moves naturally from **Find a time → Select a slot → Create the plan** T

#### Design rationale

Finding availability is only one part of coordination, a group also needs a concrete proposal, therefore ParchApp connects availability analysis with activity creation instead of forcing the user to move to another application.


## Contribution to the Main Product Objective

The Schedule module reduces three main types of coordination effort.

### Search Effort

Users do not need to repeatedly ask each participant when they are available or manually compare several schedules.

### Decision Effort

ParchApp transforms the available information into mutual slots and recommendations, reducing the number of alternatives the organizer needs to evaluate.

### Execution Effort

Once a time is selected, the organizer can immediately create the activity and send invitations without moving to another tool.


---

# 3.3 Groups

### Purpose

The Groups section allows users to manage recurring groups of people.

Examples can include:

- study groups,
- sports groups,
- friendship groups,
- project teams.

### Value Provided

Many activities involve the same participants repeatedly.

Without persistent groups, users would have to select the same people every time they organize a new activity.

Groups therefore reduce repetitive coordination effort and make future planning faster.

---

# 3.4 Alerts and Notifications

### Purpose

The Alerts section centralizes relevant changes and pending actions.

Examples include:

- new invitations,
- activity updates,
- reminders,
- pending responses,
- confirmations.

### Value Provided

One of the problems with coordination through messaging applications is that important decisions become mixed with unrelated conversations.

ParchApp separates coordination-related information into a dedicated space.

This makes it easier for users to understand what requires attention without searching through long conversation threads.

---

# 3.5 Profile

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

# 3.6 Search and Discover

### Purpose

The Search / Discover section allows users to explore activities, sessions, groups, and opportunities.

### Value Provided

Schedule coordination answers:

> **When can we meet?**

Discovery can support the next question:

> **What can we do during that time?**

This extends ParchApp from schedule coordination toward activity planning without changing its main coordination purpose.

---

# 3.7 Availability Status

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

---

# 4. From Availability to Activity

The strongest UX flow in the prototype is the transition from schedule comparison to activity creation.


