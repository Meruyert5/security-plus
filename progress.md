# Security+ SY0-801 - Progress Tracker

## Overall Readiness

**Status**: Mixed maintenance drill complete — all 27 objectives Strong; ready for a timed practice exam
**Estimated score**: 54/55 combined baseline + drills (98.2%); full exam score not yet estimated
**Last updated**: 2026-12-18
**Trajectory**: Very strong — 10/10 in the mixed drill, every confidence flag and detail resolved, no active gaps

**Combined confidence across 55 questions**: 28 knew cold, 22 reasoned it out, 4 educated guesses, 1 lucky guess, 0 unrecorded.

## Baseline Summary

**Date**: 2026-12-17
**Questions**: 25 (5 per domain)
**Correct**: 25/25
**Confidence**: 13 knew cold, 9 reasoned it out, 3 educated guesses, 0 lucky guesses, 0 unrecorded (user confirmed the one unrecorded rating was knew cold)
**Not sampled at baseline**: 2.3, 4.2, 4.4, 4.6, 5.6
**Confidence flags from baseline**: 3.2 (two educated guesses) and 3.3 (one educated guess) — both resolved during drilling; none remain open

## Drill Session 1 Summary

**Date**: 2026-12-18
**Questions**: 10
**Correct**: 9/10
**Confidence**: 3 knew cold, 5 reasoned it out, 1 educated guess, 1 lucky guess
**Resolved flags**: screened subnet (3.2) verified cold; data masking (3.3) verified reasoned
**Open after session**: 4.4 TAP vs SPAN miss; 4.2 SSD sanitization/disposal was an educated guess; ZTNA (3.2), tokenization (3.3), and 2.5 confidence needed verification
**Unassessed after session**: 5.6

## Drill Session 2 Summary

**Date**: 2026-12-18
**Questions**: 10
**Correct**: 10/10
**Confidence**: 4 knew cold, 6 reasoned it out, 0 unrecorded (user confirmed both unrecorded ratings were knew cold)
**Resolved flags**: Network TAP vs SPAN (4.4) verified cold; SNMP trap and alert tuning verified; ZTNA (3.2) verified reasoned; tokenization (3.3) verified reasoned; assignment/accounting and asset tracking (4.2) verified reasoned; corrective training (5.6) assessed reasoned
**Still open after session**: 4.2 SSD sanitization/disposal detail from Drill Session 1 was only an educated guess
**Unassessed after session**: None — all 27 objectives had been assessed

## Mixed Drill Summary (Session 3)

