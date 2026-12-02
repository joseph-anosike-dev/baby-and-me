# Section 01 — Customer Definition

**Version:** 1.0
**Status:** FINALIZED
**Date finalized:** 2026-12-02
**Depends on:** none

## Purpose
Defines who the programme serves, who is eligible, the stages she moves through, the launch market and how she pays.

## Decisions and specifications

| ID | Decision |
|----|----------|
| D-01 | **Customer.** A first-time mother, about 23 to 35 years old, in Nigeria. First-timers are the focus of marketing. |
| D-02 | **Eligibility.** Any mother may use the programme, including second-time and later mothers and mothers with high-risk pregnancies. There are no exclusions by customer characteristic. Relationship status (married, partnered, partner abroad, single) is not a criterion. |
| D-03 | **Payer.** Access must be paid for, by the mother or by anyone on her behalf. Who pays does not matter. No other filter applies. |
| D-04 | **Market.** Launch: Nigerian women in cities with internet and power. Expanded phase: Nigerian women abroad. |
| D-05 | **Delivery.** Fully remote: online education, community and remote professional support. No physical services at launch. |
| D-06 | **Stages.** Before birth: second trimester and third trimester. After birth: a neonate course and a first-3-months course, then support materials until the baby's first birthday. Months 0 to 3 of pregnancy are not a priority stage. |
| D-07 | **Trimester line.** Week 28 (about the start of month 7). Second trimester is about months 4 to 6. Third trimester is about months 7 to 9. |
| D-08 | **Payment model.** One fixed premium, paid once. The customer gets access to all content and is advised which content fits her stage. Access runs until the baby's first birthday. |
| D-09 | **Language.** English only. |
| D-10 | **Purchase timing.** The stage at which she buys varies by course. The exact conversion point is learned from live data after launch. |

## Detailed descriptions

**Imagined description (assumption, not decision).** The customer description comes from the user's imagination, not from real women. As described: she is pregnant for the first time and the novelty has worn off. Her attention is on her body's changes, the baby's development and movement, labour, and caring for a newborn. She is presumed to be a young professional or civil servant who must manage work around the birth and nursing. She is anxious, gets conflicting answers on everything, and career and relationship add to her need for guidance.

**Stage structure.**

| Stage | Period | Course |
|-------|--------|--------|
| Second trimester | about months 4 to 6 | Second-trimester course |
| Third trimester | about months 7 to 9 | Third-trimester course |
| Newborn | after birth | Neonate course |
| Early months | first 3 months after birth | First-3-months course |
| Remainder of first year | until first birthday | Support materials |

Course boundaries and contents are defined in Sections 03 and 06.

## Explicit inclusions
- Any mother, at any stage covered in D-06.
- Mothers with high-risk pregnancies (clinical boundary pending, see PI-03).
- Mothers of any relationship status.
- Payment by anyone on the mother's behalf.

## Explicit exclusions
- No customer characteristic excludes anyone.
- No dedicated course is defined for months 0 to 3 of pregnancy.
- No physical services at launch.
- No languages other than English.
- Nigerian women abroad are served only in the expanded phase, not at launch.

## Dependencies
- Prerequisites: none.
- Feeds: 02 (stage-specific worries from Appendix A), 03 (journey and courses), 04 (clinical boundary), 05 (programme structure), 06 (a curriculum per stage), 07, 08, 09, 10, 11 (entitlements).

## Assumptions and limitations
- The customer description is imagined, not based on real women.
- She is working and can afford the programme (marketing target only, not a filter).
- Power and internet are reliable enough for her to use the programme.
- Appendix A is a general reference and has not been clinically reviewed. Clinical review required.

## Related decisions
D-01 to D-10 in `DECISION_LOG.md`. Process decision P-10 (conciseness) applies to all sections.

## Pending Items and Legal Register references
- Pending Items raised: PI-01 to PI-06 (see `PROJECT_STATE.md`).
- Legal Register entries raised: LR-01 to LR-04 (see `LEGAL_REGISTER.md`).

## Approval record
Synthesis presented 2026-12-02 and revised once (payer question removed). The user approved it in chat on 2026-12-02 with "lets finish this", which also approved the week-28 trimester line (D-07).

## Appendix A — Stage reference table (user-supplied, not clinically reviewed)

| Stage | Mother | Baby |
|-------|--------|------|
| Months 0–3 | Hormonal changes, nausea, vomiting, breast tenderness, fatigue, frequent urination. | Major organs, brain, heart, arms, legs and facial features begin developing. |
| Month 4 | Nausea may reduce, energy improves, belly begins growing. | Bones strengthen, facial features develop, movements increase. |
| Month 5 | Baby movements may become noticeable; backaches and skin changes may occur. | Hearing develops, hair grows, movements become stronger. |
| Month 6 | Stronger kicks, growing belly, heartburn, back pain, possible leg swelling. | Brain develops rapidly, eyes open, lungs continue developing. |
| Month 7 | Increasing discomfort, breathlessness, frequent urination, possible practice contractions. | Brain and lungs mature further; body fat increases. |
| Month 8 | Fatigue, pelvic pressure, back pain, difficulty sleeping may increase. | Rapid weight gain, continued brain and lung development; baby often turns head-down. |
| Month 9 | Increased pelvic pressure, possible labour contractions, preparation for delivery. | Final growth and maturation; baby is generally ready for birth. |
