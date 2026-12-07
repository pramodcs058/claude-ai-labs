# Lab 2 — Work with a Document: Summarize, Switch Models, Explore Memory and Chat Search

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 2 — Navigating the Claude Experience
**Level:** Beginner
**Duration:** 20 minutes (core) + 10 minutes (optional stretch)
**Format:** Individual, hands-on

---

## 1. Lab overview

In this lab you will upload a document to Claude, ask for a summary, check that the summary is accurate, and switch models to compare results. You will then explore two features that help Claude work across conversations: **memory** and **chat search**.

### Learning objectives

By the end of this lab you will be able to:

1. Attach a document to a chat and give Claude a clear instruction about it.
2. Ask follow-up questions and check that answers come from the document.
3. Switch models during a conversation and compare the results.
4. Find, review and manage Claude’s memory settings.
5. Use chat search to find and reference a past conversation.

### Prerequisites

| Item | Details |
|---|---|
| Lab 1 | Completed. You will search for your Lab 1 chat in Part F. |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Browser | A current version of Chrome, Edge, Firefox or Safari |
| Sample document | The synthetic release notes in **Appendix A** (or the file your trainer provides) |
| Worksheet | The comparison worksheet in Section 6 |

> **Data policy:** This lab uses a **synthetic document only**. Do not upload real patient data (PHI), customer documents, contracts, credentials or any confidential company file.

---

## 2. Part A — Prepare the sample document (3 minutes)

Your trainer may give you the file **CarePoint-Scheduling-v4.2-Release-Notes**. If so, download it and go to Part B.

Otherwise, create it yourself:

1. Open **Appendix A** at the end of this guide.
2. Copy the full text of the release notes, from the title to the last line.
3. Paste it into a new document in **Microsoft Word** (or Google Docs, or a plain text editor).
4. Save the file as **CarePoint-Scheduling-v4.2-Release-Notes**, in one of these formats:
   - `.docx` (Word)
   - `.pdf` (in Word: **File › Save As › PDF**)
   - `.txt` (plain text)
5. Note where you saved the file, for example your **Downloads** or **Desktop** folder.

**Checkpoint:** You have a saved file containing the synthetic release notes.

> **Why a file and not a paste?** Attaching files is how you will usually work with documents in your job. Claude reads PDFs, Word, Excel, CSV, PowerPoint, text files and images.

---

## 3. Part B — Upload the document and ask for a summary (4 minutes)

1. Open **https://claude.ai** and confirm you are signed in to the **company workspace**.
2. Click **New chat**.
3. Open the **model selector** and choose **Sonnet** (latest version shown).
4. Attach the document using one of these methods:
   - Click the **+** (or paperclip) button next to the message box, choose **Upload a file**, and select your file; **or**
   - Drag the file from your folder and drop it onto the message box.
5. Wait until the file appears as a **thumbnail or chip** above the message box. This means the upload is complete.
6. Type the following prompt into the message box:

   ```text
   You are a product communications specialist. Summarize the
   attached release notes for our company's executive team.

   Requirements:
   - Exactly five bullet points.
   - Focus on business impact, not technical detail.
   - Include the release date and any known issues.
   - Under 120 words in total.
   ```

7. Press **Enter** to send.
8. Read the summary and record your observations for **Sonnet** in the worksheet (Section 6).

**Checkpoint:** Claude returns a five-bullet executive summary that mentions the release date and known issues.

> **Tip:** Always tell Claude *what to do* with an attached file and *who the output is for*. “Summarize this” alone gives a generic result.

---

## 4. Part C — Check accuracy with follow-up questions (3 minutes)

A summary is only useful if it is accurate. Stay in the **same chat** and ask these three questions, one at a time.

1. **A fact that is in the document:**

   ```text
   What percentage reduction in no-shows did the pilot clinics see?
   Quote the exact sentence from the document.
   ```

   *Expected:* Claude quotes the sentence about the 18% reduction.

