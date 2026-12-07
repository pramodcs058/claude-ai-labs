# Lab 3 — Prompt Engineering: RCTF, Prompt Library, and Prompting Techniques

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 3 — Foundations of Prompting
**Level:** Beginner to Intermediate
**Duration:** 30 minutes
**Format:** Individual, hands-on

---

## 1. Lab overview

In this lab you will turn weak prompts into strong ones and see the difference in Claude’s output. You will:

1. Rewrite three weak prompts using the **RCTF framework** (Role, Context, Task, Format) and compare before-and-after outputs.
2. Save your best prompts to a personal **prompt library**.
3. Practise four core prompting techniques: **zero-shot, one-shot, few-shot and chain-of-thought**.

### Learning objectives

By the end of this lab you will be able to:

1. Identify what makes a prompt weak.
2. Rewrite a prompt using Role, Context, Task and Format.
3. Compare outputs objectively with a simple scorecard.
4. Record reusable prompts in a structured prompt library.
5. Choose between zero-shot, one-shot and few-shot prompting for a task.
6. Use chain-of-thought prompting to get transparent, checkable reasoning.

### Prerequisites

| Item | Details |
|---|---|
| Labs 1 and 2 | Completed |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Model | **Sonnet** (latest version) for every exercise, unless stated otherwise |
| Materials | Synthetic inputs in **Appendix A**; prompt library template in **Appendix B** |

> **Data policy:** This lab uses **synthetic data only**. Do not enter real patient data (PHI), customer information, credentials or confidential company documents.

### Lab timing

| Part | Activity | Time |
|---|---|---|
| A | Set up your prompt library | 2 min |
| B | Rewrite three weak prompts with RCTF | 12 min |
| C | Save your favourite prompts to the library | 3 min |
| D | Zero-shot, one-shot and few-shot prompting | 7 min |
| E | Chain-of-thought prompting | 4 min |
| F | Debrief | 2 min |
| | **Total** | **30 min** |

### Ground rules for fair comparisons

- Use **Sonnet** for every run so the only thing that changes is the prompt.
- Start a **New chat** for every run, so earlier messages do not influence the result.
- Use the **same synthetic input** for the “before” and “after” versions of each prompt.

---

## 2. RCTF refresher (read before you start)

| Element | Question it answers | Example phrase |
|---|---|---|
| **R — Role** | Who should Claude act as? | “You are a senior QA engineer at a healthcare software company.” |
| **C — Context** | What background does Claude need? | “The ticket thread below is being handed over to a Tier 2 engineer.” |
| **T — Task** | What exactly should Claude produce? | “Summarize the issue, steps taken, current status and open questions.” |
| **F — Format** | What shape should the output take? | “Use four headings with bullets. Under 150 words.” |

**Tip:** Put long inputs (documents, threads, requirements) **inside clear tags** such as `<thread>…</thread>`. This separates your instructions from the material Claude should work on.

---

## 3. Part A — Set up your prompt library (2 minutes)

1. Open a new document in **Microsoft Word**, **Google Docs** or **OneNote**.
2. Name it **My-Prompt-Library**.
3. Copy the template from **Appendix B** into the document.
4. Keep the document open. You will add entries in Part C.

**Checkpoint:** You have an empty prompt library document ready to fill in.

> **Later in the course:** In Module 4 you can move your library into a Claude **Project**, so your saved prompts and instructions are available in every chat.

---

## 4. Part B — Rewrite three weak prompts with RCTF (12 minutes)

For each of the three exercises, follow the same five steps:

1. **Run the weak prompt** in a new chat and save the output.
2. **Write your own RCTF version** in your notes before looking at the sample.
3. **Run your RCTF version** in a new chat.
4. **Compare** the two outputs and fill in the scorecard (Section 5).
5. **Optional:** run the sample RCTF prompt and compare it with yours.

---

### Exercise B1 — “Summarize this” (4 minutes)

**Scenario:** A support ticket thread needs to be handed over from Tier 1 support to a Tier 2 engineer. Use **Input A1** from Appendix A.

**Step 1 — Run the weak prompt**

