# Studio Positive: Information Systems Analysis & Design

**A busy university gym was running on five different tools and a lot of copy-pasting. We figured out where it hurts and designed a system to fix it.**

*A team course project in Analysis and Design of Information Systems · Ben-Gurion University of the Negev · 2025*

<p align="center">
  <img src="docs/figures/wireframe-schedule.png" width="49%" alt="Wireframe: the shift planning screen, with an assignment that clashes with an employee constraint">
  <img src="docs/figures/wireframe-report.png" width="49%" alt="Wireframe: the class feedback report, with attendance per session and ratings">
</p>

<p align="center"><sub>Two of the screens we designed, filled with placeholder data.</sub></p>

---

## The short version

Studio Positive is the student union's fitness studio, with hundreds of students, staff and outside customers. Membership lives in one app (Arbox), tasks and forms in another (Monday.com), automatic WhatsApp messages in a third, and Excel and WhatsApp chats fill the gaps. Those gaps are where things go wrong.

We interviewed the studio manager and the student union's HR manager, surveyed receptionists, coaches and customers, mapped how work gets done today, and then designed the system we think the studio needs. It's an analysis and design project, so there's no running app here. You'll find the thinking, the models and the screens.

| | |
|---|---|
| **Skills** | Stakeholder interviews and surveys · root-cause analysis · process modelling · requirements writing · use cases · UML design · wireframing |
| **Tools and notation** | BPMN 2.0 · UML (use case, class, state, sequence) · PlantUML · HTML wireframes |
| **What came out** | 11 business problems with root causes · 3 current-state process models · 42 functional and 5 non-functional requirements, traced to use cases |

## What we found

![Survey results by group](docs/figures/survey-results.svg)

- **New leads were a weak spot.** Sign-up forms were copied by hand from one tool to another, and a lead could stay on the board after buying. Receptionists rated the lead process 2.86 out of 5.
- **Freezing a membership frustrated customers.** It was their lowest score (3.27 out of 5), and refunds were worked out by hand by the manager.
- **Buying equipment stalls easily.** The approval chain has four parties, and it stops when the person running it is away.
- **Hiring took two separate forms** with no shared fields.

The [full problem table](docs/studio-positive-is-analysis-and-design.md#2-business-problems-and-proposed-solutions) keeps the root cause and the business effect in separate columns, so we fix the cause and measure the effect.

## What we'd build

1. **One front door for leads**, with automatic follow-ups and automatic conversion once someone buys.
2. **Self-service memberships.** Freeze, cancel or change plan yourself, and see the refund before you confirm.
3. **Shift planning** that flags clashes and understaffing before the schedule goes out.
4. **A 1 to 5 rating after every class**, with reports the manager can filter.

## One process, up close

This is the path of a new lead today. It's wide, so click it to zoom.

[![BPMN: handling a new lead](diagrams/bpmn/01-bpmn-lead-handling.svg)](diagrams/bpmn/01-bpmn-lead-handling.svg)

The other two cover [recruiting an employee](diagrams/bpmn/02-bpmn-recruitment.svg) and [buying equipment](diagrams/bpmn/03-bpmn-equipment-purchase.svg). Each has its editable `.bpmn` file next to it.

## The design

- [Use case diagram](diagrams/uml/04-use-case-diagram.svg): who does what in the new system
- [Class diagram](diagrams/uml/05-class-diagram.svg): the core entities and how they relate
- [State diagram](diagrams/uml/06-state-diagram-membership.svg): the life of a membership, from purchase to freeze to cancel
- [Sequence diagram](diagrams/uml/07-sequence-diagram-communicate.svg): coaches and trainees messaging about a class
- [Wireframes](wireframes/index.html): download the repo and open the file in a browser

## Repo map

| Folder | What's inside |
|---|---|
| [`docs/`](docs/) | The [full project document](docs/studio-positive-is-analysis-and-design.md), figures, and [revision notes](docs/revision-notes.md) on what changed after instructor feedback |
| [`diagrams/bpmn/`](diagrams/bpmn/) | Current-state process models (SVG and BPMN source) |
| [`diagrams/uml/`](diagrams/uml/) | UML diagrams (SVG and PlantUML source) |
| [`wireframes/`](wireframes/) | The UI wireframes as one HTML page |
