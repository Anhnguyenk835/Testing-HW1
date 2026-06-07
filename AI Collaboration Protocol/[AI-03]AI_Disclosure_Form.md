# AI Use Disclosure Form
**FIT@HCMUS · CS423 / CSC13003 – Software Testing (AI-augmented · 2026)**
**AI POLICY · TEMPLATES — 2026 v1.0**

> Attach to assignments where AI was used in any permitted capacity.

---

## 1. Course & Student Info

| Field | Value |
|-------|-------|
| Course: | CS423 / CSC13003 – Software Testing |
| Assignment ID: | HW01-AI |
| Assignment Title: | HW01 – QA/QC Jobs · 20 Defects · Test a Physical Product |
| AI Use Category (1–5): | Category **4** – AI-Assisted Production |
| Date: | 07/06/2026 |
| Student name: | Nguyễn Tuấn Anh |
| Student ID: | 23127152 |

---

## 2. Disclosure Questions

### 1. AI tool(s) used

- **Manus AI Agent (Lite)** — used for Requirements 1 and 2 (job market research and software defects research)
- **ChatGPT** - used for suggesting test case of requirement 3
- **Claude** - used for suggesting QA/QC mindmap
---

### 2. Stage(s) of the assignment where AI was used
- [ ] brainstorming
- [x] outlining
- [x] drafting 
- [x] feedback
- [x] revision
- [ ] coding
- [x] data analysis
- [ ] visual design
- [x] other Structured report generation (table formatting, heading hierarchy)

**Details:**
AI was used in the *drafting* stage to generate the initial structured output for Requirements 1, 2 and 3. It was NOT used for brainstorming (the assignment was clearly specified), for coding (no code was required), or for visual design. After AI output was received, the student independently revised, verified, and supplemented all content.

---

### 3. Main prompts given to AI (2–3 most impactful, verbatim)

> Full prompt log with timestamps is in `prompt_log.md` (Appendix A).

**Prompt 1 (Requirement 1 — Job Market Summary Table):**
```
Find 10 QA/QC job postings PUBLISHED WITHIN 60 DAYS of the submission date on any
platform (linkedin, ITViec, TopDev, ...). Location in Vietnam.

* Mandatory: ≥ 3 positions REQUIRING AI/LLM/automation-AI skills.
* Each posting: link, job description, required skills, salary.
* Write 1–2 sentences of "AI Impact Analysis" per posting.

Give me the table for all the job including link of job posting, job description,
required skills, salary (unknown if not mentioned), and AI Impact Analysis.
```

**Prompt 2 (Requirement 1 — Per-Posting Detail Reports):**
```
now write report for each job post, each include these information:
- Screenshot (placeholder)
- job description
- required skills
- salary
- AI Impact Analysis
```

**Prompt 3 (Requirement 2 — 20 Software Defects):**
```
Requirement 2 – 20 Software Defects 2022–2026 (20 pts)
Find 20 software defects publicized between 2022 and 2026.
* Mandatory: ≥ 5 defects related to AI/LLM (hallucination, prompt injection, bias).
* Each defect: source link, description, severity, consequences, solution,
  AI Bias/Hallucination Identified,...
* Find 1 place where the AI is biased or hallucinates when explaining the defect.
  Clarification: this applies to EVERY defect — each of the 20 entries must include
  1 identified instance of AI bias or hallucination (20 instances total).
Write the report and output the docx file for findings. The structure: Heading 1 for
Requirement title, Heading 2 for 2.1 Finding Summary and 2.2 Finding Details,
Heading 3 for each of the 20 defects (2.2.1 through 2.2.20).
```

---

### 4. Specific parts of the work AI contributed to

