# Third-Party Integrations Directory

---

## Purpose

A single register of every external service LIONGATE's platforms depend on: what each is for, who owns it, and what stops working when it is unavailable. It exists for three moments: onboarding (which accounts a new engineer needs), incidents (what is affected and who to contact), and vendor reviews.

**Deliberately absent, always:** credentials, key names, and anything about handling secrets - that belongs to [Secret Management Guidelines](Security--Secret-Management-Guidelines). Approved technology choices are also out of scope: this register records what **is in use**, not what is permitted - see [Tech Radar](Architecture--Tech-Radar-Approved-Stack) for that.

> [!IMPORTANT]
> The platforms are [in development](Overview--Product-Overview#the-platforms) - nothing is in production yet. Entries under *Verified services* were checked against the platforms' actual configuration on 2026-07-24; the register must be re-verified when the platforms go live, and again whenever an integration is added or removed.

---

## Criticality scale

No company-wide scale exists yet, so this page defines a minimal one. It will be superseded by the incident severity scale when [Operations, SRE & Observability](Operations--Index) is written.

| Level | Meaning |
| --- | --- |
| **High** | A user-facing function or the delivery workflow stops |
| **Medium** | An internal workflow degrades; users are unaffected |
| **Low** | Cosmetic or isolated loss; everything else keeps working |

---

## Verified services

Three external services are verifiably in use today. Account ownership is currently **implicit** - held by whoever created each account - and is recorded as unassigned until named (see Open Points).

### Cloudinary

Hosts and delivers every image on the corporate website, sized and optimised per visitor.

- **Used by:** corporate website
- **Environments:** one media library serves development and production alike - there is no sandbox/production separation today
- **If unavailable:** **High** - pages keep working but every image across the site fails to load
- **Account owner:** unassigned
- **Support & escalation:** Cloudinary support portal; service status at status.cloudinary.com

### GitHub

Holds the source code of both platforms, the delivery board ([the single source of truth for work](ProjectManagement--Tools-And-Reporting)), this wiki, and runs the automated checks on every change.

- **Used by:** all engineering and delivery, both platforms
- **Environments:** one organisation (`liongate-sarl`); no sandbox concept applies
- **If unavailable:** **High** for delivery - no board, no reviews, no checks, no merges while it is down. Anything already deployed keeps serving.
- **Account owner:** unassigned
- **Support & escalation:** GitHub support; service status at githubstatus.com

### CARTO basemaps

Serves the map tiles behind the office-location map on the website's contact page, using OpenStreetMap data.

- **Used by:** corporate website (contact page only)
- **Environments:** public tile service, used anonymously - no account, no environment split
- **If unavailable:** **Low** - the contact-page map goes blank; the rest of the page, including the contact form, is unaffected
- **Account owner:** none exists - anonymous free-tier usage; the usage terms for this need confirming before launch
- **Support & escalation:** none - there is no commercial relationship to escalate through. If the service degrades permanently, the fix is replacing the tile provider.

---

## Awaiting verification

These services appear in LIONGATE's planning material but cannot be verified against any live configuration from here. **A row moves up to Verified services only after it is checked against the real setup** - a register reconstructed from memory is the failure mode this page exists to prevent.

| Service category | Expected role | Why unverified |
| --- | --- | --- |
| Hosting provider | Runs the website and the ERP once deployed | Deployment not yet in place |
| Domain registrar / DNS | Holds the company domains | Not visible from the platforms' configuration |
| TLS certificates | Secures the public sites | Follows the hosting decision |
| Outgoing email (SMTP) | Sends the ERP's mail: lead notifications, newsletter campaigns | ERP not yet deployed |
| ERP software licence | Commercial relationship with the ERP vendor; edition unconfirmed | Conflicting information in planning material |
| Uptime monitoring | Alerts when the public sites go down | Planned, not yet set up |
| Backup storage | Holds off-server backups | Follows the hosting decision |

Analytics and performance tooling are planned for a later phase of the website and are deliberately not listed - nothing is in use.

---

## Adding a new integration

1. **Raise a ticket** to the [standard format](ProjectManagement--Ticket-Standards) stating the service, its business purpose, which platform depends on it, the intended criticality, and the environments it will run in.
2. **Tech Lead approves** the choice (against the [Tech Radar](Architecture--Tech-Radar-Approved-Stack) once it exists).
3. **The account is created with a named owner.** No shared personal accounts. Credentials are handled per [Secret Management Guidelines](Security--Secret-Management-Guidelines) and never recorded here.
4. **Sandbox/production separation is decided at setup**, not retrofitted.
5. **This register is updated in the same change** that introduces the service. An integration that is live but unlisted is a defect.

The same rule applies in reverse: removing a service removes its row, in the same change.

---

## Open Points

- **Account ownership is implicit today.** Every verified service needs a named account owner - and, where different, a named owner of the commercial relationship. Part of the wiki-wide named-owners gap recorded in [Project Management & Delivery](ProjectManagement--Index).
- **Security review pending** - this page must be reviewed by whoever holds security responsibility, confirming nothing sensitive is exposed. No such role is named yet.
- **CARTO usage terms** - anonymous free-tier tile usage must be confirmed as acceptable for a commercial site before launch, or the provider replaced.
- The **Awaiting verification** list must be worked through as deployment decisions land, each row verified against the real setup.

Resolved during drafting: the **criticality scale** is defined above until the Operations module supersedes it; the **review cycle** is rule-based rather than calendar-based - the register changes in the same change as the integration, with a full re-verification at each platform launch.

---

## Definition of Done (for this page)

- [x] Register written; business purpose, dependents, environments, criticality, and escalation per verified service
- [x] Verified entries checked against actual configuration, not memory; unverifiable entries quarantined
- [x] Process for adding and removing an integration documented
- [x] No credentials, key names, or secret-handling instructions included
- [ ] Named account owner recorded for every service
- [ ] Reviewed by the holder of security responsibility

---

## References

- [Product Overview](Overview--Product-Overview): the platforms these services support
- [Release, Infrastructure & DevOps](DevOps--Index): deployment and infrastructure detail, once written
- [Security, Compliance & Access Control](Security--Index): secret handling and access control, once written
