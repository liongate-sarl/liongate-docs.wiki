## Purpose

One agreed definition for each business term used across tickets, conversations, and the codebase, so the business, the product side, and engineering mean the same thing by the same word. Other documentation links here instead of redefining terms.

**Scope:** business and domain vocabulary only. Delivery-process terms (sprint, Definition of Ready, priority levels) are defined in [Project Management & Delivery](ProjectManagement--Index); tooling and engineering jargon are out of scope entirely.

---

## Conventions

- Entries are **alphabetical** and written from the **business meaning**, not the code.
- The glossary is kept in **English**, the wiki's working language. Where a term has a distinct public French or German label, the entry records it.
- Where the business meaning and the code meaning differ, the entry points to [Where business and code disagree](#where-business-and-code-disagree).
- **When business and engineering disagree, the business definition is authoritative.** The divergence is recorded here until the system is renamed or aligned.
- No term has been deprecated yet. When one is retired, it stays listed, marked deprecated, pointing to its replacement - so older tickets remain readable.

---

## Terms

| Term                      | Definition                                                                                                                                                                                   | In the system                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Application**           | A candidacy for a vacancy - or a spontaneous one - submitted through the careers form with the candidate's details and the position of interest. FR public label: _candidature spontanée_.   | Careers form → `ApplicationPayload`; routed separately from sales enquiries via Odoo HR module. |
| **Attendance**            | The tracked physical or remote work hours, clock-in/out records, and active state of LIONGATE staff members.                                                                                 | `hr.attendance` in the ERP backend.                                                             |
| **Blog post**             | An editorial article LIONGATE publishes to its audience, categorised _Tech_ or _News_, in every public language (FR, EN, DE). Synonym: article.                                              | `BlogPost` on the website; `blog.post` in the ERP, where content is managed.                    |
| **Campaign**              | An email sent to LIONGATE's newsletter subscribers, composed and dispatched from the ERP. Distinct from a blog post: a campaign is pushed by email, a blog post is published on the website. | ERP mailing tool; `mailing.mailing` model.                                                      |
| **Distribution**          | The cosmetics pole's business model: bringing a premium German-formulated cosmetics brand (_Dorothy Roffat_) to business customers in Central Africa.                                        | Routed via dedicated `cosmetics` CRM pipelines and Odoo Inventory arrays.                       |
| **Enquiry**               | A message a visitor submits through the contact form: identity, contact details, subject, message, tagged with a pole and optionally marked as a quote request. Synonym: contact request.    | Contact form → lead record; see _Lead_.                                                         |
| **Expense**               | A financial claim submitted by a team member for business-related out-of-pocket costs requiring reimbursement.                                                                               | `hr.expense` in the ERP finance engine.                                                         |
| **Invoice**               | A financial document issued to clients for completed IT delivery milestones or B2B cosmetics distribution batches.                                                                           | `account.move` in the ERP billing framework.                                                    |
| **Lead**                  | A potential business relationship for one pole, tracked in that pole's sales pipeline from first contact to a closed outcome. Every website enquiry becomes one.                             | `crm.lead` in the ERP; created from the website's `LeadPayload`.                                |
| **Leave**                 | Time-off allocations, holidays, and sick days requested by employees and approved by management.                                                                                             | `hr.leave` inside the internal Odoo environment.                                                |
| **Newsletter subscriber** | A person who opted in to receive LIONGATE's newsletter by email.                                                                                                                             | `mailing.contact` in the ERP.                                                                   |
| **Pole**                  | One of LIONGATE's two business lines: IT & Software Outsourcing, or Cosmetics Distribution. Every enquiry and lead belongs to exactly one pole.                                              | `pole` field on the lead (`it` / `cosmetics`); one sales team per pole in the ERP.              |
| **Quote request**         | An enquiry whose sender asks for a costed proposal rather than general contact. FR public label: _demander un devis_.                                                                        | `intent: "quote"` on the lead; becomes a dedicated tag in the ERP pipeline.                     |
| **Reference**             | A past client project LIONGATE presents publicly as proof of its work (e.g., 3NRG, PALIGO): the client, the sector, what was delivered, and the performance outcome.                         | `ProjectReference`, shown on the website's references page.                                     |
| **Sales pipeline**        | The per-pole sequence of leads from first contact to a closed outcome, worked by that pole's sales team.                                                                                     | ERP CRM pipeline, one per sales team.                                                           |
| **Sales team**            | The group responsible for following up one pole's leads.                                                                                                                                     | One team per pole in the ERP; the website routes each lead to the matching team.                |
| **Vacancy**               | An open position at LIONGATE: title, department, location, contract type, and requirements, published on the careers page. Synonym: open position.                                           | `CareerVacancy` on the website; maps to `hr.job` in the ERP.                                    |

---

## Where business and code disagree

- **"Pole" has a third value in the code.** The business has exactly two poles. The lead-routing type reserves a third value, `recruitment`, so job applications can be routed like leads without belonging to either business line. `recruitment` is a routing value, not a pole.
- **A newsletter subscriber is stored as a "contact".** The ERP model is named `mailing.contact`, but a subscriber is not a business contact and not a lead.
- **The system does not distinguish an enquiry from a lead.** In business language an enquiry is the message and a lead is the relationship worth pursuing. In the system every valid enquiry immediately creates a lead; qualification happens inside the pipeline.

---

## Changing the glossary

- **New term or changed definition:** raise a ticket referencing this page. The definition is confirmed by a business stakeholder before the page changes.
- **Retiring a term:** never delete the entry. Mark it deprecated and point to the replacement.

---

## References

- [Product Overview](Overview--Product-Overview): the platforms these terms describe
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys): the journeys where these terms appear in action
- [Project Management & Delivery](ProjectManagement--Index): delivery and process vocabulary, deliberately not duplicated here
