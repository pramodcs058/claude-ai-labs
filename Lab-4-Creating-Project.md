# Lab 4 — Create a Project for Your Role and Generate an Artifact

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 4 — Projects and Artifacts
**Level:** Beginner to Intermediate
**Duration:** 30 minutes (core) + 15 minutes (optional stretch)
**Format:** Individual, hands-on

---

## 1. Lab overview

In this lab you will build a **Claude Project** for your own role. You will give it reference files and custom instructions, check that Claude uses them, and then generate and refine an **Artifact** — a reusable output such as a status-report template, an FAQ page or a checklist app.

The Project you build today becomes the **foundation of your capstone** in Module 9, so keep it.

### Learning objectives

By the end of this lab you will be able to:

1. Create a Project with a clear name and description.
2. Add reference files to the Project’s knowledge.
3. Write custom instructions that control how Claude works in the Project.
4. Test that Claude follows the Project’s knowledge and instructions.
5. Generate an Artifact from Project knowledge.
6. Refine an Artifact with follow-up edits and use its version history.
7. Apply safe sharing practices to Projects and Artifacts.

### Prerequisites

| Item | Details |
|---|---|
| Labs 1–3 | Completed. You will reuse RCTF and your prompt library. |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Model | **Sonnet** (latest version) |
| Tools | Microsoft Word, Google Docs or a text editor, to save the reference files |
| Materials | Role tracks (Section 2), reference files (Appendix A), instruction templates (Appendix B) |

> **Data policy:** This lab uses **synthetic data only**. Do not upload real patient data (PHI), customer files, contracts, pricing, credentials or confidential company documents to your Project.

### Lab timing

| Part | Activity | Time |
|---|---|---|
| A | Choose your role track | 2 min |
| B | Prepare 2–3 reference files | 4 min |
| C | Create the Project | 2 min |
| D | Add the reference files to Project knowledge | 3 min |
| E | Write custom instructions | 5 min |
| F | Test the Project | 3 min |
| G | Generate an Artifact | 5 min |
| H | Refine the Artifact and use version history | 4 min |
| I | Debrief | 2 min |
| | **Total** | **30 min** |
| J | Optional stretch: checklist app, FAQ page, safe sharing | +15 min |

---

## 2. Part A — Choose your role track (2 minutes)

Pick the track closest to your job. The **Implementation track is fully worked** in this guide, with all reference files provided in Appendix A. Other tracks reuse the shared Style Guide and use Claude to create one or two more synthetic files (Part B, Option 2).

| Role | Project name | Reference files (synthetic) | Artifact to generate |
|---|---|---|---|
| **Implementation** *(worked example)* | Implementation Status Reports | A1 Style Guide; A2 Status Report Standard; A3 Go-Live Tracker | Weekly status report and reusable template |
| Support | Support Reply Assistant | A1 Style Guide; reply standards; one knowledge-base article | Customer FAQ page |
| QA | QA Test Design | A1 Style Guide; test case standard; one user story | Test-case checklist app |
| Product | Product Feedback Synthesis | A1 Style Guide; 10 feedback comments; PRD outline template | Feedback themes report |
| Engineering | Engineering Docs Helper | A1 Style Guide; documentation standard; one sample script | README template |
| Operations | Meetings and SOPs Assistant | A1 Style Guide; SOP template; one set of meeting notes | Action-item tracker app |

**Not sure?** Choose the **Implementation** track. It uses every skill in this lab.

**Checkpoint:** You have chosen a track and written down your Project name.

---

## 3. Part B — Prepare 2–3 reference files (4 minutes)

### Option 1 — Implementation track (use the files provided)

1. Open **Appendix A**.
2. For each of the three files below, copy the text into a new document and save it with the name shown:

   | File | Save as | Format |
   |---|---|---|
   | A1 | `Writing-Style-Guide` | `.docx` or `.txt` |
   | A2 | `Weekly-Status-Report-Standard` | `.docx` or `.txt` |
   | A3 | `Lakeside-Go-Live-Tracker` | `.txt` |

3. Save all three files in the same folder, for example **Documents › Claude-Lab-4**.

### Option 2 — Other tracks (create synthetic files with Claude)