2. **A detail that needs careful reading:**

   ```text
   Which feature is disabled by default, and how is it enabled?
   ```

   *Expected:* Two-way SMS confirmation; a clinic administrator enables it under **Settings › Communications**.

3. **A fact that is *not* in the document:**

   ```text
   How much does the upgrade to version 4.2 cost per clinic?
   ```

   *Expected:* Claude says the document **does not contain pricing information**. It should not invent a price.

4. Compare each answer with the document in Appendix A. Record in the worksheet whether all three answers were accurate.

> **Why this matters:** Question 3 tests whether Claude sticks to the source. If any model ever invents an answer that is not in the document, that is a **hallucination**. You will learn more about this in Module 8.

---

## 5. Part D — Switch models and compare (5 minutes)

You can change the model **during a conversation**. Claude keeps the chat history and the attached document.

### Step D1 — Switch to Haiku in the same chat

1. In the same chat, open the **model selector** and choose **Haiku**.
2. Send this prompt:

   ```text
   Summarize the attached release notes again using the same five
   requirements as my first request.
   ```

3. Note the speed and record your observations for **Haiku** in the worksheet.

### Step D2 — Switch to Opus in the same chat

1. Open the **model selector** and choose **Opus**.
2. Send the same prompt as in Step D1.
3. Note the speed and record your observations for **Opus** in the worksheet.

### Step D3 — Compare

For each of the three summaries, check:

- Exactly **five** bullets?
- **Under 120 words?** (Ask Claude: *“Count the words in each of the three summaries you wrote.”*)
- **Release date** included (15 January 2027)?
- **Known issues** included (calendar sync delay; PDF export of large reports)?
- Focused on **business impact** rather than technical detail?

> **Note:** Because the chat history is shared, later models can see earlier summaries. For a fully independent comparison, start a **new chat** for each model and attach the file again, as you did in Lab 1. If a tier is not listed in your model selector, use the tiers you have and note the missing one.

---

## 6. Comparison worksheet

| Criterion | Sonnet | Haiku | Opus |
|---|---|---|---|
| Time to complete (fast / medium / slow) | | | |
| Exactly five bullets? (Yes / No) | | | |
| Under 120 words? (Yes / No, word count) | | | |
| Release date included? (Yes / No) | | | |
| Both known issues included? (Yes / No) | | | |
| Business focus (1–5) | | | |
| Accuracy against the document (1–5) | | | |
| **Overall preference (rank 1–3)** | | | |

**Follow-up questions (Part C, Sonnet):**

| Question | Accurate? (Yes / No) | Notes |
|---|---|---|
| 1. No-show reduction percentage | | |
| 2. Feature disabled by default | | |
| 3. Upgrade price (not in document) | | |

**Scoring guide:** 1 = poor, 3 = acceptable, 5 = excellent.

---

## 7. Part E — Explore memory (3 minutes)

**Memory** lets Claude remember useful context across chats, such as your role, your preferences and ongoing work, so you do not have to repeat yourself.

> **Important:** Memory and chat search may be **turned off by your workspace administrator**. If you cannot find these settings, or they are disabled, read through the steps and discuss with your trainer why an organization might choose that.

### Step E1 — Find the memory settings

1. Click your **name or initials** (bottom-left of the sidebar).
2. Click **Settings**.
3. Look for the memory controls. They are usually in the **Capabilities** section (the exact label may vary). You may see options such as:
   - **Search and reference past chats**
   - **Generate memory from chat history**
4. Note whether each option is **on** or **off**. Do not change workspace-level settings unless your trainer tells you to.

### Step E2 — Review what Claude remembers

1. If memory is on, look for an option to **view and edit memory**.
2. Open it and read what Claude has stored about you (it may be empty if you are new).
3. Check that nothing sensitive is stored. If anything is incorrect or unwanted, you can edit or remove it.