1. Click **New chat** and confirm **Sonnet** is selected.
2. Paste this prompt, followed by the full text of Input A1:

   ```text
   Summarize this.

   [paste Input A1 here]
   ```

3. Send it and copy the output into your notes under **B1 — Before**.

**Step 2 — Write your RCTF version**

In your notes, write a Role, Context, Task and Format for this situation. Ask yourself:

- Who would normally write this handover?
- Who is reading it, and what do they need to act on?
- What length and structure would make it quick to read?

**Step 3 — Run your RCTF version**

Click **New chat**, paste your prompt with Input A1, and send it. Save the output as **B1 — After**.

**Sample RCTF prompt (for comparison)**

```text
ROLE: You are a Tier 1 support team lead at a healthcare software
company.

CONTEXT: The ticket thread below is being handed over to a Tier 2
engineer who has not seen it. The engineer needs to understand the
problem quickly and decide the next technical step.

TASK: Summarize the thread. Cover: (1) the issue and who is affected,
(2) troubleshooting already done, (3) current status, and
(4) open questions for the engineer.

FORMAT: Use four short headings matching the points above, with
bullet points under each. Keep it under 150 words. End with one line
starting "Recommended next step:".

<thread>
[paste Input A1 here]
</thread>
```

---

### Exercise B2 — “Write an email” (4 minutes)

**Scenario:** A billing module update for a client clinic is delayed. Use **Input A2** from Appendix A.

**Step 1 — Run the weak prompt**

1. Click **New chat**.
2. Paste this prompt and send it:

   ```text
   Write an email about the delay.
   ```

3. Save the output as **B2 — Before**. Notice what Claude had to guess.

**Step 2 — Write your RCTF version**

Use the facts in Input A2. Ask yourself:

- Who is sending the email, and who is receiving it?
- How does the reader feel, and what tone is right?
- What must the email include, and what must it avoid?

**Step 3 — Run your RCTF version**

Click **New chat**, paste your prompt, and send it. Save the output as **B2 — After**.

**Sample RCTF prompt (for comparison)**

```text
ROLE: You are an implementation manager at a healthcare software
company, writing to a client.

CONTEXT: The details below describe a two-week delay to a billing
module update. The client's clinic administrator is frustrated
because this is the second delay. We want to keep their trust.

TASK: Write an email to the clinic administrator that apologizes
sincerely, explains the reason for the delay in plain language,
gives the new date, explains what we are doing to prevent further
delays, and offers a 30-minute call next week.

FORMAT: A subject line, then three or four short paragraphs. Warm,
professional and direct. Under 180 words. No technical jargon. Do
not blame any third party. Sign off as "[Your name], Implementation
Manager".

<details>
[paste Input A2 here]
</details>
```

---

### Exercise B3 — “Make test cases” (4 minutes)

**Scenario:** QA needs test cases for a new waitlist feature. Use **Input A3** from Appendix A.

**Step 1 — Run the weak prompt**

1. Click **New chat**.
2. Paste this prompt, followed by Input A3, and send it:

   ```text
   Make test cases.

   [paste Input A3 here]
   ```

3. Save the output as **B3 — Before**.

**Step 2 — Write your RCTF version**

Ask yourself:

- What kinds of tests are needed (positive, negative, boundary)?
- What columns would let a tester run each case without asking questions?
- How many test cases are reasonable for this story?

**Step 3 — Run your RCTF version**

Click **New chat**, paste your prompt with Input A3, and send it. Save the output as **B3 — After**.

**Sample RCTF prompt (for comparison)**

```text
ROLE: You are a senior QA engineer at a healthcare software company.

CONTEXT: The user story and acceptance criteria below describe a new
waitlist feature in our scheduling product. Testers will run these
cases manually in a test environment with synthetic patients.

TASK: Write 10 to 12 test cases that cover every acceptance
criterion. Include positive, negative and boundary cases. Flag any
acceptance criterion that is ambiguous.

FORMAT: A table with the columns: ID, Title, Type (Positive /
Negative / Boundary), Preconditions, Steps, Expected result.
Number the IDs WL-01, WL-02, and so on. After the table, add a
short list headed "Ambiguities to clarify".

<user_story>
[paste Input A3 here]
</user_story>
```

---

