
The native Flutter implementation of ParchApp can be found in the following repository:

[**Sprint 2 - Flutter UI Development Repository**](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-2.git)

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

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Welcome view introduces the ParchApp identity and provides the first entry point into the application.

The native implementation preserves the branding, typography, color palette and primary action hierarchy established in the previous sprint.

**UI/UX concepts applied:**
- Brand identity.
- Visual hierarchy.
- Primary call-to-action.
- Consistent typography and spacing.

> Add screenshot of the native Welcome view here.

---

## View 2 - Authentication - Log In

**Implemented by:** Juan David Guzmán Casadiego
**Language / Framework:** Java / Android SDK (native, AppCompat + Material Components)
**Architectural Pattern:** Single-Activity, imperative View-based (`MainActivity` acts as controller; XML layout as View — no ViewModel/Presenter layer)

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

### Native Prototype - Video Demonstration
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

## View 4 - Home

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Home view works as the main entry point to the user's activities and relevant information.

The implementation translates the information hierarchy established in the previous prototype into native reusable components.

**UI/UX concepts applied:**
- Information hierarchy.
- Cards and reusable components.
- Main navigation.
- Clear primary and secondary information.

> Add screenshot of the native Home view here.

---

## View 5 - Groups

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Groups view supports the social component of ParchApp by allowing users to identify and access the groups with which they organize activities.

**UI/UX concepts applied:**
- Avatars and social identification.
- Cards and list patterns.
- Consistent navigation.
- Clear grouping of information.

> Add screenshot of the native Groups view here.

---

## View 6 - Activity / Activity Details

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Activity view presents the relevant information required for users to understand and participate in a plan.

The native implementation prioritizes information such as activity details, participants, state and available actions.

**UI/UX concepts applied:**
- Content hierarchy.
- Activity status.
- Participant visualization.
- Contextual actions.

> Add screenshot of the native Activity view here.

---

## View 7 - Alerts

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Alerts view communicates changes and relevant events related to the user's activities.

The implementation uses visual hierarchy and status indicators to help users distinguish important updates quickly.

**UI/UX concepts applied:**
- Notification hierarchy.
- Status indicators.
- Icons.
- Scannable list structure.

> Add screenshot of the native Alerts view here.

---

## View 8 - Schedule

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

## View 9 - Friend Selection

**Implemented by:** [Team member]  
**Language / Framework:** Flutter / Dart  
**Architectural Pattern:** MVVM

The Friend Selection view is presented as a bottom sheet so users can modify the participants without leaving the Schedule context.

Selecting or removing a participant updates the comparison and recalculates the available slots.

**UI/UX concepts applied:**
- Modal bottom sheet.
- Avatars.
- Selection states.
- Checkboxes.
- Context-preserving interaction.

**CAS contribution:**

The selected participants represent the current social context. When this context changes, the scheduling results also change.

> Add screenshot of the Friend Selection bottom sheet here.

---



---
