# Security+ SY0-801 - Progress Tracker

## Overall Readiness

**Status**: All 27 objectives assessed and Strong — maintenance/mixed review
**Estimated score**: 44/45 combined baseline + drills (97.8%); full exam score not yet estimated
**Last updated**: 2026-12-18
**Trajectory**: Very strong; 10/10 in Drill Session 2. The user confirmed every unrecorded confidence prompt was “knew it cold” (button timing), so 2.5 is upgraded to Strong and all 27 objectives are now Strong. Only the 4.2 SSD sanitization detail needs a quick recheck.

**Combined confidence across 45 questions**: 20 knew cold, 20 reasoned it out, 4 educated guesses, 1 lucky guess, 0 unrecorded.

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
**Still open**: 4.2 SSD sanitization/disposal detail from Drill Session 1 was only an educated guess, so recheck it once in mixed review
**Unassessed after session**: None — all 27 objectives have been assessed

---

## Domain 1: General Security Concepts (16%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 1.1 Explain security concepts and controls | Strong | 2026-12-17 | Baseline Q12 (reasoned), Q22 (cold); 2/2 |
| 1.2 Given a scenario, demonstrate the impact of change management processes on security | Strong | 2026-12-17 | Baseline Q3 (cold); fail forward vs backout |
| 1.3 Explain the importance of using appropriate cryptographic solutions | Strong | 2026-12-17 | Baseline Q6 (reasoned), Q16 (cold); 2/2 |

**Domain score**: 5/5 correct — Strong

---

## Domain 2: Threats, Vulnerabilities, and Attacks (24%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 2.1 Explain characteristics of threats and vulnerabilities | Strong | 2026-12-17 | Baseline Q21 (reasoned); CVSS severity vs contextual risk |
| 2.2 Describe common threat actors and motivations | Strong | 2026-12-17 | Baseline Q17 (cold); state-sponsored APT |
| 2.3 Describe threat vectors and sources | Strong | 2026-12-18 | Drill S1 Q9 (reasoned); browser-based extension and session-token theft |
| 2.4 Explain types of vulnerabilities and attack surfaces | Strong | 2026-12-17 | Baseline Q8 (cold); TOCTOU race condition |
| 2.5 Given a scenario, analyze indicators of malicious activity | Strong | 2026-12-18 | Baseline Q11 and Drill S2 Q10 correct; user confirmed both were knew cold; impossible travel/concurrent sessions and excessive resource consumption |
| 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage | Strong | 2026-12-17 | Baseline Q2 (reasoned); indirect prompt injection |

**Domain score**: 7/7 correct across baseline + drills — Strong

---

## Domain 3: Security Architecture (19%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 3.1 Compare and contrast security implications of different architecture models | Strong | 2026-12-17 | Baseline Q9 (cold); serverless and multicloud |
| 3.2 Given a scenario, manage the security architecture to best protect the infrastructure | Strong | 2026-12-18 | Screened subnet verified cold (Drill S1 Q2); ZTNA verified reasoned (Drill S2 Q3); both baseline flags resolved |
| 3.3 Summarize concepts and strategies used to protect data | Strong | 2026-12-18 | Data masking verified reasoned (Drill S1 Q4); tokenization verified reasoned (Drill S2 Q5); both baseline flags resolved |
| 3.4 Explain the importance of resilience and recovery in security architecture | Strong | 2026-12-17 | Baseline Q4 (reasoned); differential restore set |

**Domain score**: 9/9 correct across baseline + drills — Strong

---

## Domain 4: Security Operations (27%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment | Strong | 2026-12-17 | Baseline Q7 (cold); web application firewall |
| 4.2 Explain the security implications of proper hardware, software, and data asset management | Strong | 2026-12-18 | Drill S2 Q2 assignment/accounting (reasoned) and Q7 monitoring/tracking (reasoned); Drill S1 Q8 SSD sanitization was an educated guess and is worth one quick recheck |
| 4.3 Given a scenario, perform tasks associated with vulnerability management | Strong | 2026-12-17 | Baseline Q13 (reasoned); exposure and criticality |
| 4.4 Explain security alerting and monitoring concepts and tools | Strong | 2026-12-18 | 6/7 across sessions; S1 Q7 TAP vs SPAN miss (lucky guess) corrected in S1 Q10 and verified cold in S2 Q1; SNMP trap (reasoned), alert tuning (cold), agentless collection (correct; later confirmed knew cold) |
| 4.5 Given a scenario, apply concepts related to identity and access management | Strong | 2026-12-17 | Baseline Q1 (cold); privilege creep |
| 4.6 Given a scenario, apply automation and orchestration solutions to secure operations | Strong | 2026-12-18 | Drill S1 Q1 agentic AI (reasoned), Q3 AI-augmented baselines (reasoned), Q5 desired state management (cold); 3/3 |
| 4.7 Summarize concepts associated with incident response activities | Strong | 2026-12-17 | Baseline Q23 (cold); containment |
| 4.8 Given a scenario, use data, artifacts and sources to support a security investigation | Strong | 2026-12-17 | Baseline Q18 (reasoned); NetFlow/IPFIX records |

