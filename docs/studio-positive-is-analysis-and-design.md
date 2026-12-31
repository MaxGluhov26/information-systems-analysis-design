# Studio Positive: Information System Analysis and Design

Course project, Analysis and Design of Information Systems, Ben-Gurion University of the Negev (2025).
Team course project, five-stage deliverable: current-state analysis, requirements, system analysis (use cases and wireframes), system design (class, state and sequence diagrams).

**Organization studied:** Studio Positive, the student-union fitness studio on the Beer Sheva campus (group classes in pilates, yoga, spinning, functional training and more, with hundreds of students, staff and outside customers).

**Diagrams:** every diagram is a browser-viewable SVG with its editable source next to it (`.bpmn` or `.puml`). The UI wireframes are a single HTML page: [`wireframes/index.html`](../wireframes/index.html).

---

## Contents

1. [Current state](#1-current-state)
2. [Business problems and proposed solutions](#2-business-problems-and-proposed-solutions)
3. [Fact finding](#3-fact-finding-interviews-and-surveys)
4. [As-is business process models (BPMN)](#4-as-is-business-process-models-bpmn)
5. [Requirements](#5-requirements)
6. [System analysis: actors and use cases](#6-system-analysis-actors-and-use-cases)
7. [User interface wireframes](#7-user-interface-wireframes)
8. [System design: class, state and sequence models](#8-system-design)
9. [Requirements traceability](#9-requirements-traceability)
10. [Added after the course](#10-added-after-the-course)

---

## 1. Current state

### 1.1 The organization

Studio Positive operates inside the student union. It offers a wide range of group classes, serves hundreds of students, academic staff and outside customers, and runs dozens of classes a week across several halls. The team is a studio manager, an assistant manager, receptionists and professional coaches (many of them students). The studio's goal is accessible, high-quality sport for the university community, with flexible employment for the students who work there.

### 1.2 Existing information systems

| System | Purpose | Main users |
|---|---|---|
| **Arbox** | Member, class and membership management: registration, cancellations, check-in, payroll reports. Also a leads board (status, follow-up tasks) and a customer mobile app for booking and managing a membership. | Receptionists, assistant manager, customers |
| **Monday.com** | Operational tasks and processes: purchasing, lead intake forms, onboarding forms, day-to-day receptionist tasks. Items are boards with statuses, dates and owners. | Studio and union staff |
| **Upgrade 360** | WhatsApp automation platform. Sends automatic messages in the lead process (call scheduling, reminders, win-back of lost leads) and occasional announcements to customers. | Assistant manager |
| Excel, WhatsApp, e-mail | Glue between the systems: shift schedules, coach payroll sheets, ad-hoc coordination. | Everyone |

The infrastructure is the studio on campus (several halls and a management office).

### 1.3 Core business processes

**Customer service**

* *Creating a new user:* after a sales call the receptionist sends a WhatsApp message with a link to the online shop and the timetable. The customer buys a trial class or a membership, receives an Arbox e-mail to create a password, downloads the app, signs a health declaration and the studio regulations, and can then book classes alone.
* *New leads:* a lead arrives by form, WhatsApp, e-mail or Instagram. Form leads are keyed into Arbox by the assistant manager. Upgrade 360 sends an automatic message to schedule a sales call; the receptionist calls, sends a summary with purchase links, and updates the lead status. A lead who does not answer two messages over two days is marked "lost", and a later automation checks if interest remains.
* *Cancelling, freezing or upgrading a membership:* the customer asks; for reserve duty or illness a document is required. The manager checks the request against the policy and billing dates, calculates any refund or charge by hand, makes the change in Arbox, and creates a task for the receptionist to call the customer for payment details.

**Human resources**

* *Recruiting:* the studio manager and the union HR manager draft a job ad, a designer lays it out, and it is published on the union site and social media. Candidates apply through a Monday.com form; HR screens, the studio manager interviews, and the chosen candidate gets onboarding forms (Form 101, contract).
* *Weekly shift schedule:* each week the assistant manager opens a form where receptionists state when they cannot work, builds the schedule, resolves gaps, gets the manager's approval and publishes it to WhatsApp and Monday.com; a copy is kept in a history sheet for payroll.
* *Coach payroll (self-employed coaches):* the assistant manager collects invoices, checks the class counts in Arbox, enters the numbers in a per-coach Excel sheet by class type (50 or 90 minutes), compares with the invoice and sends a summary to finance.

**Operations and logistics**

* *Purchasing equipment and services:* a broken item is checked by a technician; if it cannot be fixed the assistant manager collects price quotes (one to three, by amount), fills in a purchase form, and sends it through the manager, finance and two authorized signers. The order is placed only after the signed form is back.
* *Consumables inventory:* a Monday.com form is updated whenever staff take an item; a monthly count updates it, and low stock is flagged in color.
* *Internal systems administration:* the manager maintains Arbox, Monday.com and Upgrade 360, opens users, sets permissions and manages automations.

---

## 2. Business problems and proposed solutions

The table separates the **root cause** (what is broken in how the studio works) from the **business problem** (the effect on the organization).

| # | Root cause | Business problem | Raised by | Proposed solution |
|---|---|---|---|---|
| 1 | The studio moved from punch cards to standing-order memberships, with no mechanism that gives customers flexibility and transparency. Freezing, cancelling and changing a plan are slow and need the manager. Customers cannot see how many entries they have left. | Customer churn, damaged customer experience | Customers | A customer personal area for freezing, cancelling and changing a plan. It checks eligibility against the regulations and shows remaining entries and the refund or extra charge. |
| 2 | The sign-up form lands in Monday.com and is copied by hand to the Arbox leads board. Some messages are sent by hand instead of on a timer (for example a reminder after 3 days). After a purchase the lead's status is not updated and the lead stays on the board. | Wasted staff time, leads fall through the cracks, lost revenue | Assistant manager | A lead management interface: automatic intake of sign-up forms, status change with one click, scheduled follow-up messages, automatic detection of a purchase that updates the status and removes the lead. |
| 3 | The start date of a membership sets the payment day, but entries renew on the 1st of each month. | A perceived unfairness in pricing, damaged customer experience | Manager | Proportional billing so that the charge reflects actual use. |
| 4 | No mechanism computes refunds or entry offsets on a freeze or cancellation. The manager does it by hand from a policy that is not available in a technology-friendly form. | Manager time, calculation errors, disputes | Manager | An automatic process that calculates the refund and the entries to offset. |
| 5 | Registration has many steps (purchase, e-mail, user creation, app download, signing forms) that are not shown clearly. | Prospects abandon registration, lost revenue | Manager | An intuitive landing page and a companion WhatsApp bot that guide the customer step by step and let the studio track completion. |
| 6 | Onboarding needs two separate forms, one from the studio manager and one from the union, with no shared fields. | Duplicate work, data errors, slower hiring | Union HR manager | One integrated form with role-based permissions. |
| 7 | The customer feedback bot has one open question. Answers are not scored or analysed, and some are about marketing, not operations. | No quantitative measurement of customer satisfaction | Front desk | A built-in bot with an open question routed to the social media manager and a closed 1-5 rating question collected for quantitative analysis. |
| 8 | Receptionists get no incentive for a successful sales call or for retaining customers. | Fewer purchases after sales calls, weaker retention | Front desk | A target-based reward model. |
| 9 | There is no self check-in and no way to recognize a customer (barcode or photo) at the entrance, so staff identify people by hand. | Slow entrance, lower service level | Front desk | A customer recognition mechanism by photo or personal code scan. |
| 10 | Nothing verifies that a trainee is a union member before a member discount is given. | Discounts granted without eligibility | Manager | An automatic membership check during registration. |
| 11 | The audience is mostly students who change their schedule every semester, and there is no incentive for long-term commitment. | Low retention beyond one semester | Manager | A loyalty tier for customers subscribed for over six months, with benefits and offers. |

### Proposed system (scope)

1. **Leads and sales:** central intake from forms, Instagram, WhatsApp and the website; call logging; automatic reminders; automatic conversion to an active customer.
2. **Memberships and payments:** dynamic management. Freeze, cancel and upgrade are done by the customer, with automatic refunds by actual entries and the join date.
3. **Personal area and customer experience:** current membership data, requests, remaining entries and personal contact with coaches. Reservists get special treatment and exemptions.
4. **Weekly shift schedules:** submitting constraints and building the schedule.
5. **Class quality and analysis:** a feedback request after every class, rating analysis, identification of low-rated classes, and attendance cross-checked with satisfaction.

---

## 3. Fact finding: interviews and surveys

### 3.1 Interviews

* **Studio manager (two interviews).** Her responsibilities cover customer service, purchasing, administration of Arbox and Monday.com, the receptionist team and its shifts, coach payroll (independent and employed) and coordination with finance, the accounting office and suppliers. Her main complaints: a four-party purchasing process in which everything stops when she is out of the office; a Monday.com to Arbox link that does not carry lead details automatically; WhatsApp automations that cannot always be customized; information scattered across e-mail and WhatsApp; and a strong wish for self check-in with a barcode, which is blocked by poor internet in the hall. She also described how paid social campaigns could not be targeted at university students.
* **Union HR manager.** She runs recruiting and onboarding for the studio (ads, screening, interview scheduling, onboarding forms, contracts, employment dates). Hiring happens all year because turnover among receptionists is high. The main issues are the two separate onboarding forms with no integration, a privacy limit on sharing form data with the studio manager, and the lack of a scheduling tool for interviews. Her suggestions: one form with role-based permissions, an onboarding management system with a friendly interface for both parties, and a shared calendar for interviews.

### 3.2 Surveys

Three surveys were distributed: receptionists (7 answers), coaches (8) and customers (15).

![Survey results: average rating by group](figures/survey-results.svg)

Ratings are on a 1 to 5 scale and the samples are small.

* **Receptionists** are happy with Arbox and Monday.com (4.14) but find new-lead handling (2.86) and reporting shift changes (2.86) unclear, and rate the idea of doing sales calls as part of the job lowest (2.43). Open answers say they are not rewarded for sales or retention, and complain about membership cancellations and freezes (remaining entries, proportional billing).
* **Coaches** praise the automatic reminders and class booking in the app. They want to add personal notes for trainees (for example difficulty level), more attendance data, and better notice of last-minute cancellations and registrations.
* **Customers** are satisfied with Arbox (4.20) and with how easy it is to reach the studio, but less so with buying a membership and creating a user (3.87) and with freezing (3.27). Open answers ask for punch cards back, easier cancel and freeze inside the app, clearer late-cancellation fees, and class listings that show which classes are weekly.

---

## 4. As-is business process models (BPMN)

Three processes were modelled in BPMN 2.0: handling a new lead, recruiting a new employee, and buying new equipment.

**Modelling conventions used in all three diagrams**

* One pool per organization or participant, with lanes for roles inside it.
* Message flows (dashed with arrowheads) only **between** pools; sequence flows only inside a pool.
* Every form is shown as a data object, and each database or board read or write as a data store association, with the arrow pointing in the direction of the data flow.
* A participant that waits is modelled with an intermediate catching event and the message that releases it.
* Rejection paths and waiting time limits were added after the course, and are marked with a note in the diagrams.

### 4.1 New lead

[`diagrams/bpmn/01-bpmn-lead-handling.svg`](../diagrams/bpmn/01-bpmn-lead-handling.svg) · source: [`.bpmn`](../diagrams/bpmn/01-bpmn-lead-handling.bpmn)

![BPMN: handling a new lead](../diagrams/bpmn/01-bpmn-lead-handling.svg)

The lead chooses a channel. Form leads reach the assistant manager through Monday.com; social-media leads reach the digital manager, who forwards them to the front desk. The front desk pulls new leads from the Arbox leads board, sends an automatic WhatsApp message, and calls. An unanswered lead is rescheduled once and then closed as lost. After the call the receptionist sends a summary with purchase links, checks Arbox for a purchase, and either converts the lead (updating the customer record and removing the lead from the board) or sends a reminder after three days.

### 4.2 Recruiting a new employee

[`diagrams/bpmn/02-bpmn-recruitment.svg`](../diagrams/bpmn/02-bpmn-recruitment.svg) · source: [`.bpmn`](../diagrams/bpmn/02-bpmn-recruitment.bpmn)

![BPMN: recruiting a new employee](../diagrams/bpmn/02-bpmn-recruitment.svg)

The studio manager sends a hiring request to the union HR manager. Together they draft the ad, the designer lays it out, and HR publishes it. Candidates apply through the Monday.com form. After the application deadline the studio manager screens each application; the studio answers every candidate with an invitation or a rejection, which releases the candidate from waiting. Interviewees confirm a time, and after the last interview the studio manager records the decision and notifies the candidates and HR. HR then sends onboarding forms (Form 101, contract) to the selected candidate.

### 4.3 Buying new equipment

[`diagrams/bpmn/03-bpmn-equipment-purchase.svg`](../diagrams/bpmn/03-bpmn-equipment-purchase.svg) · source: [`.bpmn`](../diagrams/bpmn/03-bpmn-equipment-purchase.bpmn)

![BPMN: buying new equipment](../diagrams/bpmn/03-bpmn-equipment-purchase.svg)

The assistant manager asks the union technician to inspect the equipment. If it cannot be fixed she requests quotes from suppliers, one by one. **The supplier only replies with a quote or declines; it is the studio, not the supplier, that checks whether it has enough quotes and whether more suppliers remain.** The studio then fills in a purchase request, the manager checks and approves the budget line in Monday.com, and the form goes to the union finance department and two authorized signers. Only when the signed form returns does the assistant manager place the order. The invoice is recorded against the budget line and forwarded to finance for payment.

---

## 5. Requirements

Requirements are written as user stories (priority 1 is highest) and grouped under each story. Every functional requirement describes what the system does; every non-functional requirement describes a quality or a constraint.

### 5.1 Functional requirements

**US1 (priority 1)**: As a new trainee, I want to register for a membership through a simple, accessible process, so that I can start training without contacting staff by hand.

* FR1.1 The system shows a guided landing page that leads the customer step by step: choose a membership or a trial class, enter personal details (name, phone, e-mail), accept the regulations and the health declaration, pay, download the app and create a user.
* FR1.2 The system shows the registration progress in real time (completed and remaining steps), so that the customer sees what is still needed.
* FR1.3 The system includes a companion WhatsApp bot that sends an automatic message after each step, with explanations, reminders and answers to common questions.

**US2 (priority 1)**: As a current trainee, I want to manage my own membership (freeze, cancel, upgrade, downgrade), so that I can adapt it to changes in my life.

* FR2.1 The system lets the customer open a change form from the app. The form includes the customer, request type (freeze, cancel, upgrade, downgrade), effective date, reason, and an optional attachment (reserve duty or medical form).
* FR2.2 The system calculates the refund or the extra charge for the change and shows it to the customer before confirmation.
* FR2.3 The system redirects the customer to complete a payment independently.
* FR2.4 The system accepts a reserve duty form (Form 8 or Form 3010) and marks the customer as "Reservist".
* FR2.5 The system lets a customer marked "Reservist" freeze the membership with no limit on the number of times or the duration.

**US3 (priority 2)**: As a trainee, I want to see how many entries I have left, so that I can plan my participation over the month.

* FR3.1 On the customer's request, the system calculates the remaining entries for the current month and shows them in the app.
* FR3.2 The system shows the remaining entries the customer would have under another plan (upgraded or downgraded).
* FR3.3 If the customer has not used the membership at all by the 15th of the month, the system sends one push notification and one WhatsApp message that month, with the text: "Hi {name}, you have {n} entries waiting this month. Book a class: {link}."

**US4 (priority 3)**: As a trainee, I want to rate classes and coaches and suggest new classes, so that I can influence the services and improve my training.

* FR4.1 The system lets the trainee rate a class or a coach after attending, with a form of 1 to 5 stars and a free-text comment.
* FR4.2 The system presents the rating form within minutes of the end of the class (in the app or by WhatsApp). If there is no answer a reminder is sent after 2 hours, and the form expires after 24 hours.
* FR4.3 The system lets the trainee submit a suggestion for a class type or topic through an open form.

**US5 (priority 4)**: As a receptionist, I want new leads to enter the system automatically, so that I do not have to move data between systems.

* FR5.1 The system lets a person choose "I'm a new lead" in the main bot menu, right when the conversation opens.
* FR5.2 The system automatically creates a new lead card in the lead management system with the data collected by the bot.
* FR5.3 If essential data (for example an e-mail address) is missing, the system sends the lead an automatic message asking for it.

**US6 (priority 5)**: As a receptionist, I want the system to track each lead's purchase status automatically, so that I do not follow every lead by hand.

* FR6.1 The system detects a membership purchase by a lead and sets the status to "active customer".
* FR6.2 The system removes the lead's card from the leads board.
* FR6.3 The system sends the lead an automatic reminder 3 days after the sales call, if there was no purchase.
* FR6.4 The system logs every follow-up and send action with time and purchase details.

**US7 (priority 3)**: As a receptionist, I want the system to send recurring, common messages automatically, so that I can focus on complex requests.

* FR7.1 The system automatically sends a WhatsApp bot to a customer who contacts the studio. The bot offers a menu of common questions: plan types, prices, timetable, a trial class, and cancelling a membership.
* FR7.2 If the customer chooses "Other question", the system forwards the request to a receptionist for manual handling.

**US8 (priority 4)**: As the assistant manager, I want to collect constraints from the reception staff and build the weekly shift schedule, so that every shift is staffed.

* FR8.1 The system shows the assistant manager the constraints of every receptionist while building the schedule.
* FR8.2 The system lets receptionists submit constraints for the next schedule.
* FR8.3 The system limits the number of constraints each receptionist can submit.
* FR8.4 The system lets a receptionist appeal a shift in the published schedule, with a reason and an optional document.
* FR8.5 The system warns the assistant manager when an assignment conflicts with a constraint or when an employee has too few shifts, before the schedule is published.

**US9 (priority 3)**: As the studio manager, I want statistical reports based on customer ratings, so that I can find trends and repeated problems.

* FR9.1 The system lets the manager see the reports in several visual forms (bars, pie, line).
* FR9.2 The system lets the manager choose report filters (topic, time range, class, coach). A report cannot be created without at least one filter.

**US10 (priority 4)**: As a coach, I want to message my trainees through the system, so that I can stay in touch and encourage persistence.

* FR10.1 The system lets a coach send a message to the trainees registered for the coach's next class.
* FR10.2 The system lets trainees send questions to the coach before the class, delivered directly to the coach.
* FR10.3 The system shows the trainees' questions to the coach and lets the coach answer.
* FR10.4 The system lets the coach notify trainees of a replacement or cancellation.

**US11 (priority 3)**: As a coach, I want to stay informed and coordinate changes to my class schedule with the studio.

* FR11.1 The system cancels a class that no trainee has registered for 12 hours before it starts.
* FR11.2 The system lets a coach cancel a class according to the regulations. A cancellation less than 2 hours before the start is blocked and the coach is referred to management.

**US12 (priority 4)**: As the studio, I want to manage the entities the system relies on, so that the data it shows is correct.

* FR12.1 The system lets authorized staff create, read, update and delete **Customers**, **Coaches**, **Class sessions** and **Membership plans**. Entities that are used (for example a coach with upcoming classes) cannot be deleted before reassignment.

**Cross-cutting functional requirements**

* FR13.1 Every form validates its input and shows a clear error message next to the relevant field.
* FR13.2 Every phone number entered is validated to a standard Israeli format (10 digits and a valid prefix).
* FR13.3 The system measures the duration of a call between a receptionist and a customer with an internal timer.
* FR13.4 The system automatically synchronizes data between the studio's onboarding form and the union's official onboarding form.
* FR13.5 Every error message carries a unique error code, so that support can trace failures.

### 5.2 Non-functional requirements

* NFR1 **Integration**: the system exchanges data with Monday.com, Arbox and Upgrade 360 through secure APIs authenticated with OAuth 2.0.
* NFR2 **Security**: all administration components are available only to users with administrator permissions, after two-factor authentication.
* NFR3 **Auditability**: any edit to data in a system form requires an explicit click on "Save", so that the change is documented.
* NFR4 **Availability**: the system is backed up once a week, on the day the studio is not working (usually Saturday).
* NFR5 **Performance**: long lists (for example classes or trainees) load progressively (lazy loading) to improve initial load time.

---

## 6. System analysis: actors and use cases

### 6.1 Actors

| Actor | Role |
|---|---|
| Studio manager | In charge of day-to-day management and recruiting. |
| Assistant manager | In charge of the reception staff, shift assignment, procurement and logistics, and sales. |
| Front desk staff (receptionist) | Reception, customer service, selling memberships when needed. |
| Coach | Sets classes and the details of the classes they teach. |
| Customer | Performs various actions in the system and contacts staff. |
| WhatsApp bot (system) | Handles automatic and scheduled communication. |
| Time (system) | Triggers scheduled behaviour such as reminders, expiry and automatic cancellation. |

### 6.2 Use case diagram

[`diagrams/uml/04-use-case-diagram.svg`](../diagrams/uml/04-use-case-diagram.svg) · source: [`.puml`](../diagrams/uml/04-use-case-diagram.puml)

![Use case diagram](../diagrams/uml/04-use-case-diagram.svg)

Relationships:

* **include**: UC01 Register, UC04 Rate and UC06 Track lead each include UC07 Send automatic messages.
* **extend**: UC02.1 Change reservist membership extends UC02 Change membership.
* **precede**: UC05 Add new lead must happen before UC07 can send an automatic message to that lead.
* **CRUD**: UC13 to UC16 manage the entities the system works with (customers, coaches, class sessions and membership plans).

### 6.3 Use case descriptions

#### UC08 Schedule shifts

| | |
|---|---|
| Primary actor | Assistant manager |
| Supporting actors | Receptionists, studio manager (approval), Time |
| Preconditions | The employee is registered in the system. The assistant manager has the employees' shift constraints. |
| Post-conditions | The final schedule is published. Each employee is notified of the shifts and of the response to any request. |

**Scenario 1: Input shift constraints (receptionist)**

1. The system shows the upcoming week.
2. The receptionist marks the slots when she cannot work (up to the allowed limit) and attaches a supporting document if needed.
3. The system validates the number of constraints.
4. The system confirms the submission and stores the data.

Extensions: 3.a Too many constraints: the system shows a message and tells her to contact the assistant manager in person. 4.a A required field or document is missing: the system shows a message.

**Scenario 2: Input shifts into the schedule (assistant manager)**

1. The assistant manager opens the shift planning module.
2. The system displays all submitted constraints per receptionist.
3. She selects the week and starts assigning shifts.
4. The system alerts her if an assignment conflicts with a constraint, or if an employee has too few shifts.
5. She finalizes the schedule and clicks "Publish".
6. The system notifies all receptionists of their assigned shifts.

**Scenario 3: Shift change request (employee)**

1. The employee receives the initial schedule.
2. She sees a problem with a shift and selects it.
3. She enters a reason (and optionally a document) in the system.
4. The assistant manager gets a notification.
5. She changes the schedule according to the request, or tells the employee that the request is denied.
6. She posts the new schedule.

Extensions: 3.a Empty reason or no shift selected: the system shows an error and asks for it. 5.a The request is denied: the employee is notified.

**Requirements covered**: FR8.1 to FR8.5. Wireframes: [Input shift constraints, Make schedule, Request a shift change](../wireframes/index.html).

#### UC09 View feedback report

| | |
|---|---|
| Primary actor | Studio manager |
| Preconditions | The class the manager asks about exists in the system and has ratings. |
| Post-conditions | The manager sees the lowest-rated class. |

**Scenario: Request report**

1. The manager signs in to the system (phone number and a two-step verification code).
2. The manager opens the reports page and asks for a report type, choosing filters.
3. The system builds the report and shows it as charts.

Extension: 2.a No filter was selected: the system shows an error message and asks for at least one filter (class, coach or time range).

**Requirements covered**: FR9.1, FR9.2. Wireframes: one screen for every step above ([View report](../wireframes/index.html#wf4)).

#### UC04 Rate class and coach

| | |
|---|---|
| Primary actors | Customer, Time |
| Preconditions | The customer has a valid membership and attended the class. |
| Post-conditions | The rating is stored and linked to the class and the coach. |

**Scenario: Rate a class**

1. The trainee finishes a workout session.
2. The system detects that the trainee attended the class.
3. Within a few minutes the system sends a rating prompt, in the app or on WhatsApp.
4. The trainee opens the prompt and sees a simple form: 1 to 5 stars and an optional comment.
5. The trainee submits the rating.
6. The system confirms and stores the feedback.

Extensions: 4.a The trainee does not respond. 4.b The system (Time) sends a reminder notification after 2 hours. 4.c If there is still no answer, the prompt expires after 24 hours.

Suggesting a new class type is a separate use case, **UC12 Suggest a new class**.

**UC12 Suggest a new class** (primary actor: customer; post-condition: the manager receives the new idea)

1. The customer opens the application and signs in.
2. The customer fills in a new class request.
3. The customer sends the idea.
4. The system receives the customer's idea.

Extension: 3.a The text box is empty: the system shows an error and lets the customer type again.

**Requirements covered**: FR4.1 to FR4.3.

#### UC10 Communicate about a class

| | |
|---|---|
| Primary actors | Customer, Coach |
| Preconditions | The coach is assigned to the class they want to update trainees about. |
| Post-conditions | The customers get a notification about the update in the class. |

**Scenario 1: Send updates (coach to trainees)**

1. The coach opens the app and signs in.
2. The coach selects the class.
3. The coach sends the message to the trainees.

Extension: 2.a Nobody is signed up for the selected class: the system shows an error.

**Scenario 2: Send a question (trainee to coach)**

1. A trainee opens the app and selects an upcoming class.
2. The trainee taps "Ask coach" and types a question.
3. The system sends the message directly to the assigned coach.
4. The coach receives a notification and sees the question in the dashboard.
5. The coach can reply or prepare to address it in class.

**Scenario 3: Coach answers a trainee's question**

1. The coach signs in and opens "Unanswered questions".
2. The system retrieves all relevant questions.
3. The coach selects a question and types a reply.
4. The system sends the response to the original trainee, who is notified.

**Scenario 4: Update about a change**

1. The coach decides to cancel or reschedule an upcoming class and opens it in the system, choosing "Send update".
2. The coach chooses a message template or writes a custom message.
3. The system sends the notification to all registered trainees by app and WhatsApp, with the reason and any alternatives.

Extension: 1.a The system blocks the action when the class starts in less than 2 hours and refers the coach to management.

**Requirements covered**: FR10.1 to FR10.4, FR11.2.

#### UC03 View membership data

| | |
|---|---|
| Primary actor | Customer |
| Preconditions | The customer has an up-to-date membership. |
| Post-conditions | The system shows the remaining classes for the customer. |

**Scenario 1: Base plan**

1. The customer opens the application.
2. The system recognizes the customer.
3. The customer looks up the remaining classes this month.
4. The system calculates the remaining classes.

Extensions: 2.a The system does not recognize the customer: error message, try again. 4.a The membership is frozen: the system tells the customer that only active memberships can view entries.

**Scenario 2: Compare plans**

1. The customer selects "Compare plans".
2. The system retrieves the current plan and usage.
3. The system calculates how many entries would remain under the other plans.
4. The system shows a table that compares the current plan with the alternatives.

**Requirements covered**: FR3.1 to FR3.3.

#### UC02 Change membership (and UC02.1 reservist)

The customer changes the plan (upgrade or downgrade), freezes, or cancels. The change takes effect at the start of the next month, and the system adjusts according to the entries left and actually used. Refund or extra charge is calculated automatically (FR2.2). UC02.1 extends it for customers on reserve duty who submit Form 8 or Form 3010 (FR2.4 and FR2.5). Membership history is not reported, so no separate class holds membership changes. The state model in [section 8.2](#82-state-diagram-membership) shows the life cycle.

#### Other use cases

| UC | Primary actor | Short description |
|---|---|---|
| UC01 Register for membership | Customer | Guided landing page, progress tracker and WhatsApp bot (FR1.1 to FR1.3). |
| UC05 Add new lead | Customer (via bot) | The bot menu creates a lead card with the data it collects; missing data is requested automatically (FR5.1 to FR5.3). |
| UC06 Track lead | Front desk staff, Time | Detects the purchase, updates status, removes the lead, reminds after 3 days and logs actions (FR6.1 to FR6.4). |
| UC07 Send automatic messages | WhatsApp bot, Time | FAQ bot, reminders and notices; unclear questions go to a receptionist (FR7.1, FR7.2). |
| UC11 Coordinate class schedule | Studio manager, Coach, Time | Cancels empty classes 12 hours before start and enforces the cancellation policy (FR11.1, FR11.2). |
| UC13 to UC16 CRUD | Staff | Create, read, update, delete customers, coaches, class sessions and plans (FR12.1). |

---

## 7. User interface wireframes

All wireframes are in one HTML page that opens in any browser: **[`wireframes/index.html`](../wireframes/index.html)**.

* **Input shift constraints**: availability grid with a limit counter, confirmation, and the two error cases.
* **Make schedule**: assignment grid with constraints, conflicts and coverage warnings, and publish confirmation.
* **Request a shift change**: personal schedule, request description, confirmation and the two error cases.
* **View report**: a screen for each step of the scenario: sign-in, report request with filters, the report (bars, pie and ratings), and the no-filter error.
* **Manage coaches (CRUD)**: list, edit form and a delete guard.

---

## 8. System design

The design covers four use cases: **UC04 Rate class and coach**, **UC03 View membership data**, **UC10 Communicate about a class**, and **UC02 Change membership**. A class diagram is built for all four, a state diagram for the membership entity, and a sequence diagram for UC10.

### 8.1 Class diagram

[`diagrams/uml/05-class-diagram.svg`](../diagrams/uml/05-class-diagram.svg) · source: [`.puml`](../diagrams/uml/05-class-diagram.puml)

![Class diagram](../diagrams/uml/05-class-diagram.svg)

Design notes:

* **Rating** is attached to a class session and optionally to a coach, with a rating target enum, so that class and coach ratings are stored consistently (UC04).
* **Membership** keeps its status, type and entries per month, and offers the calculations the use cases need: remaining entries, projected entries on another plan, upgrade, downgrade, freeze and refund (UC02 and UC03).
* **Message** is shared by all communication in UC10 (class reminders and updates, trainee questions and coach answers). A message can answer another message.
* A history of membership changes is not modelled as a separate class, because the system does not report on past changes and does not need to preserve them.
* **Enumerations**: every state in the membership state diagram appears as a value in `MembershipStatusEnum`, and every membership type that is a state appears in `MembershipTypeEnum`.

### 8.2 State diagram: Membership

[`diagrams/uml/06-state-diagram-membership.svg`](../diagrams/uml/06-state-diagram-membership.svg) · source: [`.puml`](../diagrams/uml/06-state-diagram-membership.puml)

![State diagram: Membership](../diagrams/uml/06-state-diagram-membership.svg)

A membership starts **Active**, with a type: *Regular*, *VIP* (after more than a semester) or *Reservist* (after a reserve duty form). A freeze request moves through the sub-states *Freeze requested*, *Freeze form attached* and *Freeze awaiting approval*. Approval moves it to **Frozen**; rejection returns it to Active, and when a freeze ends the membership returns to Active with its previous type. Cancelling is possible from Active or Frozen; a canceled membership that stays canceled for more than 30 days ends.

### 8.3 Sequence diagram: UC10 Communicate

[`diagrams/uml/07-sequence-diagram-communicate.svg`](../diagrams/uml/07-sequence-diagram-communicate.svg) · source: [`.puml`](../diagrams/uml/07-sequence-diagram-communicate.puml)

![Sequence diagram: Communicate](../diagrams/uml/07-sequence-diagram-communicate.svg)

Three flows are modelled: the coach sends a message about a class to all trainees; the coach views and answers questions; and the trainee asks a question about a class they attended. Each person identifies themselves with a phone number that the program looks up on the Coach or Customer objects.

---

## 9. Requirements traceability

### 9.1 Problem to requirement

How far the requirements actually answer each problem from [section 2](#2-business-problems-and-proposed-solutions).

| # | Problem | Requirements | Use cases | Coverage |
|---|---|---|---|---|
| 1 | No flexibility or transparency in memberships | FR2.1 to FR2.3, FR3.1, FR3.2 | UC02, UC03 | Designed |
| 2 | Leads copied and tracked by hand | FR5.1 to FR5.3, FR6.1 to FR6.4 | UC05, UC06 | Designed |
| 3 | Payment day and entry renewal do not line up | FR2.2 (refunds and charges on a change only) | UC02 | Partly: no requirement for proportional billing |
| 4 | Refunds calculated by hand | FR2.2 | UC02 | Designed |
| 5 | Registration steps are unclear | FR1.1 to FR1.3 | UC01 | Designed |
| 6 | Two separate onboarding forms | FR13.4 | None | Partly: the forms are synchronized, not merged, and roles are not specified |
| 7 | Feedback cannot be measured | FR4.1, FR9.1, FR9.2 | UC04, UC09 | Partly: routing the open question is not specified |
| 8 | No incentive for sales or retention | None | None | Proposed only |
| 9 | No self check-in | None | None | Proposed only (the class diagram has `checkIn()`) |
| 10 | Member discounts are not verified | None | None | Proposed only |
| 11 | Low retention beyond one semester | None (the state diagram has a VIP type) | None | Partly: no benefits are specified |

The scope item "attendance cross-checked with satisfaction" also has no requirement.

### 9.2 Requirement to use case

| Requirement | Use case(s) |
|---|---|
| FR1.1 Guided landing page | UC01 |
| FR1.2 Registration progress | UC01 |
| FR1.3 Companion WhatsApp bot | UC01, UC07 |
| FR2.1 Membership change form | UC02 |
| FR2.2 Refund or extra charge | UC02 |
| FR2.3 Self-service payment | UC02 |
| FR2.4 Reserve duty form | UC02.1 |
| FR2.5 Unlimited freeze for reservists | UC02.1 |
| FR3.1 Remaining entries | UC03 |
| FR3.2 Entries under other plans | UC03 |
| FR3.3 Mid-month usage reminder | UC03, UC07 |
| FR4.1 Rating form | UC04 |
| FR4.2 Form right after class | UC04 |
| FR4.3 Class suggestion | UC12 |
| FR5.1 Bot menu "new lead" | UC05 |
| FR5.2 Automatic lead card | UC05 |
| FR5.3 Request missing data | UC05 |
| FR6.1 Purchase detection | UC06 |
| FR6.2 Remove lead from board | UC06 |
| FR6.3 Reminder after 3 days | UC06 |
| FR6.4 Action log | UC06 |
| FR7.1 FAQ bot | UC07 |
| FR7.2 Forward other questions | UC07 |
| FR8.1 Show constraints | UC08 |
| FR8.2 Submit constraints | UC08 |
| FR8.3 Limit constraints | UC08 |
| FR8.4 Appeal a shift | UC08 |
| FR8.5 Conflict and coverage warnings | UC08 |
| FR9.1 Visual reports | UC09 |
| FR9.2 Report filters | UC09 |
| FR10.1 Message next class | UC10 |
| FR10.2 Trainee questions | UC10 |
| FR10.3 Show and answer questions | UC10 |
| FR10.4 Notify about changes | UC10 |
| FR11.1 Auto-cancel empty class | UC11 |
| FR11.2 Cancel by policy | UC10, UC11 |
| FR12.1 CRUD for core entities | UC13, UC14, UC15, UC16 |
| FR13.1 Field-level errors | all forms |
| FR13.2 Phone validation | all forms |
| FR13.3 Call timer | UC06 |
| FR13.4 Onboarding form sync | Recruiting process |
| FR13.5 Unique error codes | all forms |

---

## 10. Added after the course

Everything in this section was added when the project was prepared for publishing. It was not part of the submitted coursework, and nothing here was built or measured.

### 10.1 Lead handling, to-be

Derived only from FR5 and FR6. Source: [`04-bpmn-lead-handling-to-be.bpmn`](../diagrams/bpmn/04-bpmn-lead-handling-to-be.bpmn).

![BPMN: proposed lead handling](../diagrams/bpmn/04-bpmn-lead-handling-to-be.svg)

### 10.2 How I would measure success

| KPI | Definition | Problem |
|---|---|---|
| Lead conversion rate | Leads that buy a membership, divided by all new leads in the period | 2 |
| Time to first contact | Median time from a lead's first message or form to the first call | 2 |
| Stale lead share | Cards still on the leads board after a purchase, divided by all converted leads | 2 |
| Self-service change share | Freeze, cancel and plan changes completed without the manager, divided by all changes | 1, 4 |
| Registration completion rate | People who finish every registration step, divided by those who start | 5 |
| Onboarding time | Days from the hiring decision to all forms completed | 6 |
| Feedback response rate | Submitted ratings divided by rating prompts sent | 7 |
| Retention past one semester | Members still active after one semester, divided by those who started it | 11 |

### 10.3 Core entities with bookings

The class diagram links customers to class sessions directly. Attendance needs its own record, so this ERD adds a `Booking` entity between them. Source: [`08-erd.puml`](../diagrams/uml/08-erd.puml).

![ERD of the core entities](../diagrams/uml/08-erd.svg)
