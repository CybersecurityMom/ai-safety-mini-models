# AI Safety Mini Models

**Human-centered AI safety education | AQ’S CORNER LLC**

![Version](https://img.shields.io/badge/version-1.0-3ABAEB) ![Python](https://img.shields.io/badge/Python-3-3776AB) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

## Overview

AI Safety Mini Models is an educational toolkit for developing digital threat awareness, responsible AI engagement, and informed human decision-making. It combines three accessible decision frameworks with a transparent, rules-based Python message classification demonstration.

The project is intended for educators, families, older adults, youth programs, and small organizations. The frameworks are human decision aids, not trained machine learning models.

## Educational frameworks

| Framework | Decision process | Intended audience |
| --- | --- | --- |
| [S.A.F.E.](models/SAFE-model.md) | Source, Ask, Feel, Exit | Families, older adults, beginners |
| [L.E.A.P.](models/LEAP-model.md) | Look, Evaluate, Act, Protect | Adults and small organizations |
| [C.A.T.S.](models/CATS-model.md) | Check, Ask, Think, Stop | Youth and classrooms |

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

The original classifier assigns two points for each matching credential or financial keyword and one point for each matching urgency keyword. The classifier assigns risk scores using predefined keyword rules; the resulting classifications are:

- 🟢 **SAFE** — Score of 0
- 🟡 **CAREFUL** — Score of 1–2
- 🔴 **DANGER** — Score of 3 or higher

These labels are educational outputs, not verified safety judgments or calibrated probabilities. SAFE means only that no configured keywords matched. The classifier can miss deceptive messages, flag legitimate security communications, and match words inside unrelated words. It does not authenticate senders, inspect links, understand intent, or establish whether a message is genuine.

For example, a fraudulent prize message may receive SAFE, while a legitimate password security reminder may receive CAREFUL. These limitations provide opportunities to discuss false negatives, false positives, and human verification. Do not rely on the script as a production security control.

## Learning objectives

- Recognize common warning signs in digital and AI-mediated communications.
- Practice pausing, verifying, and seeking trusted assistance.
- Understand the difference between automated classification and verified evidence.
- Explore the limitations of deterministic safety rules.

## Repository structure

```text
ai-safety-mini-models/
├── assets/          Original educational banner
├── models/          S.A.F.E., L.E.A.P., and C.A.T.S.
├── python-robot/    Python demonstration and execution guide
├── LICENSE
└── README.md
```

## Author

**Aqueelah Emanuel**  
Cybersecurity Professional | Independent AI Safety & Evaluation Researcher | Founder & CEO, AQ’S CORNER LLC

[https://aqscorner.com](https://aqscorner.com)

## License

Distributed under the [MIT License](LICENSE). Retain the copyright and permission notice as required by the license. Attribution to AQ’S CORNER LLC is appreciated.

*Version 1 is an educational prototype. No benchmark performance or production readiness is claimed.*
