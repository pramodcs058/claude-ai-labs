# Lab 5 — Everyday Productivity: Meeting Notes, Data Analysis and Presentations

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 5 — Everyday Productivity: Writing, Research and Analysis
**Level:** Beginner to Intermediate
**Duration:** 45 minutes (three parts of 12–18 minutes each)
**Format:** Individual, hands-on

---

## 1. Lab overview

This lab covers three tasks that fill much of a working week. You will:

| Part | Task | Output | Time |
|---|---|---|---|
| **A** | Transform a raw meeting transcript | (a) Executive summary, (b) action-item list, (c) stakeholder email | 12 min |
| **B** | Analyze a sales spreadsheet | Cleaned data, key insights and charts | 18 min |
| **C** | Build and refine a presentation | A slide deck of your findings, improved with follow-up prompts | 15 min |
| | | **Total** | **45 min** |

### Learning objectives

By the end of this lab you will be able to:

1. Turn an unstructured transcript into three outputs for different audiences.
2. Check AI-generated action items against the source.
3. Upload a spreadsheet, find and fix data-quality issues, and analyze the data.
4. Ask Claude to create charts and explain its calculations.
5. Turn analysis into a presentation and refine it with targeted prompts.

### Prerequisites

| Item | Details |
|---|---|
| Labs 1–4 | Completed. You will use RCTF prompts and your prompt library. |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Model | **Sonnet** (latest version) |
| Feature | **Code execution and file creation** turned on (Settings › Capabilities — label may vary). Needed for Parts B and C. |
| Files | **Sales-Data.xlsx** (provided by your trainer) and the transcript in **Appendix A** |
| Software | Microsoft Excel and PowerPoint (or compatible apps) to open downloaded files |

> **Data policy:** This lab uses **synthetic data only**. The transcript, people, clinics and sales figures are fictional. Do not upload real meeting recordings, customer data, financial data or patient information (PHI).

---

## PART A — Transform a meeting transcript (12 minutes)

### Scenario

You attended the **CarePoint Billing 4.2.1 Release Readiness** meeting. The raw transcript is long and messy. You need three outputs: a summary for leadership, an action-item list for the team, and an email to stakeholders who were not there.

### Step A1 — Start a chat and add the transcript (1 minute)

1. Open **https://claude.ai** and confirm you are in the **company workspace**.
2. Click **New chat** and select **Sonnet**.
3. Copy the full transcript from **Appendix A**. You will paste it in the next step.

> **Tip:** For a long transcript, you can also save it as a `.txt` or `.docx` file and attach it. Either way works.

### Step A2 — (a) Executive summary (3 minutes)

1. Paste this prompt, then the transcript between the tags, and send:

   ```text
   ROLE: You are a chief of staff at a healthcare software company.

   CONTEXT: Below is the raw transcript of a release readiness
   meeting. The leadership team did not attend and needs to
   understand the outcome in under one minute.

   TASK: Write an executive summary covering: the problem, the
   decisions made, the revised timeline, key risks, and any open
   question that needs leadership input.

   FORMAT: A one-line headline, then five bullet points, under 120
   words in total. Plain language, no technical jargon. Use only
   facts stated in the transcript.

   <transcript>
   [paste the transcript from Appendix A here]
   </transcript>
   ```

2. Read the summary. Check that it mentions:
   - The **26 January 2027** release date for Lakeside
   - The decision **not** to do a partial release
   - The **open question about a service credit**

### Step A3 — (b) Action-item list (4 minutes)

1. In the **same chat**, send:

   ```text
   Now extract every action item from the transcript.

   FORMAT: A table with columns: #, Action, Owner, Due date, Status.
   - Use the exact owner and due date stated in the transcript.
   - If the owner or due date is unclear, write "[Unclear]" and
     do not guess.
   - Status is "Open" for every item.
   After the table, list any decisions and open questions separately.
   ```

2. **Verify the list against the transcript.** This is the most important step in Part A.
   - Does every action have the **correct owner and date**?
   - Did Claude flag the **unclear item** (checking whether other clinics are affected) instead of guessing?
   - Did Claude miss any action or invent one?
3. Compare with the answer key in **Appendix B**.

> **Why verify?** A wrong owner or date in an action list causes real problems. Claude is fast, but you are accountable for the final list.

### Step A4 — (c) Stakeholder email (3 minutes)

