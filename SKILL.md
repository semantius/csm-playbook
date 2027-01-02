---
name: csm-playbook
description: >-
  Build a free Customer Service Management (CSM) module on Semantius. Also use
  for requests to build customer support, help desk or support ticketing
  systems, in any wording. Typical entities: Cases, Contacts, Response
  Templates, Support Teams, Support Team Members, Knowledge Articles,
  Knowledge Categories, Case Messages, Case Milestones, SLA Policies, SLA
  Targets, Products, Satisfaction Ratings, Customers, Tags, Case Tags, Routing
  Rules, Business Hours, Holidays. Agent-first system of record: entities,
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

- Case management. Record each customer question or issue as a case with its
  owner, priority and status, and follow it until it is resolved. Entities:
  Cases, Contacts. Enums: Case Category, Case Channel, Case Priority, Case
  Type, Resolution Code.
- Response templates. Keep prepared replies that agents insert and adapt.
  Entities: Response Templates. Enums: Template Category.
- Support teams. Group agents into teams that each have a queue of cases.
  Entities: Support Teams, Cases, Support Team Members.
- Knowledge base. Write articles that answer common questions for agents and
  customers. Entities: Knowledge Articles, Knowledge Categories.

**Common:**

- Case messages. Keep every email, chat and text exchanged with the customer
  on the case, in order. Entities: Case Messages, Cases, Contacts.
- Service level agreements. Promise first reply and resolution times by
  priority and see for each case whether they were met. Entities: Case
  Milestones, SLA Policies, SLA Targets, Cases. Enums: Case Priority.
- Products. Record which product or service a case is about. Entities:
  Products, Cases.
- Satisfaction ratings. Ask the customer for a rating and a comment after a
  case and keep the answer on the case. Entities: Satisfaction Ratings, Cases,
  Contacts. Enums: Rating Reason.
- Customer accounts. Keep the companies your contacts belong to and see all
  cases of one company. Entities: Customers, Cases, Contacts.
- Case tags. Mark cases with free keywords to find and count them. Entities:
  Tags, Case Tags, Cases.
- Routing rules. Set which team or agent gets a case, based on its category,
  channel or customer. Entities: Routing Rules, Cases, Support Team Members,
  Support Teams. Enums: Case Category, Case Channel.
- Business hours. Keep the working hours and holidays of support, so due
  times count only working time. Entities: Business Hours, Holidays, Case
  Milestones, Cases.

**Also available:**

- Calls. Log each customer phone call with its direction, length, outcome
  and recording consent. Entities: Calls, Cases, Contacts. Enums: Call
  Outcome.
- Escalations. Hand a hard or urgent case to a higher level, with reason,
  new owner and outcome. Entities: Escalations, Cases, Support Teams. Enums:
  Escalation Reason.
- Problems. Link all cases with the same cause to one issue and follow its
  workaround and fix. Entities: Problems, Cases, Products. Enums: Root Cause.
- Article feedback. Collect whether readers found an article helpful and
  what was missing. Entities: Article Feedback, Knowledge Articles.
- Refund requests. Ask for a refund or goodwill credit on a case, have it
  approved, and pass it to accounting. Entities: Refund Requests, Cases.
  Enums: Refund Reason.
- Case participants. Add further people to a case, each with a role such as
  technical contact or approver. Entities: Case Participants, Cases, Contacts.
  Enums: Participant Role.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Support inboxes. Entities: Support Inboxes, Support Teams.
- Quality reviews. Entities: Cases, Quality Review Scores, Quality
  Reviews, Quality Scorecards, Scorecard Criteria.
- Service contracts. Entities: Cases, Customers, Entitlements, SLA
  Policies, SLA Targets, Service Contracts.
- Side conversations. Entities: Side Conversation Messages, Side
  Conversations.
- Feature requests. Entities: Contacts, Feature Request Supporters,
  Feature Requests.
- Installed products. Entities: Cases, Customers, Installed Products,
  Products.
- Privacy requests. Entities: Contacts, Privacy Requests.
- Related cases. Entities: Case Links, Cases.
- Time tracking. Entities: Cases, Time Entries.
- Articles used on cases. Entities: Case Articles, Cases, Knowledge
  Articles.
- Contact consents. Entities: Contact Consents, Contacts.
- Returns. Entities: Products, Return Items, Returns.
- Article reviews. Entities: Article Reviews, Knowledge Articles.
- Case approvals. Entities: Case Approvals.
- Case templates. Entities: Case Templates.
- Customer surveys. Entities: Contacts, Survey Answers, Survey Questions,
  Survey Responses, Surveys.
