# Lab 1 — First Claude Session

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 1 — Getting Started with Claude
**Level:** Beginner
**Duration:** 15 minutes (core) + 10 minutes (optional stretch)
**Format:** Individual, hands-on

---

## 1. Lab overview

In this lab you will sign in to Claude, find your way around the main screen, and run the **same prompt on three model tiers: Haiku, Sonnet and Opus**. You will then compare the outputs on speed, quality, length and how closely each one followed your instructions.

### Learning objectives

By the end of this lab you will be able to:

1. Sign in to Claude.ai with your company-approved account.
2. Start a new chat and locate the model selector.
3. Switch between the Haiku, Sonnet and Opus model tiers.
4. Run one prompt on all three tiers and compare the results in a structured way.
5. Choose a sensible default model tier for different kinds of everyday tasks.

### Prerequisites

| Item | Details |
|---|---|
| Account | A company-approved Claude account (Team or Enterprise workspace provided by IT) |
| Browser | A current version of Chrome, Edge, Firefox or Safari |
| Prior knowledge | None |
| Materials | This lab guide and the comparison worksheet in Section 6 |

> **Data policy:** This lab uses **synthetic prompts only**. Do not enter real patient data (PHI), customer information, credentials or confidential company documents at any point.

---

## 2. Part A — Sign in to Claude (3 minutes)

1. Open your web browser and go to **https://claude.ai**.
2. Click **Continue with SSO** or **Continue with email**, as instructed by your trainer.
   - If your organization uses single sign-on (SSO), enter your **work email address** and complete sign-in through the company login page.
   - Do **not** sign in with a personal email account.
3. If prompted, complete multi-factor authentication.
4. Confirm you are in the **correct workspace**:
   - Click your **name or initials** (bottom-left of the sidebar).
   - Check that the organization or workspace name shown is your company workspace, not a personal account.
5. If this is your first sign-in, close any welcome or tour screens.

**Checkpoint:** You see the Claude home screen with a message box in the centre and the sidebar on the left.

> **Can’t sign in?** See Section 9, Troubleshooting, or raise your hand.

---

## 3. Part B — Get oriented (2 minutes)

Take a moment to locate the following elements. You will use them throughout the course.

| Element | Where to find it | What it does |
|---|---|---|
| **New chat** | Top of the sidebar | Starts a fresh conversation with no previous context |
| **Sidebar** | Left side of the screen | Recent chats, Projects and Artifacts |
| **Message box** | Centre / bottom of the screen | Where you type your prompt |
| **Model selector** | Next to or below the message box (shows the current model name) | Chooses which Claude model answers |
| **Settings** | Your name or initials, bottom-left | Profile, preferences, privacy and features |

**Checkpoint:** You can point to the **model selector** and see the name of the current model (for example, *Sonnet*).

---

## 4. Part C — Run the baseline prompt on Sonnet (3 minutes)

Sonnet is the recommended everyday model, so it is our baseline.

1. Click **New chat**.
2. Click the **model selector** and choose **Sonnet** (the latest version shown, e.g., *Sonnet 5.5*).
3. Copy the prompt below **exactly** and paste it into the message box:

   ```text
   You are an onboarding trainer at a healthcare software company.
   Explain what an Electronic Health Record (EHR) is to a new hire
   who has no healthcare background.

   Requirements:
   - Use exactly five bullet points.
   - Use plain language with no unexplained jargon.
   - Keep the whole answer under 120 words.
   - End with one sentence on why EHRs matter to our customers.
   ```

4. Press **Enter** (or click the **Send** arrow).
5. While Claude responds, note roughly **how long it takes** to start and finish.
6. When the answer is complete, record your observations for **Sonnet** in the worksheet (Section 6).

> **Tip:** The prompt sets clear, checkable requirements (five bullets, under 120 words, a closing sentence). This makes it easy to compare how well each model follows instructions.

---

## 5. Part D — Switch tiers and compare (5 minutes)

Run the **same prompt** on Haiku and Opus. Use a **new chat for each model** so every answer is independent and not influenced by an earlier reply.

### Step D1 — Haiku (fastest tier)

1. Click **New chat**.
2. Open the **model selector** and choose **Haiku**.
3. Paste the **same prompt** from Part C and press **Enter**.
4. Note the response speed and record your observations for **Haiku** in the worksheet.

### Step D2 — Opus (most capable tier)

1. Click **New chat**.
2. Open the **model selector** and choose **Opus**.
3. Paste the **same prompt** and press **Enter**.
4. Note the response speed and record your observations for **Opus** in the worksheet.

### Step D3 — Compare side by side

1. Open the three chats from the sidebar (they appear under **Recents**). Open them in separate browser tabs if that helps.
2. For each answer, check:
   - Did it use **exactly five** bullet points?
   - Is it **under 120 words**? (Paste it into a word counter, or ask Claude: *“How many words is your answer?”*)
   - Did it **end with the sentence** on why EHRs matter?
   - Is the language truly **plain** for a non-healthcare reader?
   - Is anything **inaccurate or misleading**?
