# Lab 6 — Light Coding with Claude: Generate, Explain, Test, Refactor and Extend Python Code

**Course:** Claude AI Essentials (iPatientCare)
**Module:** 6 — Light Coding and Technical Assistance
**Level:** Beginner to Intermediate (no programming experience required)
**Duration:** 60 minutes
**Format:** Individual, hands-on, entirely in Claude.ai
**Local setup:** **None.** Claude writes and runs the code in its own secure sandbox.

---

## 1. Lab overview

In this lab you will use Claude as a coding companion to build a small, useful Python utility: an **appointment file validator** that checks a CSV file of (synthetic) clinic appointments and reports every invalid row.

You will work through the full lifecycle of a piece of code:

```text
Generate  ->  Run  ->  Explain  ->  Test  ->  Debug  ->  Refactor  ->  Extend  ->  Document
```

Non-developers can complete every step. Developers should use the **“Developer extension”** tips to go further.

### Learning objectives

By the end of this lab you will be able to:

1. Write a clear coding prompt using RCTF.
2. Have Claude generate Python code and **run it in Claude’s sandbox**.
3. Get a **line-by-line explanation** of code in plain English.
4. Generate and run **unit tests** with pytest, including edge cases.
5. **Debug** an error by sharing the code and the exact error message.
6. **Refactor** code for readability without changing its behaviour.
7. **Add new features** safely, with tests written first.
8. Produce **documentation** and download the finished files.
9. Use Claude.ai features that support coding: code execution, Artifacts, file upload and download, Projects, model selection and version history.

### Prerequisites

| Item | Details |
|---|---|
| Labs 1–5 | Completed. You will use RCTF prompts and your prompt library. |
| Account | Your company-approved Claude account (Team or Enterprise workspace) |
| Model | **Sonnet** (latest version). Opus is used once, in Part F. |
| Feature | **Code execution and file creation** turned on (Settings › Capabilities — label may vary) |
| Data | The synthetic appointment data in **Appendix A** |
| Software | None. No Python installation, editor or terminal needed. |

> **Data and security policy:** Use **synthetic data only**. Never paste real patient data (PHI), production data, passwords, API keys, connection strings or proprietary source code into Claude unless your organization has approved that use. Always review and test generated code before using it anywhere real.

### Lab timing

| Part | Activity | Time |
|---|---|---|
| A | Set up your coding workspace | 3 min |
| B | Generate the code and run it | 8 min |
| C | Explain the code line by line | 7 min |
| D | Generate and run unit tests | 10 min |
| E | Debug a broken function | 6 min |
| F | Refactor for readability | 8 min |
| G | Add new features (test-first) | 10 min |
| H | Document and download | 5 min |
| I | Debrief and Claude Code awareness | 3 min |
| | **Total** | **60 min** |
| J | Optional stretch: interactive web Artifact | +10 min |

---

## 2. Claude.ai features you will use for coding

| Feature | What it does | Used in |
|---|---|---|
| **Code execution** | Claude writes and **runs** Python in a secure sandbox and shows you the output | Parts B, D, E, F, G |
| **File upload** | Attach CSV, code or data files for Claude to read and process | Part B |
| **File creation and download** | Claude saves `.py`, `.csv`, `.md` files you can download | Part H |
| **Artifacts** | Code and documents open in a side panel with **copy**, **download** and **version history** | Parts B, F, J |
| **Projects** | Store coding standards once; every chat follows them | Part A (optional) |
| **Model selector** | Sonnet for everyday coding; **Opus** for complex refactoring or reasoning | Part F |
| **Extended thinking** (if available) | Gives Claude more time to reason through harder problems | Part G |
| **Edit and retry** | Edit an earlier prompt to try a different approach without starting over | Any part |
| **Fix with Claude** | Repairs errors shown in interactive Artifacts | Part J |

---

## 3. Part A — Set up your coding workspace (3 minutes)

### Step A1 — Check the code execution setting