| Assignment Section | AI Contribution | Student Contribution |
|--------------------|----------------|---------------------|
| **Req 1 — Job Market Table** (Summary) | Generated initial 10-row table with job titles, companies, salaries, required skills, AI Impact Analysis | Verified all entries against live platform pages; replaced generic AI Impact Analysis for non-AI roles (jobs 6–10) |
| **Req 1 — Job Posting Screenshots** | **None — AI cannot produce screenshots** | Took all 10 screenshots manually while logged in (username visible) |
| **Req 1 — Per-Posting Detail Sections** | Generated job description and required-skills text (accurate, matched live postings) | Replaced placeholder screenshots with actual platform screenshots |
| **Req 2 — Defects Summary Table** | Generated full 20-row table with defect IDs, years, severity, AI/LLM flags | Verified CVE numbers and dates; corrected Defect 18 source date |
| **Req 2 — Defect Detail Entries** | Generated source links, descriptions, severity, consequences, solutions for all 20 | Verified all 20 source links; replaced speculative "AI Bias/Hallucination Identified" with actually observed hallucinations per defect |
| **Req 3 — Test Cases TC01–TC10** | No AI used for TC01–TC10 (written manually based on product knowledge) | Written entirely by student |
| **Req 3 — Edge Cases TC11–TC15** | **None — AI was prompted and confirmed it could NOT generate these** (screenshot evidence attached) | Written entirely by student |
| **Device Photo** | None | Taken by student (device + student ID card in same frame) |
| **Execution Videos** | None | Recorded manually |
| **AI Critique** | None | Written manually |
| **AI Audit Report** | None | Written manually |
| **Prompt Log** | None | Recorded manually |

---

### 5. How I reviewed, verified, or corrected AI output

**For Requirement 1 (Job Market):**
- Opened each job posting link and confirmed: (a) job still active, (b) publication date within 60 days, (c) salary and required skills match AI output.
- Navigated to each platform while logged in and took screenshots showing username.
- Cross-referenced AI Impact Analysis against the job description to verify specificity; rewrote generic entries.

**For Requirement 2 (Software Defects):**
- Verified CVE-numbered defects (1, 2, 3, 5, 7, 9, 20) against `cve.org` and `CISA KEV Catalog`.
- For non-CVE defects (4, 6, 10–19), verified primary sources: Nature article (Defect 10), Reuters (Defect 19), CrowdStrike blog (Defect 20), ACLU-MN (Defect 15).
- For the "AI Bias/Hallucination Identified" field: independently prompted a separate AI session with "Explain [defect name]" and documented the first observable hallucination or factual error in the AI's response, replacing all speculative "AI might..." statements.
- Flagged and corrected Defect 18 source (The Verge 2021 article predates the 2022 scope) with a note on continued 2022 impact.

**For Requirement 3 (Physical Product):**
- No AI was used; all test cases, execution, and edge-case rationale are original student work.
- AI was deliberately prompted (screenshot attached) to confirm it could not generate TC11–TC15.

---

### 6. Citation (if required by course style guide):
- **Manus AI Agent**
- **ChatGPT**

---

## 3. Statement of Honesty

By signing below, I confirm that the disclosure above is accurate and complete. I understand that undisclosed or false disclosure of AI use is treated as academic misconduct and may result in a 0 grade for the assignment and disciplinary referral.

### Signature
| Field | Value |
|-------|-------|
| Student name (printed): | Nguyễn Tuấn Anh |
| Student ID: | 23127152 |
| Class / Cohort: | CSC13003 – 2026 |
| Course: | CS423 / CSC13003 – Software Testing |
| Instructor: | Dr. Lam Quang Vu / Dr. Tran Duy Hoang / MSc. Tran Thi Bich Hanh / MSc. Truong Phuoc Loc / MSc. Ho Tuan Thanh |
| Date: | 07/06/2026 |
| Signature: | Nguyen Tuan Anh |


### References

- Kharbach, M. (2026). *AI Use Policy Templates for Higher Education*. CC BY-NC-SA 4.0.
- ISTQB Foundation Level Syllabus (latest version).
- Hardman, P. (2025). *A Post-AI Learning Taxonomy*.
- Fuster Rabella, M. (2025). *OECD Education Working Paper No. 338*.
- Perkins, M., Roe, J., & Furze, L. (2025). *AI Assessment Scale*.
- Anthropic (2025). *Building reliable AI test agents* — engineering blog.
- DeepEval & Promptfoo documentation — testing frameworks for LLM systems.