1. Save **A1 Writing Style Guide** from Appendix A (every track uses it).
2. Open a **New chat** (outside any Project) and use this prompt to draft your second file. Replace the bracketed text:

   ```text
   ROLE: You are a [your role, e.g., QA lead] at a healthcare
   software company.

   TASK: Write a one-page, fictional [file type, e.g., "test case
   writing standard"] for training purposes.

   CONTEXT: It will be used as reference material in a training lab.
   It must contain no real patient data, real people, real clients
   or real company information. Use fictional names only.

   FORMAT: Clear headings and bullet points, under 350 words. Start
   with the line "SYNTHETIC — FOR TRAINING USE ONLY".
   ```

3. Review the result and remove anything that looks real. Copy it into a document and save it.
4. **Optional:** repeat Step 2 for a third file (e.g., a sample user story or knowledge-base article).

**Checkpoint:** You have two or three saved, synthetic reference files.

> **Why files and not just a prompt?** Project knowledge is available in **every chat** in the Project. You upload the reference material once, instead of pasting it every time.

---

## 4. Part C — Create the Project (2 minutes)

1. Open **https://claude.ai** and confirm you are in the **company workspace**.
2. In the left sidebar, click **Projects**.
3. Click **+ New project** (or **Create project**).
4. Enter the details for your track. Implementation example:

   | Field | What to enter |
   |---|---|
   | **Name** | `Implementation Status Reports` |
   | **Description** | `Weekly client status reports, templates and checklists for implementation projects. Training project — synthetic data only.` |

5. If a **visibility** option is shown, keep it **Private** for this lab.
6. Click **Create project**.

**Checkpoint:** You see your new Project page with an empty chat box and a **Project knowledge** panel (usually on the right).

---

## 5. Part D — Add the reference files to Project knowledge (3 minutes)

1. On the Project page, find the **Project knowledge** panel.
2. Click **+** (or **Add content**) and choose **Upload from device**.
3. Select your two or three reference files and upload them.
4. Wait until every file appears in the knowledge list.
5. Check the **capacity indicator**, if shown. Three short files use only a small fraction of the available space.

**Checkpoint:** All your reference files appear under **Project knowledge**.

> **Other ways to add knowledge:** You can also add text content directly, or connect files from approved sources such as Google Drive. In this lab, use uploaded synthetic files only.

### What makes good Project knowledge?

| Good | Avoid |
|---|---|
| Style guides, templates and standards | Real patient or customer records |
| Process documents and checklists | Credentials, keys or internal pricing |
| Product guides and FAQs (non-confidential) | Out-of-date or conflicting versions of a document |
| Clear file names that describe the content | Huge files that are mostly irrelevant |

---

## 6. Part E — Write custom instructions (5 minutes)

Custom instructions tell Claude **how to behave in every chat** in this Project. Think of them as a standing RCTF brief.

1. On the Project page, click **Set project instructions** (or **Edit** next to *Instructions*).
2. Write your instructions using the structure below. The **Implementation example** is ready to use; templates for other tracks are in **Appendix B**.

   ```text
   ROLE
   You are an assistant to the Implementation team at a healthcare
   software company. You help prepare client status reports,
   templates and go-live checklists.

   AUDIENCE
   Client clinic administrators and our internal leadership team.

   ALWAYS
   - Follow the Writing Style Guide in the project knowledge.
   - Follow the Weekly Status Report Standard for every status
     report, including its section order and RAG definitions.
   - Use only facts from the project knowledge or from my message.
   - If information is missing, write [TBC] and list what is missing
     at the end.
   - Create status reports, templates and checklists as artifacts.

   NEVER
   - Invent dates, figures, owners or commitments.
   - Include patient data, credentials or internal pricing.
   - Blame clients or third parties.

   TONE AND FORMAT
   Professional, clear and client-friendly. Plain language. Use
   headings and tables where the standard requires them.
   ```

3. Click **Save**.

**Checkpoint:** Your instructions are saved and visible on the Project page.

### Instruction-writing tips

- **Reference files by name** (“Follow the Weekly Status Report Standard”) so Claude knows which file to use.
- **Say what to do when information is missing.** “Write [TBC]” prevents invented facts.
- **Keep it short.** Clear rules work better than long essays. Put long reference material in files, not instructions.
- **Write ALWAYS and NEVER lists.** They are easy to read, test and update.

---

## 7. Part F — Test the Project (3 minutes)