1. Open **https://claude.ai** and confirm you are in the **company workspace**.
2. Click your **name or initials** › **Settings** › **Capabilities** (label may vary).
3. Confirm **Code execution and file creation** is **on**. If you cannot change it, tell the trainer.

### Step A2 — Choose where to work

Choose **one** option:

- **Option 1 (quick):** Click **New chat** and select **Sonnet**.
- **Option 2 (recommended, uses Module 4 skills):** Create a Project named **Python Coding Lab** and add these **custom instructions**:

  ```text
  You are a senior Python developer and patient teacher.

  ALWAYS
  - Write Python 3 code that follows PEP 8.
  - Use clear names, docstrings and comments for non-obvious logic.
  - Use only the Python standard library unless I ask otherwise.
  - Run the code in your sandbox and show me the output.
  - When you change code, explain what changed and why.

  NEVER
  - Use real patient data, credentials or secrets in code or tests.
  - Change behaviour during a refactor unless I ask for it.

  AUDIENCE
  Many learners are not developers. Explain in plain English.
  ```

  Then start a **new chat inside the Project** and select **Sonnet**.

**Checkpoint:** You have an open chat (or Project chat) on Sonnet, with code execution on.

---

## 4. Part B — Generate the code and run it (8 minutes)

### Step B1 — Prepare the sample data (1 minute)

Copy the synthetic CSV data from **Appendix A**. It contains 13 appointments, including 8 rows with deliberate errors.

> **Optional:** Save the data as `appointments.csv` and attach it instead of pasting it. Claude can read attached files directly.

### Step B2 — Ask Claude to write the code (4 minutes)

Paste this prompt, then the CSV data between the tags, and send:

```text
ROLE: You are a senior Python developer at a healthcare software
company.

CONTEXT: Our scheduling team receives appointment files in CSV
format. Before importing them, we need to find invalid rows. The
data below is synthetic test data.

TASK: Write a Python script called appointment_validator.py that
reads a CSV file and validates each row against these rules:
1. appointment_id is present and unique in the file.
2. patient_ref matches the format P- followed by exactly 5 digits.
3. provider_id is one of DR-01, DR-02, DR-03.
4. status is one of Scheduled, Completed, Cancelled, No-show.
5. duration_min is a whole number and one of 15, 20, 30, 45, 60.
6. date (YYYY-MM-DD) and start_time (HH:MM) form a real date and
   time.
7. The appointment starts at or after 08:00 and ends at or before
   18:00 (clinic hours).
A row can have more than one error; report all of them.

FORMAT:
- Use only the Python standard library.
- Include a docstring for each function.
- Print a summary: number of valid rows, number of invalid rows,
  then each invalid row with its line number, appointment_id and
  all error messages.
- Save the sample data below as appointments.csv in your sandbox
  and run the script on it. Show me the output.

<csv>
[paste the CSV data from Appendix A here]
</csv>
```

### Step B3 — Review the result (3 minutes)

1. Read the code in the response (or in the Artifact panel, if it opens there).
2. Look at the **output** from Claude’s sandbox run.
3. Check it against the expected result in **Appendix C, Table C1**:
   - **5 valid** appointments
   - **8 invalid** appointments, each with the correct reason
4. If the counts differ, ask: *“Your output shows X invalid rows but I expected 8. Check each rule against each row and explain the difference.”*

**Checkpoint:** The script runs in Claude’s sandbox and reports 5 valid and 8 invalid rows.

> **Developer extension:** Ask Claude to also return the results as a list of dictionaries so the validator can be reused by other code.

---

## 5. Part C — Explain the code line by line (7 minutes)

### Step C1 — Line-by-line explanation (3 minutes)

Send:

```text
Explain appointment_validator.py line by line for someone who has
never programmed. For each line or small block:
- Show the code.
- Explain in one plain-English sentence what it does and why.
Group the explanation by function.
```

Read through the explanation. Note one or two lines you still do not understand.

### Step C2 — Ask about specific concepts (2 minutes)