## 5. Before-and-after scorecard

Score each output from **1 (poor)** to **5 (excellent)**.

| Criterion | B1 Before | B1 After | B2 Before | B2 After | B3 Before | B3 After |
|---|---|---|---|---|---|---|
| Relevance to the real need | | | | | | |
| Completeness | | | | | | |
| Format and structure | | | | | | |
| Tone fits the audience | | | | | | |
| Usable without edits | | | | | | |
| **Total (out of 25)** | | | | | | |

**Reflection questions** (one line each in your notes):

1. Which RCTF element made the biggest difference in each exercise?
2. What did Claude have to **guess** in the weak prompts?
3. How did your RCTF prompt compare with the sample? What would you take from each?

---

## 6. Part C — Save your favourites to the prompt library (3 minutes)

1. Choose your **two best prompts** from Part B (your own version, the sample, or a mix).
2. For each prompt, add an entry to **My-Prompt-Library** using the template in Appendix B.
3. Replace the pasted input with a **placeholder** such as `[paste ticket thread here]`, so the prompt can be reused.
4. Add a short **sample output** (a few lines are enough).
5. In **Notes**, record anything you learned, e.g., *“Adding the reader’s role made the summary far more useful.”*

**Checkpoint:** Your prompt library contains two complete, reusable entries.

> **Good practice:** Never store real customer data, patient data or credentials in a prompt library. Use placeholders instead.

---

## 7. Part D — Zero-shot, one-shot and few-shot prompting (7 minutes)

**The task:** Classify incoming support tickets by **category** and **priority**. You will run the **same three test tickets** with three prompting techniques and compare consistency.

| Technique | What you give Claude | Best used when |
|---|---|---|
| **Zero-shot** | Instructions only, no examples | The task is simple and the format does not matter much |
| **One-shot** | Instructions plus **one** example | You need a specific output format |
| **Few-shot** | Instructions plus **two to five varied** examples | You need consistent format **and** consistent judgment on edge cases |

### Step D1 — Zero-shot (2 minutes)

1. Click **New chat** (Sonnet).
2. Paste and send:

   ```text
   Classify each support ticket below by category and priority.

   Categories: Login & Access, Billing, Scheduling, Performance,
   Data & Reports.
   Priorities: P1 Critical, P2 High, P3 Medium, P4 Low.

   <tickets>
   T1: Since this morning none of our front-desk staff can log in.
   The system says "account locked" for all six users. Patients are
   waiting at reception.

   T2: The monthly claims export to Excel shows an error when we
   click Export. The report is due to our finance team in three days.

   T3: Could you change the colour of cancelled appointments in the
   calendar? They are hard to see.
   </tickets>
   ```

3. Save the output as **D1 — Zero-shot**. Note the format Claude chose.

### Step D2 — One-shot (2 minutes)

1. Click **New chat**.
2. Paste and send:

   ```text
   Classify each support ticket by category and priority.

   Categories: Login & Access, Billing, Scheduling, Performance,
   Data & Reports.
   Priorities: P1 Critical, P2 High, P3 Medium, P4 Low.

   Use exactly this format, one line per ticket:
   Ticket | Category | Priority | One-line reason

   <example>
   Ticket: Reminder emails went out with the wrong appointment time
   to about 40 patients yesterday.
   Output: E1 | Scheduling | P2 High | Patients received incorrect
   times, so visits may be missed.
   </example>

   <tickets>
   T1: Since this morning none of our front-desk staff can log in.
   The system says "account locked" for all six users. Patients are
   waiting at reception.

   T2: The monthly claims export to Excel shows an error when we
   click Export. The report is due to our finance team in three days.

   T3: Could you change the colour of cancelled appointments in the
   calendar? They are hard to see.
   </tickets>
   ```

3. Save the output as **D2 — One-shot**.

### Step D3 — Few-shot (3 minutes)