Before generating anything, confirm that Claude is using your files and instructions.

1. In the Project, click into the chat box to start a **new chat inside the Project**. Confirm **Sonnet** is selected.
2. Send this test prompt:

   ```text
   Before we start, answer these three questions using only the
   project knowledge:
   1. What sections must a weekly status report contain, in order?
   2. How is an Amber status defined?
   3. What is the current forecast go-live date for Lakeside Medical
      Group, and why did it change?
   ```

   *(Other tracks: ask three questions whose answers are in your own reference files.)*

3. Check each answer against Appendix A:
   - Sections should match **A2, Section 2** (eight sections).
   - Amber should match the **A2 RAG definitions**.
   - Go-live should be **8 February 2027**, moved because of the **billing module delay**.
4. Now test the “missing information” rule. Send:

   ```text
   What is the contract value for the Lakeside project?
   ```

   *Expected:* Claude says this is **not in the project knowledge** and does not invent a figure.

**Checkpoint:** Claude answers from your files and does not invent missing information. If it does not, see Section 13, Troubleshooting.

---

## 8. Part G — Generate an Artifact (5 minutes)

### Implementation track — weekly status report

1. In the **same Project chat**, send:

   ```text
   Create the weekly status report for Lakeside Medical Group for the
   week ending 8 January 2027, as an artifact.

   Use the Lakeside Go-Live Tracker for all facts, follow the Weekly
   Status Report Standard exactly, and apply the Writing Style Guide.
   Prepared by: [Your name], Implementation Manager.
   ```

2. Watch the **Artifact panel** open beside the chat. The report appears there as a separate, formatted document.
3. Review the Artifact against the **quality checklist in Appendix C**:
   - All **eight sections**, in the correct order
   - Correct **RAG** status for each milestone, and **Amber** overall
   - Dates written as in the Style Guide (e.g., **26 January 2027**)
   - **Client actions** listed clearly
   - No invented facts

### Other tracks — suggested prompts

| Track | Prompt to send |
|---|---|
| Support | `Using the project knowledge, create a customer FAQ page as an artifact with 8 questions and answers about [topic]. Follow the Writing Style Guide.` |
| QA | `Using the user story in the project knowledge, create an interactive test-case checklist app as an artifact. Each test case should have a checkbox, a Pass/Fail selector and a notes field.` |
| Product | `Using the feedback comments in the project knowledge, create a feedback themes report as an artifact: top 4 themes, supporting comments, and suggested next steps.` |
| Engineering | `Using the documentation standard and sample script in the project knowledge, create a README template as an artifact, with placeholders for every section.` |
| Operations | `Using the meeting notes in the project knowledge, create an interactive action-item tracker as an artifact with owner, due date and status filters.` |

> **If Claude replies in the chat instead of creating an Artifact,** send: *“Please create this as an artifact.”*

**Checkpoint:** You have a complete Artifact open in the Artifact panel.

---

## 9. Part H — Refine the Artifact and use version history (4 minutes)

### Step H1 — Make two targeted edits

Send these follow-up prompts one at a time in the same chat (Implementation track; other tracks adapt the wording):

1. ```text
   Shorten the executive summary to under 60 words and make the key
   message about the revised go-live date the first sentence.
   ```

2. ```text
   Add a "What we need from you" box near the top of the report,
   listing the client actions with their due dates.
   ```

After each prompt, check that Claude **updated the existing Artifact** rather than starting over, and that nothing else changed unexpectedly.

### Step H2 — Turn the report into a reusable template

```text
Create a reusable version of this report as a separate artifact.
Replace every client-specific detail with a clear placeholder in
square brackets, e.g., [Client name], [Week ending date],
[Milestone], [RAG status]. Keep the section structure and the
guidance from the Weekly Status Report Standard as short notes
under each heading.
```

This template is the **status-report template** you can reuse for any client.

### Step H3 — Use version history

1. In the Artifact panel, find the **version controls** (often arrows or a version menu near the Artifact title).
2. Step back to an earlier version, then forward to the latest one.
3. Note how each edit created a new version you can return to.

### Step H4 — Fix with Claude (interactive Artifacts)

If you build an interactive Artifact (an app) and it shows an error, click **Fix with Claude** (or describe the problem in the chat). Claude reads the error and updates the Artifact.