### Step E3 — Give Claude a work preference

1. Click **New chat**.
2. Send this message:

   ```text
   Please remember this for future chats: I work on the
   Implementation team, and I prefer summaries as short bullet
   lists with an action-items section at the end.
   ```

3. Read Claude’s reply. It should confirm what it will remember.
4. Return to **view and edit memory** and check whether the preference appears.

> **Note:** Memory may not update instantly. Some memory is built from your chat history over time, so a new entry might take a while to appear.

### Memory: good practice

| Do | Don’t |
|---|---|
| Store your role, team and formatting preferences | Store passwords, API keys or access details |
| Review your memory regularly and remove outdated items | Store patient, customer or confidential project information |
| Turn memory off for a chat topic that should not carry over | Assume Claude remembers everything — always give key context |

---

## 8. Part F — Use chat search (2 minutes)

Chat search helps you find past work in two ways: **you** can search your chat list, and **Claude** can look up past conversations for you.

### Step F1 — Search your chat list

1. In the sidebar, click **Chats** (or the search icon).
2. Type **EHR** in the search box.
3. Find and open your **Lab 1** conversation.

**Checkpoint:** You can open your Lab 1 chat from search results.

### Step F2 — Ask Claude to reference a past chat

This step works only if **Search and reference past chats** is turned on.

1. Click **New chat**.
2. Send this prompt:

   ```text
   Find my earlier conversation about explaining Electronic Health
   Records to a new hire. Summarize what that explanation covered
   in three bullet points.
   ```

3. Check that Claude found the right conversation and that its summary matches what you see in your Lab 1 chat.

> **Tip:** Chat search is useful for questions like *“What did we decide about the release notes last week?”* Give Claude a distinctive keyword or topic to make the search more reliable.

---

## 9. Part G — Optional stretch (10 minutes)

Try one or more of these challenges:

1. **Audience switch:** In your Part B chat, ask:
   *“Rewrite the summary for clinic front-desk staff. Use plain language and explain what changes for them on day one.”*
   Compare it with the executive summary. What changed?

2. **Structured extraction:** Ask:
   *“Create a table of every new feature with columns: Feature, Who benefits, Enabled by default (Yes/No).”*
   Check every row against the document.

3. **Action items:** Ask:
   *“List the actions a clinic administrator should take before 15 January 2027.”*
   Check that every action is supported by the document.

4. **Fresh-chat comparison:** Start a new chat on **Opus**, attach the document again, and repeat the Part B prompt. Is the result different from the Opus summary in your shared chat?

---

## 10. Debrief (group discussion)

Be ready to share short answers to these questions:

1. Did any model miss a requirement (five bullets, word limit, release date, known issues)?
2. How did Claude answer the pricing question? Why is that behaviour important?
3. Which model would you use to summarize a long document for an executive? Why?
4. What would you want Claude to remember about your role — and what should it **never** remember?
5. How could chat search save you time in your daily work?

### Expected results (for reference)

A strong executive summary should include points similar to these:

- **Version 4.2 releases on 15 January 2027.**
- **Automated appointment reminders reduced no-shows by 18%** in pilot clinics.
- **New waitlist management** fills cancelled slots, improving schedule utilization.
- **Two-way SMS confirmation** is available but **disabled by default**; administrators enable it.
- **Known issues:** calendar sync delay of up to 10 minutes; PDF export of reports over 500 pages may time out (fix planned for version 4.2.1).

---

## 11. Troubleshooting

| Problem | What to do |
|---|---|
| The upload button is missing or greyed out | Start a **new chat**. Check with your trainer that file uploads are enabled for your workspace. |
| “File type not supported” | Save the file as `.docx`, `.pdf` or `.txt` and try again. |
| The file uploads but Claude says it cannot see it | Wait for the upload to finish before sending. Remove the file and attach it again. |
| The summary ignores your requirements | Reply: *“Please follow all four requirements in my first message.”* |
| You cannot find memory settings | Your administrator may have disabled memory. Note this and continue with Part F. |
| Claude cannot find your Lab 1 chat | Check that **Search and reference past chats** is on. Use the sidebar search instead (Step F1). |
| “Usage limit reached” message | Switch to another model tier, or wait for the limit to reset. Tell the trainer. |

