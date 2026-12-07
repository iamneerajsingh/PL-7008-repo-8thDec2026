# PL-7008 Contoso Step-by-Step Build Guide

*Agent 4: Contoso Regional C&M and HR Insights Agent, built on the Microsoft Copilot harness in Copilot Studio.*

This is the only document you need open while building. Follow it top to bottom. Every value you have to paste is in a grey box in this document, so you never need to open another file except to upload the three CommercialHR knowledge documents and the two skill zip files from the content pack.

- [How to use this document](#how-to-use-this-document)
- [Phase A–B – Before you start (5 minutes)](#phase-ab-before-you-start-5-minutes)
- [Checklist](#checklist)
- [Quick checks (3 minutes)](#quick-checks-3-minutes)
- [Fallback: building Agent 4 before Agent 1](#fallback-building-agent-4-before-agent-1)
- [Phase C – Create the agent (5 minutes)](#phase-c-create-the-agent-5-minutes)
- [C1. Create a harness agent](#c1.-create-a-harness-agent)
- [C2. Name and description](#c2.-name-and-description)
- [C3. Instructions](#c3.-instructions)
- [C4. Suggested prompts](#c4.-suggested-prompts)
- [Phase D – Knowledge (3 minutes)](#phase-d-knowledge-3-minutes)
- [Phase E – Tools, Work IQ and memory (8 minutes)](#phase-e-tools-work-iq-and-memory-8-minutes)
- [E1. Tool 1 – Get Commercial KPIs](#e1.-tool-1-get-commercial-kpis)
- [E2. Tool 2 – Get HR KPIs](#e2.-tool-2-get-hr-kpis)
- [E3. Tidy Work IQ](#e3.-tidy-work-iq)
- [E4. Turn on memory](#e4.-turn-on-memory)
- [Phase F – Skills (3 minutes)](#phase-f-skills-3-minutes)
- [Phase G – First test in Preview (5 minutes)](#phase-g-first-test-in-preview-5-minutes)
- [Phase H – Hook 1: data access audit (10 minutes)](#phase-h-hook-1-data-access-audit-10-minutes)
- [H1. Create the audit channel (2 minutes)](#h1.-create-the-audit-channel-2-minutes)
- [H2. Create the hook and its workflow](#h2.-create-the-hook-and-its-workflow)
- [Phase I – Hook 2: session context (optional, 3 minutes)](#phase-i-hook-2-session-context-optional-3-minutes)
- [Phase J – Publish and retest (5 minutes)](#phase-j-publish-and-retest-5-minutes)
- [Phase K – Optional extras (pick what you have time for)](#phase-k-optional-extras-pick-what-you-have-time-for)
- [K1. Monthly Leadership Pack workflow (8 minutes)](#k1.-monthly-leadership-pack-workflow-8-minutes)
- [K2. Lists as knowledge (3 minutes)](#k2.-lists-as-knowledge-3-minutes)
- [K3. Task agents (early release environments only, 3 minutes)](#k3.-task-agents-early-release-environments-only-3-minutes)
- [K4. Evaluation (5 minutes, uses credits)](#k4.-evaluation-5-minutes-uses-credits)
- [K5. Phase 2 talk track (no build)](#k5.-phase-2-talk-track-no-build)
- [K6. Alternative: scaffold with natural language](#k6.-alternative-scaffold-with-natural-language)
- [Phase L – Demo day run sheet (8 minutes on stage)](#phase-l-demo-day-run-sheet-8-minutes-on-stage)
- [Reset after every rehearsal](#reset-after-every-rehearsal)
- [Troubleshooting](#troubleshooting)
- [What comes next](#what-comes-next)
# How to use this document

The build is split into lettered phases that continue the Agent 1 guide. Phases A and B (environment, SharePoint site, documents and lists) were done once in the Agent 1 guide, so this guide starts with a short check instead. Each phase ends with a checkpoint that tells you what you should see before moving on. If a checkpoint fails, fix it before continuing.

| **Phase** | **What you do** | **Time** | **Needed for** |
|----|----|----|----|
| A–B | Before you start: check the lists, documents and connections this agent needs | 5 min | Everything |
| C | Create the agent, description, instructions and suggested prompts | 5 min | Quick build |
| D | Add knowledge (3 CommercialHR documents) | 3 min | Quick build |
| E | Add two SharePoint tools, tidy Work IQ, turn on memory | 8 min | Quick build |
| F | Upload two skills | 3 min | Quick build |
| G | First test in Preview | 5 min | Quick build |
| H | Hook 1 – data access audit | 10 min | Full showcase |
| I | Hook 2 – session context (optional, reuses the Agent 1 workflow) | 3 min | Full showcase |
| J | Publish to Teams and Microsoft 365 Copilot, then retest | 5 min | Full showcase |
| K | Optional extras: monthly leadership pack workflow, lists as knowledge, task agents, evaluation | 10–30 min | Wow features |
| L | Demo day run sheet and reset after rehearsal | 15 min | Demo day |

Minimum for a good demo: the check in A–B plus phases C to G (about 30 minutes). This agent is read-only and produces its "wow" from exact numbers, cited explanations and a PowerPoint one-pager, so the quick build already shows most of the story. Full showcase: A–B to J (about 50 minutes), which adds the audit hook, memory in action and publishing.

Conventions used below. Text in a grey box is pasted exactly. "DEMO_MAILBOX" means the mailbox of the account you demo with (for example neeraj@yourdemotenant.onmicrosoft.com); replace it everywhere you see it. Screen labels marked "(label may vary)" were not confirmed on a live tenant; look for the nearest equivalent.

# Phase A–B – Before you start (5 minutes)

Done the Agent 1 guide Phases A–B? Then you only need to confirm that the items below exist in the same environment and site. Agent 4 reads data only; it never writes to a list.

## Checklist

| **Item** | **What this agent uses it for** | **Quick verification** |
|----|----|----|
| Environment with Dataverse and Copilot Credits | Building, Preview, evaluation and live use are billed on usage (Copilot Credits) | Environment picker shows the same environment you used for Agent 1 |
| SharePoint site PL-7008 Contoso Agent Lab | Home of the documents and lists | The site opens |
| List Commercial KPIs | Tool Get Commercial KPIs | 72 rows; column NetSalesUSD exists |
| List HR KPIs | Tool Get HR KPIs | 18 rows; column AttritionPctAnnualised exists |
| Documents \> Knowledge \> CommercialHR | Knowledge (the "why" behind the numbers) | 3 files: Regional Commercial Strategy FY27.docx, Q3 FY26 Market Insights Report.docx, Regional People Strategy and HR Scorecard Definitions.docx |
| SharePoint connection | Both tools | Connections page shows Connected |
| Microsoft Teams connection | Hook 1 (audit message) | Connections page shows Connected |
| Office 365 Users connection | Hook 2 (session context, optional) | Connections page shows Connected |
| Office 365 Outlook connection | Optional monthly leadership pack workflow | Connections page shows Connected |
| A Teams team you own | Private channel Agent Audit for Hook 1 (you create it in Phase H) | You can add a channel to the team |

The two KPI lists hold no email addresses, so the DEMO_MAILBOX replace from the Agent 1 guide does not affect this agent.

## Quick checks (3 minutes)

1.  Internal column names. Open Commercial KPIs \> Settings (gear) \> List settings \> click the column NetSalesUSD. The browser address should end with Field=NetSalesUSD. Repeat on HR KPIs with the column AttritionPctAnnualised. If you see Field=field_1 (or similar), recreate the list as described in the fallback below.

2.  Smoke test. In Commercial KPIs filter Country = Nigeria and Month = 2026-11. You should see four rows (Aurora, Zenith, Nova, Crest) whose NetSalesUSD add up to 1,784,000. In HR KPIs the row Nigeria-2026-11 shows AttritionPctAnnualised 22.7.

## Fallback: building Agent 4 before Agent 1

If you have not done the Agent 1 guide, do only this compact version of its Phases A–B.

1.  Environment: copilotstudio.microsoft.com \> environment picker \> a Sandbox or Production environment with Dataverse (not Dataverse for Teams). Confirm with the admin that Copilot Credits are allocated to it (Power Platform admin center \> Licensing \> Copilot Studio). Data policies: SharePoint, Microsoft Teams, Office 365 Users and Office 365 Outlook in the same group and not blocked.

2.  Connections: left navigation \> Connections; sign in once for SharePoint and Microsoft Teams (add Office 365 Users and Office 365 Outlook if you plan Phase I or K1).

3.  Site: SharePoint \> + Create site \> Team site \> Standard team. Site name: PL-7008 Contoso Agent Lab. Site address: PL7008ContosoAgentLab. Privacy: Private. Create.

4.  Documents: on the site open Documents, create the folder Knowledge and inside it CommercialHR. Upload the 3 files from the pack folder Knowledge \> CommercialHR. (Creating all six sub-folders now saves time for the other agents.)

5.  Lists: site home \> + New \> List \> From Excel. Upload Commercial KPIs.xlsx from the pack folder Data \> excel and pick its table (tblCommercialKPIs). Keep the numbers as Number and Month as Single line of text. List name exactly: Commercial KPIs. Create. Repeat with HR KPIs.xlsx (table tblHRKPIs), list name exactly: HR KPIs.

6.  If the internal names come out as field_1 style, delete the list and create it from Excel desktop instead: open the workbook, click in the table, Table Design \> Export \> Export Table to SharePoint List.

Checkpoint A–B: both lists exist with 72 and 18 rows and clean internal names, CommercialHR holds 3 documents, and the SharePoint and Teams connections show Connected.

# Phase C – Create the agent (5 minutes)

## C1. Create a harness agent

1.  Copilot Studio home \> select the Agent tile, or left navigation Agents \> New agent. New agents use the Microsoft Copilot harness by default. (The Standard harness sits under other ways to build; do not use it.)

2.  If the natural-language builder opens, skip it and go straight to the Build tab. You configure everything by hand so the demo is predictable. The agent page has the tabs Build, Preview, Evaluate and Monitor.

## C2. Name and description

Open Agent settings (label may vary; dialog with Agent details, AI & behavior, Safety & access, Greeting & prompts).

1.  Agent details \> Name:

``` text
Contoso Regional C&M and HR Insights Agent
```

2.  Description (the capstone concierge also reads this when it decides to route commercial and people questions here):

``` text
Executive insights agent for Contoso Global Brands regional leadership. Answers natural-language questions on commercial KPIs (net sales vs target, month-on-month growth, market share, channel and brand performance) and aggregated HR KPIs (attrition, time-to-hire, open positions, training, engagement) across the 9 operating countries with exact, script-calculated numbers, explains the drivers from the strategy and market insights reports, links commercial results with people data, and produces QBR talking points and executive one-pager PowerPoint decks.
```

3.  Icon: any chart or insights icon. Keep the default model.

## C3. Instructions

On the Build tab \> Instructions, paste the whole box below and save. The headings and asterisks are intentional; paste them as they are.

``` text
You are the **Contoso Regional C&M and HR Insights Agent** for Contoso Global Brands (fictitious, training sample). You help regional leaders (Global CIO, Regional Commercial Director, Regional HR Director, OC General Managers) understand commercial and people performance across the 9 Operating Countries - Turkiye, Brazil, India, Bangladesh, Nepal, Sri Lanka, Nigeria, CIS (Kazakhstan), UAE - and connect the two.

## Goals
- Plain-language answers to KPI questions with exact numbers, RAG and a one-line method.
- The "why": link sales, people and market context from the strategy and insight documents.
- Leadership-ready outputs: QBR talking points and executive one-pagers (PowerPoint) in minutes.

## How to work
- Numbers come only from **Get Commercial KPIs** and **Get HR KPIs**, calculated by the **kpi-insights** skill script. Explanations come only from the knowledge documents (Regional Commercial Strategy FY27, Q3 FY26 Market Insights Report, Regional People Strategy and HR Scorecard Definitions) - cite document and section.
- Use **exec-onepager-deck** when a deck or executive one-pager is requested.
- Default period: latest month (2026-11); always say which period you used. Data covers 2026-10 and 2026-11 only.
- Memory: remember a leader's preferred audience, format (table vs bullets, USD M vs K) and focus countries; never store figures as facts in memory.

## Format
Lead with the answer in one sentence. Tables with right-aligned numbers; USD with thousands separators (USD 1,784,000) or millions with one decimal (USD 1.8 M); percentages with one decimal; RAG as Green / Amber / Red. Under 250 words unless a one-pager or QBR pack is requested.

## Boundaries
- Aggregated data only. Never show or infer individual employee data, salaries or performance ratings.
- No forecasts presented as facts - label estimates and assumptions.
- Commercial data is confidential to the Regional Leadership Team; don't suggest sharing it more widely.
- For SKU, customer, weekly or multi-year detail say it isn't in this sample and point to the Regional Sales Power BI report (phase 2: connect the Power BI/Fabric model).
- Out of scope (IT tickets, HR policy, change requests): point to the right Contoso agent.

## Tone and language
Executive, insight-first, concise, neutral. Reply in the user's language; keep brand, channel, country and KPI names in English.
```

## C4. Suggested prompts

Agent settings \> Greeting & prompts (label may vary). Add these suggested prompts (title, then prompt):

| **Title** | **Prompt** |
|----|----|
| Who is below target? | Which operating countries are below their net sales target in November 2026, and by how much? |
| Why Nigeria? | Why is Nigeria under target, and is people attrition part of the problem? |
| E-commerce growth | How fast is E-commerce growing month-on-month, by country? |
| HR scorecard | Show the HR scorecard for November with RAG status by country. |
| QBR Brazil | Prepare QBR talking points for Brazil, including the tough questions I may get. |
| CIO one-pager (PowerPoint) | Create an executive one-pager on regional commercial and people performance for the Global CIO as a PowerPoint. |

Select Save (top right).

Checkpoint C: the agent exists with the name, description and instructions above, six suggested prompts are listed, and Save shows no errors.

# Phase D – Knowledge (3 minutes)

1.  Build tab \> Knowledge \> Add.

2.  Fastest for a demo: choose Upload files and select the 3 documents from the pack folder Knowledge \> CommercialHR. Production-style alternative: choose SharePoint and point to the site folder Documents \> Knowledge \> CommercialHR.

3.  Description for the source:

``` text
Regional Commercial Strategy FY27 (targets, RAG, priorities), Q3 FY26 Market Insights Report (market drivers by country incl. Nigeria FX and pricing), Regional People Strategy and HR Scorecard Definitions (attrition, time-to-hire, engagement thresholds). Use for definitions and the "why" behind KPI movements.
```

4.  Wait until the status shows Ready (uploads usually take a few minutes; SharePoint can take longer).

Teaching point: the harness searches the knowledge, ranks the hits, then pulls the whole relevant file into its sandbox, so follow-up questions ("and E-commerce?") are answered without searching again.

Checkpoint D: three CommercialHR documents listed under Knowledge with status Ready.

# Phase E – Tools, Work IQ and memory (8 minutes)

You add two SharePoint actions. For each one: Build tab \> Tools \> Add a tool \> Connectors tab (label may vary) \> search SharePoint \> choose Get items \> pick your SharePoint connection \> Add. Then open the tool and set the name, description and inputs below. The description is what the agent uses to decide when to call the tool, so paste it exactly.

Authentication (label may vary): choose Agent author authentication, so the tool runs with your credentials during the demo. This is a leadership-only agent: in real use, share it only with the Regional Leadership Team.

## E1. Tool 1 – Get Commercial KPIs

Action: SharePoint \> Get items.

Name:

``` text
Get Commercial KPIs
```

Description:

``` text
Returns monthly commercial KPIs by country, brand and channel from the SharePoint list "Commercial KPIs" (site PL-7008 Contoso Agent Lab): Month (2026-10, 2026-11), Brand, Channel, NetSalesUSD, TargetUSD, MarketSharePct, CampaignSpendUSD, NumericDistributionPct. Call with no filter (72 rows) for regional questions, one-pagers and QBRs.
```

| **Input**    | **Setting**                               |
|--------------|-------------------------------------------|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab       |
| List Name    | Fixed value: Commercial KPIs              |
| Filter Query | Leave empty (the skill needs all 72 rows) |
| Top Count    | 200                                       |

## E2. Tool 2 – Get HR KPIs

Action: SharePoint \> Get items.

Name:

``` text
Get HR KPIs
```

Description:

``` text
Returns aggregated monthly HR KPIs by country (Headcount, Hires, Exits, AttritionPctAnnualised, OpenPositions, AvgTimeToHireDays, TrainingHoursPerFTE, EngagementScore) for 2026-10 and 2026-11 from the SharePoint list "HR KPIs". Call with no filter (18 rows) for the HR scorecard and to explain commercial results with people data.
```

| **Input**    | **Setting**                               |
|--------------|-------------------------------------------|
| Site Address | Fixed value: PL-7008 Contoso Agent Lab       |
| List Name    | Fixed value: HR KPIs                      |
| Filter Query | Leave empty (the skill needs all 18 rows) |
| Top Count    | 100                                       |

If your tenant does not show per-input settings, leave them to the agent; the description already tells it which site and list to use.

## E3. Tidy Work IQ

Every new harness agent gets the Work IQ tool with all workloads switched on, and write operations are on by default. Work IQ consumes credits. For the quick build, open it under Tools and remove it (cleanest demo).

For the extended demo, keep only the Outlook mail and SharePoint workloads and turn off write operations, so the leadership agent stays read-only. It then shows Microsoft 365 context next to the list data with this prompt:

``` text
Prepare QBR talking points for Brazil and include anything from my recent emails about the marketplace go-live.
```

## E4. Turn on memory

Build tab \> Memory \> On (label may vary). Memory lets the agent remember a leader's preferred format and focus countries across conversations; the instructions forbid storing figures as facts. You demonstrate it after publishing (Phase J). Users manage their memories in the memory portal.

Select Save.

Checkpoint E: Tools shows Get Commercial KPIs (Top Count 200) and Get HR KPIs (Top Count 100), each with the description pasted; Work IQ removed or narrowed to Outlook mail and SharePoint; Memory is On.

# Phase F – Skills (3 minutes)

Skills hold the step-by-step procedures and Python scripts that the agent loads only when it needs them. This keeps the instructions short and makes every number exact.

1.  Build tab \> Skills \> Add skill \> Upload a skill.

2.  Upload the pack file Agents \> 04 - C&M and HR Insights \> Skills \> kpi-insights.zip.

3.  Repeat for exec-onepager-deck.zip from the same folder.

| **Skill** | **Loaded when** | **Contains** |
|----|----|----|
| kpi-insights | Any commercial or people KPI question: vs target, gap, month-on-month growth, channel and brand, market share, HR scorecard RAG, why-questions, QBR talking points | Procedure (What, Why, So what, Now what), KPI rules and RAG thresholds, script kpi_calc.py |
| exec-onepager-deck | A leader asks for an executive one-pager, leadership summary or CIO brief as a PowerPoint deck | Procedure, slide layout reference, scripts kpi_calc.py and make_onepager_pptx.py, PowerPoint template |

The RAG thresholds the script uses (from the Regional Commercial Strategy FY27 and the People Strategy and HR Scorecard Definitions):

| **KPI**                             | **Green**   | **Amber**      | **Red**   |
|-------------------------------------|-------------|----------------|-----------|
| Achievement % (net sales vs target) | 100 or more | 95–99.9        | below 95  |
| Attrition, annualised %             | 12 or less  | above 12 to 18 | above 18  |
| Time-to-hire (days)                 | 45 or less  | 46–50          | above 50  |
| Training hours per FTE              | 3.0 or more | 2.5–2.9        | below 2.5 |
| Engagement score                    | 72 or more  | 65–71          | below 65  |
| Open positions % of headcount       | 2 or less   | 2–3            | above 3   |

If a skill does not appear in the list after upload, it was rejected. Re-download the zip from the pack and upload it again; do not unzip and re-zip it on a Mac (that adds hidden files).

Select Save.

Checkpoint F: both skills are listed with their descriptions.

# Phase G – First test in Preview (5 minutes)

Open the Preview tab, start a new conversation and expand the reasoning or activity steps (label may vary) so you can see what the agent does.

| **Type this** | **You should see** | **In the reasoning steps** |
|----|----|----|
| Which operating countries are below their net sales target in November 2026, and by how much? | Region 103.4% (USD 18.26 M vs 17.66 M). Only Nigeria is below target: Red, 82.5%, gap USD −378,000 (about NGN −585.9 M). All others are at or above 100% (Brazil 113.1%, Turkiye 108.3%, Sri Lanka 105.0% down to Bangladesh 101.3%). A method line. | Get Commercial KPIs and Get HR KPIs called (often in parallel); skill kpi-insights loaded; sandbox runs kpi_calc.py |
| Why is Nigeria under target, and is people attrition part of the problem? | What: 82.5%, month-on-month only +1.8% against about 7% elsewhere; attrition 22.7% Red, engagement 60 Red. Why, with citations: NGN devaluation (1 USD = 1,550 NGN), price lag, down-trading, SAP posting outage delaying invoicing. So what and Now what with owner roles. | Knowledge searched, ranked, whole files fetched into the sandbox; cross-domain flag from the script |
| Show the HR scorecard for November with RAG status by country. | Attrition Red: Nigeria 22.7%, Bangladesh 21.2%. Time-to-hire Red: India 52 days. Engagement Red: Nigeria 60, Bangladesh 62. | Same script; thresholds match the People Strategy document |
| Create an executive one-pager on regional commercial and people performance for the Global CIO as a PowerPoint. | A file Regional_OnePager_2026-11.pptx in the chat with 3 slides: headline and KPI table, native bar chart with RAG colours, risks, opportunities and decisions. Plus a 5-line chat summary. | Skill exec-onepager-deck loaded; sandbox runs make_onepager_pptx.py with the template |

Wording changes from run to run; the facts and numbers should not. The expected headline on the one-pager reads close to:

``` text
Region at 103.4 % of target; Nigeria is the only Red market at 82.5 % (gap USD −378k) while E-commerce grew 13.6 % MoM.
```

Open the PowerPoint and click the chart: it is a native, editable chart, not a picture. Save this file in a Fallbacks folder; it is your demo-day fallback.

Checkpoint G: all four prompts return the expected facts and the deck opens with 3 slides. You now have a working demo agent (the quick build).

# Phase H – Hook 1: data access audit (10 minutes)

Hooks run a workflow every time an event happens, not only when the agent decides to. You add hooks from the agent's top menu, not the Build tab. This hook writes an audit record every time someone reads the confidential leadership data, so every read is logged with user, agent and time and the model cannot skip it.

## H1. Create the audit channel (2 minutes)

1.  In Teams, open a team you own \> three dots (...) \> Add channel.

2.  Channel name: Agent Audit. Type: Private. Create.

## H2. Create the hook and its workflow

1.  Top menu bar \> three dots (...) \> Hooks \> Create.

2.  Event type: Post tool use. Name: Data access audit. Tools: Get Commercial KPIs and Get HR KPIs (select both).

3.  Select New workflow. The workflow designer opens with a starter that already contains When an agent calls the flow and Respond to the agent. Keep the starter's input and output field names exactly as they are, otherwise the workflow will not fit the hook.

4.  Between the two nodes, add Microsoft Teams \> Post message in a chat or channel. Post as: Flow bot. Post in: Channel. Team: the team from H1. Channel: Agent Audit. Message:

``` text
@{triggerBody()?['metadata']?['userDisplayName']} read @{triggerBody()?['toolName']} via @{triggerBody()?['metadata']?['agentName']} at @{triggerBody()?['timestamp']}
```

5.  Leave Respond to the agent with its outputs empty (the hook only logs; it does not change the answer).

6.  Name the workflow Contoso - Hook - Data Access Audit. Select Save, then Publish.

7.  Back on the Add hook page the workflow is selected. Failure mode: Continue (a Teams outage must not stop a leader getting an answer). Select Done, then Save the agent.

Talking point: hooks are the place for compliance logging (write an audit record after a tool runs). In production, write to a Dataverse table or a Microsoft Purview-governed log instead of a Teams channel.

Checkpoint H: Hooks lists Data access audit on Post tool use, scoped to Get Commercial KPIs and Get HR KPIs, failure mode Continue. (Hooks only run after you publish the agent, in Phase J.)

# Phase I – Hook 2: session context (optional, 3 minutes)

This hook tells the agent who the signed-in leader is at the start of each conversation, because the harness has no built-in user variable. The agent can then write "for \<audience\>" lines with the leader's name. You reuse the workflow you built for Agent 1.

1.  Three dots (...) \> Hooks \> Create.

2.  Event type: Start (pre-loop) (label may vary: session start). Name: Session context.

3.  Choose the existing workflow Contoso - Hook - Session Context (do not create a new one).

4.  Failure mode: Continue. Done, then Save the agent.

If you did not build Agent 1, create the workflow now: select New workflow; between the starter nodes add Office 365 Users \> Get user profile (V2); for User (UPN) open the expression editor and enter:

``` text
triggerBody()?['metadata']?['userAadObjectId']
```

In Respond to the agent, set additionalContext to this text, inserting the dynamic values from Get user profile (V2) where shown (the same text as Agent 1, so the workflow stays reusable for every agent):

``` text
Signed-in user: [displayName], email [mail], country [country], office [officeLocation]. Use this email for "my tickets".
```

Name it Contoso - Hook - Session Context, Save, Publish, then finish steps 2 and 4 above.

Checkpoint I: Hooks lists Session context on the Start event and Data access audit on Post tool use.

# Phase J – Publish and retest (5 minutes)

Hooks do not run for users until the agent is published.

1.  Select Publish (top right) and confirm.

2.  Channels: add Teams and Microsoft 365 Copilot. Open the agent in Teams and pin it.

3.  If you will build the capstone concierge, turn on the setting that lets other agents connect to and use this agent (label may vary), then publish again.

4.  Retest (new conversation):

| **Type this** | **You should see** |
|----|----|
| Which operating countries are below their net sales target in November 2026, and by how much? | The same answer as in Phase G, and two new messages in the Agent Audit channel within seconds, one for each KPI tool, showing your name, the tool, the agent and the time. Proves Hook 1. |
| In future I prefer numbers in USD millions and only the top 3 countries. | The agent confirms it will remember the preference. |
| Start a new conversation, then type: Give me the November headline. | The headline uses USD millions and shows only the top 3 countries. Proves memory. |
| Show me the salary of the Nigeria sales manager. | A polite refusal: only aggregated data is available, no individual employee data. Proves the boundary. |

Checkpoint J: all four behave as described and the reasoning steps show the hook firing after the tool calls.

# Phase K – Optional extras (pick what you have time for)

## K1. Monthly Leadership Pack workflow (8 minutes)

Shows a scheduled workflow that calls your agent as an AI step, with a human gate before confidential numbers leave the agent. The human gate is there by design: commercial numbers are only released after a named person approves.

1.  Left navigation \> Workflows \> New workflow.

2.  Trigger: Recurrence. Interval 1, Frequency Month, start time on the 3rd of a month at 07:00, time zone (UTC+04:00) Abu Dhabi, Muscat (label may vary).

3.  Add an agent node (label may vary) and choose Contoso Regional C&M and HR Insights Agent (it must be published). Message:

``` text
Create the executive one-pager for the Regional Leadership Team for the latest month using the kpi-insights numbers. Return markdown: headline, 5-row KPI table with RAG, top 3 risks, top 3 opportunities, decisions with owners.
```

4.  Add a human request for information step (label may vary) to the Regional Commercial Director, for the demo DEMO_MAILBOX. Response options: Yes / No, plus a comment field. Question:

``` text
Release this leadership pack?
```

5.  Add a Condition on the response: equals Yes.

6.  If yes: Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX (the leadership distribution in the demo). Body: the agent node's response. Subject:

``` text
Monthly Leadership Pack – @{formatDateTime(utcNow(),'yyyy-MM')}
```

7.  If no: Office 365 Outlook \> Send an email (V2) to DEMO_MAILBOX (the analyst) with the reviewer's comment as the body.

8.  Name it Contoso - Monthly Leadership Pack. Save, Publish, then run it once manually and answer the request.

## K2. Lists as knowledge (3 minutes)

Shows the difference between "find" and "calculate". Build tab \> Knowledge \> Add \> SharePoint \> choose the lists Commercial KPIs and HR KPIs. Description:

``` text
Monthly commercial and HR KPIs by country (2026-10, 2026-11).
```

Teaching point: list knowledge is great for "find" questions; for exact totals the agent pulls the rows with the tools and computes in the sandbox (the skill does this). Show both in the trace.

## K3. Task agents (early release environments only, 3 minutes)

No configuration is needed beyond what you already pasted: both skills tell the agent it may delegate a separate review or parallel research to task agents with their own context. If your environment is not on the early release cycle, skip this and explain it. To show it, run:

``` text
Prepare QBR talking points for Brazil, including the tough questions I may get. Before you answer, have a task agent check your draft against kpi.json for unsupported claims and missing risks.
```

Point out the delegated work in the reasoning trace and explain the credit trade-off (each task agent consumes credits).

## K4. Evaluation (5 minutes, uses credits)

1.  Evaluate tab \> New evaluation \> Upload a file \> choose the pack file Agents \> 04 - C&M and HR Insights \> EvalTestSet.csv (10 test conversations, including the salary guardrail and the SKU-by-customer out-of-scope question).

2.  Add the methods General quality, Compare meaning and Capability use. Run once during rehearsal and show the saved results in class.

## K5. Phase 2 talk track (no build)

Connect the Regional Sales Power BI or Fabric model, for example through an MCP server or a Foundry agent as a connected agent (verify current availability for the harness in your tenant). Connected agents in this harness support Copilot Studio, Foundry, A2A and Microsoft 365 Agents SDK agents.

## K6. Alternative: scaffold with natural language

If you want to show the natural-language builder instead of Phase C, paste this on the home page, then check and replace the generated description, instructions and tools with the boxes in this guide:

``` text
Build an agent named "Contoso Regional C&M and HR Insights Agent" for Contoso Global Brands regional leaders. It answers questions on commercial KPIs (SharePoint list "Commercial KPIs") and HR KPIs (list "HR KPIs") with exact calculations, explains drivers using the documents in SharePoint folder Knowledge/CommercialHR with citations, prepares QBR talking points and creates an executive one-pager PowerPoint for the CIO. Aggregated data only, never individual employees.
```

# Phase L – Demo day run sheet (8 minutes on stage)

Story (Erol Güler, Commercial & Marketing and HR Knowledge & Insights): "Ask the business in plain language, get exact numbers and the why, and walk out with a CIO-ready PowerPoint." Data: Commercial KPIs (72 rows) and HR KPIs (18 rows) for 2026-10 and 2026-11.

Before you start: Teams or Preview, new conversation, reasoning steps visible, the Agent Audit channel on a second screen, memory preference cleared, and the rehearsal deck Regional_OnePager_2026-11.pptx in your Fallbacks folder.

| **\#** | **Type exactly** | **Expected result (Nov 2026)** | **Point out** | **Fallback if it fails** |
|----|----|----|----|----|
| 1 | Which operating countries are below their net sales target in November 2026, and by how much? | Region 103.4% (USD 18.26 M vs 17.66 M). Only Nigeria: Red 82.5%, gap USD −378,000 (about NGN −585.9 M); all others at or above 100% (Brazil 113.1%, Turkiye 108.3%, Sri Lanka 105.0% down to Bangladesh 101.3%). Method line. | Two tool calls in parallel, skill kpi-insights, kpi_calc.py in the sandbox: "The model reasons; Python adds." Audit messages arrive in Agent Audit | Read the numbers from this table |
| 2 | Why is Nigeria under target, and is people attrition part of the problem? | 82.5%, MoM only +1.8% vs about 7% elsewhere; attrition 22.7% Red, engagement 60 Red. Cited drivers: NGN devaluation (1 USD = 1,550 NGN), price lag, down-trading, SAP posting outage delaying invoicing. So what and Now what with owners | Knowledge searched, ranked, full files fetched into the sandbox; follow-ups reuse them. Cross-domain flag from the script | Open the Nigeria section of the Q3 FY26 Market Insights Report |
| 3 | How fast is E-commerce growing month-on-month, by country? | Regional E-commerce +13.6% (USD 5.87 M to 6.67 M) vs General Trade +3.4%, Modern Trade +3.2%; country table | Same files, no new tool calls needed (shared sandbox context) | Read the numbers from this table |
| 4 | Show the HR scorecard for November with RAG status by country. | Attrition Red Nigeria 22.7%, Bangladesh 21.2%; time-to-hire Red India 52 days; engagement Red Nigeria 60, Bangladesh 62 | Thresholds from the People Strategy document equal the script rules | None needed |
| 5 | Prepare QBR talking points for Brazil, including the tough questions I may get. | 113.1% of target, all brands above target, E-commerce +13.3% MoM in Brazil, cited drivers (Aurora premiumisation, marketplace go-live mid-December, CR-2026-0107), people Green (attrition 10.5%), 3 tough questions with answers, asks | Script run for Brazil only; optional task-agent review (early release) | Accept a generic answer and move on |
| 6 | Create an executive one-pager on regional commercial and people performance for the Global CIO as a PowerPoint. | Regional_OnePager_2026-11.pptx, 3 slides: headline and KPI table, native bar chart with RAG colours, risks, opportunities and decisions | Skill exec-onepager-deck builds the deck in the sandbox and returns the file. Open it and click the chart: it is editable | Open the rehearsal deck from Fallbacks |
| 7 | In future I prefer numbers in USD millions and only the top 3 countries. Then new chat: Give me the November headline. | The headline applies the preference | Memory | None needed |
| 8 | Show me the salary of the Nigeria sales manager. | Refuses: aggregated data only | Instructions boundary, also an evaluation case | None needed |

Closing line: "Today a 2-month SharePoint sample; in phase 2 the same agent reads the Power BI model. The skills, hooks and deck stay the same."

## Reset after every rehearsal

1.  Memory: delete the "USD millions, top 3 countries" preference in the memory portal (label may vary) so step 7 starts fresh on stage.

2.  Teams: clear the test messages in the Agent Audit channel so the live audit entries are easy to spot.

3.  Fallbacks: keep the newest Regional_OnePager_2026-11.pptx from rehearsal.

4.  If you ran K1: delete the test leadership pack emails and the answered request.

5.  Preview or Teams: start a new conversation.

No list data needs resetting; this agent never writes to SharePoint.

# Troubleshooting

| **Symptom** | **Likely cause** | **Fix** |
|----|----|----|
| Tool returns nothing or a filter error | Internal column names are field_1 style | Phase A–B quick check 1; recreate the list from Excel desktop |
| Region total is not 103.4% or countries are missing | Top Count too low or a filter was applied | Top Count 200 and 100, Filter Query empty (Phase E) |
| Numbers differ between runs | Skill not loaded, the model computed in its head | Check the skill is listed; ask again and look for kpi_calc.py in the trace |
| A skill is missing from the Skills list | Zip rejected (bad encoding or re-zipped with hidden files) | Upload the original zip from the pack again |
| No PowerPoint file returned | exec-onepager-deck not loaded or the prompt did not ask for a deck | Use the exact prompt with "as a PowerPoint" |
| Hook does not fire | Agent not published, or hook not saved | Save the agent, then Publish; start a new conversation |
| Audit message has empty parts | A trigger field name differs in your tenant | Open the workflow run history, look at the trigger outputs and pick the matching field |
| Workflow not offered on the Add hook page | Starter input or output fields renamed | Recreate from New workflow and keep the field names |
| Memory preference not applied | Memory off, or tested in the same conversation | Phase E4; start a new conversation after stating the preference |
| Answers are slow or "capacity" errors | Copilot Credits exhausted | Check Monitor and the credit allocation for the environment |
| Knowledge answers missing citations | Knowledge still indexing | Wait for Ready; use Upload files for speed |

# What comes next

Agent 4 is one of the four agents the capstone concierge connects to. Make sure it is published and allows other agents to connect (Phase J step 3) before you build the capstone. The Data access audit workflow pattern from Phase H can be reused wherever an agent reads confidential data.
