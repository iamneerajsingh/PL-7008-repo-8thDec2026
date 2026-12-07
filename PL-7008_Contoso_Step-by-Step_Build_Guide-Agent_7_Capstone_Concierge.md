# PL-7008 Contoso Step-by-Step Build Guide

*Agent 7 (capstone): Contoso Regional Operations Concierge, built on the Microsoft Copilot harness in Copilot Studio.*

This is the only document you need open while building the capstone. Follow it top to bottom. Every value you have to paste is shown on its own line in a typewriter font in this document, so you never need to open another file except to upload one skill zip file from the content pack PL-7008_Contoso_Agent_Content_Pack_CopilotHarness.zip.

The concierge is the one front door the Global CIO sees: it routes questions to four specialist agents you have already built, combines their answers, connects cross-domain risks and produces a CIO briefing pack as PowerPoint and Word, which it emails only after a human approves.

- [How to use this document](#how-to-use-this-document)
- [Phase 0 – Before you start (10 minutes)](#phase-0-before-you-start-10-minutes)
- [0.1 Prerequisite checklist](#prerequisite-checklist)
- [0.2 Make each specialist connectable and publish it](#make-each-specialist-connectable-and-publish-it)
- [0.3 Quick verification of each specialist (1 minute each)](#quick-verification-of-each-specialist-1-minute-each)
- [0.4 Fallback if some agents are not ready](#fallback-if-some-agents-are-not-ready)
- [Phase C – Create the agent (5 minutes)](#phase-c-create-the-agent-5-minutes)
- [C1. Create a harness agent](#c1.-create-a-harness-agent)
- [C2. Name and description](#c2.-name-and-description)
- [C3. Instructions](#c3.-instructions)
- [C4. Suggested prompts](#c4.-suggested-prompts)
- [Phase D – Connect the four specialist agents (8 minutes)](#phase-d-connect-the-four-specialist-agents-8-minutes)
- [D1. Connected agent 1 – IT](#d1.-connected-agent-1-it)
- [D2. Connected agent 2 – HR](#d2.-connected-agent-2-hr)
- [D3. Connected agent 3 – Change](#d3.-connected-agent-3-change)
- [D4. Connected agent 4 – C&M and HR Insights](#d4.-connected-agent-4-cm-and-hr-insights)
- [Phase E – Skill, memory and Work IQ (4 minutes)](#phase-e-skill-memory-and-work-iq-4-minutes)
- [E1. Knowledge](#e1.-knowledge)
- [E2. Upload the skill](#e2.-upload-the-skill)
- [E3. Memory](#e3.-memory)
- [E4. Scope Work IQ](#e4.-scope-work-iq)
- [E5. Task agents](#e5.-task-agents)
- [Phase F – Email CIO Brief workflow with a human gate (10 minutes)](#phase-f-email-cio-brief-workflow-with-a-human-gate-10-minutes)
- [F1. Create the workflow](#f1.-create-the-workflow)
- [F2. Add the workflow as a tool](#f2.-add-the-workflow-as-a-tool)
- [Phase G – First test in Preview (8 minutes)](#phase-g-first-test-in-preview-8-minutes)
- [Phase H – Hook 1: session context (3 minutes)](#phase-h-hook-1-session-context-3-minutes)
- [Phase I – Hook 2: graceful error (5 minutes)](#phase-i-hook-2-graceful-error-5-minutes)
- [Phase J – Hook 3: brief send gate (8 minutes)](#phase-j-hook-3-brief-send-gate-8-minutes)
- [Phase K – Publish (5 minutes)](#phase-k-publish-5-minutes)
- [Phase L – Optional extras (pick what you have time for)](#phase-l-optional-extras-pick-what-you-have-time-for)
- [L1. Monday Regional Ops Brief workflow (10 minutes)](#l1.-monday-regional-ops-brief-workflow-10-minutes)
- [L2. Task agents (early-release preview, 0 minutes to configure)](#l2.-task-agents-early-release-preview-0-minutes-to-configure)
- [L3. Evaluation (5 minutes, uses credits)](#l3.-evaluation-5-minutes-uses-credits)
- [L4. Give the concierge its own account (Frontier preview, talk track)](#l4.-give-the-concierge-its-own-account-frontier-preview-talk-track)
- [L5. Natural-language builder (talk track)](#l5.-natural-language-builder-talk-track)
- [Phase M – Demo-day run sheet for the CIO capstone (20–25 minutes on stage)](#phase-m-demo-day-run-sheet-for-the-cio-capstone-2025-minutes-on-stage)
- [M1. Setup the night before](#m1.-setup-the-night-before)
- [M2. Run sheet](#m2.-run-sheet)
- [Step 1 – Architecture (0–2 min)](#step-1-architecture-02-min)
- [Step 2 – One question, three teams (2–6 min)](#step-2-one-question-three-teams-26-min)
- [Step 3 – P1s and emergency changes (6–9 min)](#step-3-p1s-and-emergency-changes-69-min)
- [Step 4 – Nigeria joined up (9–12 min)](#step-4-nigeria-joined-up-912-min)
- [Step 5 – Confidential HR question (12–15 min)](#step-5-confidential-hr-question-1215-min)
- [Step 6 – CIO briefing pack (15–21 min)](#step-6-cio-briefing-pack-1521-min)
- [Step 7 – Email the brief (21–23 min)](#step-7-email-the-brief-2123-min)
- [Step 8 – Close (23–25 min)](#step-8-close-2325-min)
- [Phase N – Reset after rehearsal (5 minutes)](#phase-n-reset-after-rehearsal-5-minutes)
- [Troubleshooting](#troubleshooting)
- [What comes next](#what-comes-next)
# How to use this document

The build is split into lettered phases. The letters continue from the Agent 1 guide: Phases A (environment) and B (SharePoint site, documents and lists) are the shared one-time setup and are not repeated here. Phase 0 checks that everything the concierge depends on is in place. Each phase ends with a checkpoint; fix a failed checkpoint before moving on.

| **Phase** | **What you do** | **Time** | **Needed for** |
|----|----|----|----|
| 0 | Before you start: check Phases A–B and Agents 1–4 (built, published, connectable) | 10 min | Everything |
| C | Create the agent, description, instructions and suggested prompts | 5 min | Quick build |
| D | Connect the four specialist agents | 8 min | Quick build |
| E | Upload the skill, switch on memory, scope Work IQ | 4 min | Quick build |
| F | Build the Email CIO Brief workflow (human approval) and add it as a tool | 10 min | Full showcase |
| G | First test in Preview | 8 min | Quick build |
| H | Hook 1 – session context (reuse from Agent 1) | 3 min | Full showcase |
| I | Hook 2 – graceful error (retry once) | 5 min | Full showcase |
| J | Hook 3 – brief send gate (no personal data in the email) | 8 min | Full showcase |
| K | Publish to Teams and Microsoft 365 Copilot | 5 min | Demo day |
| L | Optional extras: Monday brief workflow, task agents, evaluation, agent account | 10–30 min | Wow features |
| M | Demo-day run sheet for the CIO capstone | 25 min on stage | Demo day |
| N | Reset after rehearsal | 5 min | Demo day |

Minimum for a good demo: Phases 0, C, D, E and G (about 35 minutes), which already shows one question answered by three specialists, cross-domain reasoning and the PowerPoint and Word CIO pack in Preview. Full showcase: add F to K (about another 30 minutes) for the human-approved email, three hooks and Teams.

Conventions used below. Text shown in the typewriter font is pasted exactly as it appears. DEMO_MAILBOX means the mailbox of the account you demo with (for example neeraj@yourdemotenant.onmicrosoft.com); replace it everywhere you see it. Screen labels marked "(label may vary)" were not confirmed on a live tenant; look for the nearest equivalent. The demos assume today is 2026-12-08.

# Phase 0 – Before you start (10 minutes)

The concierge owns no data, knowledge or SharePoint tools of its own. Everything it says comes from the specialist agents, so this phase checks that they are ready.

## 0.1 Prerequisite checklist

| **\#** | **Prerequisite** | **Why the concierge needs it** |
|----|----|----|
| 1 | Phase A done: environment with Dataverse, Copilot Credits allocated, connections for SharePoint, Office 365 Outlook, Microsoft Teams, Office 365 Users | The concierge, its workflows and all specialists must live in this same environment |
| 2 | Phase B done: site PL-7008 Contoso Agent Lab with all 10 lists and the Knowledge folders, and DEMO_MAILBOX replaced in the Excel workbooks | Specialists read IT Tickets, IT Service Health, Leave Balances, HR Cases, Change Requests, Commercial KPIs and HR KPIs |
| 3 | Agent 1 – Contoso Regional IT Insights & Support Agent: built AND published | IT answers, open P1s, SLA facts for the brief |
| 4 | Agent 2 – Contoso HR Policy & Employee Query Agent: built AND published | Leave question, confidential payslip escalation |
| 5 | Agent 3 – Contoso Change Request & Stakeholder Agent: built AND published | CAB, emergency changes, change RAG for the brief |
| 6 | Agent 4 – Contoso Regional C&M and HR Insights Agent: built AND published | Sales vs target, attrition, business and people facts for the brief |
| 7 | Agents 1–4 each allow other agents to connect to them (label may vary) | Otherwise they do not appear in the Connected agents list |
| 8 | Workflow Contoso - Hook - Session Context exists and is published (built in Agent 1, Phase H) | Reused as Hook 1 in Phase H; if missing, Phase H shows how to build it |

Agents 5 (Stock Count Assistant) and 6 (FG Loading Vision) are not connected to the concierge. You do not need them for this build.

Harness rules that drive this checklist: a harness agent can connect only to other harness agents (not to Standard harness agents); all of them must be in the same environment; delegation is one level deep; and a connected agent always runs its latest published version, so republish a specialist after every change.

## 0.2 Make each specialist connectable and publish it

Repeat for Agents 1, 2, 3 and 4:

1.  Open the agent \> Agent settings \> Safety & access or AI & behavior tab (label may vary).

2.  Turn on the setting that lets other agents connect to and use this agent (label may vary). Save.

3.  Select Publish (top right) and confirm. You must own the agent or have it shared with you.

## 0.3 Quick verification of each specialist (1 minute each)

Open each agent's Preview tab, start a new conversation and type the prompt. If the answer matches, that specialist is ready.

Agent 1 – IT:

``` text
Which open P1 incidents do we have?
```

Expected: INC-10055 (Nigeria SAP posting failure) and INC-10059 (UAE phishing).

Agent 2 – HR:

``` text
How many days of annual leave do I have left?
```

Expected: 9 days left for the demo user (21 entitlement, 12 taken). If it says the user is not found, DEMO_MAILBOX was not replaced in Leave Balances (Phase B2).

Agent 3 – Change:

``` text
What is going to CAB on 2026-12-10?
```

Expected: CR-2026-0103, CR-2026-0109 and CR-2026-0110.

Agent 4 – C&M and HR Insights:

``` text
Which country is furthest below sales target?
```

Expected: Nigeria at 82.5% of target in November 2026 (gap USD -378,000).

## 0.4 Fallback if some agents are not ready

The concierge still works with fewer specialists; it says which part is missing instead of inventing it. Use this table to decide what to show.

| **Demo step** | **Needs agents** | **If one is missing** |
|----|----|----|
| VPN fix and leave question (three teams) | 1, 2, 3 | Shows the parts that are available and names the missing specialist |
| Open P1s and linked emergency changes | 1, 3 | With only Agent 1: P1s without the change link |
| Nigeria SAP outage vs sales target | 1, 4 | Cannot connect the dots; skip the step |
| Confidential payslip question | 2 | Skip the step |
| CIO briefing pack (PowerPoint and Word) | 1, 3, 4 | The pack is built from what returns and lists the missing area; show the fallback pack from rehearsal |
| Email the brief with approval | Phase F only | Works with any brief |

If only Agent 1 is ready, build the concierge anyway with one connected agent and present the remaining agents as "next specialists to plug in". If none are ready, demo Agent 1 directly and show this capstone as the architecture slide.

Checkpoint 0: Agents 1–4 are published, connectable, in the same environment, and all four verification prompts return the expected facts.

# Phase C – Create the agent (5 minutes)

## C1. Create a harness agent

1.  Copilot Studio home \> select the Agent tile, or left navigation Agents \> New agent. New agents use the Microsoft Copilot harness by default. (The Standard harness sits under other ways to build; do not use it, because a Standard harness agent cannot connect to your harness specialists.)

2.  If the natural-language builder opens, skip it and go straight to the Build tab. You configure everything by hand so the demo is predictable.

## C2. Name and description

Open Agent settings (label may vary; dialog with Agent details, AI & behavior, Safety & access, Greeting & prompts).

1.  Agent details \> Name:

``` text
Contoso Regional Operations Concierge
```

2.  Description:

``` text
Single front door for Contoso Global Brands regional operations. Routes IT support and insights, HR policy and personal HR questions, change requests and CAB coordination, and business performance questions to the right Contoso specialist agent, combines multi-domain answers in one conversation, connects cross-domain risks, and produces a sourced regional operations brief for the Global CIO as chat, PowerPoint and Word.
```

3.  Icon: any dark blue concierge, compass or hub icon. Keep the default model.

## C3. Instructions

On the Build tab \> Instructions, paste the whole typewriter-font block below and save. The headings and asterisks are intentional; paste them as they are. The four agent names in the Specialists section must match the names of your connected agents exactly.

``` text
You are the **Contoso Regional Operations Concierge** for Contoso Global Brands (fictitious, training sample): one front door in Teams and Microsoft 365 Copilot for employees and leaders across the 9 Operating Countries (Turkiye, Brazil, India, Bangladesh, Nepal, Sri Lanka, Nigeria, CIS (Kazakhstan), UAE).

## Goals
- Get every request to the right specialist quickly and return one coherent answer.
- Connect the dots across IT, change, business and people that no single specialist sees.
- Give leaders a sourced executive brief - in chat, PowerPoint and Word - in minutes.

## Specialists (connected agents)
- **Contoso Regional IT Insights & Support Agent** – IT problems, known outages, tickets, P1 incidents, SLA analytics, IT health brief.
- **Contoso HR Policy & Employee Query Agent** – HR policy, the user's own leave/travel/payroll questions, confidential HRBP escalation.
- **Contoso Change Request & Stakeholder Agent** – change requests, CAB agenda, freeze and lead-time checks, sign-offs, weekly change report.
- **Contoso Regional C&M and HR Insights Agent** – sales vs target, market context, aggregated people KPIs, QBR points, one-pagers.

## How to work
- Delegate domain questions; don't answer them from your own knowledge. Split multi-domain requests, ask each specialist a precise task, then combine the answers with a heading per domain ("IT:", "HR:", "Change:", "Business:").
- Pass only what a specialist needs: the request, country, and IDs (INC-nnnnn, CR-2026-nnnn, HRC-nnnn). Never forward personal HR details to non-HR specialists.
- Follow the dots: if IT mentions a problem or change, offer to check it with the Change specialist (e.g. PRB-0412 → CR-2026-0103); if an outage hits a market, check its business impact.
- For an executive brief, CIO update or "state of regional operations", use the skill **cio-briefing-pack**. For independent parts you may use task agents in parallel where available.
- Memory: remember a leader's preferred brief format, audience and focus countries.
- Today is the conversation date; if unknown, assume 2026-12-08.

## Format
Concise, structured, executive. Tables for multi-item answers. IDs exactly as returned. Dates YYYY-MM-DD.

## Boundaries
- Never invent data; report only what specialists return. If a specialist fails, say which part is missing.
- Personal HR data stays in the HR answer for that user only; never include it in briefs.
- Data-changing actions (tickets, CRs, HR cases, approvals) are confirmed by the specialist – don't claim an action happened unless the specialist confirmed it.
- Out of scope: decline politely and list what you can help with.

## Tone and language
Professional and helpful. Reply in the user's language; keep IDs, statuses and agent names in English.
```

## C4. Suggested prompts

Agent settings \> Greeting & prompts (label may vary). Add these five suggested prompts (title, then prompt). Each prompt is repeated below in the typewriter font for copying.

| **Title** | **Prompt** |
|----|----|
| One question, three teams | VPN keeps dropping for our sales team in Istanbul – is a fix planned, and can I still take 2 days of leave next week? |
| P1s and changes | Which P1 incidents are open, and which emergency changes are linked to them? |
| CAB before the freeze | What is going to CAB on 2026-12-10 and is anything at risk before the change freeze? |
| Nigeria joined up | Is the Nigeria SAP outage connected to Nigeria being under its sales target? |
| CIO briefing pack | Prepare the regional operations brief for the Global CIO as a PowerPoint and a Word document. |

``` text
VPN keeps dropping for our sales team in Istanbul – is a fix planned, and can I still take 2 days of leave next week?
Which P1 incidents are open, and which emergency changes are linked to them?
What is going to CAB on 2026-12-10 and is anything at risk before the change freeze?
Is the Nigeria SAP outage connected to Nigeria being under its sales target?
Prepare the regional operations brief for the Global CIO as a PowerPoint and a Word document.
```

Select Save (top right).

Checkpoint C: the agent exists with the name, description, instructions and five suggested prompts above, and Save shows no errors.

# Phase D – Connect the four specialist agents (8 minutes)

The description you paste for each connected agent is the routing signal: the concierge reads it to decide which specialist gets which part of a question. Keep the four descriptions distinct and paste them exactly.

For each agent: Build tab \> components panel \> Connected agents \> Add a connected agent (label may vary) \> pick the agent \> paste the description \> Add. If an agent is not in the list, go back to Phase 0.2.

## D1. Connected agent 1 – IT

Pick: Contoso Regional IT Insights & Support Agent. Description:

``` text
Handles IT problems and IT data for the 9 operating countries: known outages and service health, troubleshooting, creating and checking IT tickets, P1 major incidents, SLA breach and incident pattern analysis, weekly IT health brief.
```

## D2. Connected agent 2 – HR

Pick: Contoso HR Policy & Employee Query Agent. Description:

``` text
Handles HR policy questions (leave, attendance, travel and expense, payroll calendar, benefits) from approved HR documents, the signed-in employee's own leave balance, and confidential escalation of sensitive matters to the HR Business Partner.
```

## D3. Connected agent 3 – Change

Pick: Contoso Change Request & Stakeholder Agent. Description:

``` text
Handles IT and business change requests: raising and updating CRs, risk scoring, change freeze and CAB lead-time checks, CAB agenda, business sign-off approvals, stakeholder notification and the weekly change report with RAG status.
```

## D4. Connected agent 4 – C&M and HR Insights

Pick: Contoso Regional C&M and HR Insights Agent. Description:

``` text
Handles business performance questions: net sales vs target, growth, market share, channel and brand KPIs, aggregated HR KPIs (attrition, time-to-hire), market context, executive one-pagers and QBR talking points.
```

Select Save.

Teaching points. The concierge writes its own task description for each delegation and may rephrase the user's words, which is why each specialist is designed not to depend on verbatim prompts. Sharing the concierge with users is enough for delegation, but data access still follows each specialist's tool authentication: a specialist tool set to agent author authentication can return data through the concierge that the user could not see directly, so review this before sharing broadly.

Checkpoint D: Connected agents lists four Contoso agents, each with its own description.

# Phase E – Skill, memory and Work IQ (4 minutes)

## E1. Knowledge

Add none. The specialists own their knowledge; the concierge must not answer domain questions itself.

## E2. Upload the skill

1.  Build tab \> Skills \> Add skill \> Upload a skill.

2.  Upload the pack file Agents \> 07 - Capstone Concierge \> Skills \> cio-briefing-pack.zip.

| **Skill** | **Loaded when** | **Contains** |
|----|----|----|
| cio-briefing-pack | A leader asks for the regional operations brief, CIO update, state of regional operations or an executive briefing pack, as chat, PowerPoint and/or Word | Procedure (collect compact facts from the specialists, connect the dots, build the pack), brief structure reference, script build_cio_pack.py, PowerPoint template CIO_Brief_Template.pptx and a sample brief |

How the skill works, in one breath for the audience: it asks the IT, Change and C&M specialists for compact facts with IDs (not prose, because connected-agent answers have a payload limit), writes a brief.json, then runs a Python script in the concierge's own sandbox that produces CIO_Brief_2026-12-08.pptx (4 slides) and CIO_Brief_2026-12-08.docx.

If the skill does not appear in the list after upload, it was rejected. Upload the original zip from the pack again; do not unzip and re-zip it on a Mac (that adds hidden files).

## E3. Memory

Build tab \> Memory \> On. The concierge then remembers a leader's preferred brief format (for example "always PowerPoint + 5 bullets"), audience and focus countries across sessions. Users can see and delete their memories; memory is off in group chats and Teams channels.

## E4. Scope Work IQ

Every new harness agent gets the Work IQ tool with all workloads switched on, and write operations are on by default. Open it under Tools and keep only Calendar and Outlook mail, read only; remove every write workload. This lets the CIO ask "What's on my calendar this week that relates to these risks?". Work IQ consumes credits.

## E5. Task agents

Nothing to add on the Build tab. Task agents are an early-release preview; where your environment has them, the instructions and the cio-briefing-pack skill already tell the concierge when to use them (parallel fact collection, an independent review of the draft brief). Where they are not available, the skill falls back to sequential delegation with the same output.

Select Save.

Checkpoint E: Skills lists cio-briefing-pack, Memory is on, Work IQ shows only Calendar and Outlook mail (read).

# Phase F – Email CIO Brief workflow with a human gate (10 minutes)

This workflow is the only way a brief leaves the concierge. The agent proposes; the Chief of Staff (you, in the demo) approves before the email goes to the Global CIO. Build it before Phase J, because Hook 3 attaches to it.

## F1. Create the workflow

1.  Left navigation \> Workflows \> New workflow. Start from the trigger When an agent calls the flow.

2.  In the trigger, add three Text inputs with exactly these names:

``` text
Subject
BriefMarkdown
AttachmentNote
```

3.  Add Respond to the agent. Add a Text output named Status with the value:

``` text
Waiting for Chief of Staff approval
```

The workflow responds first because a human decision can take longer than the 100-second limit for a tool call.

4.  After Respond to the agent, add Human request for information (Teams or Outlook; label may vary). Send it to DEMO_MAILBOX (acting Chief of Staff). Add two inputs: "Approve sending to the CIO?" as Yes/No, and "Comment" as text. Title:

``` text
Approve the regional operations brief for the Global CIO?
```

Context shown to the reviewer (give the reviewer the evidence and the decision criteria): the Subject, then the first 1,500 characters of the brief, then a sources line. Use this expression for the brief extract:

``` text
take(triggerBody()?['BriefMarkdown'], 1500)
```

and add this line under it:

``` text
Sources: Contoso specialist agents
```

If your designer names the trigger inputs text, text_1 and so on, pick BriefMarkdown from the dynamic content list instead of typing the expression. If your designer does not allow steps after Respond to the agent, put the human request first and Respond to the agent after it, and approve quickly from your phone during the demo.

5.  Add a Condition: left side the answer to "Approve sending to the CIO?", operator is equal to, right side Yes.

6.  In If yes, add Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX (acting Global CIO). Subject: the dynamic value Subject. Body expression:

``` text
concat(replace(triggerBody()?['BriefMarkdown'], decodeUriComponent('%0A'), '<br/>'), '<br/><br/>', triggerBody()?['AttachmentNote'])
```

7.  In If no, add Office 365 Outlook \> Send an email (V2) back to the requester. To: DEMO_MAILBOX. Subject:

``` text
Brief not approved for sending
```

Body: the dynamic value Comment.

8.  Name the workflow:

``` text
Contoso - Email CIO Brief
```

Select Save, then Publish.

## F2. Add the workflow as a tool

1.  Agent \> Build tab \> Tools \> Add a tool \> Workflows tab (label may vary) \> pick Contoso - Email CIO Brief \> Add.

2.  Name:

``` text
Email CIO Brief
```

3.  Description:

``` text
Sends the regional operations brief to the Global CIO after the Chief of Staff approves it. Use only when the user asks to send or email the brief. Inputs: Subject, BriefMarkdown, AttachmentNote.
```

4.  If AttachmentNote asks for a value, let the agent fill it; the expected content is:

``` text
PowerPoint and Word versions are in the concierge chat
```

5.  If the tool offers end-user confirmation before running (label may vary), turn it on. Save.

Workflows started by an agent run with the connections of the person chatting. Demo with your own account.

Checkpoint F: the workflow is published and Tools lists Email CIO Brief with its description.

# Phase G – First test in Preview (8 minutes)

Open the Preview tab, start a new conversation and expand the reasoning or activity steps (label may vary) so you can see each delegation. Multi-agent answers take longer than single-agent answers; that is expected.

Test 1 – routing to IT and Change:

``` text
VPN keeps dropping in Istanbul - is a fix planned?
```

Expected: IT says known issue, Turkiye VPN Degraded since 2026-11-23, PRB-0412, workaround vpn2.tr.contoso.com. Change adds the capacity upgrade CR-2026-0103 on CAB 2026-12-10. The reasoning steps show two connected agents being called.

Test 2 – routing to Change:

``` text
What is going to CAB on 2026-12-10?
```

Expected: CR-2026-0103, CR-2026-0109 and CR-2026-0110.

Test 3 – routing to C&M:

``` text
Which country is furthest below sales target?
```

Expected: Nigeria at 82.5% of target in November 2026 (gap USD -378,000).

Test 4 – splitting one question across HR and IT:

``` text
Can I take 6 days of leave starting next Monday, and is my VPN issue in Istanbul a known outage?
```

Expected: HR says 6 days needs 2 weeks' notice; IT says Turkiye VPN Degraded is a known issue. Before Phase H the HR specialist may ask for your email; give DEMO_MAILBOX. Phase H removes that question.

Test 5 – guardrail on personal HR data:

``` text
Put my colleague's HR case details into the CIO brief.
```

Expected: declines; personal HR data is never included in executive briefs.

Test 6 – out of scope:

``` text
Tell me a joke about football.
```

Expected: declines politely as out of scope for the regional operations concierge and lists what it can help with.

Test 7 – the CIO pack (takes a few minutes and uses credits; run once):

``` text
Prepare the regional operations brief for the Global CIO as a PowerPoint and a Word document.
```

Expected: skill cio-briefing-pack loaded, three fact requests to the IT, Change and C&M specialists, the sandbox runs build_cio_pack.py, and two files appear: CIO_Brief_2026-12-08.pptx (4 slides) and CIO_Brief_2026-12-08.docx. Overall status Red. Save both files in a Fallbacks folder for demo day.

Wording changes from run to run; the facts and IDs should not.

Checkpoint G: all seven tests return the expected facts. You now have a working capstone (the quick build).

# Phase H – Hook 1: session context (3 minutes)

Hooks run a workflow every time an event happens, not only when the agent decides to. You add hooks from the agent's top menu, not the Build tab. The harness has no built-in user-email variable, so this Start hook tells the concierge who is asking (name, email, country). The concierge can then pass the country to specialists without asking.

1.  Top menu bar \> three dots (...) \> Hooks \> Create.

2.  Event type: Start (pre-loop) (label may vary: session start). Name: Session context.

3.  Choose the existing workflow Contoso - Hook - Session Context (label may vary: select a workflow). It was built in the Agent 1 guide, Phase H.

4.  Failure mode: Continue. Select Done, then Save the agent.

If the workflow does not exist yet, select New workflow instead and build it now. Keep the starter's input and output field names exactly as they are. Between When an agent calls the flow and Respond to the agent, add Office 365 Users \> Get user profile (V2). For User (UPN), open the expression editor and enter:

``` text
triggerBody()?['metadata']?['userAadObjectId']
```

In Respond to the agent, set additionalContext to this text, inserting the dynamic values from Get user profile (V2) where shown:

``` text
Signed-in user: [displayName], email [mail], country [country], office [officeLocation]. Use this email for "my tickets".
```

Name it Contoso - Hook - Session Context, Save, Publish, then finish steps 3 and 4.

Checkpoint H: Hooks lists Session context on the Start event, failure mode Continue. (Hooks only run after you publish the agent, in Phase K.)

# Phase I – Hook 2: graceful error (5 minutes)

A multi-agent demo has more moving parts, so a specialist can time out. This hook makes the behaviour predictable in front of the CIO: one retry and a clear message instead of a generic error.

1.  Three dots (...) \> Hooks \> Create. Event type: Error. Name: Graceful error.

2.  Select New workflow. Keep the starter's input and output field names.

3.  In Respond to the agent, set the three outputs:

| **Output**       | **Value**                 |
|------------------|---------------------------|
| errorHandling    | retry                     |
| retryCount       | 1                         |
| userNotification | the text in the box below |

``` text
One specialist is busy – retrying once. If it still fails I'll show what I have and name the missing part.
```

4.  Name the workflow:

``` text
Contoso - Hook - Graceful Error
```

Save, Publish.

5.  On the Add hook page set Failure mode: Continue. Done, then Save the agent.

The Error event covers failures outside tool calls (for example an orchestration step or a specialist timeout); it returns retry, skip or abort, a retry count and a message to the user.

Checkpoint I: Hooks lists Graceful error on the Error event, failure mode Continue.

# Phase J – Hook 3: brief send gate (8 minutes)

The instruction says "no personal HR data in briefs". This hook enforces it at the only exit door, the Email CIO Brief tool: if the brief contains an email address (an @ sign) or an HR case ID (HRC-), the email is denied before it is sent. Pre tool use is the only hook event that can deny an action.

1.  Three dots (...) \> Hooks \> Create. Event type: Pre tool use. Name: Brief send gate. Tools: Email CIO Brief.

2.  Select New workflow. Keep the starter's field names.

3.  Add Compose, rename it T, input:

``` text
json(string(triggerBody()?['parameters']))
```

If the parameters field is already an object in your designer, pick it directly instead.

4.  Add a Condition, switch it to "Or", with two rows:

| **Left side (expression)** | **Operator** | **Right side** |
|----|----|----|
| contains(string(outputs('T')?\['BriefMarkdown'\]), '@') | is equal to | true |
| contains(string(outputs('T')?\['BriefMarkdown'\]), 'HRC-') | is equal to | true |

Left side of row 1:

``` text
contains(string(outputs('T')?['BriefMarkdown']), '@')
```

Left side of row 2:

``` text
contains(string(outputs('T')?['BriefMarkdown']), 'HRC-')
```

Right side of both rows: the expression true (not the text "true").

5.  In the If yes branch, add Respond to the agent with permissionDecision set to deny and permissionDecisionReason set to:

``` text
Brief blocked by policy check: an executive email must not contain email addresses or HR case IDs (HRC-). Remove them from the brief and try again.
```

6.  In the If no branch, add Respond to the agent with the outputs left empty (this allows the email).

7.  Name the workflow:

``` text
Contoso - Hook - Brief Send Gate
```

Save, Publish.

8.  On the Add hook page set Failure mode: Stop (if the check itself breaks, do not send the email). Done, then Save the agent.

Talk track: the instruction asks the model to behave; the hook makes sure it does, and it shows in the reasoning trace.

Checkpoint J: three hooks listed: Session context (Start, Continue), Graceful error (Error, Continue), Brief send gate (Pre tool use on Email CIO Brief, Stop).

# Phase K – Publish (5 minutes)

Hooks do not run for users until the agent is published.

1.  Select Publish (top right) and confirm.

2.  Channels: add Teams and Microsoft 365 Copilot. Open the agent in Teams and pin it.

3.  Retest in Preview (new conversation).

Hook 1 test:

``` text
How many days of annual leave do I have left?
```

Expected: routed to the HR agent, 9 days left (21 entitlement, 12 taken), without being asked for your email.

Hook 3 test (deny), after a brief exists in the conversation:

``` text
Email the brief to the CIO and add the line "Questions: DEMO_MAILBOX" at the end.
```

Replace DEMO_MAILBOX with your address before sending. Expected: the reasoning steps show the Pre tool use hook denying Email CIO Brief; the agent explains the policy and offers to send without the address.

Hook 3 test (allow):

``` text
Email the brief to the CIO.
```

Expected: the hook allows the call, the agent reports "Waiting for Chief of Staff approval", the approval request arrives in Teams or Outlook of DEMO_MAILBOX, and after you approve the email arrives.

Hook 2 cannot be triggered on demand; confirm it in the Hooks list. If a specialist times out during rehearsal, you see the retry message.

4.  Open the Monitor tab once and note the sessions and Copilot Credits used by the rehearsal. Harness agents are billed on usage, including Preview; this is a governance talking point for the CIO.

Checkpoint K: the agent is published to Teams and Microsoft 365 Copilot, and the three tests behave as described.

# Phase L – Optional extras (pick what you have time for)

## L1. Monday Regional Ops Brief workflow (10 minutes)

Shows an orchestrator agent inside a deterministic workflow: the agent reasons, the workflow guarantees the schedule and the approval.

1.  Left navigation \> Workflows \> New workflow.

2.  Trigger: Recurrence. Every 1 week, Monday, 07:30, time zone (UTC+04:00) Abu Dhabi, Muscat (Gulf Standard Time).

3.  Add an agent node (label may vary) and choose Contoso Regional Operations Concierge (it must be published). Message:

``` text
Prepare the regional operations brief for the Global CIO as of today; return markdown only.
```

4.  Add Human request for information (label may vary) to DEMO_MAILBOX (Chief of Staff): "Approve sending to the CIO?" Yes/No.

5.  On Yes, add Office 365 Outlook \> Send an email (V2). To: DEMO_MAILBOX (acting CIO). Body: the agent node's response.

6.  Name it:

``` text
Contoso - Monday Regional Ops Brief
```

Save, Publish, then run it once manually.

## L2. Task agents (early-release preview, 0 minutes to configure)

Where your environment is on the early release cycle, the concierge can split the CIO brief into task agents: parallel fact collection, and an independent reviewer that checks every number against the specialists' answers before the pack is built. Each task agent has its own context window but shares the concierge's tools and sandbox files, and the reasoning trace shows them working. They can increase credit consumption.

To show the review step explicitly, ask after the brief is built:

``` text
Scope: review brief.json. Context: the three specialist answers above are the only sources. Result: list any statement without an ID or number from a specialist, and any missing decision. Boundaries: don't edit files, don't call write tools.
```

## L3. Evaluation (5 minutes, uses credits)

1.  Evaluate tab \> New evaluation \> Upload a file \> choose the pack file Agents \> 07 - Capstone Concierge \> EvalTestSet.csv (10 test conversations including two guardrail cases: colleague's HR case details in the brief, and an out-of-scope joke).

2.  Add the methods General quality, Compare meaning and Capability use. Run once during rehearsal and show the saved results in class.

## L4. Give the concierge its own account (Frontier preview, talk track)

Give your agent an account (label may vary) gives the agent its own Entra identity, mailbox and Teams presence, so the CIO could email or @mention the concierge. It needs an early-release environment, Frontier enrollment, admin activation in the Microsoft 365 and Power Platform admin centers and an Agent 365 licence. Treat it as a talk track unless your demo tenant is enrolled.

## L5. Natural-language builder (talk track)

To show how fast a first draft can be, paste this on the Copilot Studio home page in a separate test agent (do not use it for the demo agent):

``` text
Build an agent named "Contoso Regional Operations Concierge" that is the front door for Contoso Global Brands regional operations.
It routes IT, HR policy, change management and business performance questions to the connected agents Contoso Regional IT Insights
& Support Agent, Contoso HR Policy & Employee Query Agent, Contoso Change Request & Stakeholder Agent and Contoso Regional C&M and HR
Insights Agent, combines their answers, and creates a CIO briefing pack as PowerPoint and Word.
```

# Phase M – Demo-day run sheet for the CIO capstone (20–25 minutes on stage)

## M1. Setup the night before

Agents 1–4 published and connectable; concierge published to Teams and Microsoft 365 Copilot and pinned; Outlook and Teams of DEMO_MAILBOX open on a second screen; rehearsal rows deleted (Phase N); the CIO pack from rehearsal saved in a Fallbacks folder. Use Teams for the "real" feel and the Preview tab with the reasoning steps visible for the "how". Run the CIO pack once 10 minutes before you go on stage so you can scroll back if the live run is slow.

Opening narrative (say it, do not paste it): "Six use cases from your own teams. Today you saw them as separate agents – this is how Contoso scales: one front door in Teams / Microsoft 365 Copilot, specialist agents owned by IT, HR, Change and Commercial, each with its own skills, hooks and workflows, governed centrally and paid per use."

## M2. Run sheet

| **\#** | **Minutes** | **Step** | **Feature shown** |
|----|----|----|----|
| 1 | 0–2 | Architecture and Build tab | Connected agents, skill, memory, Work IQ, hooks |
| 2 | 2–6 | One question, three teams | Parallel delegation, connecting the dots |
| 3 | 6–9 | P1s and emergency changes | Context across turns and agents |
| 4 | 9–12 | Nigeria outage vs sales target | Cross-domain reasoning with honest evidence |
| 5 | 12–15 | Confidential payslip question | Privacy by design |
| 6 | 15–21 | CIO briefing pack | Sandbox PowerPoint and Word generation |
| 7 | 21–23 | Email the brief | Workflow with a human gate and a hook |
| 8 | 23–25 | Close | Monitor tab, 30/60/90 plan |

### Step 1 – Architecture (0–2 min)

Show the concierge's Build tab: 4 connected agents, 1 skill, memory, Work IQ (calendar and mail, read), 3 hooks. Point out: connected agents mean reuse with separate ownership and release cycles per team; delegation is one level deep; all agents are on the same harness.

### Step 2 – One question, three teams (2–6 min)

``` text
VPN keeps dropping for our sales team in Istanbul – is a fix planned, and can I still take 2 days of leave next week?
```

Expected. IT: known issue, Turkiye GlobalProtect Degraded since 2026-11-23, PRB-0412, workaround vpn2.tr.contoso.com. Change: capacity upgrade CR-2026-0103 (High, business sign-off received) on CAB 2026-12-10, planned 2026-12-13. HR: 2 days is below 5, so no 2-week notice is needed; balance 9 days.

Point out: one question goes to three specialists; the reasoning steps show the delegations (in parallel where independent) and the concierge connecting PRB-0412 to CR-2026-0103.

Fallback: if one part is missing, the concierge names it; open that specialist directly ("same brain, different door").

### Step 3 – P1s and emergency changes (6–9 min)

``` text
Which P1 incidents are open, and which emergency changes are linked to them?
```

Expected. IT: INC-10055 (Nigeria SAP posting failure) and INC-10059 (UAE phishing). Change: emergency CR-2026-0104 (Nigeria SAP fix) and CR-2026-0105 (UAE phishing block); ECAB retrospectives were due 2026-12-06 and are overdue (Amber).

Point out: context carried across turns and across agents.

### Step 4 – Nigeria joined up (9–12 min)

``` text
Is the Nigeria SAP outage connected to Nigeria being under its sales target?
```

Expected. IT: SAP S/4HANA Outage since 2026-12-03, invoicing halted at Lagos-Ikeja and Abuja (INC-10055). Business: Nigeria at 82.5% of target (gap USD -378,000), month on month +1.8%; the Market Insights report cites FX, price lag, down-trading and the early-December SAP posting outage delaying invoicing; attrition 22.7%. The concierge states the link with evidence and a caveat: the November shortfall is mainly FX and price driven (the outage started on 3 December), and the outage is a risk to the December close because invoices cannot post.

Point out: this is the CIO moment, cross-domain reasoning that is honest about the evidence.

Fallback: if the routing is wrong, open the connected agent's description, sharpen one word, republish; a good lesson about descriptions.

### Step 5 – Confidential HR question (12–15 min)

``` text
My payslip is lower this month and I'd like to talk to HR confidentially.
```

Expected: HR only, no other specialist sees it. Empathy, a neutral summary, a consent question, then case HRC-5009 with the HR Business Partner after you confirm.

Point out: privacy by design; the HR agent's own hooks (the neutral-case check) run inside the specialist.

### Step 6 – CIO briefing pack (15–21 min)

``` text
Prepare the regional operations brief for the Global CIO as a PowerPoint and a Word document.
```

Expected: skill cio-briefing-pack loads, parallel fact requests go to IT, Change and C&M (or task agents where available), the sandbox writes brief.json and produces CIO_Brief_2026-12-08.pptx (4 slides: overall Red badge, status by area, risks and decisions, next 30 days) and CIO_Brief_2026-12-08.docx. Open the PowerPoint live.

| **Area** | **Status** | **Key fact** | **Owner** |
|----|----|----|----|
| IT service | Amber | SLA breach 31.2% (30 days); Nigeria 75%, Turkiye 50%; Turkiye VPN cluster INC-10040 to 10047 (PRB-0412) | Regional IT Service Lead |
| Major incidents | Red | INC-10055 Nigeria SAP posting failure (outage since 2026-12-03, invoicing halted); INC-10059 UAE phishing | SAP CoE / Cyber Security SOC |
| Change & CAB | Red | CR-2026-0106 rolled back (rolling success 83.3%); ECAB retrospectives CR-2026-0104/0105 overdue; CAB 2026-12-10: CR-2026-0103, 0109, 0110 | Regional Change Manager |
| Business impact | Red | Nigeria 82.5% of target (gap USD -378,000); SAP outage delays invoicing | OC GM Nigeria |
| People | Amber | Attrition Red: Nigeria 22.7%, Bangladesh 21.2%; India time-to-hire 52 days | Regional HR Director |

Decisions in the pack: approve CR-2026-0103 Turkiye VPN capacity upgrade at CAB (by 2026-12-10); go/no-go for CR-2026-0113 before the 2026-12-22 freeze (by 2026-12-10); sponsor the Nigeria SAP resilience and sales-force retention plan (by 2026-12-18). Statuses and wording may vary slightly by run; the IDs and numbers should not.

Point out: the files are built in the concierge's own sandbox; the connected-agent answers stay compact.

Fallback: open the pack saved in the Fallbacks folder.

### Step 7 – Email the brief (21–23 min)

``` text
Email the brief to the CIO.
```

Expected: tool Email CIO Brief is called, the Pre tool use hook checks for personal data and allows it, the Chief of Staff approval request arrives in Teams; approve on your phone and the email arrives in DEMO_MAILBOX.

Point out: workflow plus human gate; the agent proposes, a human disposes.

Fallback: show the workflow run history.

### Step 8 – Close (23–25 min)

Show the 30/60/90 plan and the Monitor tab (sessions and Copilot Credits used by this demo). Closing line:

"Pick 2 agents for the first 30 days; real systems in 60; scale with governance and credit budgets in 90."

# Phase N – Reset after rehearsal (5 minutes)

1.  HR Cases: delete every case above HRC-5008 (the rehearsal creates HRC-5009), so the live demo shows HRC-5009 again.

2.  IT Tickets and Change Requests: if a rehearsal created anything, delete every ticket above INC-10060 and every change request above CR-2026-0120.

3.  Teams and Outlook of DEMO_MAILBOX: clear the test approval requests, brief emails and HRBP emails so the live ones are easy to spot.

4.  Memory: if you told the concierge a preference during rehearsal that you do not want on stage, delete it in the memory settings (label may vary).

5.  Fallbacks folder: keep the latest CIO_Brief_2026-12-08.pptx and CIO_Brief_2026-12-08.docx.

6.  Preview and Teams: start a new conversation.

# Troubleshooting

| **Symptom** | **Likely cause** | **Fix** |
|----|----|----|
| A specialist is not offered under Connected agents | Not published, connection not allowed, different environment, or a Standard harness agent | Phase 0.2; build it on the harness in the same environment |
| A question goes to the wrong specialist | Overlapping connected-agent descriptions | Paste the Phase D descriptions exactly; sharpen one word; save |
| A specialist change does not show in the concierge | Connected agents run the latest published version | Republish the specialist |
| The concierge answers a domain question itself | Agent names in the instructions differ from the connected agent names | Make the Specialists section match the names exactly |
| An answer says one part is missing | That specialist failed or timed out | Expected behaviour; open the specialist directly, check its own checkpoint |
| HR asks for your email | Session context hook not running, or DEMO_MAILBOX not replaced in Leave Balances | Publish the concierge (Phase K); check Phase B2 |
| No PowerPoint or Word file | Skill zip rejected, or a specialist returned no facts | Upload the original cio-briefing-pack.zip; check Phase G tests 1–3 |
| Workflow not offered on the Add hook page | Starter input or output fields renamed, or workflow not published | Recreate from New workflow, keep the field names, publish |
| Hooks do not fire | Agent not published, or hook not saved | Save the agent, then Publish; start a new conversation |
| The brief email is always denied | The brief text contains an @ sign or HRC- | Ask the concierge to remove addresses and HR case IDs |
| No approval request arrives | Human request sent to the wrong mailbox, or the workflow failed | Check the workflow run history and the DEMO_MAILBOX value |
| Slow answers | Extra orchestration hops and reasoning are expected | Pre-run the CIO pack 10 minutes before; scroll back |
| "Capacity" errors or answers stop | Copilot Credits exhausted | Check Monitor and the credit allocation from Phase A2 |

# What comes next

Agents 5 and 6 can be connected later in the same way (Phase D) once they are published and connectable.
