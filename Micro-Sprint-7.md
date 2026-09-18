# Smart Features, CAS Features and Native Prototype

## 1. Value Proposition

ParchApp helps university students coordinate academic and social activities by reducing the effort required to find a time that works for everyone.

### Smart Features

The smart features strengthen this value proposition by automatically comparing users' availability and identifying common time slots according to the selected participants and activity duration.

Instead of manually comparing schedules, the user can:

**Select friends → Select a duration → Compare availability → Choose a common slot → Create an activity**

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

## View 1 — Welcome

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

## View 2 — Authentication - Log In

**Implemented by:** [Team member]  
**Language / Framework:** [Language / Framework]  
**Architectural Pattern:** [Pattern]

The Authentication view provides access to the application while maintaining the same visual language as the Welcome experience.

The native version applies appropriate form controls, validation states and primary/secondary actions.

**UI/UX concepts applied:**
- Form hierarchy.
- Input feedback.
- Consistent primary actions.
- Error and validation states.

> Add screenshot of the native Authentication view here.

## View 3 — Authentication - Create an account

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


---

## View 4 — Home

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

## View 5 — Groups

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

## View 6 — Activity / Activity Details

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

## View 7 — Alerts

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

## View 8 — Schedule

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

> Add screenshot of the native Schedule view here.

---

## View 8 — Friend Selection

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

## View 9 — Common Availability

**Implemented by:** [Team member]  
**Language / Framework:** Flutter / Dart  
**Architectural Pattern:** MVVM

This view presents the time intervals in which all selected participants are available for the requested duration.

Instead of requiring the user to manually interpret multiple schedules, ParchApp transforms the information into actionable alternatives.

**UI/UX concepts applied:**
- Green semantic feedback for availability.
- Clear selection states.
- Action-oriented information.
- Bottom-sheet interaction.

**Smart feature contribution:**

The available slots are generated from the combination of personal busy blocks, friends' busy blocks and the requested duration.

> Add screenshot of the Common Availability bottom sheet here.

---

## View 10 — Schedule Interaction State

**Implemented by:** [Team member]  
**Language / Framework:** Flutter / Dart  
**Architectural Pattern:** MVVM

This view demonstrates that the native prototype is not static.

For example, when the user changes the meeting duration from one hour to two hours, ParchApp recalculates which intervals remain valid and immediately updates the interface.

**UI/UX concepts applied:**
- Dynamic feedback.
- Selected/unselected states.
- Reactive interface.
- Consistent visual hierarchy.

> Add screenshot showing a different duration/day/participant configuration here.

---
