# Peer Audit Report — dena Weekly Report Agent
**Prepared by:** Ellen  
**Subject system:** Mira Raab — dena Weekly Report Agent  
**Date:** 2026-05-27  
**Review basis:** Mira_Data_Processing_Brief (May 2026)

---

## Section 1: System Summary

The dena Weekly Report Agent is a fully automated pipeline that runs on a weekly schedule, retrieving recent news articles about the German Energy Agency and related energy-sector topics from two public sources (NewsAPI and Tagesschau RSS), feeding them to an LLM, and producing a structured German-language briefing delivered as both a text file and an MP3 to a single email recipient. No human reviews or approves the output before delivery. The system is deployed on Railway and relies on three US-based third-party vendors — OpenAI for LLM inference, Resend for email dispatch, and Railway for hosting — meaning personal data crosses the EU border on every run. The operator and the sole recipient are the same person; the system was built as a course project and has no other users or subscribers.

---

## Section 2: Risk Classification

**EU AI Act tier: Minimal risk**

The system does not engage in any practice prohibited under Art. 5, and its energy-sector subject matter does not place it in Annex III(2): the Annex III threshold requires the system to function as a safety component in the *management or operation* of critical infrastructure, which a personal news digest does not meet. No Art. 50 disclosure obligation is currently active, as AI-generated content is delivered only to the operator who built the system; Art. 50(4) would become live if reports were shared publicly.

**Uncertainty:** If the operator uses this briefing in a professional capacity connected to energy-sector decision-making, the Annex III(2) question reopens. The brief asserts a personal/academic context; this should be confirmed before finalising the classification.

**GDPR applicability:** The system processes personal data (recipient email address; names and political opinions of individuals in news articles). The household exemption under Art. 2(2)(c) does not apply to academic or course-project work. GDPR applies in full.

---

## Section 3: Role Map

| Entity | Role | Key obligations |
|---|---|---|
| Mira (operator / developer) | GDPR controller; AI Act deployer | Must establish lawful basis (Art. 6 / Art. 9); maintain records of processing (Art. 30); ensure processor contracts (Art. 28); document transfer mechanisms (Art. 44–49) |
| OpenAI | Data processor | Art. 28 DPA required; must not use API inputs for its own training purposes without separate controller basis |
| Resend | Data processor | Art. 28 DPA required; processes recipient email address and MP3 attachment |
| Railway | Data processor | Art. 28 DPA required; stores recipient email address as environment variable |
| NewsAPI | Data supplier | Supplies public article metadata; not a processor of Mira's personal data |
| Tagesschau RSS | Data supplier | Public feed; not a processor of Mira's personal data |

---

## Section 4: Compliance Findings

---

**Finding 1 — No lawful basis identified (Art. 6 GDPR; Art. 9 GDPR)**  
**Severity: Significant**

**Description:** GDPR Art. 6 requires a documented lawful basis for every processing activity. The brief identifies two categories of personal data in scope — the recipient email address and the names and political positions of individuals mentioned in news articles — but states no legal basis for processing either. Political opinions are special category data under Art. 9, requiring both an Art. 6 basis and one of the Art. 9(2) conditions. The most plausible bases are legitimate interests (Art. 6(1)(f)) for the email address and manifestly public data (Art. 9(2)(e)) for named public officials' political positions — but neither has been asserted or documented. Processing without a lawful basis means every run of the system is currently unlawful under GDPR.

**Recommended action:** Mira should identify and document the intended legal basis for each processing activity. If relying on legitimate interests, a brief Legitimate Interests Assessment (LIA) should be completed. Art. 9(2)(e) should be explicitly cited and documented for political opinion data.

**Escalation needed:** No — this is a documentation and framing task, not a structural redesign.

---

**Finding 2 — No documented transfer mechanism for US-based vendors (Art. 44–49 GDPR)**  
**Severity: Significant**

**Description:** Personal data flows to OpenAI, Resend, and Railway — all US-based — on every run of the system. Post-Schrems II, such transfers require a valid mechanism: an adequacy decision (EU–US Data Privacy Framework), Standard Contractual Clauses embedded in a DPA, or an Art. 49 derogation. The brief acknowledges that data "leaves the EU on every run" but does not identify any transfer mechanism. It is plausible that the vendors' standard terms include DPF certification or SCCs, but this has not been verified or documented by Mira.