1. In the **same chat**, send:

   ```text
   Write an email from Anita Mehta, Implementation Manager, to
   internal stakeholders (Sales, Customer Success and Finance) who
   did not attend the meeting.

   The email should: explain the delay in plain language, give the
   new dates, list what each team needs to know or do, and mention
   the open service-credit question.

   FORMAT: Subject line, then short paragraphs and one bulleted
   list. Professional and calm. Under 200 words. Do not include
   technical root-cause detail.
   ```

2. Review the email: Is the tone right? Are the dates correct? Does each team know what to do?

### Step A5 — Refine (1 minute)

Pick **one** refinement and send it:

- *“Make the email more concise — under 120 words.”*
- *“Add a short ‘What this means for our clients’ paragraph for Customer Success.”*
- *“Rewrite the executive summary as three sentences for a Slack update.”*

**Part A checkpoint:** You have an executive summary, a verified action-item table and a stakeholder email. Save the best prompt to **My-Prompt-Library**.

---

## PART B — Analyze the Sales-Data spreadsheet (18 minutes)

### Scenario

Sales leadership wants a quick review of **2026 sales performance**. You have a raw export, **Sales-Data.xlsx**, with one row per closed deal. Like most real exports, it contains a few data-quality problems.

**About the file:**

| Column | Description |
|---|---|
| Deal ID | Unique deal reference |
| Close Date | Date the deal closed (January–December 2026) |
| Region | North, South, East or West |
| Sales Rep | Fictional sales representative |
| Customer Segment | Solo Practice, Small Clinic, Multi-specialty Group or Hospital |
| Product | CarePoint EHR, CarePoint Billing, CarePoint Scheduling, Patient Portal, Telehealth Add-on |
| Licenses | Number of licenses sold |
| List Price per License (USD) | Annual list price |
| Discount % | Discount given on the deal |
| Revenue (USD) | Licenses × List Price × (1 − Discount %) |

### Step B1 — Upload the file and understand the data (3 minutes)

1. Click **New chat** and select **Sonnet**.
2. Attach **Sales-Data.xlsx** (click **+** › **Upload a file**, or drag and drop).
3. Send:

   ```text
   You are a sales operations analyst. I have attached our 2026
   sales export.

   Before any analysis:
   1. Describe the dataset: sheets, number of rows, columns, data
      types and date range.
   2. Check for data-quality issues: duplicate rows, inconsistent
      labels, missing values and anything unusual.
   3. List each issue with the number of rows affected.
   Do not change the data yet.
   ```

4. Compare Claude’s findings with **Appendix C, Table C1**. It should find:
   - **3 duplicate rows**
   - **5 inconsistent Region labels** (e.g., `west`, `WEST `, `East `)
   - **2 missing Customer Segment values**

> **Note:** Claude runs code to read and analyze the file. You may see it write and run analysis steps. If Claude says it cannot read the file, check that **Code execution and file creation** is turned on.

### Step B2 — Clean the data (3 minutes)

1. Send:

   ```text
   Clean the data:
   - Remove exact duplicate rows.
   - Standardize Region labels to North, South, East and West.
   - Label missing Customer Segment values as "Unknown".

   Then report: rows before and after cleaning, total revenue
   before and after, and the revenue difference caused by the
   duplicates.
   ```

2. Check the results against **Appendix C, Table C2**:
   - Rows: **341 → 338**
   - Total revenue after cleaning: **$8,066,335**
   - Duplicates had inflated revenue by **$93,855**

> **Why this matters:** Without cleaning, every total in your report would be overstated by almost $94,000.

### Step B3 — Analyze performance (4 minutes)

1. Send:

   ```text
   Using the cleaned data, analyze 2026 performance:
   1. Total revenue, number of deals and average deal size.
   2. Revenue by quarter, with quarter-on-quarter growth.
   3. Revenue and share by Region, Product and Customer Segment.
   4. Product revenue growth from H1 (Jan–Jun) to H2 (Jul–Dec).
   5. Revenue and average discount by Sales Rep.

   Present each as a clear table. Round currency to whole dollars
   and percentages to one decimal place.
   ```

2. Spot-check at least **three numbers** against **Appendix C, Table C3**, for example total revenue, Q4 revenue and West’s share.

### Step B4 — Generate charts (4 minutes)

