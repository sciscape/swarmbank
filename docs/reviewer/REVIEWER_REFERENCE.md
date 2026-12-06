# Reviewer reference

The evidence behind REVIEWER.md: sourced notes and examples compiled on 2026-12-06 by two reviewer-builder agents (one on correctness, one on taste and readability) from OpenReview reviews and meta-reviews (ICLR 2024-2026, NeurIPS 2024-2025), official reviewer guidelines, writing on research taste, and about 200 internal reviews from the swarm's BrainGate campaign. ICLR 2027 material was held out for calibration.

## Part 1. Correctness: notes


*Role: CORRECTNESS. Are the claims true, and do the bytes support them? How do we ask for a fix that makes the paper better, not just longer?*

## Sources and how they were read

- **Our history.** 119 internal reports (P1–P20, U2), 76 author responses (P, R and U2 series), `STATUS.md` and `TASTE_PLAN.md`.
  - Paths are relative to `history.tar.gz`, cited as `reviews/<paper>/own_v<k>/<A|B>`.
  - Each response is in `drafts/<paper>v<k+1>/files/review/AUTHOR_RESPONSE.md`.
  - I checked every quote used in `EXAMPLES_CORRECTNESS.md`, and the key quotes below, against the files by grep.
- **OpenReview** (ICLR 2024–2026, NeurIPS 2025).
  - Read through `api2.openreview.net/notes/search`, because the per-forum endpoint returned a bot-check.
  - Scores are *final* scores unless the meta-review says otherwise.
  - Nothing under ICLR 2027 was queried or opened.
- **Guidelines and writing.** NeurIPS, ICLR, ARR, eLife, COPE, Nature journals, Platt, Feynman, Lipton & Steinhardt, Kriegeskorte, Gelman, Lakens and others. Quotes were checked against the fetched pages, and unverified ones are marked.

## What the history says overall

These figures come from 30 review rounds on P1–P10 plus about 25 on P11–P20 and U2.

1. **Computational reproduction almost never failed. The value was in interpretation.**
   - Typical reports read "No blocking computational error … stored outputs reproduce exactly" (P3, P4, P6, P8, P10). R17 likewise "found no computational errors".
   - The comments that changed papers were about other things: which null the effect is measured against, whether the test can tell the hypotheses apart, whether a stored estimator or control went unreported, and whether the pre-registered rule was scored as written.
   - **Lesson:** a rerun gets you in the door; it is not the review.
2. **In round 1, both reviewers found the same central issue in 10 of 10 papers in P1–P10, and in most of P11–P20.**
   - The reviewers themselves disclose that this is partly correlated error: same operator, same model family.
   - On P13 and P18, and on P17 in round 2, one reviewer alone found the decisive issue.
3. **Severity labels did not track consequence.**
   - Findings labelled *minor* reversed conclusions: P8 own_v1 B F6 and P18 own_v1 A F10.
   - Path, licence and literature boilerplate got numbered findings of their own.
4. **Usefulness scores did not discriminate.** 59 of 60 P1–P10 reports gave 3/5, as did all 22 P16–P20 reports and every U2 report from v2 to v7. Yet the orchestrator later parked P2, P5, P10 and P17, and called P3 "below the bar".
5. **Most later-round findings were introduced by the revision itself.** Examples: P11 v2's false "holds at 20 ms", U2 v2's mislabelled P3, and P15 v2's silently dropped pre-registered sensitivity analysis.
6. **Reviewers introduced errors, and authors adopted them without question.**
   - Cases: P10 v2 A N6; U2 v5 B N1; P19 v1 A F2; P10 v1, where both reviewers requested the T7 wording that was later shown wrong.
   - No author in P1–P10 showed a reviewer to be factually wrong. Responses were near-universal "Accepted".
   - Only the *other* reviewer catches a reviewer's error.
7. **Some errors escaped review entirely and were caught later by research.**
   - P1's human>monkey contrast was flagged as "minor, non-blocking", published, and then killed by P7: humans 0.215 vs monkeys 0.216.
   - P6's post hoc lead was corrected by P15.
   - P8's fast shared variability turned out to be local or crosstalk (P9).
   - In each case a reviewer had seen the issue and graded it too low.

## Practices

### A. Check the claim against the bytes

**A1. Rebuild the claim chain first, then attack its weakest link.** State the central claim in one sentence with its numbers, then list the links it needs.
- Every P-series report opens with "Central claim" for this reason.
- Mensh & Kording, Rule 7: "Deliver the results as a sequence of statements … that connect logically to support the central contribution" (https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619).
- **Why it matters:** a review that attacks the paper as a whole gives the author nothing to fix.

**A2. Look in the output files for what the text leaves out.**
- **What to look for:** estimators, controls and branches that were computed and stored but never reported.
- **P7 own_v1 A and B, F1 (both blocking):** "The pre-registered secondary estimator … is computed in `p7_summary.json` but absent from the README". The species-equivalence claim was withdrawn.
- **P15 own_v1 F1 (both reviewers):** a positive control was computed in `ret_test.py` but not reported, and "That control fails in all three participants". The claim was narrowed.
- **P10 own_v1 A F4:** "R2(diag) is -0.54 … so the 0.73 figure measures a decoder that does worse than predicting the mean."
- **Why it matters:** this check is cheap and its results are objective. It caught more reversals than any rerun did.

**A3. Check that the stored outputs came from the shipped code.**
- **What to diff:** frozen code against shipped code, and outputs against what the code would produce now.
- **P4 own_v1 A F2:** "The pre-registered driver `lodo.py` was changed after it was frozen, and this is not disclosed." The authors reconstructed the frozen version, which reproduced the stored file exactly. The gap was closed cheaply.
- **P2 own_v3 A, A3-1:** "The shipped Test A outputs keep 10 anchor × later-session pairs that the shipped skip rule removes." This was a stale `os.path.exists` cache, present since v1, and two rounds had missed it.