Pick **two** of these follow-up questions (or ask about the lines you noted):

- *“What is a regular expression, and what does `^P-\d{5}$` mean, character by character?”*
- *“What does `try` / `except ValueError` do here? What would happen without it?”*
- *“Why do we use a `set` for `seen_ids` instead of a list?”*
- *“What does `if __name__ == "__main__":` mean?”*
- *“What is `datetime.strptime`, and what happens with the date 2027-02-30?”*

### Step C3 — Visualize the logic (2 minutes)

Send:

```text
Create a simple flowchart of how the script processes one row, as a
Mermaid diagram in an artifact. Keep it to the main decisions.
```

Review the diagram in the Artifact panel. Does it match the rules?

> **Tip:** You can use the same approach to understand existing code, SQL queries or complex Excel formulas at work — paste them (without secrets or real data) and ask for a line-by-line explanation.

**Checkpoint:** You can describe, in your own words, how the script checks one appointment row.

---

## 6. Part D — Generate and run unit tests (10 minutes)

### Step D1 — What is a unit test? (1 minute, read)

A **unit test** is a small piece of code that checks one behaviour automatically. For example: *“A row with provider DR-99 must produce an ‘Unknown provider’ error.”* Tests let you change code later and know immediately if something broke.

We will use **pytest**, the most popular Python testing tool.

### Step D2 — Ask for tests (4 minutes)

Send:

```text
Write unit tests for appointment_validator.py using pytest, in a
file called test_appointment_validator.py.

Cover:
- A fully valid row returns no errors.
- Each of the 7 rules, with at least one failing example per rule.
- Boundary cases: start exactly at 08:00 (valid), start at 07:59
  (invalid), end exactly at 18:00 (valid), end after 18:00
  (invalid).
- Invalid inputs: impossible date 2027-02-30, non-numeric duration,
  empty patient_ref.
- The sample file produces 5 valid and 8 invalid rows.

Use a small helper function to build test rows, and use
pytest.mark.parametrize where it reduces repetition.

Run the tests in your sandbox and show the pytest output.
```

### Step D3 — Review the test results (3 minutes)

1. Check the pytest summary line, e.g. `18 passed`.
2. Check that **every rule** and **every boundary case** has a test.
3. Ask Claude:

   ```text
   List each validation rule and the test(s) that cover it in a
   table. Are there any important cases we have not tested?
   ```

### Step D4 — Prove the tests work (2 minutes)

A good test **fails** when the code is wrong. Send:

```text
Temporarily change the clinic opening time in the script from 08:00
to 07:00, run the tests, and show me which tests fail. Then change
it back and run the tests again.
```

You should see the boundary test for **07:59** fail, then all tests pass again after the change is reversed.

**Checkpoint:** All tests pass, and you have seen a test catch a deliberate bug.

> **Developer extension:** Ask for a coverage report: *“Install pytest-cov in your sandbox if available and show line coverage for the script.”*

---

## 7. Part E — Debug a broken function (6 minutes)

### Step E1 — Share the bug (2 minutes)

A colleague wrote a function to calculate the average appointment duration, but it crashes. Send:

```text
This function crashes. Find the cause, fix it, and explain the
problem in plain English. Also check for any other bug that could
crash it.

def average_duration(rows):
    total = 0
    for row in rows:
        total += row["duration_min"]
    return total / len(rows)

Error:
TypeError: unsupported operand type(s) for +=: 'int' and 'str'
```

### Step E2 — Review the fix (2 minutes)

Check that Claude identified **both** problems:

1. **The crash:** values read from a CSV file are **text** (`"30"`), not numbers, so they must be converted with `int()`.
2. **A hidden bug:** an **empty list** causes a `ZeroDivisionError` (division by zero).

### Step E3 — Test the fix (2 minutes)

Send:

```text
Add average_duration to the script, write tests for it (normal
list, empty list, and a non-numeric duration), and run all tests.
```

**Checkpoint:** The fixed function and its tests pass.