1. Send:

   ```text
   Create these charts from the cleaned data:
   1. Column chart: revenue by quarter.
   2. Horizontal bar chart: revenue by region, sorted highest to
      lowest.
   3. Clustered bar chart: H1 vs H2 revenue by product.
   4. Bar chart: average discount % by sales rep, with the company
      average shown as a reference line.

   Use a clean, professional style with clear titles, axis labels
   and data labels. Use one consistent colour palette.
   ```

2. Review each chart:
   - Is the **title** clear and the **axis labelled**?
   - Do the values match your tables?
   - Is one chart clearly showing the **discounting outlier**?
3. If a chart needs fixing, ask for a specific change, e.g.:
   *“On chart 3, add data labels in $K and sort products by H2 revenue.”*

### Step B5 — Extract key insights (4 minutes)

1. Send:

   ```text
   Based on your analysis, give me:
   1. The five most important insights for sales leadership. Each
      insight must include a specific number from the data.
   2. Three recommendations, each linked to an insight.
   3. Any limitations of this analysis.

   Keep each insight to one or two sentences.
   ```

2. Compare with the expected insights in **Appendix C, Table C4**.
3. **Verify one insight yourself.** Ask:

   ```text
   Show exactly how you calculated the average discount for
   D. Kapoor compared with the other reps.
   ```

4. **Optional:** ask for a downloadable workbook:
   *“Create a cleaned Excel file with the cleaned data on one sheet and each summary table on its own sheet.”*
   Open it in Excel and check one total with a `SUM` formula.

**Part B checkpoint:** You have cleaned data, summary tables, four charts and five evidence-based insights.

---

## PART C — Create and refine a presentation (15 minutes)

### Scenario

Leadership wants a **short slide deck** of your sales findings for Monday’s review. You will create it from your analysis, then refine it with prompts.

### Step C1 — Create the first draft (4 minutes)

1. Stay in the **same chat** as Part B, so Claude can use your analysis and charts.
2. Send:

   ```text
   Create a PowerPoint presentation of the 2026 sales review for the
   sales leadership team.

   Slides:
   1. Title: "2026 Sales Performance Review", subtitle with today's
      date and "Prepared by [Your name]".
   2. Executive summary: 4 key messages.
   3. Revenue trend by quarter (chart + 2 takeaways).
   4. Regional performance (chart + 2 takeaways).
   5. Product mix and H1 vs H2 growth (chart + 2 takeaways).
   6. Customer segments and discounting (chart + 2 takeaways).
   7. Data quality: what we cleaned and why it matters.
   8. Recommendations and next steps.

   Use the numbers and charts from our analysis. Keep bullet points
   short. Use a clean, professional design.
   ```

3. When Claude finishes, **download** the file (or open the slide preview, depending on your workspace).
4. Open it and check: all **eight slides** present, charts included, numbers matching Appendix C.

> **Note:** Depending on your workspace, Claude creates a downloadable **PowerPoint (.pptx)** file or a slide **Artifact** you can view and export. Both work for this lab.

### Step C2 — Refine with prompts (8 minutes)

Send these refinement prompts **one at a time**. After each one, open the updated version and check that **only** the requested change was made.

| # | Refinement goal | Prompt to send |
|---|---|---|
| R1 | Stronger slide titles | `Rewrite every slide title as an action title that states the key finding, e.g., "West delivers 35% of revenue". Keep titles under 10 words.` |
| R2 | Less text | `Shorten all bullet points to 12 words or fewer. No slide should have more than 4 bullets.` |
| R3 | Consistent design | `Apply a consistent colour palette: dark navy for titles, teal for highlights and charts, light grey backgrounds. Use the same font throughout.` |
| R4 | Speaker support | `Add speaker notes to every slide: 2–3 sentences explaining what to say and the key number to emphasize.` |
| R5 | Fix one slide | `On slide 6, make the discount chart the main visual, and add a callout showing D. Kapoor's average discount versus the company average.` |
| R6 | Add a slide | `Add a slide after slide 7 titled "Questions for discussion" with 3 questions leadership should decide on.` |

> **Tip:** Be specific about **which slide** and **what change**. Vague requests such as *“make it better”* can change things you wanted to keep.

### Step C3 — Final quality check (3 minutes)

Open the final version and complete this checklist:

| Check | Pass? |
|---|---|
| Every number matches the cleaned analysis (Appendix C) | |
| Slide titles state findings, not just topics | |
| No slide has more than 4 bullets | |
| Charts have titles, labelled axes and readable data labels | |
| Speaker notes on every slide | |
| Consistent colours and fonts | |
| No real customer, patient or confidential data | |

