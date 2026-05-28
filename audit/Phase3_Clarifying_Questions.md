# Phase 3: Clarifying Questions Log — Mira's dena Weekly Report Agent
**Reviewer:** Ellen  
**Date:** 2026-05-27

---

## Purpose of This Log

Before finalising any audit, a reviewer must document what information was missing, why it matters, and what assumptions are carrying the analysis in its absence. These questions would be put to Mira before submitting the final report.

---

## Question 1: What legal basis under Art. 6 (and Art. 9) is Mira relying on?

**What I need to know:**  
The brief describes two categories of personal data — the recipient email address and the names/political opinions of individuals mentioned in news articles — but never states a lawful basis for processing either. Under GDPR Art. 6, every processing activity requires a legal basis (consent, contract, legitimate interests, legal obligation, vital interests, or public task). Where political opinions are involved, Art. 9 applies an additional layer requiring one of ten specific bases.

**Why it matters:**  
This is the most fundamental gap in the brief. Without a legal basis, the entire system is unlawful regardless of how well everything else is handled. The answer also shapes which other obligations apply — for example, legitimate interests (Art. 6(1)(f)) requires a balancing test and may require a Legitimate Interests Assessment (LIA); consent requires a withdrawal mechanism.

For Art. 9, the most plausible basis would be that the political opinions are "manifestly made public" by the individuals themselves (Art. 9(2)(e)) — but that still needs to be confirmed and documented.

**Provisional assumption:**  
Mira is relying on legitimate interests (Art. 6(1)(f)) for the recipient email (operator = recipient, so the interest is essentially self-directed) and on Art. 9(2)(e) (manifestly public data) for political opinions of public officials quoted in published journalism. These are defensible but unconfirmed, and no LIA has been documented.

---

## Question 2: What data processing agreements (DPAs) are in place with OpenAI, Resend, and Railway?

**What I need to know:**  
All three vendors receive personal data and therefore act as data processors under Art. 4(8) GDPR. Art. 28 requires a written contract between the controller (Mira) and each processor specifying the subject matter, duration, nature, and purpose of processing, the type of personal data and categories of data subjects, and the obligations and rights of the controller.

Specifically for OpenAI: I need to know whether the API terms include a prohibition on using customer inputs for model training. If OpenAI trains on submitted data, the relationship may not be purely processor-to-controller — it could involve OpenAI acting as a joint controller or an independent controller for its own purposes, which changes the legal framework entirely.

**Why it matters:**  
Missing Art. 28 DPAs are a direct compliance failure. The OpenAI training question is also a risk-tier question: if inputs are used for training, the individuals named in articles have their data processed for a secondary purpose they were never informed of, which is a materially different risk profile.

**Provisional assumption:**  
Railway and Resend offer standard DPAs as part of their business terms (this is common for infrastructure and email-delivery providers). OpenAI's API terms, as of the brief's date, include a data processing addendum that prohibits using API inputs for training by default. I am assuming Mira has accepted these terms but has not actively reviewed or documented them.

---

## Question 3: What transfer mechanisms cover the flow of personal data to US-based vendors?

**What I need to know:**  
Post-Schrems II, transfers of personal data from the EU to the US require a valid transfer mechanism under Art. 44–49 GDPR. The available mechanisms are: adequacy decision (the EU–US Data Privacy Framework, active since July 2023), Standard Contractual Clauses (SCCs), Binding Corporate Rules, or derogations under Art. 49. I need to know whether OpenAI, Resend, and Railway are certified under the EU–US Data Privacy Framework, or whether Mira is relying on SCCs embedded in their DPAs.

**Why it matters:**  
If no transfer mechanism is in place, every run of the system constitutes an unlawful international transfer — a serious violation that could attract supervisory authority attention even for a small-scale system. The answer also determines how much remediation work is needed: if the vendors are DPF-certified, the transfer is already covered; if not, SCCs must be identified and documented.

**Provisional assumption:**  
OpenAI, Resend, and Railway are all large US-based providers who are likely certified under the EU–US Data Privacy Framework or include SCCs in their standard DPAs. I am provisionally assuming the transfer mechanism exists at the vendor level but has not been verified or documented by Mira.

---

## Question 4: What are the retention periods for the recipient email address and the generated reports?

**What I need to know:**  
GDPR Art. 5(1)(e) requires that personal data be kept in a form that permits identification of data subjects for no longer than is necessary for the purposes for which it is processed (storage limitation). The brief states the email address is held "for as long as the system is active" — which is not a defined retention period. The generated reports (.md and .mp3) contain summaries of named individuals and are saved to a local directory with no mention of deletion policy.

**Why it matters:**  
Indefinite retention is a compliance failure under Art. 5(1)(e). It also matters practically: if the reports accumulate over months or years, the corpus of named individuals and their associated political positions grows. This may affect the proportionality analysis, particularly if the reports are ever accessed for purposes beyond the original weekly briefing.

**Provisional assumption:**  
No formal retention policy has been defined. The email address persists as long as the system is deployed. Reports accumulate indefinitely. These are gaps that need to be remediated by defining a maximum retention period and a deletion procedure.

---

## Question 5: Is the operator acting in a purely personal capacity, or does this system serve any professional or organisational function?

**What I need to know:**  
The brief describes the system as a "personal productivity tool" and a "course project" — which, if accurate, would bring it close to the household exemption under GDPR Art. 2(2)(c), which excludes purely personal or household activities from the regulation's scope. However, the system processes data about named public officials and sends a structured briefing on German energy policy — which could equally describe a professional intelligence product. I need to know: is the operator a student acting entirely outside any professional role, or do they work in (or study for a career in) the energy sector, policy, or a related field?

**Why it matters for AI Act classification:**  
This was the key Annex III uncertainty from Phase 2. If the operator uses this briefing in a professional capacity that touches energy infrastructure decision-making — even informally — the Annex III(2) question reopens. A tool that informs professional decisions in the energy sector is meaningfully different from a personal news digest.

**Why it matters for GDPR:**  
If the household exemption applies, GDPR obligations fall away almost entirely. If it does not apply — because the system has any professional dimension — all the obligations identified in Phase 1 are live.

**Provisional assumption:**  
The system is a genuine course project for academic assessment, with no current professional deployment. The household exemption does not apply (academic work is not a purely household activity), but the system operates at the very lowest end of the commercial/professional risk spectrum. GDPR applies, but scale and impact are minimal.

---

## Summary Table

| # | Question | Drives | Provisional Assumption |
|---|---|---|---|
| 1 | What legal basis under Art. 6 and Art. 9? | Core lawfulness; LIA requirement; Art. 9 compliance | Legitimate interests (Art. 6(1)(f)) + manifestly public data (Art. 9(2)(e)); undocumented |
| 2 | Are Art. 28 DPAs in place? Does OpenAI train on inputs? | Processor chain compliance; possible joint-controller risk | Standard vendor DPAs exist but unreviewed; OpenAI API terms prohibit training use by default |
| 3 | What transfer mechanisms cover US vendors? | Art. 44–49 lawfulness of every system run | DPF certification or SCCs likely exist at vendor level; not verified by Mira |
| 4 | What are the retention periods? | Art. 5(1)(e) storage limitation compliance | No retention policy defined; reports accumulate indefinitely |
| 5 | Is the operator acting personally or professionally? | Household exemption scope; Annex III(2) re-evaluation | Genuine course project; GDPR applies; not close to Annex III |
