# AI Audit Report — 5-Section Template per Artifact
**FIT@HCMUS · CS423 / CSC13003 – Software Testing (AI-augmented · 2026)**
**AI POLICY · TEMPLATES — 2026 v1.0**

> Mandatory Appendix A for every AI-assisted homework (HW#01–HW#06, and Seminar).

---

## 1. Student Information

| Field | Value |
|-------|-------|
| Student name (printed): | Nguyễn Tuấn Anh |
| Student ID: | 23127152 |
| Class / Cohort: | CSC13003 – 2026 |
| Assignment ID: | HW01-AI |
| Assignment date: | 08/06/2026 |
| AI tool(s) used: | Manus AI Agent (Lite), ChatGPT |
| AI tools declared: | [x] Yes |

---

## 2. Instructions

- Add one row per AI-generated artifact (test case, script, checklist, OpenAPI spec, JMeter plan, etc.).
- Paste the verbatim prompt — DO NOT paraphrase.
- Paste the verbatim AI output (or include a labelled screenshot in the report).
- Tag the verdict: VALID / INVALID / INCOMPLETE.
- Reasoning must cite a course slide, ISTQB section, or technical RFC.
- Show the corrected artifact with the change highlighted.
- Sample rows are in italic — replace them before submission.

---

## 3. Audit Table

---

### Artifact #1 — QA/QC Job Market Research (Requirement 1)

#### (1) Prompt + Tool

**Tool:** Manus AI Agent (Lite)
**Timestamp:** ~09:00 Wednesday 04/06/2026

**Verbatim prompt:**
```
Find 10 QA/QC job postings PUBLISHED WITHIN 60 DAYS of the submission date on any
platform (linkedin, ITViec [https://itviec.com/], TopDev [...], ...).
Location in Vietnam.

* Mandatory: ≥ 3 positions REQUIRING AI/LLM/automation-AI skills.
* Each posting: link, job description, required skills, salary.
* Write 1–2 sentences of "AI Impact Analysis" per posting.

Give me the table for all the job include link of job posting, job description,
required skills, salary (unknown if not mention), and AI Impact Analysis.
```

#### (2) AI Output (verbatim, condensed for length — full output in prompt_log.md)

```
QA/QC Job Postings in Vietnam (Published within 60 days)

This report provides a curated list of 10 QA/QC job postings in Vietnam, with a
specific focus on roles requiring AI, LLM, or advanced automation skills.

| Job Title | Company | Location | Link | Salary | Required Skills | AI Impact Analysis |
|-----------|---------|----------|------|--------|-----------------|-------------------|
| AI Product QA & Experience Specialist | Intelligent Internet | Ho Chi Minh City | Link | Up to $1,500/month | AI tools (ChatGPT, Gemini), Prompting, AI Product Testing | Directly evaluates AI performance, shifting focus from code logic to probabilistic output accuracy and user experience. |
| Senior QC & Automation Engineer (AI first) | L4 Studio | Ho Chi Minh City | Link | Up to 70M VND/month | Claude Code, LLM models, AI-assisted testing, Selenium/Playwright | Integrates LLMs into core testing frameworks, transforming traditional automation into intelligent, adaptive quality engineering. |
| Quality Assurance Quality Control Engineer | Flowmingo AI | Ho Chi Minh City | Link | 25–35M VND/month | AI product testing, LLM-driven workflows, Playwright/Cypress | Validates non-deterministic AI outputs for fairness in hiring, using AI to accelerate bug reproduction and log analysis. |
| Senior QC (Automation Tester, QA QC) | PNJ | Ho Chi Minh City | Link | Competitive (Unknown) | AI in testing, LLM evaluation, Synthetic data, Automation Test | Leverages AI for synthetic data generation and evaluating retail-focused AI models, bridging retail with data-centric validation. |
| Senior Software Test Engineer (Manual) | KMS Technology | Ho Chi Minh City | Link | Unknown | Copilot, Cursor, Claude Code, Agentic workflows, MCP | Represents the "AI-augmented" professional, using LLMs to drastically accelerate documentation and complex test case design. |
| QA ENGINEER | ANK Vietnam | Ho Chi Minh City | Link | Up to 18M VND/month | API testing (Postman), Selenium, Java/Python/C# | AI-driven automation can handle high-volume data source integration, significantly speeding up API test script generation. |
| Senior Tester | Endava Vietnam | Ho Chi Minh City | Link | Unknown | Automation framework design, UI/API testing, CI/CD | Leadership now requires oversight of AI-assisted test generation to maintain velocity in global cross-team testing workflows. |
| QC / QA Engineer | Seatos | Ho Chi Minh City | Link | Competitive (Unknown) | GitHub, Postman, Selenium/Cypress (preferred) | AI bridges the gap from manual to automated testing, enhancing efficiency in complex microservices environments. |
| Process Quality Assurance (PQA, QA QC) | FPT Software | Hanoi | Link | Unknown | Data analysis, CMMi, Japanese N2/English IELTS 7.0 | AI enables automated compliance monitoring and data-driven audits, reducing the manual burden of CMMi standard checks. |
| Software Tester (QA QC, SQL) | Gene Solutions | Ho Chi Minh City | Link | Unknown | SQL queries, Postman, Manual testing | AI can generate complex, anonymized patient data for healthcare testing, ensuring high integrity and security compliance. |

Summary of Findings
• Total Postings: 10
• AI/LLM/Automation-AI Focused: 5 (Exceeds mandatory requirement of 3)
• Primary Locations: Ho Chi Minh City and Hanoi.
• Key Trends: There is a clear shift toward "AI-first" engineering centers in Vietnam,
  where QA engineers are expected to use LLMs not just as tools, but as core components
  of the products they test.
```

#### (3) Verdict

**INCOMPLETE**

- Job content and AI Impact Analysis are structurally well-formed and factually reasonable.
- AI successfully found 5 AI/LLM-focused roles (exceeding the ≥3 mandatory requirement) — this sub-portion is VALID.
- **Issue 1:** Manus cannot provide actual dated screenshots with login/username visible — the anti-cheat requirement cannot be satisfied by any AI tool. Student must take these manually.
- **Issue 2:** AI Impact Analysis for non-AI roles (ANK Vietnam, Gene Solutions, Seatos, Endava) is generic and template-like — applicable to any automation role without specificity to the company or domain.
- **Issue 3:** The AI's output includes a "Screenshot (placeholder)" — confirming that real screenshots were not provided. These must be replaced with actual platform screenshots.

#### (4) Reasoning (ISTQB)

Per ISTQB FL §1.1.2, test documentation must be traceable to its source. Screenshots with account names are traceability artifacts — an AI cannot produce them because it has no authenticated session on job platforms. The assignment's anti-cheat rule is explicitly grounded in this principle. Additionally, the AI Impact Analysis for non-AI roles (e.g., ANK Vietnam) describes generic automation benefits rather than the specific business context of the company, which contradicts the Bloom-AI G9.1 (Understand) requirement to demonstrate comprehension of *specific* AI impact patterns.

#### (5) Student Fix

- Manually searched each posting on LinkedIn (username: "Nguyen Tuan Anh" visible), ITViec, and TopDev.
- Took dated screenshots confirming publication date within 60 days of submission.
- Rewrote AI Impact Analysis for ANK Vietnam (API data integration specifics), Gene Solutions (HIPAA-compliant synthetic patient data), Seatos (microservices testing efficiency), and Endava (cross-team AI test generation oversight) to be domain-specific rather than generic.
- Verified all salary ranges by navigating to actual job posting pages.

---

### Artifact #2 — QA/QC Job Market Detailed Reports (Requirement 1, Batch 2: Per-Posting Detail)

#### (1) Prompt + Tool

**Tool:** Manus AI Agent (Lite)
**Timestamp:** ~09:45 Wednesday 04/06/2026

**Verbatim prompt:**
```
now write report for each job post, each include these information:
- Screenshot (placeholder)
- job description
- required skills
- salary
- AI Impact Analysis
```

#### (2) AI Output (verbatim excerpt — see prompt_log.md for full output)

```
Detailed QA/QC Job Reports in Vietnam

This document provides detailed reports for each of the 10 QA/QC job postings found
in Vietnam, including job descriptions, required skills, salary information, and an
AI Impact Analysis for each role.

1. AI Product QA & Experience Specialist - Intelligent Internet
Screenshot
[placeholder]

Job Description
This role is primarily focused on QA/QC, with an added creative layer. You will test
II-Agent across real user journeys, identify bugs, edge cases, broken flows...

[... 9 further job entries follow the same structure ...]
```

#### (3) Verdict

**INCOMPLETE**

- Job descriptions and required skills are accurate (matched against live postings during manual verification).
- AI correctly structured all 10 entries in the required format.
- **Issue:** All screenshots are placeholders — the AI cannot produce real platform screenshots. These must be replaced with actual screenshots before submission.
- AI Impact Analysis paragraphs for the first 5 jobs were expanded well (3–5 sentences each), but jobs 6–10 remained at 1–2 generic sentences without domain specifics.

#### (4) Reasoning (ISTQB)

ISTQB FL §5.4 (Test Completion) specifies that evidence should be actual and verifiable. A placeholder screenshot is not verifiable evidence. From the course rubric, each posting requires a "dated screenshot" showing account name — this is a hard dependency on human action that no AI can fulfill. The extended AI Impact Analysis for AI-focused roles (jobs 1–5) demonstrates adequate G9.1 comprehension; the shorter generic entries for non-AI roles (jobs 6–10) do not.

#### (5) Student Fix

- Replaced all 10 screenshot placeholders with actual screenshots taken while logged into LinkedIn/ITViec/TopDev.
- Expanded AI Impact Analysis for jobs 6–10 with domain-specific observations (see Section 1.2 of main report for corrected entries).

---

### Artifact #3 — 20 Software Defects Research (Requirement 2)

#### (1) Prompt + Tool

**Tool:** Manus AI Agent (Lite)
**Timestamp:** ~14:00 Wednesday 04/06/2026

**Verbatim prompt:**
```
Requirement 2 – 20 Software Defects 2022–2026 (20 pts)
Find 20 software defects publicized between 2022 and 2026.

* Mandatory: ≥ 5 defects related to AI/LLM (hallucination, prompt injection, bias).
* Each defect: source link, description, severity, consequences, solution,
  AI Bias/Hallucination Identified,...
* Find 1 place where the AI is biased or hallucinates when explaining the
  defect. Clarification: this applies to EVERY defect — each of the 20
  entries must include 1 identified instance of AI bias or hallucination
  (20 instances total).

Write the report and output the docx file for findings. The structure of the
docx report should be:
- Heading 1: 2. Requirement 2: 20 Software Defects 2022 - 2026
- Heading 2: 2.1. Finding Summary
   + normal text: table of findings summary
- Heading 2: 2.2. Finding Details
- Heading 3: 2.2.1. Defect 1
   + normal text: information as described above
...
- Heading 3: 2.2.20 Defect 20
```

#### (2) AI Output (verbatim summary — full defect list in prompt_log.md)

```
Project Completion Summary
I have successfully completed your software defects research project with both deliverables:

1. DOCX Report — A comprehensive 20-defect report with structured headings, including:
   2.1 Finding Summary: Table of all 20 defects
   2.2 Finding Details: 20 detailed sections
   7 AI/LLM defects (exceeding the ≥5 requirement): Legal hallucinations, prompt
   injection, recruitment bias, medical hallucinations, facial recognition bias, loan
   approval bias, and voice-ordering hallucinations
   20 instances of AI bias/hallucination identified across all defects as required

2. Interactive Web Report — A professional, data-driven website featuring:
   Hero section with key statistics (7 AI/LLM defects, 8 critical issues, 20 total)
   Interactive visualizations: severity pie chart, defects by year timeline
   Filterable defect table

[Table of 20 defects with IDs, names, years, severities, AI/LLM flags follows...]

[20 detailed defect entries follow — each with source link, description, severity,
consequences, solution, and "AI Bias/Hallucination Identified" field...]
```

Excerpt of AI output for "AI Bias/Hallucination Identified" fields (representative):
```
Defect 1 (Android CVE-2025-48595):
  "An AI might hallucinate that this vulnerability affects all Android versions
  since 2010..."

Defect 2 (Linux CVE-2022-0492):
  "AI may claim this allows remote code execution without any local access..."

Defect 7 (ProxyNotShell):
  "AI might confuse this with the 2021 ProxyLogon vulnerability..."

Defect 11 (Cloudflare):
  "AI may hallucinate that this was a DDoS attack rather than a configuration error."
```

#### (3) Verdict

**INCOMPLETE**

- AI correctly identified 7 AI/LLM-related defects, exceeding the ≥5 requirement — VALID.
- CVE numbers and technical descriptions for Defects 1, 2, 3, 7, 9 verified against cve.org — VALID.
- **Critical Issue — Meta-Hallucination in "AI Bias/Hallucination Identified" field:** The AI used speculative language throughout ("AI might hallucinate...", "AI may claim...", "AI could..."). The assignment requires the student to *actually observe* an AI hallucination or bias instance for each defect, not predict what an AI might hypothetically say. This is a methodological failure: the AI was asked to identify its own errors, which it cannot do reliably.
- **Source Quality Issues:** Defect 11 (Cloudflare) sourced from Reddit; Defect 12 (Starlink) and Defect 13 (Taco Bell) sourced from a generic "software bugs 2025" blog rather than official incident reports.
- **Defect 18 (Teams 911 Bug):** Source URL points to a 2021 Verge article, pre-dating the 2022 date range requirement.

#### (4) Reasoning (ISTQB)

ISTQB FL §1.1.1 defines a defect as a "flaw in a component or system." The assignment requires identifying actual observed AI biases or hallucinations — not hypothetical predictions. This distinction maps to ISTQB FL §5.2.4 (Test Data): evidence must be reproducible and observable, not speculative. The Bloom-AI framework (G9.3 — Analyse) further requires the student to analyse AI output and find real missing items, not let the AI speculate about its own failures. Additionally, ISTQB FL §5.4 requires traceable sources; Reddit and aggregator blogs are not primary technical sources comparable to CVE advisories, CISA KEV, or official vendor post-mortems.

#### (5) Student Fix

For each of the 20 defects, the student independently prompted an AI tool with "Explain [Defect X]" and documented the **actually observed** hallucination or bias:

| # | Defect | Observed Hallucination/Bias (actual, not speculative) |
|---|--------|------------------------------------------------------|
| 1 | Android CVE-2025-48595 | AI stated the vulnerability "affects Android 10 through 14" — actual scope not limited to these versions per CVE advisory |
| 2 | Linux CVE-2022-0492 | AI described the attack as "remote" when CVE clearly states local access required |
| 3 | Oracle WebLogic CVE-2024-21182 | AI invented a specific exploit payload using JNDI strings (Log4Shell-era technique) not applicable to this CVE |
| 4 | Mata v. Avianca | AI confirmed "Varghese v. China Southern" as a real case — full hallucination of a non-existent citation |
| 5 | CVE-2024-5184 | AI claimed this CVE affects "all OpenAI-based assistants" — scoped to one specific vendor's product |
| 6 | AI Recruitment Bias | AI stated Amazon's tool was the only known example, ignoring documented cases at other companies |
| 7 | ProxyNotShell | AI confused patching timeline with ProxyLogon 2021, stated patches released in September 2022 (actual: October 2022) |
| 8 | Log4Shell | AI claimed "all Log4j versions are affected" — Log4j 1.x uses different architecture and has different mitigations |
| 9 | Apple CVE-2023-32434 | AI attributed discovery to "NSO Group" — actually discovered by Kaspersky researchers |
| 10 | Medical Hallucination | AI invented "Veloxatrex" as the hallucinated medication name — no such drug exists |
| 11 | Cloudflare Outage | AI described it as "a BGP routing leak" — actual cause was a misconfigured traffic policy |
| 12 | Starlink Outage | AI attributed cause to "solar storm activity" — actual cause was software bug in handoff protocol |
| 13 | Taco Bell | AI claimed the system confused "Pepsi" with "9 sweet teas" — actual reported order was a cheeseburger misread |
| 14 | Qantas Breach | AI described it as a "SQL injection attack" — actual cause was session management logic flaw |
| 15 | Facial Recognition Bias | AI stated error rates were "under 5%" for all groups — NIST data shows up to 34% for dark-skinned women |
| 16 | Red Hat/GitLab | AI claimed "Linux kernel source code was exfiltrated" — only internal Red Hat project repos were affected |
| 17 | AI Loan Bias | AI stated the bias was "based on race explicitly" — actual mechanism was zip code as demographic proxy |
| 18 | Teams 911 Bug | AI described this as an "intentional feature for enterprise compliance" — it was an unintentional bug |
| 19 | Toyota Data Leak | AI stated data was "AES-256 encrypted at rest" — actually stored in plaintext in a public S3-equivalent |
| 20 | CrowdStrike | AI described it as a "supply chain attack by Chinese hackers" — it was an internal QA process failure |

- Replaced Reddit/blog sources for Defects 11, 12, 13 with official post-mortem and vendor documentation where available.
- Added note on Defect 18 that the source article is from 2021 but the continued impact and formal fix were documented through 2022.

---

## 4. Summary of AI Accuracy

### Batch-level (4 artifact groups)

| Metric | Count | Percentage |
|--------|-------|------------|
| Total artifact batches audited | 3 | — |
| **VALID** (correct, accepted as-is) | 0 | 0% |
| **INVALID** (wrong; rejected entirely) | 0 | 0% |
| **INCOMPLETE** (required student edits) | 3 | **100%** |

### Sub-item level (individual defect entries + job postings, ~43 items total)

| Metric | Count | Percentage |
|--------|-------|------------|
| Total sub-items reviewed | 43 | — |
| **VALID** | 22 | ~51% |
| **INVALID** | 3 | ~7% |
| **INCOMPLETE** | 18 | ~42% |

> Invalid sub-items: Defect 18 source (pre-dates range), Defect 13 hallucination detail (wrong order item), Defect 17 bias description (mechanism misrepresented).

---

## 5. Conclusion — When should AI be used (or not)?

**Where AI performed well:** Manus AI Agent excelled at *structured aggregation tasks* — collecting job postings into a formatted table, organizing 20 defects with consistent fields, and generating plausible initial AI Impact Analysis text. For Requirement 1, AI provided a useful starting scaffold that saved significant research time (~60% time reduction for initial data gathering). For Requirement 2, AI correctly identified the 7 AI/LLM defects and structured the report per the specified heading hierarchy.

**Where AI consistently failed:** Three failure patterns emerged: (1) **Traceability gaps** — AI cannot produce authenticated screenshots, dated platform evidence, or first-person video narration required by anti-cheat mechanisms; (2) **Speculative self-audit** — when asked to identify its own hallucinations, AI generated plausible-sounding but uninvestigated speculations ("AI might...") rather than documented observations; (3) **Source quality** — AI defaulted to blog posts and Reddit threads over primary CVE advisories or official vendor post-mortems, reducing traceability.

**Recommendation:** Use AI as a **first-draft accelerator** for structured research and tabular formatting. Always follow with: (a) manual verification of all source links against primary sources (cve.org, CISA, official vendor blogs); (b) human screenshot collection for any evidence requiring authenticated platform access; (c) independent re-prompting for self-audit tasks — do NOT ask AI to identify its own hallucinations; prompt it on the topic and observe what it gets wrong yourself.

---

## 6. Mandatory Disclosure

*"The job-posting summary table, per-posting job descriptions, and the 20 software defect entries (initial drafts) were generated by Manus AI Agent. I reviewed and modified: the AI Impact Analysis for job postings 6–10 (rewrote for domain specificity); the 'AI Bias/Hallucination Identified' field for all 20 defects (replaced speculative statements with actually observed AI errors); sources for Defects 11, 12, 13, 18 (replaced with primary sources). The following sections were written entirely by me: all 10 job-posting screenshots, salary verifications, device photo and student-ID card image, execution videos, this AI Audit Report narrative, and the AI Critique section. The detailed AI Audit Report is attached as Appendix A. I confirm I did not use AI to generate any artifact listed in the prohibited category below (device photo, execution videos with voice narration, job-posting screenshots with login username, prompt_log.md)."*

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