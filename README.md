# Security+ SY0-801 (V8) Study System

An adaptive, scenario-based study system for the CompTIA Security+ **SY0-801 (V8)** exam. It works with [OpenCode](https://opencode.ai), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), and other coding agents that read `AGENTS.md`.

This is a SY0-801 adaptation of [ilude/security-plus](https://github.com/ilude/security-plus) (MIT). The original was built for SY0-701; this fork updates the exam reference, objectives, weights, progress tracker, decision rules, glossary, and AI/architecture/change-management coverage for V8.

## How It Works

The agent reads `AGENTS.md` (and `CLAUDE.md` in Claude Code) as its instruction set. It acts as an adaptive tutor that:

- **Assesses** your knowledge across all five SY0-801 domains with scenario-based questions.
- **Tracks** per-objective scores for all 27 objectives in `progress.md`, so you always know where you stand.
- **Drills** weak areas with exam-realistic questions: four options, bare acronyms, plausible distractors, and no hand-holding descriptions.
- **Teaches** decision rules when you get an answer wrong, so you learn the distinguishing pattern instead of memorizing a question.
- **Asks for confidence** after every answer before revealing the result, so lucky guesses do not look like strong knowledge.
- **Logs** every session in `sessions.md` and preserves corrections and decision rules in `notes.md`, so you can pick up where you left off.

The question format mirrors the real exam: scenario-based stems, plausible distractors, qualifiers such as **best**, **first**, and **most likely**, and bare acronyms. Acronyms are expanded only in the explanation after you answer.

> **Note on performance-based questions (PBQs):** The real SY0-801 exam includes PBQs — interactive tasks such as placing devices in a network, configuring controls, matching items, or analyzing logs. This system approximates PBQ thinking through scenario questions, but it is fundamentally a multiple-choice and coaching tool. It cannot replace drag-and-drop labs or hands-on simulations. Supplement it with authorized lab environments and PBQ practice.

## Exam Reference

| Item | SY0-801 detail |
| --- | --- |
| **Exam** | CompTIA Security+ SY0-801 (V8) |
| **Launch date** | November 17, 2026 |
| **Format** | Maximum 90 questions, 90 minutes |
| **Passing score** | 750 on a scale of 100–900 |
| **Question types** | Multiple-choice and performance-based questions (PBQs) |
| **Recommended experience** | Security administrator with two years of hands-on experience |
| **Objectives** | 27 total; nine begin with "Given a scenario" |
| **Accreditation** | ISO/IEC 17024 through ANAB |

Always confirm current exam details, objectives, retirement dates, voucher terms, and policies on CompTIA's official pages.

### Domain Weights (SY0-801)

| Domain | Weight | Objectives | Focus |
| --- | ---: | ---: | --- |
| **1.0 General Security Concepts** | 16% | 3 | CIA, AAA, non-repudiation, Zero Trust, least privilege, control categories/types, change management, cryptography and PKI |
| **2.0 Threats, Vulnerabilities, and Attacks** | 24% | 6 | Threat intelligence, likelihood/impact, CVSS/CVE, threat actors, vectors, vulnerabilities, indicators, AI threats |
| **3.0 Security Architecture** | 19% | 4 | Architecture models, enterprise/cloud/OT/IoT, Zero Trust, infrastructure protection, data protection, resilience and recovery |
| **4.0 Security Operations** | 27% | 8 | Mitigating controls, asset management, vulnerability management, monitoring, IAM, automation, incident response, investigations |
| **5.0 Security Program Management and Oversight** | 14% | 6 | Governance artifacts, risk management, third-party risk, compliance, audits, security awareness |

**Domains 2 and 4 together are 51% of the exam.** Domain 4 is the largest domain at 27%. Domain 5 dropped from 20% in SY0-701 to 14% in SY0-801, but is still tested.

### What Is New or Emphasized in V8

- **AI is explicit:** Objective 2.6 covers AI threats and vulnerabilities such as model manipulation, data poisoning, prompt injection, jailbreaking, hallucinations, privacy, session hijacking, and code execution. Objective 4.6 includes AI capabilities in automation: agentic AI, chatbots, predictive analysis, and AI-augmented baselines.
- **Change management as a scenario objective:** Objective 1.2 covers CAB approval, ownership, stakeholders, impact analysis, test results, backout planning, fail forward, maintenance windows, SOPs, allow/deny lists, downtime, restarts, legacy applications, dependencies, documentation, and version control.
- **Modern architecture:** serverless, multicloud, deployment models, Infrastructure as Code, microservices, logical and physical segmentation, OT, air-gapped networks, IoT, SSE, and Zero Trust.
- **Vulnerability management details:** IPAM, CSPM, source code review, CWE, EPSS, bug bounty programs, responsible disclosure, and AI/LLM-related risks.
- **Scenario-based reasoning:** nine objectives begin with "Given a scenario." Practice choosing the best control or next step for a situation rather than only recalling definitions.

## Getting Started

1. Open this repository in OpenCode, Claude Code, or another agent that reads `AGENTS.md`.
2. Say **"begin"** (or "start", "study", "quiz me").
3. The agent runs a short onboarding flow to collect your background and predicted strengths/weaknesses.
4. It then launches a **25-question baseline evaluation** — five questions per domain in mixed order.
5. After the baseline, it populates the priority queue in `progress.md` and drills your weakest areas in the heaviest domains. Every later session mixes in other domains so strong areas do not decay.
6. At the end of each session, progress, notes, and the session log are updated so the next session resumes automatically.

If you are already using an agent in this conversation, just ask to start studying; the agent can read these files directly.

## File Structure

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Full study-system instructions — onboarding, baseline, quiz rules, decision-rule coaching, state files, and maintenance workflows |
| `CLAUDE.md` | Claude Code entrypoint; imports `AGENTS.md` with `@AGENTS.md` |
| `README.md` | Human overview, exam reference, setup, and study timeline |
| `progress.md` | Per-objective scorecard for all 27 SY0-801 objectives, with last-assessed dates and priority queue |
| `sessions.md` | Session log — date, questions asked, scores, key improvements, and next session |
| `notes.md` | Running study notes — missed questions, corrections, decision rules, mnemonics, and exam traps |
| `concept-walkthrough.md` | Deep-dive reference for commonly confused concepts, with analogies and decision tables, including V8 AI and architecture updates |
| `glossary.md` | Comprehensive acronym and concept reference covering all five domains, with decision rules and V8 additions |
| `LICENSE` | MIT license and attribution for the original study system |

## Study Timeline

The system is designed for a **three-day intensive**, but it works at any pace. For a four-week or eight-week plan, use the companion notes repo.

### Day 1: Onboarding + Baseline + Triage

- Collect your background profile via conversation.
- Take the 25-question baseline across all five domains.
- Score objectives and build the priority queue.
- Start drilling the weakest areas in the heaviest domains.

### Day 2: Targeted Drilling

- Drill weak and moderate objectives from Day 1.
- Use scenario-based exam-style questions.
- Run quick-fire acronym and concept drills.
- Re-assess improved areas and mix in other domains.

### Day 3: Practice Exam + Final Review

- Take a full timed practice set in exam proportions.
- Review every missed question and confidence rating.
- Final cram on remaining weak spots and decision rules.
- Review exam strategy: PBQ pacing, elimination, time management, and qualifiers.

## Study Tips

- **Be honest on confidence.** Choosing "Lucky guess" is useful data; it tells the tutor to revisit that objective.
- **Answer every question.** If you do not know, eliminate what you can and choose the best remaining option. Then mark it as a guess.
- **Explain your reasoning when asked.** Explaining why a distractor is wrong is one of the fastest ways to expose a shaky rule.
- **Review `notes.md` before each session.** The repeated mistakes and decision rules there are your personal high-yield sheet.
- **Use authorized labs for PBQs.** Practice firewall placement, IAM policies, log reading, and segmentation in legal lab environments.
- **Do not use exam dumps or unauthorized question banks.** They violate CompTIA policy, can lead to revoked scores or certifications, and do not build usable skills.
- **Use your notes repo for depth.** The companion [CompTIA-Security-SY0-801](https://github.com/Meruyert5/CompTIA-Security-SY0-801) repo has 16 module notes, an objective coverage map, and four/eight-week study plans.

## Study State

The baseline tracker and session log in this fork start empty. As you study with the agent, it populates:

- `AGENTS.md` — your profile and predicted strengths/weaknesses
- `progress.md` — per-objective scores, domain scores, dates, and priority queue
- `notes.md` — corrections, decision rules, mnemonics, and traps
- `sessions.md` — dated session summaries

Study state lives on `main`. Commit and push after sessions if you want to keep your progress synced across machines and agents.

## Customization

Edit `AGENTS.md` to adjust:

- **Study timeline** — change the three-day structure to fit your schedule.
- **Quiz behavior** — question format, confidence tracking, explanation style, or the domain-mixing ratio.
- **Tutoring emphasis** — add topics you want drilled more aggressively.

The knowledge profile is collected automatically through conversation on first launch; you do not need to edit it manually.

## Source and Attribution

Adapted from [ilude/security-plus](https://github.com/ilude/security-plus), an MIT-licensed SY0-701 study system, with modifications for SY0-801 (V8). Original copyright and license attribution are retained in `LICENSE`.

CompTIA, Security+, and CertMaster are trademarks of CompTIA, Inc. This repository is not affiliated with, endorsed by, or sponsored by CompTIA. Exam details and objectives can change; verify them on the official CompTIA Security+ V8 page and the current SY0-801 exam objectives PDF.

## Official Resources

| Resource | Link |
| --- | --- |
| CompTIA Security+ V8 page | [CompTIA Security+ V8](https://www.comptia.org/en-us/certifications/security/v8/) |
| Official SY0-801 exam objectives PDF (v2.0) | [CompTIA Security+ SY0-801 Exam Objectives](https://assets.ctfassets.net/82ripq7fjls2/6TYWUym0Nudqa8nGEnegjG/efe4d00ab0b7980a594b83edf67db802/CompTIA_Security__SY0-801_Exam_Objectives__2.0_.pdf) |
| Schedule the exam | [Pearson VUE CompTIA Testing](https://www.pearsonvue.com/us/en/comptia.html) |
| Buy vouchers and training | [CompTIA Store](https://store.comptia.org/) |
| Exam policies | [CompTIA Exam Policies](https://www.comptia.org/en-us/resources/test-policies/) |