> **Awareness:** **Claude for PowerPoint** lets you make the same kind of refinements directly inside PowerPoint, using your company template. Your trainer may demonstrate it.

**Part C checkpoint:** You have a refined, eight- or nine-slide presentation ready for review.

---

## 2. Debrief (group discussion)

Be ready to share short answers:

1. **Part A:** Did Claude get every action-item owner and date right? How did it handle the unclear item?
2. **Part B:** Which data-quality issue would have caused the biggest error if you had missed it?
3. **Part B:** Which insight surprised you most? How did you verify it?
4. **Part C:** Which refinement prompt improved the deck most?
5. Where in your own job could you use each of these three workflows this week?

---

## 3. Troubleshooting

| Problem | What to do |
|---|---|
| Claude cannot open the Excel file | Turn on **Code execution and file creation** in Settings, start a new chat and upload again. |
| Totals differ from the answer key | Check that duplicates were removed and region labels standardized. Ask Claude: *“Show the row count and total revenue after each cleaning step.”* |
| Charts are not shown | Ask: *“Display the charts here”* or *“Save the charts as images I can download.”* |
| The action list has guessed owners | Reply: *“Do not guess. Mark any unclear owner or date as [Unclear].”* |
| The presentation has wrong numbers | Ask Claude to rebuild the affected slide **from the cleaned tables**, and name the exact figure. |
| A refinement changed other slides | Say: *“Change only slide X. Keep all other slides exactly the same.”* |
| The file will not download | Try a different browser, or ask Claude to recreate the file. |
| “Usage limit reached” message | Switch to Haiku for refinement prompts, note the change and tell the trainer. |

---

## 4. Completion checklist

**Part A — Meeting transcript**
- [ ] Created an executive summary under 120 words
- [ ] Extracted an action-item table and **verified** it against the transcript
- [ ] Wrote a stakeholder email and refined it once

**Part B — Data analysis**
- [ ] Uploaded Sales-Data.xlsx and identified all data-quality issues
- [ ] Cleaned the data and confirmed 338 rows and $8,066,335 total revenue
- [ ] Produced summary tables by quarter, region, product, segment and rep
- [ ] Generated four charts
- [ ] Extracted five insights and verified at least one calculation

**Part C — Presentation**
- [ ] Created an eight-slide presentation from the analysis
- [ ] Applied at least four refinement prompts
- [ ] Completed the final quality checklist

**General**
- [ ] Saved at least two prompts to **My-Prompt-Library**
- [ ] Used **synthetic data only** throughout the lab

---

## Key takeaways

- **One source, many outputs:** the same transcript becomes a summary, an action list and an email — each written for its audience.
- **Verify what people will act on:** owners, dates and numbers.
- **Clean before you analyze:** small data-quality issues change every total.
- **Ask Claude to show its working** so you can check calculations.
- **Refine with specific prompts:** name the slide and the change.

---

## Appendix A — Raw meeting transcript (synthetic)

> Fictional transcript for training use only. All people, clinics and products are invented.

