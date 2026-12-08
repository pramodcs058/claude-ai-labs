# Lab 7 — Working with Skills and Connectors

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 7 — Extending Claude: Skills and Connectors (awareness level)
**Level:** Beginner
**Duration:** 45 minutes
**Format:** Hands-on activities plus an instructor-led connector walkthrough

---

## 1. Lab overview

Claude can be extended in two main ways:

- **Skills** teach Claude *how* to do a task well (for example, how to build a proper Excel file).
- **Connectors** give Claude *access* to your tools and data (for example, documents in Google Drive).

In this lab you will try the built-in Skills, look inside a Skill, browse the Connectors Directory, watch your instructor connect a **safe sandbox Google Drive** and summarize a document from it, practise choosing between Skills, Connectors and Projects, and take a first look at plugins.

### Learning objectives

By the end of this lab you will be able to:

1. Explain what Agent Skills are and how Claude loads them on demand.
2. Use the built-in Skills to create Word, Excel, PowerPoint and PDF files.
3. Explain what Connectors (MCP) are and what they enable.
4. Describe how a connector is added, authorized, used and disconnected.
5. Choose between a Skill, a Connector and a Project for a given task.
6. Describe what plugins are and where to find the Customize section in Claude Desktop.

### Prerequisites

| Item | Details |
|---|---|
| Labs 1–6 | Completed |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Model | **Sonnet** (latest version) |
| Feature | **Code execution and file creation** turned on (needed for the built-in Skills) |
| Software | Word, Excel and PowerPoint (or compatible apps) to open the files you create |
| Connector access | **Not required for participants.** The instructor uses a sandbox account. |

> **Data and security policy:** Use **synthetic data only**. Do **not** connect your personal or work Google, Microsoft, Slack or GitHub accounts during this lab. Only the instructor connects, using a **sandbox account** that contains fictional documents.

### Lab timing

| Part | Activity | Who | Time |
|---|---|---|---|
| A | Try the built-in Skills (Word, Excel, PowerPoint, PDF) | Participants | 10 min |
| B | Look inside a Skill | Participants | 5 min |
| C | Explore the Connectors Directory (browse only) | Participants | 5 min |
| D | **Connector walkthrough:** connect a sandbox Google Drive and summarize a document | Instructor-led | 12 min |
| E | Decision guide: Skills vs. Connectors vs. Projects | Participants | 6 min |
| F | First look at plugins and the Customize section | Instructor demo | 4 min |
| G | Debrief | Group | 3 min |
| | **Total** | | **45 min** |

---

## 2. Key concepts (read before you start)

| | **Skill** | **Connector (MCP)** | **Project** |
|---|---|---|---|
| **What it is** | A folder of instructions, scripts and resources that teaches Claude a task | A secure link between Claude and another app, built on the Model Context Protocol (MCP) | A workspace with its own knowledge files and custom instructions |
| **What it gives Claude** | **Know-how** — *how* to do something well | **Access** — live data and actions in another app | **Context** — background and rules for ongoing work |
| **When it is used** | Loaded automatically, only when a task needs it | When you turn it on and ask for something it can do | In every chat inside the Project |
| **Examples** | Word, Excel, PowerPoint, PDF; a company report format | Google Drive, Gmail, Google Calendar, Slack, GitHub | “Implementation Status Reports” from Lab 4 |

**How Skills load (in plain language):** Claude sees only a **short description** of each available Skill. When your request matches one — say, *“create an Excel tracker”* — Claude opens that Skill’s full instructions and follows them. Unused Skills cost nothing, so many Skills can be available at once.

---

## 3. Part A — Try the built-in Skills (10 minutes)

Claude has built-in Skills for **Word (.docx)**, **Excel (.xlsx)**, **PowerPoint (.pptx)** and **PDF**. They help Claude produce real, well-formatted files you can download.

### Step A1 — Check your settings (1 minute)

1. Open **https://claude.ai** and confirm you are in the **company workspace**.
2. Click your **name or initials** › **Settings** › **Capabilities** (label may vary).
3. Confirm **Code execution and file creation** is **on**.
4. Look for a **Skills** section on the same page. Note which Skills are listed and whether they are turned on.

> If you cannot find the Skills section, your workspace may manage Skills centrally. Continue with the lab — the built-in Skills are used automatically when file creation is on.

### Step A2 — Create a Word document (3 minutes)

