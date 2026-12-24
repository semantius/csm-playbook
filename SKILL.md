---
name: csm-playbook
description: >-
  Build a free Customer Service Management (CSM) module on Semantius. Use for
  requests to build a CSM, customer support, help desk or support ticketing
  system, in any wording. Typical entities: Case, Case Category, Contact, Case
  Message, Reply Template, Support Team, Support Team Member, Knowledge
  Article, Knowledge Category, Assignment Rule, Tag, Customer Account,
  Satisfaction Rating, Case SLA, SLA Policy, SLA Target, Request Type,
  Business Hours, Holiday. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# CSM Playbook

Build a Customer Service Management (CSM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Case handling. Entities: Case, Case Category, Contact. Enums: Case
  Channel, Case Priority, Case Type, Resolution Code.
- Customer conversation history. Entities: Case Message.
- Reply templates. Entities: Reply Template. Enums: Reply Template Folder.
- Support teams and queues. Entities: Support Team, Support Team Member.
- Knowledge base. Entities: Knowledge Article, Knowledge Category.

**Common:**

- Automatic case assignment. Entities: Assignment Rule, Support Team,
  Support Team Member.
- Case tags. Entities: Tag.
- Business customer accounts. Entities: Customer Account.
- Satisfaction ratings. Entities: Satisfaction Rating. Enums: Satisfaction
  Reason.
- Service level targets. Entities: Case SLA, SLA Policy, SLA Target.
- Request types. Entities: Request Type.
- Support hours and holidays. Entities: Business Hours, Holiday, Case SLA,
  SLA Policy, SLA Target.

**Also available:**

- Products on cases. Entities: Product.
- Phone call log. Entities: Phone Call.
- Articles linked to cases. Entities: Case Article, Knowledge Article.
- Case escalations. Entities: Escalation. Enums: Escalation Reason.
- Known problems. Entities: Problem.
- Side conversations. Entities: Side Conversation, Side Conversation
  Message.
- Refunds and credits. Entities: Refund Request. Enums: Refund Reason.
- Returns. Entities: Product, Return Item, Return Request. Enums: Return
  Reason.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point. Reuse the ones
the module already has.

- Article feedback. Entities: Article Feedback, Knowledge Article.
- Article versions. Entities: Article Version, Knowledge Article.
- Case participants. Entities: Case Participant.
- Service contracts. Entities: Customer Account, Service Contract.
- Named account support. Entities: Account Support Assignment, Customer
  Account.
- Article review and approval. Entities: Article Review, Knowledge
  Article.
- Case quality reviews. Entities: Quality Review, Quality Review Score,
  Quality Scorecard, Scorecard Criterion.
- Customer sites. Entities: Customer Account, Customer Site.
- Customer surveys. Entities: Survey, Survey Answer, Survey Question,
  Survey Response.
- Feature requests. Entities: Feature Request, Feature Request Supporter.
- Formal complaints. Entities: Complaint.
- Products customers own. Entities: Customer Product, Product.
- Service outages. Entities: Service Outage.
- Standard case procedures. Entities: Case Procedure, Case Step, Procedure
  Step.
- Support for several brands. Entities: Brand.
- Support plans. Entities: Customer Account, Support Plan.
- Time spent on cases. Entities: Time Entry.
- Scheduled callbacks. Entities: Callback.
- Skill-based assignment. Entities: Agent Skill, Skill.
- Contact consent. Entities: Contact Consent.
- Agent shift planning. Entities: Agent Shift.
- Article translations. Entities: Article Translation, Knowledge Article.
- Authorized support contacts. Entities: Authorized Contact, Customer
  Account, Service Contract.
- Case approvals. Entities: Case Approval.
- Contacts at several accounts. Entities: Account Contact Role, Customer
  Account.
- Customer community. Entities: Community Category, Community Post,
  Community Topic.
- Customers affected by an outage. Entities: Affected Customer, Customer
  Account, Service Outage.
- Outage updates for customers. Entities: Outage Update, Service Outage.
- Prepaid support allowances. Entities: Customer Account, Support
  Allowance, Time Entry.
- Privacy requests. Entities: Privacy Request.
- Service request catalog. Entities: Service Catalog Item.
- Support entitlements. Entities: Customer Account, Entitlement, Service
  Contract.
- Warranty claims. Entities: Customer Product, Product, Warranty, Warranty
  Claim.
- Warranty coverage. Entities: Customer Product, Product, Warranty.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Customer Relationship Management (Brand, Contact, Customer Account,
  Customer Site, Product)
- Field Service Management (Contact, Customer Account, Customer Site,
  Product)
- Billing and Accounting (Contact, Customer Account, Product)
- Order Management (Brand, Contact, Customer Account, Customer Site,
  Product)
- Contact Center Telephony
- Product Development (Product)
- Customer Success Management (Contact, Customer Account)
- Marketing Automation (Contact)
- Workforce Management

Similar products: Freshdesk, HubSpot Service Hub, Intercom, Zendesk, Zoho
Desk, Salesforce Service Cloud.

**Notes (modeling facts the build applies):**

- Contact records the consent to automated calls and to automated texts,
  separately for service and advertising messages, each with the dates given
  and withdrawn (telephone consumer law).
- Case records a possible safety risk of a product and the date it was
  reported to the authority (product safety law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `csm` ("Customer Service Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now."

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Automatic case assignment, Case
   tags, Business customer accounts, Satisfaction ratings, Service level
   targets, Request types, Support hours and holidays), and apply any
   feature choices already named in the request. Also available features
   (Products on cases, Phone call log, Articles linked to cases, Case
   escalations, Known problems, Side conversations, Refunds and credits,
   Returns) are included only when the request or questionnaire chooses
   them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Customer Service Management" with slug `csm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
