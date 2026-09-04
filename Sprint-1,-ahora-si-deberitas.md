# Sprint 1: Solution Context and Design

**Group 11**  
**ISIS-3510: Construcción de Aplicaciones Móviles**  
**Universidad de los Andes**

## Team

| Sub-team | Members | Focus |
|---|---|---|
| Flutter | Gabriel Polania, Gabriel Pinto, Jhon Vega | Mobile application frontend and UI/UX |
| Java | Juan David Guzmán, Tatiana Pérez, David Alfonso Pérez | Native logic and backend architecture |

## Requirement Compliance

| Requirement | Delivered |
|---|---:|
| Problem, solution, revenue model and value proposition | Complete |
| PAS hypotheses | 14 PAS |
| Context Canvas | Complete |
| Prospective personas | 3 |
| Analytics persona | 1 |
| Empathy maps | 6 |
| Business questions | 14 |
| VD Map | Complete |
| Functional scenarios | 12 |
| Quality scenarios | 12 |

# 1. Business Overview

## 1.1 Selected Problem

University students frequently experience difficulties coordinating group activities because the planning process requires them to reconcile different schedules, academic responsibilities, transportation constraints, personal commitments and changing availability.

Although students can usually organize their own schedules using calendars and reminders, coordinating several people requires manually reconstructing everyone's availability through long conversations and repeated exchanges of information.

Current coordination commonly takes place through messaging applications such as WhatsApp. These tools allow communication, but they do not provide structured mechanisms for comparing availability, consolidating decisions, tracking confirmations or considering transportation and other contextual factors.

The selected problem is:

> University students lack an efficient and structured mechanism for coordinating group activities across different schedules and contextual constraints, forcing them to rely on fragmented communication and repetitive manual coordination.

### Main Research Findings

| Research finding | Implication |
|---|---|
| Availability is only one part of the decision. | A free calendar slot does not necessarily mean that a student can realistically participate. Fatigue, academic workload, transportation and personal priorities also matter. |
| Communication does not necessarily provide coordination. | Important information and decisions become fragmented in long messaging conversations. |
| The coordination burden is concentrated on one person. | One participant often compares schedules, researches venues, requests confirmations and sends reminders. |
| Transportation affects real availability. | Distance, traffic and mobility options can make an activity impractical even when a participant appears to be free. |
| Group plans remain uncertain while responses are pending. | Late responses and changes in availability can force the group to reconsider previous decisions. |
| Advance notice facilitates participation. | Students make better participation decisions when activities are proposed with enough time. |

## 1.2 Proposed Solution

**ParchApp** is a mobile application that simplifies the coordination of group activities among university students.

The application works as a coordination layer between individual schedules and group decisions. It centralizes availability, invitations, responses, voting, reminders and activity information in one structured experience.

The main flow is:

> Compare availability, propose an activity, collect responses and confirm the plan.

### Main Modules

| Module | Responsibility |
|---|---|
| User and Preferences Engine | Profiles, recurring availability windows, privacy settings and notification preferences |
| Friend and Group Management | Friend relationships, group creation and quorum configuration |
| Availability Engine | Calendar intersection and common time-slot calculation |
| Event and Task Hub | Activity creation, invitations, responses and shared tasks |
| Coordination and Matching Service | Time recommendations, reminders and automatic confirmation |
| Analytics Engine | Telemetry, feature analysis and behavioral insights |

### Core Capabilities

| Capability | Purpose |
|---|---|
| Friend and group management | Allows users to maintain groups without rebuilding participant lists for every activity. |
| Privacy-preserving calendar integration | Uses free and busy information without exposing personal event details. |
| Availability engine | Compares schedules and identifies overlapping free periods. |
| Recommended time slots | Ranks possible times according to availability and user preferences. |
| Activity creation | Allows users to define the date, time, location, participants and activity details. |
| Invitations and responses | Allows participants to accept or decline activities quickly. |
| Voting and confirmation | Helps groups reach a decision and identify when an activity is confirmed. |
| Notifications and reminders | Reduces the need for organizers to contact participants manually. |
| Transportation information | Shows travel time, transport options and parking information when relevant. |
| Shared task board | Allows participants to distribute and track responsibilities. |

### Technical Architecture

ParchApp works across four main layers:

1. The frontend displays a visual calendar and highlights common free slots.
2. The interface layer receives user actions and sends API requests.
3. The backend calculates availability, recommendations, votes and confirmations.
4. The data layer stores users, activities, responses, preferences and availability information.

The application can integrate with Google Calendar, Outlook, university portals, Maps APIs and public transportation data.