1. Click **New chat** and select **Sonnet**.
2. Send:

   ```text
   Create a Word document titled "New Starter — First Week Checklist"
   for a new Support Engineer at a healthcare software company.

   Include:
   - A short welcome paragraph.
   - A table with columns: Day, Task, Owner, Done (leave Done empty).
     Add 8 tasks across Monday to Friday.
   - A "Key contacts" section with placeholder names in [brackets].
   - A sign-off line for the manager.

   Use clear headings and a professional layout. All names are
   fictional placeholders.
   ```

3. Watch Claude’s progress. You may see it **read the Word skill** before it builds the file.
4. **Download** the `.docx` file and open it in Word. Check the headings and the table.

### Step A3 — Create an Excel workbook (3 minutes)

1. In the **same chat**, send:

   ```text
   Create an Excel workbook called "Training Attendance Tracker".

   - Columns: Name, Team, Module 1 to Module 9 (Yes/No), and
     Completion %.
   - Completion % must be a formula that counts the "Yes" values
     across the 9 module columns and divides by 9.
   - Add 6 rows of fictional participants.
   - Format Completion % as a percentage, freeze the header row,
     and highlight rows below 50% completion in light orange.
   ```

2. **Download** the file and open it in Excel.
3. **Test the formula:** change one participant’s “No” to “Yes”. Does **Completion %** update automatically?

### Step A4 — Optional: PowerPoint and PDF (if time allows)

Choose **one**:

- **PowerPoint:**
  ```text
  Create a 3-slide PowerPoint: (1) title "Skills vs Connectors vs
  Projects", (2) a comparison table of the three, (3) one example
  for each from a healthcare software company. Clean, professional
  design.
  ```
- **PDF:**
  ```text
  Convert the First Week Checklist into a one-page PDF I can print.
  ```

### Step A5 — Ask Claude about the Skill it used (1 minute)

Send:

```text
Which skills did you use to create these files, and what did each
one help you do?
```

**Checkpoint:** You have downloaded at least a Word document and an Excel workbook, and you can name the Skills Claude used.

---

## 4. Part B — Look inside a Skill (5 minutes)

A Skill is a **folder**. At minimum it contains one file, `SKILL.md`, with a short description and instructions. It can also contain scripts, templates and reference files.

### Step B1 — Read the anatomy of a Skill (2 minutes)

```text
weekly-status-report/              <- the Skill folder
├── SKILL.md                       <- required: description + instructions
├── templates/
│   └── status-report-template.docx <- optional resource
└── reference/
    └── rag-definitions.md         <- optional reference file
```

### Step B2 — Read an example `SKILL.md` (2 minutes)

This example turns the status-report standard from **Lab 4** into a Skill that any chat can use:

```markdown
---
name: weekly-status-report
description: Creates weekly client implementation status reports in
  the company's standard format, with RAG status. Use when asked for
  a status report, project update or weekly client report.
---

# Weekly Status Report

## Steps
1. Collect: client, project, week ending, milestones, risks,
   client actions.
2. Assign each milestone a RAG status using reference/rag-definitions.md.
3. Build the report in this order: Header, Executive summary
   (max 80 words), Milestones table, Completed this week,
   Planned next week, Risks and issues, Client actions,
   Next status call.
4. Use templates/status-report-template.docx for Word output.

## Rules
- Never invent dates or figures; mark unknown items as [TBC].
- Never include patient data or internal pricing.
```

### Step B3 — Discuss with your neighbour (1 minute)

1. Which part tells Claude **when** to use the Skill? *(Answer: the `description`.)*
2. How is this different from putting the same rules in **Project instructions**? *(Hint: a Skill can be used in **any** chat; Project instructions apply only inside that Project.)*

> **Awareness:** Organizations can upload **custom Skills** for their teams, and individuals may be able to add their own in Settings. Writing Skills is covered in the **intermediate track**.

**Checkpoint:** You can explain what `SKILL.md` contains and how Claude decides to use a Skill.

---

## 5. Part C — Explore the Connectors Directory (5 minutes, browse only)

**Connectors** use the **Model Context Protocol (MCP)**, an open standard that lets Claude securely read from — and, where allowed, act in — other apps.

### Step C1 — Open the Connectors page (2 minutes)

1. Click your **name or initials** › **Settings** › **Connectors** (label may vary).
2. Look at the **connected** list (probably empty) and click **Browse connectors** (or similar) to open the **Connectors Directory**.