1. Click **New chat**.
2. Paste and send:

   ```text
   Classify each support ticket by category and priority.

   Categories: Login & Access, Billing, Scheduling, Performance,
   Data & Reports.
   Priorities: P1 Critical, P2 High, P3 Medium, P4 Low.

   Use exactly this format, one line per ticket:
   Ticket | Category | Priority | One-line reason

   <examples>
   <example>
   Ticket: Reminder emails went out with the wrong appointment time
   to about 40 patients yesterday.
   Output: E1 | Scheduling | P2 High | Patients received incorrect
   times, so visits may be missed.
   </example>

   <example>
   Ticket: The lab results page takes about 30 seconds to load during
   morning clinic, but results do load eventually.
   Output: E2 | Performance | P3 Medium | Slow but working; staff
   can continue with a delay.
   </example>

   <example>
   Ticket: Yesterday's claims batch is stuck in "Pending" and the
   payer deadline is Friday.
   Output: E3 | Billing | P2 High | Claims-related issue with
   revenue impact and a firm deadline.
   </example>
   </examples>

   <tickets>
   T1: Since this morning none of our front-desk staff can log in.
   The system says "account locked" for all six users. Patients are
   waiting at reception.

   T2: The monthly claims export to Excel shows an error when we
   click Export. The report is due to our finance team in three days.

   T3: Could you change the colour of cancelled appointments in the
   calendar? They are hard to see.
   </tickets>
   ```

3. Save the output as **D3 — Few-shot**.

### Step D4 — Compare the three techniques

| Question | Zero-shot | One-shot | Few-shot |
|---|---|---|---|
| Was the output format consistent and easy to paste into a tracker? | | | |
| Was T2 categorized as Billing or Data & Reports? | | | |
| Were the priorities reasonable? | | | |
| Would you trust it for 100 tickets a day? (Yes / No) | | | |

> **What to look for:** Zero-shot usually gets the judgment broadly right but picks its own format. One-shot fixes the format. Few-shot also teaches **your team’s judgment** — for example, example E3 shows that claims-related issues belong under **Billing**, which helps Claude classify T2 the way your team would.

---

## 8. Part E — Chain-of-thought prompting (4 minutes)

**Chain-of-thought (CoT)** prompting asks Claude to work through a problem step by step before giving the final answer. This makes the reasoning **visible and checkable**, and helps with multi-step calculations and decisions.

**The problem:** A clinic capacity calculation (synthetic).

### Step E1 — Direct answer (1 minute)

1. Click **New chat** (Sonnet).
2. Paste and send:

   ```text
   A clinic has 3 providers. Each works 8 hours a day with a 1-hour
   lunch break. Appointments are 20 minutes long. For each provider,
   10% of daily slots (rounded down) are reserved for same-day urgent
   visits. The historical no-show rate for pre-booked appointments
   is 12%.

   How many appointments can the clinic pre-book per day, and how
   many patients are expected to attend those pre-booked
   appointments (rounded to the nearest whole number)?

   Give only the two final numbers. Do not show your working.
   ```

3. Save the output as **E1 — Direct**.

### Step E2 — Chain-of-thought (2 minutes)

1. Click **New chat**.
2. Paste and send:

   ```text
   A clinic has 3 providers. Each works 8 hours a day with a 1-hour
   lunch break. Appointments are 20 minutes long. For each provider,
   10% of daily slots (rounded down) are reserved for same-day urgent
   visits. The historical no-show rate for pre-booked appointments
   is 12%.

   How many appointments can the clinic pre-book per day, and how
   many patients are expected to attend those pre-booked
   appointments (rounded to the nearest whole number)?

   Think through the problem step by step. Put your reasoning inside
   <thinking> tags, showing each calculation. Then give the two final
   numbers inside <answer> tags. Finally, list any assumptions you
   made.
   ```

3. Save the output as **E2 — Chain-of-thought**.

### Step E3 — Check and compare (1 minute)

1. Check both answers against the **answer key in Appendix C**.
2. Answer in your notes:
   - Were both answers correct?
   - Which answer could you **verify** more easily, and why?
   - Did Claude state any assumptions? Were they reasonable?

> **Key point:** Modern models often reason well even when asked for a direct answer, so both versions may be correct. The main benefit of chain-of-thought is that **you can check every step** — essential for anything you will share or act on.
>
> **Note:** Your Claude workspace may also offer an **extended thinking** option, which gives Claude more time to reason before answering. Try it if your trainer enables it.

### Chain-of-thought patterns you can reuse