3. Complete the worksheet and mark your preferred answer.

> **Note:** Model availability depends on your plan and workspace settings. If a tier is not listed in your model selector, complete the lab with the tiers you have and note which one was missing.

---

## 6. Comparison worksheet

Copy this table into your notes, or fill it in on paper.

| Criterion | Haiku | Sonnet | Opus |
|---|---|---|---|
| Time to complete (fast / medium / slow) | | | |
| Exactly five bullets? (Yes / No) | | | |
| Under 120 words? (Yes / No, word count) | | | |
| Closing sentence included? (Yes / No) | | | |
| Plain language (1–5) | | | |
| Accuracy (1–5) | | | |
| Depth / insight (1–5) | | | |
| Tone suits a new hire (1–5) | | | |
| **Overall preference (rank 1–3)** | | | |

**Scoring guide:** 1 = poor, 3 = acceptable, 5 = excellent.

---

## 7. Part E — Optional stretch: a reasoning task (10 minutes)

The baseline prompt is simple, so all three tiers may perform well. Differences between tiers usually show more clearly on tasks that need judgment and multi-step reasoning. Repeat Part D (new chat per model) with this prompt:

```text
You are a support team lead at a healthcare software company.
Below are three synthetic support tickets received this morning.

Ticket A: A clinic reports that the appointment reminder emails
are being sent with the wrong time zone. Around 40 patients were
affected yesterday.

Ticket B: A billing specialist cannot export the monthly claims
report to Excel. The export button shows an error. The report is
due to their finance team in three days.

Ticket C: A physician says the lab results page sometimes takes
30 seconds to load during morning clinic hours. Results do load
eventually.

Task:
1. Rank the tickets from highest to lowest priority.
2. Justify each ranking in one or two sentences, considering
   patient impact, business impact and urgency.
3. Suggest one immediate next step for each ticket.

Format: a table with columns Rank, Ticket, Justification,
Next step. Then one sentence on any assumption you made.
```

**Compare:**

- Do the three tiers agree on the ranking? If not, whose reasoning is most convincing?
- Which model states its **assumptions** most clearly?
- Which answer would you be most comfortable sending to your manager after review?

> All tickets above are fictional and contain no patient or customer data.

---

## 8. Debrief (group discussion)

Be ready to share short answers to these questions:

1. Which tier would you choose for each task below, and why?
   - A quick answer to a simple question
   - A client-facing email
   - A complex analysis or a high-stakes decision
2. Did any model **break an instruction** (bullet count, word limit, closing sentence)? What does that tell you about reviewing outputs?
3. Was the **fastest** answer good enough for the simple prompt? Was the most capable model **worth the wait** on the stretch task?
4. Did you spot anything **inaccurate**? How did you check?

### Expected observations (for reference)

These are typical patterns, not guaranteed results. Your outputs may differ.

| Tier | Typical behaviour in this lab |
|---|---|
| **Haiku** | Fastest response. Usually concise and accurate on simple prompts. May give shorter reasoning on the stretch task. |
| **Sonnet** | Fast, well balanced. Strong instruction-following and clear writing. A good everyday default. |
| **Opus** | Often slower. Tends to give more nuanced reasoning and clearer assumptions on complex tasks. Benefit is most visible on the stretch task. |

**Rule of thumb:** start with **Sonnet**; move to **Opus** for complex or high-stakes work; use **Haiku** for quick, simple or high-volume tasks.

---

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| SSO page does not load or rejects your login | Check you used your **work** email. Clear the browser cache or try a private window. Contact the trainer or IT helpdesk. |
| You signed in to a personal account by mistake | Sign out (name or initials › **Log out**) and sign in again with your work email via SSO. |
| A model tier is missing from the model selector | Your plan or workspace settings may not include it. Complete the lab with the available tiers and note the missing one. |
| “Usage limit reached” message | Wait for the limit to reset, or continue with a different model tier. Tell the trainer. |
| Response stops partway through | Click **Retry**, or type *“Please continue.”* |
| The model selector is greyed out | Start a **new chat**; some settings can only be changed before the first message. |

---

## 10. Completion checklist

Tick each item before moving to Module 2:

- [ ] Signed in to the **company-approved** Claude workspace
- [ ] Located New chat, sidebar, model selector and Settings
- [ ] Ran the baseline prompt on **Sonnet**
- [ ] Ran the same prompt on **Haiku** and **Opus**, each in a new chat
- [ ] Completed the comparison worksheet
- [ ] (Optional) Completed the reasoning stretch task
- [ ] Can explain which tier to use for quick, everyday and complex tasks
- [ ] Used **synthetic data only** throughout the lab

---

## Key takeaways

- **Same prompt, different tiers, different trade-offs:** speed, depth and cost vary by model.
- **Clear, checkable instructions** make it easy to judge output quality.
- **Always review outputs.** Even capable models can miss an instruction or state something inaccurate.
- **Use a new chat** when you want a clean, independent answer.

---

*Model names and versions change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. Always select the latest version shown in your model selector unless your trainer says otherwise.*