---

## 12. Completion checklist

Tick each item before moving to Module 3:

- [ ] Uploaded the synthetic release notes to a new chat
- [ ] Received a five-bullet executive summary on **Sonnet**
- [ ] Asked three follow-up questions and checked them against the document
- [ ] Confirmed Claude did **not** invent the upgrade price
- [ ] Switched to **Haiku** and **Opus** and compared the summaries
- [ ] Completed the comparison worksheet
- [ ] Found the memory settings and reviewed what Claude remembers
- [ ] Gave Claude a work preference to remember
- [ ] Found the Lab 1 chat using sidebar search
- [ ] (If enabled) Asked Claude to reference the Lab 1 chat
- [ ] Used **synthetic data only** throughout the lab

---

## Key takeaways

- **Attach the source and state the audience.** Clear instructions produce focused, useful summaries.
- **Verify against the source.** Ask Claude to quote the document, and check facts yourself.
- **A good answer can be “not in the document.”** Be suspicious of answers that cannot be traced to the source.
- **You can switch models mid-chat**, and the conversation and files carry over.
- **Memory and chat search save time**, but you control them. Never store sensitive information in memory.

---

## Appendix A — Sample document (synthetic)

> Copy everything between the two lines below into a new document and save it as **CarePoint-Scheduling-v4.2-Release-Notes**. This document is fictional. All product names, clinics and figures are invented for training purposes.

---

**CarePoint Scheduling — Release Notes, Version 4.2**
**Release date:** 15 January 2027
**Audience:** Clinic administrators and practice managers
**Document status:** Synthetic — for training use only

**1. Overview**

Version 4.2 of CarePoint Scheduling focuses on reducing missed appointments and making better use of clinic schedules. This release introduces automated appointment reminders, a new waitlist management feature, and optional two-way SMS confirmation. It also improves performance on the daily schedule view.

**2. New features**

**2.1 Automated appointment reminders.** Patients now receive reminder messages by email or SMS at intervals the clinic chooses (for example, 72 hours and 24 hours before the appointment). In a three-month pilot with 12 clinics, automated reminders reduced no-shows by 18% compared with the previous quarter. Reminders are enabled by default for all clinics after the upgrade.

**2.2 Waitlist management.** Front-desk staff can add patients to a waitlist for a provider or time range. When an appointment is cancelled, the system suggests waitlisted patients who match the open slot, and staff can offer the slot with one click. Pilot clinics filled 64% of same-day cancellations from the waitlist.

**2.3 Two-way SMS confirmation.** Patients can reply “C” to confirm or “R” to request a reschedule. Replies update the appointment status automatically. This feature is disabled by default. A clinic administrator can enable it under Settings › Communications.

**3. Improvements**

- The daily schedule view now loads up to 40% faster for clinics with more than 20 providers.
- Appointment types can now be colour-coded by department.
- Audit logs now record who changed an appointment and when.

**4. Known issues**

- Calendar sync with external calendars may be delayed by up to 10 minutes after an appointment is changed.
- Exporting a schedule report of more than 500 pages to PDF may time out. A fix is planned for version 4.2.1. Until then, export large reports to Excel instead.

**5. Actions for clinic administrators**

1. Review the default reminder intervals before 15 January 2027 and adjust them if needed.
2. Decide whether to enable two-way SMS confirmation.
3. Train front-desk staff on waitlist management using the in-app guide.
4. Share these release notes with practice managers.

**6. Support**

For questions about this release, contact the CarePoint support team through the in-app Help menu.

---

*Model names, feature labels and settings locations change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