Calendar synchronization stores only free and busy blocks. Event titles, locations and participants are not stored.

## 1.3 Value Proposition

> ParchApp turns group coordination from a long negotiation into a structured and simple decision.

### Value for Participants

- See relevant activity information before accepting.
- Compare availability without exposing private calendar details.
- Know estimated travel time and transportation options.
- Receive fewer and better-timed notifications.
- Avoid double-booking caused by pending invitations.
- Respond quickly through Join or Can't make it actions.

### Value for Organizers

- Avoid manually comparing several calendars.
- Reduce the time required to create an activity.
- Track participant responses in one place.
- Avoid repeatedly asking people to confirm.
- Use automatic recommendations and reminders.
- Distribute activity-related tasks among participants.

### Advantages Over Existing Alternatives

| Alternative | Limitation |
|---|---|
| WhatsApp groups | Information becomes buried and there is no structured coordination process. |
| Shared Google Calendar | Requires manual maintenance and can expose private event details. |
| Doodle or When2meet | Availability must be entered manually for every activity. |
| Spreadsheets | They require constant maintenance and become outdated quickly. |

## 1.4 Revenue Model

ParchApp follows a B2B2C and freemium revenue model.

The core application remains free for students. Revenue is generated through premium features, organization accounts, aggregated insights and contextual partnerships.

### ParchApp Plus

The free version includes the features required to coordinate activities. The Plus version adds:

- Multiple calendar accounts.
- Availability beyond eight weeks.
- Recurring activity templates.
- Advanced availability preferences.
- Personal coordination statistics.

### Organization Accounts

Student organizations, clubs, sports teams and academic programs can pay for:

- Multi-group dashboards.
- Recurring event management.
- Attendance history.
- Exportable reports.
- Branded event pages.
- Role-based coordination.

### Aggregated Insights

ParchApp can provide anonymized and aggregated information to universities and campus service providers, such as:

- Time periods with the highest concentration of activities.
- Campus zones with higher activity demand.
- Transport modes and areas associated with cancellations.

These reports must use minimum-count thresholds and must not expose individual users or personal calendar information.

### Contextual Partnerships

Venues and activity providers can publish clearly identified sponsored offers, such as:

- Restaurants.
- Cinemas.
- Bowling alleys.
- Sports centers.
- Workshops.
- Cultural activities.

Sponsored recommendations must be relevant to the group's selected time, location and activity preferences.

### Privacy and Monetization

ParchApp does not sell individual calendar or behavioral information.

- Personal calendar contents are not sold.
- Individual schedules are not transferred to third parties.
- Calendar event titles and locations are not stored.
- Businesses do not receive personal user information.
- Aggregated analytics must follow privacy, consent and anonymization principles.
- Users must be informed about data collection and aggregation.

## 1.5 North Star Metric

### Successfully Confirmed Group Activities per Month

The North Star Metric is the number of group activities that reach a confirmed state through ParchApp each month.

This metric represents the main value delivered by the application: helping a group move from uncertainty to an agreed plan.

### Input Metrics

- Activity confirmation rate.
- Average time to confirmation.
- Participant response rate.
- Number of returning groups.
- Percentage of recommended time slots accepted without modification.
- Average number of reminders per confirmed activity.

# 2. Problem, Alternative and Solution Hypotheses

## 2.1 Group Event Participant

| Problem | Alternative | Solution |
|---|---|---|
| I struggle to find a common free time slot for group activities with my peers. | I send messages back and forth in group chats. I manually compare individual calendars. | An automated scheduling assistant that compares member availability and suggests optimal time slots. |
| I often miss event updates or forget to confirm my attendance on time. | I rely on manual reminders. I search through long chat histories. | An automated notification system with RSVP tracking and smart push alerts. |

## 2.2 Group or Event Organizer

| Problem | Alternative | Solution |
|---|---|---|
| Organizers waste time asking members to confirm their attendance. | They call or message participants individually. They use notes or spreadsheets. | A centralized dashboard with response statuses and automated reminders. |
| It is difficult to balance group budget preferences when selecting venues. | The group debates prices in chat. The organizer creates external polls. | Voting with price filters and estimated total costs. |

## 2.3 Calendar and Energy Mismatch

| Problem | Alternative | Solution |
|---|---|---|
| A free calendar slot does not always mean that I have enough energy or willingness to participate. | I explain my restrictions repeatedly. I create artificial busy blocks. | Availability preferences that consider preferred hours, minimum notice and maximum travel time. |
| I receive invitations from different groups and may accept overlapping activities. | I create provisional calendar events manually. I search through different chats. | A pending-invitations view that reserves proposed slots and warns about conflicts. |

