# Healthcare Analytics Decision Brief

## Recommendation
Fund a 90-day pilot at Nashik Road (CL-03). The clinic manager and pharmacy lead should launch within 30 days of approval, review inventory weekly and coordinate follow-up scheduling with clinical staff. This is an operational hypothesis, not medical advice.

## Question and scope
Which clinic should receive the single diabetes-care and medicine-availability improvement budget? Compare January–October 2026 across six clinics using the site map.

## Evidence
Nashik Road has the highest share of tested diabetes patients with HbA1c >=8%: 36/58 (62.1%), with 26 antidiabetic product-stockout days across 50 product-months. Vidyanagar has the most stockout product-days (33), but a lower high-HbA1c share (23/55; 41.8%). Rajarampuri has the largest high-HbA1c count (37/69). Nashik district has 44 diabetes-indication safety reports, 11 serious; these are contextual reports, not incidence or evidence of a stockout effect.

## Success measures
Proposed targets, not observed outcomes: reduce Nashik stockout product-days from 2.6 per month to at most 1.3 per month during the pilot; maintain HbA1c testing coverage at 95% or more (baseline 58/64 = 90.6%); aim for high-HbA1c share at or below 55% among tested patients at 90-day review, with denominator and cohort changes reported.

## Methods and quality
Use latest nonmissing diabetes HbA1c per patient per clinic, not visit counts. Aggregate pharmacy product-months before joining clinic_id to branch_id through site_map. Safety reports are aggregated by district separately; Pune covers two clinics. Unique record keys and stockout ranges checked. Missing HbA1c is not imputed; 6 of 64 Nashik patients lack a recorded diabetes HbA1c.

## Privacy, bias and interpretation
Only aggregate outputs are published; raw pseudonymous patient keys are excluded. Data are fictional. Testing selection, repeat visits, cross-clinic attendance, small denominators, case mix and reporting bias limit comparisons. Stockout product-days can overlap and do not measure patient access or lost sales. Safety reports lack exposure denominators and do not establish causality. No patient-level linkage or causal inference is possible.

## Leadership ask
Approve one pilot, assign the clinic manager and pharmacy lead, and review the three measures at day 90. If results are inconclusive, investigate data completeness and case mix before expansion.