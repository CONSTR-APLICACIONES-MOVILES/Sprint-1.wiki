# Micro Sprint 7 – UI/UX Design

This page documents the UI/UX design of **ParchApp**, the mobile application developed by Group 11 to help university students coordinate group activities.

It covers the value proposition of the solution and the design decisions behind the interface: colour palette and rationale, typography, icons and images, the UI prototype, and the navigational patterns used across the application.

All the screens shown below are taken from the interactive Figma prototype.

---

## 1. Value Proposition

> **ParchApp turns the question "when are we all free?" into a confirmed group plan, without leaving the app and without exposing anyone's private calendar.**

![ParchApp onboarding screen](https://github.com/user-attachments/assets/c6e4b1ba-398d-42d3-a6ba-8b7e905b705b)

University students rarely fail to coordinate because they lack a calendar. They fail because coordination is spread across tools that were never designed to work together: availability lives in personal calendars, the conversation lives in WhatsApp, the decision lives in a poll, and the follow-up lives in nobody's hands except the organizer's.

ParchApp connects the stages that are normally fragmented — finding people, comparing availability, deciding a time, creating the plan, notifying participants and tracking its status — into a single continuous flow.

### 1.1 What makes ParchApp different

| Alternative | Main strength | Limitation for group coordination |
|---|---|---|
| Messaging apps (WhatsApp, Telegram) | Fast, universal communication | Availability, confirmations and changes are scattered across messages; the decision is never in one place |
| Personal calendars (Google, Outlook) | Excellent individual schedule management | Designed for one person; comparing several calendars is manual and exposes private events |
| Polling tools (Doodle, WhatsApp polls) | Support group voting | The organizer must create the options manually, after mentally comparing everyone's schedule |
| Event apps (Meetup, Facebook Events) | Discovery of public events | Built for open audiences, not for a closed group of friends with conflicting class schedules |
| **ParchApp** | **Integrated group coordination** | **Connects people, availability, plans, responses and follow-up in the same experience** |

### 1.2 The three differentiators

**1. The system computes the overlap, not the user.** ParchApp calculates mutual free windows for the selected participants and for the duration the activity actually needs. A 30-minute gap is never offered for a two-hour study session. The result is a ranked list of viable slots instead of a calendar the user has to interpret.

**2. Privacy-aware schedule comparison.** A user can see *that* a friend is unavailable without seeing *why*. Other participants' calendars are reduced to busy/free blocks with no titles, locations or descriptions. This is what makes it socially acceptable to connect a personal calendar in the first place.

**3. Continuity from availability to commitment.** Finding a common slot is only half of the problem. In ParchApp the recommended slot converts directly into an activity, reusing the participants, date and time already established, and the invitations, responses and confirmation stay attached to that activity.

### 1.3 Value for each side of the problem

| User | Problem today | Value delivered by ParchApp |
|---|---|---|
| Organizer | Carries the whole coordination burden: comparing schedules, chasing responses, re-proposing | Automatic slot computation, one-tap activity creation, response tracking in a single screen |
| Participant | Loses information in long chats, responds late, cancels at the last minute | A clear invitation with all the details and one-tap accept / maybe / decline |
| Group | Decisions stay uncertain while responses are pending | Visible confirmation progress and automatic confirmation when quorum is reached |

---

## 2. UI/UX Design System

The prototype follows a **mobile-first approach based on Material Design 3**, targeting Android at a 390 dp base width.

The interface is built around a single UX principle:

> **Move the user from uncertainty to a coordinated plan in the fewest possible steps.**

Three design rules derive from it and are applied consistently on every screen:

1. **Progressive disclosure** — secondary options (the full friend list, custom durations, filters) stay hidden until the user asks for them.
2. **Visual prioritization** — the user's own information is shown in full detail; other people's information is reduced to what the coordination decision requires.
3. **Explicit system status** — every action that changes group state produces visible feedback: a confirmation state, a progress bar, a status chip or an alert.

---

## 3. Colour Palette

![Schedule comparison showing the colour system in use](https://github.com/user-attachments/assets/0797a12b-3bba-4c54-a213-68e25cd2c318)

*The comparison screen is where the colour system does the most work: blue for the user's own classes, grey for other participants' busy blocks, green for the mutual free windows.*

### 3.1 Palette

| Role | Colour | Hex | Usage |
|---|---|---|---|
| Primary | Deep Blue | #1E40AF | Primary buttons, selected navigation state, key actions |
| Primary Dark | Navy | #1E3A8A | Pressed states, hero cards, headers |
| Primary Light | Soft Blue | #DBEAFE | Selected chips, informational surfaces, the user's own calendar blocks |
| Success / Availability | Green | #10B981 | Mutual availability, confirmed responses, success states |
| Success Surface | Light Green | #E8F8F0 | Common free-time blocks, positive banners ("100% match found") |
| Warning / Pending | Amber | #F59E0B | Pending responses, awaiting confirmation, partial quorum |
| Error / Conflict | Red | #EF4444 | Declined responses, schedule conflicts, urgent reminders |
| Background | Soft Neutral | #F8F9FF | Main application surface |
| Surface | White | #FFFFFF | Cards, sheets, forms, modals |
| Text Primary | Dark Navy | #0B1C30 | Headings and primary content |
| Text Secondary | Neutral Grey | #6B7280 | Supporting information, metadata, timestamps |
| Unavailable | Light Grey | #E5E7EB | Other participants' busy blocks |

### 3.2 Rationale

**Blue carries the identity and every primary action.** It is used for sign-in, Compare Availability, Quick Schedule, Create Activity and Create Group, and for the active item in the bottom navigation. Because it is reserved for actions and identity, the user learns very quickly that blue means "you can act here". Blue is also a conventional, low-arousal colour for productivity and academic tools, which suits an app used between classes.

**Green is the answer the user is looking for.** In the schedule comparison, green is not decoration: it is the computed result, the window where everyone is free. It is reused for confirmed participants and success states, so green consistently means "this works".

**Grey is a deliberate privacy decision.** Other participants' busy blocks are rendered in neutral grey with only the person's name. The organizer needs to know that someone is unavailable, not why. Making that information visually secondary is at the same time a cognitive-load decision and a privacy decision.

**Amber and red separate "waiting" from "blocked".** Pending responses (amber) and declined responses, conflicts or urgent reminders (red) are visually distinct, so the organizer can tell at a glance whether a plan needs patience or a new proposal.

**Accessibility.** Text and icons on primary blue and on the dark hero cards use white at a contrast ratio above 4.5:1, and body text uses #0B1C30 on white or #F8F9FF. Critically, **colour is never the only channel**: every state is also carried by a label (Confirmed, Pending, Can't attend), an icon and its position in the layout. This keeps the availability grid usable for colour-vision-deficient users, for whom green/red is exactly the risky pair.

---

## 4. Typography

The prototype uses **Inter** as the single typeface across the whole application, with the system sans-serif stack (Roboto on Android) as fallback.

Inter was chosen because:

- it is optimised for screen rendering at small sizes, which matters in dense views such as the availability grid and the alerts list;
- its tall x-height and open counters keep 12–14 sp metadata legible (times, dates, member counts);
- it includes tabular figures, so times and dates stay aligned in lists of slots and activities, which makes the scheduling screens much easier to scan;
- a single family with several weights gives a clear hierarchy without introducing a second typeface, keeping the interface visually calm.

| UI element | Weight | Approx. size | Example |
|---|---|---|---|
| Screen / hero title | Bold (700) | 28–32 sp | "Suggested Times", "Study Session: Linear Algebra & Calculus" |
| Section title | Semibold (600) | 18–20 sp | "Your Groups", "Topics & Objectives", "Members" |
| Card / activity title | Semibold (600) | 16–17 sp | Activity names, group names, slot date-times |
| Body | Regular (400) | 14–15 sp | Descriptions and explanatory text |
| Supporting / metadata | Regular (400) | 12–13 sp | Member counts, locations, timestamps |
| Buttons | Semibold (600) | 15–16 sp | Primary and secondary actions |
| Chips / status pills | Medium–Semibold (500–600) | 11–12 sp | "Confirmed", "Pending", "Most Active", "No conflicts" |
| Navigation labels | Medium (500) | 11 sp | Bottom navigation items |

The hierarchy is intentionally shallow — four effective levels — so that information-dense screens remain readable and the scale stays predictable to implement in Jetpack Compose.

---

## 5. Icons and Images

![Home dashboard](https://github.com/user-attachments/assets/caf24de3-1918-4cf0-a2ed-3b119bc71579)

### 5.1 Icons

ParchApp uses a consistent icon language based on **Material Symbols (Rounded)**, which matches the rounded geometry of the cards and buttons. Icons are used at 20–24 dp, in a single weight, and always inherit the semantic colour of the element they belong to.

| Area | Icons |
|---|---|
| Navigation | Home, Groups (people), Schedule (calendar grid), Alerts (bell), History (clock) |
| Actions | Add / Create (plus, plus-person), Back (arrow), Search (magnifier), Filter (sliders), Share, More (overflow) |
| Scheduling | Calendar, clock / duration, sync, match algorithm (spark) |
| Status | Check circle (confirmed), clock (pending), cross circle (can't attend), warning (conflict) |
| Context | Location pin, route / directions, building or room, external link |
| Account | Avatar, profile, edit, logout |

Two rules govern icon usage:

- **Icons are paired with a label whenever the meaning could be ambiguous.** The bottom navigation, the status chips and the filters all carry text. Icons alone are used only for universally understood actions (back, search, close, overflow).
- **Icon colour is semantic, not decorative.** A green check, an amber clock and a red cross reinforce the status system described in section 3.

### 5.2 Images

Imagery is deliberately limited and functional. The product's value comes from information clarity, and heavy imagery would compete with the schedule views.

| Image type | Purpose |
|---|---|
| ParchApp logo | Brand recognition in the top app bar and in onboarding |
| User profile photo | Personal identification in Profile and in the top bar |
| Member avatars | Identify participants in groups, activities and slot cards; stacked avatar groups summarise a group in one glance |
| Group icon / colour block | Give each group a recognisable identity in lists |
| Map snippet and route information | Show venue, walking time and transport options in the activity detail |

Avatars are always accompanied by the person's name in lists, so the interface never depends on recognising a small circular image.

---

## 6. UI Prototype

The prototype is interactive and organised as a connected flow rather than as a set of isolated screens, because the value proposition of ParchApp is produced by the *transitions* between screens, not by any single one.

### 6.1 Onboarding and authentication

![Sign in screen](https://github.com/user-attachments/assets/35c5b0eb-729e-46ca-9636-36f0bcf9ada9)

The user enters through a Welcome screen that separates two paths: **Get started** (new account) and **I already have an account** (returning user). Account creation supports Google sign-in or university e-mail registration, and a returning user can continue directly with a previously recognised profile.

This structure keeps entry friction low while associating the user with the profile, groups, schedule information, preferences, history and alerts that personalised coordination requires later.

### 6.2 Home — the coordination hub

After authentication the user arrives at Home, which answers three questions immediately:

- *What is happening?* — current availability status, next free period, next activity, today's plans.
- *What requires my attention?* — pending responses and alerts.
- *What can I do next?* — the prominent **Compare Availability with Group** action.

Home is a dashboard, not just a menu: it brings the coordination context into one screen so the user does not have to navigate in order to understand their situation.

### 6.3 Schedule comparison — the core flow

The strongest sequence of the prototype is:

    Select participants -> Define duration -> Compare schedules -> Identify common availability
    -> Select a slot -> Create the activity -> Send invitations -> Receive confirmation

**Participant selection.** Participants are added through a selector and then remain visible as compact chips ("Me", "Sarah", "Marcus", "Comparing (3)"). They can be added or removed at any time and the comparison is recalculated instead of restarted. Keeping the full friend list hidden until it is needed is an application of progressive disclosure: the calendar, not the contact list, is the focus of this view.

**Activity duration.** Quick options (30 m, 45 m, 1 h, 2 h, Custom) are offered *before* the comparison, because a shared free period is only useful if it is long enough. Duration is an input to the calculation, not a decision taken afterwards. Frequent values support recognition over recall, and Custom keeps rarer values available without cluttering the screen.

**Comparison.** Three visual states carry the whole screen:

| Information | Representation | Purpose |
|---|---|---|
| The user's own activities | Blue blocks with title, course code, room and time | Full detail for one's own calendar |
| Other participants' busy periods | Grey hatched blocks with the participant's name only | Enough to coordinate, nothing more |
| Mutual free periods | Green blocks | The computed result: feasible windows |

A summary bar at the bottom closes the loop — "4 common slots found · Best option: 11:00 AM – 12:00 PM" — so the user gets the conclusion without having to read the grid block by block.

**Suggested times.**

![Suggested times](https://github.com/user-attachments/assets/a0efb2c6-005b-4c5d-a564-360be13d1879)

The results screen presents ranked slots (Recommended · Long Block (3h) · No conflicts, Everyone free!, Express Session) with date, time, availability count, a suggested venue and a one-tap **Quick Schedule** action. Filters (Longest Duration, Soonest, 100% Free) re-rank the list according to what matters for that particular plan, and a fallback card — "None of these work? Adjust time ranges or expand into the weekend" — keeps the user moving when no slot is satisfactory.

**Activity creation.**

![Create new activity](https://github.com/user-attachments/assets/cfb8c917-d84d-4cb4-a947-2bb935e31ef5)

Creation is a two-step flow (Details → Review) with a visible progress indicator. Information already established during the comparison — participants, date and time — is carried over instead of being requested again, applying the principle *do not ask users to repeat information the system already has*.

**Confirmation.**

![Activity created and confirmed](https://github.com/user-attachments/assets/fc4c3fed-d831-4227-9f4a-1baf101047bb)

A dedicated success state confirms that the activity was created, that it was added to the calendar and that invitations were sent, and it lists each invited friend with their current status. From here the user can jump to the schedule or return Home, so the flow never ends in a dead end.

### 6.4 Groups

![Active groups](https://github.com/user-attachments/assets/a94dab11-de7e-40c0-87d9-f913670d95e5)

Groups make recurring participants persistent: study groups, sports teams, flatmates, project teams. Each group card shows member count, the next plan, how many calendars are synchronised and an activity indicator (Active, Most Active, Low Activity, Voting Open), plus direct actions such as View Schedule, Roommate Sync or Vote RSVP.

![Group list with bottom navigation](https://github.com/user-attachments/assets/eed0ca4a-b6fe-4647-b64a-6794f00b4f89)

![Create group](https://github.com/user-attachments/assets/abf75ec6-313a-4820-9773-753aee553058)

Group creation combines a shareable sync link, a QR code and e-mail invitations, and shows pending invitations with their state — including people who are not on ParchApp yet.

### 6.5 Activity detail

![Activity detail](https://github.com/user-attachments/assets/15863cf7-9d86-4fd3-bf3b-c0befc8a8de9)

The activity screen concentrates everything the group needs on the day: confirmation state (Confirmed · 4/4 ready), date and duration, venue with walking time and route, room reservation status, a checklist of topics and objectives, and the participant list with individual status.

### 6.6 Profile and availability

![User profile](https://github.com/user-attachments/assets/a17172f3-4220-4151-b9d9-7969230020d2)

Profile centralises academic information, availability rules, schedule privacy rules, calendar synchronisation, groups and preferences. In addition, a lightweight **availability status** (Available now, In class, Deep focus, Busy, Commute) is set from a bottom sheet, adding real-world context that a calendar alone does not express.

### 6.7 Search and discover

![Search and discover](https://github.com/user-attachments/assets/63d3163f-2734-490c-9241-46cd876e424d)

Once the group knows *when* it can meet, discovery helps answer *what to do*: study sessions, workshops, sports and groups, with category filters and direct Join / RSVP actions. It extends ParchApp from scheduling towards planning without changing its coordination purpose.

---

## 7. Navigational Patterns

### 7.1 Overall model

The application uses a **hub-and-spoke model with persistent bottom navigation**, organised in three levels plus an overlay layer:

    Level 0   Authentication      Welcome -> Sign in / Create account
    Level 1   Persistent tabs     Home · Groups · Schedule · Alerts / History
    Level 2   Detail and flows    Group detail · Suggested times · Create activity ·
                                  Activity detail · Profile · Search
    Overlay   Sheets and modals   Availability status · Contextual actions ·
                                  Add friends · Custom duration · Success states

Authentication is a **linear flow** with no bottom navigation: at that point there is nothing to navigate between. Everything after it is **tab-based**, so the main coordination areas are always one tap away.

### 7.2 Patterns used and why

| Pattern | Where it is used | Why it was chosen |
|---|---|---|
| **Bottom navigation bar** | Home, Groups, Schedule, History / Alerts | Thumb-reachable on a 390 dp screen, keeps the top-level areas flat and always accessible; the standard Material 3 pattern for 3–5 destinations |
| **Top app bar** (logo, search, notifications with badge, avatar) | All authenticated screens | Global functions — identity, search, alerts — that should not consume a navigation slot |
| **Hierarchical back navigation with explicit labels** ("Back to Groups") | All level-2 screens | Tells the user *where* back leads, which matters because a screen can be reached from several places: a slot can be opened from Home or from Schedule |
| **Cards as navigation targets** | Groups, activities, slots, alerts | The content itself is the affordance; a chevron marks the cards that open a detail view |
| **Bottom sheets** | Availability status, contextual actions, add friends, custom duration | Keeps the user in context — the schedule stays visible behind the sheet — and applies progressive disclosure |
| **Filter and segmented chips** | Suggested times (Longest Duration, Soonest, 100% Free), alerts (All, Priority, Invitations, Schedule), discover categories | Re-rank or filter content in place, without a navigation step |
| **Step indicator / wizard** | Create activity (Details → Review) | Splits a long form into two comprehensible steps and shows the user how much is left |
| **Confirmation / success screen** | After creating or confirming an activity | Closes the loop explicitly, so the organizer knows the group was notified |
| **Inline progressive disclosure** | Add friends, custom duration, "View all members", "See all" | Avoids opening a new screen for a small decision |
| **Deep-link entry from alerts** | Invitation -> activity detail, "1-Tap Create Activity" | Lets a participant respond in one step from the notification, which is where most drop-off happens |
| **Vertical scrolling within a screen** | Home, Schedule, Group detail, Activity detail, Profile | Content-driven screens stay in one place instead of being split into paginated steps |

### 7.3 Flow continuity

The prototype deliberately avoids dead ends. The two most important continuities are:

- **Comparison to creation.** The green slot is not an endpoint, it is a button. Participants, date and time carry over, so the system never asks for information it already has.
- **Alert to response to updated state.** An invitation leads directly to the activity, the response updates the confirmation progress for everyone, and the organizer sees the change without having to ask.

Both are direct expressions of the value proposition: reduce the distance between *knowing when* and *having a plan*.

---

## 8. Prototype

The complete interactive prototype, with all screens and transitions, is available in Figma:

**[Open the ParchApp prototype in Figma](https://www.figma.com/proto/QrnwuoNDMwfj7i49CSV43D/Untitled?node-id=1-2809&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1)**
