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

## 1. Authentication


The authentication flow is the entry point to ParchApp and was designed to minimize the effort required to access the application while clearly separating the needs of new users and returning users.

The flow begins with a simple decision:

**New user → Create account**  
**Registered user → Sign in**

![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-auth.png)

---

### 1. Welcome Screen

The Welcome screen is the first interaction with ParchApp. Instead of presenting a login form immediately, the interface first communicates the product's main value proposition:

> **Find the time you share.**

The supporting message briefly explains the purpose of the application:

> **Find when everyone is free, make the plan, and spend less time coordinating.**

The screen then presents two clear actions:


### 2. New User: Account Creation

Selecting **Get started** opens the account creation flow.

ParchApp provides two ways to register:

- **Continue with Google**
- **Create an account using email**

The Google option is presented first, while the email form remains available as an alternative.

#### Design rationale

The objective is to reduce the amount of information the user needs to enter before accessing the application. Using an existing Google account allows users to reuse an identity they already manage instead of creating and remembering another set of credentials.


### 4. Returning User: Sign In

Selecting **I already have an account** opens the returning-user authentication flow. If ParchApp recognizes a previously used profile, the users can enter the application as quickly as possible. For this reason, the recognized profile is presented before the complete login form. Instead of requiring the user to enter the same credentials on every visit, ParchApp provides a direct continuation path. This reduces repeated interaction and makes the authentication experience more efficient.


---

## 2. Home Dashboard: The Central Coordination Hub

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

**Select participants -> Define duration -> Compare schedules -> Identify common availability -> Select a suitable slot -> Create the activity -> Send invitations -> Receive confirmation**


![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-schedule.png)


### 1. Participant Selection

The coordination process begins by defining **who should participate in the activity**. Instead of permanently displaying the complete friend list on the Schedule screen, ParchApp uses an **Add Friends control that opens a selectable list**. Users can select multiple friends, review the current selection, and remove participants at any moment while the comparison is active.

#### Design rationale

The friend list is presented through a contextual selector because displaying every contact permanently would consume valuable screen space and distract from the schedule, which is the main focus of this view.

This interaction applies the principle of **progressive disclosure**, the full list of friends is only displayed when the user needs to modify the group. Once selected, participants remain visible as compact chips. This allows the user to immediately understand who is currently included in the comparison without keeping the complete friend list open.


### 2. Activity Duration

Before searching for mutual availability, the organizer specifies **how much time the activity requires**.

The interface provides quick duration options such as:

`30 min` · `45 min` · `1 h` · `2 h` · `Custom`

The most frequent options are immediately available, while **Custom** opens an additional selector containing more specific durations.

#### Design rationale

A shared free period is only useful when it is long enough for the intended activity. A 30-minute overlap may work for a short coffee meeting but not for a two-hour study session. For this reason, duration is treated as an input to the availability calculation rather than something the user defines after selecting a slot. The predefined duration buttons support recognition rather than recall, instead of asking users to manually enter a time every time, common alternatives can be selected with one tap. At the same time, displaying every possible duration on the main screen would create unnecessary visual complexity. The Custom selector therefore uses progressive disclosure, less common options remain available without overloading the primary interface.


### 3. Schedule Comparison

After selecting the participants and required duration, ParchApp combines the relevant schedules into a *ingle visual comparison.

The interface uses a deliberately simple visual hierarchy:

| Schedule information | Visual representation | Purpose |
|---|---|---|
| User's own activities | Blue | Display the user's calendar with detail |
| Friends' unavailable periods | Grey | Indicate that a participant is unavailable |
| Mutual free periods | Green | Highlight feasible coordination opportunities |

ParchApp also displays different levels of information depending on whose calendar is represented. The user's own activities can contain details such as the activity name, time, and location. Friends' unavailable periods, however, are intentionally simplified and only identify the participant.

#### Design rationale

The purpose of the screen is not to reproduce several complete calendars side by side. Its purpose is to help the organizer answer one question quickly:

> **When can everyone meet?**

Displaying full information from every participant would increase cognitive load and make the calendar harder to scan. ParchApp therefore reduces other users' schedules to the information required for coordination, which are whether they are available or unavailable. The use of three clearly differentiated visual states also allows the organizer to understand the schedule without reading every block individually.


This design provides:

- **Lower cognitive load**, because several schedules are consolidated into one view.
- **Fast visual scanning**, through consistent color roles.
- **Greater privacy**, by limiting unnecessary calendar information.
- **Immediate identification of feasible options**, through the green availability areas.


### 4. Creating an Activity

Once a suitable common slot has been identified, the organizer can immediately transform it into an activity. The interaction follows a continuous flow: **Find a time -> Select a slot -> Create the plan**

Users can start activity creation either from the Schedule action or directly from one of the available recommended slots. When the activity creation interface opens, information already established during the comparison such as participants, date, and selected time slot can be reused instead of being entered again.

#### Design rationale

Finding availability solves only the first part of the coordination problem. The group still needs a concrete proposal. If ParchApp stopped after identifying a common free period, the organizer would still need to move to another tool, recreate the plan, and communicate it manually to the participants. For this reason, activity creation is placed directly after schedule comparison. This reduces the distance between discovering an opportunity and acting on it. The creation interface is also presented contextually so the user does not lose the schedule that produced the recommendation. Information already known by the system is preserved whenever possible. This follows an important UX principle:

> **Do not ask users to repeat information that the system already knows.**

After reviewing the activity, the organizer can use **Confirm & Send** to create the plan and notify the selected participants.

---

# 3.3 Groups


The Groups module was designed to support recurring coordination between people who frequently organize activities together. Instead of treating every activity as an isolated event, ParchApp allows users to maintain persistent groups where members, upcoming plans, participation status, and previous activities remain connected. 

![ParchApp UX Flow](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS6/UX-groups.png)

### 1. Group Overview

The main Groups screen displays the different groups to which the user belongs.

#### Design rationale

Users may coordinate with different social circles for different purposes, such as study groups, sports teams, or friendship groups. Displaying each group as a separate card creates a clear visual separation between these coordination contexts. The card intentionally summarizes only the most important information. Users can understand the current state of a group without opening it first.


### 2. Creating a Group

The create group action is deliberately prominent at the top of the Groups section. The creation flow allows the user to define the group and invite participants through different mechanisms, including:

- Group name
- Activity date and time
- Shareable group link
- QR code
- Email invitations

#### Design rationale

Creating a group often involves participants who may not yet be connected inside ParchApp. For this reason, the interface does not rely on only one invitation method. A shareable link provides a fast option for messaging platforms, while email and QR code alternatives support different contexts. This reduces the amount of manual work required from the organizer.


### 3. Group Detail

Selecting a group opens a dedicated space containing the information related specifically to that social context. Instead of mixing group information with the rest of the application, the detail screen brings together:

- Current or next activity
- Activity confirmation progress
- Pending responses
- Group members
- Participation status
- Recent activities
- Access to new activity creation

#### Design rationale

A group can generate several activities over time. For this reason, ParchApp treats the group as a persistent coordination space rather than a single event.



The most relevant activity is positioned prominently near the top of the group detail screen.



---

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