## 2.4 Transportation and Inclusion

| Problem | Alternative | Solution |
|---|---|---|
| Some members cannot reach the selected venue because of transportation limitations. | I ask individually who has a car or needs transportation. I select a central location without enough information. | A location view that estimates travel time and transport options for each participant. |
| Students avoid sharing their calendars because private events may be exposed. | They provide vague availability information. They send cropped calendar screenshots. | A comparison view that displays only free and busy blocks. |

## 2.5 Variable Availability and Task Management

| Problem | Alternative | Solution |
|---|---|---|
| My schedule changes frequently, making it difficult to keep my availability updated. | I report every change in the group chat. I check my calendar before every activity. | A dynamic calendar that updates availability and notifies the group about changes. |
| Group tasks are not clearly distributed, causing responsibilities to be forgotten. | Responsibilities are assigned in chat. The group uses external lists or documents. | A centralized dashboard for tasks, responsible members, deadlines and progress. |

## 2.6 Schedule-Bound Organizer

| Problem | Alternative | Solution |
|---|---|---|
| I schedule only the activity start time, so transport and preparation time remain invisible. | I estimate extra time mentally. I accept arriving late or rushing. | A planning tool that adds estimated transport and preparation time. |
| When my schedule changes, the group only finds out after I am late. | I apologize after the fact. I say nothing and hope nobody notices. | An automatic running-behind status that notifies the group. |

## 2.7 Stranded Participant

| Problem | Alternative | Solution |
|---|---|---|
| When a friend cancels shortly before an activity, I am left with an empty time block. | I accept the lost time. I contact other friends one by one. | A replacement-plan feature that finds available friends in the same time slot. |
| My calendar does not communicate with my friends' calendars. | I manually share my availability every time. | A privacy-safe group availability view that maintains overlapping free time. |

# 3. Context Canvas

