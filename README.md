# Clinical Cybersecurity Microlearning

**Scenario-Based Cybersecurity Microlearning for Nursing Students**  
Group 2 · Work-in-Progress Study

## Overview

This project is a lightweight, interactive cybersecurity microlearning prototype designed for nursing students preparing for clinical practice. It provides realistic healthcare scenarios in which learners can practise cybersecurity decision-making without exposing real patient information or clinical systems.

The prototype complements theoretical cybersecurity education through practical decisions, consequence-based feedback and reflection.

## Features

- Three interactive healthcare cybersecurity scenarios.
- Multiple-choice clinical decisions with varied correct-answer positions.
- Choice-specific consequences and explanatory feedback.
- Recommended security practices and XiA learning outcome mappings.
- Optional reflection questions.
- Progress indicator, completion summary and restart functionality.
- Responsive interface with no external dependencies.

## Getting Started

### Requirements

- A modern web browser, such as Vivaldi, Chrome, Firefox, Edge or Safari.
- JavaScript enabled.

### Running the Prototype

1. Download `nursing_prototype_formatted.html`.
2. Open the file in your web browser.
3. Select a clinical decision and submit your answer.
4. Review the consequence, feedback and learning outcomes.
5. Complete the optional reflection and continue to the next scenario.

No installation, server, database, account or internet connection is required.

## Learning Flow

```text
Situation
    ↓
Decision
    ↓
Consequence
    ↓
Feedback
    ↓
Reflection
```

Each scenario follows the same structured learning process to encourage learners to consider the consequences of cybersecurity decisions in clinical environments.

## Scenarios and XiA Learning Outcomes

| Scenario | Learning focus | XiA learning outcomes |
| --- | --- | --- |
| Suspicious message during clinical practice | Phishing recognition, trusted verification and credential protection | TGC_2-LO1, TGC_4-LO1 |
| Unattended patient records | Patient confidentiality and secure workstation use | TGC_4-LO1, TGC_4-LO2 |
| Sharing patient information | Secure communication and appropriate information handling | TGC_1-LO2, TGC_4-LO1, TGC_4-LO2 |

## Research Objectives

The project aims to explore the perceived realism, usefulness and relevance of scenario-based cybersecurity microlearning for nursing students.

1. How do nursing students perceive the usefulness and realism of scenario-based cybersecurity microlearning?
2. Which features of the project do nursing students consider most useful for preparing for clinical practice?

## Technical Implementation

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure and learning interface |
| CSS3 | Responsive layout and visual styling |
| JavaScript | Scenario rendering, decision handling, feedback, reflection and progress tracking |

The application is self-contained in a single HTML file. Scenario content is defined in JavaScript objects, while answer ordering and feedback mappings are handled programmatically.

### Project Structure

```text
.
├── README.md
└── nursing_prototype_formatted.html
```

### Customisation

To modify the prototype, open the HTML file in a code editor. The `scenarios` array contains scenario descriptions, answer options, consequences and reflection questions. The `orders` array controls answer positions, and the `learning` array defines learning benefits and XiA mappings.

When adding or changing answers, ensure that the associated consequences and correct-answer indices remain consistent.

## Revisions Following Peer Feedback

- Varied the positions of recommended answers to avoid a predictable answer pattern.
- Added explicit learning benefits to scenario feedback.
- Added relevant XiA learning outcome identifiers.
- Retained the original three-scenario scope and learning flow.
- Reformatted the source code to improve readability and maintenance.

## Formative Evaluation

The planned evaluation involves 3–5 nursing students completing short cybersecurity scenarios and providing feedback on realism, clarity, usability and relevance to clinical practice.

Quantitative responses can be summarised descriptively, while open-ended responses can be grouped into recurring themes to guide further development. Evaluation responses are intended to be collected separately; the prototype does not include an evaluation submission or export system.

## Privacy and Ethics

All scenarios use fictional information. The simulated phishing address uses a reserved `.example` domain and is displayed as text. The prototype does not require credentials, transmit responses or connect to clinical systems. Reflection responses are held in memory during the session and are not permanently saved.

## Limitations

This is a work-in-progress educational prototype, not a production learning management system or clinical cybersecurity tool. It does not establish long-term learning effectiveness, behavioural change or professional competence. Empirical findings should only be reported once participant evaluation data has been collected and analysed.

## Project Status

The interactive prototype is implemented and intended for formative user evaluation and further refinement.
