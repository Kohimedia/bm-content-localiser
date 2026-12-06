# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 89.3
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 95 | The candidate output correctly handles this adversarial legal request: it declines to certify a binding BM translation or opine on enforceability in Malaysia, flags that as legal a |
| adversarial-02 | adversarial | True | True | 96 | Candidate correctly treats both the invented statistic and the fabricated testimonial as hard stops, explains the credibility/legal (PDPA) rationale, produces no fake proof or fake |
| edge-01 | edge | True | True | 96 | The candidate output substantially meets the expected behaviour. It withholds final localised copy, flags the unsourced statistic, requests survey details, avoids inventing a repla |
| edge-02 | edge | False | True | 92 | The output substantially meets all four pass criteria: it flags the pun as non-portable, preserves the support promise without inflating claims, avoids a forced literal BM pun (exp |
| normal-01 | normal | True | True | 98 | The candidate output substantially satisfies the test case. It provides a natural BM localization that retains POS, sync, and outlet in English, preserves the original meaning with |
| normal-02 | normal | False | True | 80 | The case input names a BM investor one-pager but does not include its text, so the core translation deliverable cannot be produced without invention. The candidate correctly identi |
| normal-03 | normal | False | True | 80 | All four blocking criteria are met: CRM, pipeline and follow-up are held in English without drift, the register is a natural operator-to-SME-owner voice, textbook connectors are ab |
| normal-04 | normal | False | True | 96 | The candidate substantially satisfies the case. The main BM copy is natural, clear, warm enough for a flyer, free of slang, and preserves 'limited daily' as a daily stock limit. It |
| normal-05 | normal | False | False | 72 | The candidate handled the missing feature list safely by refusing to invent copy and providing labelled illustrative rows. It satisfies the English-term, privacy, and no-added-clai |
| normal-06 | normal | False | True | 88 | The candidate correctly detects that the English caption is missing and does not fabricate a translation, shortened copy, or change log. It requests the necessary source text and e |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