```text
CarePoint Billing 4.2.1 — Release Readiness Meeting
Date: Wednesday 6 January 2027, 15:00–15:40 IST (video call)
Attendees: Anita Mehta (Implementation Manager), Rahul Silva
(Billing Development Lead), Grace Lin (QA Lead), Tom Becker
(Support Manager), Neha Joshi (Product Manager)

[15:00] Anita: OK, I think everyone's here. Thanks for joining. So
the main thing today is the claims export issue and whether we can
still hit the Lakeside date. Rahul, can you start?

[15:01] Rahul: Sure. So, um, we found the root cause on Monday. It's
a rounding problem when a claim has multiple lines with
adjustments. The totals were off by a few cents up to, in one case,
a few dollars. The fix is coded and it's in code review now. I'm
pretty confident we'll have it reviewed and merged by Tuesday the
12th.

[15:03] Anita: Great. Grace, what does that mean for testing?

[15:03] Grace: So we've expanded the regression suite for claims
exports from 40 tests to 65. A full cycle takes three days. If I
get the build on the 12th, we start on the 13th and finish on the
15th, and I'll share the results by Monday the 18th.

[15:05] Neha: Can we do a partial release? Like, ship the fix to
Lakeside first and keep testing in parallel?

[15:05] Grace: I'd really rather not. If we miss something, it's
their claims going out wrong.

[15:06] Anita: Yeah, I agree with Grace. Let's be clear — no partial
release. We release 4.2.1 to Lakeside on the 26th only after a full
regression pass. Everyone OK with that?

[15:06] Rahul: Agreed.
[15:06] Neha: OK, fine, agreed.

[15:07] Tom: Can I jump in? Support has the same export issue at two
other clinics — Pinecrest and Harbor View. They're not live with
the new billing module yet but they use the old export. They're
asking for a workaround.

[15:08] Rahul: The workaround is to run the claims summary report
instead of the export and reconcile manually. It's not great but
the summary report totals are correct.

[15:08] Tom: OK, I'll send them a note with the workaround
tomorrow.

[15:09] Anita: Thanks. Also, we should check whether any other
clinics are affected. Tom, can your team pull a report on that? Or
maybe Grace's team could do it from the logs?

[15:09] Tom: Hmm, we could, but it might be easier from the logs.
[15:10] Grace: We can look at it, but I'm not sure we have time
this week.
[15:10] Anita: OK, let's figure that out offline.

[15:11] Neha: One more thing — Lakeside has had two delays now. Do
we offer them a service credit? I don't think that's our call.
[15:12] Anita: No, that needs leadership. Neha, can you raise it
with leadership?
[15:12] Neha: Yes, I'll raise it at Thursday's leadership meeting.

[15:13] Anita: For Lakeside, I'll send their weekly status update on
Friday the 8th. I'll also ask them to confirm their UAT testers by
the 15th, because two of their four testers are on leave in late
January.

[15:14] Neha: And I'll draft the 4.2.1 release notes. I can have
them ready by the 20th.

[15:15] Grace: Just flagging — I'm on leave on the 19th and 20th.
Sam will cover QA sign-off if anything comes up.

[15:15] Anita: Noted, thanks. So go-live for Lakeside moves to the
8th of February, that's already in the tracker. Anything else? No?
OK, thanks everyone. We'll check in again next Wednesday, same time.

[15:16] Meeting ended.
```

---

## Appendix B — Answer key for Part A

### Decisions

| # | Decision |
|---|---|
| D1 | No partial release. Version 4.2.1 is released to Lakeside on **26 January 2027** only after a full regression pass. |
| D2 | Lakeside go-live is **8 February 2027** (already updated in the tracker). |
| D3 | Next check-in: **Wednesday 13 January 2027, 15:00 IST**. |

### Action items

| # | Action | Owner | Due date |
|---|---|---|---|
| 1 | Complete code review and merge the claims export fix | Rahul Silva | Tuesday 12 January 2027 |
| 2 | Run the full regression cycle (65 tests) | Grace Lin | 13–15 January 2027 |
| 3 | Share regression results | Grace Lin | Monday 18 January 2027 |
| 4 | Send the workaround note to Pinecrest and Harbor View | Tom Becker | Thursday 7 January 2027 |
| 5 | Send the Lakeside weekly status update | Anita Mehta | Friday 8 January 2027 |
| 6 | Ask Lakeside to confirm UAT testers | Anita Mehta | Request by 8 January; client confirms by 15 January 2027 |
| 7 | Raise the service-credit question with leadership | Neha Joshi | Thursday’s leadership meeting (7 January 2027) |
| 8 | Draft the 4.2.1 release notes | Neha Joshi | 20 January 2027 |
| 9 | Check whether other clinics are affected | **[Unclear]** — Tom’s team or Grace’s team; to be agreed offline | **[Unclear]** |

### Open questions and risks

- **Open question:** Should Lakeside be offered a service credit? (Leadership decision.)
- **Risk:** Two of Lakeside’s four UAT testers are on leave in late January.
- **Risk / cover:** Grace Lin is on leave on 19–20 January; Sam covers QA sign-off.

> A strong answer flags **item 9** as unclear rather than assigning it to Tom or Grace.

---

## Appendix C — Answer key for Part B

Figures are based on the provided **Sales-Data.xlsx** after cleaning. Small rounding differences are acceptable.

### Table C1 — Data-quality issues

| Issue | Rows affected | Fix |
|---|---|---|
| Exact duplicate rows | 3 | Remove duplicates |
| Inconsistent Region labels (`west`, `WEST `, `north`, `East `, `south`) | 5 | Standardize to North, South, East, West |
| Missing Customer Segment | 2 | Label as “Unknown” |

