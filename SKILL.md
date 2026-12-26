---
name: csm-playbook
description: >-
  Build a free Customer Service Management (CSM) module on Semantius. Use for
  requests to build a CSM, customer support, help desk or support ticketing
  system, in any wording. Typical entities: Case, Contact, Customer Account,
  Support Agent, Case Message, Reply Template, Knowledge Article, Knowledge
  Category, Support Team, Support Team Member, Case SLA, SLA Policy, SLA
  Target, Business Hours, Holiday, Satisfaction Rating, Case Tag, Product,
  Phone Call, Escalation. Agent-first system of record: entities,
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

- Case handling. Entities: Case, Contact, Customer Account, Support Agent.
  Enums: Case Category, Case Channel, Case Priority, Case Type, Resolution
  Code.
- Customer conversations. Entities: Case Message.
- Reply templates. Entities: Reply Template. Enums: Template Folder.
- Knowledge base. Entities: Knowledge Article, Knowledge Category.

**Common:**

- Support teams. Entities: Support Team, Support Team Member, Support Agent.
- Service level targets. Entities: Case SLA, SLA Policy, SLA Target,
  Business Hours, Holiday. Enums: Case Priority.
- Satisfaction ratings. Entities: Satisfaction Rating. Enums: Rating Reason.
- Case tags. Entities: Case Tag.
- Products on cases. Entities: Product.
- Phone support. Entities: Phone Call.
- Customer portal. Entities: Portal Access, Contact.
- Case escalations. Entities: Escalation. Enums: Escalation Reason.

**Also available:**

- Known issues. Entities: Known Issue.
- Automatic case routing. Entities: Routing Rule, Support Team, Support Team
  Member.
- Article feedback. Entities: Article Feedback, Knowledge Article.
- Side conversations with other people. Entities: Side Conversation, Side
  Conversation Message.
- Installed products. Entities: Customer Product, Customer Account, Product.
- Refunds and credits. Entities: Credit Request. Enums: Credit Reason.
- Support plans and contracts. Entities: Support Contract, Support Plan,
  Customer Account, SLA Policy, SLA Target.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Case handling: integration, take in customers and contacts from the CRM,
  and create cases from the support mailbox and web form.
- Customer conversations: integration, receive and send the messages
  through the company's support mailbox and its other message channels, such
  as texting and social media.
- Service level targets: automation, when a case is opened, answered,
  paused or resolved, set and update its due times.
- Satisfaction ratings: automation, when a case is closed, send the
  customer the rating request. When the customer answers, store the rating
  with the case.
- Products on cases: integration, keep the product list in sync with the
  system that owns it.
- Phone support: integration, take in calls and recordings from the phone
  system.
- Customer portal: requirement, a customer portal website, where customers
  sign in and see their cases.
- Known issues: integration, send the issue to the engineering tracker and
  bring its status back.
- Automatic case routing: automation, when a case is created, set its team
  and agent from the first matching rule.
- Article feedback: integration, take in the votes and remarks readers
  leave on the help site.
- Side conversations with other people: integration, send the question by
  email or team chat and bring the answer back.
- Installed products: integration, take over what was sold or installed
  from the order system.
- Refunds and credits: integration, send approved refunds and credits to
  the billing system and bring back when they were paid.
- Support plans and contracts: integration, take over sold and renewed
  support contracts from the sales or billing system.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Feature requests. Entities: Feature Request, Feature Request Vote,
  Product.
- Case quality reviews. Entities: Quality Review, Quality Review Score,
  Quality Scorecard, Scorecard Question.
- Privacy requests. Entities: Privacy Request.
- Orders on cases. Entities: Customer Order, Customer Order Item.
- Case checklists. Entities: Case Step, Checklist Template, Checklist
  Template Step.
- Chatbot answers. Entities: Chat Conversation, Chat Message, Chatbot
  Session, Knowledge Article.
- Request forms. Entities: Request Form Answer, Request Form Question,
  Request Type.
- Returns and exchanges. Entities: Customer Order, Customer Order Item,
  Product, Return Item, Return Request.
- Time spent on cases. Entities: Case Time Entry.
- Assigned people per customer. Entities: Account Team Member, Customer
  Account, Support Agent.
- Customer sites. Entities: Customer Site.
- Contact consents. Entities: Contact Consent.
- Engineering issues. Entities: Engineering Issue.
- Linked cases. Entities: Case Link.
- Several people on one case. Entities: Case Team Member.
- Article reviews. Entities: Article Review, Knowledge Article.
- Formal complaints. Entities: Complaint, Corrective Action.
- Service outage updates. Entities: Affected Customer, Outage Update,
  Service Outage.