> **Debugging tip:** Always give Claude **the code, the exact error message and what you expected to happen.** “It doesn’t work” is the weak-prompt equivalent for code.

---

## 8. Part F — Refactor for readability (8 minutes)

**Refactoring** means improving the structure of code **without changing what it does**. Your tests prove that the behaviour did not change.

### Step F1 — Switch to Opus (optional, 1 minute)

Open the **model selector** and choose **Opus**. Larger refactors benefit from deeper reasoning. If Opus is not available, stay on Sonnet.

### Step F2 — Ask for a refactor (4 minutes)

Send:

```text
Refactor appointment_validator.py for readability and
maintainability, without changing its behaviour:
1. Move all rules (providers, statuses, durations, clinic hours,
   ID pattern) into a single configuration section at the top.
2. Split validate_row into one small function per rule, each
   returning an error message or None.
3. Add type hints to every function.
4. Use a dataclass for the validation result.
5. Keep all docstrings up to date.

Then run the full test suite. If any test fails, fix the code, not
the test. Finally, summarise what changed and why in a short table.
```

### Step F3 — Review the refactor (3 minutes)

1. Confirm **all tests still pass**. If a test was changed, ask why — tests should only change when behaviour is meant to change.
2. Compare old and new versions using the Artifact **version history**, or ask: *“Show a before-and-after comparison of validate_row.”*
3. Discuss: Is the new version easier to read? Easier to change?

**Checkpoint:** The code is cleaner, and every test still passes.

> **Switch back to Sonnet** for the rest of the lab.

---

## 9. Part G — Add new features, test-first (10 minutes)

You will add three features. For each one, ask Claude to **write the tests first**, then the code. This is called **test-driven development (TDD)** and keeps new features safe.

### Feature G1 — Detect double bookings (4 minutes)

Send:

```text
New requirement: detect double bookings.

Two appointments are a double booking if they have the same
provider_id and date, and their times overlap. Only consider rows
that are otherwise valid and whose status is Scheduled or Completed
(ignore Cancelled and No-show). Back-to-back appointments (one ends
at 09:30, the next starts at 09:30) are NOT a double booking.

Report the later appointment as the error, e.g.
"Double booking with A-1001".

Step 1: write the tests first, including the back-to-back case and
a cancelled appointment that overlaps. Run them and show they fail.
Step 2: implement the feature and run all tests until they pass.
Step 3: run the script on appointments.csv and show the new output.
```

*Expected:* **A-1012** (09:10–09:25) is reported as a double booking with **A-1001** (09:00–09:30). Valid rows drop from **5 to 4**.

> **Tip:** If your workspace offers **extended thinking**, turn it on for this step. Overlap logic is a common source of off-by-one errors.

### Feature G2 — Command-line options (3 minutes)

Send:

```text
Add command-line options using argparse:
- --input (required): path to the CSV file
- --output (optional): path to save invalid rows as a CSV report
  with columns line_number, appointment_id, errors
- --quiet: print only the summary counts

Add tests for the CSV report output, then run all tests. Show the
help text produced by --help.
```

### Feature G3 — Summary by error type (3 minutes)

Send:

```text
Add a summary at the end of the output that counts how many times
each type of error occurred, sorted from most to least common.
Write the test first, implement it, then run all tests and show the
output for appointments.csv.
```

**Checkpoint:** Three new features work, and the full test suite passes.

> **Developer extension:** Ask Claude to make the rules configurable from a JSON file, with a test that loads a custom configuration.

---

## 10. Part H — Document and download (5 minutes)

### Step H1 — Generate documentation (3 minutes)

Send:

```text
Create a README.md for this project with:
- A one-paragraph description
- Requirements (Python version, pytest)
- How to run the validator, with examples of every option
- The validation rules in a table
- How to run the tests
- An example of the output
- A note that all sample data is synthetic
```

### Step H2 — Download the files (2 minutes)

Send:

```text
Save the final versions of appointment_validator.py,
test_appointment_validator.py, appointments.csv and README.md as
downloadable files.
```

