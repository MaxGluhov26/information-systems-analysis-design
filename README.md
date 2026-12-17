# Studio Positive: Information System Analysis & Design

**Before building a system, I wanted to understand how the studio really runs. This project maps the processes, the pain points and a proposed system for a busy university fitness studio.**

*An Analysis and Design of Information Systems course project · Ben-Gurion University of the Negev · 2025*

![BPMN: handling a new lead](diagrams/bpmn/01-bpmn-lead-handling.svg)

---

## The short version

Studio Positive is a student-union fitness studio with hundreds of students, staff and outside customers. It runs on four or five separate tools (a member-management system, a task board, a WhatsApp automation tool, plus Excel and WhatsApp for everything in between). Most of the problems came from the gaps between those tools.

So I went through the whole thing: I mapped how it works today, talked to the people who run it, wrote down the root causes behind each problem, and designed a system that fixes them. The first submission got instructor feedback on both parts and on the appeal, and I reworked the models and text to address it. The changes are logged in the revision notes.

| | |
|---|---|
| **Tools and notation** | BPMN 2.0 (process models) · UML use case, class, state and sequence diagrams · PlantUML · UI wireframes in HTML · Monday.com and Arbox (as the existing systems) |
| **Skills** | Current-state analysis · root-cause analysis · requirements elicitation (interviews and surveys) · user stories and use cases · process modelling · system design · requirements traceability |

## What I found

- **Leads were copied by hand.** A sign-up form landed in one tool, was typed into another, and nothing updated the lead after a purchase, so leads sat on the board long after they had bought.
- **Membership changes needed a manager.** Freezing, cancelling or upgrading a membership meant a manual refund calculation from a policy nobody could query.
- **Purchasing was slow by design.** The four-party approval chain stopped whenever the person who ran it was out of the office.
- **Hiring ran in two forms.** Recruiting and onboarding used two separate forms with no shared fields.

Eleven business problems in total, each traced back to a root cause (not the symptom). The table separates the two on purpose, so a cumbersome sign-up is treated as a cause, and the business effect (churn, lost revenue, slower hiring) is what the solution has to fix.

## What I designed

1. **Leads and sales:** one intake point for forms, WhatsApp and the website, automatic reminders and automatic conversion to an active customer.
2. **Memberships:** customers freeze, cancel or upgrade on their own, with refunds calculated from actual entries and the join date.
3. **Customer area:** current membership, remaining entries and a registration flow that shows what is still missing.
4. **Weekly shifts:** staff submit constraints, the assistant manager builds the schedule, and the system flags conflicts before publishing.
5. **Class feedback:** a rating request after every class, reports with filters, and a flag on the lowest-rated classes.

Each of these is written as a user story with numbered functional requirements, then broken into use cases, and traced back to the requirements.

## The process models

Three as-is processes, modelled in BPMN 2.0 with lanes, forms as data objects and every database read or write as a data association:

| Process | Diagram |
|---|---|
| Handling a new lead | [`01-bpmn-lead-handling.svg`](diagrams/bpmn/01-bpmn-lead-handling.svg) |
| Recruiting a new employee | [`02-bpmn-recruitment.svg`](diagrams/bpmn/02-bpmn-recruitment.svg) |
| Buying new equipment | [`03-bpmn-equipment-purchase.svg`](diagrams/bpmn/03-bpmn-equipment-purchase.svg) |

Every diagram has its editable `.bpmn` source next to it.

## The system design

- **Use case diagram** and descriptions for the main flows, including the alternative scenarios and error cases ([`04-use-case-diagram.svg`](diagrams/uml/04-use-case-diagram.svg))
- **Class diagram** of the core entities ([`05-class-diagram.svg`](diagrams/uml/05-class-diagram.svg))
- **State diagram** for the membership lifecycle ([`06-state-diagram-membership.svg`](diagrams/uml/06-state-diagram-membership.svg))
- **Sequence diagram** for the class communication use case ([`07-sequence-diagram-communicate.svg`](diagrams/uml/07-sequence-diagram-communicate.svg))
- **Low-fidelity UI wireframes** for the shift, report and CRUD screens, as a single browser page ([`wireframes/index.html`](wireframes/index.html))

## Repo map

| Folder | What's inside |
|---|---|
| [`docs/`](docs/) | The full project document ([`studio-positive-is-analysis-and-design.md`](docs/studio-positive-is-analysis-and-design.md)) and a revision log showing how the feedback was addressed ([`revision-notes.md`](docs/revision-notes.md)) |
| [`diagrams/bpmn/`](diagrams/bpmn/) | Three as-is BPMN 2.0 process models (SVG and editable source) |
| [`diagrams/uml/`](diagrams/uml/) | Use case, class, state and sequence diagrams (SVG and PlantUML source) |
| [`wireframes/`](wireframes/) | UI wireframes for the key use cases |

Start with the [project document](docs/studio-positive-is-analysis-and-design.md) if you want the full story, or open the wireframes page if you only have a minute.