> **Do not click Connect** on any connector in this part.

### Step C2 — Explore three connectors (3 minutes)

Open the details page of **three** connectors, for example **Google Drive**, **Slack** and **GitHub**. For each, note:

| Connector | What can Claude do with it? | What access does it ask for? | Example use in your role |
|---|---|---|---|
| Google Drive | | | |
| Slack | | | |
| GitHub | | | |

**Common connectors and what they enable:**

| Connector | Typical uses |
|---|---|
| **Google Drive** | Search, read and summarize documents |
| **Gmail** | Find and summarize emails; draft replies |
| **Google Calendar** | Check availability; summarize upcoming meetings |
| **Slack** | Search channels and threads; summarize discussions |
| **GitHub** | Read repositories, issues and pull requests |
| **More in the directory** | Project tools, CRMs, knowledge bases and others |

> **Remember:** A connector acts **with your permissions**. Anything your account can see, Claude can potentially see when the connector is on. On Team and Enterprise plans, **administrators decide which connectors are available**.

**Checkpoint:** You can name three connectors and what each one enables.

---

## 6. Part D — Instructor-led walkthrough: connect a sandbox Google Drive (12 minutes)

**Participants watch and take notes.** If your trainer has provided sandbox credentials, you may follow along; otherwise, do **not** connect any account.

### Instructor pre-lab setup (complete before the session)

- [ ] Create or obtain a **sandbox Google account** that contains **no real company or customer data**.
- [ ] In its Google Drive, create a folder **Claude Lab Sandbox** with the three synthetic Google Docs from **Appendix A**:
  - `Onboarding Guide — New Support Engineer`
  - `Support Escalation Policy`
  - `CarePoint Scheduling v4.2 Release Notes` (text from Lab 2, Appendix A)
- [ ] Confirm the **Google Drive connector** is enabled for the training workspace (ask an admin if needed).
- [ ] Do a full dry run, including **disconnecting** at the end.
- [ ] Close or hide anything personal on the screen you will share.

### Step D1 — Add the connector (3 minutes)

The instructor shows each step on screen:

1. Open **Settings › Connectors** in Claude.ai.
   *(In **Claude Desktop**, the same option is in Settings or the **Customize** section.)*
2. Find **Google Drive** in the directory and click **Connect**.
3. A Google sign-in window opens. Sign in with the **sandbox account only**.
4. **Review the permissions screen.** Read aloud what Claude is asking to access.
5. Click **Allow**. Google Drive now appears in the **connected** list.

**Discussion point:** *Why do we use a sandbox account instead of a real work account for training?*

### Step D2 — Turn on the connector in a chat (1 minute)

1. Click **New chat** and select **Sonnet**.
2. Click the **+** (or tools) button next to the message box.
3. Confirm **Google Drive** is **on** for this chat.

### Step D3 — Summarize a document from Drive (4 minutes)

Send each prompt and talk through the result.

**Prompt 1 — Summarize one document**

```text
Find the document "Onboarding Guide — New Support Engineer" in my
Google Drive and summarize it in five bullet points for a new hire.
Include a link to the document.
```

Point out:
- Claude **searched Drive** and opened the right file (you may see the tool step).
- The summary **links back to the source**, so you can verify it.

**Prompt 2 — Search across documents**

```text
Which documents in my Drive mention escalation? For each, give the
title and a one-line description.
```

**Prompt 3 — Check it stays grounded**

```text
According to the escalation policy, what is the financial penalty
for missing an SLA?
```

*Expected:* Claude says the policy **does not mention** financial penalties. It should not invent one.

### Step D4 — Combine a Connector and a Skill (2 minutes)

```text
Using the onboarding guide and the escalation policy in my Drive,
create a one-page "First Week Quick Reference" as a Word document.
```

Point out: the **connector** supplied the content; the **Word Skill** produced the file. This is how Skills and Connectors work together.

### Step D5 — Disconnect (1 minute)

1. Open **Settings › Connectors**.
2. Find **Google Drive** and click **Disconnect** (or the menu › **Disconnect**).
3. Confirm it no longer appears as connected.

**Discussion point:** *When should you disconnect a connector you are not using?*

### Connector safety rules