Download each file from the response or the Artifact panel. Open the README to check it reads well.

**Checkpoint:** You have four files: the script, the tests, the sample data and the README.

> **Save to your prompt library:** Add the Part B generation prompt and the Part F refactor prompt to **My-Prompt-Library**.

---

## 11. Part I — Debrief and Claude Code awareness (3 minutes)

### Debrief questions

1. Which step taught you the most: explaining, testing, debugging or refactoring?
2. Did Claude make any mistakes? How did the tests help you find them?
3. Why should tests be written **before** a new feature is added?
4. Where could a small script like this help in your role?

### Chat vs. Claude Code

You used Claude **in chat** today. For real software projects, developers use **Claude Code**.

| | Claude.ai chat (today) | Claude Code |
|---|---|---|
| **Who it is for** | Everyone, including non-developers | Developers, QA automation, DevOps |
| **Where it runs** | Browser or desktop app, in a sandbox | Terminal, IDEs, desktop and web, against a real codebase |
| **What it works on** | Code you paste or upload | Your whole repository: reads files, edits them, runs commands and tests |
| **Best for** | Learning, prototypes, small scripts, explanations | Building features, fixing bugs and refactoring in real projects |
| **Approvals** | You copy code out yourself | Claude asks permission before editing files or running commands |

> **Reminder:** Code that touches production systems or customer or patient data must go through your normal code review, security review and deployment process — whether a person or Claude wrote it.

---

## 12. Part J — Optional stretch: interactive web Artifact (10 minutes)

Turn your validator into a tool that anyone can use in the browser, without Python. Send:

```text
Create an interactive web page as an artifact that does the same
validation as appointment_validator.py, in JavaScript:
- A text box where I paste CSV data, and a Validate button.
- A summary showing valid and invalid counts.
- A table of invalid rows with line number, appointment_id and
  errors, with invalid rows highlighted.
- Include the double-booking rule.
- A "Load sample data" button that fills in the Appendix A data.
- Clean, professional design. Everything runs in the browser.
```

1. Test it with the sample data. Check the counts match your Python results (**4 valid, 9 invalid**).
2. Change a row to make it valid and click **Validate** again.
3. If the Artifact shows an error, click **Fix with Claude**.
4. Ask for one improvement, e.g. *“Add a button to download the invalid rows as a CSV file.”*

> **Note:** Before sharing any Artifact, follow your company’s sharing policy. This one contains only synthetic data.

---

## 13. Troubleshooting

| Problem | What to do |
|---|---|
| Claude shows code but does not run it | Check **Code execution and file creation** is on. Ask: *“Run this in your sandbox and show the output.”* |
| `ModuleNotFoundError: No module named 'pytest'` | Ask Claude: *“Install pytest in your sandbox, then run the tests.”* |
| Counts differ from the answer key | Ask Claude to show the errors for each row, then compare with Appendix C. Check the clinic-hours boundary rules. |
| Claude changed a test to make it pass | Reply: *“Do not change the tests. Fix the code so the existing tests pass.”* |
| The refactor changed the output | Reply: *“The refactor must not change behaviour. Compare the old and new output and fix the difference.”* |
| Files are not downloadable | Ask: *“Save these as files I can download.”* Try another browser if the download fails. |
| The response is cut off | Type *“Continue”*, or ask for one file at a time. |
| “Usage limit reached” message | Switch to Haiku for simple steps, note the change and tell the trainer. |

---

## 14. Completion checklist

- [ ] Confirmed **code execution** is on and chose a chat or Project
- [ ] Generated `appointment_validator.py` and ran it in Claude’s sandbox (5 valid, 8 invalid)
- [ ] Got a **line-by-line explanation** and asked two concept questions
- [ ] Created a **flowchart** of the logic
- [ ] Generated and ran **unit tests**, including boundary cases
- [ ] Saw a test **fail** on a deliberate bug, then pass again
- [ ] **Debugged** `average_duration` and fixed both bugs
- [ ] **Refactored** the code with all tests still passing
- [ ] Added **double-booking detection** test-first (4 valid, 9 invalid)
- [ ] Added **command-line options** and an **error-type summary**
- [ ] Generated a **README** and downloaded all four files
- [ ] Saved two prompts to **My-Prompt-Library**
- [ ] Used **synthetic data only** and no secrets