- Case participants. Entities: Case Participant, Contact.
- Case approvals. Entities: Case Approval.
- Customer surveys. Entities: Survey, Survey Answer, Survey Question,
  Survey Response.
- Skill-based assignment. Entities: Agent Skill, Support Agent, Support
  Skill.
- Support for several brands. Entities: Brand.
- Articles used on cases. Entities: Case Article, Knowledge Article.
- Callback requests. Entities: Callback Request.
- Support entitlements. Entities: Entitlement.
- Article translations. Entities: Article Translation, Knowledge Article.
- Contacts at several companies. Entities: Contact, Customer Account,
  Customer Contact Role.
- Warranty tracking. Entities: Customer Product, Product, Warranty.
- Announcements to customers. Entities: Customer Announcement.
- Articles for selected customers. Entities: Article Audience, Knowledge
  Article.
- Case templates. Entities: Case Template.
- Related customers. Entities: Customer Relationship.
- Service catalog requests. Entities: Catalog Item, Service Request.
- Support appointments. Entities: Appointment.
- Products covered by contracts. Entities: Product, Service Contract Line,
  Support Contract.
- Warranty claims. Entities: Customer Product, Product, Warranty, Warranty
  Claim.
- Customer community. Entities: Community Category, Community Reply,
  Community Topic.
- Named support contacts. Entities: Named Support Contact, Support
  Contract.
- Product safety reports. Entities: Product, Product Safety Report.
- Article versions. Entities: Article Version, Knowledge Article.
- Chatbot topics. Entities: Chat Conversation, Chat Message, Chatbot
  Session, Chatbot Topic.
- Service status. Entities: Customer-Facing Service, Outage Update,
  Service Outage.
- Support email addresses. Entities: Support Email Address, Support Team.
- Warranty terms. Entities: Customer Product, Product, Warranty, Warranty
  Term.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Customer Relationship Management (Brand, Contact, Contact Consent,
  Customer Account, Customer Order, Customer Relationship, Customer Site,
  Product)
- Field Service Management (Contact, Customer Account, Customer Product,
  Customer Site, Product)
- Customer Success Management (Contact, Customer Account, Customer
  Product)
- Product Development (Engineering Issue, Product)
- Order Management (Brand, Contact, Customer Account, Customer Order,
  Customer Order Item, Customer Relationship, Customer Site, Product)
- Billing and Accounting (Contact, Customer Account, Customer Order,
  Customer Order Item, Product)
- Workforce Management
- IT Service Management (Engineering Issue)
- Marketing (Brand, Contact, Contact Consent)

Similar products: Freshdesk, HubSpot Service Hub, Salesforce Service Cloud,
Zendesk, Zoho Desk, Intercom, ServiceNow Customer Service Management.

**Notes (modeling facts the build applies):**

- Contact records when and how consent to automated calls and texts was
  given and withdrawn (telephone consumer protection law).
- Case records whether a product hazard or injury was reported and when
  (consumer product safety law).
- Case records the identity check, due date and answer date of a privacy
  request (consumer privacy law).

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
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Feature requests, Case quality reviews, Privacy requests, Orders on
   cases, Case checklists and 40 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Support teams, Service level
   targets, Satisfaction ratings, Case tags, Products on cases, Phone
   support, Case escalations), and apply any feature choices already named
   in the request. Leave out Customer portal unless the user asks for it: it
   does nothing without an additional tool. Also available features (Known
   issues, Automatic case routing, Article feedback, Side conversations with
   other people, Installed products, Refunds and credits, Support plans and
   contracts) are included only when the request or questionnaire chooses
   them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   Customer portal is asked about with the also available features, not with
   the common ones. List the common features with the entities each holds,
   say "We recommend including all of these" and ask whether the user wants
   them all. The reply is "all", "none" or the features the user wants.
   After the answer, list the also available features the same way, without
   a recommendation, and ask "Do you want any of these too?" The reply is
   "none", "all" or the features the user wants. Offer a feature that needs
   an additional tool together with it: "Customer portal, requires a
   customer portal website, where customers sign in and see their cases".
   With one feature in a list, ask in the singular. An included feature
   brings all its entities and enums. A feature that is not included brings
   none of them. An entity that an included feature also has is still built.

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

   Before that response, write `csm-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations. Name the
   included features that need an additional tool.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
