
The native Flutter implementation of ParchApp can be found in the following repository:

[**Sprint 2 - Flutter UI Development Repository**](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2.git)

The native Android Java implementation of ParchApp can be found in the following repository:

[**Sprint 2 - Android Java UI Development Repository**](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2-Java)

# Smart Features, CAS Features and Native Prototype

## 1. Value Proposition

ParchApp helps university students coordinate academic and social activities by reducing the effort required to find a time that works for everyone.

### Smart Features

The smart features strengthen this value proposition by automatically comparing users' availability and identifying common time slots according to the selected participants and activity duration.

Instead of manually comparing schedules, the user can:

**Select friends -> Select a duration -> Compare availability -> Choose a common slot -> Create an activity**

This reduces coordination time and cognitive effort.

### Context-Aware (CAS) Features

ParchApp uses contextual information such as:

- Selected participants.
- Day and time.
- Required activity duration.
- Users' availability.

The application adapts its results whenever this context changes. For example, changing a participant, the selected day, or the activity duration automatically changes the available time slots.

ParchApp also follows a privacy-aware approach: other users' private calendar information does not need to be exposed; only the availability required for coordination is shown.

---

# 2. Native Prototype

According to the UI/UX principles defined during the previous sprint, the prototype was taken to a higher level by implementing those concepts in native mobile applications.

The previously defined visual identity, navigation, typography, icons, interaction patterns, and application flows were preserved while converting the mockups into functional views.

The team distributed the implementation among its members. Each member was responsible for different views using an assigned mobile language/framework and architectural pattern.


---

# Implemented Views

## View 1 - Welcome

**Implemented by:** Gabriel Enrique Rodríguez Pinto

**Language / Framework:** Dart / Flutter

**Architectural Pattern:** Presentation-only view within the application’s layered architecture. This screen does not require its own ViewModel because it only displays introductory content and navigates to account creation or sign-in.

The Welcome view introduces the ParchApp identity and provides the first entry point into the application.

The native implementation preserves the branding, typography, color palette and primary action hierarchy established in the previous sprint.

**UI/UX concepts applied:**
- Brand identity.
- Visual hierarchy.
- Primary call-to-action.
- Consistent typography and spacing.

![MS7-WelcomeScreenParchApp](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS7/WelcomeParchApp.png)

---

## View 2 - Authentication: Log In

**Implemented by:** Juan David Guzmán Casadiego

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Root entry point forward-only stack navigation (`startActivity`) into the Home Dashboard; no back destination since this is the app's launcher screen

The Sign In view is the entry point of ParchApp. It reproduces the high-fidelity mockup delivered in the design sprint: the brand emblem, a "continue as" card for returning/verified users, a Google authentication option, and a traditional email/password form.

The native implementation reuses `AppCompatButton` for every action element (instead of the default Material auto-styled `Button`) to guarantee the exact brand color (`#003D9B`) is respected across light and dark environments, and a custom vector asset (`ic_google.xml`) reproduces Google's four-color logo without pulling in a third-party auth SDK.

**UI/UX concepts applied:**
- Brand identity and consistent color system.
- Visual hierarchy between the "quick continue" path and the manual credentials form.
- Primary vs. secondary call-to-action distinction (`Continue as Alex` vs. `Sign in` vs. `Create one`).
- Verified-user trust signal (badge next to the profile name).
- Form input affordances (hints, password masking, forgot-password shortcut).
- Alternate authentication pathway (Google) placed above the manual form to reduce friction.
- Typography and spacing consistent with the rest of the app.

<img width="691" height="832" alt="log-in" src="https://github.com/user-attachments/assets/4a18ee3b-2560-46ac-b88a-db12511bafc2" />


### Native Prototype Video Demonstration
<a href="https://youtube.com/shorts/vmQSO5ieOyI?feature=share">
  https://img.youtube.com/vi/vmQSO5ieOyI/maxresdefault.jpg
</a>


## View 3 - Authentication - Create an account

**Implemented by:** Gabriel Polania  
**Language / Framework:** Dart / Flutter  
**Architectural Pattern:** MVVM