---

## Key takeaways

- **Specify, then generate:** clear rules in the prompt produce correct code first time.
- **Run it:** Claude’s sandbox lets you see real output without installing anything.
- **Understand before you use:** ask for line-by-line explanations of anything you will rely on.
- **Tests are your safety net:** they let you refactor and add features with confidence.
- **Give Claude the error:** code + exact error message + expected result = fast debugging.
- **You own the code:** review, test and follow your team’s process before using it for real.

---

## Appendix A — Synthetic sample data (`appointments.csv`)

> All data is fictional. Patient references are random test IDs, not real patients.

```csv
appointment_id,patient_ref,provider_id,date,start_time,duration_min,status
A-1001,P-10001,DR-01,2027-01-11,09:00,30,Scheduled
A-1002,P-10002,DR-01,2027-01-11,09:30,30,Scheduled
A-1003,P-10003,DR-02,2027-01-11,10:00,20,Scheduled
A-1004,P-1004,DR-02,2027-01-11,10:30,20,Scheduled
A-1005,P-10005,DR-03,2027-02-30,11:00,30,Scheduled
A-1006,P-10006,DR-01,2027-01-11,07:30,30,Scheduled
A-1007,P-10007,DR-04,2027-01-12,14:00,30,Scheduled
A-1008,P-10008,DR-02,2027-01-12,15:00,25,Scheduled
A-1009,P-10009,DR-03,2027-01-12,16:00,45,Confirmed
A-1002,P-10010,DR-03,2027-01-12,17:00,30,Scheduled
A-1011,P-10011,DR-01,2027-01-12,17:45,30,Scheduled
A-1012,P-10012,DR-01,2027-01-11,09:10,15,Scheduled
A-1013,P-10013,DR-02,2027-01-13,13:00,60,Completed
```

**Clinic rules used in this lab:** providers DR-01, DR-02, DR-03 · statuses Scheduled, Completed, Cancelled, No-show · durations 15, 20, 30, 45 or 60 minutes · clinic hours 08:00–18:00.

---

## Appendix B — Expected behaviour by part

| Part | What you should see |
|---|---|
| B | Script runs; 5 valid, 8 invalid rows |
| C | Plain-English explanation; Mermaid flowchart |
| D | About 15–20 tests pass; changing 08:00 to 07:00 makes the 07:59 boundary test fail |
| E | Two bugs fixed: text-to-number conversion and empty list (ZeroDivisionError) |
| F | Cleaner structure, type hints, dataclass; all tests still pass |
| G | A-1012 flagged as double booking with A-1001; 4 valid, 9 invalid; `--help` output; error-type summary |
| H | Four downloadable files including README.md |

---

## Appendix C — Answer key and reference solution (for trainers)

Claude’s code will differ in style from the reference below. That is expected — what matters is that it follows all the rules and produces the same results.

### Table C1 — Expected output on the sample data (Part B)

| Line | appointment_id | Expected error |
|---|---|---|
| 5 | A-1004 | patient_ref must look like P-12345 |
| 6 | A-1005 | Invalid date (2027-02-30 does not exist) |
| 7 | A-1006 | Starts before clinic opens (07:30) |
| 8 | A-1007 | Unknown provider_id DR-04 |
| 9 | A-1008 | duration_min 25 is not allowed |
| 10 | A-1009 | Invalid status Confirmed |
| 11 | A-1002 | Duplicate appointment_id A-1002 |
| 12 | A-1011 | Ends after clinic closes (17:45 + 30 min = 18:15) |

**Valid (5):** A-1001, A-1002 (first occurrence), A-1003, A-1012, A-1013