**A4. Check the text's numbers and units against the stored values.**
- P18 own_v1 A F1: "'about 1,140 s' equals 56,903 × 0.02 s" (a units error).
- P12 v2 B N2: "'0% (T5)' … The stored outputs give T5 2/38 = 5.3%".
- R2: the abstract's "N90 = 210–610" contradicted the package's own gains, and the range was withdrawn.
- **Outside sources:** statcheck found that "One in eight papers contained a grossly inconsistent p-value that may have affected the statistical conclusion" (Nuijten et al. 2016, https://rd.springer.com/content/pdf/10.3758/s13428-015-0664-2.pdf). GRIM is a similar consistency test (Brown & Heathers 2016, https://doi.org/10.1177/1948550616673876).

**A5. Compare the paper's baseline number with the number the baseline's own paper reports.**
- **ICLR 2026, *Preemptive Detection and Steering of LLM Misalignment via Latent Reachability*** (https://openreview.net/forum?id=CFLlRCyqOf). Reviewer eDJ8: "Their baselines either predict everything is safe or everything is unsafe … the SAP paper reports a classification accuracy of 86%."
  - The authors found they had swapped precision and recall.
  - The AC wrote: "The major error in the core experimental results is a decisive factor." The initial scores were 2/6/6/6; the paper was rejected.
- **ICLR 2025, NoisyNN** (https://openreview.net/forum?id=o0DQDGaVIY). An implausible 95% on ImageNet-1K prompted a checksum script, which found 797 train/test duplicates.
  - The AC also proposed one decisive diagnostic: "run the validation code with batch size 1."
- **Why it matters:** a degenerate or implausible baseline is usually a bug, and one comparison settles it.

### B. Rival explanations: nulls, baselines, confounds

**B1. Measure the effect against the null, not against zero.**
- **P1 own_v1 A F1 (blocking):** "In BrainGate the permuted-null excess is about 45% of the positive-control excess … Under the null-corrected estimator, BrainGate fails both parts of the H2 rule." The conclusion reversed and the title changed.
- **Caution:** the reviewer's own replacement estimator was *also* biased. The authors found it "biased high when nothing is shared (+0.03 to +0.20)", and the final paper reports a range across three estimators.
  - The option that worked was the reviewer's "or justify 0 … with a discriminating simulation at BrainGate signal-to-noise".
  - So calibrate a replacement estimator before you prescribe it.

**B2. Name the null by name, and attach its number.**
- **R2, round 1:** "'faster than log2' is the sqrt(N) null." The author's reply: "faster-than-log2 growth is what independent pooling predicts."
- **P2 own_v1 A F2:** "the package's own decoder gives J(N/2)/J(N) of about 0.6 for independent electrodes … the measured r_half … is at or below the independent-electrode null."
- **R7, round 1:** "H1 and the 97% cannot distinguish real alignment from nulls." The headline became 78% of the excess over a kinematic floor.
- **Why it matters:** a named null with a number turns a debate into a check. The author confirms it in one line.

**B3. Ask for the trivial baseline that uses no data of the kind the paper is about.**
- **R17:** "a no-neural-data template does equally well."
- **R8:** with a grand-mean template, "84% / 64%" of the transfer R² was reached without transfer.
- **P14 own_v1 B M3:** "The 'pretraining benefit' is defined against a frozen random backbone. Neither corpus beats scratch at n=32." The title changed from "pretraining" to "transfer".
- **Outside sources:**
  - Lipton & Steinhardt: gains often "stem from hyper-parameter tuning" rather than the proposed change (https://arxiv.org/abs/1807.03341).
  - Melis et al. 2017 (https://arxiv.org/abs/1707.05589).
  - Lucic et al. 2018: "improvements can arise from a higher computational budget and tuning more than fundamental algorithmic changes" (https://arxiv.org/abs/1711.10337).
- **Matched tuning budget.** ICLR 2025, *Towards Better Benchmark Datasets for Inductive KGC* (https://openreview.net/forum?id=npBAHV5BJI), was rejected despite scores of 8/8/6/6. The AC: baselines were tuned "only using 4 hyperparameter sets" against thousands in the originals, which "introduces risks of making wrong conclusions."
  - An anonymity violation also contributed to that decision.

**B4. Name the confound in one sentence, saying why it could produce the result.**
- **P18 own_v1 A F10:** "Instructed items repeat 16×, so the lookup template absorbs item-specific … trajectories. Every sentence is unique, so any non-compositional sentence-specific trajectory … can only appear in the residual."
  - The author: "Reviewer A's competing explanation … turned out to be largely right." The title changed.
  - The reviewer had labelled this *minor*.
- **P10 own_v1 A F3:** the stable "coupling loading" "may be per-electrode recording quality … In T6 the loading correlates with log impedance at rho=-0.84." The loading was renamed.
- **Outside source:** Platt, "Strong inference": "what hypothesis does your experiment disprove?" (https://pages.cs.wisc.edu/~markhill/science64_strong_inference.pdf).

**B5. Check for circularity: was the same data used to choose and to test?**
- **P13 own_v1 A F1:** tau = 10 s "was computed later … and was the best on the test days". P2 was rescored as false at the pre-registered tau.
- **ICLR 2025, *Pre-Memorization Train Accuracy*** (https://openreview.net/forum?id=OegBJMucyM). The reviewer asked for `p` to be calibrated on held-out *training* data. The authors split the test set instead, and the AC called the leakage "the main decisive factor".
- **Outside sources:**
  - Kriegeskorte et al. 2009, double dipping (https://www.nature.com/articles/nn.2303): run the pipeline on noise "known to not contain the experimental effects".
  - Kapoor & Narayanan: leakage in "329 papers"; "none of these errors could have been caught by reading the papers" (https://arxiv.org/abs/2207.07048).

### C. Identifiability and power

**C1. Run a system with a known answer through the same test.**
- **P6 own_v1 A F1:** "A known rotational system fails the same generalisation test. So 'do not generalise' cannot tell real rotation from no rotation." "But do not generalise" was removed from the title.
- **P6 own_v2 A N1** (B approved the same version): "The neurons EXCEED on 0 of the 38 days without power and on 7 of the 9 days with power." The positive finding coincided exactly with the days on which the test had power.
- **Outside source:** Jonas & Kording 2017: "testing approaches using known artifacts, where the correct interpretation is known" (https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005268).
- **Why it matters:** this is the single most effective correctness check in our history. It needs no new data, only the paper's own positive control.

**C2. If two hypotheses make the same prediction on this test, the test cannot be scored for either.**
- **U2 own_v1 B:** "a movement-generating dynamical system is a lag filter of its own future output, so 'lagged tuning' and 'dynamics' give the same predictions on its test … As worded [Prediction 3] is not diagnostic."

**C3. A claim of absence needs sensitivity, not a null p or an R² near zero.**
- **P9 own_v1 B F1:** "Under a global model with the measured correlation, the expected R² is below the noise, so R² ≈ 0 cannot show absence." The author's simulation found an ideal-predictor ceiling of 0.00004.
- **R17:** "the negative conclusion is not supported by an assay with demonstrated sensitivity." Even the same session did not beat the template.
- **Outside source:** Lakens 2017 on equivalence tests: "researchers often incorrectly conclude an effect is absent based a nonsignificant result" (https://doi.org/10.1177/1948550617697177).

**C4. Check a reported effect against the paper's own calibration.**
- **P11 own_v1 B F1:** "The package's own calibration … maps measured to planted shares as 0.0145->0.071 … an attenuation of 1.9-4.9x." "Holds as stated" became "does not exclude about 10–15% missing structure".

### D. Pre-registration and honest scoring

**D1. Score every frozen rule exactly as written, including the unit of analysis and every branch.**
- **P1 own_v2 B:** two pre-registered rules "both trigger. The README scores N3 as held but applies only the second rule."
- **P8 own_v2 A F1:** "scored per session (pilot included), not per primary dataset as pre-registered."
- **P14 v1:** a pass "by margins of 0.0004" was rescored as inconclusive.

**D2. When a criterion changed, state which way the change moves the pass rate, and when it was made.**
- **U2 own_v3 B:** "matching 1 minute of labels is easier … 1 minute is the more lenient bar." The text had called it "stricter".
- The same error came back in v6. STATUS.md then adopted a standing check: "before writing 'stricter/looser', check which way each change moves the pass rate."
- **U2 own_v6 B** did this as a table, one row per change: "Components: 3 → 6 … Lowers the residual"; "most of 10 (≥ 60%) → ≥ 6 of 11 (55%) … Lowers the threshold".
- **Outside sources:**
  - Willroth & Atherton 2024: of 27 pre-registered studies, "93% included at least one deviation … 89% did not report all deviations" (https://uopsych.github.io/psy611/readings/willroth_atherton_2024.pdf). Their template records Type, Reason, Timing ("After results known") and Reader impact.
  - Lakens 2024: deviations "can both reduce and increase the severity of a test" (https://doi.org/10.1525/collabra.117094).

**D3. A hash proves which text was frozen, not that the text printed beside it is the same rule.**
- **U2 own_v5 B N1:** "Here a hash is offered as proof that a rule was frozen, but the rule stated beside it is not that rule." The reviewer scored the result under each rule: 7/11 pass, about 3/11 fail, about 2/11 after calibration.

**D4. Score generously in neither direction, and apply the same scrutiny to results the reviewer likes.**
- **P4 own_v3 A N1:** "The text misstates the outcome of the paper's own rule in the direction that favours the authors' post hoc law … the earlier reviews (mine included) missed it."
- **Outside sources:**
  - Feynman's Millikan story: "When they got a number closer to Millikan's value they didn't look so hard" (https://calteches.library.caltech.edu/51/2/CargoCult.htm).
  - Shah's survey: reviewers "detected roughly twice as many errors in the negative-outcome version" of the same paper (https://www.cs.cmu.edu/~nihars/preprints/SurveyPeerReview.pdf).

**D5. Judge a deviation by what it does to the test's severity, not by whether it happened.**
- Penalise a deviation that was hidden, not one that was disclosed.
- Before charging a violation, check what the author was actually told.
  - **R13** was charged with "skipped two-phase protocol", but STATUS.md: "was my fault (it never got the instruction)".
- **Outside source:** PLOS ONE asks "have the authors explained adequately why the deviations occurred?" (https://journals.plos.org/plosone/s/reviewer-guidelines).

### E. Statistics

**E1. Ask what the interval spans, and what the effective n is.**
- **P1 own_v1 A F2:** CIs were computed over sessions, and "T6 supplies 93 of 172 targets … State that the effective n is 4 persons."
- **P9 own_v1 B F4:** with the day rather than the trial as the unit, "The T7 MT link does not [survive]."
- **P5 own_v1 B F4:** "a circular-shift null gives p = 0.28". The recommendation was removed.
- **Outside source:** NeurIPS checklist: "The factors of variability that the error bars are capturing should be clearly stated" (https://neurips.cc/public/guides/PaperChecklist).

**E2. Check the null's false-positive rate under the decision rule.**
- **P8 own_v1 A F1:** "real > 95th percentile of 6 null draws has a false-positive rate of about 0.17 per session … so 1-2 positives out of 12 is what chance would produce."
- **P17 own_v2 B:** "a placebo that is significantly below zero … testing real against it is anti-conservative." Reviewer A had approved this version.

**E3. A headline number needs a spread over draws.**
- **P3 own_v1 B F3:** "Headline '1.4x' is one Monte Carlo draw; seeds are not reproducible." Five re-draws gave 1.34–1.38, and "The registered 1.42 was the highest of six draws."
- **ICLR 2026, LSPO** (https://openreview.net/forum?id=2Tg9RhHsSU). The AC: "without multi-seed variance analysis, these small gains cannot be reliably distinguished from standard training noise."
- **Outside source:** Dodge et al. 2019 (https://arxiv.org/abs/1909.03004).

**E4. A difference between two groups needs a test on the difference.** Do not infer it from one group being significant and the other not.
- **P11 own_v1 A:** "The human/monkey split is in a ratio, not in absolute unexplained variance." On the absolute residual U = 22/30, p = 0.12, against p = 0.002 on the share.
- **P1 own_v3 B:** "Say that the human–monkey difference is untested." It was graded *minor*, published anyway, and later killed by P7.
- **Outside sources:**
  - Nieuwenhuis et al. 2011: "a comparison of two experimental effects requires a statistical test on their difference" (https://www.nature.com/articles/nn.2886).
  - Gelman & Stern 2006 (http://www.stat.columbia.edu/~gelman/research/published/signif4.pdf).

### F. Scope

**F1. Most overclaims are wording errors, and the fix is a better sentence, not an added hedge.**
- **P13 own_v1 B M1:** "The title's single claim, 'does not improve', is contradicted by the primary result … This is a claim-wording error, not a missing hedge." The reviewer offered an 11-word title, and the author adopted it.
- **U2 own_v1 B F1:** an untested quantity was stated as a finding ("No cited paper measures it"). The request: "Remove 'most … activity is' from the title and abstract."
- **Outside sources:**
  - ARR R2: "a few QA benchmarks != 'reasoning'" (https://aclrollingreview.org/reviewerguidelines).
  - NeurIPS checklist: claims "should match … how much the results can be expected to generalize".

**F2. A short title must keep the object, the verb and any scope term the claim depends on. Every other caveat belongs in the abstract.**
- **P12:** round-1 scope requests produced a 40-word title. The orchestrator's short replacement was NOT CONFIRMED twice (STATUS.md 03:19Z, 04:50Z): "dropped long-gap scope", and "must say unlabeled".
- The final title: "Months later, unlabeled map refitting does not replace a minute of labels."
- The title rule was refined to: "keep scope the claim needs."

### G. Asking for the fix

**G1. Name the sentence, give the replacement, and cite the stored number.**
- **P11 own_v1 A:** "Each fix is a rewording plus numbers that are already in the stored outputs."
- **P9 own_v1 B F1** gave the replacement title text, and the author adopted it almost verbatim.
- **U2 v5 A** gave a 12-word title that "adds no hedge, number or scope clause; it corrects the object and the verb." It was adopted verbatim.

**G2. Give an either/or with an exit condition.**
- **P2 own_v3 A:** "The fix can be text only … If A3-1 is fixed and nothing else changes, I expect to approve."
- **P8 own_v1 B F6:** "Run at least one blocked-CV ridge sensitivity check … or list these as limitations." The check was cheap, and it reversed the negative claim.
- **Outside source:** NeurIPS 2025: "state the clear criteria under which your evaluation score could increase or decrease" (https://neurips.cc/Conferences/2025/ReviewerGuidelines).

**G3. Mark each request as essential to a named claim, or optional.**
- **COPE:** "make clear which suggested additional investigations are essential to support claims … and which will just strengthen or extend the work" (https://publicationethics.org/sites/default/files/cope-ethical-guidelines-peer-reviewers-v2_0.pdf; quote read from the 2013 v1 text).
- **ARR H13:** "a paper only needs to present sufficient evidence for the claim that the authors are making."

**G4. Make your check runnable, or phrase it so the author can rerun it in one line.**
- **R9:** "I have not seen your code, so I report mine." The reviewer's 0.57 against the author's 0.22 cost the author a round.
- **R14 r2:** "these are reviewer computations that are not in the package".

**G5. On re-review, diff against the previous version and check every new sentence against the outputs.**
- Revisions introduced errors and silently dropped content:
  - P15 v2 B N2: "the pre-registered injection sensitivity analysis was dropped without mention".
  - P11 v3 B C1: the abstract "dropped this, although no reviewer asked".
- **U2 own_v2 A** caught by diffing (`readme_v1_v2.diff`) that P3 had slid under a "failed law" heading.

**G6. Raise every key issue in round 1. Afterwards, raise only what the revision introduced or what changes a verdict.**
- **Nature Cell Biology:** "all key issues are raised in the first assessment — draw a line and adhere to it" (https://www.nature.com/articles/ncb0408-371).
- **ICLR 2024, *Efficient Score Matching with DEQ*** (https://openreview.net/forum?id=J1djqLAa6N). Reviewer YwTh named the broken hypothesis ("continuously differentiable; this is not the case for the ReLU") and asked the question whose answer was the fix. The authors narrowed the scope, and the paper was accepted.

**G7. Grade the strength of evidence for each main claim on a fixed vocabulary, and name the one thing holding it there.**
- **eLife:** Convincing / Solid / Incomplete / Inadequate. "the functional analyses are **inadequate** as they rely on a very limited set of pharmacological treatments" (https://elifesciences.org/inside-elife/db24dd46/elife-s-new-model-what-is-an-elife-assessment).
- **Why it matters:** our 3/5 scores carried no information. A per-claim word with a reason would have.

## Anti-patterns

These are comments that look rigorous but waste the author's time or make the paper worse.

1. **The reviewer's own errors became the paper's.**
   - **P10 own_v2 A N6:** the reviewer counted rows and wrote 16 → 17. Round 3 B: "introduced by a round-2 review request … Reviewer A's round-2 N6 counted rows. My v2 recomputation (16) counted defined values." This cost a round.
   - **U2 v5 B** paraphrased the campaign plan wrongly, and U2 v6 A wrote: "the error was partly induced by review."
   - **P19 v1 A F2:** the claim that the jackknife "makes it conservative" was withdrawn in v3.
   - **Remedy:** check your paraphrases and counts against the source, and say how you counted.
2. **Severity labels that do not follow consequence.**
   - Decisive findings were filed as minor: P8 B F6, P18 A F10, P1 v3 B B3-1.
   - Licences, hard-coded paths and "Hahn used only as a data source" appeared as numbered findings beside real ones. Hahn was raised in round 1 of all ten P1–P10 papers.
   - **Remedy:** severity should mean "does this change a verdict, a number in the abstract, or the title?"
3. **Hedges pushed into titles.**
   - P12 v1 B F1 requested "Narrow the title, e.g. '... would recover about half of the loss in 2 held-out people (about a quarter in T6 and LINK) ...'". Together with F2 and F3, which each asked for title scope, this produced a ~40-word title.
   - P1v3 and P2v4 titles reached 30–40 words.
   - The operator later imposed a ≤ ~12-word rule.
4. **Boilerplate that cannot change a verdict.**
   - "Pre-registration timing is self-attested" appeared in R2, R7, R8, R17, P16, P17 and P20. The answer is always a limitation line (R7: "this cannot be fixed after the fact").
   - Full hash inventories appeared in every report.
   - Reports ran 1,400–4,800 words.
   - ARR H16: "A good review should not just take the limitations and list them as weaknesses."
5. **Analyses requested "for completeness".** They lengthened papers and gave errors new places to appear.
   - P9 v2 added about 9 post hoc analyses.
   - P11 B F9's 20 ms run was immediately over-reported as "holds at 20 ms".
   - R7's decisive change was one row; the revision added a 13-row table, a figure and a related-work section.
   - ARR H13: extra experiments belong in "suggestions", not "reasons to reject".
6. **Late rounds of nits.**
   - P10 v4: "The antecedent of 'They'".
   - P16 v2 A: "The author response gives the title as 12 words; it is 13."
   - P2, P10 and P17 went through 3–4 rounds and were then parked under the taste rule.
   - Correctness review should stop when the claims are true; whether the paper matters is a different question.
7. **Asking for something the author cannot do, without an alternative.**
   - P1 v1 A F4 and P7 v1 F2: "Include the other five". The datasets were not provided (operator disk limit).
   - The "or disclose" alternative is what made such a request answerable.
8. **Wrong numbers from mismatched setups, and requests that do not test the claim.**
   - **ICLR 2024, Mamba** (https://openreview.net/forum?id=AL1fq05o7H). Reviewer du8a (confidence 5) compared H3 perplexities trained with a different tokenizer, and demanded Long Range Arena results for a language-modelling claim.
   - The meta-review adopted the LRA point, and the paper was rejected at 3/6/8/8.
9. **Counterexamples outside the paper's assumptions.**
   - **ICLR 2026, f-SoftArgmax** (https://openreview.net/forum?id=O93c9H4SXc). The reviewer wrote "Every time $[f']^{-1}$ appears … it is mathematically wrong", using sparse divergences that the paper explicitly excludes. The same review says "The proofs are correct."
   - The AC discounted the review.
10. **A high soundness score with no evidence of checking anything.**
    - **ICLR 2026, *Guidance in Masked Discrete Diffusion*** (https://openreview.net/forum?id=h06nffFJqi). The AC: "one particularly strong review that I discount because it had no real content."
    - Attributing this to the rating-8 review is my inference.
11. **Charging the author for an orchestrator fault** (R13; U2 v4 A's stale review folder).
12. **Approving because the other reviewer will catch it.**
    - P6 v2: B approved while A found the power coincidence.
    - P17 v2: A approved while B found the biased placebo.
    - With correlated reviewers, an approval is only as good as the checks it lists.

## Unverified or partial

- The body text of Ploegh 2011 (paywalled). Only the standfirst is verified.
- The original wording of the proof objection in NeurIPS 2025 *Contextual Online Pricing* (edited out of the review). That forum is a case where a precise objection was refuted and the reviewer said so.
- P12's final-confirmation reports are not archived; they are known only from STATUS.md.
- R-series reviews are not archived. R-series quotes are as restated in the author responses.

## Part 2. Correctness: examples of good and bad feedback


The internal quotes are verbatim from `history.tar.gz` and were checked by grep. Paths are relative to the archive. The OpenReview quotes were checked against the API text, and ICLR 2027 was not consulted. "…" marks cuts.

---

## Good

### 1. Feed the test a known answer: P6, round 1, reviewer A, F1

> **F1 (major): The cursor EXCEEDS days are dismissed using a cross-validation test that has no power on cursor data.** … the ground-truth pure-rotation control gives rot.R2_skew_cv between -0.145 and +0.024 on all 18 days … **Why it matters:** A known rotational system fails the same generalisation test. So "do not generalise" cannot tell real rotation from no rotation. … **Requested change:** Remove "but do not generalise" from the title, or qualify it.

`reviews/P6/own_v1/A/report.md`, line 85 onward

**Why it is good:**
- It uses the paper's own positive control. No new data or code was needed.
- It names the claim that falls, and the fix is a deletion.
- One round later the same reviewer pushed further: "The neurons EXCEED on 0 of the 38 days without power and on 7 of the 9 days with power". In other words, the positive finding lived exactly where the test could see.
- The other reviewer had approved that version.

### 2. Measure the effect against the null, not zero: P1, round 1, reviewer A, F1

> **F1: BLOCKING.** BrainGate's cross-individual result depends on using 0 instead of the permuted null as the zero point … the permuted-null excess is about 45% of the positive-control excess … Under the null-corrected estimator, BrainGate fails both parts of the H2 rule … The pre-registered rule was applied as written. But the title, abstract and the "3 of 3" summary do not reflect that BrainGate's conclusion depends on this choice. **Requested:** … Either narrow the claims …, or justify 0 as the zero point with a discriminating simulation at BrainGate signal-to-noise.

`reviews/P1/own_v1/A/report.md`

**Why it is good:**
- It credits the authors for applying their rule faithfully before it says why the conclusion is still fragile.
- It gives a choice of fixes, and one of them is a test that could prove the reviewer wrong.

**Outcome:** "The conclusion changed and the title changed" (`drafts/P1v2`).

**Caution:** the reviewer's own null-corrected estimator turned out to be biased too. The simulation branch is what found the truth. Offer a calibration, not just your preferred number.

### 3. A frozen rule, scored as frozen: U2, round 5, reviewer B, N1

> Here a hash is offered as proof that a rule was frozen, but the rule stated beside it is not that rule. … Under P11's frozen rule: 7 of 11 datasets are under 0.10. **Pass.** Without crediting the slow shared state, which the README's wording omits … about **3 of 11** … **Fail.** … **Required fix** (text only). Either state P11's frozen rule as it is … or drop the "as written passes" verdict.

`reviews/U2/own_v5/B/report.md`, line 129 onward

**Why it is good:**
- It does not argue about honesty in the abstract. It scores the result under each candidate rule and shows that the verdict flips.
- It says the error is "not self-serving in the usual direction" and that it "does not affect the title", which sets its weight exactly.
- The fix is text only.

**Warning:** in the same report, the reviewer's paraphrase of the campaign plan was wrong, and that error went into v6 (see Bad #1).

### 4. A wording error, not a missing hedge: P13, round 1, reviewer B, M1

> The title's single claim, 'does not improve', is contradicted by the primary result. In T5 the pre-registered causal slow state improves held-out error by a median 1.6% (95% CI 0.1-2.1%, one-sided Wilcoxon p 0.018, positive on 64% of days). … What the evidence supports is 'a negligible improvement, far below the 10% bar and no larger than mean tracking'. This is a claim-wording error, not a missing hedge.

`reviews/P13/own_v1/B/report.md`, line 95

**Why it is good:**
- It puts the stored number against the title's verb.
- It refuses the lazy fix of adding qualifiers.
- It offered an 11-word replacement, "A causal slow shared state adds almost nothing to human cursor decoding", which the author adopted.
- The paper became truer *and* the title stayed short.

### 5. Name the rival explanation: P18, round 1, reviewer A, F10

> A competing explanation is not named. Instructed items repeat 16×, so the lookup template absorbs item-specific (including slow) trajectories. Every sentence is unique, so any non-compositional sentence-specific trajectory … can only appear in the residual, and it would look slow, shared and high-dimensional.

`reviews/P18/own_v1/A/report.md`, line 55

**Why it is good:**
- In three sentences it gives a mechanism and the exact asymmetry in the design that would manufacture the result.
- The author tested it directly, with folds disjoint in word identity: "Reviewer A's competing explanation … turned out to be largely right." The title changed.

**What was wrong:** the reviewer filed this as "**minor**". Severity should have followed consequence.

### 6. Check the baseline against its own paper: ICLR 2026, reviewer eDJ8

> I don't think their baselines are correct in figures 2 and table 2. Their baselines either predict everything is safe or everything is unsafe. I don't think this is correct, because the SAP paper reports a classification accuracy of 86% for Llama2-7B on BeverTails (figure 6).

*Preemptive Detection and Steering of LLM Misalignment via Latent Reachability*, https://openreview.net/forum?id=CFLlRCyqOf

**Why it is good:**
- A degenerate baseline compared with the baseline's own published number is a check nobody can argue with.
- The authors found they had swapped precision and recall.
- The AC: "The major error in the core experimental results is a decisive factor". The initial scores were 2/6/6/6; the paper was rejected.

**Related:** in NoisyNN (https://openreview.net/forum?id=o0DQDGaVIY), the AC's request was a single diagnostic that settles the question: "run the validation code with batch size 1."

---

## Bad

### 1. A confident correction that was wrong: P10, round 2, reviewer A, N6

> **N6 [minor; open (nit)]: T6 turnover bin count: n = 17 (<180 d), not 16**

`reviews/P10/own_v2/A/report.md`, line 76

The author changed the count. A round later, the other reviewer wrote:

> introduced by a round-2 review request … Reviewer A's round-2 N6 counted rows. My v2 recomputation (16) counted defined values. Neither median changes.

`reviews/P10/own_v3/B/report.md`, line 53

**What is wrong:**
- The reviewer counted rows, not defined values.
- The point changed no conclusion.
- It cost the author a round, and it put an error into the paper.

The same pattern appears in U2 v5: a reviewer's paraphrase of the plan led to a wrong v6 sentence, and v6 A wrote: "the error was partly induced by review." Authors accept nearly everything, so a reviewer's mistake passes through unchallenged.

**Better:** "I get 16 defined values in the <180 d bin (17 rows; the 74 d session has no defined margin). Please state which you mean. The medians do not change." Say how you counted, and say that it does not matter.

### 2. Scope fixes delivered by stuffing the title: P12, round 1

Each finding was correct on its own:

> **F1 (major): Title says "about half" for 3 people and 1 monkey; this holds only in the 2 held-out people** … *Requested.* Narrow the title, e.g. "... would recover about half of the loss in 2 held-out people (about a quarter in T6 and LINK) ..."

`reviews/P12/own_v1/B/report.md`, line 61 onward

F2 and F3 also asked for title changes ("Put '60 s' … in the title"; "Replace 'months later' in the title …").

**What is wrong:** three true findings, each patched into the title, produced this v2 title:

> In 2 held-out people, a stored per-electrode map refitted from unlabeled data did not replace 60 s of labelled recalibration, mostly 6 months to 7 years later; its gains were not identifiable

That is about 40 words and readable by no one. The orchestrator then over-shortened it, and two final checks rejected the result for dropping needed scope.

**Better:** one finding that hands over a whole title, choosing the one scope term the claim cannot live without and moving the rest to the abstract. The final title was "Months later, unlabeled map refitting does not replace a minute of labels".

### 3. Numbers from mismatched setups, plus a demand that does not test the claim: ICLR 2024, Mamba, reviewer du8a (confidence 5)

> From Table 4 in [7], ppl of H3 is 8.8 (125M), 7.1 (355M), and 6.0 (1.3B) on the Pile dataset, which are considerably better than Mamba.

The same review also demanded "more baselines on LRA (Long Range Arena)".

https://openreview.net/forum?id=AL1fq05o7H

**What is wrong:**
- Perplexities are comparable only under the same tokenizer. The authors pointed out that H3 used GPT-2's tokenizer.
- LRA does not test the paper's claim, which is about language modelling.
- The review looks rigorous, with a table, numbers and a citation, but it compares bytes that are not comparable. Yet the meta-review adopted the LRA point, and a 3/6/8/8 paper was rejected.

**Better:** before writing "considerably better", check that the two numbers were produced by the same pipeline: same data, tokenizer and tuning. Ask only for comparisons the claim depends on.

## Part 3. Taste and readability: notes


*The evidence behind DRAFT_TASTE.md. Each practice says where it comes from and why it matters.*

**Where the evidence comes from**

- **Our history.** All 119 internal review reports (P1–P20, U2), the 76 author responses, STATUS.md and TASTE_PLAN.md. Paths are relative to `/home/user/reviewer_build/`. `l.` gives a line number.
- **OpenReview.** ICLR 2024–2026 and NeurIPS 2024–2025, read through archived copies of the API JSON (Wayback) and the `ulab-ai/ResearchArcade-openreview-reviews` mirror, because the live API serves a browser challenge. Scores are final, not initial.
- **Guidelines and essays.** Checked against the downloaded text unless marked UNVERIFIED.
- **Held-out data.** No ICLR 2027 page, submission, review or score was opened.

---

## 0. What our own history says, in five numbers

1. **The usefulness score carried no information.** 114 of 118 rated reports gave 3/5.
   - The papers later parked (P2, P5, P10, P17) scored 3, as did the one later judged "below the bar" (P3).
   - So did the papers published because they killed a held claim (P7, P12, P14, P15).
   - The rubric's "3 = modest, concrete value: a scoped finding, check, replication…" (`reviews/P3/own_v1/B/report.md` l.22) fits any correct package.
2. **No reviewer recommended parking or folding a paper. Zero times.**
   - The publication rule ("passing review is necessary, not sufficient … kills a hypothesis serious people hold or opens a clear next question") came from the operator asking whether P3 was interesting (STATUS.md l.141), not from review.
3. **The taste signal was in the reports, buried.** The sentences that justified each later verdict were all there:
   - P2: "Hahn et al. already report…" and "close to built in".
   - P3: "duration vs complexity … not separable".
   - P10: "loading correlates with log impedance at rho = −0.84".
   - P17: "do not exclude full compensation".
   - They sat under "Most important limitation", "why not 4", or a minor finding, and changed neither the rating nor the verdict.
4. **Titles were unreadable until the operator stepped in.**
   - Before the 12-word rule (STATUS.md l.164), titles ran 22–36 words from v1 to final in every paper.
   - Reviews removed false clauses, rightly, but replaced them with scope tags (subject IDs, CIs, "pre-registered", "post hoc", "Mixed pre-registered result:").
   - No reviewer in P1–P10 commented on prose, the first paragraph, or figures as a reading experience.
5. **Abstracts only grew, and rounds were spent on packaging.**
   - Round-1 reports for P11–U2 contain 53 requests to "add/state/label … in the abstract". Cuts happened only when a claim was wrong.
   - 37 of 59 reports in P11–U2 paste full SHA-256 inventories (≈4,300 lines).
   - About 7 of 30 rounds in P1–P10 were held for text-only fixes, two of them on papers that were then parked.

The comments that changed the science were analyses the reviewer *ran* or a rival explanation the reviewer *named*. Section 2 lists them.

---

## 1. Practices: is it worth finding?

**1.1 Give a verdict, not a score: publish / fold into X / park / pivot to Y, with one reason.**
- *From:* section 0, points 1–3. Orchestrator rule, STATUS.md l.141. The eLife assessment splits **significance** (landmark / fundamental / important / valuable / useful, graded by reach: "for a subfield" vs "beyond a single subfield") from **strength of evidence** (exceptional … solid / incomplete / inadequate). https://elifesciences.org/inside-elife/db24dd46/the-elife-model-what-is-an-elife-assessment
- *Why:* correctness and interest are different axes. One number collapses them, and in practice the number defaulted to "correct". Two words plus a sentence would have predicted every park decision in our campaign.

**1.2 Ask Platt's question of the headline, and name who holds the hypothesis.**
- *From:* Platt 1964: "But sir, what hypothesis does your experiment disprove?" and "It forces everyone to refocus on the central question of whether there is or is not a testable scientific step forward" (https://doi.org/10.1126/science.146.3642.347). ON_TASTE §I.4 and §III ("A null result on a hypothesis no one actually held").
- *Positive case:* the ICLR 2025 meta-review of "Revisiting the Superficial Alignment Hypothesis": "the superficial alignment hypothesis itself was not really accepted as an established finding in the community, and thus the results aren't really surprising" (https://openreview.net/forum?id=SIzjhS9kEF).
- *Negative cases in our history:*
  - P5's pre-registered drift-prior null tested the orchestrator's own 45% guess (TASTE_PLAN.md l.136). Nobody asked who held it, and the paper was parked.
  - P3's "characters are more dimensional than lines" came out the predictable way. TASTE_PLAN.md l.38–40 had said the informative outcome was the failure.
- *Why:* significance is the movement of a belief. If you can't name whose belief moves, nothing moves.

**1.3 Judge surprise before you look.**
- *From:* ACL Rolling Review H1: "Many findings seem obvious in retrospect, but this does not mean that the community is already aware of them" (https://aclrollingreview.org/reviewerguidelines). Medawar: "all scientific work … starts with some expectation about the outcome." ON_TASTE §I.3.
- *Our asset:* TASTE_PLAN.md stores a pre-look confidence for every chosen question. U2 reviewers used it against the author: "the orchestrator gave only 50% confidence that the residual is <10%" (`reviews/U2/own_v1/A/report.md` l.49–55). That stopped an overclaimed synthesis.
- *Why:* "not surprising" judged after the fact is the commonest lazy rejection, and judging *ex ante* is the only fair version of the charter's test. When no prior exists, the reviewer should write its own prediction before reading the results.

**1.4 A null earns its place with two facts: a positive control cleared the bar, and the bound excludes an effect someone cared about.**
- *Published nulls:*
  - P13: "the CI upper bound is 2.1%, against a 10% bar that the future-using version (16%) shows was reachable" (`reviews/P13/own_v1/B/report.md` l.66). Published as a "decisive dead-end test".
  - P15: injection control at 0.05 SD (`reviews/P15/own_v2/B/report.md` l.73).
- *Parked null:* P17. Both reviewers recalibrated the authors' simulation to the real positive control and found the real bounds "**do not exclude full compensation**" (`reviews/P17/own_v1/A/report.md` l.57; B l.80: "allow roughly 45% to more than 100% compensation"). Usefulness was still 3/5, and the orchestrator parked it.
- *Over-labelled null:* P16 had "about 2% power" at the behaviourally relevant size (`reviews/P16/own_v1/A/report.md` l.26), yet the orchestrator labelled it "kills slow-drift-as-learning" (STATUS.md l.185).
- *Also:* ARR H6: "If something systematically does not work where it could be expected to, the community does need to know about it."
- *Why:* a powered null on a held hypothesis is among the most valuable things we publish. An unpowered null is silence. The reviewer has to say which one it is, and should flag a "kills" label that outruns the power.

**1.5 Say what the result opens, and how long the chain to the world is.**
- *From:*
  - ON_TASTE §I.1 and §I.6 ("If the chain needs the word 'could' more than twice, it is probably broken").
  - Poincaré: "the most interesting facts are those which may serve many times" (Gutenberg #39713).
  - Hamming: "You should do your job in such a fashion that others can build on top of it" (https://www.cs.virginia.edu/~robins/YouAndYourResearch.html).
  - NeurIPS 2025: "Are others (researchers or practitioners) likely to use the ideas or build on them?" (https://neurips.cc/Conferences/2025/ReviewerGuidelines).
- *Our case:* P8 v2 B named the door in one line: "This turns a common argument ('lagged behaviour beats the population state, so no dynamics') into a checked bound" (`reviews/P8/own_v2/B/report.md` l.34). That was the publish rationale, but it sat under a 3/5. In P10 the reviewer removed the practical link ("Ridge regression beats every noise-model decoder", `reviews/P10/own_v1/A/report.md` l.47), and no one then said the paper no longer had a consequence.
- *Why:* "opens doors" is checkable. Name the two or three questions that became cheap. If none, the result closes a cell.

**1.6 Do not penalise a frog for not being a bird.**
- *From:*
  - Dyson, "Birds and Frogs": "It is stupid to claim that birds are better than frogs" (https://www.ams.org/notices/200902/rtx090200212p.pdf).
  - ARR H9: "A main track paper may well make a big contribution to a narrow subfield."
  - ICLR guide: "try to be open-minded about the value and interest a paper can hold for the entire ICLR community, even if it may not be very interesting for you."
- *Why:* the reach test can be over-applied. A deep, narrow result that kills a held claim in one subfield is "valuable" on eLife's scale. Judge the paper on the axis it chose, and say which axis that is.

**1.7 Significance verdicts are the noisiest thing reviewers produce, so argue them.**
- *Consistency experiments:*
  - NeurIPS 2014 and 2021: about half of the papers one committee accepted were rejected by the other (49.5%, 50.6%). Disagreement is highest for orals and spotlights (https://blog.neurips.cc/2021/12/08/the-neurips-2021-consistency-experiment/).
  - Cortes & Lawrence: "for accepted papers, there is no correlation between quality scores and impact" (https://arxiv.org/abs/2109.09774).
- *Individual cases:*
  - "A is for Absorption" was rejected at ICLR 2025 with 6/8/8/8, partly on clarity (https://openreview.net/forum?id=LC2KxRwC3n). It is listed as a NeurIPS 2025 oral the next cycle (seen in search, not opened).
  - "Don't trust your eyes" was rejected at 6/6/8/8 on the AC's unargued "not surprising and weak in terms of impact" (https://openreview.net/forum?id=OZWHYyfPwY). It was published at ICML 2024.
- *Nature editors' advice:* "substantiate every statement, be it about a weakness … or about the significance of the result … with detailed arguments" (https://blogs.nature.com/ofschemesandmemes/2016/11/04/what-makes-a-great-peer-reviewer-tips-from-nature-research-editors).
- *Why:* "important" or "incremental" without a reason is a coin flip in a confident voice.

## 2. Practices: is it already known? Is the question discriminating?

**2.1 "Already known" needs a reference, a figure number, and the direction of priority.**
- *Good:* P2 v1 A: "Hahn et al. already report decoding versus electrode count from random subsets on these same arrays (Fig. 6, Supp. Fig. 4) … That is the random-dropping curve that defines gamma here" (`reviews/P2/own_v1/A/report.md` l.86).
- *Good, external:* Large Language Monkeys reviewer W6hC: "alphacode [1] and others have figures that look almost identical scaling figures (Fig 6 in alphacode paper)" (https://openreview.net/forum?id=0xUEBQV54B&noteId=ACOpynxHdh).
- *Bad:* "Larger LMs do ICL differently" (ICLR 2025, https://openreview.net/forum?id=YzXPU3QRnL). A rating-1 review cited as prior work a 2024 paper written *to explain the submission's own 2023 preprint*.
- *Guidelines:* Nature: "If the conclusions are not original, please provide relevant references" (https://www.nature.com/nature/for-referees/how-to-write-a-report). ARR H3.
- *Why:* uncited "not novel" is unanswerable, and wrong priority is worse than silence.

**2.2 Then say whether what remains is worth a paper.**
- *From:* P2. The author accepted the Hahn point and narrowed novelty to three residues (`drafts/P2v2/files/review/AUTHOR_RESPONSE.md` l.43–48). Reviewers approved two rounds later, and the orchestrator parked it. All 8 P2 reports said the confirmatory wins were "close to built in" (`reviews/P2/own_v4/A/report.md` l.34). None asked whether the residue justified a paper.
- *Why:* narrowing a novelty claim is only half the job. Taste is the next sentence: "what remains is a paragraph in X" or "what remains is the result".

**2.3 Look for prior knowledge in the data provider's code and practice, not only in papers.**
- *From:* P16 v1 B found that block-onset baseline shifts were handled by the data authors' own released code (`normalize_tx`): "per-block re-estimation is existing practice" (`reviews/P16/own_v1/B/report.md` l.89–93). Similarly, P13 v1 A noted the positive recommendation "largely restates known practice" (`reviews/P13/own_v1/A/report.md` l.36).
- *Why:* in data-reuse research, yesterday's discovery is often today's preprocessing step. It is the fastest "already known" check, and agents miss it because it is not in the literature they search.

**2.4 Cite prior work when it predicts or contradicts the result, not as a ritual.**
- *Good:* in P19, Hahn was decisive because it predicted the opposite ("Gradual, partial loss is therefore the published expectation", `reviews/P19/own_v1/B/report.md` l.70). In U2 v3 the reviewer asked whether Safaie 2023 actually conflicts: its preserved dynamics are "what P7's direction-tuning floor would also produce" (`reviews/U2/own_v3/B/report.md` l.138–140).
- *Reflex:* Hahn 2026 appears in all 46 paper reports. P14 A asked a monkey-only paper to cite it, while P14 B wrote in the same round, "The package has only monkey data, so it cannot misrepresent Hahn. No action needed" (`reviews/P14/own_v1/B/report.md` l.29).
- *Why:* a literature comment should change what the reader believes about the claim.

**2.5 The best comment is a rival explanation concrete enough to test on the data in hand.**
- *P18 v1 A F10.* Filed as **minor**: "Instructed items repeat 16×, so the lookup template absorbs item-specific (including slow) trajectories. Every sentence is unique, so any non-compositional … trajectory … can only appear in the residual" (`reviews/P18/own_v1/A/report.md` l.55). The author: "Reviewer A's competing explanation … turned out to be largely right" (`drafts/P18v2/files/review/AUTHOR_RESPONSE.md` l.8). The title went from "isolated … but not attempted sentences" to "repeated … but not novel words or sentences".
- *P8 v1 A.* "Shared spikes or crosstalk across halves would produce exactly a concurrent, short-lived increment" (`reviews/P8/own_v1/A/report.md` l.66). This proved closer to P9's finding than the orchestrator's own global-arousal hypothesis (TASTE_PLAN.md l.243).
- *R7.* The reviewer's "stable behaviour plus linear encoding" null became the behaviour-template floor that P1, P6, P7 and P8 and the campaign principle rest on (`drafts/R7v2/files/review/AUTHOR_RESPONSE.md` l.57–62).
- *External:* ConvMixer, "they never decouple the gains of this two contributions … they should ablate only that change". The decision adopted it as title overclaiming (https://openreview.net/forum?id=TVHS5Y4dNvM).
- *Guidelines:* Chamberlin's multiple working hypotheses. Lipton & Steinhardt's "Failure to identify the sources of empirical gains" (https://arxiv.org/abs/1807.03341).
- *Why:* across ~120 reports, the highest-yield comment type. It is also where the next project comes from. Severity must follow consequence: a rival that could flip the headline is never "minor".

**2.6 Ask whether the headline comparison is expected under every live hypothesis.**
- *From:*
  - P8 v1 A: "a network that generates the movement passes the lag-filter test. So the central comparison … cannot tell a lag filter from movement-generating dynamics" (`reviews/P8/own_v1/A/report.md` l.102).
  - U2 v1 A: "The principle is an identifiability bound, not evidence against dynamics" (`reviews/U2/own_v1/A/report.md` l.124).
  - P3 v1 B: duration vs complexity, "Not separable with these data" (`reviews/P3/own_v1/B/report.md` l.151). This should have decided P3 and was logged as challenge C13.
- *Why:* non-discriminating tests are the commonest way to spend a week learning nothing. When reframed honestly ("a checked bound"), they can still be worth publishing, as P8 was.

**2.7 Flag a confound that recurs across papers as the campaign's next study.**
- *From:* "Species is also fully confounded with closed-loop control and with how well behaviour is measured (ρ = −0.77)" (`reviews/P11/own_v2/A/report.md` l.179). U2 v3 B repeats it (l.181). It was disclosed in abstracts but never launched as a study.
- *Why:* a reviewer who sees the same confound three times is looking at the most informative next experiment, not a limitation.

## 3. Practices: the next step, and check-ins on running work

**3.1 Recommend the next experiment that would most change the conclusion. Rank it above polish.**
- *Good:* P1 v1 A found that the data authors' Dryad deposit held five more participants than the authors said existed (`reviews/P1/own_v1/A/report.md` l.119–128). The revision ran "the out-of-sample BrainGate test in two new participants … pre-registered" (`drafts/P1v3/files/review/AUTHOR_RESPONSE.md` l.10–12). This is the best next-step comment in the archive.
- *Missed:* P12 v2 A N4 pointed to 12 unused sessions in the 1–6 month band, "where a stored map would matter most" (`reviews/P12/own_v2/A/report.md` l.155; B l.26). It was never launched.
- *Guidelines:* Platt, step 2 ("a crucial experiment … with alternative possible outcomes"). NeurIPS 2025: 3–5 questions "where a response from the author can change your opinion".
- *Why:* one discriminating experiment is worth more than ten rounds of wording.

**3.2 Do not let a follow-up launch on a claim whose rival has not been checked.**
- *P18 → P21:* P21 was chosen from P18 while P18 was still in review (TASTE_PLAN.md l.452–476). The review then showed most of the "sentence" residual was item novelty.
- *P14 → P20:* P20 was chosen before P14's reviews arrived. They said the decisive open question was scale ("the at-scale prediction is untested", `reviews/P14/own_v1/A/report.md` l.29). P20 went for breadth instead, and its reviewers repeated the scale point ("largely a re-measurement of P14", `reviews/P20/own_v1/B/report.md` l.40).
- *P19 → P22:* P22 launched after P19's review, and its design absorbed the review's mean-activity baseline. This is the one clean case.
- *Why:* in a long campaign the review is a steering input. Its most valuable output is often "wait — check X first".

**3.3 At a check-in, diagnose the stage before judging.**
- *From:*
  - Nanda, "Explore, Understand, Distill": "they think they are in the understanding stage, but are actually in the exploration stage … this is totally fine and normal!" and "Frequently ask yourself 'am I getting enough information per unit time?'" (https://www.alignmentforum.org/posts/hjMy4ZxS5ogA9cTYK/).
  - Alon on "the cloud", the confused middle of a project: "we have more space to see that problem C exists and may be more worthwhile than continuing to plod toward B" (https://doi.org/10.1016/j.molcel.2009.09.013).
- *Why:* demanding distillation-grade rigour during exploration kills good projects, and tolerating exploration-style drift late wastes compute. Judge exploration by information per hour, understanding by discriminating experiments, and distillation by compression.

**3.4 At a check-in, ask for three things: the live rivals, the prediction written before the next run, and a power check against a real positive control.**
- *From:*
  - Chamberlin warns that "a premature explanation passes into a tentative theory, then into an adopted theory, and then into a ruling theory" (Science 148:754, 1965 reprint).
  - Heilmeier: "What are the mid-term and final 'exams' to check for success?" (https://www.darpa.mil/about/heilmeier-catechism).
  - P17's "feasibility first" checked whether decoder parameters existed, not whether the test had power. The reviewers later found the simulation "about 10×" more sensitive than the real data (STATUS.md l.170; `reviews/P17/own_v1/A/report.md` l.57).
- *Why:* our uninformative nulls were predictable before the run: STATUS.md l.102 already notes "R3, R13 were predictably underpowered", and P16 (2% power) and P17 (bounds wider than the effect) followed.

**3.5 Use a pre-mortem and the outside view, but be slow to recommend a pivot.**
- *From:*
  - Klein: imagining the failure has already happened "increases the ability to correctly identify reasons for future outcomes by 30%" (https://hbr.org/2007/09/performing-a-project-premortem).
  - Kahneman & Lovallo on the inside view (https://ideas.repec.org/a/inm/ormnsc/v39y1993i1p17-31.html).
  - Schulman: "switching problems too frequently (and giving up on promising ideas) is a more common failure mode than not switching enough" (http://joschu.net/blog/opinionated-guide-ml-research.html).
  - Our base rate: "five clean negatives in a row … archives close to exhausted" (TASTE_PLAN.md l.388).
- *Why:* our own base rate is the outside view. When the last five studies on an archive were nulls, the sixth needs a reason to differ. Inside a project, though, persistence through the cloud is usually right.

**3.6 Ask for the paper outline at every check-in.**
- *From:* Whitesides treats the outline as a planning device (UNVERIFIED quote, AcaWiki summary verified). Mensh & Kording Rule 10: "if you … cannot describe the entire outline of a paper to a colleague in a few minutes, then clearly a reader will not be able to" (https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619).
- *Why:* an outline of a title-as-claim, one to three claims and a placeholder for the main figure shows the missing experiment more cheaply than reading logs. It also starts the readability work early.

## 4. Practices: can a human expert read it?

**4.1 A title is one claim that a reader could retell a year later.**
- *From:*
  - Mensh & Kording Rule 1: "Your communication efforts are successful if readers can still describe the main contribution of your paper to their colleagues a year after reading it", and "The title is the ultimate refinement of the paper's contribution."
  - Peyton Jones: "one clear, sharp idea" (https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/How-to-write-a-great-research-paper.pdf).
  - Operator rule: ≤ ~12 words, one claim (STATUS.md l.164).
  - Evidence that result titles work: "Short titles presenting results or conclusions were independently associated with higher citation counts" (Paiva et al. 2012, https://pmc.ncbi.nlm.nih.gov/articles/PMC3351256/). A randomised trial found "no evidence that the use of a declarative title affected readers' perceptions about study conclusions" (Wager et al. 2016, https://pmc.ncbi.nlm.nih.gov/articles/PMC5803632/).
- *Why:* the title is read a hundred times more often than the paper.

**4.2 When fixing a title, fix the claim, not the hedges.**
- *Best internal model:* P15 v1 A F2: "The title's single claim is contradicted by Finding 3 … This fixes the claim; it does not ask for hedges. One option, with 12 words and a single claim: 'Motor cortex onset activity adds no return information beyond the outward movement'" (`reviews/P15/own_v1/A/report.md` l.65).
- *Also good:* P13 v1 B: "does not improve" became "adds almost nothing" because the primary result was +1.6%, p = 0.018 (`reviews/P13/own_v1/B/report.md` l.95–97).
- *Also good:* P19: an interval on the authors' preferred estimate flipped "lies mostly outside" to "partly reuses" (`reviews/P19/own_v1/B/report.md` l.96–97).
- *Why:* a title that is wrong gets corrected by changing its verb, not by adding a parenthesis.

**4.3 Keep only the scope whose removal would make the title false. Check the noun and the verb.**
- *The P12 saga:*
  - The orchestrator shortened an approved 32-word title to 12 words, and the final check failed twice. The short title "dropped long-gap scope; at <1 week the map ~matches 30 s labels", then "must say unlabeled" (STATUS.md l.167–168).
  - The surviving title, "Months later, unlabeled map refitting does not replace a minute of labels", keeps exactly the two conditions under which the claim flips.
- *U2 v5:* shortening turned "population structure tested" into "monkey motor cortex" and "accounts for" into "explains". The reviewer: "This adds no hedge, number or scope clause; it corrects the object and the verb" (`reviews/U2/own_v5/A/report.md` l.133–149).
- *Why:* short and true are both required. Shortening widens claims silently, through the noun and the verb.

**4.4 The first paragraph states the finding. One figure carries it.**
- *From:*
  - Medawar: "The discussion which in the traditional scientific paper goes last should surely come at the beginning."
  - Mensh & Kording: "The abstract is, for most readers, the only part of the paper that will be read."
  - Peyton Jones: "Do not recapitulate your personal journey of discovery."
  - Nature referee guidance: "Is the abstract clear and accessible?"
  - Our history: no reviewer ever commented on the first paragraph or asked for a single main figure. Figure *titles* were checked as claims, and that worked: "Fig. 2B 'Consonant place: arrays disagree' keeps the array claim that the authors withdrew" (`reviews/P19/own_v1/A/report.md` l.83).
- *Why:* agents write in lab-notebook order. Readers need the reverse.

**4.5 State limits once, plainly, in their own place. Do not hedge every sentence.**
- *From:*
  - NeurIPS 2025: "authors should be rewarded rather than punished for being up front about the limitations."
  - Nanda distinguishes claim types (existence proof, systematic, narrow, hedged) and says to "Inform, not persuade" (https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/). The hedge is calibrated once, at the claim.
  - Hyland separates accuracy hedges from writer-protective hedges (UNVERIFIED wording).
  - Gopen & Swan: readers weight the "stress position" at the end of a sentence, so a trailing hedge takes the emphasis.
  - Our abstract ratchet: 53 "add … in the abstract" requests in one round. P3 v2's abstract carried five estimates of one ratio (`reviews/P3/own_v2/A/report.md`, A-F1).
- *Why:* each caveat a reviewer requests lands in the abstract, because agent authors accept nearly everything (P1–P10 responses). The reviewer must apply counter-pressure: one number in the abstract, the sensitivity range once in the limits.

**4.6 Label post hoc results by rule, not by round.**
- *From:* every P1–P10 paper and most R-series papers had a "post hoc result in title or abstract without label" finding. It is the commonest major finding in the archive (history notes, §3.5).
- *Why:* make it a standing rule: the title and first paragraph carry the pre-registered or primary result, and post hoc results go in the body, labelled. That saves a round per paper and keeps titles short.

**4.7 Report confusion as confusion.**
- *From:*
  - Noble, "Ten simple rules for writing a response to reviewers": "if the reviewer failed to understand something, the fault likely lies, at least in part, with you" (https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005730).
  - Hilbert: "what is clear and easily comprehended attracts, the complicated repels us."
  - The ICLR 2025 insurance-pricing meta-review: "These issues are not about writing but rather technical communication" (https://openreview.net/forum?id=Q7uE3M5aMD).
- *Our case:* the undefined coinage "Known components" went into two titles (P11, P18) without one reviewer asking what an outside reader would think it means.
- *Why:* readability is part of the evidence's reach. "I could not tell what X refers to after two readings" is a finding.

## 5. Practices: delivery

**5.1 Lead with the verdict and the one thing that would change it. Tag every point by consequence.**
- *From:* Bourne & Korngreen: "For each point, indicate how critical it is to your accepting the paper" and "fence-sitting prolongs the process unnecessarily" (https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0020110). Nature: "The primary purpose of the review is to provide the editors with the information needed to reach a decision."
- *Our mislabels:* P18 F10 was filed as minor and reversed the headline. P1 v3 B's "Say that the human–monkey difference is untested" was minor and non-blocking (`reviews/P1/own_v3/B/report.md` l.113). P1 published with the contrast, P7 was launched on it as a premise, and P7 was then published as the correction (STATUS.md l.152).

**5.2 Approve with the small fixes listed. Do not hold a round for a sentence.**
- *From:* "The task's rule is to approve only if nothing new is wrong, so I hold approval for this text fix" (`reviews/P2/own_v4/B/report.md` l.8). That was for a range of 0.12–0.17 vs 0.09–0.17, on a paper then parked. U2 v2–v6 followed the same rule, and each round's added prose carried new small errors.
- *Why:* rounds cost hours and each revision adds new surface. A senior colleague says "fix X on the way out".

**5.3 Check any wording you propose against the source as carefully as the authors' wording.**
- *From:* "So the error was partly induced by review" (`reviews/U2/own_v6/A/report.md` l.152). "The wording came from my round-2 suggestion" (`reviews/P17/own_v3/B/report.md` l.144).
- *Why:* agent authors paste reviewer wording verbatim.

**5.4 Be specific and brief. Length is not rigour.**
- *From:*
  - Goldberg et al.: reviews padded with "substantial amounts of non-informative content … are scored (statistically significantly) higher quality" (https://arxiv.org/abs/2311.09497).
  - Thakkar et al. (ICLR 2025, 20k reviews) targeted "vague or generic critiques"; 26.6% of reviewers given feedback updated their review (https://arxiv.org/abs/2504.09737).
  - Pangram estimated 21% of ICLR 2026 reviews were fully AI-generated, with AI involvement associated with longer reviews and higher scores (https://www.pangram.com/blog/pangram-predicts-21-of-iclr-reviews-are-ai-generated; detector caveats in arXiv 2603.20450).
  - An ICLR 2025 AC discounted a review judged LLM-generated: "the author chose not to engage" (https://openreview.net/forum?id=tp1QiTH2aa).
- *Why:* an AI reviewer is especially at risk of producing long, plausible, uncommitted text. Our reports averaged about 3,000 words and buried the one sentence that mattered.

---

## 6. Anti-patterns: rigorous-looking, but they waste time or make the paper worse

| # | Anti-pattern | Where seen | What goes wrong |
|---|---|---|---|
| A1 | **Uncited "not novel" / "well known"** | phi-1 reviewer zVvy, "low novelty, and the importance of data quality in LLMs is well known" (https://openreview.net/forum?id=Fq8tKtjACC&noteId=avM9prMWox); ARR H3 | Unanswerable. The Thakkar study's motivating complaint |
| A2 | **Prior work cited in the wrong direction of priority** | ICL review J5hP (https://openreview.net/forum?id=YzXPU3QRnL) | Penalises the originator |
| A3 | **Demanding the customary benchmark instead of testing the stated claim** | Mamba ICLR 2024 reviewer du8a demanded LRA for a pretraining-scale claim and misread H3 as missing. The AC still relied on it (https://openreview.net/forum?id=AL1fq05o7H) | Wrong paper rejected, by a confident wrong review |
| A4 | **Extra experiments as reasons to reject** | ARR H13 ("belong in the 'suggestions' section"); ICLR FAQ ("limited in scope and serve to more thoroughly validate existing results"); Ploegh, Nature 472:391 | Turns the paper into a different paper. Agents will literally comply |
| A5 | **"Not surprising" judged in hindsight** | ARR H1; "Don't trust your eyes" AC override | Pure noise in a confident voice |
| A6 | **Stacking qualifiers into titles** | P10 v1 B: "Label … as post hoc in the title … Say '1 person and 1 monkey (T7: no reproducible structure)'" (l.88), which produced "Mixed pre-registered result: in 1 person and 1 monkey, …" (27 words). P1 v1 B asked for CIs in the title (l.76). R14/R13/R19 responses | Correct and unreadable. No one can retell it |
| A7 | **Passing a title because it is correct** | P10 v4 A: "Title and abstract vs results: pass … The title begins 'Mixed pre-registered result'" (`reviews/P10/own_v4/A/report.md` l.117). Mechanical "N words, one claim, no semicolon" checks passed P14's "pretraining" and P16's "regardless", which the reviewers' own majors undermined | Form-checking replaces reading |
| A8 | **The abstract ratchet** | 53 "add … to the abstract" requests in one round, and no requests to cut | The finding drowns in its caveats |
| A9 | **Holding approval for one number or sentence** | P2 v4 B, P10 v3 A/B, U2 v2–v6 | Rounds spent; new errors introduced; often on papers later parked |
| A10 | **Packaging as content** | Hash inventories in 37/59 reports. "AGENTS.md has no section 3" in 26. Hard-coded paths in 34 that authors could not change without breaking pre-registration hashes (`drafts/P2v2/files/review/AUTHOR_RESPONSE.md` l.10–12) | Buries the taste sentence. Belongs in a separate integrity check |
| A11 | **Asking for appendices nobody reads** | Shipping and scoring every pre-look prediction (P10 v1 B F8). The new table was itself wrong in v3 (`reviews/P10/own_v3/B/report.md` l.5) | New review surface, new error, one more round |
| A12 | **Severity set by type, not consequence** | P18 F10 ("minor") reversed the headline. Packaging items were sometimes rated major | The verdict-relevant point is skipped by a reader skimming majors |
| A13 | **Hedged non-verdict** | phi-1 reviewer DYsB, "I don't see strong weaknesses in this paper" at 6. Our 114/118 "3/5" | Gives the decision-maker nothing |
| A14 | **Correct, careful, beside the point** | P2: eight reports, four rounds, two approvals, then parked. No one asked whether a paper should exist | The charter's "true and worthless", reproduced by review |
| A15 | **Steering authors toward the reviewer's hypothesis** | Bourne & Korngreen: "do not push your own opinion or hypotheses" | Agent authors adopt it wholesale |
| A16 | **Taste labels that outrun the review** | The orchestrator's "kills slow-drift-as-learning" (P16, at 2% power) and "five clean negatives" (including P16, P17) | Overclaiming moves from the paper into the campaign narrative |

---

## 7. Tensions to keep visible (do not average them)

- **Short titles vs true titles.** Resolved by 4.3: keep only the scope whose removal makes the claim false. P12 needed two scope words, and the subject IDs belong in the abstract.
- **Surprise vs hindsight.** The charter asks "surprising before one looks". ARR H1 warns that "not surprising" is mostly hindsight. Resolved by 1.3: use the stored pre-look confidence, or the reviewer's own prediction written before reading the results.
- **Nulls.** The charter calls a null on an unheld hypothesis slop. PLOS ONE and Scientific Reports publish nulls on soundness alone, because "the research community will make this judgement after publication". For an internal campaign with a public feed, the verdict can be "park" without calling the work wrong. Say which.
- **Pivot vs persist.** Alon's problem C argues for switching when something better appears; Schulman finds switching too often is the commoner failure. At a check-in, recommend a pivot only when the new problem dominates on both interest and feasibility, which is Alon's Pareto front and ON_TASTE §II.
- **Significance is noisy.** Half of accepts flip between committees. A taste verdict must therefore be argued in a sentence a reader could disagree with. It should never be a bare score.

---

## Appendix A. Title evolution in our campaign (word counts)

| Paper | First title (words) | Final title (words) | What moved it |
|---|---|---|---|
| P1 | 29 | 29 | Overclaims removed; numbers, "index" and a pre-registration label added |
| P2 | 33 | 32 (parked) | "targeted", subject IDs, "2 of 6 pre-registered tests failed" added |
| P3 | 27 | 25 | Monkey clause removed; "Pre-registered test in one human", "with only one lines session" added |
| P10 | 29 | 27 (parked) | "Mixed pre-registered result:" prefix added |
| P11 | 34 | 12 | Operator rule; reviewer: the split is "in a ratio, not in absolute unexplained variance" |
| P12 | 36 | 32 → 12 → 10 → 12 | Two final checks failed on dropped scope; "Months later, unlabeled map refitting does not replace a minute of labels" |
| P15 | 12 | 12 | Claim fixed, not hedged: "…at outward onset carries no trial-specific return timing" |
| P18 | 10 | 12 | Rival explanation: "repeated … but not novel words or sentences" |
| P19 | 12 | 11 | CI flipped the direction: "mostly outside" → "partly reuses" |
| U2 | 19 | 23 → 14 → 12 | Overclaim blocked; then shortening widened the noun and verb, and review restored them |

Source: history notes (`reviews/*/own_v*/*/report.md` headers; `drafts/*/files/review/AUTHOR_RESPONSE.md`).

## Appendix B. Sources not used directly, or with caveats

- **Unverified, do not quote verbatim:** Kluger & DeNisi 1996 (feedback that targets the self hurts performance), Hyland's hedge typology, Whitesides' "archival device" line.
- **ICLR 2026:** the identity leak led to scores being reset to pre-rebuttal and ACs being reassigned (https://blog.iclr.cc/iclr-2026-response-to-security-incident/). This is relevant only as a reminder that the decision-maker may read the review cold, so the review must stand alone. No individual 2026 AC override could be verified.
- **Unverified title:** "Reviewer 2 must be stopped" is a Facebook group, not a Nature editorial. Peterson 2020 found Reviewer 3, not 2, to be the outlier (https://ideas.repec.org/a/bla/socsci/v101y2020i4p1648-1652.html). Define anti-patterns by behaviour, not by persona.

## Part 4. Taste and readability: examples


*Six examples of good feedback, then three of bad. Each quote gives its source. "Adapted" means it is rewritten from our history in the voice the guide asks for, and the original is quoted beside it.*

---

## Good

### 1. Name the prior figure, give the null model, ask for the one test that matters
*Large Language Monkeys, ICLR 2025, reviewer W6hC* (https://openreview.net/forum?id=0xUEBQV54B&noteId=ACOpynxHdh)

> "The paper needs to be careful about claims of novelty. … alphacode [1] and others have figures that look almost identical scaling figures (Fig 6 in alphacode paper) … this is totally the expected behavior for computing pass@k for independent bernoulli samples, no LLMs needed. For example, try running this numpy code … The usual usefulness of pre-training scaling laws is to predict the optimal model size at a FLOP budget beyond those used for training. This kind of extrapolation is not tested in the paper."

**Why it is good.** It does the whole taste job in one paragraph:
- *Already known*, with a figure number.
- *Not discriminating*: a null model of coin flips produces the same curve, and the reader can run it.
- *Next step*: the extrapolation test that would make the "law" worth having.

The AC's decision followed this breakdown. The paper was rejected because "the only non-trivial contribution is the scaling curve and its claimed predictive power".

### 2. Fix the title by fixing the claim
*P15 v1, reviewer A, F2* (`reviews/P15/own_v1/A/report.md` l.65)

> "The title's single claim is contradicted by Finding 3. Onset activity does predict the absolute return direction (median R² 0.55, 0.57 and 0.76). What is supported is that it adds nothing beyond the outward target and movement. This fixes the claim; it does not ask for hedges. One option, with 12 words and a single claim: *'Motor cortex onset activity adds no return information beyond the outward movement'*."

**Why it is good.**
- It points to the sentence in the paper that falsifies the title.
- It changes the verb instead of adding a parenthesis.
- It offers a replacement that a reader could retell.

The paper published with a 12-word title that makes a true claim.

### 3. A rival explanation, delivered as the next experiment (adapted)
*P18 v1, reviewer A, F10, filed as "minor"* (`reviews/P18/own_v1/A/report.md` l.55)

> "Instructed items repeat 16×, so the lookup template absorbs item-specific (including slow) trajectories. Every sentence is unique, so any non-compositional sentence-specific trajectory … can only appear in the residual, and it would look slow, shared and high-dimensional."

The author's reply: "Reviewer A's competing explanation … turned out to be largely right" (`drafts/P18v2/files/review/AUTHOR_RESPONSE.md` l.8). The headline moved from "sentences" to "novel words or sentences".

**Adapted, as it should have been delivered.**

> *Verdict: revise. The headline may not survive one check.* Your words repeat 16 times and your sentences never repeat. So the template can memorise each word's slow trajectory but never a sentence's, and that asymmetry alone would leave a slow, shared, high-dimensional "sentence" residual. You can test it with the data you have: compare novel words with repeated ones. If novel words leave the same residual, the finding is about novelty, not sentences, and the title should say so. Run this before anyone builds a sentence-planning study on the result.

**Why it is good.**
- The original found the design asymmetry, which is the hardest part.
- The adapted version puts that point in the place a decision-maker reads first.
- It turns it into a test that can be run.
- It prevents what actually happened next: P21 was launched on the sentence claim before this review came back.

### 4. When a null earns a page, and when it does not (a pair)
*P13 v1, reviewer B* (`reviews/P13/own_v1/B/report.md` l.66), published:

> "A pre-registered, well-powered negative result: the CI upper bound is 2.1%, against a 10% bar that the future-using version (16%) shows was reachable."

*P17 v1, reviewer A* (`reviews/P17/own_v1/A/report.md` l.57), parked:

> "Scaled to the real positive control, the real upper bounds … **do not exclude full compensation**."

**Why it is good.** Both reviewers put the null next to a positive control from the same pipeline. One sentence each tells the reader whether the silence means *nothing is there* or *we could not have heard it*.

The only failure was what came after. Both papers were then rated 3/5, so the verdict, which these sentences already implied, had to be reached later by someone else. Say it: *"Publish: a powered dead end on a hypothesis BCI groups act on."* *"Park: these data cannot answer the manifold question."*

### 5. The null nobody held
*Revisiting the Superficial Alignment Hypothesis, ICLR 2025, meta-review* (https://openreview.net/forum?id=SIzjhS9kEF)

> "the superficial alignment hypothesis itself was not really accepted as an established finding in the community, and thus the results aren't really surprising (my sense is that the null hypothesis in the community is still that post-training alignment changes the model capabilities substantially …)."

**Why it is good.**
- It answers Platt's question, "which hypothesis does this kill, and who held it?", with a claim about what the community actually believed before the paper.
- That claim can be checked and disputed, unlike "not surprising" judged in hindsight.
- In the same meta-review the AC openly discounts a review that "seemed to be a low effort review".

### 6. A verdict and a check-in, in four sentences each (adapted)
**Verdict on P2** (eight reports over four rounds, none asking whether it should be a paper; parked as soon as review ended):

> *Park; fold into a stability paper.* Hahn et al. already show the random-dropping curve on these arrays (Fig. 6), and your confirmatory wins are close to built in, as you say yourself. What remains is that day-1 electrode ranks stay useful for about 3 years. That is a good paragraph, not a paper. The rest of the package is correct, and nothing else needs fixing.

The ingredients are quoted from `reviews/P2/own_v1/A/report.md` l.86 and `reviews/P2/own_v4/A/report.md` l.34. Only the verdict is new.

**Check-in before P20 launched** (P14's reviews arrived after the launch):

> *Wait an hour.* P14's reviewers say the open question is scale: at this size, unit-ID adaptation does not beat training from scratch. A second small model family re-uses P14's checkpoints and will mostly re-measure P14. If one run can be made 10× larger, that run decides whether "foundation-model gains are behaviour statistics" is worth saying. Breadth can follow.

The ingredients are quoted from `reviews/P14/own_v1/A/report.md` l.29 and `reviews/P20/own_v1/B/report.md` l.40. Each is a sentence the campaign needed and nobody wrote.

---

## Bad

### B1. "Not novel", with no citation, or with the wrong one
*phi-1, ICLR 2024, reviewer zVvy* (https://openreview.net/forum?id=Fq8tKtjACC&noteId=avM9prMWox):

> "The paper has low novelty, and the importance of data quality in LLMs is well known."

*"Larger LMs do in-context learning differently", ICLR 2025, reviewer J5hP, rating 1, confidence 5* (https://openreview.net/forum?id=YzXPU3QRnL):

> "these experiments or something similar has been presented here before: https://neurips.cc/virtual/2023/76728."

**What is wrong.**
- The first names no paper and no claim, so the authors cannot answer it.
- The second names a paper, but that paper was written to explain the submission's own 2023 preprint. Priority runs the other way.
- Both are confident, and both shaped the decision: the AC agreed with J5hP while calling the review "perhaps overly harsh".

**Better.** Name the claim that is not new, and give the figure that showed it, with dates.

### B2. Correct qualifiers, stacked until no one can read the title
*P10 v1, reviewer B* (`reviews/P10/own_v1/B/report.md` l.88):

> "Label the per-electrode-plus-kernel conclusion as post hoc in the title, or make the title neutral. Say '1 person and 1 monkey (T7: no reproducible structure)'."

The result, which the same review process passed in v4 because it was accurate (`reviews/P10/own_v4/A/report.md` l.117):

> "Mixed pre-registered result: in 1 person and 1 monkey, unexplained electrode correlations stayed predictable 0.5-2 years later; post hoc, per-electrode loadings plus a distance kernel explained most" (27 words)

**What is wrong.**
- Every clause is true, and the whole is unreadable.
- No expert could retell it a year later.
- Its prefix announces that the paper does not know what it found.

The review checked the title as a contract when it should have read it as a sentence. The real problem was taste: the same reviews had shown that the interesting "individual-specific" loading tracked electrode impedance. The right comment was not "add a label" but "the claim is gone; say what remains, or park".

**Better.** Keep one claim. Put the scope in the abstract and the post hoc material in the body.

### B3. Careful, correct, and beside the point
*P2 v4, reviewer B* (`reviews/P2/own_v4/B/report.md` l.8):

> "The task's rule is to approve only if nothing new is wrong, so I hold approval for this text fix. If '0.12–0.17' becomes '0.09–0.17' (or equivalent) in both places and nothing else changes, I expect to approve."

**What is wrong.**
- The fix is real, but it costs a full round on a paper that the orchestrator parked in the same log entry that recorded this review (STATUS.md l.142).
- In eight reports and four rounds, no one asked whether the paper should exist.
- This is the charter's "correct, careful, yet unnecessary result", reproduced by the review process.

**Better.** Approve with the fix listed, or better still, give the verdict of example 6.

## Part 5. Calibration (6 December 2026)

Test set: 20 eLife reviewed preprints first published after 1 July 2026 (after the model's training cutoff), stratified by eLife's significance and strength labels; reviewers saw only the article text. Two arms, each a fresh session per paper on separate machines: guided (this guide) and baseline (a careful generic reviewer). One guided run failed (n = 19 for paired comparisons).

| Measure | Guided | Baseline |
| --- | --- | --- |
| Strength of evidence vs eLife, rank correlation | 0.72 | 0.44 |
| Strength within one step | 74% | 60% |
| Significance vs eLife, rank correlation | 0.13 | 0.18 |
| Significance within one step | 89% | 90% |
| Bias (steps, both scales) | harsher than eLife | harsher than eLife |
| Recall of eLife reviewers' main concerns (blind judge) | 0.72 | 0.71 |
| Share of points judged substantive | 1.00 | 0.98 |

Paired difference in concern recall: +0.003 (95% bootstrap CI -0.06 to +0.07); guided ahead on 6 papers, tied on 7, behind on 6.

Reading: the base model is already a strong technical reviewer; the guide does not raise recall, but it calibrates strength-of-evidence judgements much better. Neither arm predicts eLife's significance label. Both miss interpretive and biological concerns (evolutionary overreach, novelty, biological plausibility read from inside the field) and requests to compare with the field's gold-standard method; two lines were added to REVIEWER.md for these. On papers eLife judged mildly, both reviewers were harsher and still substantive, so recall understates them there. n = 19-20: treat as preliminary.