The Create an Account view allows new users to register and start using ParchApp. The view presents the required registration fields in a clear hierarchy and provides users with immediate feedback during the account creation process.

**UI/UX concepts applied:**
- Clear form hierarchy.
- Consistent use of the ParchApp color palette.
- Readable typography and spacing.
- Native input fields and interaction patterns.
- Primary call-to-action for account creation.
- Validation and error feedback.
- Consistency with the Login and Welcome views.

**Architectural implementation:**

The View is responsible for displaying the form and capturing user interactions, while the ViewModel manages the registration state, validation results, loading states, and errors.

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS7/create%20an%20account.png" width="350">

---

## View 4 - Home Dashboard (Scrollable)

**Implemented by:** Juan David Guzmán Casadiego

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Hub screen with persistent bottom tab navigation (Home / Groups / Schedule) plus modal overlay navigation seven secondary tasks open as `BottomSheetDialogFragment` on top of the dashboard instead of pushing new full-screen Activities

The Home Dashboard is the app's central hub. Its content area (greeting, invite card, live status card, today's plans, active groups) sits inside a `ScrollView` that scrolls independently from the fixed header, the floating "New Activity" button and the bottom navigation bar matching the "Scrollable" behavior specified in the original mockup.

Rather than duplicating full screens for every secondary interaction, this view introduced the pattern followed by the rest of the app: quick actions (editing availability, viewing the calendar, comparing group availability, viewing plan details, viewing group details, listing all groups, creating an activity) open as native bottom sheets over the dimmed dashboard, keeping the user's context visible and avoiding a full navigation stack.

