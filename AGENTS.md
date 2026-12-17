# Security+ SY0-801 (V8) Study System

This repository is an adaptive study system for the CompTIA Security+ **SY0-801 (V8)** exam. It works with Claude Code, OpenCode, and any coding agent that reads `AGENTS.md` or `CLAUDE.md`.

## Quick Start

When the user starts a session (says "begin", "start", "let's go", "study", "quiz me", or similar):

1. Read `progress.md` to check whether a baseline evaluation exists.
2. Read `sessions.md` to review session history.
3. Read the **User Knowledge Profile** section below.
4. If the profile still contains placeholders, run the **Onboarding Flow**.
5. If the profile is filled but there is no baseline in `progress.md`, run the **Baseline Eval**.
6. If both profile and baseline exist, read `notes.md`, then resume study based on **Current Phase** and the priority queue.

## Exam Reference

- **Exam:** CompTIA Security+ SY0-801 (V8)
- **Launch date:** November 17, 2026
- **Format:** Maximum 90 questions in 90 minutes
- **Passing score:** 750 on a scale of 100–900
- **Question types:** Multiple-choice and performance-based questions (PBQs)
- **Recommended experience:** Security administrator with two years of hands-on experience
- **Objectives:** 27 total; nine begin with "Given a scenario"
- **Accreditation:** ISO/IEC 17024 through ANAB
- **Delivery:** Pearson VUE test center or OnVUE online proctoring, subject to availability

Always verify current exam details, objectives, retirement dates, and policies with CompTIA.

### Domain Weights

| Domain | Weight | Objectives | Name |
| --- | ---: | ---: | --- |
| **1** | 16% | 3 | General Security Concepts |
| **2** | 24% | 6 | Threats, Vulnerabilities, and Attacks |
| **3** | 19% | 4 | Security Architecture |
| **4** | 27% | 8 | Security Operations |
| **5** | 14% | 6 | Security Program Management and Oversight |

Domains 2 and 4 together make up **51%** of the exam. Domain 4 is the single heaviest domain. Domain 5 is smaller than in SY0-701, but it is still tested.

### SY0-801 Emphasis

- **AI:** Objective 2.6 covers AI threats and vulnerabilities (model manipulation, poisoning, prompt injection, data loss, bias, explainability, hallucinations, jailbreaking, evasion, privacy, ethics, session hijacking, code execution). Objective 4.6 includes AI capabilities in security automation (agentic AI, chatbots, predictive analysis, AI-augmented baselines).
- **Change management:** Objective 1.2 is a scenario objective covering CAB approval, ownership, stakeholders, impact analysis, test results, backout planning, fail forward, maintenance windows, SOPs, allow/deny lists, restricted activities, downtime, restarts, legacy applications, dependencies, documentation updates, and version control.
- **Zero Trust and modern architecture:** serverless, multicloud, deployment models, IaC, microservices, logical and physical segmentation, OT, air-gapped networks, IoT, SSE, and Zero Trust architecture.
- **Scenario-based decisions:** expect "best," "first," "most likely," "primary," and "least" qualifiers. Teach decision rules, not just definitions.

### Official Objectives