**Domain score**: 16/17 correct across baseline + drills — Strong

---

## Domain 5: Security Program Management and Oversight (14%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 5.1 Explain the importance of governance, risk, and compliance artifacts | Strong | 2026-12-17 | Baseline Q20 (cold); standard vs policy/procedure/guideline |
| 5.2 Explain the impact of risk management processes on the security of the organization | Strong | 2026-12-17 | Baseline Q5 (reasoned); ALE calculation |
| 5.3 Explain the assessment and management processes associated with third-party risk | Strong | 2026-12-17 | Baseline Q10 (reasoned); MOU vs binding agreements |
| 5.4 Summarize elements of effective security compliance | Strong | 2026-12-17 | Baseline Q15 (cold); GDPR right to erasure |
| 5.5 Explain concepts associated with audit and assessment activities | Strong | 2026-12-17 | Baseline Q24 (cold); independent third-party audit |
| 5.6 Given a scenario, apply security awareness concepts to improve organizational security | Strong | 2026-12-18 | Drill S2 Q8 (reasoned); corrective training vs initial, ongoing, and targeted |

**Domain score**: 6/6 correct across baseline + drills — Strong

---

## Priority Queue

All 27 objectives are now assessed and rated Strong. No objective is Weak or Moderate.

| Priority | Objective | Domain Weight | Why | Next Action |
| ---: | --- | ---: | --- | --- |
| 1 | 4.2 Asset disposal detail | 27% | Objective is Strong, but SSD sanitization/disposal was an educated guess in Drill Session 1 Q8 | Recheck SSD sanitization/documentation once inside mixed review |

### Maintenance Plan

- All five domains are in maintenance rotation.
- Next session: recheck 4.2 SSD sanitization first, then run a mixed scenario drill.
- Use roughly 60–70% priority/maintenance questions and 30–40% previously strong material.
- After the mixed drill, move to a timed practice set in exam proportions (up to 90 questions, 90 minutes), then review every miss and confidence rating.
- High-value mixed-review targets: 4.4 monitoring breadth (Syslog, NetFlow/IPFIX, SCAP, packet analysis), 4.6 AI and automation guardrails, 1.2 change-management details, 2.6 AI threat distinctions, 3.2/3.3 architecture and data roles, 5.2/5.3 formulas and agreements, and 5.5 audit types.
- Keep targeting AI (2.6, 4.6), change management (1.2), and third-party/audit details (5.3, 5.5) because they are newer or detail-heavy V8 content.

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
| 2026-12-18 | 2.5 | Moderate | Moderate | Drill S2 Q10 correct; confidence not recorded again |
| 2026-12-18 | 3.2 | Moderate | Strong | Drill S2 Q3 ZTNA correct/reasoned; screened subnet verified cold in S1 |
| 2026-12-18 | 3.3 | Moderate | Strong | Drill S2 Q5 tokenization correct/reasoned; masking verified reasoned in S1 |
| 2026-12-18 | 4.2 | Moderate | Strong | Drill S2 Q2 assignment/accounting correct/reasoned; Q7 monitoring/tracking correct/reasoned |
| 2026-12-18 | 4.4 | Moderate | Strong | Drill S2 Q1 TAP correct/cold; Q4 SNMP trap correct/reasoned; Q6 alert tuning correct/cold; Q9 agentless correct/confidence not recorded; cumulative 6/7 with miss corrected |
| 2026-12-18 | 5.6 | Not assessed | Strong | Drill S2 Q8 corrective training correct/reasoned |
| 2026-12-18 | 2.5 | Moderate | Strong | User clarified baseline Q11 and Drill S2 Q10 confidence were both knew cold (button timing); 2/2 correct |