**Checkpoint:** You have a refined status report **and** a reusable template, and you have used version history.

> **Save to your prompt library:** Add the prompt from Part G and the template prompt from Step H2 to **My-Prompt-Library** from Lab 3.

---

## 10. Part I — Debrief (2 minutes)

Be ready to share short answers:

1. How did the custom instructions change Claude’s answers compared with a normal chat?
2. Did Claude get every RAG status right? If not, how did you correct it?
3. What would you put in a Project for your real day-to-day work (using approved, non-sensitive material)?
4. Which Artifact would save your team the most time each week?

---

## 11. Part J — Optional stretch (15 minutes)

### J1 — Build an interactive go-live checklist app (5 minutes)

In your Project chat, send:

```text
Create an interactive go-live readiness checklist app as an artifact
for Lakeside Medical Group, based on the go-live tracker.

Requirements:
- Group items by phase: Data, Configuration, Training, Testing,
  Go-live.
- Each item has a checkbox, an owner and a due date.
- Show a progress bar with the percentage of items completed.
- Include a filter to show only incomplete items.
- Keep the design clean and professional.
```

Test the app: tick items, use the filter, and check the progress bar. If anything fails, use **Fix with Claude**.

### J2 — Build a client FAQ page (5 minutes)

```text
Create a client-facing FAQ page as an artifact for Lakeside Medical
Group about the revised go-live plan. Include 6 questions a clinic
administrator is likely to ask, with clear answers based only on the
project knowledge. Mark any answer that needs confirmation as [TBC].
```

### J3 — Practise safe sharing (5 minutes, discussion only)

Review the sharing options for your Project and Artifact **without sharing anything externally**:

1. Find the **Share** option on your Project (Team and Enterprise plans can share Projects with colleagues).
2. Find the **Share** or **Publish** option on your Artifact.
3. Discuss with a partner:
   - Who would need access to this Project in real life?
   - What must be checked before an Artifact is shared?
   - Why should a report containing client information never be published publicly?

> **Rule:** Share only inside the company workspace, only with people who need it, and only after checking the content contains no PHI, credentials or confidential data. Follow your company’s sharing policy.

---

## 12. Projects vs. normal chats — quick reference

| Feature | Normal chat | Project chat |
|---|---|---|
| Reference files | Attach in every chat | Upload once; available in every Project chat |
| Instructions | Repeat in every prompt | Set once as custom instructions |
| Best for | One-off questions and tasks | Recurring work with shared standards |
| Sharing (Team / Enterprise) | Individual | Can be shared with colleagues |

---

## 13. Troubleshooting

| Problem | What to do |
|---|---|
| You cannot find **Projects** in the sidebar | Check you are in the company workspace. Projects may need to be enabled for your account; tell the trainer. |
| A file will not upload | Save it as `.docx`, `.pdf` or `.txt` and try again. Check the file is not empty. |
| Claude does not use the Project files | Make sure you are chatting **inside the Project**, not in a normal chat. Name the file in your prompt: “Use the Weekly Status Report Standard.” |
| Claude invents a missing fact | Strengthen the instructions: “If a fact is not in the project knowledge, write [TBC]. Never invent it.” Then regenerate. |
| No Artifact appears | Ask: “Please create this as an artifact.” Check with your trainer that Artifacts are enabled. |
| An edit rewrote the whole Artifact | Be specific: “Change only the executive summary. Keep everything else exactly the same.” Use version history to go back if needed. |
| The interactive app shows an error | Click **Fix with Claude**, or paste the error into the chat. |
| Wrong RAG status | Ask Claude to explain its reasoning against the RAG definitions, then correct it. |

---

## 14. Completion checklist

- [ ] Chose a role track
- [ ] Saved **2–3 synthetic** reference files
- [ ] Created a Project with a clear name and description
- [ ] Uploaded the reference files to **Project knowledge**
- [ ] Wrote and saved **custom instructions** with ALWAYS and NEVER rules
- [ ] Tested that Claude answers from Project knowledge and does not invent missing facts
- [ ] Generated an **Artifact** from Project knowledge
- [ ] Made two targeted edits to the Artifact
- [ ] Created a **reusable template** version
- [ ] Used **version history**
- [ ] Saved the key prompts to **My-Prompt-Library**
- [ ] Used **synthetic data only** and kept the Project **private**