**UI/UX concepts applied:**
- Information hierarchy across cards (greeting → live status → today's plans -> groups).
- Progressive disclosure via bottom sheets instead of full-screen navigation for secondary tasks.
- Live status indicators (pulsing "Live Sync" pill, RSVP state chips, voting progress bar).
- Card-based content grouping with consistent corner radius, elevation and spacing.
- Overlapping avatar stack to communicate group participation at a glance.
- Floating Action Button (FAB) for the single most important creation action.
- Persistent bottom navigation independent from the scrollable content.
- Real functionality behind decorative elements (example, "Copy Link" writes to the system clipboard).

<img width="662" height="830" alt="HOMESCREEN" src="https://github.com/user-attachments/assets/9b4ecffd-20f4-44b7-9aa0-c37f383a3bce" />

### Native Prototype Video Demonstration [https://www.youtube.com/watch?v=nhVvQLsZCm0&list=PLIambY0uc7Io&index=2](https://www.youtube.com/watch?v=nhVvQLsZCm0&list=PLIambY0uc7Io&index=2)
---

## View 5 - Group Details: Roomies Main St

**Implemented by:** Tatiana Perez Suancha

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Pushed onto the back stack from the Dashboard (`startActivity`, reversible with the system Back button / in-app "Back" affordance); reuses the Dashboard's existing modal overlays (`CompareAvailabilitySheet`, `CreateActivitySheet`) rather than introducing new ones

This view presents a group's shared context: a hero banner summarizing synchronization status and tonight's common free time, the next confirmed group plan with an RSVP completion bar, a live roster of roommates with their current location/status, a set of quick coordination actions, and a recent activity log.

To keep the codebase consistent, the "Compare Roommate Schedules" and "Create Activity / Plan" actions do not open new screens, they reuse the exact same bottom sheets already built for the Home Dashboard, demonstrating componentization across different parent screens.

**UI/UX concepts applied:**
- Social presence indicators (live green dot per roommate, checkmark badge for "confirmed/synced").
- Data visualization through a linear RSVP progress bar.
- Component reuse across flows for visual and behavioral consistency.
- Color coded initials avatars as a lightweight identity system (no network image loading required).
- Role signaling (a "LEADER" badge distinguishing the group organizer).
- Quick-action grid for the most frequent group tasks (Propose Plan, Sync Schedules, House Chat).
- Chronological activity feed for social accountability/history.

<img width="687" height="812" alt="Group Details" src="https://github.com/user-attachments/assets/313b7499-3908-47ad-8a2e-fe1393f3d4c6" />

### Native Prototype Video Demonstration
[https://www.youtube.com/watch?v=BEzSr44oWNo&list=PLIambY0uc7Io&index=3](https://www.youtube.com/watch?v=BEzSr44oWNo&list=PLIambY0uc7Io&index=3)

---
## View 6 - Create Group

**Implemented by:** Tatiana Perez Suancha

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Linear/wizard-style forward navigation pushed from Group Details ("Propose Plan"), advancing forward to Activity Created on submit, with an explicit "Cancel"/system Back path returning to the previous screen

This view implements the group creation flow as a full-screen form: group name, activity date/time, three complementary invitation methods (shareable link, on-demand QR code, and email with dynamic chips), and a live list of pending invitations with per-person status.

The QR code is rendered as a fully native 6×6 matrix built from `View` cells (no external QR-generation library), toggled with a "Show QR code" affordance to keep the form short by default. Email invitations are added as dismissible chips built at runtime, and the invite link uses the real Android clipboard API rather than a placeholder action.

**UI/UX concepts applied:**
- Structured form design with clear required-field marking (`Group Name *`).
- Progressive disclosure (collapsible QR block) to avoid overwhelming the user.
- Multiple invitation modalities (link, QR, email) to fit different social contexts.
- Dynamic chip pattern for building a list of invitees.
- Status pills differentiating "Pending" from "Not on ParchApp yet" invitees.
- Clear primary/secondary/tertiary action hierarchy (`Create Group` vs. `Cancel`).
- Consistent iconography for date, time, link, and mail affordances.

<img width="677" height="826" alt="Create Group" src="https://github.com/user-attachments/assets/7c08fc58-74fe-41ab-8cf8-9694081200d0" />

### Native Prototype Video Demonstration
[https://www.youtube.com/watch?v=DW-qVlUaKDI&list=PLIambY0uc7Io&index=4](https://www.youtube.com/watch?v=DW-qVlUaKDI&list=PLIambY0uc7Io&index=4)

---

## View 7 - Activity / Activity Details

**Implemented by:** Gabriel Enrique Rodríguez Pinto

**Language / Framework:** Dart / Flutter

**Architectural Pattern:** MVVM with presentation, domain and data layers, domain use cases and an injected repository.

Detail screen opened from Home or Alerts, with back navigation, bottom navigation and modal bottom sheets. 

The Activity view presents the relevant information required for users to understand and participate in a plan.

The native implementation prioritizes information such as activity details, participants, state and available actions.

**UI/UX concepts applied:**
- Content hierarchy.
- Activity status.
- Participant visualization.
- Contextual actions.

![MS7-ActivityDetails](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS7/ActivityDetails.png)

---

## View 8 - Alerts

**Implemented by:** Gabriel Enrique Rodríguez Pinto

**Language / Framework:** Dart / Flutter

**Architectural Pattern:** MVVM with presentation, domain and data layers, domain use cases and an injected repository.

It has a bottom navigation, contextual modal bottom sheets and navigation to the linked study-session detail.

The Alerts view communicates changes and relevant events related to the user's activities.

The implementation uses visual hierarchy and status indicators to help users distinguish important updates quickly.

**UI/UX concepts applied:**
- Notification hierarchy.
- Status indicators.
- Icons.
- Scannable list structure.

![MS7-AlertsParchApp](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/9cfe510d52e8c8f0b078f3f6eff4b12b844dd844/micro-sprints/MS7/AlertsParchApp.png)
---

## View 9 - Schedule

**Implemented by:** Gabriel Polania 

**Language / Framework:** dart / Flutter 

**Architectural Pattern:** MVVM


Users can select friends, choose the expected duration of an activity, change the selected day and compare schedules.

The view dynamically reacts to changes in its state.

**UI/UX concepts applied:**
- Participant chips.
- Duration selectors.
- Weekly calendar navigation.
- Timeline visualization.
- Semantic use of color.
- Persistent navigation.
- Responsive interaction states.

**Architectural implementation:**


The View is responsible for displaying the schedule, participant selection, duration options, calendar timeline, and common availability results, while the ViewModel manages the selected day, selected friends, meeting duration, loading states, errors, and the current list of available time slots.

The scheduling logic is handled outside the View through the use case and availability service, which compare busy periods and calculate the common time slots based on the current context.

<img src="https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS7/schedule.png" width="350">
---

## View 10 - Profile

Implemented by: Jhon Gerardo Vega

Language / Framework: Dart / Flutter

Architectural Pattern: MVVM with presentation, domain and data layers, domain use cases and an injected repository.

Reachable from the Profile destination in the bottom navigation bar.

The Profile view presents the user's university account: identity and verification, current availability, academic data and participation statistics. It is also the entry point for changing availability and editing profile data.

UI/UX concepts applied:

Verified-account trust signal.
Availability pill with inline "Change" action.
Statistics cards.
Grouped list sections with consistent iconography.
Confirmation dialog for Log Out.
Pull-to-refresh and SnackBar feedback.

Architectural implementation:

The View renders the profile and captures interactions, while the ViewModel manages the current user, loading states, updates and errors. Business rules live in the use case: an empty name or program is rejected, and a redundant availability change is refused. Availability is modeled as a domain enum, so its label and semantic color resolve in one place. Editing applies copyWith on an immutable entity, and two independent flags distinguish the initial load from a subsequent update, so changing availability never blanks the screen. Log Out navigates to Welcome replacing the stack.

![Profile view](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS7/profile_view.png)

---
## View 11 - Activity Created & Confirmed

**Implemented by:** David Alfonso Perez

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Terminal/confirmation screen reached via forward navigation from Create Group; offers two exits forward to Schedule, or `finishAffinity()` back to the app root ("Back to Home"), which clears the intermediate stack instead of popping one screen at a time

This is the celebratory confirmation screen shown immediately after an activity is scheduled. It reinforces success with a checkmark badge, restates the created activity's details (category, group, time, location, walking distance), lists invited friends with their individual RSVP state, and exposes secondary utilities (external calendar sync and reminder timing) before offering two clear next steps.

The calendar-sync toggle uses a native `SwitchCompat` (explicitly bypassing Material's automatic `Switch` re-styling, the same fix applied project-wide to `Button`) so its color reliably matches the brand palette instead of Material 3's default seed color. The reminder control cycles through a fixed set of options on tap, and "Copy Invite Link" performs a real clipboard write.

**UI/UX concepts applied:**
- Success/confirmation feedback pattern (celebratory icon, reassuring copy).
- Information recap card to close the loop on what the user just created.
- Social proof via attendee avatars and per-person status pills (Ready / Invited).
- Fast-share affordances (Copy Link, WhatsApp) for immediate social distribution.
- Native toggle and cycling-chip controls for secondary settings, kept below the fold of importance.
- Clear terminal actions (`View in Schedule` as primary, `Back to Home` as secondary).

<img width="682" height="826" alt="Activity confirmed" src="https://github.com/user-attachments/assets/b2c08260-26f7-46c9-8eb5-6be3f8cc5f51" />

### Native Prototype Video Demonstration
[https://www.youtube.com/watch?v=BI9fPKawRGM&list=PLIambY0uc7Io&index=5](https://www.youtube.com/watch?v=BI9fPKawRGM&list=PLIambY0uc7Io&index=5)

---
## View 12 - Set Availability Status

**Implemented by:** David Alfonso Perez

**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)

**Navigational Pattern:** Modal overlay navigation launched as a `BottomSheetDialogFragment` from the Dashboard's profile icon; dismissed in place with no back-stack entry, rather than pushed as a full-screen destination

Unlike most other views, the source mockup for this screen was explicitly designed as a modal bottom sheet (drag handle, rounded top corners, dimmed backdrop over the dashboard), so it was implemented as one rather than as a full Activity replacing an earlier, full-screen prototype of the same feature.

It presents five mutually-exclusive availability states (Available now, In Class, Deep Focus, Busy/Personal, Commute/In Transit), each with a distinct icon and accent color, a single-selection duration chip group, and an auto-sync toggle tied to the user's institutional schedule, closing with a single confirmation action.

**UI/UX concepts applied:**
- Single-selection list pattern with an explicit selected-state affordance (colored border, filled background, checkmark).
- Icon-coded categories for fast visual scanning.
- Chip-based duration selection reusing the same selected/unselected chip styling used elsewhere in the app.
- Toggle control for automation, reducing manual upkeep of the status.
- Lightweight modal (bottom sheet) interaction pattern appropriate for a frequent, low-friction action.
- Immediate feedback on save (confirmation toast summarizing the chosen status and duration).

<img width="705" height="827" alt="Change availability" src="https://github.com/user-attachments/assets/77da3a42-8d20-4cca-a5a5-f3e4cf058503" />

---
## View 13 - Active Groups

Implemented by: Jhon Gerardo Vega

Language / Framework: Dart / Flutter

Architectural Pattern: MVVM with presentation, domain and data layers, domain use cases and an injected repository.

Pushed onto the back stack from the Groups destination, reversible with the system Back button.

The Active Groups view lists every group the user belongs to. Each card carries the group's category, membership summary, a live status band, the next shared commitment and two contextual actions, so the user can act without opening a detail screen.

UI/UX concepts applied:

Category filter chips with live counts.
Status band with semantic color and state tag (LIVE, MATCH!, Voting Open).
Linear progress visualization for roster confirmation.
Primary/secondary action hierarchy per card.
Category-coded iconography.
Empty state for filters with no results.

Architectural implementation:

The State holds the complete list plus the active filter and exposes the visible subset as a derived getter, so filtering never discards data and the chip counts stay accurate. The ViewModel delegates RSVP confirmation and drop-in to the use case, where the rules are enforced: a group that does not track confirmations cannot receive an RSVP, and a full roster cannot grow. The five card variants differ in content and available actions, so the action set is modeled as a domain enum consumed by an exhaustive switch instead of duplicating layouts. The card widget receives only the entity, a busy flag and one action callback, with no knowledge of the ViewModel.

![Profile view](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS7/active_groups.png)
---

## Architectural Pattern Implemented in Android Java

### Android Java: MVC adapted to Android

**Language / Framework:** Java / Android SDK  
**Architectural Pattern:** Model–View–Controller (MVC adapted to Android)

The Android Java implementation follows an MVC-inspired architecture adapted to the Android framework.

The **Model** layer contains the application's data objects and session information, including `UserProfile` and `UserSession`.

The **View** layer is represented by the XML layout files located in `app/src/main/res/layout`. These files define the visual structure of the login, dashboard, group details, group creation, activity confirmation, and availability screens.

The **Controller** layer is implemented by Android Activities and `BottomSheetDialogFragment` components. Classes such as `MainActivity`, `DashboardActivity`, `GroupDetailActivity`, and `CreateGroupActivity` receive user interactions, update the interface, and coordinate navigation between screens.

The implementation also uses callback interfaces as an Observer-style communication mechanism. For example, `QuickStatusSheet.Listener` sends updated availability data back to `DashboardActivity`, while `AllGroupsSheet.Listener` notifies the dashboard when a group is selected.

This pattern was selected because it is simple and suitable for the native prototype stage. It separates the visual XML resources from the Android navigation and interaction logic while allowing reusable bottom-sheet components to handle secondary actions.

**Examples in the codebase:**

- Model: `UserProfile.java`, `UserSession.java`
- Views: `activity_main.xml`, `activity_dashboard.xml`, `sheet_quick_status.xml`
- Controllers: `MainActivity.java`, `DashboardActivity.java`, `GroupDetailActivity.java`
- Callback communication: `QuickStatusSheet.Listener`, `AllGroupsSheet.Listener`
- Reusable components: `BottomSheetDialogFragment` subclasses

---

### Native Prototype Video Demonstration
[https://www.youtube.com/watch?v=9dqUKZO2lmU&list=PLIambY0uc7Io&index=6](https://www.youtube.com/watch?v=9dqUKZO2lmU&list=PLIambY0uc7Io&index=6)