**After Feature G1 (double booking):** A-1012 (DR-01, 2027-01-11, 09:10–09:25) overlaps A-1001 (09:00–09:30) → **4 valid, 9 invalid**. A-1002 (09:30–10:00) is back-to-back with A-1001 and is **not** a double booking.

### Reference solution — `appointment_validator.py` (Part B)

```python
"""Validate a CSV file of (synthetic) clinic appointments.

Usage:
    python appointment_validator.py appointments.csv
"""
import csv
import re
import sys
from datetime import datetime, timedelta

VALID_PROVIDERS = {"DR-01", "DR-02", "DR-03"}
VALID_STATUSES = {"Scheduled", "Completed", "Cancelled", "No-show"}
VALID_DURATIONS = {15, 20, 30, 45, 60}
PATIENT_REF_PATTERN = re.compile(r"^P-\d{5}$")
CLINIC_OPEN = datetime.strptime("08:00", "%H:%M").time()
CLINIC_CLOSE = datetime.strptime("18:00", "%H:%M").time()


def validate_row(row, seen_ids):
    """Return a list of error messages for one appointment row."""
    errors = []

    appt_id = row.get("appointment_id", "").strip()
    if not appt_id:
        errors.append("Missing appointment_id")
    elif appt_id in seen_ids:
        errors.append(f"Duplicate appointment_id {appt_id}")

    if not PATIENT_REF_PATTERN.match(row.get("patient_ref", "").strip()):
        errors.append("patient_ref must look like P-12345")

    if row.get("provider_id", "").strip() not in VALID_PROVIDERS:
        errors.append(f"Unknown provider_id {row.get('provider_id')}")

    if row.get("status", "").strip() not in VALID_STATUSES:
        errors.append(f"Invalid status {row.get('status')}")

    try:
        duration = int(row.get("duration_min", ""))
    except ValueError:
        duration = None
        errors.append("duration_min must be a whole number")
    else:
        if duration not in VALID_DURATIONS:
            errors.append(f"duration_min {duration} is not allowed")

    try:
        start = datetime.strptime(
            f"{row.get('date', '')} {row.get('start_time', '')}", "%Y-%m-%d %H:%M"
        )
    except ValueError:
        errors.append("Invalid date or start_time")
    else:
        if start.time() < CLINIC_OPEN:
            errors.append("Starts before clinic opens (08:00)")
        if duration in VALID_DURATIONS:
            end = start + timedelta(minutes=duration)
            if end.time() > CLINIC_CLOSE or end.date() != start.date():
                errors.append("Ends after clinic closes (18:00)")

    return errors


def validate_file(path):
    """Validate every row in the CSV file. Return (valid_count, invalid_rows)."""
    seen_ids = set()
    valid_count = 0
    invalid_rows = []
    with open(path, newline="", encoding="utf-8") as f:
        for line_no, row in enumerate(csv.DictReader(f), start=2):
            errors = validate_row(row, seen_ids)
            seen_ids.add(row.get("appointment_id", "").strip())
            if errors:
                invalid_rows.append((line_no, row.get("appointment_id"), errors))
            else:
                valid_count += 1
    return valid_count, invalid_rows


def main():
    if len(sys.argv) != 2:
        print("Usage: python appointment_validator.py <file.csv>")
        sys.exit(1)
    valid_count, invalid_rows = validate_file(sys.argv[1])
    print(f"Valid appointments:   {valid_count}")
    print(f"Invalid appointments: {len(invalid_rows)}")
    for line_no, appt_id, errors in invalid_rows:
        print(f"  Line {line_no} ({appt_id}): " + "; ".join(errors))


if __name__ == "__main__":
    main()
```

**Reference output:**

