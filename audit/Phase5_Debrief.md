# Phase 5: Sync Debrief — dena Weekly Report Agent
**Participants:** Ellen (auditor) · Mira Raab (builder)  
**Format:** Structured peer debrief  
**Date:** 2026-05-28

---

## Step 1: Auditor Presents

**Summary of findings presented:**

- **AI Act tier:** Minimal risk. The system is fully automated but does not meet the Annex III(2) safety-component threshold. No Art. 5 prohibited practices. Art. 50(4) is latent but not currently active.
- **GDPR:** Applies in full. Household exemption does not cover course-project work.
- **Five findings:**
  - F1 (Significant): No lawful basis stated for any processing activity, including Art. 9 special category data (political opinions of named officials).
  - F2 (Significant): No documented transfer mechanism for three US-based processors.
  - F3 (Significant): No Art. 28 DPAs confirmed or retained.
  - F4 (Minor): No retention policy for email address or generated reports.
  - F5 (Minor): Art. 50(4) labelling obligation latent if reports ever shared publicly.
- **Recommendation:** Proceed with conditions — no AI Act blockers, three significant GDPR documentation gaps to close before continued deployment.

---

## Step 2: Builder Responds


**Agreed resolutions from builder response:**

| Finding | Status after response |
|---|---|
| F1 — No lawful basis | Confirmed gap. Mira had not formally identified the basis. Will be documented. |
| F2 — No transfer mechanism | Partially resolved: Mira confirms DPF/DPA coverage exists for all three vendors. Gap is documentation only. Severity downgraded to **Minor**. |
| F3 — No Art. 28 DPAs | Partially resolved: DPAs exist and were accepted at onboarding. Gap is retention of evidence. Severity downgraded to **Minor**. |
| F4 — No retention policy | Accepted. |
| F5 — Art. 50(4) latent | Accepted. Mira agrees to add an AI-generated footer to reports. |

---

## Step 3: Compare Lawful Basis Selections

*Each person reveals their choice for the primary processing purpose (generating and delivering the weekly briefing).*

**Ellen's selection (from audit report):**
- Art. 6(1)(f) — Legitimate interests, for the recipient email address
- Art. 9(2)(e) — Manifestly public data, for political opinions of named officials in journalism

**Mira's selection (from self-audit):**
- Art. 6(1)(b) — Performance of a contract / steps prior to a contract, on the basis that the system delivers a service Mira built for herself
- Art. 9 — Not considered; named individuals treated as "public figures in news" rather than special category data subjects

**Discussion:**

Art. 6(1)(b) is a weaker choice here. That basis covers processing necessary to perform a contract *with the data subject* — the individuals named in news articles have no contractual relationship with Mira, and the email address belongs to Mira herself, not a separate data subject. Applying Art. 6(1)(b) to a self-directed personal tool is a stretch that supervisory authorities have consistently rejected in analogous contexts.

**Agreed conclusion:** Art. 6(1)(f) (legitimate interests) is the stronger and more defensible basis for the email address and article processing. The operator's interest in receiving an automated personal briefing is real and proportionate; the impact on third parties (named public officials) is minimal given the purely informational nature of the output and the single-recipient scope. A brief Legitimate Interests Assessment should be documented.

For Art. 9: both agree, after discussion, that political opinions of named officials passed to a third-party LLM do engage Art. 9. Art. 9(2)(e) — manifestly made public by the data subject — is the applicable condition, given that the source material is published journalism quoting those officials directly.

---

## Step 4: Compare DPIA Conclusions

*Did both audits agree on whether a DPIA is required?*

**Ellen's conclusion:** DPIA not required on the facts as presented, but flagged as worth checking given automated processing and Art. 9 data.

**Mira's conclusion (self-audit):** DPIA not considered; system classified as personal tool below DPIA threshold.

**Working through EDPB criteria together:**

The EDPB identifies nine criteria; meeting two or more generally triggers a DPIA obligation:

| EDPB criterion | Present? | Reasoning |
|---|---|---|
| Evaluation or scoring | No | No scoring of individuals |
| Automated decision-making with legal/significant effect | No | Output is informational; no decisions affecting individuals |
| Systematic monitoring | No | No monitoring of individuals' behaviour |
| Sensitive or special category data | **Yes** | Political opinions of named officials (Art. 9) |
| Large-scale processing | No | Single recipient, personal use, minimal data volume |
| Matching or combining datasets | No | Articles from two sources combined, but not personal-data matching |
| Data on vulnerable subjects | No | Named individuals are public officials |
| Innovative technology | **Borderline** | LLM-based summarisation is relatively novel, but the use case is low-risk |
| Prevents data subjects from exercising rights | No | No blocking mechanism |

**Agreed conclusion:** One confirmed criterion (special category data) and one borderline criterion (innovative technology). The EDPB threshold is two clear criteria. On balance, **a DPIA is not required** for this system in its current form and at its current scale. However, if the system were extended to multiple recipients, or if the output were used to inform decisions about the named individuals, the balance would shift. The Art. 9 finding should be documented precisely because it brings the system closer to the threshold than the brief suggested.

*This was a genuine point of convergence reached through the debrief process — neither auditor's initial classification was wrong, but the structured comparison produced a more precise and jointly owned conclusion.*

---

## Step 5: Compare Gap Lists

**What the external audit caught that the self-audit missed:**

| Gap | Why it was missed in self-audit |
|---|---|
| Art. 9 engagement (political opinions) | Mira categorised named officials as "public figures" and did not apply the Art. 9 lens to their political positions |
| No stated lawful basis | Mira intended to document this separately; it was an oversight in the brief, not an unawareness of the requirement |
| Transfer mechanism documentation | Mira knew the mechanisms existed but did not think to surface them in the brief |
| Art. 50(4) latent obligation | AI Act transparency obligations were not in scope of Mira's self-audit framework |

**What the self-audit caught that the external audit did not initially surface:**

| Item | Notes |
|---|---|
| Vendor DPAs and DPF coverage are real and accepted | Ellen's audit flagged absence of documentation; Mira's response confirmed the underlying protections exist — an important distinction between a documentation gap and a structural gap |
| Art. 6(1)(b) was considered | Even though the basis is weaker, Mira had engaged with the legal basis question; the external audit's provisional assumption of legitimate interests was correct but the self-audit had thought about it differently |

**Net observation:** The external audit caught more gaps in legal framing; the builder's response resolved some severity ratings by confirming underlying protections that weren't documented in the brief. The combination of both perspectives produced a more accurate picture than either alone.

---

## Step 6: Joint Closing Note

*Written together at the close of the debrief.*

> GDPR self-assessment tends to surface operational and technical gaps readily — what data flows where, who the vendors are, what the system does — but struggles with legal framing, because the assessor is close to their own design choices and may unconsciously treat intent as equivalent to compliance. The hardest gaps to catch in your own work are the ones where you know what you meant to do (establish a lawful basis, check the transfer mechanism) but haven't yet done the specific documentary act that makes it real; proximity to the work makes it easy to conflate the plan with the record. An external reviewer, reading only the brief, sees exactly what is and is not there — which is why peer review consistently surfaces documentation gaps and legal-characterisation differences that self-audit misses, even when the underlying protections are genuinely in place.

---

## Debrief Summary

| Item | Outcome |
|---|---|
| AI Act tier | Agreed: Minimal risk |
| DPIA required? | Agreed: No — one clear Art. 9 criterion, below EDPB two-criterion threshold at current scale |
| Lawful basis | Converged: Art. 6(1)(f) + Art. 9(2)(e); Mira's initial Art. 6(1)(b) selection rejected |
| F1 — Lawful basis | Significant — confirmed, to be documented |
| F2 — Transfer mechanisms | Downgraded to Minor — coverage confirmed, documentation gap only |
| F3 — Art. 28 DPAs | Downgraded to Minor — DPAs accepted at onboarding, evidence to be retained |
| F4 — Retention | Minor — confirmed, policy to be written |
| F5 — Art. 50(4) | Minor — AI-generated footer to be added to reports |
| Overall recommendation | **Proceed with conditions** — agreed by both parties |