| Do | Don’t |
|---|---|
| Use only connectors **approved** by your organization | Connect personal accounts to the company workspace, or company accounts to personal Claude |
| Check the **permissions** before clicking Allow | Grant access “just to try it” |
| Review any **action** Claude proposes (send, post, edit) before approving | Let Claude act in other apps without reviewing |
| Treat connected documents and emails as **untrusted content** (prompt injection) | Assume everything Claude reads is safe or accurate |
| **Disconnect** connectors you no longer use | Leave unused connectors connected |

**Checkpoint:** You can describe the five steps: **add → authorize → enable in chat → use → disconnect**.

---

## 7. Part E — Decision guide: Skills vs. Connectors vs. Projects (6 minutes)

### Quick decision guide

```text
Do you need Claude to reach LIVE data or take ACTIONS in another app?
   YES -> Connector

Do you need a REPEATABLE METHOD or FORMAT that works in ANY chat?
   YES -> Skill

Do you need ONGOING CONTEXT (files + instructions) for one area of work?
   YES -> Project

Need more than one? Combine them.
```

### Exercise — Choose the right tool (4 minutes)

For each situation, choose **Project**, **Skill**, **Connector**, or a **combination**. Write your answers, then compare with **Appendix B**.

| # | Situation | Your choice |
|---|---|---|
| 1 | Every status report, in any chat, must follow the company’s standard format | |
| 2 | Summarize the latest product spec stored in Google Drive | |
| 3 | The Support team’s ongoing work, using knowledge-base articles and tone rules | |
| 4 | Create an Excel tracker with working formulas | |
| 5 | Check the #release Slack channel and draft a summary for leadership | |
| 6 | Weekly client reports for the Implementation team, using a tracker in Drive and the standard format | |
| 7 | Review open issues in a GitHub repository | |
| 8 | Apply the company brand guidelines to every document anyone creates | |

### Discussion (2 minutes)

Which situation from your own role would benefit most from a Skill, a Connector or a Project?

---

## 8. Part F — First look at plugins and the Customize section (4 minutes, instructor demo)

### What is a plugin?

A **plugin** bundles several extensions into **one installable package** for a role or team. A plugin can include:

- **Skills** — methods and formats
- **Connectors** — access to the team’s tools
- **Commands** — shortcuts you type with `/`, such as `/status-report`

**Example:** a *Support plugin* might include a reply-writing Skill, a knowledge-base connector and a `/triage` command — installed in one step.

### Demo — the Customize section in Claude Desktop

The instructor opens **Claude Desktop** and shows:

1. The **Customize** section (label and location may vary by version).
2. Where **Skills**, **Connectors** and **Plugins** are listed and managed.
3. How to **browse** available plugins and read what each one includes.
4. That installing a plugin follows the same rule as connectors: **only install approved plugins**.

> **Awareness only:** Do not install plugins during this lab. Your IT team decides which plugins are approved for the organization.

---

## 9. Part G — Debrief (3 minutes)

Be ready to share short answers:

1. In one sentence each: what is a **Skill**, a **Connector** and a **Project**?
2. Why did Claude read the Excel Skill before building your tracker?
3. What did you notice on the connector **permissions** screen?
4. Name one connector that would save you time each week — and one risk you would need to manage.

---

## 10. Troubleshooting

| Problem | What to do |
|---|---|
| Claude describes the file instead of creating it | Check **Code execution and file creation** is on. Ask: *“Create this as a downloadable Word file.”* |
| The Excel formula does not update | Ask Claude to use a formula, not a fixed value: *“Completion % must be a formula.”* |
| You cannot see the Skills section in Settings | Your workspace may manage Skills centrally. The built-in Skills still work. |
| The Connectors Directory is empty or a connector is missing | Your administrator may not have enabled it. Note it and continue. |
| (Instructor) Claude cannot find the Drive document | Check the connector is **on** for the chat and the file is a Google Doc in the sandbox account. Use the exact title. |
| (Instructor) Google sign-in shows the wrong account | Sign out of other Google accounts in the browser, or use a private window. |

---

## 11. Completion checklist

- [ ] Created a **Word** document with the built-in Skill
- [ ] Created an **Excel** workbook with a working formula
- [ ] (Optional) Created a **PowerPoint** or **PDF**
- [ ] Explained what a `SKILL.md` file contains
- [ ] Browsed the **Connectors Directory** and noted three connectors
- [ ] Watched the sandbox **Google Drive** connector being added, used and disconnected
- [ ] Saw Claude **summarize a document directly from Drive** with a link to the source
- [ ] Completed the **Skills vs. Connectors vs. Projects** exercise
- [ ] Can describe what a **plugin** is and where the **Customize** section is
- [ ] Did **not** connect any personal or work account