**Recommended action:** Mira should check whether OpenAI, Resend, and Railway are certified under the EU–US Data Privacy Framework (the DPF list is publicly searchable) and/or confirm that their standard DPAs include SCCs. Findings should be documented in a transfer impact note.

**Escalation needed:** No — likely resolvable by reviewing existing vendor terms.

---

**Finding 3 — No Art. 28 data processing agreements documented**  
**Severity: Significant**

**Description:** Art. 28 GDPR requires a written contract between the controller and each processor covering the subject matter, duration, nature, and purpose of processing, and the processor's obligations. The brief identifies three processors (OpenAI, Resend, Railway) but does not confirm that DPAs have been reviewed or accepted. A specific risk attaches to OpenAI: if OpenAI were to process API inputs for its own model-training purposes, the relationship would shift from processor to (at minimum) joint controller, materially changing the obligation framework and potentially creating an independent legal basis problem.

**Recommended action:** Mira should confirm and document acceptance of each vendor's DPA. For OpenAI specifically, she should verify the API usage policy's prohibition on training-use of inputs and retain a copy.

**Escalation needed:** No — vendor DPAs are standard commercial terms; review is a documentation task.

---

**Finding 4 — No retention policy defined (Art. 5(1)(e) GDPR)**  
**Severity: Minor**

**Description:** The recipient email address is described as held "for as long as the system is active" — not a defined retention period. Generated reports (.md and .mp3) are saved to a local directory with no stated deletion schedule. Art. 5(1)(e) requires that personal data be kept no longer than necessary for the purpose.

**Recommended action:** Mira should define a maximum retention period for the email address (e.g., deleted when the system is decommissioned, with a note in documentation) and a rolling deletion policy for generated reports (e.g., reports older than 12 months deleted automatically or on a scheduled manual review).

**Escalation needed:** No.

---

**Finding 5 — Art. 50(4) AI Act: latent disclosure obligation if reports are shared**  
**Severity: Minor**

**Description:** Art. 50(4) requires that AI-generated text on matters of public interest carry machine-readable labelling when disseminated to the public. The system generates AI-written text on German energy policy — clearly a matter of public interest. In current deployment this is not triggered because output is delivered only to the operator. However, no guardrail prevents the operator from forwarding or publishing reports. If distribution scope ever widens, the obligation becomes active.

**Recommended action:** Mira should note this obligation in her system documentation and, as a precaution, consider adding a standard footer to generated reports identifying them as AI-generated (e.g., "Dieser Bericht wurde automatisch von einem KI-System erstellt."). This is low-effort and pre-empts the obligation before it becomes active.

**Escalation needed:** No.

---

## Section 5: Overall Recommendation

**Proceed with conditions**

The dena Weekly Report Agent is a minimal-risk system under the EU AI Act and presents no prohibited practices and no Annex III concerns on the facts as presented. However, three significant GDPR gaps mean that the system, as currently documented, operates without a stated lawful basis, without confirmed transfer mechanisms, and without verified processor agreements — each of which makes every run of the pipeline technically unlawful under EU data protection law. None of these gaps requires redesigning the system; all three are documentation and verification tasks that Mira can complete without structural changes. The conditions for continued deployment are: (1) document a lawful basis for each processing activity, including an Art. 9(2)(e) citation for political opinion data; (2) confirm and record transfer mechanisms for OpenAI, Resend, and Railway; and (3) review and retain the Art. 28 DPA for each vendor. The retention and Art. 50(4) findings are minor and can follow on a short timeline.

---

## Section 6: What This Report Is Not

This report is a student peer review prepared for academic purposes as part of a course exercise. It is **not** a legal opinion, a formal GDPR audit, a conformity assessment, or a certification of any kind. The findings and recommendations reflect the reviewer's analysis of a written system brief and do not constitute professional legal advice. The system owner should verify all conclusions with qualified legal counsel before any deployment in an EU context or any EU market placement. This report does not create any professional liability on the part of the reviewer.
