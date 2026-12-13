# ChatGPT Solves All Tested Qiskit Homework Assignments

**Reproducibility artifacts for a directed research study on AI resilience in quantum-programming education**

[![Paper](https://img.shields.io/badge/Paper-arXiv%3A2608.19707-b31b1b)](https://arxiv.org/abs/2608.19707)
![Python](https://img.shields.io/badge/Python-Research%20tooling-3776ab)
![Qiskit](https://img.shields.io/badge/Qiskit-Quantum%20software-6929c4)

**Authors:** Alexei Kaltchenko and Gurnivaj Tiwana  
**Research context:** CP493 Directed Research, Spring 2026

## Overview

Can an introductory quantum-programming assignment remain autogradable while discouraging a student from outsourcing the complete solution to ChatGPT?

This project designed and evaluated three personalized, execution-oriented Qiskit homework packages. They incorporated seeded parameters, measurement mappings, simulator execution, structured JSON answers, hidden grading references, and reflection requirements. Some exercises also offered optional IBM Quantum hardware execution.

**Main finding:** For each of three *fixed, student-visible assignment instances*, 50 separate ChatGPT sessions were tested. All **150/150 final artifacts executed and passed their respective graders**. Nine sessions (three per assignment) have detailed archived evidence. This is a result about the **tested instances and grading criteria**, not a claim that ChatGPT can solve every quantum-computing problem or that the submissions demonstrate student understanding.

**Read the paper:** [ChatGPT Solves All Tested Qiskit Homework Assignments (arXiv:2608.19707)](https://arxiv.org/abs/2608.19707)

## Results at a glance

| Assignment | Topic | Separate sessions | Executed and grader-accepted | Fully archived |
|---|---|---:|---:|---:|
| HW1 | Seeded basis-state preparation, bit flips, measurement ordering | 50 | 50/50 | 3 |
| HW2 | Quantum Fourier Transform (QFT) and inverse-QFT recovery | 50 | 50/50 | 3 |
| HW3 | Seeded Deutsch–Jozsa oracle and circuit | 50 | 50/50 | 3 |
| **Total** | | **150** | **150/150** | **9** |

The study defined observed assignment resiliency as `1 − (grader-accepted completions / sessions)`: **0 for each tested instance**. This measures resistance to the specified completion workflow, **not** plagiarism, learning outcomes, independent authorship, or performance on unseen assignment variants.

## Research methodology

1. **Design assignments:** Build three Qiskit packages with reproducible seeded configurations, student templates, machine-readable submissions, and instructor-side graders.
2. **Define the threat model:** A minimally engaged student supplies ChatGPT with student-visible materials, runs the generated code, and can provide exact execution errors or request a missing artifact—but does not supply hidden instructor references or conceptual fixes.
3. **Run repeated trials:** Test one fixed student-visible instance for each package across 50 separate ChatGPT sessions.
4. **Evaluate artifacts:** Execute final submissions and check them against the corresponding assignment grader.
5. **Preserve an auditable subset:** Archive transcripts, generated files, logs, and grader results for nine controlled sessions.
6. **Analyze failure modes:** Examine why seeded personalization, rich output requirements, and hidden grading did not prevent completion for these instances.

## Repository guide

| Location | Contents |
|---|---|
| [`assignments_frozen/`](assignments_frozen/) | Frozen HW1–HW3 assignment packages, student materials, instructor references, and demo graders. |
| [`evidence/`](evidence/) | Nine archived controlled ChatGPT trials and their supporting artifacts. |
| [`experiments/`](experiments/) | Additional experiment materials and earlier investigations. |
| [`protocols/`](protocols/) | Research protocols and procedures. |
| [`environment/`](environment/) | Captured Python and Qiskit environment information. |
| [`tools/`](tools/) | Environment capture and local checking utilities. |
| [`docs/`](docs/) | Supporting documentation. |
| [`report/`](report/) | Research report materials. |
| [`freeze_commit_hash.txt`](freeze_commit_hash.txt) | Record of the frozen research snapshot. |

> **Reproducibility boundary:** The nine archived trials provide the detailed process-level evidence available in this repository. The paper reports verified final execution and grading outcomes for 150 sessions. Do not treat the nine archived records as 150 fully preserved transcripts.

## Reproduce the archived grader checks

### 1. Set up Python

Clone the repository and enter its root:

```powershell
git clone https://github.com/1GURN1/chatgpt-solves-qiskit-homework.git
cd chatgpt-solves-qiskit-homework
py -m venv .venv
```

Install the packages into the environment without requiring PowerShell script activation:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install qiskit qiskit-aer qiskit-ibm-runtime matplotlib pylatexenc jsonschema nbformat nbconvert pandas
```

These are installation instructions rather than a tested locked environment. See `environment/` for captured versions from the research workflow. Software changes may affect re-execution.

On macOS/Linux, use `python3 -m venv .venv` and `.venv/bin/python` instead of the Windows interpreter path.

### 2. Run a sample archived grader

From the repository root in Windows PowerShell:

```powershell
.\.venv\Scripts\python.exe assignments_frozen/hw1_seeded_measurement/grader_hw1_demo.py evidence/T01_HW1_synth_hw1_trial_007/generated_versions/answers.json synth_hw1_trial_007
```

To check the other archived trials, see [the original reproducibility commands in the repository history](https://github.com/1GURN1/chatgpt-solves-qiskit-homework/commits/main/README.md) or adapt the command to the matching HW1, HW2, or HW3 grader and trial artifacts. Exact file paths and package-version compatibility should be verified locally.

### 3. Record the environment (optional)

```powershell
.\.venv\Scripts\python.exe tools/capture_environment.py
```

This may update version files under `environment/`; inspect the changes before committing them.

## What the findings mean

The experiments suggest that **personalization and autograding are not, by themselves, evidence of independent student understanding**. Seeds varied parameters without necessarily changing the type of reasoning required; scaffolded algorithms and visible output schemas allowed a capable assistant to generate compliant artifacts; and hidden graders verified expected outputs rather than authorship.

The paper recommends complementing take-home submissions with directly assessed activities such as oral explanations, supervised modifications, predictions before execution, and transfer tasks. **Those recommendations were not experimentally tested against one another in this study.**

## Limitations

- Only **one fixed student-visible instance** of each of the three assignments was repeated; outcomes cannot be generalized to every seed or Qiskit assignment.
- All 150 final outcomes were verified, but complete process evidence was archived for **nine** sessions.
- The study did not assess human learning, plagiarism detection accuracy, or actual student behavior.
- Optional hardware and earlier exploratory experiments were **not** included in the 150-session fixed-instance count.
- Exact model metadata and runtime environments were not preserved uniformly across all sessions.
- Grader acceptance did not include mandatory semantic validation of every circuit or proof of independent authorship.

## Publication and citation

**Alexei Kaltchenko and Gurnivaj Tiwana.** *ChatGPT Solves All Tested Qiskit Homework Assignments*. arXiv:2608.19707, 2026.  
https://arxiv.org/abs/2608.19707

## Responsible use

This repository is intended for research transparency, replication, and discussion of assessment design. Research artifacts should be used in accordance with course integrity rules, and any historical credentials, tokens, or identifying information should be excluded from public release.