---

## Key takeaways

- **A Project is a briefed workspace:** knowledge and instructions apply to every chat inside it.
- **Good instructions prevent problems:** tell Claude what to follow, what never to do, and what to do when information is missing.
- **Test before you trust:** ask questions you can check against your files.
- **Artifacts are reusable outputs:** refine them with specific edits, and use version history to go back.
- **Share carefully:** inside the company workspace, with the right people, after checking the content.

---

## Appendix A — Reference files (Implementation track, synthetic)

> All content below is fictional and for training use only. Client names, people, products and figures are invented.

### A1 — Writing Style Guide

```text
SYNTHETIC — FOR TRAINING USE ONLY

WRITING STYLE GUIDE (TRAINING VERSION)

1. Voice
- Professional, warm and direct.
- Plain language. Explain any technical term the first time.
- Active voice: "We will fix the issue," not "The issue will be
  fixed."
- Average sentence length: 20 words or fewer.

2. Dates, times and numbers
- Write dates as: 15 January 2027 (no ordinal "15th").
- Include the time zone for times: 10:00 IST.
- Use numerals for all numbers in reports (3 sessions, 12 clinics).
- Percentages: 18% (no space).

3. Status language
- Use only: On track, At risk, Off track.
- Pair status words with RAG colours: Green = On track,
  Amber = At risk, Red = Off track.
- Never use colour alone; always include the status word.

4. Client communication
- Lead with the key message.
- Acknowledge problems openly; never blame the client or third
  parties.
- Every problem statement must include what we are doing about it.
- End with a clear next step or action.

5. Words to avoid
- "ASAP", "ASAP-ish", "just", "simply", "obviously".
- Unexplained acronyms (except RAG, UAT and EHR after first use).

6. Product names (fictional)
- CarePoint Scheduling, CarePoint Billing. Always use the full name
  the first time in a document.
```

### A2 — Weekly Status Report Standard

```text
SYNTHETIC — FOR TRAINING USE ONLY

WEEKLY IMPLEMENTATION STATUS REPORT STANDARD

1. Purpose
Every active implementation project sends one status report to the
client each Friday. The report must be readable in under 3 minutes.

2. Required sections (in this order)
  1. Header: client, project, week ending, prepared by, overall
     status (RAG + status word).
  2. Executive summary: 80 words or fewer; key message first.
  3. Milestones: table with Milestone, Owner, Planned date,
     Forecast date, Status (RAG + status word).
  4. Completed this week: bullet list.
  5. Planned next week: bullet list.
  6. Risks and issues: table with ID, Description, Impact, Owner,
     Mitigation.
  7. Actions needed from the client: bullet list with due dates.
  8. Next status call: date and time with time zone.

3. RAG definitions
- Green (On track): forecast date equals planned date, or the item
  is complete.
- Amber (At risk): forecast date is up to 2 weeks after the planned
  date, OR there is an open issue with an agreed mitigation.
- Red (Off track): forecast date is more than 2 weeks after the
  planned date, OR there is an open issue with no mitigation.

4. Overall status
The overall status equals the worst milestone status, unless the
report explains why a different status applies.

5. Rules
- Use only verified facts. Mark unconfirmed items as [TBC].
- Never include patient data or internal pricing.
```

### A3 — Lakeside Go-Live Tracker

