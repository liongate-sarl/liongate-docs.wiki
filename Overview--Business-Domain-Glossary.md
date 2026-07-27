# Business Domain Glossary

---

## Purpose

One agreed definition for each business term used across tickets, conversations, and the codebase, so the business, the product side, and engineering mean the same thing by the same word. Other documentation links here instead of redefining terms.

**Scope:** business and domain vocabulary only. Delivery-process terms (sprint, Definition of Ready, priority levels) are defined in [Project Management & Delivery](ProjectManagement--Index); tooling and engineering jargon are out of scope entirely.

> [!IMPORTANT]
> These definitions were collected from the platforms, current tickets, and LIONGATE's public copy - not yet confirmed with a business stakeholder. A glossary built without that confirmation risks documenting engineering assumptions; treat entries as the team's best current understanding until the box below is ticked.

---

## Conventions

- Entries are **alphabetical** and written from the **business meaning**, not the code.
- The glossary is kept in **English**, the wiki's working language. Where a term has a distinct public French label, the entry records it.
- Where the business meaning and the code meaning differ, the entry points to [Where business and code disagree](#where-business-and-code-disagree).
- **When business and engineering disagree, the business definition is authoritative.** The divergence is recorded here until the system is renamed or aligned.
- No term has been deprecated yet. When one is retired, it stays listed, marked deprecated, pointing to its replacement - so older tickets remain readable.

---

## Terms

| Term | Definition | In the system |
| --- | --- | --- |
| **Application** | A candidacy for a vacancy - or a spontaneous one - submitted through the careers form with the candidate's details and the position of interest. FR public label: *candidature spontanée* for the unsolicited kind. | Careers form → `ApplicationPayload`; routed separately from sales enquiries |
| **Blog post** | An editorial article LIONGATE publishes to its audience, categorised *Tech* or *News*, in every public language. Synonym: article. | `BlogPost` on the website; `blog.post` in the ERP, where content is managed |
| **Campaign** | An email sent to LIONGATE's newsletter subscribers, composed and dispatched from the ERP. Distinct from a blog post: a campaign is pushed by email, a blog post is published on the website - the same editor may produce both. | ERP mailing tool; exact model unverified |
| **Distribution** | The cosmetics pole's business model: bringing a Cameroonian-origin cosmetics brand, established internationally, to business customers in Central Africa. | No system record - a B2B relationship handled by the sales team |
| **Enquiry** | A message a visitor submits through the contact form: identity, contact details, subject, message, tagged with a pole and optionally marked as a quote request. Synonym: contact request. See [divergences](#where-business-and-code-disagree). | Contact form → lead record; see *Lead* |
| **Lead** | A potential business relationship for one pole, tracked in that pole's sales pipeline from first contact to a closed outcome. Every website enquiry becomes one. See [divergences](#where-business-and-code-disagree). | `crm.lead` in the ERP; created from the website's `LeadPayload` |
| **Newsletter subscriber** | A person who opted in to receive LIONGATE's newsletter by email. See [divergences](#where-business-and-code-disagree). | `mailing.contact` in the ERP |
| **Pole** | One of LIONGATE's two business lines: IT & Software Outsourcing, or Cosmetics Distribution. Every enquiry and lead belongs to exactly one pole. See [divergences](#where-business-and-code-disagree). | `pole` field on the lead (`it` / `cosmetics`); one sales team per pole in the ERP |
| **Quote request** | An enquiry whose sender asks for a costed proposal rather than general contact. FR public label: *demander un devis*. | `intent: "quote"` on the lead; becomes a dedicated tag in the ERP pipeline |
| **Reference** | A past client project LIONGATE presents publicly as proof of its work: the client, the sector, what was delivered, and the outcome. Not "reference" in the citation sense. | `ProjectReference`, shown on the website's references page |
| **Sales pipeline** | The per-pole sequence of leads from first contact to a closed outcome, worked by that pole's sales team. | ERP CRM pipeline, one per sales team |
| **Sales team** | The group responsible for following up one pole's leads. | One team per pole in the ERP; the website routes each lead to the matching team |
| **Vacancy** | An open position at LIONGATE: title, department, location, contract type, and requirements, published on the careers page. Synonym: open position. | `CareerVacancy` on the website |

---

## Where business and code disagree

Three places where the word in the code does not mean what the business means. In every case the business meaning above is the authoritative one.

- **"Pole" has a third value in the code.** The business has exactly two poles. The lead-routing type reserves a third value, `recruitment`, so job applications can be routed like leads without belonging to either business line. `recruitment` is a routing value, not a pole - nobody in the business should hear "the recruitment pole".
- **A newsletter subscriber is stored as a "contact".** The ERP model is named `mailing.contact`, but a subscriber is not a business contact and not a lead - subscribing creates nothing in any sales pipeline. When engineering says "mailing contact", read "newsletter subscriber".
- **The system does not distinguish an enquiry from a lead.** In business language an enquiry is the message and a lead is the relationship worth pursuing. In the system every valid enquiry immediately creates a lead; qualification happens inside the pipeline, not before it.

---

## Changing the glossary

- **New term or changed definition:** raise a ticket referencing this page. The definition is confirmed by a business stakeholder before the page changes.
- **Retiring a term:** never delete the entry. Mark it deprecated and point to the replacement.
- Any page that needs one of these terms links here rather than defining it inline.

---

## Open Points

- **Stakeholder confirmation pending** - definitions must be reviewed by a business stakeholder before the note under Purpose is removed. The authority rule (business definition wins) was adopted during drafting and needs the same ratification.
- **ERP vocabulary incomplete.** The term list reflects the enquiry-to-sales and content funnel; it does not yet cover the ERP's confirmed HR, finance, and project/maintenance functions (see [Product Overview](Overview--Product-Overview)). Add terms for that scope once verified against the real system, following the same discipline as the terms above.

Resolved during drafting: **one glossary covers the whole portfolio** - the two platforms share one business domain; revisit only if a platform grows a domain of its own. Working language is English, with public French labels recorded per entry.

---

## Definition of Done (for this page)

- [x] Glossary written, alphabetical, business-language definitions with system locations
- [x] Synonyms recorded; deprecation convention stated (no deprecated terms exist yet)
- [x] Business-vs-code divergences called out explicitly
- [x] Process for adding, changing, and retiring terms documented
- [x] No existing page defines these terms inline (verified; [Product Overview](Overview--Product-Overview) already links here)
- [ ] Definitions confirmed by a business stakeholder

---

## References

- [Product Overview](Overview--Product-Overview): the platforms these terms describe
- [Feature Specs & User Journeys](Overview--Feature-Specs-And-User-Journeys): the journeys where these terms appear in action
- [Project Management & Delivery](ProjectManagement--Index): delivery and process vocabulary, deliberately not duplicated here
