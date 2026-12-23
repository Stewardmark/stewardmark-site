---
title: "Managing training and data retention across Gemini and Google Workspace plans"
description: "Training and retention are separate controls on every Gemini plan.  What a Workspace subscription covers and what it leaves out, how admins set retention, where Vault fits, where zero data retention is actually available, and what I would configure for an individual, a small firm, and a law firm."
date: 2026-12-01
services:
  - ai-governance
  - ai-agents
  - fractional-cio
---

## Two different questions

I started this series with [Claude](https://stewardmark.ai/articles/claude-training-and-data-retention) and continued it with [ChatGPT](https://stewardmark.ai/articles/chatgpt-training-and-data-retention).  Both articles begin by separating two questions.  Training is whether the vendor may use what you send to improve future models.  Retention is how long your prompts and files sit on the vendor's servers before they are deleted.

Gemini adds a third question that comes before the other two.  Which agreement covers this particular use?  Most organizations do not buy Gemini.  It arrives inside the Google Workspace subscription they already pay for, and it runs under the same agreement as Gmail and Drive.  That is its biggest strength.  It is also where the confusion starts, because several Google AI products sit outside that agreement even when a person signs in with the same work account.

Inside the agreement, Google does not train on your content and its staff do not review it.  An administrator sets retention, and the shortest period for the Gemini app is 3 months.  Zero data retention, or ZDR, does not exist for the Gemini app or for Gemini in Gmail and Docs.  It exists only on Google Cloud, and there it is a set of configuration steps instead of a switch.

The short version is that a Workspace customer starts with no training and admin-controlled retention at no extra cost, and has to confirm that every Google AI tool the staff use is actually covered.

## Personal Google accounts

Personal accounts are not the subject of this article, but staff have them, so the differences matter.  Google is replacing the Keep Activity setting, which controlled both history and training, with two settings.  One controls how long history is saved.  The other controls whether chat content, including text and attachments, is used to train Google's generative models.  Google told account holders on November 20, 2026 that the change will roll out over the coming weeks, so some accounts still show Keep Activity.  Audio and Gemini Live recordings have their own setting.

| Topic | What Google's privacy hub says |
| --- | --- |
| History | Auto-deletes after 18 months by default.  You can choose 3 months, 36 months, or no auto-delete |
| History off, or a temporary chat | Not used to train models unless you send feedback.  Kept for about two months.  Google's notice says chats kept with History off are used to respond, process feedback, and protect Google and the public, with help from human reviewers |
| Human review | A subset of chats is read by reviewers.  Reviewed chats are kept up to three years, even after you delete them |
| Feedback | Kept up to three years, disconnected from your account |

The privacy hub does not describe different terms for paid Google AI plans.  Existing accounts carry their Keep Activity choice into both new settings.  If Keep Activity was on, history and training both start on.  If it was off, both start off.  Keep Activity was on by default for adults, so an account that never changed it will have training on after the change.  Open the setting and look.  The notice does not say what a new account gets.  The privacy hub changed on November 17, 2026, and it now gives about two months where it used to give 72 hours for chats kept with History off.

There is no ZDR on a personal account.

## The Gemini app on a work account

My own business runs on Google Workspace, so I see this plan as a user and as the administrator.  The first thing to check is whether your edition includes the Gemini app as a core service.  Google lists Business Starter, Standard, and Plus, the Enterprise editions, Essentials, Enterprise Essentials, Frontline, and Nonprofits as core.  Users on those editions are covered by the Workspace agreement.

A second group gets the Gemini app as an additional service.  Google lists Cloud Identity, Chrome Enterprise, Business Base, Essentials Starter, legacy G Suite, and Workspace Individual.  Those users fall under Google's consumer terms.  Google says their chats may be read by human reviewers and used to improve its products, and it tells administrators to warn them not to enter confidential information.  Check each user's license against Google's list instead of assuming.

For core editions, the Generative AI in Google Workspace Privacy Hub makes these commitments:

- Prompts are customer data under the Cloud Data Processing Addendum.
- Google does not use customer data to train its generative models without the customer's permission or instruction.
- Chats and uploaded files are not read by human reviewers without permission.
- When Gemini grounds an answer with Google Search, the query is processed ephemerally and is not used for training.

Feedback is handled differently from Claude, where a rated chat can be used for training unless an owner turns ratings off.  Google says feedback from Workspace users is not used to train the models behind these services.  It is used for aggregate analysis, bug fixes, and safety work, and it is kept up to 18 months.  One detail deserves a line in staff guidance.  When a user sends feedback from the side panel in Gmail or Docs and leaves the sharing boxes checked, the prompt and the output go with it and may be reviewed.  I did not find an administrator setting that turns feedback off.

Retention for the Gemini app is set by the administrator, and users cannot change it.

| Setting | What happens |
| --- | --- |
| Conversation history on (the default) | Chats are kept for 18 months by default.  An admin can choose 3, 18, or 36 months, for the whole organization or by organizational unit or group |
| Conversation history off | Users cannot return to a chat after leaving it.  Google may keep conversations up to 72 hours to provide the service.  Gemini loses its connection to Workspace apps |

Three months is the shortest saved-history period.  Claude Enterprise allows 30 days and ChatGPT Enterprise allows 90.  The only way to go lower on Gemini is to turn history off, and that also removes the Gmail and Drive grounding that makes Gemini worth using in Workspace.  Turning history off does not erase what is already saved.  Existing chats stay for the retention period that was in effect.  The Workspace pages still give 72 hours for history off, while the consumer page moved to about two months in November, so I would confirm that figure with Google before writing it into a policy.

The desktop apps follow the same settings.  Google released the Gemini app for Mac in April 2026 and for Windows in September 2026.  Both are on by default for any organization with Gemini enabled.

If you administer the Gemini app:

1. Confirm that every licensed user is on a core edition, and find anyone on an additional-service license.
2. Choose the conversation retention period on purpose.  Three months is the shortest that keeps history.
3. Apply the setting by organizational unit or group if some teams handle more sensitive material than others.
4. Tell staff that feedback with the sharing boxes checked sends the prompt and the output to Google.

## Gemini in Gmail, Docs, and the other Workspace apps

Gemini in Gmail, Drive, Docs, Sheets, Slides, and Meet keeps its own conversation history, and it has its own retention setting that is separate from the Gemini app.

| Control | Options |
| --- | --- |
| Auto-deletion of inactive conversations | Let users choose, 90 days, 540 days, 1,080 days, or never |
| Manual deletion | An admin can allow or block users from deleting their own conversations |

A conversation counts as inactive when no message has been added or edited for the period.  Google says matching conversations are usually deleted within a day.  The page does not state which option is the default, so check it in the Admin console under Generative AI, Gemini for Workspace.

Content that Gemini writes into a document or an email becomes ordinary Workspace content.  It follows the retention rules you already have for Gmail and Drive.

Workspace's existing controls carry over, and this is where Gemini has an advantage over a separate vendor.  Gemini does not retrieve a file for a user who is blocked from downloading, printing, or copying it under an information rights management policy.  Data loss prevention rules apply to generated content on supported editions.  Gemini cannot read client-side encrypted content at all, although the Business editions do not include client-side encryption.  Audit logs for Gemini activity are available through the Reporting API.

Two products fall short of the rest.  Gemini Notebook, formerly NotebookLM, does not retain prompts and responses after the session ends, which is the closest thing to zero retention in the Workspace bundle.  Its uploaded sources stay until the user deletes them.  Google also says Notebook is not integrated with Workspace DLP, has no ISO, SOC, or FedRAMP attestations, and is not covered by Google's Business Associate Agreement.  Gemini in Chrome has the same compliance gaps.  An administrator can turn off Notebook by organizational unit or group, and can turn off Gemini in Chrome with the GeminiSettings policy in Chrome Enterprise.

## Vault and the litigation hold

This is the part of Google's offering I would point a law firm to first.  Google Vault treats Gemini app conversations as a data type.  An administrator can set retention rules for them, place them on hold, search them, and export them.

Vault rules and holds take precedence over the admin retention setting and over anything a user deletes.  A deleted chat that is under a rule or a hold disappears from the user's view and stays available to the administrator.  A firm can therefore preserve a custodian's Gemini conversations with the same tool it uses for the custodian's mail.  I did not find a comparable hold tool on Claude Team or ChatGPT Business when I wrote the earlier articles.

Four details matter in practice:

- A retention rule runs from the last prompt or response in a conversation, and it purges the whole conversation when it expires.
- After a rule expires, Google says the data can take at least 30 days to be purged from all of its systems.
- A new rule with a short period can purge existing conversations immediately.  Google recommends testing on a small group first.
- Among the Business editions, only Business Plus includes Vault.

Side panel conversations get less.  Since October 22, 2026, Vault can search and export Gemini in Workspace conversations from Gmail, Drive, Docs, Sheets, Slides, and Meet, filtered by custodian and date range.  Only conversations created while history is on are captured.  Retention rules and litigation holds do not cover them yet, and Google says those will follow in future releases.  Until they do, the admin auto-deletion setting is the only retention control for the side panel.  Because holds are not supported, I read that to mean a Vault hold will not stop that deletion.  A firm with a preservation duty should choose the side panel setting with that in mind, and export a custodian's conversations when a hold arrives.

## Connectors

On September 15, 2026, Google added connectors that let Gemini in Workspace reach Asana, Atlassian Rovo, HubSpot, Mailchimp, QuickBooks, Monday, and Salesforce through the Model Context Protocol.  The feature is on by default for users with Gemini access.  Google's corrected instructions place the control in the Admin console under Apps, Google Workspace Marketplace apps, Apps list.

The Privacy Hub says third-party apps used with Gemini are governed by different terms.  Each connector is a separate data path with its own vendor on the other end.  I would turn them off at the domain level and enable them by group as each one is reviewed.

The traffic also runs the other way.  On November 24, 2026, Google made its own Workspace MCP servers and a Workspace CLI generally available, so outside agents such as Claude and ChatGPT can reach Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, and Tasks.  Google says AI agents must use those servers or the CLI instead of calling the Workspace APIs directly, with technical enforcement beginning February 1, 2027.  Administrators manage agent access under Security, API Controls, and agent actions appear in the admin audit logs.  Review that page as well, because it decides which outside AI tools can read the firm's mail and files.

## Coding tools

This is where the Workspace agreement stops covering people, and it is the largest difference from the other two vendors.  Claude Code and Codex both take on the policy of the business account a developer signs in with.  A Workspace seat does not bring a coding agent with it, and Google changed its developer tools twice in 2026.

| Tool and sign-in | Terms that apply | Status |
| --- | --- | --- |
| Gemini CLI or Code Assist on a personal account | Consumer terms | Replaced by Antigravity CLI on June 18, 2026 for unpaid and Google One users |
| Gemini Code Assist Standard or Enterprise | Google Cloud terms.  Google says it does not use prompts or responses to train its models | New subscriptions ended October 9, 2026.  Existing ones continue |
| Gemini CLI on a work account | Depends on the license and the Google Cloud project behind it | Requires a Google Cloud project and the Gemini for Cloud API |
| Gemini CLI on a paid Gemini API key or Agent Platform | The API or Google Cloud terms described below | Available |
| Antigravity on a personal account | Antigravity's additional terms.  Interactions are used to improve Google's products, and reviewers may read them | Available.  Google AI Pro and Ultra require a personal account |
| Antigravity through Gemini Enterprise or a Google Cloud project | The terms the administrator accepted with Google Cloud | Available.  Seats are listed from $30 a month |

Antigravity is the product Google now points developers to, and its default terms are consumer terms.  They say Google uses interactions to improve its products, that employees and contractors may review them, and that users should not submit confidential information.  The pricing page says Workspace users cannot use the Pro and Ultra plans and must either pay as they go through their own Google Cloud project or use Gemini Enterprise.  A developer who signs in to Antigravity with a personal account to get around that is outside every commitment in this article.

Antigravity also offers Claude and other third-party models.  Its terms say that when a third-party model is chosen as the main agent model, that provider's terms apply.

What I would set up for coding:

1. Decide which tool the firm supports, and write down which agreement covers it.
2. Put developers on a Google Cloud project or Gemini Enterprise that the firm controls, never on a personal Google AI plan.
3. If you still hold Code Assist Standard or Enterprise licenses, check the renewal date and plan the move.  Code Assist bundled with existing Gemini Enterprise subscriptions ends on March 31, 2027.
4. Review the usage statistics setting in Gemini CLI, which can be turned off in its configuration.

### When nothing may leave the building

I did not find Google documentation for running Gemini CLI or Antigravity against a model on your own machine.  Google does publish open-weight Gemma models, and they run in Ollama.  The local setups I described for Claude Code and Codex work with them.  The cost is capability, as it is with every local model, and my recommendation is the same split.  Use a local model for drafting against privileged material and a commercial endpoint with the right retention terms for everything else.

## The Gemini API and AI Studio

The Gemini Developer API has an unpaid tier and a paid tier, and they have opposite terms.

| Tier | Training | Retention |
| --- | --- | --- |
| Unpaid | Google uses prompts and responses to improve its products.  Human reviewers may read them.  The terms say not to submit confidential information | Not stated as a fixed period |
| Paid | Google does not use prompts or responses to improve its products | Prompts and responses are logged for a limited period for abuse monitoring.  The terms give no number |

The API counts as paid only when it is called through a Google Cloud project with an active billing account.  AI Studio counts as paid when the account can reach such a project or is a Workspace enterprise account.  The terms do not define that phrase further, so I would not assume a small Business edition qualifies.

Three features store data whatever the tier:

- Grounding with Google Search stores prompts, context, and output for 30 days, and it cannot be turned off.  Grounding with Google Maps does the same.
- The Interactions API stores conversation state unless each request sets `store` to false.
- Request logging is on by default for Interactions API calls, and for Generate Content calls in projects created on or after October 26, 2026.  Logs are kept 55 days by default.  A project owner can shorten that to 7, 14, or 28 days or turn logging off in AI Studio.  Google uses the logs only if you choose to share them.

Google's ZDR page for this API describes zero data retention as a set of behaviors you configure.  It does not describe an approval process, and it does not state how long abuse monitoring logs are kept.  For guaranteed ZDR it points customers to Google Cloud.

## Gemini Enterprise Agent Platform

Google Cloud's Agent Platform, formerly Vertex AI, is where ZDR lives at Google.  Google commits that it will not train or fine-tune models on your data without your permission.  Unlike Anthropic and OpenAI, it does not grant ZDR for its own models through an approval.  It publishes a list of things to turn off.

| Item | Default | For zero data retention |
| --- | --- | --- |
| Implicit caching | On, in memory and on disk, cleared within 24 hours | Turn off all caching per project.  A narrower setting turns off only the disk copy |
| Request-response logging | Off | Leave it off |
| Interactions API | `store` defaults to true | Set `store` to false |
| Live API session resumption | Off | Leave it off |
| Grounding with Google Search | Stores derived queries up to 3 days and cannot be disabled | Use Web Grounding for Enterprise |
| Grounding with Google Maps | Stores prompts and output for 30 days and cannot be disabled | Do not use it |
| Deep Research agent | Stores session data for 7 days and cannot be disabled | Delete sessions early, or do not use it |
| CodeMender | Stores session state for up to 7 days | Delete sessions early, or do not use it |
| Sandbox snapshots | Kept for the life of the sandbox | Do not use the Snapshot API |

Abuse monitoring is the part that depends on your contract.  For standard Google models, Google logs a prompt only when its automated classifiers flag it.  Those logs are kept up to 90 days and authorized employees may review them.  Google says this applies to customers on its online Google Cloud Platform Terms of Service, and that customers with a Google Cloud Master Agreement are exempt from prompt logging by default.  Customer-managed encryption keys do not cover these logs.

Frontier models follow different rules, as they do at Anthropic and OpenAI.  For models Google designates as Google Frontier Models, it may log prompts and responses for up to 30 days.  Master Agreement customers get logging that Google describes as ZDR-aligned, with no human review by default.  As of December 21, 2026 the list is Gemini Helium, Gemini Neon, Gemini Carbon, the cyber versions of Neon and Carbon, and Gemini Argon Cyber Permissive.  Standard Gemini Argon is not on it, so ask which category applies before you design around it.

Third-party models on the platform carry their own rules.  Google designates Claude Opus 5.6, Claude Fable, Claude Mythos, and OpenAI's flagship GPT models as Advanced AI, which means prompts and responses are logged by default for up to 30 days.  Other Claude Opus, Sonnet, and Haiku models do not carry that logging unless the project is enrolled in Anthropic's Cyber Verification Program.  ZDR for Fable and Mythos means enrolling the project in Anthropic's Enterprise Frontier Safeguards program.  ZDR for Opus 5.6 is requested through the Google Cloud account team.  ZDR for the OpenAI models is requested through the Google Cloud account team, and an existing ZDR approval on OpenAI's own API does not carry over.

If you are building on Google's APIs with confidential material:

1. Use Agent Platform, not the Gemini Developer API, for anything that needs ZDR.
2. Find out whether your Google Cloud use is under the online terms or a Master Agreement.  The answer decides whether abuse logging applies to you.
3. Work through the table above for each project, and record the result.
4. Keep Search grounding, Maps grounding, the Deep Research agent, CodeMender, and sandbox snapshots out of ZDR workloads.
5. Ask the account team which models are designated frontier or Advanced AI before choosing one.

## Plan by plan

| Product | Training default | How to stop training | Retention | ZDR |
| --- | --- | --- | --- | --- |
| Personal Gemini app | Controlled by a chat training setting | Turn the setting off, use temporary chats, do not send feedback | 18 months by default.  About two months with History off.  Reviewed chats up to three years | Not available |
| Gemini app, Workspace core edition | Off under the Workspace agreement | Nothing to do | Admin-set at 3, 18, or 36 months.  Up to 72 hours with history off | Not available |
| Gemini app, additional-service license | Consumer terms, with human review | Move the user to a core edition | Consumer rules | Not available |
| Gemini in Gmail, Docs, and other apps | Off under the Workspace agreement | Nothing to do | Admin-set at 90, 540, or 1,080 days, user choice, or never | Not available |
| Gemini Notebook | Off under the Workspace agreement | Nothing to do | Prompts not kept after the session.  Sources kept until deleted | Not offered as ZDR |
| Antigravity on a personal account | On | Change the setting.  Reviewers may still read interactions | No period stated.  Deletion is by request | Not available |
| Gemini Developer API, unpaid | On, with human review | Move to the paid tier | Not stated | Not available |
| Gemini Developer API, paid | Off | Nothing to do | Abuse logs for an unstated period.  Request logs 55 days by default | By configuration, with gaps |
| Agent Platform | Off | Nothing to do | Flagged prompts up to 90 days on online terms.  Caching 24 hours | By configuration.  Depends on contract and model |

## What I would configure

If you are an individual on a personal Google account, turn off the chat training setting, use temporary chats for anything sensitive, and do not send feedback on a sensitive conversation.  Assume that a reviewed chat can be kept for three years whatever you delete.  Client work does not belong on a personal account.

If you are a solo consultant or a small firm on Workspace, you already have a covered tool.  Confirm that each person is on a core edition.  Set Gemini app retention to 3 months unless you have a reason to keep more, and set an auto-deletion period for the side panel.  Turn connectors off until you have reviewed each one.  If the firm is on Business Starter or Standard, decide whether the hold and export capability in Vault is worth the move to Business Plus.  If an engagement letter requires ZDR, the Gemini app cannot meet it.  The route is Agent Platform, configured project by project.

If you run technology for a law firm or another regulated organization, start with licensing.  Remove additional-service access so that nobody reaches Gemini under consumer terms.  Set retention for the Gemini app and for the side panel, and write Vault rules for Gemini app conversations with the records and litigation hold process in mind.  Vault holds do not reach side panel conversations yet, so plan to export those when a hold arrives.  A Vault rule that is shorter than the firm's obligation will destroy material the firm has to keep.  Disable Gemini Notebook and Gemini in Chrome for any group whose work requires the missing certifications or a Business Associate Agreement.  Give developers a firm-controlled Google Cloud project or Gemini Enterprise, and block personal sign-ins to Antigravity on managed machines.  Put application workloads on Agent Platform under a Master Agreement, with the ZDR table treated as an architecture constraint.

Treat the retention setting for each tool as a field in the firm's data map with a named owner.  Gemini has two retention settings and a Vault rule that can override both, so the map needs all three.  Whatever Google keeps is client information held by a third party, and it can fall inside a litigation hold.

Vendor settings are only part of the answer for a law firm.  No-training terms and short retention are safeguards, not a finding that a workflow meets the lawyer's duty of confidentiality.  ABA Formal Opinion 512 asks lawyers to weigh the tool, the information, and the client's circumstances, and some uses need the client's informed consent.

Three habits matter on every tier.  Leave the sharing boxes unchecked when you send feedback on anything confidential.  Review connectors and third-party models on their own terms, because they sit outside Google's promises.  And recheck the settings after every product change, because Google changed a default or a retention rule in September, October, and November of this year.

If you want these settings reviewed and written down for your organization, my [AI readiness review](/services/ai-governance) covers vendor terms, account settings, and the policy that goes with them.

## Sources

This article was written from Google's published documentation as of December 1, 2026, and Google's November 20, 2026 notice to personal account holders.  Google revises these pages often, so check them before relying on a detail.  Revised December 23, 2026 to match the December 21 versions of Google's Agent Platform pages on zero data retention and abuse monitoring.  The rest was not rechecked in December.

- [Generative AI in Google Workspace Privacy Hub](https://knowledge.workspace.google.com/admin/generative-ai/generative-ai-in-google-workspace-privacy-hub), Google Workspace Help
- [Turn the Gemini app on or off](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/turn-the-gemini-app-on-or-off), Google Workspace Help
- [Manage Gemini in Workspace conversation history settings](https://knowledge.workspace.google.com/admin/gemini/manage-gemini-in-workspace-conversation-history-settings), Google Workspace Help
- [Retain Gemini app messages with Vault](https://knowledge.workspace.google.com/vault/retention/retain-gemini-app-messages-with-vault), Google Workspace Help
- [Google Vault now supports filtered exports for Gemini in Workspace](https://workspaceupdates.googleblog.com/2026/10/google-vault-now-supports-filtered-exports-for-Gemini-in-Workspace.html), Google Workspace Updates, October 22, 2026
- [Compare Business editions](https://knowledge.workspace.google.com/admin/getting-started/editions/compare-business-editions), Google Workspace Help
- [Use Gemini Apps with a work or school Google Account](https://support.google.com/gemini/answer/14620100), Gemini Apps Help
- [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961), Gemini Apps Help
- "Important updates in Gemini Apps," Google email notice to personal account holders, November 20, 2026
- [Connect to more tools with Gemini in Google Workspace](https://workspaceupdates.googleblog.com/2026/09/connect-to-more-tools-with-gemini-in-Google-Workspace.html), Google Workspace Updates, September 2026
- [Simplifying agent access while keeping organizations in control](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), Google Workspace Updates, November 24, 2026
- [Now available: The Gemini app for Mac](https://workspaceupdates.googleblog.com/2026/04/now-available-gemini-app-for-mac.html), Google Workspace Updates, April 2026
- [The Gemini desktop app is now available for Windows](https://workspaceupdates.googleblog.com/2026/09/the-gemini-desktop-app-is-now-available-for-Windows.html), Google Workspace Updates, September 2026
- [Gemini CLI: License, Terms of Service, and Privacy Notices](https://geminicli.com/docs/resources/tos-privacy/), Gemini CLI Docs
- [Gemini CLI authentication setup](https://geminicli.com/docs/get-started/authentication/), Gemini CLI Docs
- [Gemini Code Assist Standard and Enterprise FAQ](https://docs.cloud.google.com/gemini/docs/codeassist/faqs), Google Cloud Documentation
- [Gemini for Google Cloud release notes](https://docs.cloud.google.com/gemini/docs/release-notes), Google Cloud Documentation, October 9, 2026
- [Gemini Enterprise release notes](https://docs.cloud.google.com/gemini/enterprise/docs/release-notes), Google Cloud Documentation, November 6, 2026
- [Google Antigravity Additional Terms of Service](https://antigravity.google/terms), Google
- [Google Antigravity pricing](https://antigravity.google/pricing), Google
- [Antigravity for Google Workspace accounts](https://antigravity.google/docs/workspace/), Google
- [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms), Google AI for Developers
- [Zero data retention in the Gemini Developer API](https://ai.google.dev/gemini-api/docs/zdr), Google AI for Developers
- [Gemini API logs policy](https://ai.google.dev/gemini-api/docs/logs-policy), Google AI for Developers
- [Gemini Enterprise Agent Platform and zero data retention](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention), Google Cloud Documentation
- [Abuse monitoring](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/abuse-monitoring), Google Cloud Documentation
- [ABA issues first ethics guidance on a lawyer's use of AI tools](https://www.americanbar.org/news/abanews/aba-news-archives/2024/07/aba-issues-first-ethics-guidance-ai-tools/), American Bar Association, July 2024
