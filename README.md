# Studio Positive: Information Systems Analysis & Design

**A busy university gym was losing time between its tools. I went to find out where, and designed a system to fix it.**

*A team course project in Analysis and Design of Information Systems · Ben-Gurion University of the Negev · 2025 · Team course project; most of the work is mine*

![Survey results by group](docs/figures/survey-results.svg)

---

## Real studio, real people

Studio Positive is the student union's fitness studio, with hundreds of students, staff and outside customers. I worked from two interviews with the studio manager, one with the student union's HR manager, and surveys answered by 7 receptionists, 8 coaches and 15 customers.

## One example: leads copied by hand

A sign-up form lands in Monday.com. Someone reads it and types the lead again into Arbox, the membership app. After a purchase nobody updates the lead, so it stays on the board. Receptionists rated working with new leads 2.86 out of 5.

![BPMN crop: a form response is read and retyped into Arbox before the front desk can pull it](docs/figures/lead-handoff-today.svg)

The cause is that nothing connects the two tools. So the proposed flow creates the lead card automatically, detects the purchase, updates the status and removes the card. Compare the [full process today](diagrams/bpmn/01-bpmn-lead-handling.svg) with the [proposed one](diagrams/bpmn/04-bpmn-lead-handling-to-be.svg) (added after the course).

## Eleven problems, cause and effect apart

I split each problem into its root cause and what it does to the business. A few of them:

| Root cause | Business effect |
|---|---|
| Freezing or changing a plan needs the manager (customers' lowest score, 3.27) | Churn and a worse customer experience |
| Refunds are calculated by hand from the policy | Manager time, mistakes and disputes |
| Registration has many steps that aren't shown clearly | Prospects give up, lost revenue |
| Onboarding uses two forms with no shared fields | Duplicate work and slower hiring |

The [full table](docs/studio-positive-is-analysis-and-design.md#2-business-problems-and-proposed-solutions) has all eleven, and the [coverage table](docs/studio-positive-is-analysis-and-design.md#91-problem-to-requirement) is honest about which ones the design fully answers and which are only proposed.

## The process models

Three current processes in BPMN 2.0. They're wide, so open one and zoom in:
[new leads](diagrams/bpmn/01-bpmn-lead-handling.svg) · [recruiting](diagrams/bpmn/02-bpmn-recruitment.svg) · [buying equipment](diagrams/bpmn/03-bpmn-equipment-purchase.svg)

## From requirements to design

42 functional and 5 non-functional requirements, each functional one [traced to a use case or process](docs/studio-positive-is-analysis-and-design.md#92-requirement-to-use-case). The diagram I'd open first is the life of a membership:

![State diagram: a membership from purchase through freeze to cancel](diagrams/uml/06-state-diagram-membership.svg)

Also: [use cases](diagrams/uml/04-use-case-diagram.svg) · [class diagram](diagrams/uml/05-class-diagram.svg) · [sequence diagram](diagrams/uml/07-sequence-diagram-communicate.svg) · [ERD](diagrams/uml/08-erd.svg) (added after the course) · [KPI definitions](docs/studio-positive-is-analysis-and-design.md#102-how-i-would-measure-success) (added after the course)

## The screens

It's an analysis and design project, so there's no running app. Here are two of the designed screens. All the [wireframes](wireframes/index.html) open in a browser after you download the repo.

<p align="center">
  <img src="docs/figures/wireframe-schedule.png" width="49%" alt="Wireframe: the shift planning screen, with an assignment that clashes with an employee constraint">
  <img src="docs/figures/wireframe-report.png" width="49%" alt="Wireframe: the class feedback report, with attendance per session and ratings">
</p>

<p align="center"><sub>Two of the designed screens, filled with placeholder data.</sub></p>

## Repo map

| Folder | What's inside |
|---|---|
| [`docs/`](docs/) | The [full project document](docs/studio-positive-is-analysis-and-design.md) and figures |
| [`diagrams/`](diagrams/) | BPMN and UML diagrams, each with its editable source |
| [`wireframes/`](wireframes/) | The UI wireframes as one HTML page |
| [`source/`](source/) | Cleaned copies of the original course reports (Hebrew) |