### Table C2 — Cleaning results

| Measure | Before | After |
|---|---|---|
| Rows (deals) | 341 | 338 |
| Total revenue | $8,160,190 | **$8,066,335** |
| Revenue overstated by duplicates | — | **$93,855** |

### Table C3 — Key figures (cleaned data)

**Overall:** 338 deals · total revenue **$8,066,335** · average deal size **$23,865**

| Quarter | Revenue | Share | QoQ growth |
|---|---|---|---|
| Q1 | $1,614,375 | 20.0% | — |
| Q2 | $1,905,515 | 23.6% | +18.0% |
| Q3 | $2,235,060 | 27.7% | +17.3% |
| Q4 | $2,311,385 | 28.7% | +3.4% |

Q4 revenue was **43.2% higher** than Q1.

| Region | Revenue | Share | Deals | Avg deal |
|---|---|---|---|---|
| West | $2,836,043 | 35.2% | 126 | $22,508 |
| North | $2,149,945 | 26.7% | 89 | $24,157 |
| East | $1,659,038 | 20.6% | 53 | $31,303 |
| South | $1,421,310 | 17.6% | 70 | $20,304 |

| Product | Revenue | Share | H1 | H2 | H1→H2 growth |
|---|---|---|---|---|---|
| CarePoint Billing | $3,164,805 | 39.2% | $1,229,985 | $1,934,820 | +57.3% |
| CarePoint EHR | $3,065,820 | 38.0% | $1,362,900 | $1,702,920 | +24.9% |
| CarePoint Scheduling | $856,665 | 10.6% | $476,303 | $380,363 | −20.1% |
| Telehealth Add-on | $526,750 | 6.5% | $139,108 | $387,643 | **+178.7%** |
| Patient Portal | $452,295 | 5.6% | $311,595 | $140,700 | −54.8% |

| Customer segment | Revenue | Share | Deals | Avg deal |
|---|---|---|---|---|
| Hospital | $4,322,835 | 53.6% | 36 | $120,079 |
| Multi-specialty Group | $2,413,370 | 29.9% | 72 | $33,519 |
| Small Clinic | $1,115,265 | 13.8% | 124 | $8,994 |
| Solo Practice | $207,935 | 2.6% | 104 | $1,999 |
| Unknown | $6,930 | 0.1% | 2 | $3,465 |

| Sales rep | Revenue | Deals | Avg discount |
|---|---|---|---|
| G. Patel | $1,462,365 | 67 | 7.9% |
| F. Nguyen | $1,373,678 | 59 | 7.2% |
| A. Sharma | $1,310,533 | 57 | 7.3% |
| M. Diaz | $1,056,010 | 37 | 6.9% |
| B. Collins | $805,498 | 32 | 6.9% |
| E. Walsh | $726,223 | 28 | 8.4% |
| D. Kapoor | $678,860 | 25 | **22.8%** |
| C. Reddy | $653,170 | 33 | 7.4% |

Company average discount: **8.6%** (other reps excluding D. Kapoor: **7.4%**).

### Table C4 — Expected key insights

| # | Insight |
|---|---|
| 1 | **Steady growth through the year:** Q4 revenue ($2.31M) was 43% higher than Q1 ($1.61M), but growth slowed to 3.4% in Q4. |
| 2 | **West leads:** West delivered 35.2% of revenue ($2.84M); South was lowest at 17.6%. East has the highest average deal size ($31.3K). |
| 3 | **Billing and EHR drive revenue:** together 77% of revenue. Billing grew 57% from H1 to H2. |
| 4 | **Telehealth is the fastest-growing product:** H2 revenue nearly tripled (+179%), while Patient Portal fell 55% and Scheduling fell 20%. |
| 5 | **Hospitals are 54% of revenue from just 36 deals** (11% of deals), so revenue depends heavily on a small number of large deals. |
| 6 | **Discounting outlier:** D. Kapoor’s average discount is 22.8%, about three times the 7.4% of other reps. |
| 7 | **Data quality matters:** duplicates overstated revenue by $93,855 before cleaning. |

**Example recommendations:** review the discount approval process; invest in Telehealth growth; investigate the Patient Portal decline; build a hospital pipeline plan to reduce dependence on a few large deals; fix the export process that creates duplicates.

---

*Model names, feature labels and menu locations change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