---

## Key takeaways

- **Skills = know-how.** Claude loads them only when needed, so many can be available at once.
- **Connectors = access.** They let Claude work with live data in your tools, using **your** permissions.
- **Projects = context.** Knowledge and instructions for one area of ongoing work.
- **They combine:** a Connector supplies the content, a Skill shapes the output, a Project keeps the context.
- **Plugins bundle** Skills, Connectors and commands for a team.
- **Approved tools, least access, review actions, disconnect when done.**

---

## Appendix A — Sandbox documents for the instructor (synthetic)

> Create each as a **Google Doc** in the sandbox account’s **Claude Lab Sandbox** folder. All content is fictional.

### Document 1 — `Onboarding Guide — New Support Engineer`

```text
SYNTHETIC — FOR TRAINING USE ONLY

ONBOARDING GUIDE — NEW SUPPORT ENGINEER

Welcome to the Support team. This guide covers your first two weeks.

Week 1 — Learn the basics
- Day 1: Laptop setup, account access and security training.
- Day 2: Product overview of CarePoint Scheduling and CarePoint
  Billing (fictional products).
- Day 3: Shadow a senior engineer on live tickets.
- Day 4: Learn the ticketing system and priority levels (P1-P4).
- Day 5: Handle your first P4 (low priority) tickets with a buddy.

Week 2 — Build confidence
- Handle P3 and P4 tickets independently.
- Join the daily stand-up at 09:30 IST.
- Complete the "Handling Patient Data Safely" course by Day 10.
- Meet your manager on Day 10 for a check-in.

Key rules
- Never share patient information in chat tools or email.
- Escalate any P1 ticket immediately (see Support Escalation
  Policy).
- Use approved templates for all customer replies.

Your buddy: [Buddy name]
Your manager: [Manager name]
```

### Document 2 — `Support Escalation Policy`

```text
SYNTHETIC — FOR TRAINING USE ONLY

SUPPORT ESCALATION POLICY

1. Priority levels and response targets
- P1 Critical: system down or clinic cannot see patients.
  Respond within 15 minutes; escalate to Tier 2 immediately.
- P2 High: major feature not working, no workaround.
  Respond within 1 hour; escalate to Tier 2 within 4 hours if
  unresolved.
- P3 Medium: feature impaired, workaround available.
  Respond within 1 business day.
- P4 Low: questions and minor issues. Respond within 2 business
  days.

2. How to escalate
- Assign the ticket to the Tier 2 queue.
- Add a handover summary: issue, who is affected, steps taken,
  current status, open questions.
- For P1 tickets, also call the on-call Tier 2 engineer.

3. Communication
- Update the customer at least every 2 hours for P1 tickets and
  every business day for P2 tickets.
- Never promise a fix date until Tier 2 confirms it.

4. Review
- The Support Manager reviews all P1 escalations weekly.
```

### Document 3 — `CarePoint Scheduling v4.2 Release Notes`

Use the release notes text from **Lab 2, Appendix A**.

---

## Appendix B — Answer key: decision guide exercise

| # | Situation | Best choice | Why |
|---|---|---|---|
| 1 | Standard status-report format in any chat | **Skill** | A repeatable method and format, usable in every chat |
| 2 | Summarize a spec in Google Drive | **Connector** (Google Drive) | Needs live access to a document in another app |
| 3 | Support team’s ongoing work with KB articles and tone rules | **Project** | Ongoing context: reference files plus instructions |
| 4 | Excel tracker with formulas | **Skill** (built-in Excel Skill) | Know-how for building proper Excel files |
| 5 | Summarize the #release Slack channel | **Connector** (Slack) | Needs live data from Slack |
| 6 | Implementation weekly reports from a Drive tracker in the standard format | **Project + Skill + Connector** | Project for team context, Skill for the format, Connector for the live tracker |
| 7 | Review GitHub issues | **Connector** (GitHub) | Needs live repository data. *(Developers working in the code itself would use Claude Code.)* |
| 8 | Company brand guidelines in every document | **Skill** (organization-wide) | One method applied consistently by everyone, in any chat |

---

*Feature names, menu locations and available connectors change regularly and depend on your plan and workspace settings. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