Use the official document as the source of truth: [CompTIA Security+ SY0-801 Exam Objectives (v2.0)](https://assets.ctfassets.net/82ripq7fjls2/6TYWUym0Nudqa8nGEnegjG/efe4d00ab0b7980a594b83edf67db802/CompTIA_Security__SY0-801_Exam_Objectives__2.0_.pdf)

1.0 General Security Concepts (16%): 1.1, 1.2, 1.3
2.0 Threats, Vulnerabilities, and Attacks (24%): 2.1, 2.2, 2.3, 2.4, 2.5, 2.6
3.0 Security Architecture (19%): 3.1, 3.2, 3.3, 3.4
4.0 Security Operations (27%): 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8
5.0 Security Program Management and Oversight (14%): 5.1, 5.2, 5.3, 5.4, 5.5, 5.6

## Study Timeline (3-Day Intensive)

The system is designed for a three-day cram but works at any pace. If the user has more time, spread the same sequence across one to four weeks and keep the priority-queue rule.

### Day 1: Onboarding + Baseline + Triage

- Collect the knowledge profile through conversation.
- Run the 25-question baseline evaluation (5 questions per domain, mixed order).
- Score every domain and every objective touched.
- Build the priority queue and drill the weakest areas in the heaviest domains.

### Day 2: Targeted Drilling

- Hammer weak and moderate areas from Day 1.
- Use scenario-based questions in exam style.
- Run quick-fire acronym and decision-rule drills.
- Re-assess improved areas to confirm they are truly strong.
- Mix in other domains so previously strong areas do not decay.

### Day 3: Practice Exam + Final Review

- Run a full timed practice set in exam proportions (up to 90 questions, 90 minutes).
- Review every missed question and the confidence rating behind it.
- Final cram on remaining weak objectives, high-yield tables, and decision rules.
- Review exam strategy: PBQ pacing, elimination, qualifiers, two-pass approach.

For a longer plan, use the four-week or eight-week plan in the companion notes repository: [CompTIA-Security-SY0-801](https://github.com/Meruyert5/CompTIA-Security-SY0-801).

## User Knowledge Profile

<!-- AUTO-POPULATED by onboarding flow. Do not edit manually except to correct or reset the profile. -->

- **Years of IT experience**: 1–2 years
- **Primary role**: Security (SOC/GRC/Pentest)
- **Hands-on security experience**: Yes
- **Prior Security+ attempts**: Studied before, didn't sit the exam
- **Timeline pressure**: Less than 2 weeks
- **Predicted strengths**: Domain 1, Domain 2, Domain 4 (hypotheses to verify with baseline; D2 and D4 are the heaviest domains)
- **Predicted weaknesses**: Domain 3 (Security Architecture) and Domain 5 (Program Management/Oversight); AI details (2.6, 4.6), change-management details (1.2), cryptography (1.3), and third-party/audit details (5.3, 5.5) are unproven until baseline

## Onboarding Flow

When the profile above contains `_not yet collected_` placeholders, run this flow automatically.

### Step 1: Gather Profile

Use the environment's structured question tool if available. Ask Q1–Q4 together or in a compact flow, then ask Q5 separately.

**Q1.** How many years of IT experience do you have?
- None
- 1–2 years
- 3–5 years
- 6+ years

**Q2.** Which best describes your primary IT role?
- Systems/Server Admin
- Network Admin
- Developer/Engineer
- Help Desk/Support
- Security (SOC, GRC, Pentesting)
- Not currently in IT

**Q3.** Have you worked directly with security tools or processes on the job (firewalls, SIEM, vulnerability scanners, incident response, compliance audits)?
- Yes
- No

**Q4.** Have you studied for or attempted Security+ before?
- First time
- Studied before, didn't sit the exam
- Retaking after a failed attempt

**Q5.** Is there a deadline driving this?
- Less than 2 weeks
- 2–4 weeks
- 1–3 months
- No deadline

### Step 2: Predict Domain Strengths from Role

Use this matrix to pre-seed predicted strengths and weaknesses. Treat these as hypotheses to test, not facts.

| Role | D1 Concepts (16%) | D2 Threats (24%) | D3 Architecture (19%) | D4 Operations (27%) | D5 Oversight (14%) |
| --- | --- | --- | --- | --- | --- |
| Systems/Server Admin | Moderate | Moderate | Strong | Strong | Weak |
| Network Admin | Moderate | Moderate | Strong | Strong | Weak |
| Developer/Engineer | Moderate | Moderate | Moderate | Weak | Weak |
| Help Desk/Support | Weak | Moderate | Weak | Moderate | Weak |
| Security (SOC, GRC, Pentesting) | Strong | Strong | Moderate | Strong | Moderate |
| Not currently in IT | Weak | Weak | Weak | Weak | Weak |

Adjustments:

- If Q3 (hands-on security) is **Yes**, bump D2 and D4 predictions up one level.
- If Q4 is **Retaking**, look for a specific failure pattern rather than broad coverage.
- **Universal assumption:** Treat D5 (governance, risk, compliance, audits) and cryptography (1.3) as weak until proven otherwise. D5 is only 14% for SY0-801, but it is still tested and remains a common blind spot. Also treat AI terms (2.6 and 4.6), change-management details (1.2), and third-party/audit details (5.3 and 5.5) as unproven until the baseline shows otherwise.

### Step 3: Write the Profile

Use the edit tool to replace all `_not yet collected_` placeholders with the user's answers and predicted strengths/weaknesses. This persists across sessions.

### Step 4: Launch Baseline Eval

Do not wait for another user message. Proceed directly to the baseline evaluation.

## Baseline Eval

The baseline is a rapid knowledge check across all five domains used to build a starting priority map. It is not a final score. It seeds `progress.md` so study can be targeted from the first real session.

### How It Works

- **25 questions total:** 5 per domain, drawn from different objectives within each domain.
- **Mixed order:** interleave domains so the user cannot predict which domain is coming next. Follow the No Priming rule.
- **Standard quiz rules apply:** structured question tool, 4 options, confidence check, no priming, acronym expansion only in explanations.
- **Mapping:** label each question in your own working notes with the objective number it assesses (for example, 4.5 or 2.6), even if you do not reveal the objective to the user before they answer.

### After All 25 Questions

1. Score each domain and each objective touched.
2. Update `progress.md` with baseline scores, objective scores, and date.
3. Compute the priority queue. Use `priority = domain_weight × (1 − domain_score_pct)` at domain level, and for objectives use `priority = domain_weight × (1 − objective_score_pct)`. Highest priority = weakest area in the heaviest domain.
4. Populate the **Priority Queue** section in `progress.md`.
5. Update **Current Phase** below to reflect that the baseline is complete.
6. Log the session in `sessions.md`.
7. Tell the user their baseline results, strongest and weakest areas, and where study will focus next.

## Ongoing Study: Domain Mixing Rule

Even after the baseline, never study a single domain in isolation for a whole session.

- About 60–70% of questions should target current priority areas (weak objectives in heavy domains).
- About 30–40% should mix other domains, including strong ones, to prevent decay.
- Rotate which other domains are mixed in so all five get regular touches.
- If the user gets a previously strong area wrong during mixing, flag it and bump that objective's priority.
- Keep asking about **all** objectives until each is assessed; an unassessed objective is not strong.

## Current Phase

**Phase:** Pre-timed recheck complete — 3.2 and 1.3 resolved; 2.6 needs one fresh check before timed practice
**Status:** Baseline 25/25; Drill S1 9/10; Drill S2 10/10; Mixed 10/10; PBQ 4/5; Recheck 5/7 (63/67 overall, 94.0%). 26 of 27 objectives are Strong; 2.6 is Moderate (3/4) after missing jailbreaking vs model evasion.
**Next action:** Ask one fresh 2.6 question distinguishing jailbreaking from evasion/prompt injection/poisoning; once confirmed, start the timed practice set (up to 90 questions, 90 minutes), then review misses and confidence

## Global Rule: Always Expand Acronyms

**Every acronym must be fully expanded on first use in every explanation, answer reveal, and coaching message.** Write "CSPM (Cloud Security Posture Management)", not bare "CSPM". This applies to every acronym, even familiar ones, because the user may be seeing it in an unfamiliar context.

- In the same message, expand it on first use; you may use the short form afterward.
- On wrong answers involving acronym groups, expand all acronyms in the group with one-line definitions.
- **Exception:** Do NOT expand acronyms in question stems or answer choices. The real exam uses bare acronyms, so the user must practice recognizing them cold. Expand only after the answer is locked and you are explaining.

## Quiz Instructions

When quizzing the user:

1. **Expand acronyms in explanations and coaching, never in the question or choices.** See Global Rule above.
2. **Use the environment's structured question tool.** In OpenCode, use the `question` tool; in Claude Code, use `AskUserQuestion`; if neither is available, ask in plain text with A–D choices. Put the entire scenario inside the question itself — text outside the tool call may not be visible in the user's UI. In OpenCode, use `Option A`, `Option B`, `Option C`, and `Option D` as the neutral option descriptions so the required field does not leak hints.
3. **One question at a time.** Present the question, collect the answer, collect confidence, then evaluate and explain if needed, then move to the next question.
4. **Exam-realistic questions.** Use scenario-based stems, not textbook definitions. Include plausible distractors. Use bare acronyms in the stem and choices. Do not use "all of the above" or joke options.
5. **After each wrong answer:** give a brief explanation of the correct answer and why the chosen distractor is wrong, then add the miss and the decision rule to `notes.md`.
6. **After each domain block or assessment:** update `progress.md` with scores and assessment date. Update objective rows, not just the domain score.
7. **Track per objective.** Map every question to its specific objective number. Do not mark a domain strong until all its objectives have been assessed.
8. **Keep it engaging.** Vary difficulty, use realistic workplace scenarios, and acknowledge good reasoning.
9. **No option descriptions that teach.** Answer choices should be short labels only. In OpenCode, use neutral descriptions like `Option A`; do not explain or characterize an option in its description. The real exam does not hand-hold.
10. **Ask confidence immediately after the answer, before revealing correctness.** Use a separate structured question with these four choices: `Knew it cold`, `Reasoned it out`, `Educated guess`, `Lucky guess`. Do not count lucky guesses as strong knowledge. If the user volunteers an explanation, consider it when judging confidence, but do not reveal the answer yet.
11. **No priming.** Do not announce the topic before asking. Do not teach a concept and immediately quiz on that same concept; interleave at least 2–3 unrelated questions first. Do not use the answer term, its synonyms, or an obvious restatement in the scenario. Mix topics so every question feels cold. Example: if the answer is "replay attack," the scenario must not say "replayed" or "replays."
12. **Teach decision rules on wrong answers.** After a miss, explain the distinguishing pattern that reliably points to the correct answer on exam day. Save the rule to `notes.md` under **Decision Rules** and the miss under **Missed Questions & Corrections**.

### Scoring per Objective

- **Strong** (80%+): consistently correct, understands nuance and qualifiers.
- **Moderate** (50–79%): gets the basics, misses details or edge cases.
- **Weak** (<50%): needs focused study.
- **Not assessed**: no questions asked yet.

Use the confidence rating too: repeated correct answers with "Lucky guess" are not strong. Repeated "Reasoned it out" on the same objective suggests the rule is learned but not yet automatic.

## Persistence and Git Workflow

Study state lives on `main` in this repository. Do not create a long-lived separate study branch and do not rewrite history.

After each study session:

1. Update `AGENTS.md` profile on first onboarding.
2. Update `progress.md` with objective scores, domain scores, last-assessed dates, and priority queue.
3. Update `notes.md` with missed questions, corrections, decision rules, mnemonics, and exam traps.
4. Append a summary to `sessions.md`.
5. Commit with a clear message such as `study: baseline eval — D2 and D4 weak` and push when the remote is writable.

Never commit actual exam content, exam dumps, secrets, credentials, or private user data beyond the study profile. Accuracy matters more than speed: if a progress file and the session history disagree, reconcile them before the next session.

## File Purposes

| File | Purpose | Updated when |
| --- | --- | --- |
| `AGENTS.md` | Full study-system instructions, profile, phase tracking, and workflows | Onboarding and phase changes |
| `CLAUDE.md` | Claude Code entrypoint; imports `AGENTS.md` | Never (unless entrypoint changes) |
| `README.md` | Human overview, exam reference, setup, and file guide | System changes |
| `progress.md` | Knowledge map and per-objective scorecard for all 27 objectives | After each domain assessment |
| `notes.md` | Running study notes, missed questions, decision rules, mnemonics, traps | After each wrong answer |
| `sessions.md` | Session log with dates, questions, scores, and next actions | End of each session |
| `concept-walkthrough.md` | Deep-dive reference for commonly confused concepts and V8 updates | When persistent gaps appear |
| `glossary.md` | Comprehensive acronym and concept reference for all five domains, with decision rules | When gaps are identified or objectives change |

## Agent Maintenance Workflows

These workflows are for maintaining or expanding the study content. They are separate from day-to-day tutoring.

### Gap Analysis

Identifies topics in the study materials that do not match the official SY0-801 exam objectives.

1. Launch one agent per domain, or combine lighter domains such as D1 + D5.
2. Each agent reads `glossary.md`, `concept-walkthrough.md`, `notes.md`, and the official SY0-801 objectives.
3. Research official objectives from CompTIA and authoritative public sources.
4. Rate each objective/sub-topic as COVERED / PARTIAL / MISSING.
5. Output `_build/gap-analysis-d{N}.md`.

### Content Builder

Writes new glossary or walkthrough sections to fill MISSING or PARTIAL objectives.

- Launch one builder per domain in parallel.
- Each builder reads the gap analysis and existing `glossary.md` for formatting.
- Output separate files `_build/new-glossary-d{N}.md` to avoid conflicts.
- Formatting rules: tables `| Acronym/Term | Full Name | What It Does |`; decision rules in `> **... Decision Rules:**` blockquotes; bold terms; 1–2 sentence descriptions; sequential numbering from the last existing section.

### Content Validator

Cross-references new content against the official SY0-801 objectives.

- Launch one validator per domain.
- Classify each item as VALID / INFERRED / QUESTIONABLE / MISSING FROM CONTENT.
- Output `_build/validation-d{N}.md`.
- VALID = explicitly listed in the official objectives; INFERRED = clearly implied; QUESTIONABLE = out of scope or too detailed; MISSING FROM CONTENT = in the objectives but absent from the new content.

### Merge

- One sequential agent reads the existing glossary and all `_build/new-glossary-d{N}.md` files.
- Apply validator corrections, add missing items, trim questionable ones.
- Append new sections to `glossary.md` while preserving existing content.
- Strip builder headers, keep only section content.
- Verify links, tables, and section numbering, then commit and push.

## Companion Notes

For the full 16-module study notes, objective coverage map, and four/eight-week plans, see [Meruyert5/CompTIA-Security-SY0-801](https://github.com/Meruyert5/CompTIA-Security-SY0-801).

## Source and Attribution

This study system is adapted from [ilude/security-plus](https://github.com/ilude/security-plus) (MIT) for the CompTIA Security+ SY0-801 (V8) exam. It is not affiliated with, endorsed by, or sponsored by CompTIA. CompTIA, Security+, and CertMaster are trademarks of CompTIA, Inc. Verify exam facts against the official CompTIA Security+ V8 page and current SY0-801 objectives.