| Pattern | Example wording |
|---|---|
| Simple | “Think through this step by step before answering.” |
| Guided | “First list the facts, then calculate each part, then check your result.” |
| Structured | “Put your reasoning in `<thinking>` tags and your final answer in `<answer>` tags.” |
| Self-check | “After answering, double-check each calculation and correct any error.” |

---

## 9. Part F — Debrief (2 minutes)

Be ready to share short answers:

1. Which before-and-after pair showed the biggest improvement? Why?
2. When would zero-shot be **good enough**, and when do you need few-shot examples?
3. Where in your own work would chain-of-thought be useful?
4. Which prompt from today will you reuse first?

---

## 10. Troubleshooting

| Problem | What to do |
|---|---|
| The “before” and “after” outputs look similar | Check you started a **new chat** for each run. Make your Context and Format more specific. |
| Claude ignores the requested format | Repeat the format at the end of the prompt, or give a one-shot example. |
| The few-shot output copies the examples too closely | Use more varied examples, and say: “The examples show the format and judgment, not the content.” |
| Claude asks clarifying questions instead of answering | Answer them; this is useful. Then add the missing details to your saved prompt. |
| The chain-of-thought answer differs from the direct answer | Check each step against Appendix C. This is exactly why visible reasoning helps. |
| “Usage limit reached” message | Switch to Haiku for the remaining runs, note the change, and tell the trainer. |

---

## 11. Completion checklist

- [ ] Created **My-Prompt-Library** from the template
- [ ] Ran three weak prompts and saved the outputs
- [ ] Rewrote all three using **RCTF** and saved the outputs
- [ ] Completed the before-and-after scorecard
- [ ] Saved **two** reusable prompts, with placeholders, to the prompt library
- [ ] Ran the **zero-shot**, **one-shot** and **few-shot** classification prompts and compared them
- [ ] Ran the **direct** and **chain-of-thought** prompts and checked them against the answer key
- [ ] Used **synthetic data only** throughout the lab

---

## Key takeaways

- **Weak prompts force Claude to guess.** RCTF removes the guesswork.
- **Context and Format** usually make the biggest difference.
- **Save what works.** A prompt library turns one good prompt into a reusable team asset.
- **Examples teach format and judgment.** Use one-shot for format; use few-shot for consistency on edge cases.
- **Chain-of-thought makes reasoning checkable.** Use it for calculations, decisions and anything high-stakes.

---

## Appendix A — Synthetic inputs

> All inputs are fictional and contain no real patient or customer data.

### Input A1 — Support ticket thread (for Exercise B1)

```text
Ticket #48213 — Lab results page slow
Clinic: Riverbend Family Practice (fictional)

[Mon 08:42] Clinic (Office Manager): Our physicians say the lab
results page is very slow this morning. It takes 30-40 seconds to
open a patient's results. This is slowing down morning clinic.

[Mon 09:05] Support (Tier 1): Thanks for reporting. Can you confirm
if this affects all users and all browsers?

[Mon 09:20] Clinic: All five physicians, on Chrome and Edge. The
rest of the system seems normal.

[Mon 09:48] Support (Tier 1): We cleared the clinic's application
cache and asked users to sign out and in. Please let us know if
that helps.

[Mon 10:30] Clinic: No change. It is worst between 8 and 11 am.
After lunch it is a bit better, about 15 seconds.

[Mon 11:05] Support (Tier 1): Thank you. We checked our status page
and there are no known outages. We also noticed two other clinics
reported similar slowness this week. We are escalating to Tier 2.

[Mon 11:10] Clinic: Please keep us updated. Results do load
eventually, but it is frustrating for the doctors.
```

### Input A2 — Delay details (for Exercise B2)

```text
- Client: Lakeside Medical Group (fictional)
- Recipient: Clinic administrator, Ms. Priya Nair (fictional)
- Item: Billing module update (claims export improvements)
- Original go-live date: 12 January 2027
- New go-live date: 26 January 2027 (two-week delay)
- Reason: Final integration testing found an issue where some
  claims exported with incorrect totals. We will not release until
  it is fixed and retested.
- This is the second delay for this client (first was one week,
  in December).
- Prevention: Added an extra round of automated regression tests
  for claims exports; weekly status updates every Friday until
  go-live.
- Offer: 30-minute call next week to walk through the new plan.
```