[View Context Canvas in Miro](https://miro.com/app/board/uXjVHuQEt7Q=/?share_link_id=433059784090)

![Context Canvas](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS4/context.png)

## Demographic Trends

University students in Bogotá frequently commute from surrounding municipalities such as Chía, Cajicá, Soacha and La Calera. Many journeys take more than one hour each way.

The target population is smartphone-first, uses WhatsApp frequently and is sensitive to transportation and activity costs.

## Rules and Regulations

- Ley 1581 de 2012 regulates personal data processing in Colombia.
- Calendar and location information must be managed with explicit consent.
- Users must be able to know, update and delete their data.
- Google Calendar and Microsoft Graph APIs impose restrictions on the use of synchronized information.
- University policies apply to academic portal integrations.
- App stores require clear explanations of data collection and permissions.

## Economy and Environment

Students consider transportation and activity costs before accepting a plan. Bogotá traffic, public transportation capacity and pico y placa restrictions affect the feasibility of activities.

Shared transportation can reduce costs and contribute to lower environmental impact.

## Technology Trends

- High smartphone adoption.
- Frequent use of digital calendars.
- Availability of calendar, maps and transportation APIs.
- Increasing familiarity with recommendation assistants.
- Growing concern about privacy and application permissions.

## Customer Needs

- View shared availability without exposing private event details.
- Reach decisions faster.
- Distribute the organizer's workload.
- Know transportation and parking information before accepting.
- Understand costs before confirming.
- Receive useful reminders without notification overload.
- Trust the application with calendar access.

## Uncertainties

- The percentage of a group that must join before ParchApp becomes more useful than WhatsApp.
- The percentage of users who will authorize calendar access.
- Whether groups will continue using a dedicated application.
- Whether personal calendars accurately reflect real availability.
- Willingness to pay in a price-sensitive segment.
- Institutional demand for aggregated insights.

## Competition

| Category | Examples | Limitation |
|---|---|---|
| Direct | When2meet, Doodle, Rallly | No persistent groups, transport context or privacy-focused availability. |
| Adjacent | Google Calendar, Outlook, Calendly | Mainly designed for individual or professional scheduling. |
| Incumbent by default | WhatsApp | Universal and free, but without structured coordination. |
| Potential entrant | Calendar or messaging platforms | Could introduce group availability features. |

# 4. Personas

## 4.1 Tomas

![Persona 1](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona1.png)

Tomas usually receives invitations instead of creating plans. His main challenge is deciding whether he can realistically commit without creating conflicts or disappointing the group later.

He needs clear information about the time, location, transportation and status of an activity. He values quick responses and wants to maintain control over his personal schedule.

## 4.2 Mariana

![Persona 2](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona2.png)

Mariana is a university student with a demanding academic schedule. She values spending time with friends but must balance social activities with classes and personal responsibilities.

She needs coordination to require less effort, provide enough context in advance and help her make confident participation decisions.

## 4.3 Felipe Rojas

![Persona 3](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/Persona%20TemplateGabriel%20Pinto.png)

Felipe is an organized university student who manages his own schedule effectively but struggles with other people's changing availability.

He relies on digital calendars and messaging applications. He values solutions that reduce repetitive coordination, identify shared free periods and minimize last-minute cancellations.

## 4.4 Camila Torres, Analytics Persona

![Analytics Persona](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS4/PersonaAnalitica.jpeg)

Camila is a Product Manager focused on ParchApp's performance and user behavior.

Her objectives are:

- Analyze feature engagement.
- Identify the causes of last-minute cancellations.
- Measure recommendation quality.
- Monitor response times and system reliability.
- Improve the product using data.
- Protect user privacy while using analytics.

# 5. Empathy Maps

## 5.1 Laura

![Empathy Map Laura](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapJuanDavid.png)

### Thinks

- Planning should not depend on one person.
- The group may cancel after she has done all the work.
- She needs to consider budgets, transportation and schedules.

### Sees

- Chaotic WhatsApp conversations.
- Buried information and repeated questions.
- Different calendars and transportation limitations.

### Feels

- Stress and frustration.
- Responsibility for making the plan work.
- Fatigue from being the group organizer.

### Does

- Researches venues and prices.
- Compares schedules manually.
- Contacts people individually.
- Sends reminders and summaries.

### Related Problems

- Organizer burden.
- Fragmented communication.
- Schedule conflicts.
- Transportation uncertainty.

## 5.2 Mariana

![Empathy Map Mariana](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Empathy%20map%20gabriel%20polania.png)

### Thinks

- She wants to spend time with friends.
- Her academic responsibilities must remain a priority.
- Plans should be proposed with enough notice.

### Sees

- Conflicting schedules.
- Changes in commitments.
- Long conversations before reaching a decision.

### Feels

- Frustration when coordination takes too long.
- Uncertainty about whether she can participate.
- Disappointment when plans are cancelled.

### Does

- Checks her calendar.
- Negotiates possible times.
- Responds to invitations when she has enough information.

### Related Problems

- Academic and social schedule conflicts.
- Insufficient advance notice.
- Slow group decisions.

## 5.3 David

![Empathy Map David](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapDavidPer.png)

### Thinks

- Planning ahead makes activities easier.
- Everyone's responsibilities should be considered.
- Clear information reduces uncertainty.

### Sees

- Different schedules and responsibilities.
- The benefits of having a clear plan.
- The consequences of unclear communication.

### Feels

- More comfortable when information is available.
- Motivated when everyone is included.
- Positive when the group reaches an agreement.

### Does

- Plans activities in advance.
- Reviews schedules and responsibilities.
- Participates when the information is clear.

### Related Problems

- Lack of planning.
- Incomplete activity information.
- Exclusion of members.

## 5.4 Felipe

![Empathy Map Felipe](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/Empathy_Map_Jhon_Vega.png)

### Thinks

- He is responsible when a plan fails.
- His friends may be disappointed.
- Everyone's schedules should match before confirming.

### Sees

- Constantly changing schedules.
- Last-minute cancellations.
- Plans being managed inside the same chat.

### Feels

- Frustration and guilt.
- Stress when activities are not confirmed.
- Happiness when everyone's availability matches.

### Does

- Creates reminders.
- Keeps his phone available for group messages.
- Goes alone or postpones an activity when someone cancels.

### Related Problems

- Last-minute cancellations.
- Organizer responsibility.
- Lack of reliable confirmation.

## 5.5 Laura and Transportation

![Empathy Map Transportation](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathymapTatianaPerez.png)

### Thinks

- Everyone should have a realistic way to reach the venue.
- The price and location must work for the group.
- Members without a car should not be excluded.

### Sees

- Different transportation options.
- Long travel times.
- Venue and price comparisons.

### Feels

- Anxiety about excluding someone.
- Stress from comparing alternatives.
- Responsibility for making the plan accessible.

### Does

- Asks who has a car.
- Searches for venues and prices.
- Compares transportation options.

### Related Problems

- Transportation barriers.
- Budget uncertainty.
- Inclusion problems.

## 5.6 Commuting Student

![Empathy Map Commuting Student](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS3/images/EmpathyMapGabrielPinto.png)

### Thinks

- Being technically free does not mean being able to attend.
- Traffic and distance may make a plan impractical.
- Transportation should be considered before confirming.

### Sees

- Traffic conditions.
- Long commuting distances.
- Differences between car and public transportation.

### Feels

- Uncertainty about arriving on time.
- Frustration when travel makes participation difficult.
- Concern about cancelling at the last minute.

### Does

- Calculates travel time.
- Checks transportation options.
- Decides whether the activity is realistic.

### Related Problems

- Transportation uncertainty.
- Late cancellations.
- Difference between calendar availability and real availability.

# 6. Business Questions

## Type 1: App Telemetry

### BQ1

What is the average and 95th-percentile response time of the availability engine when calculating common time slots, segmented by group size and calendar density?

This measures the performance of one of ParchApp's core components and helps identify whether the system requires optimization, caching or group-size limits.

### BQ2

What proportion of Calendar API synchronization attempts fail or time out, broken down by provider, network type and time of day?

This helps identify synchronization problems and determine whether failures are related to the provider, the network or the application.

## Type 2: Direct User Experience Improvement

### BQ3

What percentage of the time slots suggested by the recommendation engine are accepted by the organizer without modification, and how does this vary by advance notice?

This measures whether the recommended slots match the real preferences of groups.

### BQ4

How often are activity invitations accepted when one or more participants are marked as busy during the proposed time slot?

This determines whether busy blocks should always be treated as strict restrictions or whether they can sometimes be treated as soft constraints.

### BQ5

How does the time required for all participants to respond to an invitation vary by group size, and at what group size does the median time to quorum exceed 24 hours?

This helps determine how group size affects coordination and when reminder or quorum strategies must change.

### BQ6

At what interval after an invitation is sent are pending participants most likely to respond to a reminder, and what is the marginal response rate of the second and third reminder?

This helps design a reminder strategy that improves response rates without creating notification overload.

## Type 3: Feature Analysis

### BQ7

At which step do users abandon the activity-creation flow: group selection, time selection, place selection, activity details or invitation dispatch?

This identifies friction in the creation process and indicates which screen should be simplified.

### BQ8

Which core coordination functionalities are used least frequently, and what percentage of completed activities do not use them?

This helps determine whether features should be redesigned, made more visible or removed.

### BQ9

What percentage of activities use the travel-time and parking view before confirmation, and how does confirmed attendance differ between activities where it was consulted and activities where it was not?

This measures whether transportation information affects participation.

### BQ10

What proportion of groups connect an external calendar, which provider do they select and how does recommendation quality differ between fully synchronized and partially synchronized groups?

This measures adoption of calendar synchronization and the effect of incomplete data.

## Type 4: Benefits from Data

### BQ11

Which time periods and campus zones concentrate the highest number of confirmed student activities in aggregate and anonymized form?

This could help universities, student organizations and campus services decide when and where to offer resources.

### BQ12

Which combinations of transport mode and origin zone are associated with the highest rate of last-minute cancellation?

This could help identify fragile routes and improve transportation-oriented features such as carpool matching.

## Type 5: Multiple Purposes

### BQ13

Which recommended time slots achieve the highest confirmation rate, and how can these patterns improve future recommendations for similar groups?

This combines recommendation evaluation, feature analysis and future model improvement.

### BQ14

How do notification volume and timing affect invitation response rate and app-uninstall or notification-disable rate?

This balances faster coordination with user retention and notification fatigue.

# 7. Visualization and Data Map

## 7.1 Data Sources

| ID | Source | Contents | Origin |
|---|---|---|---|
| DS1 | Users and Groups DB | Profiles, groups, group size, preferences and privacy settings | Internal |
| DS2 | Calendar and Availability DB | Free and busy blocks, synchronization timestamps, provider and calendar density | Internal |
| DS3 | Activities DB | Activities, invitations, responses, locations, confirmation and cancellation status | Internal |
| DS4 | Recommendations DB | Suggested slots, ranking, scores, final selection and modification flag | Internal |
| DS5 | Interactions DB | Screen views, funnel events, feature usage and session context | Internal |
| DS6 | Notifications DB | Reminder timestamps, channels, delivery, opening, response and opt-out events | Internal |
| DS7 | System Logs DB | Request traces, response times, synchronization errors, network type, device and OS | Internal |
| DS8 | Campus Reference Layer | Building and zone directory and campus geometry | Public |
| DS9 | Transit Reference Layer | Routes, stops and schedules for public transportation | Public |

## 7.2 Mapping of Business Questions

| BQ | Data sources | Processing | Visualization |
|---|---|---|---|
| BQ1 | DS1, DS2, DS7 | Group latency by group size and calendar density | Grouped bar chart and time-series chart |
| BQ2 | DS2, DS7 | Failed synchronization attempts by provider, network and hour | Heatmap and line charts |
| BQ3 | DS3, DS4 | Accepted, modified and rejected recommendations by lead time | Stacked bar chart |
| BQ4 | DS2, DS3 | Acceptance rate with and without busy participants | Paired bar chart |
| BQ5 | DS1, DS3 | Time from invitation to last response by group size | Box plot |
| BQ6 | DS3, DS6 | Response rate and marginal reminder effect | Response curve and bar chart |
| BQ7 | DS3, DS5 | Funnel counts and abandonment by creation step | Funnel chart |
| BQ8 | DS3, DS5 | Feature usage and completed activities without each feature | Horizontal bar chart |
| BQ9 | DS3, DS5 | Transport-view consultation and attendance comparison | Gauge and paired bar chart |
| BQ10 | DS1, DS2, DS4 | Synchronization completeness and recommendation quality | Stacked bar and line chart |
| BQ11 | DS3, DS8 | Confirmed activities by zone and time, with minimum-count suppression | Campus map and time slider |
| BQ12 | DS3, DS5, DS9 | Cancellations by origin zone and transport mode | Heatmap and ranked bar chart |
| BQ13 | DS1, DS3, DS4 | Confirmation rate by recommendation rank and group profile | Faceted chart and model comparison |
| BQ14 | DS1, DS5, DS6 | Notification volume and timing compared with response and opt-out rates | Dual-axis chart |

![Visualization Data Map](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/Sprint-1/Evidence/VDM.png)

## 7.3 Privacy Constraints

- Only free and busy blocks are stored.
- Event titles, locations and participants are not stored.
- Individual calendars are not shared with third parties.
- Business reports use aggregated and anonymized information.
- Results below a minimum group-count threshold are hidden.
- Users must be informed about analytics and aggregation.
- Users must be able to opt out of aggregated analytics.

# 8. Functional Scenarios

## FS1: Connect a Calendar

| Element | Description |
|---|---|
| User action | The user connects Google Calendar during onboarding and grants free and busy access. |
| System response | The system imports free and busy blocks for eight weeks, discards event details and creates a background synchronization job. |
| Execution context | First launch with an active Google account and internet connection. |

## FS2: Add Availability Manually

| Element | Description |
|---|---|
| User action | The user creates recurring free blocks using a weekly availability grid. |
| System response | The system saves the availability template and includes the user in future calculations. |
| Execution context | The user declined calendar access or does not have a connected calendar. |

## FS3: Compare Schedules

| Element | Description |
|---|---|
| User action | The user selects a friend and chooses Compare schedules. |
| System response | The system displays overlapping free periods and anonymous busy blocks. |
| Execution context | Both users have declared or synchronized availability. |

## FS4: Generate Group Time Slots

| Element | Description |
|---|---|
| User action | An organizer selects a group and requests possible times for a two-hour activity. |
| System response | The system calculates and ranks common slots using availability and user preferences. |
| Execution context | Group members have synchronized availability. |

## FS5: Create an Activity

| Element | Description |
|---|---|
| User action | The organizer selects a time, adds the activity information and taps Create. |
| System response | The system creates the activity, generates invitations and displays the response tracker. |
| Execution context | The organizer has an active internet connection. |

## FS6: Respond to an Invitation

| Element | Description |
|---|---|
| User action | An invited participant taps Join or Can't make it. |
| System response | The system stores the response, updates the organizer and cancels pending reminders. |
| Execution context | The participant may respond from a mobile device or notification. |

## FS7: Confirm an Activity

| Element | Description |
|---|---|
| User action | The required number of participants accepts the invitation. |
| System response | The system changes the activity to Confirmed, locks its information and notifies participants. |
| Execution context | The group quorum was configured previously. |

## FS8: Propose Another Time

| Element | Description |
|---|---|
| User action | The organizer requests another time after the activity fails to reach quorum. |
| System response | The system calculates alternative slots and sends a new invitation round. |
| Execution context | The response window closed or one or more participants declined. |

## FS9: Consult Transportation Information

| Element | Description |
|---|---|
| User action | A participant opens the venue information before responding. |
| System response | The system displays travel time, transportation alternatives and parking information. |
| Execution context | The participant has a declared origin zone and transport preference. |

## FS10: Receive a Reminder

| Element | Description |
|---|---|
| User action | A participant does not respond before the reminder interval. |
| System response | The system sends a reminder with Join and Can't make it actions and records the event. |
| Execution context | The configured reminder limit has not been reached. |

## FS11: Detect a Conflict

| Element | Description |
|---|---|
| User action | A participant opens an invitation that overlaps a provisionally accepted activity. |
| System response | The system displays a conflict warning and prevents silent double-booking. |
| Execution context | The participant has invitations from multiple groups. |

## FS12: Assign a Task

| Element | Description |
|---|---|
| User action | The organizer creates a task, assigns it and sets a due date. |
| System response | The task appears on the shared board and the assigned participant receives one notification. |
| Execution context | The activity has been confirmed. |

# 9. Quality Scenarios

## QS1: Availability Calculation Under Load

| Element | Description |
|---|---|
| Quality attributes | Performance and scalability |
| App status and context | An organizer requests slots for a group of eight users. |
| Change in context | Concurrent requests increase to 500 per minute. |
| System reaction | The system returns results within two seconds at the 95th percentile or displays a recent cached result while calculating a new one. |

## QS2: Loss of Connectivity

| Element | Description |
|---|---|
| Quality attributes | Availability, reliability and offline operation |
| App status and context | A participant uses the application while commuting. |
| Change in context | The device loses connectivity for four minutes. |
| System reaction | Cached content remains available and responses are queued until the connection returns. |

## QS3: Calendar Provider Failure

| Element | Description |
|---|---|
| Quality attributes | Fault tolerance and graceful degradation |
| App status and context | Background calendar synchronization is active. |
| Change in context | A calendar provider returns server errors. |
| System reaction | The application uses exponential backoff and serves the last successful snapshot with its age. |

## QS4: Battery Consumption

| Element | Description |
|---|---|
| Quality attributes | Energy efficiency |
| App status and context | The application is in the background during the academic day. |
| Change in context | Battery level falls below 20 percent. |
| System reaction | Synchronization becomes less frequent and location-based calculations are paused. |

## QS5: Calendar Privacy

| Element | Description |
|---|---|
| Quality attributes | Confidentiality and privacy by design |
| App status and context | A user has private events in a connected calendar. |
| Change in context | Another participant compares schedules. |
| System reaction | Only anonymous busy blocks are displayed. Event titles, locations and participants cannot be retrieved. |

## QS6: Local Storage Management

| Element | Description |
|---|---|
| Quality attributes | Resource management and performance |
| App status and context | A user has extensive activity history and cached map information. |
| Change in context | Device storage becomes limited. |
| System reaction | Old map tiles, avatars and history are removed while upcoming activities and pending invitations remain available. |

## QS7: Concurrent Responses

| Element | Description |
|---|---|
| Quality attributes | Data consistency and concurrency correctness |
| App status and context | An activity needs one more acceptance to reach quorum. |
| Change in context | Two users accept almost simultaneously. |
| System reaction | The system performs one atomic confirmation and sends only one confirmation notification per participant. |

## QS8: Notification Volume

| Element | Description |
|---|---|
| Quality attributes | Usability and retention |
| App status and context | A user belongs to five active groups. |
| Change in context | More than fifteen notifications would be generated in one day. |
| System reaction | Non-urgent notifications are grouped into a digest and a daily limit is applied. |

## QS9: Maps Provider Delay

| Element | Description |
|---|---|
| Quality attributes | Responsiveness and graceful degradation |
| App status and context | A participant opens transportation information. |
| Change in context | The maps provider takes more than three seconds to respond. |
| System reaction | Basic venue information appears immediately, and a fallback distance estimate is displayed if necessary. |

## QS10: Campus-Wide Scaling

| Element | Description |
|---|---|
| Quality attributes | Scalability and modifiability |
| App status and context | The pilot has approximately 500 users. |
| Change in context | Adoption grows to 15,000 users. |
| System reaction | Slot calculation scales horizontally and analytics are processed in aggregated batches. |

## QS11: Session Integrity

| Element | Description |
|---|---|
| Quality attributes | Security and integrity |
| App status and context | A user has an active session on a personal phone. |
| Change in context | The phone is lost and the session is revoked from another device. |
| System reaction | Tokens are revoked server-side and stored calendar information is deleted when access is withdrawn. |

## QS12: Availability Grid Responsiveness

| Element | Description |
|---|---|
| Quality attributes | Usability, performance and multithreading |
| App status and context | A user views four weeks of availability for six participants. |
| Change in context | The user scrolls while synchronization updates local data. |
| System reaction | Calculations run outside the main thread and new data is applied when scrolling is idle. |

# 10. Design Process and Traceability

## 10.1 Research Process

The team used Human-Centered Design activities during the previous microsprints:

- Interviews with university students.
- What, How, Why and Who analysis.
- Journey Maps.
- Empathy Maps.
- Personas.
- Brainstorming.
- Innovation and Difficulty Matrix.
- Dot Voting.
- Low-fidelity prototypes.
- Functional and quality scenario definition.

## 10.2 From Observations to Insights

The research showed that the original problem was not only the difficulty of finding a free time slot.

The broader problem includes:

- Transportation limitations.
- Fatigue and energy levels.
- Budget restrictions.
- Information buried in chats.
- Repetitive coordination.
- Last-minute changes.
- Lack of privacy in calendar sharing.
- Organizer overload.

## 10.3 From Insights to Design Opportunities

| Insight | Design opportunity |
|---|---|
| Students cannot easily compare availability. | Create a privacy-preserving availability engine. |
| Group information is fragmented. | Centralize invitations, responses and activity details. |
| Organizers repeatedly request confirmations. | Add automatic reminders and response tracking. |
| Transportation affects participation. | Display travel and parking information before confirmation. |
| Plans are cancelled after late changes. | Add pending invitations, conflict warnings and dynamic availability. |
| Responsibilities are unclear. | Add a shared task board. |

## 10.4 Ideation Process

The team generated multiple alternatives without initially evaluating feasibility. The ideas were then organized according to innovation and implementation difficulty.

### Rational Choice

- Shared Google Calendars.
- WhatsApp polls.
- Fixed weekly meeting times.

### Most Likely to Delight

- Mobile availability comparison.
- Carpool matching.
- Automatic confirmation.
- Privacy-safe calendar synchronization.
- Shared task management.

### Long Shot

- Autonomous negotiation between calendars.
- Predictive parking systems.
- Direct university schedule integration.

### Unfeasible or Impossible

- Physical campus touchscreens.
- Manual location check-ins.
- Rigid recurring meeting slots.

## 10.5 Innovation and Difficulty Matrix

![Innovation and Difficulty Matrix](https://github.com/user-attachments/assets/dd0e75b0-6696-4ef7-90f3-0e13047d6895)

## 10.6 Dot Voting and Final Selection

The team used Dot Voting to prioritize ideas according to:

- User impact.
- Implementation feasibility.
- Alignment with research findings.
- Contribution to the main coordination problem.

The selected features were:

1. Privacy-preserving calendar synchronization.
2. Automatic comparison of group availability.
3. Quick voting and automatic confirmation.
4. Agent-assisted activity creation.
5. Transportation and location information.
6. Shared activity tasks and responsibilities.

## 10.7 Selected Features

### Centralized Calendar Integration

Aggregates availability from university calendars, Google Calendar and Outlook while exposing only free and busy periods.

### Smart Group Scheduler

Analyzes participant availability and preferences to recommend suitable meeting times.

### Peer Matching and Study Groups

Matches students according to shared courses, commuting schedules and availability.

### Shared Kanban and Status Tracker

Allows groups to assign tasks and view statuses such as In Transit, On Campus and Busy.

## 10.8 Artifact Traceability

| Research artifact | Design decision |
|---|---|
| Interviews | Identified scheduling conflicts, organizer burden and transportation problems. |
| Journey Maps | Showed communication overload and last-minute cancellations. |
| Empathy Maps | Revealed stress, fatigue, privacy concerns and inclusion problems. |
| Personas | Defined participant and organizer needs. |
| PAS hypotheses | Connected user problems with possible solutions. |
| Innovation Matrix | Organized ideas according to feasibility and innovation. |
| Dot Voting | Selected the features with the highest group value. |
| Context Canvas | Defined the external context, constraints and uncertainties. |
| Business Questions | Defined how product data could support future decisions. |
| VD Map | Connected business questions with internal and public data sources. |
| Functional scenarios | Defined expected user actions and system responses. |
| Quality scenarios | Defined reliability, privacy, performance and scalability expectations. |

## Related Artifacts

- [Journey Map 1](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS2/Images/Journey%20Map.jpg)
- [Journey Map 2](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS2/Images/Journey_Map_2.jpg)
- [Brainstorming](https://raw.githubusercontent.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/main/micro-sprints/MS2/Images/brainstorming.jpg)
- [Prototype draft](https://github.com/CONSTR-APLICACIONES-MOVILES/Sprint-1/blob/main/micro-sprints/MS3/images/draftv1.1.jpeg)
- [Process visualization in Stitch](https://stitch.withgoogle.com/preview/13205330131433451771?node-id=a18a8e86fde44be18e7779d664ee672e)