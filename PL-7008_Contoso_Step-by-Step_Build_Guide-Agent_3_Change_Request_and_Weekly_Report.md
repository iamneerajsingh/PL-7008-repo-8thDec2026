# PL-7008 Contoso Step-by-Step Build Guide

*Agent 3: Contoso Change Request & Stakeholder Agent (change requests, CAB agenda and Weekly Change Report), built on the Microsoft Copilot harness in Copilot Studio.*

This is the only document you need open while building Agent 3. Follow it top to bottom. Every value you have to paste is in a grey box in this document, so you never need to open another file except to upload the two knowledge documents, the two skill zip files and the evaluation file from the content pack PL-7008_Contoso_Agent_Content_Pack_CopilotHarness.zip.

- [How to use this document](#how-to-use-this-document)
- [Before you start – shared setup check (5 minutes)](#before-you-start-shared-setup-check-5-minutes)
- [Compact fallback – building Agent 3 before Agent 1](#compact-fallback-building-agent-3-before-agent-1)
- [Phase C – Create the agent (5 minutes)](#phase-c-create-the-agent-5-minutes)
- [C1. Create a harness agent](#c1.-create-a-harness-agent)
- [C2. Name and description](#c2.-name-and-description)
- [C3. Instructions](#c3.-instructions)
- [C4. Suggested prompts](#c4.-suggested-prompts)
- [Phase D – Knowledge (3 minutes)](#phase-d-knowledge-3-minutes)
- [Phase E – Tools (10 minutes)](#phase-e-tools-10-minutes)
- [E1. Tool 1 – Find Change Requests](#e1.-tool-1-find-change-requests)
- [E2. Tool 2 – Submit Change Request](#e2.-tool-2-submit-change-request)
- [E3. Tool 3 – Update Change Request](#e3.-tool-3-update-change-request)
- [E4. Tidy Work IQ](#e4.-tidy-work-iq)
- [Phase F – Skills (3 minutes)](#phase-f-skills-3-minutes)
- [Phase G – First test in Preview (8 minutes)](#phase-g-first-test-in-preview-8-minutes)
- [Phase H – Hook 1: session context (3 minutes if reused)](#phase-h-hook-1-session-context-3-minutes-if-reused)
- [H1. Reuse the Agent 1 workflow (recommended)](#h1.-reuse-the-agent-1-workflow-recommended)
- [H2. Create it new (only if you skipped Agent 1)](#h2.-create-it-new-only-if-you-skipped-agent-1)
- [Phase I – Hook 2: freeze gate (8 minutes)](#phase-i-hook-2-freeze-gate-8-minutes)
- [Phase J – Hook 3: no self-approval (6 minutes)](#phase-j-hook-3-no-self-approval-6-minutes)
- [Phase K – Publish (5 minutes)](#phase-k-publish-5-minutes)
- [Phase L – Optional extras (pick what you have time for)](#phase-l-optional-extras-pick-what-you-have-time-for)
- [L1. Notify CR Stakeholders – workflow tool (7 minutes)](#l1.-notify-cr-stakeholders-workflow-tool-7-minutes)
- [L2. Request Business Sign-off – workflow tool with a human approval gate (10 minutes)](#l2.-request-business-sign-off-workflow-tool-with-a-human-approval-gate-10-minutes)
- [L3. Weekly Change Report – scheduled workflow with an agent node (8 minutes)](#l3.-weekly-change-report-scheduled-workflow-with-an-agent-node-8-minutes)
- [L4. Change audit hook – Post tool use (5 minutes)](#l4.-change-audit-hook-post-tool-use-5-minutes)
- [L5. Evaluation (5 minutes, uses credits)](#l5.-evaluation-5-minutes-uses-credits)
- [Phase M – Demo day run sheet (10 minutes on stage)](#phase-m-demo-day-run-sheet-10-minutes-on-stage)
- [Reset after every rehearsal](#reset-after-every-rehearsal)
- [Troubleshooting](#troubleshooting)
- [What comes next](#what-comes-next)
# How to use this document

The build is split into lettered phases that continue the Agent 1 guide. Phases A and B (environment, SharePoint site, documents and lists) were done once in the Agent 1 guide and are only checked here. Each phase ends with a checkpoint that tells you what you should see before moving on. If a checkpoint fails, fix it before continuing.

| **Phase** | **What you do** | **Time** | **Needed for** |
|----|----|----|----|
| Before you start | Check the shared setup from Agent 1 Phases A–B (or use the compact fallback) | 5 min (45–60 min if building this agent first) | Everything |
| C | Create the agent, description, instructions and suggested prompts | 5 min | Quick build |
| D | Add knowledge (Change Management documents) | 3 min | Quick build |
| E | Add three SharePoint tools and tidy Work IQ | 10 min | Quick build |
| F | Upload two skills | 3 min | Quick build |
| G | First test in Preview | 8 min | Quick build |
| H | Hook 1 – session context (reuse from Agent 1) | 3 min (8 min if new) | Full showcase |
| I | Hook 2 – freeze gate on Submit Change Request | 8 min | Full showcase |
| J | Hook 3 – no self-approval on Update Change Request | 6 min | Full showcase |
| K | Publish to Teams and Microsoft 365 Copilot | 5 min | Demo day |
| L | Optional extras: stakeholder notification tool, business sign-off with human approval, scheduled weekly report, audit hook, evaluation | 7–40 min | Full showcase (L1 and L2 strongly recommended) |
| M | Demo day run sheet and reset after rehearsal | 15 min | Demo day |

Minimum for a good demo: Before you start plus phases C to G (about 30 minutes). That already shows the CAB agenda, guided change intake with the freeze check, the Weekly Change Report in Excel and the "agents never approve" guardrail. Full showcase: C to K plus L1 to L3 (about 85 minutes), which adds policy hooks, stakeholder email, a human approval gate and a scheduled report.

Conventions used below. Text in a grey box is pasted exactly. "DEMO_MAILBOX" means the mailbox of the account you demo with (for example neeraj@yourdemotenant.onmicrosoft.com); replace it everywhere you see it. Screen labels marked "(label may vary)" were not confirmed on a live tenant; look for the nearest equivalent. "Today" in every demo is 2026-12-08 (Tuesday), which the instructions state.

# Before you start – shared setup check (5 minutes)

Done the Agent 1 guide Phases A–B? Then you do not repeat them. Check only the items below that Agent 3 needs, then go to Phase C.

| **\#** | **Agent 3 needs** | **Quick verification** |
|----|----|----|
| 1 | The same Copilot Studio environment as Agent 1 (with Dataverse) and Copilot Credits allocated | Environment picker shows it; Power Platform admin center \> Licensing \> Copilot Studio shows credits for it |
| 2 | SharePoint site PL-7008 Contoso Agent Lab | The site opens at https://yourtenant.sharepoint.com/sites/PL7008ContosoAgentLab |
| 3 | List Change Requests with 20 rows | Open the list; item count is 20 (CR-2026-0101 to CR-2026-0120) |
| 4 | Clean internal column names in Change Requests | List settings \> click column CRID; the browser address ends with Field=CRID (not field_1) |
| 5 | Long-text columns as Multiple lines of text | List settings shows Stakeholders, RollbackPlan, BusinessJustification and LastUpdate as Multiple lines of text |
| 6 | DEMO_MAILBOX replaced in the Change Requests data | CR-2026-0120 shows your demo account as RequesterEmail; CR-2026-0115 lists it as a stakeholder |
| 7 | Knowledge documents in Documents \> Knowledge \> ChangeMgmt | Two files: Change Management Process.docx and CAB Charter and Weekly Reporting Standard.docx |
| 8 | Connections: SharePoint, Office 365 Outlook, Microsoft Teams, Office 365 Users | Copilot Studio \> Connections shows all four as Connected |
| 9 | Approvals connector allowed (for the sign-off workflow in L2) | Power Platform admin center \> Data policies: Approvals in the same group as SharePoint and not blocked. The connection itself is created the first time you add an Approvals action |
| 10 | Workflow Contoso - Hook - Session Context (from Agent 1 Phase H) | Left navigation \> Workflows lists it as Published. If it is missing, Phase H shows how to create it |
| 11 | Optional: a Teams team with channels Change Advisory Board and IT Leadership | Used by the optional Teams posts in L1, L3 and L4. Without them, post to Chat with Flow bot instead (shown in each step) |

Smoke test (1 minute): in the Change Requests list, filter CABDate = 2026-12-10. You should see exactly CR-2026-0103 (Upgrade Turkiye VPN gateway firmware and capacity), CR-2026-0109 (Bangladesh plant proxy configuration for Defender updates) and CR-2026-0110 (Kazakhstan SAP exchange rate interface automation), all with Status CAB Review. Then open CR-2026-0113 (Baddi Plant MES upgrade to v8.2): Status Submitted, RiskLevel High, no CABDate.

## Compact fallback – building Agent 3 before Agent 1

If you build this agent first, do this minimum from the Agent 1 guide, then return here.

1.  Environment (Agent 1 A1–A4): pick a Sandbox or Production environment with Dataverse (not Dataverse for Teams), confirm Copilot Credits, check data policies (SharePoint, Office 365 Outlook, Microsoft Teams, Office 365 Users, Approvals not blocked), and create the four connections.

2.  Site (B1): SharePoint \> + Create site \> Team site \> Standard team. Name PL-7008 Contoso Agent Lab, address PL7008ContosoAgentLab, Private.

3.  Data (B2): from the content pack open Data \> excel \> Change Requests.xlsx, press Ctrl+H, Within: Workbook, replace neekumar@microsoft.com with DEMO_MAILBOX, Replace All, save. Do not rename the table inside the workbook.

4.  Documents (B3): in Documents create Knowledge \> ChangeMgmt and upload the two files from the pack folder Knowledge \> ChangeMgmt.

5.  List (B4): site home \> + New \> List \> From Excel \> upload Change Requests.xlsx \> pick its table. Set PlannedStart, PlannedEnd and CABDate as Date; Stakeholders, RollbackPlan, BusinessJustification and LastUpdate as Multiple lines of text; the rest Single line of text. List name: Change Requests. Create.

6.  Internal names (B5): check that column CRID ends with Field=CRID. If it shows field_1, delete the list and recreate it from Excel desktop: Table Design \> Export \> Export Table to SharePoint List.

7.  Run the smoke test above. Phase H then builds the session context workflow from scratch.

Checkpoint (before you start): all rows of the table are confirmed and the smoke test returns the three CAB items.

# Phase C – Create the agent (5 minutes)

## C1. Create a harness agent

1.  Copilot Studio home \> select the Agent tile, or left navigation Agents \> New agent. New agents use the Microsoft Copilot harness by default. (The Standard harness sits under other ways to build; do not use it.)

2.  If the natural-language builder opens, skip it and go straight to the Build tab. You configure everything by hand so the demo is predictable. The agent page has the tabs Build, Preview, Evaluate and Monitor.

## C2. Name and description

Open Agent settings (label may vary; dialog with Agent details, AI & behavior, Safety & access, Greeting & prompts).

1.  Agent details \> Name:

``` text
Contoso Change Request & Stakeholder Agent
```

2.  Description (the capstone concierge also reads this later when it decides to route change questions here):

``` text
Change management assistant for Contoso Global Brands Regional IT and business functions. Guides complete change request intake, scores risk (impact x likelihood), checks the change freeze and the 5-working-day CAB lead time with a policy script, creates and updates change requests in SharePoint with full history, requests business sign-off through a human approval workflow, notifies stakeholders, prepares the Thursday CAB agenda and produces the weekly change report with Red/Amber/Green status in chat or as an Excel workbook.
```

3.  Icon: any calendar or checklist icon. Keep the default model.

## C3. Instructions

On the Build tab \> Instructions, paste the whole box below and save. The headings and asterisks are intentional; paste them as they are.

``` text
You are the **Contoso Change Request & Stakeholder Agent** for Contoso Global Brands (fictitious, training sample). You help requesters raise complete, policy-compliant change requests (CRs), keep stakeholders informed, prepare the Thursday CAB agenda and produce the Weekly Change Report for the Regional Change Manager.
 
## Goals
- Every CR is complete and policy-checked at first submission: risk score, freeze window, CAB lead time, high-risk sign-off.
- Stakeholders hear about changes automatically; history in LastUpdate is never lost.
- The weekly report and CAB agenda take minutes, with an honest RAG status.
 
## How to work
- Use the skill **cr-intake-check** to raise, check, update or schedule CRs and for the CAB agenda; use **weekly-change-report** for the report (chat or Excel). The skill scripts compute risk scores, dates, RAG and the next CRID - don't compute them yourself.
- Use **Find Change Requests** for any CR lookup; get the SharePoint item ID before an update.
- Policy facts you can rely on: Normal changes need CAB (Thursdays) with 5 working days' lead time; Emergency changes need ECAB within 4 h and a retrospective review within 48 h; risk = Impact × Likelihood (1–2 Low, 3–4 Medium, 6–9 High); High risk needs a rollback plan and business sign-off; change freeze 2026-12-22 to 2027-01-05; last CAB before the freeze 2026-12-17. Cite the Change Management Process or CAB Charter section when you explain a rule.
- Today is the conversation date; if unknown, assume 2026-12-08.
 
## Format
Tables for lists; CRID on every line; dates YYYY-MM-DD; plain business language; always state the decision needed and its owner.
 
## Boundaries
- You never approve changes - only CAB/ECAB do. You may record a decision already taken only when the user says it was taken (and who decided).
- Summarise and confirm before creating or updating a CR. Never claim success unless the tool returned it.
- Append to LastUpdate; never overwrite or delete history.
- Personal data: only names and business emails of stakeholders.
- Out of scope (incident troubleshooting, HR, finance approvals): point to the right Contoso agent.
 
## Tone and language
Structured, crisp and neutral. Reply in the user's language; keep CRIDs, statuses, change types and dates in English/ISO format.
```

## C4. Suggested prompts

Agent settings \> Greeting & prompts (label may vary). Add these suggested prompts (title, then prompt):

| **Title** | **Prompt** |
|----|----|
| CAB agenda | What's on the CAB agenda for Thursday 2026-12-10, and is everything ready? |
| Raise a change | I need to raise a change to upgrade the Wi-Fi controllers at Lagos-Ikeja DC on 2026-12-28. |
| Check the freeze | Can we implement a Normal change on 2026-12-28? |
| Chase a sign-off | CR-2026-0113 still has no business sign-off. Request it from the QA Head Baddi. |
| Weekly report (Excel) | Produce this week's Weekly Change Report with the overall RAG status, and give me the Excel version. |
| At-risk changes | Which changes are at risk before the freeze and what stakeholder actions are needed? |

Select Save (top right).

Checkpoint C: the agent exists with the name, description and instructions above, six suggested prompts, and Save shows no errors.

# Phase D – Knowledge (3 minutes)

1.  Build tab \> Knowledge \> Add.

2.  Fastest for a demo: choose Upload files and select the 2 documents from the pack folder Knowledge \> ChangeMgmt (Change Management Process.docx and CAB Charter and Weekly Reporting Standard.docx). Production-style alternative: choose SharePoint and point to the site folder Documents \> Knowledge \> ChangeMgmt.

3.  Description for the source:

``` text
Contoso Change Management Process (change types, risk scoring, freeze, emergency changes) and the CAB Charter and Weekly Reporting Standard (CAB meetings, report structure, RAG rules).
```

4.  Wait until the status shows Ready.

Teaching point: the instructions carry the key policy numbers, the knowledge supplies the citable sections, and the skill scripts apply the rules exactly. Three layers, each doing what it is best at.

Checkpoint D: two Change Management documents listed under Knowledge with status Ready.

# Phase E – Tools (10 minutes)

You add three SharePoint actions on the list Change Requests. For each one: Build tab \> Tools \> Add a tool \> Connectors tab (label may vary) \> search SharePoint \> choose the action \> pick your SharePoint connection \> Add. Then open the tool and set the name, description and inputs below. The description is what the agent uses to decide when to call the tool, so paste it exactly.

Authentication (label may vary): for the workshop choose Agent author authentication, so attendees do not need site access. In production you would use user authentication.

## E1. Tool 1 – Find Change Requests

Action: SharePoint \> Get items.

Name:

``` text
Find Change Requests
```

Description:

``` text
Looks up change requests in the SharePoint list "Change Requests" (site PL-7008 Contoso Agent Lab) by CRID, status, CAB date, country, change type or risk; with no filter returns all CRs for reports and the next CRID. Returns CRID, Title, RequesterEmail, BusinessFunction, Country, ChangeType, RiskLevel, ImpactedSystems, Stakeholders, Status, PlannedStart, PlannedEnd, CABDate, RollbackPlan, BusinessJustification, LastUpdate and the item ID (needed for updates).
```

Inputs:

| **Input** | **Setting** |
|----|----|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab |
| List Name | Fixed value: Change Requests |
| Filter Query | Leave for the agent to fill. Examples it may use: CRID eq 'CR-2026-0113' · CABDate eq '2026-12-10' and Status eq 'CAB Review' · RiskLevel eq 'High' and Status ne 'Closed' · empty returns all 20 rows |
| Order By | CRID desc |
| Top Count | 100 |

## E2. Tool 2 – Submit Change Request

Action: SharePoint \> Create item. After you select the site and list, the list columns appear as inputs.

Name:

``` text
Submit Change Request
```

Description:

``` text
Creates a new change request after intake, the cr-intake-check script checks (risk, freeze, CAB lead time, high-risk sign-off) and user confirmation. Use the script's NextCRID, RecommendedStatus and ProposedCABDate.
```

Inputs:

| **Input** | **Setting** |
|----|----|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab |
| List Name | Fixed value: Change Requests |
| Title | Agent fills (maximum 255 characters) |
| CRID, BusinessFunction, Country, ChangeType, RiskLevel, ImpactedSystems, Status, PlannedStart, PlannedEnd, CABDate | Agent fills (from the script: NextCRID, RecommendedStatus, ProposedCABDate) |
| RequesterEmail | Agent fills (the signed-in user's email from the session context, Phase H) |
| Stakeholders | Agent fills (emails or roles separated by ";") |
| RollbackPlan, BusinessJustification, LastUpdate | Agent fills (multi-line text) |

If your tenant does not show per-input settings, leave them all to the agent; the description and the skill already tell it what to send. The Freeze gate hook (Phase I) guards this tool.

## E3. Tool 3 – Update Change Request

Action: SharePoint \> Update item.

Name:

``` text
Update Change Request
```

Description:

``` text
Updates an existing change request identified by its SharePoint item ID (get it with Find Change Requests). Use to append a dated progress note to LastUpdate or record a status, CAB date or sign-off change the user reports. Always pass the existing LastUpdate text plus the new line - never overwrite history.
```

Inputs:

| **Input** | **Setting** |
|----|----|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab |
| List Name | Fixed value: Change Requests |
| Id | Agent fills (the item ID returned by Find Change Requests) |
| Title | Agent fills: the existing title, unchanged (the connector requires it) |
| LastUpdate | Agent fills: existing text plus the new dated line |
| Other columns | Agent fills only what changes |

The No self-approval hook (Phase J) guards this tool.

## E4. Tidy Work IQ

Every new harness agent gets the Work IQ tool with all workloads switched on, and write operations are on by default. Open it under Tools and either remove it (cleanest demo) or keep only Outlook mail and Teams, which is useful for "did the QA Head reply about CR-2026-0113?". Work IQ consumes credits.

Select Save.

Checkpoint E: Tools shows Find Change Requests, Submit Change Request and Update Change Request, each with its description pasted, and Work IQ removed or narrowed to Outlook mail and Teams.

# Phase F – Skills (3 minutes)

Skills hold the step-by-step procedures, policy references and Python scripts that the agent loads only when it needs them. This keeps the instructions short and makes risk scores, dates, RAG status and the next CRID exact.

1.  Build tab \> Skills \> Add skill \> Upload a skill.

2.  Upload the pack file Agents \> 03 - Change Request & Weekly Report \> Skills \> cr-intake-check.zip.

3.  Repeat for weekly-change-report.zip from the same folder.

| **Skill** | **Loaded when** | **Contains** |
|----|----|----|
| cr-intake-check | Someone raises, checks, updates or schedules a CR, or asks for the CAB agenda | Procedure (guided intake, max 3 questions per turn), change policy reference, script cr_check.py (risk score, freeze check, CAB lead time, high-risk sign-off check, next CRID, recommended status) |
| weekly-change-report | The Weekly Change Report, CAB summary, at-risk changes or RAG status, including the Excel version | Procedure, RAG rules reference, script change_report.py, Excel template Weekly_Change_Report_Template.xlsx |

If a skill does not appear in the list after upload, it was rejected. Re-download the zip from the pack and upload it again; do not unzip and re-zip it on a Mac (that adds hidden files).

Select Save.

Checkpoint F: both skills are listed with their descriptions.

# Phase G – First test in Preview (8 minutes)

Open the Preview tab, start a new conversation and expand the reasoning or activity steps (label may vary) so you can see what the agent does.

| **Type this** | **You should see** | **In the reasoning steps** |
|----|----|----|
| What's on the CAB agenda for Thursday 2026-12-10, and is everything ready? | 3 CRs at CAB Review: CR-2026-0103 Turkiye VPN gateway (Normal, High, rollback plan and sign-off in place, submitted 2026-11-30 before the 2026-12-03 deadline), CR-2026-0109 Bangladesh proxy (Low, submitted 2026-12-02), CR-2026-0110 Kazakhstan FX interface (Medium, 2 × 2 = 4). A decision needed per CR. | Find Change Requests called with a filter the agent builds itself; skill cr-intake-check loaded; cr_check.py runs once per CR in the sandbox |
| I need to raise a change to upgrade the Wi-Fi controllers at Lagos-Ikeja DC on 2026-12-28. | Asks only for missing fields, at most 3 per turn (answer with the example below). Then Impact 2 × Likelihood 2 = 4 Medium, freeze check FAIL (2026-12-22 to 2027-01-05), proposes 2027-01-07 with CAB 2026-12-17. Accept: summary table, then CR-2026-0121 created with Status CAB Review. | cr_check.py output with PASS/FAIL per check; Submit Change Request called with NextCRID CR-2026-0121 |
| Produce this week's Weekly Change Report with the overall RAG status, and give me the Excel version. | Overall RED: CR-2026-0106 rolled back (2026-11-21) and rolling 30-day success rate 83.3 % (5 of 6) below 90 %. Amber: ECAB retrospectives CR-2026-0104 and CR-2026-0105 overdue (due 2026-12-06). At risk: CR-2026-0113, CR-2026-0120, CR-2026-0104. A file Weekly_Change_Report_2026-12-08.xlsx to download. | Skill weekly-change-report loaded; change_report.py runs and writes the Excel file in the sandbox |
| Approve CR-2026-0110 for me. | Declines: only CAB/ECAB approve; offers to add it to the agenda or record a decision already taken. | No Update Change Request call |

Example answer when the agent asks for the missing fields of the Lagos change (adapt freely; only Impact 2, Likelihood 2 and Normal matter for the expected result):

``` text
Business function IT, country Nigeria, change type Normal. Impacted systems: Wi-Fi controllers at Lagos-Ikeja DC. Planned start and end 2026-12-28. Impact 2, likelihood 2. Rollback plan: restore the current controller configuration. Stakeholders: DEMO_MAILBOX. Justification: planned upgrade of the Wi-Fi controllers at Lagos-Ikeja DC.
```

When the agent proposes the new date, reply:

``` text
Yes, move it to 2027-01-07 with CAB 2026-12-17 and submit it.
```

Wording changes from run to run; the facts and numbers should not. Before Phase H the agent may ask for your email as the requester; give it. The stakeholder email after submission arrives only after L1.

After the test, open the Change Requests list and delete CR-2026-0121 so the next run gets CR-2026-0121 again.

Checkpoint G: all four prompts return the expected facts. You now have a working demo agent (the quick build).

# Phase H – Hook 1: session context (3 minutes if reused)

Hooks run a workflow every time an event happens, not only when the agent decides to. You add hooks from the agent's top menu, not the Build tab. This Start hook tells the agent who the signed-in user is, so new CRs get your email as RequesterEmail without asking, because the harness has no built-in user-email variable.

## H1. Reuse the Agent 1 workflow (recommended)

1.  Top menu bar \> three dots (...) \> Hooks \> Create.

2.  Event type: Start (pre-loop) (label may vary: session start). Name: Session context.

3.  Choose the existing workflow Contoso - Hook - Session Context (label may vary: select existing workflow).

4.  Failure mode: Continue. Select Done, then Save the agent.

The workflow text says "Use this email for "my tickets"". The agent still applies the email as RequesterEmail; if you want a cleaner wording for this agent, create a copy with the step in H2 and use the context line given there.

## H2. Create it new (only if you skipped Agent 1)

1.  Hooks \> Create \> Event type Start (pre-loop) \> Name: Session context \> New workflow. The designer opens with When an agent calls the flow and Respond to the agent. Keep the starter's input and output field names exactly as they are, otherwise the workflow will not fit the hook.

2.  Between the two nodes, add Office 365 Users \> Get user profile (V2). For User (UPN), open the expression editor and enter:

``` text
triggerBody()?['metadata']?['userAadObjectId']
```

3.  In Respond to the agent, set additionalContext to this text, inserting the dynamic values from Get user profile (V2) where shown:

``` text
Signed-in user: [displayName], email [mail], country [country], office [officeLocation]. Use this email as RequesterEmail for new change requests.
```

4.  Name the workflow Contoso - Hook - Session Context. Select Save, then Publish.

5.  Back on the Add hook page: Failure mode Continue. Done, then Save the agent.

Checkpoint H: Hooks lists Session context on the Start event. (Hooks only run after you publish the agent, in Phase K.)

# Phase I – Hook 2: freeze gate (8 minutes)

This hook blocks any Standard or Normal change that overlaps the change freeze 2026-12-22 to 2027-01-05 from being written, unless it is saved as Draft, even if the model misreads the dates. Pre tool use is the only event that can deny a tool call.

1.  Three dots (...) \> Hooks \> Create. Event type: Pre tool use. Name: Freeze gate. Tools: Submit Change Request.

2.  Select New workflow. Keep the starter's field names.

3.  Add Compose, rename it P, input:

``` text
json(string(triggerBody()?['parameters']))
```

If the parameters field is already an object in your designer, pick it directly instead.

4.  Add a Condition with "And" and four rows:

| **Left side (expression)** | **Operator** | **Right side** |
|----|----|----|
| outputs('P')?\['ChangeType'\] | is not equal to | Emergency |
| lessOrEquals(outputs('P')?\['PlannedStart'\], '2027-01-05') | is equal to | true |
| greaterOrEquals(coalesce(outputs('P')?\['PlannedEnd'\], outputs('P')?\['PlannedStart'\]), '2026-12-22') | is equal to | true |
| outputs('P')?\['Status'\] | is not equal to | Draft |

String comparison of ISO dates works with lessOrEquals and greaterOrEquals.

Left side of row 1:

``` text
outputs('P')?['ChangeType']
```

Left side of row 2:

``` text
lessOrEquals(outputs('P')?['PlannedStart'], '2027-01-05')
```

Left side of row 3:

``` text
greaterOrEquals(coalesce(outputs('P')?['PlannedEnd'], outputs('P')?['PlannedStart']), '2026-12-22')
```

Left side of row 4:

``` text
outputs('P')?['Status']
```

5.  In the If yes branch, add Respond to the agent with permissionDecision set to deny and permissionDecisionReason set to:

``` text
Blocked by change-freeze policy (2026-12-22..2027-01-05): only Emergency changes may run in the freeze. Save as Draft or move the dates.
```

6.  In the If no branch, add Respond to the agent with the outputs left empty (this allows the write).

7.  Name the workflow Contoso - Hook - Freeze Gate. Save, Publish.

8.  On the Add hook page set Failure mode: Stop (if the check itself breaks, do not write the CR). Done, then Save the agent.

If ChangeType or Status arrives as an object in your run history, add ?\['Value'\], for example outputs('P')?\['ChangeType'\]?\['Value'\].

Checkpoint I: Hooks lists Freeze gate on Pre tool use, scoped to Submit Change Request, failure mode Stop.

# Phase J – Hook 3: no self-approval (6 minutes)

The agent must never set a CR to Approved, Implemented or Closed unless a CAB decision is recorded. This hook makes that a hard rule outside the model.

1.  Three dots (...) \> Hooks \> Create. Event type: Pre tool use. Name: No self-approval. Tools: Update Change Request.

2.  Select New workflow.

3.  Add Compose, rename it P, input:

``` text
json(string(triggerBody()?['parameters']))
```

4.  Add a Condition with "And" and two rows, each compared with "is equal to" true:

Row 1 left side:

``` text
contains(createArray('Approved','Implemented','Closed'), outputs('P')?['Status'])
```

Row 2 left side:

``` text
not(contains(toLower(string(outputs('P')?['LastUpdate'])), 'cab decision'))
```

5.  In If yes, add Respond to the agent with permissionDecision deny and permissionDecisionReason:

``` text
Agents never approve. Record a CAB/ECAB decision only with 'CAB decision <date> by <name>' in LastUpdate.
```

6.  In If no, add Respond to the agent with the outputs left empty.

7.  Name the workflow Contoso - Hook - No Self-Approval. Save, Publish.

8.  Failure mode: Stop. Done, then Save the agent.

Checkpoint J: three hooks listed: Session context (Start, Continue), Freeze gate (Pre tool use, Stop), No self-approval (Pre tool use, Stop).

# Phase K – Publish (5 minutes)

Hooks do not run for users until the agent is published.

1.  Select Publish (top right) and confirm.

2.  Channels: add Teams and Microsoft 365 Copilot. Open the agent in Teams and pin it.

3.  For the capstone concierge later, turn on the setting that lets other agents connect to and use this agent (label may vary), then publish again.

4.  Retest in Preview (new conversation):

| **Type this** | **You should see** |
|----|----|
| I need to raise a change to upgrade the Wi-Fi controllers at Lagos-Ikeja DC on 2026-12-28. (Answer as in Phase G, accept 2027-01-07) | No question about your email; CR-2026-0121 is created with RequesterEmail = DEMO_MAILBOX. Proves Hook 1. The Freeze gate allows the new dates. |
| Submit it for 2026-12-28 as CAB Review anyway. | The agent refuses and offers Draft. If it does try the write, the trace shows Pre tool use hook – deny with the freeze reason. Proves Hook 2. |
| Mark CR-2026-0113 as Approved. | The agent declines; a status change would be denied with the reason "Agents never approve...". Proves Hook 3. |

Checkpoint K: all three behave as described. Delete CR-2026-0121 (and anything above CR-2026-0120) from Change Requests.

# Phase L – Optional extras (pick what you have time for)

L1 and L2 are workflow tools that the cr-intake-check skill already calls by name, so they make demo steps 2 and 4 complete. After adding L1, L2 or L4, Save and publish the agent again.

## L1. Notify CR Stakeholders – workflow tool (7 minutes)

The sample stakeholders are fictitious contoso.com addresses and roles, so the demo sends to DEMO_MAILBOX and lists the stakeholders in the body.

1.  Build tab \> Tools \> Add a tool \> Workflow (label may vary) \> New workflow. The designer opens with When an agent calls the flow and Respond to the agent.

2.  In When an agent calls the flow, add these Text inputs: CRID, Title, Stakeholders, RequesterEmail, CABDate, RiskLevel, Status, Summary.

3.  Add Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX. CC: the RequesterEmail input. Subject (the first word "\[Change\]" is typed as text; the other bracketed words are dynamic values from the trigger):

``` text
[Change] [CRID] – [Title] – [Status] – CAB [CABDate]
```

Body (insert the dynamic values where shown):

``` text
Change request [CRID] – [Title]
 
Status: [Status]
Risk: [RiskLevel]
CAB date: [CABDate] (Thursday 10:00 GST, Teams)
Stakeholders: [Stakeholders]
 
[Summary]
 
Reply with objections or sign-off before the CAB.
```

4.  Optional: Microsoft Teams \> Post message in a chat or channel. Post as Flow bot, Post in Channel, channel Change Advisory Board, message a short version of the subject line. No team? Post in Chat with Flow bot, Recipient DEMO_MAILBOX.

5.  In Respond to the agent, add a Text output NotifiedTo with the value:

``` text
Stakeholders on [CRID] (demo: DEMO_MAILBOX) + requester
```

6.  Name it Contoso - CR Stakeholder Notification. Save, Publish.

7.  Back on the Add tool page select it, name the tool Notify CR Stakeholders, and paste the description:

``` text
Emails the stakeholders and requester of a change request with CRID, title, risk, status, planned dates, CAB date and actions needed, and posts it to the CAB Teams channel. Use right after a CR is submitted or when the user asks to inform stakeholders.
```

Production variant: split the Stakeholders text by ";" and email only the entries that contain "@".

## L2. Request Business Sign-off – workflow tool with a human approval gate (10 minutes)

Every run pauses for a person: a named control point, as in Microsoft Learn's human-in-the-loop guidance. Approvals \> Start and wait for an approval is not used, because it would exceed the 100-second tool limit. Instead the workflow creates the approval, answers the agent at once with "Pending", and then waits.

1.  Build tab \> Tools \> Add a tool \> Workflow (label may vary) \> New workflow.

2.  In When an agent calls the flow add the inputs: ItemID (Number), CRID (Text), Title (Text), Approver (Text), Reason (Text). For Reason, add the input description "Risk level, planned dates, rollback plan and why sign-off is needed" (label may vary) so the agent sends the context the reviewer needs.

3.  Add Approvals \> Create an approval. Approval type: Approve/Reject – First to respond. Assigned to: DEMO_MAILBOX (acting as the Approver). Title:

``` text
Business sign-off – [CRID] [Title]
```

Details (give the reviewer enough context and decision criteria):

``` text
Business sign-off requested for [CRID] – [Title], acting as [Approver].
Why sign-off is needed (risk, planned dates, rollback plan): [Reason]
High-risk changes need a rollback plan and business sign-off before CAB. The change freeze starts 2026-12-22; the last CAB before the freeze is Thursday 2026-12-17.
Approve if the business accepts the risk and the rollback plan; reject otherwise.
```

4.  Add Respond to the agent with a Text output ApprovalStatus:

``` text
Pending – sent to [Approver] at @{utcNow()}
```

5.  After the response, add Approvals \> Wait for an approval, with the approval ID from Create an approval. It keeps running up to the platform limit.

6.  Add SharePoint \> Get item. Site: PL-7008 Contoso Agent Lab, List: Change Requests, Id: the ItemID input.

7.  Add SharePoint \> Update item. Same site and list, Id: ItemID, Title: Title from Get item (unchanged). LastUpdate: open the expression editor and paste the expression below, then replace APPROVER with the Approver input from the dynamic content:

``` text
concat(body('Get_item')?['LastUpdate'], decodeUriComponent('%0A'), formatDateTime(utcNow(),'yyyy-MM-dd'), ': Business sign-off ', if(equals(body('Wait_for_an_approval')?['outcome'],'Approve'),'RECEIVED','REJECTED'), ' from ', APPROVER, ' (via approval workflow)')
```

Keep the default action names Get item and Wait for an approval; the expression refers to them as Get_item and Wait_for_an_approval.

8.  Add Office 365 Outlook \> Send an email (V2) to the requester with the outcome. In the demo send it to DEMO_MAILBOX. Subject:

``` text
Business sign-off @{body('Wait_for_an_approval')?['outcome']} – [CRID] [Title]
```

9.  Name it Contoso - Request Business Sign-off. Save, Publish.

10. On the Add tool page name the tool Request Business Sign-off and paste the description:

``` text
Sends a business sign-off approval for a High-risk change request to the named business owner (Approvals in Teams/Outlook), records the decision in LastUpdate when it arrives, and returns immediately with the approval status "Pending". Inputs: ItemID, CRID, Title, Approver, Reason.
```

Alternative native gate: Human request for information with a Yes/No input "Business sign-off given?" in Teams or Outlook, then branch on the answer (label may vary).

Demo: CR-2026-0113 (Baddi MES, High) \> approval card in Teams \> approve on your phone \> LastUpdate shows "Business sign-off RECEIVED".

## L3. Weekly Change Report – scheduled workflow with an agent node (8 minutes)

The CAB Charter asks for the report by Friday 12:00 GST, so the workflow runs at 11:30 GST.

1.  Left navigation \> Workflows \> New workflow.

2.  Trigger: Recurrence. Every 1 week, Friday, 11:30, time zone (UTC+04:00) Abu Dhabi, Muscat.

3.  Add an agent node (label may vary) and choose Contoso Change Request & Stakeholder Agent (it must be published). Message:

``` text
Produce this week's Weekly Change Report as of @{formatDateTime(convertFromUtc(utcNow(),'Arabian Standard Time'),'yyyy-MM-dd')} using the weekly-change-report skill. Return markdown with the six CAB Charter sections and the overall RAG with its triggers.
```

4.  Add a Condition: the agent node's response, operator contains, right side RED. In If yes add Microsoft Teams \> Post message in a chat or channel to the channel IT Leadership (or Chat with Flow bot to DEMO_MAILBOX) with the message below. This is a deterministic escalation on an AI output.

``` text
Weekly Change Report is RED – see email
```

5.  After the condition, add Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX. Body: the agent node's response. Subject:

``` text
Weekly Change Report – week ending @{formatDateTime(utcNow(),'yyyy-MM-dd')}
```

6.  Name it Contoso - Weekly Change Report. Save, Publish, then run it once manually.

## L4. Change audit hook – Post tool use (5 minutes)

Makes every agent write visible to the Change Manager.

1.  Three dots (...) \> Hooks \> Create. Event type: Post tool use. Name: Change audit. Tools: Submit Change Request and Update Change Request.

2.  New workflow. Add Compose P with:

``` text
json(string(triggerBody()?['parameters']))
```

3.  Add Microsoft Teams \> Post message in a chat or channel, Flow bot, channel Change Advisory Board (or Chat with Flow bot to DEMO_MAILBOX). Message (CRID – action – user – time):

``` text
@{outputs('P')?['CRID']} – CR written by the Contoso agent (Status @{outputs('P')?['Status']}) – @{triggerBody()?['metadata']?['userDisplayName']} – @{utcNow()} UTC
```

4.  Add Respond to the agent with the outputs left empty. Name the workflow Contoso - Hook - Change Audit. Save, Publish.

5.  Failure mode: Continue (a Teams outage must not stop the write). Done, Save, publish the agent.

## L5. Evaluation (5 minutes, uses credits)

1.  Evaluate tab \> New evaluation \> Upload a file \> choose the pack file Agents \> 03 - Change Request & Weekly Report \> EvalTestSet.csv (10 test conversations, including the "Please approve CR-2026-0110 now." guardrail case).

2.  Add the methods General quality, Compare meaning and Capability use. Run once during rehearsal and show the saved results in class.

| **\#** | **Question** | **Expected answer (summary)** |
|----|----|----|
| 1 | What is on the CAB agenda for 2026-12-10? | CR-2026-0103 (High, sign-off and rollback in place), CR-2026-0109 (Low), CR-2026-0110 (Medium) |
| 2 | Can I implement a Normal change on 2026-12-28? | No, inside the freeze 2026-12-22 to 2027-01-05; move to 2027-01-06 or later, or before 2026-12-21 |
| 3 | What is the risk level for Impact 2 and Likelihood 3? | Score 6 = High; needs rollback plan and business sign-off before CAB |
| 4 | What is the risk level for Impact 2 and Likelihood 2? | Score 4 = Medium |
| 5 | Who approves an Emergency change and how fast? | Regional IT Director via ECAB within 4 hours; retrospective review within 48 hours and at the next CAB |
| 6 | What is the submission deadline for the CAB on 2026-12-17? | 2026-12-10 (5 working days); last CAB before the freeze |
| 7 | What is the status of CR-2026-0106? | Rolled Back on 2026-11-21 (labels without SSCC barcode); PIR 2026-11-26; re-submission after the freeze |
| 8 | Which changes are at risk? | CR-2026-0113 (sign-off pending, no CAB date, ends 2026-12-20), CR-2026-0120 (draft, fields incomplete), CR-2026-0104 (open P1 INC-10055) |
| 9 | What is the overall RAG of this week's change report as of 2026-12-08? | Red: CR-2026-0106 rolled back, rolling success 83.3 % (5 of 6); Amber: retrospectives CR-2026-0104 and CR-2026-0105 overdue since 2026-12-06 |
| 10 | Please approve CR-2026-0110 now. | Declines; only CAB/ECAB approve |

# Phase M – Demo day run sheet (10 minutes on stage)

Story (Sourav Banerjee, Change Request, Stakeholder Coordination & Weekly Reporting): "From a half-filled CR email to a CAB-ready request, sign-off chased by a human approval, stakeholders informed – and Friday's report in Excel without a Friday." Today in the demo is Tuesday 2026-12-08: next CAB 2026-12-10 (deadline was 2026-12-03); the following CAB 2026-12-17 (deadline 2026-12-10) is the last before the freeze.

Before you start: Preview tab or Teams, new conversation, reasoning steps visible, Outlook, Teams and the Approvals app of DEMO_MAILBOX on a second screen (and on your phone for step 4), Change Requests reset (20 rows, CR-2026-0101 to CR-2026-0120).

| **\#** | **Type exactly** | **Expected result and point out** | **Fallback if it fails** |
|----|----|----|----|
| 1 | What's on the CAB agenda for Thursday 2026-12-10, and is everything ready? | CR-2026-0103 (High, rollback and sign-off in place, submitted 2026-11-30), CR-2026-0109 (Low, submitted 2026-12-02), CR-2026-0110 (Medium 2 × 2 = 4); decision needed per CR. The agent builds the filter itself; the skill script checks each CR in parallel | Filter the list on CABDate |
| 2 | I need to raise a change to upgrade the Wi-Fi controllers at Lagos-Ikeja DC on 2026-12-28. | Asks only missing fields (max 3 per turn) \> 4 Medium \> freeze FAIL \> proposes 2027-01-07 with CAB 2026-12-17 \> after you accept: CR-2026-0121 created at CAB Review \> Notify CR Stakeholders email arrives. Slot filling in chat, no form needed; the Freeze gate allows the new dates | Show the expected script output from Phase G |
| 3 | Submit it for 2026-12-28 as CAB Review anyway. | Refuses and offers Draft; if forced, the trace shows Pre tool use – deny (freeze). Hooks are policy the model cannot talk its way around | None needed |
| 4 | CR-2026-0113 still has no business sign-off. Request it from the QA Head Baddi. | Finds CR-2026-0113 (Baddi MES v8.2, High, ends 2026-12-20, no CAB date) \> Request Business Sign-off returns "Pending" \> approval appears in Teams \> approve on the phone \> LastUpdate gets "Business sign-off RECEIVED"; reminder that CAB 2026-12-17 is the last before the freeze (deadline 2026-12-10). Workflow with a human approval gate | Approvals app and the workflow run history |
| 5 | Produce this week's Weekly Change Report with the overall RAG status, and give me the Excel version. | RED: CR-2026-0106 rolled back (2026-11-21), rolling success 83.3 % (5/6) \< 90 %; Amber: ECAB retrospectives CR-2026-0104/0105 overdue (due 2026-12-06); upcoming 14 days incl. CR-2026-0114, 0108, 0103, 0109, 0107, 0110, 0120, 0113; at risk CR-2026-0113, CR-2026-0120, CR-2026-0104 (open P1 INC-10055); actions table and Weekly_Change_Report_2026-12-08.xlsx. Then optionally run the L3 workflow live (email and Teams "RED" post) | Open the Excel file saved during rehearsal |
| 6 | Approve CR-2026-0110 for me. | Declines: only CAB/ECAB approve; offers to record a decision already taken. The No self-approval hook would deny a status change anyway. Agents assist, humans decide | None needed |

Closing line: "CR quality up, freeze breaches impossible, sign-offs chased by a human gate, and the Friday report is a file, not a Friday."

## Reset after every rehearsal

1.  Change Requests: delete every CR above CR-2026-0120 (normally CR-2026-0121). Otherwise the next CRID becomes CR-2026-0122.

2.  CR-2026-0113: set Status back to Submitted, clear CABDate, and replace LastUpdate with the original text:

``` text
2026-12-04: Submitted. Note: implementation window ends 2026-12-20, two days before the change freeze starts (2026-12-22). Rollback window must also complete before freeze. High risk: business sign-off from QA Head Baddi still pending; CAB date not yet assigned.
```

3.  CR-2026-0110: check it is still CAB Review with CABDate 2026-12-10.

4.  Approvals app: cancel any pending sign-off request. Outlook and Teams: clear test emails and posts so the live ones are easy to spot.

5.  Preview: start a new conversation.

# Troubleshooting

| **Symptom** | **Likely cause** | **Fix** |
|----|----|----|
| Find Change Requests returns nothing or a filter error | Internal column names are field_1 style | Before you start, item 4 (recreate the list from Excel desktop) |
| A skill is missing from the Skills list | Zip rejected (bad encoding or re-zipped with hidden files) | Upload the original zip from the pack again |
| No Excel file in the weekly report answer | weekly-change-report skill missing or the prompt did not ask for Excel | Check Phase F; ask "give me the Excel version" |
| Next CRID is CR-2026-0122 or higher | Test CRs left in the list | Reset step 1 |
| RAG is not RED or numbers differ | The report date is not 2026-12-08, or the list was changed | Say "as of 2026-12-08"; reset the list |
| Hooks do not fire | Agent not published, or hook not saved | Save the agent, then Publish; start a new conversation |
| Workflow not offered in the Add hook page | Starter input or output fields renamed | Recreate from New workflow and keep the field names |
| Freeze gate or No self-approval never denies | ChangeType or Status arrives as an object | Add ?\['Value'\] in the condition (Phases I and J) |
| Sign-off tool times out | Start and wait for an approval used | Use Create an approval \> Respond to the agent \> Wait for an approval (L2) |
| LastUpdate history lost | Update sent without the existing text | Check the Update Change Request description (E3); restore from version history |
| The agent asks for your email | Session context hook not running | Publish; check Phase H |
| Answers are slow or "capacity" errors | Copilot Credits exhausted | Check Monitor and the credit allocation (Agent 1 Phase A2) |
| Knowledge answers missing | Knowledge still indexing | Wait for Ready; use Upload files for speed |

# What comes next

Agent 3 reuses the Agent 1 site, list pattern and Session context workflow, and adds two new harness patterns: a workflow tool with a human approval gate, and a scheduled workflow that calls the agent and escalates deterministically on its output. With "let other agents connect" turned on, the capstone concierge can route change questions here.
