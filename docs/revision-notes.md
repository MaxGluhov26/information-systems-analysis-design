# Revision notes

The first submission was split into Part A (current state, requirements, use cases, wireframes) and Part B (class, state and sequence models). This repository merges them into one project document, [studio-positive-is-analysis-and-design.md](studio-positive-is-analysis-and-design.md), and redraws every diagram in open formats (BPMN 2.0 XML, PlantUML, SVG) so that nothing needs Visual Paradigm to open.

The instructor feedback on both parts, and on the appeal, was used to improve the content. What changed:

| Feedback theme | Change |
|---|---|
| Business problem versus its cause (a cumbersome registration is a cause, not a business problem) | The problem table now has separate **Root cause** and **Business problem** columns, and impacts are phrased as business effects such as customer churn, lost revenue and damaged customer experience. |
| Forms and databases missing from BPMN steps; arrows with the wrong direction; unclear lanes | All three processes were redrawn from scratch in BPMN 2.0 with named lanes, forms as data objects and every database or board read and write as a data association with the correct direction. |
| Supplier pool should not check for 3 quotes; waiting states with nothing to release them | The studio, not the supplier, checks the number of quotes. Every wait is modelled with a catching event and an explicit message (invitation, rejection, signed form, and so on). |
| Leads need handling after a call; sales calls belong to the lead | The lead process loops through reminders, then converts or closes the lead explicitly. |
| Update-database activities should be inputs and outputs inside real activities | The diagrams no longer have a stand-alone "update the database" step; reads and writes are attached to the activity that does them. |
| Missing CRUD for the system's own entities | Added UC13 to UC16 (customers, coaches, class sessions, plans), requirement FR12.1 and a CRUD wireframe. |
| Input validation is a functional requirement | Moved to FR13.1 and FR13.2. Requirements were made more specific: form contents, the text and timing of the mid-month alert, and the steps and details of the landing page. |
| Scenarios of one use case were really different use cases; the shift use case name was misleading | "Create shift schedule" became **Schedule shifts**, with three scenarios. Class suggestions were moved out of the rating use case into **UC12 Suggest a new class**. |
| A screen is needed for every step of the main success scenario | The report wireframes now cover sign-in, report request and the report itself, plus the error case. |
| Bot and system time missing from the use cases | Both are actors in the use case diagram and in the descriptions (reminders, expiry, automatic cancellation). |
| Class diagram enumerations missing states from the state diagram | `MembershipStatusEnum` and `MembershipTypeEnum` now contain every state in the membership state machine. |

Things that were changed beyond the feedback: the document is in English, personal identifiers were removed, the diagrams were redone with one consistent style, and the survey results were turned into a chart.
