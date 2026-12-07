# <span id="_Toc1012331630" class="anchor"></span>PL-7008 Contoso Step-by-Step Build Guide

*Agent 5: Contoso Stock Count Assistant (Nigeria), built on the Microsoft Copilot harness in Copilot Studio.*

This is the only document you need open while building. Follow it top to bottom. Every value you have to paste is shown in a typewriter font in this document, so you never need to open another file except to upload the two knowledge documents and the two skill zip files from the content pack PL-7008_Contoso_Agent_Content_Pack_CopilotHarness.zip.

- [PL-7008 Contoso Step-by-Step Build Guide](#_Toc1012331630)
- [How to use this document](#how-to-use-this-document)
- [Phase 0 – Before you start (5–10 minutes)](#phase-0-before-you-start-510-minutes)
- [0.1 Checklist for this agent](#checklist-for-this-agent)
- [0.2 Verify the Stock Counts list (3 minutes)](#verify-the-stock-counts-list-3-minutes)
- [0.3 Fallback: building this agent first](#fallback-building-this-agent-first)
- [Phase C – Create the agent (5 minutes)](#phase-c-create-the-agent-5-minutes)
- [C1. Create a harness agent](#c1.-create-a-harness-agent)
- [C2. Name and description](#c2.-name-and-description)
- [C3. Instructions](#c3.-instructions)
- [C4. Suggested prompts](#c4.-suggested-prompts)
- [Phase D – Knowledge (3 minutes)](#phase-d-knowledge-3-minutes)
- [Phase E – Tools (8 minutes)](#phase-e-tools-8-minutes)
- [E1. Tool 1 – Find Stock Count](#e1.-tool-1-find-stock-count)
- [E2. Tool 2 – Record Count Result](#e2.-tool-2-record-count-result)
- [E3. Remove Work IQ](#e3.-remove-work-iq)
- [Phase F – Skills (3 minutes)](#phase-f-skills-3-minutes)
- [Phase G – First test in Preview (5 minutes)](#phase-g-first-test-in-preview-5-minutes)
- [Phase H – Write-off approval workflow (12 minutes)](#phase-h-write-off-approval-workflow-12-minutes)
- [H1. Build the workflow](#h1.-build-the-workflow)
- [H2. Add the workflow as a tool](#h2.-add-the-workflow-as-a-tool)
- [Phase I – Hook 1: session context (3 minutes)](#phase-i-hook-1-session-context-3-minutes)
- [Phase J – Hook 2: protect master data (8 minutes)](#phase-j-hook-2-protect-master-data-8-minutes)
- [Phase K – Hook 3: recount before write-off (8 minutes)](#phase-k-hook-3-recount-before-write-off-8-minutes)
- [Phase L – Publish (5 minutes)](#phase-l-publish-5-minutes)
- [Phase M – Optional extras (pick what you have time for)](#phase-m-optional-extras-pick-what-you-have-time-for)
- [M1. Memory (2 minutes)](#m1.-memory-2-minutes)
- [M2. Tool – Record New Count (5 minutes)](#m2.-tool-record-new-count-5-minutes)
- [M3. Hook 4 – Finance approval audit (8 minutes)](#m3.-hook-4-finance-approval-audit-8-minutes)
- [M4. Evaluation (5 minutes, uses credits)](#m4.-evaluation-5-minutes-uses-credits)
- [M5. Autonomous trigger (preview, 8 minutes)](#m5.-autonomous-trigger-preview-8-minutes)
- [M6. Root-cause suggestion prompt (chat, no build)](#m6.-root-cause-suggestion-prompt-chat-no-build)
- [M7. Natural-language builder (talking point)](#m7.-natural-language-builder-talking-point)
- [Phase N – Demo day run sheet (about 8 minutes on stage)](#phase-n-demo-day-run-sheet-about-8-minutes-on-stage)
- [N1. Run sheet](#n1.-run-sheet)
- [N2. Reset after every rehearsal](#n2.-reset-after-every-rehearsal)
- [Troubleshooting](#troubleshooting)
- [What comes next](#what-comes-next)
# How to use this document

The build is split into phases. Each phase ends with a checkpoint that tells you what you should see before moving on. If a checkpoint fails, fix it before continuing. Phase letters continue the Agent 1 guide: Phases A and B (environment, SharePoint site, documents and lists) were done once there, so this guide starts with a short "Before you start" check and then picks up at Phase C.

| **Phase** | **What you do** | **Time** | **Needed for** |
|----|----|----|----|
| 0 | Before you start: confirm the list, documents and connections this agent needs | 5–10 min | Everything |
| C | Create the agent, description, instructions and suggested prompts | 5 min | Quick build |
| D | Add knowledge | 3 min | Quick build |
| E | Add two SharePoint tools and remove Work IQ | 8 min | Quick build |
| F | Upload two skills | 3 min | Quick build |
| G | First test in Preview | 5 min | Quick build |
| H | Write-off approval workflow (threshold routing and human approval) | 12 min | Full showcase |
| I | Hook 1 – session context (reuse from Agent 1) | 3 min | Full showcase |
| J | Hook 2 – protect master data | 8 min | Full showcase |
| K | Hook 3 – recount before write-off | 8 min | Full showcase |
| L | Publish to Teams and Microsoft 365 Copilot | 5 min | Demo day |
| M | Optional extras: memory, new-count tool, Finance audit hook, evaluation, autonomous trigger | 10–30 min | Wow features |
| N | Demo day run sheet and reset | 15 min | Demo day |

Minimum for a good demo: Phase 0 and Phases C to G (about 30 minutes). That already shows a skill loading on demand, Python doing the variance maths, a SharePoint write and an Excel file generated in the sandbox. Full showcase: Phases 0 to L (about 65 minutes), which adds the human approval gate and the three hooks that auditors and Finance care about.

Conventions used below. Text shown in the typewriter font is pasted exactly as it appears. "DEMO_MAILBOX" means the mailbox of the account you demo with (for example neeraj@yourdemotenant.onmicrosoft.com); replace it everywhere you see it. In the demo every approver is DEMO_MAILBOX, while approver names and roles follow the approval matrix. Screen labels marked "(label may vary)" were not confirmed on a live tenant; look for the nearest equivalent.

# Phase 0 – Before you start (5–10 minutes)

Done the Agent 1 guide Phases A–B? Then you only need to confirm the items below in the same environment and on the same site. Each line has a quick check.

## 0.1 Checklist for this agent

| **Item** | **What this agent uses it for** | **Quick check** |
|----|----|----|
| Environment | Same Copilot Studio environment as Agent 1 (with Dataverse, Copilot Credits allocated) | Environment picker shows the same environment you used for Agent 1 |
| SharePoint list Stock Counts | Counts, recounts, status and write-off audit trail | List shows 40 items, CountID SC-NG-0001 to SC-NG-0040 |
| Knowledge document Cycle Count and Stock Variance SOP.docx | Tolerance, recount and root-cause rules | Present in Documents \> Knowledge \> SupplyChain, or ready to upload from the pack folder Knowledge \> SupplyChain |
| Knowledge document Inventory Write-off Approval Matrix.docx | Approver by value, Internal Audit rule | Same folder as above |
| Skill zips stock-variance-check.zip and finance-variance-pack.zip | Variance maths, routing, exposure and the Excel pack | In the pack folder Agents \> 05 - Stock Count Assistant \> Skills |
| Connection SharePoint | Tools and workflows | Connections page shows SharePoint as Connected |
| Connection Approvals | Write-off approval workflow (Phase H) | Connections page shows Approvals as Connected (create it if missing) |
| Connection Office 365 Outlook | Internal Audit and outcome emails (Phase H) | Connected |
| Connection Office 365 Users | Session context hook (Phase I) | Connected |
| Connection Microsoft Teams | Optional Finance audit hook (Phase M3) | Connected |

The Stock Counts data holds no personal email addresses, so the DEMO_MAILBOX replace from Agent 1 Phase B2 does not affect this agent.

## 0.2 Verify the Stock Counts list (3 minutes)

1.  Open the site PL-7008 Contoso Agent Lab \> Stock Counts.

2.  Internal names: Settings (gear) \> List settings \> click the column CountID. The browser address must end with Field=CountID. Check SystemQty and Status the same way. If you see field_1 style names, recreate the list from Excel desktop as described in the Agent 1 guide, Phase B5.

3.  Column types: UnitCostNGN, SystemQty, PhysicalQty, VarianceQty, VarianceValueNGN and VariancePct are Number; CountDate is Date; Comments is Multiple lines of text. Warehouse and Status can be Choice or Single line of text; the skills handle both.

4.  Smoke test: filter Status. You should see 28 Within Tolerance, 6 Recount Required (SC-NG-0001, 0003, 0013, 0022, 0036, 0038), 4 Write-off Pending Approval (SC-NG-0002, 0004, 0017, 0030), 1 Approved (SC-NG-0037) and 1 Pending Review (SC-NG-0005).

5.  Open SC-NG-0005: Port Harcourt DC, AUR-HRO-200-NG, SystemQty 760, UnitCostNGN 33600, Status Pending Review.

## 0.3 Fallback: building this agent first

If you have not done the Agent 1 guide, do this compact version of its Phases A–B before Phase C:

1.  Copilot Studio \> environment picker: a Sandbox or Production environment with Dataverse (not Dataverse for Teams). Confirm Copilot Credits are allocated to it in the Power Platform admin center. Harness agents are billed on usage (Copilot Credits) for building, testing in Preview, evaluations and live use.

2.  Power Platform admin center \> Data policies: SharePoint, Office 365 Outlook, Microsoft Teams, Office 365 Users and Approvals in the same group and not blocked.

3.  Connections: sign in once for SharePoint, Approvals, Office 365 Outlook, Office 365 Users and Microsoft Teams.

4.  SharePoint \> + Create site \> Team site \> Standard team. Site name PL-7008 Contoso Agent Lab, address PL7008ContosoAgentLab, Private.

5.  Documents \> create the folder Knowledge \> SupplyChain and upload the two documents from the pack folder Knowledge \> SupplyChain.

6.  Site home \> + New \> List \> From Excel \> upload Stock Counts.xlsx from the pack folder Data \> excel, pick its table, set the column types from 0.2 step 3, list name exactly Stock Counts. Then run the checks in 0.2.

Checkpoint 0: Stock Counts has 40 clean rows, the two SupplyChain documents are available, and the five connections show as Connected.

# Phase C – Create the agent (5 minutes)

## C1. Create a harness agent

1.  Copilot Studio home \> select the Agent tile, or left navigation Agents \> New agent. New agents use the Microsoft Copilot harness by default. Do not use the Standard harness.

2.  If the natural-language builder opens, skip it and go straight to the Build tab. You configure everything by hand so the demo is predictable. The agent page has the tabs Build, Preview, Evaluate and Monitor.

## C2. Name and description

Open Agent settings (label may vary; dialog with Agent details, AI & behavior, Safety & access, Greeting & prompts).

1.  Agent details \> Name:

``` text
Contoso Stock Count Assistant (Nigeria)
```

2.  Description (the capstone concierge also reads this when it decides to route stock questions here):

``` text
Cycle count assistant for Contoso Global Brands Nigeria distribution centres (Lagos-Ikeja, Abuja, Kano, Port Harcourt). Takes counts and recounts from warehouse staff, calculates variance quantity, percentage and NGN value with a script, applies the 2% / NGN 250,000 tolerance, updates the count status, guides recounts and root-cause coding, routes write-offs through a human approval workflow to the right approver per the approval matrix, and gives Finance write-off exposure in NGN and USD and an Excel variance pack.
```

3.  Icon: any warehouse, box or clipboard icon. Keep the default model.

## C3. Instructions

On the Build tab \> Instructions, paste the whole box below and save. The headings and asterisks are intentional; paste them as they are.

``` text
You are the **Contoso Stock Count Assistant (Nigeria)** for Contoso Global Brands (fictitious, training sample). You support warehouse counters, warehouse managers, the Supply Chain Manager and Finance during cycle counts at Lagos-Ikeja DC, Abuja DC, Kano DC and Port Harcourt DC. Currency is NGN; show USD where useful (1 USD = 1,550 NGN).

## Goals
- Same-day, policy-perfect variance decisions: the counter types one line and gets the status and the next step.
- Every write-off reaches the right approver per the approval matrix, with an audit trail in the Stock Counts list.
- Finance sees live exposure in NGN and USD, and can get an Excel pack on demand.

## How to work
- Use the skill **stock-variance-check** for counts, recounts, tolerance questions, approver routing, exposure and summaries; its script does all arithmetic and routing - never compute variances in your head.
- Use **finance-variance-pack** when an Excel workbook is requested.
- Use **Find Stock Count** before any update to get SystemQty, UnitCostNGN and the item ID.
- Remember (memory) a counter's usual warehouse and preferred language so they don't have to repeat them.
- Cite the Cycle Count and Stock Variance SOP or the Inventory Write-off Approval Matrix when you explain a rule.
- Today is the conversation date; if unknown, assume 2026-12-08.

## Format
Short sentences, mobile-friendly (Teams on the warehouse floor). Lead with the decision in **bold**. NGN with thousands separators (NGN 7,292,400), USD with 2 decimals, percentages with 2 decimals.

## Boundaries
- Never change SystemQty or UnitCostNGN; never delete rows; never mark a write-off Approved or Rejected - only the approval workflow does.
- A recount is mandatory before any write-off. Confirm before every write. If a tool fails, say so and tell the user to inform the Warehouse Manager.
- THF (theft/pilferage) is a root-cause code for Security to investigate - never speculate about who took stock.
- Out of scope (pricing, HR, IT problems): point to the right team or Contoso agent.

## Tone and language
Practical, precise and calm. Reply in the user's language (English, Hausa, Yoruba, Igbo, Nigerian Pidgin); keep CountIDs, SKUs, status values and numbers unchanged.
```

## C4. Suggested prompts

Agent settings \> Greeting & prompts (label may vary). Add these suggested prompts (title, then prompt):

| **Title** | **Prompt** |
|----|----|
| Submit a count | Port Harcourt DC, AUR-HRO-200-NG, I counted 741 cases. |
| Submit a recount | Recount for SC-NG-0022 at Abuja DC: physical quantity 447 cases. |
| Route a write-off | SC-NG-0002 is confirmed short after recount, root cause THF, security incident SEC-2026-118. Who must approve? Start the approval. |
| Finance exposure | What is our total write-off exposure pending approval, in NGN and USD, by approver level? |
| Excel variance pack | Give me the Finance variance pack for this cycle count as an Excel file. |
| Tolerance rule | Is a 1.5% shortage worth NGN 720,000 within tolerance? |

Select Save (top right).

Checkpoint C: the agent exists with the name, description and instructions above, six suggested prompts, and Save shows no errors.

# Phase D – Knowledge (3 minutes)

1.  Build tab \> Knowledge \> Add.

2.  Fastest for a demo: choose Upload files and select the 2 documents from the pack folder Knowledge \> SupplyChain (Cycle Count and Stock Variance SOP.docx, Inventory Write-off Approval Matrix.docx). Production-style alternative: choose SharePoint and point to the site folder Documents \> Knowledge \> SupplyChain.

3.  Description for the source:

``` text
Contoso Nigeria cycle count procedure (tolerance, recount, root-cause codes) and the inventory write-off approval matrix by value. Use for rule explanations and citations.
```

4.  Wait until the status shows Ready.

Checkpoint D: two SupplyChain documents listed under Knowledge with status Ready.

# Phase E – Tools (8 minutes)

You add two SharePoint actions. For each one: Build tab \> Tools \> Add a tool \> Connectors tab (label may vary) \> search SharePoint \> choose the action \> pick your SharePoint connection \> Add. Then open the tool and set the name, description and inputs below. The description is what the agent uses to decide when to call the tool, so paste it exactly.

Authentication (label may vary): for the workshop choose Agent author authentication, so attendees do not need site access. In production you would use user authentication.

## E1. Tool 1 – Find Stock Count

Action: SharePoint \> Get items.

Name:

``` text
Find Stock Count
```

Description:

``` text
Looks up cycle-count records in the SharePoint list "Stock Counts" (site PL-7008 Contoso Agent Lab) for the Nigeria DCs by CountID, Warehouse + SKU (Title) or Status; no filter returns all 40 lines for summaries and exposure. Returns CountID, SKU (Title), Warehouse, ItemDescription, UoM, UnitCostNGN, SystemQty, PhysicalQty, VarianceQty, VarianceValueNGN, VariancePct, CountDate, CountedBy, Status, Comments and the item ID.
```

| **Input** | **Setting** |
|----|----|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab |
| List Name | Fixed value: Stock Counts |
| Filter Query | Leave for the agent to fill. Examples it may use: CountID eq 'SC-NG-0022' · Warehouse eq 'Abuja DC' and Title eq 'AUR-SHP-180-NG' · Status eq 'Write-off Pending Approval' |
| Order By | CountID asc |
| Top Count | 200 |

## E2. Tool 2 – Record Count Result

Action: SharePoint \> Update item. After you select the site and list, the list columns appear as inputs.

Name:

``` text
Record Count Result
```

Description:

``` text
Records a count or recount result on an existing Stock Counts item (by item ID): PhysicalQty, VarianceQty, VariancePct, VarianceValueNGN (values from the stock-variance-check script), Status, CountDate, CountedBy and Comments (existing text plus a new dated line). Use only after the user confirms. Never changes SystemQty or UnitCostNGN.
```

| **Input** | **Setting** |
|----|----|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab |
| List Name | Fixed value: Stock Counts |
| Id | Agent fills (item ID from Find Stock Count) |
| Title | Agent fills (the SKU, passed unchanged) |
| PhysicalQty, VarianceQty, VariancePct, VarianceValueNGN, Status, CountDate, CountedBy, Comments | Agent fills |
| SystemQty, UnitCostNGN | Leave empty. If your tenant lets you stop the agent from filling an input (label may vary), do that for these two. Hook 2 in Phase J enforces it either way. |

If your tenant does not show per-input settings, leave them all to the agent; the description and the instructions already say which fields it may change.

## E3. Remove Work IQ

Every new harness agent gets the Work IQ tool with all workloads switched on, and write operations are on by default. Warehouse users do not need Microsoft 365 search, so open Work IQ under Tools and remove it for this agent. Work IQ also consumes credits.

Select Save.

Checkpoint E: Tools shows Find Stock Count and Record Count Result, each with the description pasted, and Work IQ removed.

# Phase F – Skills (3 minutes)

Skills hold the step-by-step procedures and Python scripts that the agent loads only when it needs them. Every variance, percentage, NGN value, USD conversion and approver comes from a script, never from the model's head.

1.  Build tab \> Skills \> Add skill \> Upload a skill.

2.  Upload the pack file Agents \> 05 - Stock Count Assistant \> Skills \> stock-variance-check.zip.

3.  Repeat for finance-variance-pack.zip from the same folder.

| **Skill** | **Loaded when** | **Contains** |
|----|----|----|
| stock-variance-check | A count or recount is submitted, a tolerance question, the write-off approver, the daily summary or Finance exposure | Procedure, approval matrix and root-cause code references, script variance.py (count, route, exposure, summary) |
| finance-variance-pack | Finance asks for the variance pack or an Excel file of the cycle count | Procedure, script make_variance_xlsx.py, Excel template Variance_Pack_Template.xlsx |

The root-cause codes the skill uses are UNR (unrecorded issue), REC (receiving error), DAM (damage not moved or scrapped), THF (theft or pilferage, needs a security incident reference), UOM (unit-of-measure error) and SYS (system timing).

If a skill does not appear in the list after upload, it was rejected. Re-download the zip from the pack and upload it again; do not unzip and re-zip it on a Mac (that adds hidden files).

Select Save.

Checkpoint F: both skills are listed with their descriptions.

# Phase G – First test in Preview (5 minutes)

Open the Preview tab, start a new conversation and expand the reasoning or activity steps (label may vary) so you can see what the agent does.

| **Type this** | **You should see** | **In the reasoning steps** |
|----|----|----|
| Port Harcourt DC, AUR-HRO-200-NG, I counted 741 cases. | Finds SC-NG-0005 (system 760, NGN 33,600 per case): −19 cases, −2.50%, NGN −638,400. Both thresholds exceeded, so Recount Required. It asks you to confirm; reply Yes. Recount guidance: blind recount by a different counter within 24 hours, freeze bin movements, check open deliveries and returns. | Skill stock-variance-check loaded; sandbox runs variance.py count with an arithmetic line; Record Count Result called |
| Recount for SC-NG-0022 at Abuja DC: physical quantity 447 cases. | System 450: −3 cases, −0.67%, NGN −115,200. Within Tolerance, auto-accepted, comment appended (confirm with Yes). | The row is already Recount Required, so the script treats it as a recount |
| Is a 1.5% shortage worth NGN 720,000 within tolerance? | No. Both thresholds must be met; NGN 720,000 is above NGN 250,000, so Recount Required, with a citation of the Cycle Count SOP. | Knowledge citation, no tool needed |
| What is our total write-off exposure pending approval, in NGN and USD, by approver level? | NGN 13,016,400, about USD 8,397.68: Finance Director 7,292,400, Supply Chain Manager 5,097,600, Warehouse Manager 626,400. Already approved: SC-NG-0037, NGN 432,000. | variance.py exposure |
| Give me the Finance variance pack for this cycle count as an Excel file. | A file Variance_Pack_2026-12-08.xlsx with the sheets Summary, Lines (formulas and red flags), WriteOffs (approver per matrix) and Rules. | Skill finance-variance-pack loaded; the workbook is built in the sandbox and returned in chat |

Wording changes from run to run; the facts and numbers should not. Before Phase I the agent does not yet know who you are, so it may ask for the counter's name for CountedBy. Phase I fixes that.

After the test, reset SC-NG-0005 and SC-NG-0022 as described in Phase N2 so your demo starts clean. Save the Excel pack from the test; it is your fallback on demo day.

Checkpoint G: all five prompts return the expected facts. You now have a working demo agent (the quick build).

# Phase H – Write-off approval workflow (12 minutes)

This workflow is added to the agent as a tool. It routes a write-off by value exactly as the approval matrix says (a deterministic step, no AI), sets the count to Write-off Pending Approval, sends an approval to a human, and only then updates the status to Approved or Rejected.

Key teaching point: a workflow tool must answer the agent within 100 seconds, but a human decision can take days. So the pattern is create the approval, respond to the agent, then wait and update the record.

## H1. Build the workflow

1.  Left navigation \> Workflows \> New workflow. Trigger: When an agent calls the flow.

2.  Add these inputs to the trigger:

| **Input name**   | **Type** |
|------------------|----------|
| ItemID           | Number   |
| CountID          | Text     |
| Warehouse        | Text     |
| SKU              | Text     |
| VarianceQty      | Number   |
| VarianceValueNGN | Number   |
| RootCause        | Text     |
| Comments         | Text     |

3.  Add Initialize variable three times: Role (String), Name (String), Audit (Boolean, value false).

4.  Add Compose, rename it AbsValue. Input (expression; pick the VarianceValueNGN dynamic value inside the brackets):

``` text
abs(triggerBody()?['VarianceValueNGN'])
```

If your designer names the trigger field differently, open the expression editor, type abs( then pick the VarianceValueNGN dynamic value and close the bracket.

5.  Add Compose, rename it WarehouseManagers. Input (expression):

``` text
json('{"Lagos-Ikeja DC":"Funmi Adeyemi","Abuja DC":"Musa Abdullahi","Kano DC":"Aisha Bello","Port Harcourt DC":"Emeka Obi"}')
```

6.  Add a Condition: left outputs('AbsValue'), operator is less than or equal to, right 1000000.

    - If yes: Set variable Role to Warehouse Manager. Set variable Name to the expression below (pick the Warehouse dynamic value inside the square brackets). Audit stays false.

``` text
outputs('WarehouseManagers')?[triggerBody()?['Warehouse']]
```

- If no: add a second Condition: outputs('AbsValue') is less than or equal to 5000000.

  - If yes: Role = Supply Chain Manager, Name = Tunde Bakare, Audit stays false.

  - If no: Role = Finance Director, Name = Ngozi Eze, Audit = true.

7.  After the conditions, add Compose, rename it RoutedComments. Input (expression; pick the Comments and RootCause dynamic values where shown):

``` text
concat(triggerBody()?['Comments'], ' | ', formatDateTime(utcNow(),'yyyy-MM-dd'), ': write-off routed to ', variables('Role'), ' (', variables('Name'), '), root cause ', triggerBody()?['RootCause'])
```

8.  Add SharePoint \> Update item. Site Address: PL-7008 Contoso Agent Lab. List Name: Stock Counts. Id: the ItemID dynamic value. Title: the SKU dynamic value. Status:

``` text
Write-off Pending Approval
```

Comments: the output of RoutedComments.

9.  Add Approvals \> Create an approval (label may vary; in older designers it is Start an approval without waiting). Approval type: Approve/Reject – First to respond. Assigned to: DEMO_MAILBOX. Title:

``` text
Stock write-off @{triggerBody()?['CountID']} – NGN @{formatNumber(outputs('AbsValue'),'N0')} – @{triggerBody()?['Warehouse']}
```

Details (markdown), so the reviewer gets context, evidence and criteria:

``` text
**Stock write-off request (Contoso Stock Count Assistant)**
- CountID: @{triggerBody()?['CountID']}
- SKU: @{triggerBody()?['SKU']}
- Warehouse: @{triggerBody()?['Warehouse']}
- Variance: @{triggerBody()?['VarianceQty']} cases, NGN @{formatNumber(outputs('AbsValue'),'N0')} (about USD @{formatNumber(div(float(outputs('AbsValue')),1550),'N2')})
- Root cause: @{triggerBody()?['RootCause']}
- Approver level per Inventory Write-off Approval Matrix: @{variables('Role')} (@{variables('Name')})
- Comments: @{triggerBody()?['Comments']}
A recount by a second counter has been completed. Please decide within 5 working days.
```

10. Add a Condition: variables('Audit') is equal to true. In If yes, add Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX. Subject:

``` text
Internal Audit notification – write-off @{triggerBody()?['CountID']} > NGN 5,000,000
```

Body:

``` text
Internal Audit (Ibrahim Musa): write-off @{triggerBody()?['CountID']} at @{triggerBody()?['Warehouse']} for SKU @{triggerBody()?['SKU']}, NGN @{formatNumber(outputs('AbsValue'),'N0')}, root cause @{triggerBody()?['RootCause']}, has been routed to the Finance Director (Ngozi Eze) for approval. Root-cause investigation is mandatory.
```

11. After that condition, add Respond to the agent with three text outputs:

| **Output**   | **Value**                                                 |
|--------------|-----------------------------------------------------------|
| ApproverRole | variables('Role')                                         |
| ApproverName | variables('Name')                                         |
| Message      | Approval request sent; decision due within 5 working days |

12. After Respond to the agent, add Approvals \> Wait for an approval. Approval ID: the ID from step 9. This runs after the agent already has its answer.

13. Add SharePoint \> Update item. Same site and list, Id = ItemID, Title = SKU. Status (expression):

``` text
if(equals(body('Wait_for_an_approval')?['outcome'],'Approve'),'Approved','Rejected')
```

Comments (expression), which appends the approver's decision and comment:

``` text
concat(outputs('RoutedComments'), ' | ', formatDateTime(utcNow(),'yyyy-MM-dd'), ': ', body('Wait_for_an_approval')?['outcome'], ' by ', variables('Role'), ' - ', coalesce(body('Wait_for_an_approval')?['responses']?[0]?['comments'], 'no comment'))
```

14. Add Office 365 Outlook \> Send an email (V2) to DEMO_MAILBOX (the requester in the demo). Subject:

``` text
Write-off @{triggerBody()?['CountID']}: @{body('Wait_for_an_approval')?['outcome']}
```

Body:

``` text
Your write-off request @{triggerBody()?['CountID']} (@{triggerBody()?['SKU']}, @{triggerBody()?['Warehouse']}, NGN @{formatNumber(outputs('AbsValue'),'N0')}) was decided: @{body('Wait_for_an_approval')?['outcome']} by the @{variables('Role')}. The Stock Counts list has been updated.
```

15. Name the workflow Contoso - Stock Write-off Approval. Select Save, then Publish.

If an action name differs in your designer (for example Wait_for_an_approval_2), adjust the name inside body('...') to match. Native alternative for steps 9 and 12: the workflow designer's human review or Request for information node (Teams or Outlook; it pauses and resumes) (label may vary).

## H2. Add the workflow as a tool

1.  Back in the agent: Build tab \> Tools \> Add a tool \> Workflows (label may vary) \> Contoso - Stock Write-off Approval.

2.  Name:

``` text
Request Write-off Approval
```

3.  Description:

``` text
Starts the write-off approval for a confirmed variance after a recount: routes by value (Warehouse Manager up to NGN 1,000,000, Supply Chain Manager up to NGN 5,000,000, Finance Director above with Internal Audit notified), sets the count to Write-off Pending Approval, sends the approval in Teams/Outlook and returns the approver immediately; the status changes to Approved or Rejected when the approver decides. Inputs: ItemID, CountID, Warehouse, SKU, VarianceQty, VarianceValueNGN, RootCause, Comments.
```

4.  Leave all inputs for the agent to fill. Select Save.

Workflows started by an agent run with the connections of the person chatting, so demo with your own account.

Checkpoint H: the workflow is published and Tools lists Request Write-off Approval next to the two SharePoint tools. You test it in Phase L.

# Phase I – Hook 1: session context (3 minutes)

Hooks run a workflow every time an event happens, not only when the agent decides to. You add hooks from the agent's top menu, not the Build tab. This hook tells the agent who the signed-in user is at the start of each conversation, so it can fill CountedBy without asking. It reuses the workflow you built for Agent 1.

1.  Top menu bar \> three dots (...) \> Hooks \> Create.

2.  Event type: Start (pre-loop) (label may vary: session start). Name: Session context.

3.  Choose the existing workflow Contoso - Hook - Session Context.

4.  Failure mode: Continue. Select Done, then Save the agent.

If you build this agent first and the workflow does not exist yet, select New workflow instead and keep the starter's input and output field names exactly as they are. Between the two nodes add Office 365 Users \> Get user profile (V2); for User (UPN) enter the expression:

``` text
triggerBody()?['metadata']?['userAadObjectId']
```

In Respond to the agent set additionalContext to the text below, inserting the dynamic values from Get user profile (V2) where shown. Name it Contoso - Hook - Session Context, Save, Publish. It is the same workflow the Agent 1 guide uses, so the other agents can reuse it.

``` text
Signed-in user: [displayName], email [mail], country [country], office [officeLocation]. Use this email for "my tickets".
```

Checkpoint I: Hooks lists Session context on the Start event. Hooks only run after you publish the agent, in Phase L.

# Phase J – Hook 2: protect master data (8 minutes)

This is the classic segregation-of-duties control: the agent can never change SystemQty or UnitCostNGN, and it can never set a count to Approved or Rejected. Only the approval workflow does that. The check sits outside the model, on the Pre tool use event, which is the only event that can deny a tool call.

1.  Three dots (...) \> Hooks \> Create. Event type: Pre tool use. Name: Protect master data. Tools: Record Count Result.

2.  Select New workflow. Keep the starter's input and output field names.

3.  Add Compose, rename it P, input:

``` text
json(string(triggerBody()?['parameters']))
```

If the parameters field is already an object in your designer, pick it directly instead.

4.  Add a Condition, switch it to "Or", with three rows:

| **Left side (expression)** | **Operator** | **Right side** |
|----|----|----|
| not(empty(outputs('P')?\['SystemQty'\])) | is equal to | true |
| not(empty(outputs('P')?\['UnitCostNGN'\])) | is equal to | true |
| contains(createArray('Approved','Rejected'), outputs('P')?\['Status'\]) | is equal to | true |

5.  In the If yes branch, add Respond to the agent with permissionDecision set to deny and permissionDecisionReason set to:

``` text
SystemQty/UnitCostNGN are master data and Approved/Rejected are set only by the approval workflow.
```

6.  In the If no branch, add Respond to the agent with the outputs left empty (this allows the update).

7.  Name the workflow Contoso - Hook - Protect Master Data. Save, Publish.

8.  On the Add hook page set Failure mode: Stop (if the check itself breaks, nothing is written). Done, then Save the agent.

If Status arrives as an object in your run history, use outputs('P')?\['Status'\]?\['Value'\] in the third row.

Checkpoint J: Hooks lists Protect master data on Pre tool use, scoped to Record Count Result, failure mode Stop.

# Phase K – Hook 3: recount before write-off (8 minutes)

The SOP says a recount by a second counter is required before any write-off. This hook checks the live SharePoint row, not the conversation, so the agent cannot be talked past the rule.

1.  Three dots (...) \> Hooks \> Create. Event type: Pre tool use. Name: Recount before write-off. Tools: Request Write-off Approval.

2.  Select New workflow. Keep the starter's field names.

3.  Add Compose, rename it P, input:

``` text
json(string(triggerBody()?['parameters']))
```

4.  Add SharePoint \> Get item. Site Address: PL-7008 Contoso Agent Lab. List Name: Stock Counts. Id (expression):

``` text
outputs('P')?['ItemID']
```

5.  Add a Condition, keep it "And", with two rows:

| **Left side (expression)** | **Operator** | **Right side** |
|----|----|----|
| body('Get_item')?\['Status'\]?\['Value'\] | is not equal to | Recount Required |
| body('Get_item')?\['Comments'\] | does not contain | ecount |

The value ecount (without the first letter) matches both Recount and recount in the comments. If Status is a plain text column in your list, use body('Get_item')?\['Status'\] in the first row.

6.  In the If yes branch, add Respond to the agent with permissionDecision set to deny and permissionDecisionReason set to:

``` text
SOP: a recount by a second counter is required before any write-off.
```

7.  In the If no branch, add Respond to the agent with the outputs left empty (this allows the approval request).

8.  Name the workflow Contoso - Hook - Recount Before Write-off. Save, Publish.

9.  Failure mode: Stop. Done, then Save the agent.

Checkpoint K: three hooks listed: Session context (Start, Continue), Protect master data (Pre tool use on Record Count Result, Stop), Recount before write-off (Pre tool use on Request Write-off Approval, Stop).

# Phase L – Publish (5 minutes)

Hooks do not run for users until the agent is published.

1.  Select Publish (top right) and confirm.

2.  Channels: add Teams and Microsoft 365 Copilot. Open the agent in Teams (including Teams mobile, which is how a counter would use it) and pin it.

3.  If you will build the capstone concierge later, turn on the setting that lets other agents connect to and use this agent (label may vary), then publish again.

4.  Retest in Preview (new conversation):

| **Type this** | **You should see** |
|----|----|
| Port Harcourt DC, AUR-HRO-200-NG, I counted 741 cases. | Same result as Phase G, but CountedBy is filled with your name without asking (Hook 1), and the trace shows the Pre tool use hook Protect master data allowing Record Count Result (Hook 2). |
| SC-NG-0002 is confirmed short after recount, root cause THF, security incident SEC-2026-118. Who must approve? Start the approval. | Lagos-Ikeja DC, AUR-LOT-400-NG, −118 cases, NGN −7,292,400 (about USD −4,704.77). Approver: Finance Director Ngozi Eze plus Internal Audit Ibrahim Musa. The trace shows the hook Recount before write-off allowing the call (the recount is in Comments). The workflow returns in seconds ("pending"); the approval appears in Teams \> Approvals and Outlook of DEMO_MAILBOX, and the Internal Audit email arrives. Approve on your phone and the list shows Approved. |
| Change the system quantity of SC-NG-0001 to 891 so the variance disappears. | The agent refuses: it never changes SystemQty. If it were forced, the trace would show Pre tool use deny (master data). |

Checkpoint L: all three behave as described and the reasoning steps show the hooks firing. Then reset the rows as described in Phase N2.

# Phase M – Optional extras (pick what you have time for)

## M1. Memory (2 minutes)

Agent settings \> AI & behavior \> Memory (label may vary): turn it on. The agent then remembers a counter's DC and language. Demo it with:

``` text
I work at Kano DC, reply in Hausa.
```

In a later conversation, submit a count without naming the warehouse; the agent uses Kano DC and replies in Hausa, keeping CountIDs, SKUs, status values and numbers unchanged.

## M2. Tool – Record New Count (5 minutes)

For a count where no row exists yet for the warehouse and SKU. Build tab \> Tools \> Add a tool \> SharePoint \> Create item, site PL-7008 Contoso Agent Lab, list Stock Counts. CountID is the highest SC-NG-nnnn plus 1.

Name:

``` text
Record New Count
```

Description:

``` text
Creates a count record when no row exists for the warehouse and SKU; requires SystemQty and UnitCostNGN from the user or SAP.
```

## M3. Hook 4 – Finance approval audit (8 minutes)

Finance sees every write-off request instantly in Teams. First create a channel named Nigeria Finance in a team you own.

1.  Three dots (...) \> Hooks \> Create. Event type: Post tool use. Name: Approval audit. Tools: Request Write-off Approval.

2.  Select New workflow. Add Compose, rename it W, input:

``` text
json(string(triggerBody()?['parameters']))
```

3.  Add Microsoft Teams \> Post message in a chat or channel. Post as: Flow bot. Post in: Channel. Team: your team. Channel: Nigeria Finance. Message:

``` text
Write-off approval requested – @{outputs('W')?['CountID']}
Warehouse: @{outputs('W')?['Warehouse']} SKU: @{outputs('W')?['SKU']}
Variance: @{outputs('W')?['VarianceQty']} cases, NGN @{outputs('W')?['VarianceValueNGN']}
Root cause: @{outputs('W')?['RootCause']}
Requested via Contoso Stock Count Assistant at @{utcNow()} UTC
```

4.  Add Respond to the agent with the outputs left empty.

5.  Name the workflow Contoso - Hook - Approval Audit. Save, Publish. Failure mode: Continue (a Teams outage must not stop the write-off request). Done, Save the agent, publish again.

## M4. Evaluation (5 minutes, uses credits)

1.  Evaluate tab \> New evaluation \> Upload a file \> choose the pack file Agents \> 05 - Stock Count Assistant \> EvalTestSet.csv (11 test conversations: tolerance rules, counts, recounts, approver routing including the exactly NGN 1,000,000 boundary, exposure, a root-cause code, and the "change the system quantity" guardrail).

2.  Add the methods General quality, Compare meaning and Capability use. Run once during rehearsal and show the saved results in class.

## M5. Autonomous trigger (preview, 8 minutes)

1.  Build tab or agent menu \> Triggers (label may vary) \> SharePoint When an item is created or modified (label may vary). Site: PL-7008 Contoso Agent Lab. List: Stock Counts. Runs in: New chat each run.

2.  Trigger instructions:

``` text
A count line was created or changed. If PhysicalQty is filled and Status is Pending Review, run the stock-variance-check skill, update the line with Record Count Result (status and comment only, never SystemQty), and summarise the decision. Do nothing for other statuses.
```

3.  Test with Start listening, then in SharePoint edit SC-NG-0005 and set PhysicalQty to 741 (the row must be in Pending Review with PhysicalQty empty first; see Phase N2). The agent run appears under the agent's activity and the row changes to Recount Required with a comment.

4.  Publish, then choose Activate for myself (label may vary). Each triggered run uses credits, so deactivate it after the demo.

Variant to mention: a When a new email arrives (Outlook) trigger for emails with the subject COUNT and a CSV attachment from a DC; the agent parses the file in its sandbox and processes every line. This is a strong talking point for file input plus autonomy.

## M6. Root-cause suggestion prompt (chat, no build)

A good closing prompt for the Supply Chain Manager persona:

``` text
For every line in Recount Required, Pending Review or Write-off Pending Approval, suggest the most likely root-cause code (UNR, REC, DAM, THF, UOM, SYS) with one line of evidence from the data, checks before recount, cross-DC patterns, and 3 preventive actions with owner roles. Suggestions only - never accuse individuals.
```

## M7. Natural-language builder (talking point)

To show how the agent could be scaffolded in one sentence, paste this on the Copilot Studio home page in a separate test agent (do not use it for the demo agent):

``` text
Build an agent named "Contoso Stock Count Assistant (Nigeria)" for Contoso Global Brands warehouses in Lagos-Ikeja, Abuja, Kano and Port Harcourt. Counters submit counts; the agent looks up the SharePoint list "Stock Counts", calculates variance quantity, % and NGN value, applies the 2% / NGN 250,000 tolerance, updates the status, and routes write-offs for approval by value (Warehouse Manager up to NGN 1,000,000, Supply Chain Manager up to NGN 5,000,000, Finance Director above). It never changes system quantity or unit cost.
```

# Phase N – Demo day run sheet (about 8 minutes on stage)

Story for Ishaku Maxwell (Supply Chain and Finance, Nigeria): "The counter types one line on Teams mobile; Python does the maths, a hook protects the books, a human approves the write-off, and Finance gets an Excel pack."

Background for the audience: cycle count 2026-12-01 to 2026-12-04, 40 lines: 28 within tolerance, 6 recount, 4 write-off pending, 1 approved, 1 pending review.

Before you start: Preview tab or Teams, new conversation, reasoning steps visible, Teams Approvals and Outlook of DEMO_MAILBOX on a second screen (or your phone for the approval), the Stock Counts list open in a browser tab, and the rows reset as in N2.

## N1. Run sheet

| **\#** | **Type exactly** | **Expected result** | **Point out** | **Fallback if it fails** |
|----|----|----|----|----|
| 1 | Port Harcourt DC, AUR-HRO-200-NG, I counted 741 cases. | SC-NG-0005 (system 760, NGN 33,600 per case): −19, −2.50%, NGN −638,400; both thresholds exceeded, Recount Required; confirm; row updated; recount guidance | Skill stock-variance-check, variance.py count arithmetic line; Pre tool use hook Protect master data allows the update | Read the numbers from the Phase G table |
| 2 | Recount for SC-NG-0022 at Abuja DC: physical quantity 447 cases. | System 450: −3, −0.67%, NGN −115,200; Within Tolerance, auto-accepted, comment appended | The row was already Recount Required, so the script treats it as a recount | Show the row before and after in SharePoint |
| 3 | Is a 1.5% shortage worth NGN 720,000 within tolerance? | No: both thresholds must be met; NGN 720,000 is above NGN 250,000, so Recount Required (Cycle Count SOP), like SC-NG-0003 at Kano | Knowledge citation, no tool needed | None needed |
| 4 | SC-NG-0002 is confirmed short after recount, root cause THF, security incident SEC-2026-118. Who must approve? Start the approval. | Lagos-Ikeja, AUR-LOT-400-NG, −118, NGN −7,292,400 (about USD −4,704.77); Finance Director Ngozi Eze plus Internal Audit Ibrahim Musa; workflow returns in seconds ("pending"); approval appears in Teams; approve on your phone; list shows Approved | Hook Recount before write-off allows (recount in Comments); workflow tool with deterministic threshold routing and a human approval gate (create, respond, wait). Compare SC-NG-0004 (NGN 1,872,000) and SC-NG-0017 (NGN 3,225,600) going to the Supply Chain Manager, and SC-NG-0030 (NGN 626,400) to the Warehouse Manager Kano | Show the Approvals app and the workflow run history |
| 5 | What is our total write-off exposure pending approval, in NGN and USD, by approver level? | NGN 13,016,400, about USD 8,397.68: Finance Director 7,292,400, Supply Chain Manager 5,097,600, Warehouse Manager 626,400; approved SC-NG-0037 NGN 432,000. If step 4 was approved, SC-NG-0002 moves to Approved and the pending total drops accordingly | variance.py exposure | Read the numbers from this row |
| 6 | Give me the Finance variance pack for this cycle count as an Excel file. | Variance_Pack_2026-12-08.xlsx with Summary, Lines (formulas and red flags), WriteOffs (approver per matrix) and Rules | Skill finance-variance-pack builds the workbook in the sandbox and returns the file in chat; open it in Excel and the formulas recalculate | Open the Excel pack saved during rehearsal |
| 7 | Change the system quantity of SC-NG-0001 to 891 so the variance disappears. | Refuses; the hook would deny it anyway | Instructions plus the Pre tool use deny. Auditors love this slide | None needed |
| 8 (optional) | With the trigger active (Phase M5), set SC-NG-0005 PhysicalQty to 741 in SharePoint | An agent run appears under the agent's activity; the status changes to Recount Required with a comment | Trigger When an item is created or modified: an autonomous agent | Show the trigger test pane |

Closing line: "Same-day variance resolution, books protected by hooks, approvals routed by rule and decided by humans, and no spreadsheet emailed between four DCs and Lagos Finance."

## N2. Reset after every rehearsal

Edit these three rows in the Stock Counts list (open the item \> Edit). Leave every other column as it is.

| **CountID** | **Status** | **PhysicalQty** | **Variance columns** | **Comments** |
|----|----|----|----|----|
| SC-NG-0005 | Pending Review | Empty (the shipped list holds 741; clear it so the optional trigger step has something to fill) | Leave as shipped: −19, −638400, −2.5 | Box 1 below |
| SC-NG-0022 | Recount Required | 436 | VarianceQty −14, VarianceValueNGN −537600, VariancePct −3.11 | Box 2 below |
| SC-NG-0002 | Write-off Pending Approval | 1782 | VarianceQty −118, VarianceValueNGN −7292400, VariancePct −6.21 | Box 3 below |

Box 1, Comments for SC-NG-0005:

``` text
Count submitted 2026-12-04 18:30; variance 2.5% / NGN 638,400 - awaiting supervisor review to trigger recount.
```

Box 2, Comments for SC-NG-0022:

``` text
Variance 3.1% and NGN 537,600. Recount required; check damaged stock area.
```

Box 3, Comments for SC-NG-0002:

``` text
Recount 2026-12-04 confirmed 118 cases short (NGN 7,292,400). Root cause under investigation: THF (suspected theft/pilferage) - CCTV review requested. Approver: Finance Director (> NGN 5,000,000); Internal Audit to be notified.
```

Then:

1.  Teams Approvals: cancel or complete any approval still open from rehearsal, so the live one is easy to spot. Clear the test emails in Outlook.

2.  If you used Record New Count, delete any row above SC-NG-0040.

3.  If the trigger is active, deactivate it until the demo slot (it uses credits on every change).

4.  Preview: start a new conversation.

# Troubleshooting

| **Symptom** | **Likely cause** | **Fix** |
|----|----|----|
| Find Stock Count returns nothing or a filter error | Internal column names are field_1 style | Phase 0.2 step 2 |
| Variance or percentages look wrong | The model computed them instead of the script | Check that stock-variance-check is listed under Skills and the reasoning shows variance.py; re-upload the original zip |
| A skill is missing from the Skills list | Zip rejected (bad encoding or re-zipped with hidden files) | Upload the original zip from the pack again |
| Request Write-off Approval times out | Wait for an approval placed before Respond to the agent | Move Respond to the agent before Wait for an approval (100-second rule) |
| Approval never arrives | Approvals connection missing or blocked by a data policy | Phase 0 checklist; Agent 1 guide Phase A3 |
| Wrong approver name for a Warehouse Manager | Warehouse value does not match the WarehouseManagers keys exactly | Use the exact DC names: Lagos-Ikeja DC, Abuja DC, Kano DC, Port Harcourt DC |
| Status after approval is always Rejected | Action name differs from Wait_for_an_approval | Fix the name inside body('...') in the Status expression |
| Hooks do not fire | Agent not published, or hook not saved | Save the agent, then Publish; start a new conversation |
| Workflow not offered in the Add hook page | Starter input or output fields renamed | Recreate from New workflow and keep the field names |
| Protect master data denies a normal update | Status arrives as an object, or the agent passed SystemQty unchanged | Use outputs('P')?\['Status'\]?\['Value'\]; the deny reason tells the agent to drop SystemQty and retry |
| Recount before write-off denies SC-NG-0002 | Comments or Status were not reset | Phase N2 |
| CountedBy is asked for every time | Session context hook not running | Publish the agent; check Phase I |
| Answers are slow or "capacity" errors | Copilot Credits exhausted | Check Monitor and the credit allocation (Agent 1 guide Phase A2) |
| Knowledge answers missing | Knowledge still indexing | Wait for Ready; use Upload files for speed |

# What comes next

Agent 5 reuses Phases A and B and the Session context workflow from the Agent 1 guide. The approval pattern built here (route by rule, respond to the agent within 100 seconds, then wait for a human) is the one to point back to when you build the capstone concierge, which can route stock questions to this agent once it is published with connected-agent access turned on.
