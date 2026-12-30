<p align="center">
  <img src="assets/v1-branded-header.svg" width="100%" alt="AQ’S CORNER LLC — AI Safety Mini Models. Human-centered AI safety education. Recognize, evaluate, protect.">
</p>

# AI Safety Mini Models

**Human-centered AI safety education | AQ’S CORNER LLC**

![Version](https://img.shields.io/badge/version-1.0-3ABAEB) ![Python](https://img.shields.io/badge/Python-3-3776AB) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

## Overview

AI Safety Mini Models is an educational toolkit for developing digital threat awareness, responsible AI engagement, and informed human decision-making. It combines three accessible decision frameworks with a transparent, rules-based Python message classification demonstration.

The project is intended for educators, families, older adults, youth programs, and small organizations. The frameworks are human decision aids, not trained machine learning models.

## Educational frameworks

<table>
  <thead>
    <tr>
      <th align="center" width="33%"><a href="models/SAFE-model.md"><img src="assets/v1-safe-icon.svg" width="64" height="64" alt="Shield icon"><br>S.A.F.E.</a></th>
      <th align="center" width="33%"><a href="models/LEAP-model.md"><img src="assets/v1-leap-icon.svg" width="64" height="64" alt="Decision layers icon"><br>L.E.A.P.</a></th>
      <th align="center" width="33%"><a href="models/CATS-model.md"><img src="assets/v1-cats-icon.svg" width="64" height="64" alt="Graduation cap icon"><br>C.A.T.S.</a></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>Families &amp; older adults</strong><br>Source · Ask · Feel · Exit</td>
      <td align="center"><strong>Adults &amp; organizations</strong><br>Look · Evaluate · Act · Protect</td>
      <td align="center"><strong>Youth &amp; classrooms</strong><br>Check · Ask · Think · Stop</td>
    </tr>
    <tr>
      <td align="center">Pause and verify suspicious messages.</td>
      <td align="center">Make informed decisions when using AI and digital tools.</td>
      <td align="center">Recognize unsafe requests and ask a trusted adult.</td>
    </tr>
  </tbody>
</table>

---

## 🤖 Python Robot: Technical Demonstration

The [Python robot](python-robot/robot.py) demonstrates how a deterministic keyword-based classifier assigns message risk labels. It uses weighted indicators associated with credentials, financial information, and urgency.

### Quick start

Requires Python 3. No third-party Python packages are needed.

```bash
git clone https://github.com/CybersecurityMom/ai-safety-mini-models.git
cd ai-safety-mini-models
python3 python-robot/robot.py
```

On Windows, use `py python-robot/robot.py` if the Python launcher is installed.

The script processes bundled example messages and prints classifications, explanations, recommendations, and a summary. See the [execution guide](python-robot/instructions.md).

## Methodology and limitations

The original classifier assigns two points for each matching credential or financial keyword and one point for each matching urgency keyword; the resulting classifications are:

- 🟢 **SAFE** — Score of 0
- 🟡 **CAREFUL** — Score of 1–2
- 🔴 **DANGER** — Score of 3 or higher

These labels are educational outputs, not verified safety judgments or calibrated probabilities. SAFE means only that no configured keywords matched. The classifier can miss deceptive messages, flag legitimate security communications, and match words inside unrelated words. It does not authenticate senders, inspect links, understand intent, or establish whether a message is genuine.

For example, a fraudulent prize message may receive SAFE, while a legitimate password security reminder may receive CAREFUL. These limitations provide opportunities to discuss false negatives, false positives, and human verification. Do not rely on the script as a production security control.

## Version 1.0 baseline evaluation

The original classifier was evaluated using its 16 bundled example messages. The recorded output contains nine SAFE, four CAREFUL, and three DANGER classifications.

A retrospective comparison against proposed expected labels found that seven of ten suspicious examples received a warning (70%), while three received SAFE. Two additional cases were underclassified as CAREFUL rather than DANGER. These results describe this small educational example set only; they are not validated real-world accuracy measurements.

| Resource | Purpose |
| --- | --- |
| [Baseline execution evidence](evidence/v1-baseline-results.txt) | Original recorded output |
| [Evaluation test cases](evaluation/test-cases-v1.csv) | All 16 inputs, proposed expected labels, observed labels, and comparison |
| [Evaluation report](evaluation/v1-evaluation-report.md) | Methodology, findings, limitations, and recommendations |
| [Changelog](CHANGELOG.md) | Version history |

## Learning objectives

- Recognize common warning signs in digital and AI-mediated communications.
- Practice pausing, verifying, and seeking trusted assistance.
- Understand the difference between automated classification and verified evidence.
- Explore the limitations of deterministic safety rules.

## Repository structure

```text
ai-safety-mini-models/
├── assets/          Branded header, framework icons, and original banner
├── evidence/        Original baseline execution log
├── evaluation/      Test cases and baseline evaluation report
├── models/          S.A.F.E., L.E.A.P., and C.A.T.S.
├── python-robot/    Python demonstration and execution guide
├── CHANGELOG.md
├── LICENSE
└── README.md
```

---

## Author

**Aqueelah Emanuel**  
Cybersecurity Professional | Independent AI Safety & Evaluation Researcher | Founder & CEO, AQ’S CORNER LLC

[https://aqscorner.com](https://aqscorner.com)

## License

Distributed under the [MIT License](LICENSE). Retain the copyright and permission notice as required by the license. Attribution to AQ’S CORNER LLC is appreciated.

*Version 1 is an educational prototype. No benchmark performance or production readiness is claimed.*