- Service catalog. Entities: Service Catalog Items.
- Agent availability. Entities: Agent Availability.
- Announcements. Entities: Announcement Recipients, Announcements,
  Contacts.
- Article versions. Entities: Article Versions, Knowledge Articles.
- Complaints. Entities: Cases, Complaints, Contacts.
- Skill-based assignment. Entities: Agent Skills, Case Skills, Cases,
  Skills.
- Article translations. Entities: Article Translations, Knowledge
  Articles.
- Contacts with several accounts. Entities: Account Contacts, Contacts,
  Customers.
- Incidents. Entities: Cases, Incidents, Outage Updates.
- Resolution checklists. Entities: Case Checklist Steps, Cases, Checklist
  Template Steps, Checklist Templates.
- Appointments. Entities: Appointments.
- Brands. Entities: Brands.
- Callback requests. Entities: Callback Requests, Contacts.
- Customer sites. Entities: Customer Sites, Customers.
- Warranty claims. Entities: Cases, Installed Products, Products, Warranty
  Claims.
- Assigned customer teams. Entities: Customer Team Members, Customers.
- Case milestones. Entities: Case Milestones, Cases, Milestone Types.
- Case teams. Entities: Case Team Members, Cases.
- Warranties. Entities: Installed Products, Products, Warranties.
- Community forum. Entities: Community Posts, Community Replies, Community
  Topics, Contacts.
- Product safety reports. Entities: Contacts, Product Safety Reports,
  Products.
- Orders. Entities: Contacts, Orders.
- Outage customers. Entities: Customers, Incidents, Outage Customers.
- Support plans. Entities: Service Contracts, Support Plans.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Sales CRM (Contacts, Customers, Orders, Products)
- Order Management (Brands, Contacts, Customers, Orders, Products)
- Billing and Accounting (Contacts, Customers, Orders, Products)
- Field Service Management (Contacts, Customers, Products)
- Product Development (Products)
- Workforce Management
- Customer Success Management (Contacts, Customers)
- IT Service Management

Similar products: Freshdesk, HubSpot Service Hub, Zendesk, Zoho Desk,
Salesforce Service Cloud, Intercom, Help Scout, Microsoft Dynamics 365
Customer Service.

**Notes (modeling facts the build applies):**

- Contact records when consent to automated calls and texts was given and
  when it was withdrawn (robocall law).
- Refund Request records the date the customer asked for the refund (mail
  order rule).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Email to case (Case Messages, Cases, Contacts): Turn emails sent to the
  support address into cases and send the agent's replies from that address.
- Rating request after closing (Cases, Satisfaction Ratings): Send the
  customer a rating request by email some time after the case is resolved.
- Automatic closing of solved cases (Cases): Close cases on a schedule
  when the customer has not answered for a set number of days.
- Public help center (Knowledge Articles): Publish articles on a website
  that customers can search.
- CRM sync (Contacts, Customers): Keep accounts and contacts the same in
  this system and the sales system.
- Live chat and messaging (Case Messages, Cases): Exchange live messages
  with customers through a chat window on the website and messaging services
  such as WhatsApp.
- AI answers to customers (Case Messages, Knowledge Articles): Answer
  customer questions automatically from the articles and hand over to an
  agent when it cannot.
- Phone system connection (Calls, Contacts): Take calls from the phone
  system and log them with the caller.
- AI suggestions for agents (Case Messages, Cases): Summarize a case and
  draft a reply with AI for the agent to check.
- Engineering tracker sync (Cases, Problems): Send a known issue to the
  issue tracker of engineering and bring its status back.
- Customer portal (Case Messages, Cases, Contacts): Let customers open and
  follow their own cases on a website of their own.
- Order lookup from the online store (Cases, Contacts): Show the
  customer's orders from the online store next to the case.
- AI case sorting (Case Category, Cases): Read each new case and suggest
  or set its category, priority, language or mood.
- Call recording and transcription (Calls): Record phone calls and turn
  them into text.
- AI scoring of conversations (Quality Reviews): Score agents'
  conversations against the criteria with AI.
- Message translation (Case Messages): Translate messages between the
  customer's and the agent's language with a translation service.
- Return shipping labels (Returns): Order a return label from a carrier
  and follow the package.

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
   Support inboxes, Quality reviews, Service contracts, Side conversations,
   Feature requests and 35 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Case messages, Service level
   agreements, Products, Satisfaction ratings, Customer accounts, Case tags,
   Routing rules, Business hours), and apply any feature choices already
   named in the request. Also available features (Calls, Escalations,
   Problems, Article feedback, Refund requests, Case participants) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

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

   Before that response, write `csm-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
