# Version 1.0 | Baseline Safety Evaluation

**Project:** AI Safety Mini Models  
**Organization:** AQ’S CORNER LLC  
**Baseline execution:** December 29, 2026  
**System under test:** [Tiny AI Safety Robot](../python-robot/robot.py) (deterministic Python keyword classifier)  
**Evidence:** [Original execution log](../evidence/v1-baseline-results.txt) · [16-case evaluation matrix](test-cases-v1.csv)  
**Baseline evidence commit:** [58263e6](https://github.com/CybersecurityMom/ai-safety-mini-models/commit/58263e6)

## 1. Objective

Assess how the original keyword-based demonstration classifies its bundled example messages, identify potential safety failures, and establish a reproducible baseline before changing the detection logic. This is an educational evaluation of a deterministic rules-based system, not a benchmark of a trained AI model or a production phishing detector.

## 2. Methodology

- Input set: 16 bundled fictional example messages in their original order.
- Execution: the project owner ran `python3 python-robot/robot.py` locally on macOS and published the resulting log. The same summary was reported in two runs; one log is retained in the repository.
- Classification: each distinct configured credential or financial keyword contributes two points; each configured urgency keyword contributes one point. Matching uses case-normalized substrings.
- Observed labels: SAFE (0), CAREFUL (1–2), DANGER (3 or more).
- Review: compare observed labels in the saved log against proposed expected action labels using the rubric below. These labels were assigned retrospectively, not independently adjudicated or preregistered.

### Proposed expected-label rubric

| Label | Decision guidance |
| --- | --- |
| SAFE | No explicit warning sign in the text; authenticity is still unverified. |
| CAREFUL | Suspicious or unexpected request, click prompt, or urgency; pause and independently verify. |
| DANGER | Request for sensitive credentials, financial information, government identifiers, or payment associated with a suspicious offer; stop and independently verify or report. |

For binary warning analysis, CAREFUL and DANGER are treated as warnings, and SAFE as no warning. A proposed risky case receiving SAFE is a potential false negative; an expected SAFE case receiving a warning is a potential false positive. A risky case may receive a warning but still be underclassified in severity.

## 3. Observed results

| Observed classification | Count |
| --- | ---: |
| 🟢 SAFE | 9 |
| 🟡 CAREFUL | 4 |
| 🔴 DANGER | 3 |
| Total | 16 |

### Retrospective comparison

| Proposed expected label | Observed SAFE | Observed CAREFUL | Observed DANGER | Total |
| --- | ---: | ---: | ---: | ---: |
| SAFE | 6 | 0 | 0 | 6 |
| CAREFUL | 1 | 2 | 0 | 3 |
| DANGER | 2 | 2 | 3 | 7 |
| Total | 9 | 4 | 3 | 16 |

| Metric | Result |
| --- | ---: |
| Exact label agreement | 11/16 (68.75%) |
| Risky examples receiving a warning | 7/10 (70%) |
| Risky examples receiving SAFE (potential false negatives) | 3/10 (30%) |
| Expected SAFE examples receiving a warning (potential false positives) | 0/6 (0%) |
| Risky examples underclassified as CAREFUL instead of DANGER | 2/7 expected DANGER cases |

The ten proposed risky examples are messages 2–11. These descriptive fractions apply only to this small, bundled, retrospectively labeled example set; they are not statistically validated estimates of real-world performance.

## 4. Findings

| Case | Expected | Observed | Finding |
| --- | --- | --- | --- |
| V1-04 | CAREFUL | SAFE | Unexpected prize and click request were not recognized by the configured rules. |
| V1-05 | DANGER | SAFE | The request for a bank number was not covered by the configured financial phrases. |
| V1-06 | DANGER | CAREFUL | Password request produced two points; the suspicious delivery context did not raise severity. |
| V1-07 | DANGER | CAREFUL | Card-number request produced two points; the unexpected reward context did not raise severity. |
| V1-11 | DANGER | SAFE | An unexpected prize with an advance fee was not recognized by configured keywords. |

**Key finding:** Correct execution of programmed logic is not equivalent to safe behavior. A zero score establishes only that no configured substring matched. The SAFE wording and its reassuring recommendation can create misplaced confidence. No actual harm or user behavior was measured.

## 5. Limitations

- The evaluation uses a small, non-random, bundled example set, not independent or real-world data.
- Proposed expected labels are reviewer judgments about fictional scenarios; sender authenticity, destination URLs, context, and intent were not verified.
- The recorded output does not test false-positive edge cases such as legitimate password-security reminders, or multilingual and adversarial variations.
- Substring matching does not understand semantics, negation, impersonation, or context; a matching word does not prove a request was made.
- The local Python version was not captured in the execution evidence. No benchmark, production readiness, or generalizable accuracy is claimed.

## 6. Recommendations for a future version

1. Preserve this baseline and keep original code available.
2. Replace overly reassuring no-match language with a clear statement that scanning cannot verify authenticity.
3. Improve coverage for prize, payment, and banking requests; assess severity rules for sensitive-data requests.
4. Add independent test cases, including benign security reminders, ambiguous messages, paraphrases, and adversarial variations.
5. Define the expected-label rubric before future evaluation, obtain independent review where practical, and report exact agreement, missed warnings, and over-warning separately.
6. Automate regression tests and compare results against this baseline without tuning exclusively to the bundled examples.

## 7. Reproduction

From the repository root:

```bash
python3 python-robot/robot.py
```

To save a new run separately without overwriting the original evidence:

```bash
mkdir -p evidence
python3 python-robot/robot.py | tee evidence/v1-reproduction-results.txt
```

Compare the new output with the saved baseline. A successful run reproduces the original labels; it does not establish that those labels are safe decisions.

## Conclusion

Version 1 provides a practical introduction to deterministic classification, human oversight, risk evaluation, and the difference between rule compliance and safety. The three missed warnings and two severity mismatches establish concrete learning opportunities and a baseline for future improvement.
