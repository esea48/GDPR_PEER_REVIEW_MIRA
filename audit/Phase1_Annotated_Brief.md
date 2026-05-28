# Phase 1: Annotated Reading — Mira's Data Processing Brief
**Reviewer:** Ellen  
**Date:** 2026-05-27  
**Source document:** Mira_Data_Processing_Brief (dena Weekly Report Agent)

---

## Annotation Key

- `[RISK]` — Element that affects risk tier classification
- `[UNCLEAR]` — Element that needs clarification before forming a view
- `[OBLIGATION]` — Element that triggers a specific GDPR obligation

---

## Annotated Brief

### What the system does

The dena Weekly Report Agent is a **fully automated pipeline that runs every Monday morning without human intervention** `[RISK — automated processing, no human-in-the-loop]`. It scans two German public news sources for articles published in the past seven days that mention the German Energy Agency (dena) or one of five configured topic areas (e.g. energy transition, grid infrastructure). It feeds those articles into a language model, which writes a structured German-language briefing report. That report is converted to audio via text-to-speech, saved as an MP3, and emailed to a single recipient. **No human reviews or approves the output before delivery** `[RISK — reinforces full automation]`.

---

### What personal data the system processes

**1. Recipient email address (RECIPIENT_EMAIL)**  
A single email address configured by the operator as an environment variable. It is used to deliver the weekly briefing via email and is **held in the runtime environment for as long as the system is active** `[UNCLEAR — no defined retention period; what happens on decommission?]` `[OBLIGATION — Art. 5(1)(e) storage limitation]`.

**2. Names and identifying information of individuals mentioned in news articles**  
Public news articles routinely name politicians, executives, public officials, and other identifiable individuals. These articles — including the names and statements they contain — are **passed to a third-party language model API for summarization** `[UNCLEAR — does OpenAI's DPA cover this? Does OpenAI use inputs for model training?]` `[OBLIGATION — Art. 28 processor contract required]`. The resulting briefing reproduces summaries of those articles, including the names that appeared in them. The individuals concerned are **public figures** `[UNCLEAR — GDPR has no blanket public-figure exemption; what legal basis applies here?]`; the source material is published journalism. Articles about energy policy regularly include **political opinions and positions of named officials** `[RISK — political opinions are special category data under Art. 9]` `[OBLIGATION — Art. 9 heightened protection may apply]`.

**What is not personal data in this system:**
- API credentials (OpenAI, NewsAPI, Resend keys) — technical secrets, not personal data
- Article metadata in isolation (headlines, URLs, publication dates)
- The report structure template (Zusammenfassung, Kernthemen, Trends, Risiken, Ausblick)

---

### Where the data comes from

| Data | Source |
|---|---|
| Recipient email address | Operator-configured environment variable |
| News article content (headlines, summaries) | NewsAPI — keyword query, 7-day rolling window |
| News article content (headlines, summaries) | Tagesschau public RSS feed — keyword filter |
| Topic and keyword configuration | industries.yaml file maintained by the developer |

---

### What the data is used for

| Purpose | Data involved |
|---|---|
| Delivering the weekly briefing to the recipient | Recipient email address |
| Generating a structured news summary via LLM | Article content, including names of individuals mentioned |
| Storing reports for later reference and trend review `[UNCLEAR — stored where exactly? Laptop or Railway server?]` `[OBLIGATION — Art. 5(1)(e) retention policy needed]` | Generated report files (.md and .mp3), saved to a local reports/ directory |

---

### Who processes the data

| Entity | What they do |
|---|---|
| Developer / Operator | Builds, configures, and runs the full pipeline; is also the sole recipient `[RISK — operator = recipient; possible household exemption question]` |
| OpenAI API | Receives article text and generates the briefing via LLM inference `[OBLIGATION — Art. 28 DPA required]` |
| Resend API | Receives the recipient email address and MP3 attachment; dispatches the email `[OBLIGATION — Art. 28 DPA required]` |
| Railway | Hosts the runtime environment; stores environment variables including the recipient email address `[OBLIGATION — Art. 28 DPA required]` |
| NewsAPI | Supplies public article metadata in response to keyword queries |
| Tagesschau RSS | Supplies a public RSS feed filtered by keyword |

---

### Where the data is stored and processed

| Data | Location |
|---|---|
| Recipient email address | Railway runtime environment — US-based infrastructure `[RISK + OBLIGATION — international transfer, Art. 44–49]` |
| Article content during LLM processing | OpenAI API servers — US-based `[RISK + OBLIGATION — international transfer, Art. 44–49]` |
| Email dispatch (recipient address + attachment) | Resend API servers — US-based `[RISK + OBLIGATION — international transfer, Art. 44–49]` |
| Generated reports (.md and .mp3 files) | Local reports/ directory on the operator's machine / deployment environment `[UNCLEAR — which environment exactly?]` |

**All three active vendors — OpenAI, Resend, and Railway — are based in the United States. Data therefore leaves the EU on every run of the system** `[RISK — systematic cross-border transfer with no transfer mechanism mentioned]`.

---

### Does the system make decisions that affect people?

No. The output is an informational text and audio summary for the operator's personal use. The system produces no score, no ranking, no flag, and no recommendation that determines or influences any outcome for any identifiable individual. The recipient reads the report and acts on their own judgment. `[UNCLEAR — mitigates automated decision-making concern under Art. 22, but does not address Art. 9 or transfer risks]`

---

### Current scale and deployment context

The system currently operates as **a personal productivity tool with one operator who is also the sole recipient** `[RISK — small scale lowers tier, but "course project" context raises the question of whether the household exemption applies at all]`. It is deployed on Railway and runs on a fixed weekly schedule. There are no other users, no customer-facing interface, and no external subscribers. The operator built and maintains the system individually as a course project.

---

## Obligation Summary Table

| Obligation | Article | Trigger in the brief |
|---|---|---|
| Lawful basis for processing | Art. 6 | Processing of email address and article content — **no legal basis stated anywhere in the brief** |
| Special category data | Art. 9 | "Political opinions and positions of named officials" passed to LLM |
| Data processor contracts | Art. 28 | OpenAI, Resend, and Railway all process personal data on the operator's behalf |
| International transfers | Art. 44–49 | All three vendors are US-based; no SCCs or transfer mechanism mentioned |
| Storage limitation | Art. 5(1)(e) | No retention policy defined for email address or generated reports |
| DPIA consideration | Art. 35 | Automated processing + potential special category data |

---

## Key Observation

Mira's brief is well-structured and transparent about data flows. However, it describes **what** the system does without addressing **why it is lawful to do it**. The absence of any stated legal basis under Art. 6 (and potentially Art. 9) is the central gap the peer review report will need to address.