```text
Valid appointments:   5
Invalid appointments: 8
  Line 5 (A-1004): patient_ref must look like P-12345
  Line 6 (A-1005): Invalid date or start_time
  Line 7 (A-1006): Starts before clinic opens (08:00)
  Line 8 (A-1007): Unknown provider_id DR-04
  Line 9 (A-1008): duration_min 25 is not allowed
  Line 10 (A-1009): Invalid status Confirmed
  Line 11 (A-1002): Duplicate appointment_id A-1002
  Line 12 (A-1011): Ends after clinic closes (18:00)
```

### Reference tests — `test_appointment_validator.py` (Part D)

```python
import pytest
from appointment_validator import validate_row, validate_file

def make_row(**overrides):
    row = {"appointment_id": "A-1", "patient_ref": "P-12345", "provider_id": "DR-01",
           "date": "2027-01-11", "start_time": "09:00", "duration_min": "30", "status": "Scheduled"}
    row.update(overrides)
    return row

def test_valid_row_has_no_errors():
    assert validate_row(make_row(), set()) == []

def test_duplicate_id_is_flagged():
    assert any("Duplicate" in e for e in validate_row(make_row(), {"A-1"}))

@pytest.mark.parametrize("ref", ["P-1234", "X-12345", "P-123456", ""])
def test_bad_patient_ref(ref):
    assert any("patient_ref" in e for e in validate_row(make_row(patient_ref=ref), set()))

def test_unknown_provider():
    assert any("provider_id" in e for e in validate_row(make_row(provider_id="DR-99"), set()))

def test_invalid_status():
    assert any("status" in e for e in validate_row(make_row(status="Confirmed"), set()))

@pytest.mark.parametrize("dur", ["25", "0", "abc", ""])
def test_bad_duration(dur):
    assert any("duration_min" in e for e in validate_row(make_row(duration_min=dur), set()))

def test_impossible_date():
    assert "Invalid date or start_time" in validate_row(make_row(date="2027-02-30"), set())

def test_before_opening():
    assert any("before clinic opens" in e for e in validate_row(make_row(start_time="07:59"), set()))

def test_starts_exactly_at_opening_is_valid():
    assert validate_row(make_row(start_time="08:00"), set()) == []

def test_ends_exactly_at_close_is_valid():
    assert validate_row(make_row(start_time="17:30", duration_min="30"), set()) == []

def test_ends_after_close():
    assert any("after clinic closes" in e for e in validate_row(make_row(start_time="17:45"), set()))

def test_sample_file_counts():
    valid, invalid = validate_file("appointments.csv")
    assert valid == 5
    assert len(invalid) == 8
```

**Reference result:** `18 passed`

### Reference double-booking logic (Part G1)

```python
from datetime import datetime, timedelta
from itertools import groupby

ACTIVE_STATUSES = {"Scheduled", "Completed"}


def find_double_bookings(rows):
    """Return (appointment_id, clashes_with_id) pairs for overlapping
    appointments with the same provider on the same date."""
    active = []
    for row in rows:
        if row["status"] not in ACTIVE_STATUSES:
            continue
        start = datetime.strptime(f"{row['date']} {row['start_time']}", "%Y-%m-%d %H:%M")
        end = start + timedelta(minutes=int(row["duration_min"]))
        active.append((row["provider_id"], row["date"], start, end, row["appointment_id"]))

    active.sort()
    clashes = []
    for _, group in groupby(active, key=lambda a: (a[0], a[1])):
        latest_end, latest_id = None, None
        for _, _, start, end, appt_id in group:
            if latest_end is not None and start < latest_end:
                clashes.append((appt_id, latest_id))
            if latest_end is None or end > latest_end:
                latest_end, latest_id = end, appt_id
    return clashes
```

### Fixed `average_duration` (Part E)

```python
def average_duration(rows):
    """Return the average duration in minutes, or 0.0 for no rows."""
    if not rows:
        return 0.0
    total = sum(int(row["duration_min"]) for row in rows)
    return total / len(rows)
```

---

*Model names, feature labels and menu locations change regularly. At the time of writing, the current models are Haiku 5.5, Sonnet 5.5 and Opus 5.5. If a menu or label in this guide does not match your screen, ask your trainer.*