### Input A3 — User story (for Exercise B3)

```text
User story: Waitlist management

As a front-desk user, I want to add a patient to a provider's
waitlist, so that I can offer them a cancelled appointment slot.

Acceptance criteria:
1. A front-desk user can add an existing patient to a waitlist for
   a specific provider.
2. Each provider's waitlist holds a maximum of 50 patients.
3. A patient cannot be added to the same provider's waitlist twice.
4. A patient must have a mobile number or an email address on file
   to be added.
5. The user can set a preferred time range (morning, afternoon or
   any time).
6. When a slot is cancelled, the system lists matching waitlisted
   patients in the order they were added.
7. A front-desk user can remove a patient from a waitlist.
```

---

## Appendix B — Prompt library template

Copy this template into **My-Prompt-Library** and create one entry per prompt.

```text
==================================================
PROMPT NAME:      [Short, descriptive name]
CATEGORY:         [Writing / Summarization / QA / Support / Analysis / Other]
PURPOSE:          [What problem this prompt solves, in one sentence]
RECOMMENDED MODEL:[Haiku / Sonnet / Opus]
INPUTS NEEDED:    [What the user must paste or attach]

PROMPT:
[Full prompt text with placeholders, e.g. [paste ticket thread here]]

SAMPLE OUTPUT (short):
[A few lines showing what a good result looks like]

NOTES / LESSONS:
[What made this prompt work; known limitations]

OWNER:            [Your name]
LAST REVIEWED:    [Date]
==================================================
```

**Example entry**

```text
==================================================
PROMPT NAME:      Ticket handover summary
CATEGORY:         Support
PURPOSE:          Summarize a ticket thread for a Tier 2 engineer
RECOMMENDED MODEL:Sonnet
INPUTS NEEDED:    Full ticket thread (synthetic or de-identified)

PROMPT:
ROLE: You are a Tier 1 support team lead at a healthcare software
company.
CONTEXT: The ticket thread below is being handed over to a Tier 2
engineer who has not seen it.
TASK: Summarize the issue and who is affected, troubleshooting
done, current status, and open questions.
FORMAT: Four headings with bullets, under 150 words, ending with
"Recommended next step:".
<thread>
[paste ticket thread here]
</thread>

SAMPLE OUTPUT (short):
Issue: Lab results page loads in 30–40 s for all 5 physicians...

NOTES / LESSONS:
Naming the reader (Tier 2 engineer) made the summary actionable.
Remove all patient identifiers before pasting a real thread.

OWNER:            [Your name]
LAST REVIEWED:    [Date]
==================================================
```

---

## Appendix C — Answer keys (for checking)

### Part D — Expected classifications

| Ticket | Category | Priority | Reason |
|---|---|---|---|
| T1 | Login & Access | P1 Critical | All front-desk users locked out; patients waiting; clinic operations stopped |
| T2 | Billing | P2 High | Claims-related export failure with a firm deadline in three days |
| T3 | Scheduling | P4 Low | Cosmetic enhancement request; no operational impact |

*Discussion point:* In zero-shot, T2 is often classified as **Data & Reports**. That is a reasonable answer — the few-shot example (E3) shows how to teach Claude your team’s preferred rule.

### Part E — Chain-of-thought calculation

| Step | Calculation | Result |
|---|---|---|
| 1. Working time per provider | 8 hours − 1 hour lunch | 7 hours = 420 minutes |
| 2. Slots per provider | 420 ÷ 20 | 21 slots |
| 3. Urgent slots reserved per provider | 10% of 21 = 2.1, rounded down | 2 slots |
| 4. Pre-bookable slots per provider | 21 − 2 | 19 slots |
| 5. Pre-bookable slots for the clinic | 19 × 3 providers | **57 appointments** |
| 6. Expected attendance | 57 × (1 − 0.12) = 57 × 0.88 = 50.16 | **50 patients** |

**Final answer:** the clinic can pre-book **57** appointments per day, and about **50** patients are expected to attend.

---

*Model names and features change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