```text
SYNTHETIC — FOR TRAINING USE ONLY

GO-LIVE TRACKER — LAKESIDE MEDICAL GROUP (FICTIONAL)
Project: CarePoint Scheduling and CarePoint Billing implementation
Implementation Manager: A. Mehta (fictional)
Tracker updated: 8 January 2027

MILESTONES
Milestone | Owner | Planned date | Forecast date | Notes
Project kick-off | A. Mehta | 5 October 2026 | 5 October 2026 | Complete
Data migration (synthetic test load) | Data team | 20 November 2026 | 20 November 2026 | Complete
Scheduling configuration | R. Silva | 11 December 2026 | 11 December 2026 | Complete
Front-desk staff training | Training team | 8 January 2027 | 8 January 2027 | 4 of 4 sessions complete (final session held 7 January)
Billing module update (claims export) | Billing development team | 12 January 2027 | 26 January 2027 | Integration testing found incorrect totals in some claims exports. Fix in progress; extra automated regression tests added.
User acceptance testing (UAT) | Client and QA team | 15 January 2027 | 29 January 2027 | Depends on billing module update
Go-live | All teams | 1 February 2027 | 8 February 2027 | Moved 1 week because of billing module delay

COMPLETED THIS WEEK
- Final front-desk training session held on 7 January 2027.
- Root cause of claims export issue identified.
- Extra automated regression tests for claims exports added.

PLANNED NEXT WEEK
- Complete the claims export fix and begin retesting.
- Prepare UAT scripts with the client.
- Send weekly update on Friday 15 January 2027.

RISKS AND ISSUES
R1 | Claims export fix may need more than one retest cycle | Could delay UAT further | Billing development team | Daily progress check; extra QA capacity reserved
R2 | 2 of 4 client UAT testers on leave in late January | UAT may take longer | Clinic administrator | Client to confirm replacement testers
R3 | Known issue: external calendar sync delayed up to 10 minutes | Minor inconvenience for staff | Product team | Fix planned in a later release; workaround shared

ACTIONS NEEDED FROM CLIENT
- Confirm UAT testers by 15 January 2027.
- Approve the revised go-live date of 8 February 2027 by 13 January 2027.

NEXT STATUS CALL
Friday 15 January 2027, 10:00 IST
```

---

## Appendix B — Custom instruction templates (other tracks)

Use this structure and replace the bracketed text.

```text
ROLE
You are an assistant to the [team] team at a healthcare software
company. You help with [main tasks].

AUDIENCE
[Who reads the outputs, e.g., customers, testers, leadership.]

ALWAYS
- Follow the Writing Style Guide in the project knowledge.
- Follow the [name of your second file] for [type of output].
- Use only facts from the project knowledge or my message.
- If information is missing, write [TBC] and list what is missing.
- Create [type of output] as artifacts.

NEVER
- Invent facts, figures, dates or commitments.
- Include patient data, credentials or confidential information.

TONE AND FORMAT
[e.g., empathetic and concise; tables for test cases; headings for
documents.]
```

**Track-specific ALWAYS rules (examples):**

| Track | Add these rules |
|---|---|
| Support | Acknowledge the customer’s issue in the first sentence. Never promise a fix date that is not in the knowledge base. |
| QA | Cover positive, negative and boundary cases. Use IDs in the format TC-01. Flag ambiguous requirements. |
| Product | Group feedback into themes with counts. Separate customer evidence from your own suggestions. |
| Engineering | Use Markdown. Include setup, usage, configuration and troubleshooting sections. Never include real secrets in examples. |
| Operations | Every action item needs an owner and a due date. Mark missing owners as [Unassigned]. |

---

## Appendix C — Quality checklist and answer key (Implementation track)

### Expected milestone statuses

| Milestone | Planned | Forecast | Expected status |
|---|---|---|---|
| Project kick-off | 5 October 2026 | 5 October 2026 | Green — On track (complete) |
| Data migration | 20 November 2026 | 20 November 2026 | Green — On track (complete) |
| Scheduling configuration | 11 December 2026 | 11 December 2026 | Green — On track (complete) |
| Front-desk staff training | 8 January 2027 | 8 January 2027 | Green — On track (complete) |
| Billing module update | 12 January 2027 | 26 January 2027 | Amber — At risk (2-week slip, mitigation in place) |
| User acceptance testing | 15 January 2027 | 29 January 2027 | Amber — At risk (2-week slip, dependent on billing) |
| Go-live | 1 February 2027 | 8 February 2027 | Amber — At risk (1-week slip) |

**Overall status:** **Amber — At risk** (worst milestone status).

### Quality checklist

| Check | Pass? |
|---|---|
| All 8 sections present, in the order set by the Standard | |
| Executive summary 80 words or fewer, key message first | |
| Every milestone shows RAG colour **and** status word | |
| Overall status is Amber — At risk | |
| Dates follow the Style Guide format (e.g., 26 January 2027) | |
| Both client actions listed with due dates (13 and 15 January 2027) | |
| Risks table includes R1, R2 and R3 with mitigations | |
| Next status call: Friday 15 January 2027, 10:00 IST | |
| No blame on the client or third parties | |
| No invented facts; unknown items marked [TBC] | |

---

*Model names, feature labels and menu locations change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
