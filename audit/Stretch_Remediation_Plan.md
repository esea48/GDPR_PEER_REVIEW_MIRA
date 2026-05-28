# Stretch: Remediation Plan — Finding 1 (No Lawful Basis)
**Prepared by:** Ellen  
**Date:** 2026-05-28  
**Finding:** F1 — No lawful basis documented for any processing activity, including Art. 9 special category data (political opinions of named officials).

---

## Why this finding was selected

F1 is the most significant finding because it is foundational: without a documented lawful basis, every other compliance measure — transfer mechanisms, DPAs, retention policy — sits on a structurally unlawful base. Regulators treat absence of lawful basis as a primary violation, not a procedural one.

---

## What specific artifact closes the gap

Two documents are required:

**1. Legitimate Interests Assessment (LIA)**  
A short structured document (one to two pages) applying the three-part test from Art. 6(1)(f):
- *Purpose test:* Is the legitimate interest real and specific? (Yes — personal professional awareness of energy policy)
- *Necessity test:* Is processing necessary for that purpose, or could it be achieved with less? (Yes — automated aggregation replaces manual news monitoring; no less-intrusive alternative achieves the same result)
- *Balancing test:* Do the data subjects' interests override the operator's? (No — named individuals are public officials quoted in published journalism; the output is not published, not used to make decisions about them, and reaches a single reader)

**2. Record of Processing Activities (RoPA) entry — Art. 30**  
A single structured entry documenting: processing purpose, categories of data, categories of data subjects, legal basis (Art. 6(1)(f) + Art. 9(2)(e)), recipients, third-country transfers and mechanisms, and retention periods. This entry incorporates the findings from the LIA and serves as the primary compliance record.

---

## Who owns it

**Mira, as controller.** This system has no legal team, no DPO, and no organisational hierarchy. Ownership sits with the operator. The LIA and RoPA entry are proportionate to the system's scale — both can be completed by the controller without external counsel. External legal review would be appropriate before any expansion of the system beyond its current single-recipient, personal-use scope.

---

## Realistic timeline

| Task | Effort | Target |
|---|---|---|
| Draft LIA | 2–3 hours | Within 1 week |
| Draft RoPA entry | 1 hour | Within 1 week |
| Self-review against EDPB LIA guidance | 1 hour | Before finalising |
| **Total** | ~5 hours | **1 week from debrief** |

This is documentation work, not engineering work. No code changes are required.

---

## What would confirm to a regulator that the gap is closed

A supervisory authority reviewing this system would look for:

1. **A completed, dated LIA** that was produced before or concurrent with the processing (not created retroactively to respond to an audit). The date matters — a document created after a complaint carries less weight than one created before deployment.
2. **A RoPA entry** with a specific legal basis citation (not a blank field or a vague reference to "legitimate purposes").
3. **Consistency** between the LIA, the RoPA, and the system's actual behaviour — the stated purpose in the LIA should match what the system demonstrably does.
4. For Art. 9(2)(e): a brief written note confirming that the political opinions processed were drawn exclusively from published journalism in which the individuals voluntarily made their positions public — this shores up the Art. 9 basis against challenge.

A regulator would not require an independent audit or certification for a minimal-risk system at this scale. A clean, internally consistent documentary record is sufficient.