**Date**: 2026-12-18
**Questions**: 10
**Correct**: 10/10
**Confidence**: 8 knew cold, 2 reasoned it out (one confidence prompt came back unanswered and is counted as knew cold per the user's clarification)
**Resolved**: 4.2 SSD sanitization verified cold (secure erase and document); ownership (1.2), data poisoning (2.6), RTO/RPO (3.4), risk avoidance (5.2), OCSP (1.3), AI automation guardrails (4.6), data processor (3.3), benchmarking (5.5), and log manipulation (2.5) all correct
**Open after session**: None — no unassessed, Weak, Moderate, or unresolved-confidence objectives remain

---

## Domain 1: General Security Concepts (16%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 1.1 Explain security concepts and controls | Strong | 2026-12-17 | Baseline Q12 (reasoned), Q22 (cold); least privilege, camera classification; 2/2 |
| 1.2 Given a scenario, demonstrate the impact of change management processes on security | Strong | 2026-12-18 | Baseline Q3 fail forward (cold); Mixed Q2 ownership (cold); 2/2 |
| 1.3 Explain the importance of using appropriate cryptographic solutions | Strong | 2026-12-18 | Baseline Q6 encryption levels (reasoned), Q16 wildcard cert (cold); Mixed Q6 OCSP vs CRL (reasoned); 3/3 |

**Domain score**: 7/7 correct across baseline + drills — Strong

---

## Domain 2: Threats, Vulnerabilities, and Attacks (24%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 2.1 Explain characteristics of threats and vulnerabilities | Strong | 2026-12-17 | Baseline Q21 (reasoned); CVSS severity vs contextual risk |
| 2.2 Describe common threat actors and motivations | Strong | 2026-12-17 | Baseline Q17 (cold); state-sponsored APT |
| 2.3 Describe threat vectors and sources | Strong | 2026-12-18 | Drill S1 Q9 (reasoned); browser-based extension and session-token theft |
| 2.4 Explain types of vulnerabilities and attack surfaces | Strong | 2026-12-17 | Baseline Q8 (cold); TOCTOU race condition |
| 2.5 Given a scenario, analyze indicators of malicious activity | Strong | 2026-12-18 | Baseline Q11 impossible travel (cold, confirmed); Drill S2 Q10 cryptojacking/excessive resource use (cold, confirmed); Mixed Q10 log manipulation (cold); 3/3 |
| 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage | Strong | 2026-12-18 | Baseline Q2 indirect prompt injection (reasoned); Mixed Q3 data poisoning (cold); 2/2 |

**Domain score**: 9/9 correct across baseline + drills — Strong

---

## Domain 3: Security Architecture (19%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 3.1 Compare and contrast security implications of different architecture models | Strong | 2026-12-17 | Baseline Q9 (cold); serverless and multicloud |
| 3.2 Given a scenario, manage the security architecture to best protect the infrastructure | Strong | 2026-12-18 | Screened subnet verified cold (Drill S1 Q2); ZTNA (Zero Trust Network Access) verified reasoned (Drill S2 Q3) |
| 3.3 Summarize concepts and strategies used to protect data | Strong | 2026-12-18 | Data masking verified reasoned (Drill S1 Q4); tokenization verified reasoned (Drill S2 Q5); data processor vs controller (Mixed Q8, cold); 4/4 |
| 3.4 Explain the importance of resilience and recovery in security architecture | Strong | 2026-12-18 | Baseline Q4 differential backup restore (reasoned); Mixed Q4 RTO/RPO/MTD (reasoned); 2/2 |

**Domain score**: 11/11 correct across baseline + drills — Strong

---

## Domain 4: Security Operations (27%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment | Strong | 2026-12-17 | Baseline Q7 (cold); web application firewall |
| 4.2 Explain the security implications of proper hardware, software, and data asset management | Strong | 2026-12-18 | Drill S2 Q2 assignment/accounting (reasoned), Q7 tracking (reasoned); Mixed Q1 SSD secure erase and documentation (cold); 4/4 |
| 4.3 Given a scenario, perform tasks associated with vulnerability management | Strong | 2026-12-17 | Baseline Q13 (reasoned); exposure and criticality |
| 4.4 Explain security alerting and monitoring concepts and tools | Strong | 2026-12-18 | 6/7 across sessions; TAP vs SPAN miss corrected and verified cold; SNMP trap (reasoned), alert tuning (cold), agentless collection (cold, confirmed) |
| 4.5 Given a scenario, apply concepts related to identity and access management | Strong | 2026-12-17 | Baseline Q1 (cold); privilege creep |
| 4.6 Given a scenario, apply automation and orchestration solutions to secure operations | Strong | 2026-12-18 | Drill S1 agentic AI (reasoned), AI-augmented baselines (reasoned), desired state management (cold); Mixed Q7 automation guardrails (cold); 4/4 |
| 4.7 Summarize concepts associated with incident response activities | Strong | 2026-12-17 | Baseline Q23 (cold); containment |
| 4.8 Given a scenario, use data, artifacts and sources to support a security investigation | Strong | 2026-12-17 | Baseline Q18 (reasoned); NetFlow/IPFIX records |

**Domain score**: 19/20 correct across baseline + drills — Strong

---

## Domain 5: Security Program Management and Oversight (14%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 5.1 Explain the importance of governance, risk, and compliance artifacts | Strong | 2026-12-17 | Baseline Q20 (cold); standard vs policy/procedure/guideline |
| 5.2 Explain the impact of risk management processes on the security of the organization | Strong | 2026-12-18 | Baseline Q5 ALE calculation (reasoned); Mixed Q5 risk avoidance (cold); 2/2 |
| 5.3 Explain the assessment and management processes associated with third-party risk | Strong | 2026-12-17 | Baseline Q10 (reasoned); MOU vs binding agreements |
| 5.4 Summarize elements of effective security compliance | Strong | 2026-12-17 | Baseline Q15 (cold); GDPR right to erasure |
| 5.5 Explain concepts associated with audit and assessment activities | Strong | 2026-12-18 | Baseline Q24 independent third-party audit (cold); Mixed Q9 benchmarking (cold); 2/2 |
| 5.6 Given a scenario, apply security awareness concepts to improve organizational security | Strong | 2026-12-18 | Drill S2 Q8 (reasoned); corrective training vs initial, ongoing, and targeted |

**Domain score**: 8/8 correct across baseline + drills — Strong

---

## Priority Queue

**No active gaps.** All 27 objectives are assessed and rated Strong. No objective is Weak or Moderate, and no earlier confidence flag remains unresolved.

### Next Steps

1. Take a **timed practice set in exam proportions** — up to 90 questions in 90 minutes, mixed across all five domains.
2. Review every missed question and its confidence rating, then update this tracker and `notes.md`.
3. Use the maintenance targets below for mixed review before the exam:
   - 4.4 monitoring breadth (Syslog, NetFlow/IPFIX, SCAP, packet analysis)
   - 4.6 AI and automation guardrails, CI/CD, workflows
   - 1.2 change-management details (impact analysis, backout planning, fail forward, maintenance window)
   - 2.6 AI threat distinctions (poisoning, prompt injection, jailbreaking, evasion, hallucination)
   - 3.2/3.3 architecture, SSE/SASE, data roles and protection methods
   - 5.2/5.3 formulas and agreements
   - 5.5 audit and assessment types
4. Keep targeting AI (2.6, 4.6), change management (1.2), and third-party/audit details (5.3, 5.5) because they are newer or detail-heavy V8 content.

---

## Objective History

| Date | Objective | Previous | New | Evidence |
| --- | --- | --- | --- | --- |
| 2026-12-17 | 1.1 | Not assessed | Strong | Baseline Q12 correct/reasoned; Q22 correct/cold |
| 2026-12-17 | 1.2 | Not assessed | Strong | Baseline Q3 correct/cold |
| 2026-12-17 | 1.3 | Not assessed | Strong | Baseline Q6 correct/reasoned; Q16 correct/cold |
| 2026-12-17 | 2.1 | Not assessed | Strong | Baseline Q21 correct/reasoned |
| 2026-12-17 | 2.2 | Not assessed | Strong | Baseline Q17 correct/cold |
| 2026-12-17 | 2.4 | Not assessed | Strong | Baseline Q8 correct/cold |
| 2026-12-17 | 2.5 | Not assessed | Moderate | Baseline Q11 correct; confidence not recorded |
| 2026-12-17 | 2.6 | Not assessed | Strong | Baseline Q2 correct/reasoned |
| 2026-12-17 | 3.1 | Not assessed | Strong | Baseline Q9 correct/cold |
| 2026-12-17 | 3.2 | Not assessed | Moderate | Baseline Q14 and Q25 correct/educated guesses |
| 2026-12-17 | 3.3 | Not assessed | Moderate | Baseline Q19 correct/educated guess |
| 2026-12-17 | 3.4 | Not assessed | Strong | Baseline Q4 correct/reasoned |
| 2026-12-17 | 4.1 | Not assessed | Strong | Baseline Q7 correct/cold |
| 2026-12-17 | 4.3 | Not assessed | Strong | Baseline Q13 correct/reasoned |
| 2026-12-17 | 4.5 | Not assessed | Strong | Baseline Q1 correct/cold |
| 2026-12-17 | 4.7 | Not assessed | Strong | Baseline Q23 correct/cold |
| 2026-12-17 | 4.8 | Not assessed | Strong | Baseline Q18 correct/reasoned |
| 2026-12-17 | 5.1 | Not assessed | Strong | Baseline Q20 correct/cold |
| 2026-12-17 | 5.2 | Not assessed | Strong | Baseline Q5 correct/reasoned |
| 2026-12-17 | 5.3 | Not assessed | Strong | Baseline Q10 correct/reasoned |
| 2026-12-17 | 5.4 | Not assessed | Strong | Baseline Q15 correct/cold |
| 2026-12-17 | 5.5 | Not assessed | Strong | Baseline Q24 correct/cold |
| 2026-12-18 | 2.3 | Not assessed | Strong | Drill S1 Q9 correct/reasoned; browser-based vector |
| 2026-12-18 | 3.2 | Moderate | Moderate | Drill S1 Q2 screened subnet correct/cold; ZTNA still needed verification |
| 2026-12-18 | 3.3 | Moderate | Moderate | Drill S1 Q4 data masking correct/reasoned; tokenization still needed verification |
| 2026-12-18 | 4.2 | Not assessed | Moderate | Drill S1 Q8 correct/educated guess; SSD sanitization/disposal |
| 2026-12-18 | 4.4 | Not assessed | Moderate | Drill S1 Q6 SIEM correct/cold; Q7 TAP vs SPAN wrong/lucky; Q10 TAP correct/reasoned |
| 2026-12-18 | 4.6 | Not assessed | Strong | Drill S1 Q1 agentic AI correct/reasoned; Q3 AI-augmented baselines correct/reasoned; Q5 desired state management correct/cold |
| 2026-12-18 | 2.5 | Moderate | Strong | User clarified baseline Q11 and Drill S2 Q10 confidence were both knew cold (button timing); 2/2 correct |
| 2026-12-18 | 3.2 | Moderate | Strong | Drill S2 Q3 ZTNA correct/reasoned; screened subnet verified cold in S1 |
| 2026-12-18 | 3.3 | Moderate | Strong | Drill S2 Q5 tokenization correct/reasoned; masking verified reasoned in S1 |
| 2026-12-18 | 4.2 | Moderate | Strong | Drill S2 Q2 assignment/accounting correct/reasoned; Q7 monitoring/tracking correct/reasoned |
| 2026-12-18 | 4.4 | Moderate | Strong | Drill S2 Q1 TAP correct/cold; Q4 SNMP trap correct/reasoned; Q6 alert tuning correct/cold; Q9 agentless correct/cold confirmed; cumulative 6/7 with miss corrected |
| 2026-12-18 | 5.6 | Not assessed | Strong | Drill S2 Q8 corrective training correct/reasoned |
| 2026-12-18 | 1.2 | Strong | Strong | Mixed Q2 ownership correct/cold (confidence sent unanswered; counted as cold per user) |
| 2026-12-18 | 1.3 | Strong | Strong | Mixed Q6 OCSP vs CRL correct/reasoned |
| 2026-12-18 | 2.5 | Strong | Strong | Mixed Q10 log manipulation correct/cold; 3/3 overall |
| 2026-12-18 | 2.6 | Strong | Strong | Mixed Q3 data poisoning correct/cold; 2/2 overall |
| 2026-12-18 | 3.3 | Strong | Strong | Mixed Q8 data processor vs controller correct/cold; 4/4 overall |
| 2026-12-18 | 3.4 | Strong | Strong | Mixed Q4 RTO/RPO vs MTD, MTBF, MTTR correct/reasoned; 2/2 overall |
| 2026-12-18 | 4.2 | Strong | Strong | Mixed Q1 SSD secure erase and document correct/cold; 4/4 overall |
| 2026-12-18 | 4.6 | Strong | Strong | Mixed Q7 automation guardrails correct/cold; 4/4 overall |
| 2026-12-18 | 5.2 | Strong | Strong | Mixed Q5 risk avoidance correct/cold; 2/2 overall |
| 2026-12-18 | 5.5 | Strong | Strong | Mixed Q9 benchmarking correct/cold; 2/2 overall |
