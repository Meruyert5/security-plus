# Security+ SY0-801 - Progress Tracker

## Overall Readiness

**Status**: Targeted drilling — session 1 complete
**Estimated score**: 34/35 combined baseline + drill (97%); full exam score not yet estimated
**Last updated**: 2026-12-18
**Trajectory**: Strong; AI automation and threat vectors are now solid, and TAP vs SPAN is the first live miss

## Baseline Summary

**Date**: 2026-12-17
**Questions**: 25 (5 per domain)
**Correct**: 25/25
**Confidence**: 12 knew cold, 9 reasoned it out, 3 educated guesses, 0 lucky guesses, 1 not recorded
**Not sampled**: 2.3, 4.2, 4.4, 4.6, 5.6
**Confidence flags**: 3.2 (two educated guesses), 3.3 (one educated guess), 2.5 (confidence not recorded)

## Drill Session 1 Summary

**Date**: 2026-12-18
**Questions**: 10
**Correct**: 9/10
**Confidence**: 3 knew cold, 5 reasoned it out, 1 educated guess, 1 lucky guess
**Resolved flags**: screened subnet (3.2) verified cold; data masking (3.3) verified reasoned
**Still open**: 4.4 TAP vs SPAN miss (retrieved correctly later in the session); 4.2 SSD sanitization/disposal was an educated guess; ZTNA (3.2), tokenization (3.3), and 2.5 confidence still need verification
**Unassessed**: 5.6 (Security Awareness)

---

## Domain 1: General Security Concepts (16%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 1.1 Explain security concepts and controls | Strong | 2026-12-17 | Q12 (reasoned), Q22 (cold); 2/2 |
| 1.2 Given a scenario, demonstrate the impact of change management processes on security | Strong | 2026-12-17 | Q3 (cold); fail forward vs backout |
| 1.3 Explain the importance of using appropriate cryptographic solutions | Strong | 2026-12-17 | Q6 (reasoned), Q16 (cold); 2/2 |

**Domain score**: 5/5 correct — Strong

---

## Domain 2: Threats, Vulnerabilities, and Attacks (24%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 2.1 Explain characteristics of threats and vulnerabilities | Strong | 2026-12-17 | Q21 (reasoned); CVSS severity vs contextual risk |
| 2.2 Describe common threat actors and motivations | Strong | 2026-12-17 | Q17 (cold); state-sponsored APT |
| 2.3 Describe threat vectors and sources | Strong | 2026-12-18 | Drill Q9 (reasoned); browser-based extension and session-token theft |
| 2.4 Explain types of vulnerabilities and attack surfaces | Strong | 2026-12-17 | Q8 (cold); TOCTOU race condition |
| 2.5 Given a scenario, analyze indicators of malicious activity | Moderate | 2026-12-17 | Q11 correct; confidence not recorded; quick check |
| 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage | Strong | 2026-12-17 | Q2 (reasoned); indirect prompt injection |

**Domain score**: 6/6 correct across baseline + drill — Strong (2.5 confidence unrecorded)

---

## Domain 3: Security Architecture (19%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 3.1 Compare and contrast security implications of different architecture models | Strong | 2026-12-17 | Q9 (cold); serverless and multicloud |
| 3.2 Given a scenario, manage the security architecture to best protect the infrastructure | Moderate | 2026-12-18 | Screened subnet verified cold in Drill Q2; ZTNA still needs verification (baseline was an educated guess) |
| 3.3 Summarize concepts and strategies used to protect data | Moderate | 2026-12-18 | Data masking verified reasoned in Drill Q4; tokenization still needs verification (baseline was an educated guess) |
| 3.4 Explain the importance of resilience and recovery in security architecture | Strong | 2026-12-17 | Q4 (reasoned); differential restore set |

**Domain score**: 7/7 correct across baseline + drill — confidence gaps remain in 3.2 and 3.3

---

## Domain 4: Security Operations (27%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment | Strong | 2026-12-17 | Q7 (cold); web application firewall |
| 4.2 Explain the security implications of proper hardware, software, and data asset management | Moderate | 2026-12-18 | Drill Q8 correct but educated guess; revisit SSD sanitization/documentation and broader lifecycle |
| 4.3 Given a scenario, perform tasks associated with vulnerability management | Strong | 2026-12-17 | Q13 (reasoned); exposure and criticality |
| 4.4 Explain security alerting and monitoring concepts and tools | Moderate | 2026-12-18 | Drill Q6 SIEM correct cold; Q7 TAP vs SPAN wrong/lucky guess; Q10 TAP retrieval correct/reasoned; 2/3 |
| 4.5 Given a scenario, apply concepts related to identity and access management | Strong | 2026-12-17 | Q1 (cold); privilege creep |
| 4.6 Given a scenario, apply automation and orchestration solutions to secure operations | Strong | 2026-12-18 | Drill Q1 agentic AI (reasoned), Q3 AI-augmented baselines (reasoned), Q5 desired state management (cold); 3/3 |
| 4.7 Summarize concepts associated with incident response activities | Strong | 2026-12-17 | Q23 (cold); containment |
| 4.8 Given a scenario, use data, artifacts and sources to support a security investigation | Strong | 2026-12-17 | Q18 (reasoned); NetFlow/IPFIX records |

**Domain score**: 10/11 correct across baseline + drill — Strong overall, with 4.2 and 4.4 needing follow-up

---

## Domain 5: Security Program Management and Oversight (14%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 5.1 Explain the importance of governance, risk, and compliance artifacts | Strong | 2026-12-17 | Q20 (cold); standard vs policy/procedure/guideline |
| 5.2 Explain the impact of risk management processes on the security of the organization | Strong | 2026-12-17 | Q5 (reasoned); ALE calculation |
| 5.3 Explain the assessment and management processes associated with third-party risk | Strong | 2026-12-17 | Q10 (reasoned); MOU vs binding agreements |
| 5.4 Summarize elements of effective security compliance | Strong | 2026-12-17 | Q15 (cold); GDPR right to erasure |
| 5.5 Explain concepts associated with audit and assessment activities | Strong | 2026-12-17 | Q24 (cold); independent third-party audit |
| 5.6 Given a scenario, apply security awareness concepts to improve organizational security | Not assessed | - | Only objective still unassessed; drill next |

**Domain score**: 5/5 correct — Strong (5.6 unassessed)

---

## Priority Queue

| Priority | Objective | Domain Weight | Why | Next Action |
| ---: | --- | ---: | --- | --- |
| 1 | 4.4 Alerting and monitoring | 27% | Moderate (2/3); TAP vs SPAN was the session's only miss | Recheck TAP vs SPAN, then drill logs, protocols, alert tuning, agents vs agentless, and packet analysis |
| 2 | 4.2 Asset management | 27% | Moderate; correct answer was an educated guess | Recheck SSD sanitization/disposal, then drill asset lifecycle, tracking, assignment, and decommissioning |
| 3 | 3.2 Security architecture protection | 19% | Screened subnet is now solid; ZTNA is still unverified | Verify ZTNA, SSE/SASE, segmentation, placement, and failure modes |
| 4 | 3.3 Data protection | 19% | Data masking is now solid; tokenization is still unverified | Verify tokenization vs hashing/encryption, data roles, classifications, and states |
| 5 | 5.6 Security awareness | 14% | Only remaining unassessed objective | Drill training types, delivery mechanisms, effectiveness metrics, and topics |
| 6 | 2.5 Malicious activity indicators | 24% | Correct, but confidence was not recorded | Mix in one or two indicator checks to confirm |

All other assessed objectives are Strong or have their open piece resolved. Keep mixing them in for 30–40% of questions so they do not decay.

---

## Objective History

| Date | Objective | Previous | New | Evidence |
| --- | --- | --- | --- | --- |
| 2026-12-17 | 1.1 | Not assessed | Strong | Q12 correct/reasoned; Q22 correct/cold |
| 2026-12-17 | 1.2 | Not assessed | Strong | Q3 correct/cold |
| 2026-12-17 | 1.3 | Not assessed | Strong | Q6 correct/reasoned; Q16 correct/cold |
| 2026-12-17 | 2.1 | Not assessed | Strong | Q21 correct/reasoned |
| 2026-12-17 | 2.2 | Not assessed | Strong | Q17 correct/cold |
| 2026-12-17 | 2.4 | Not assessed | Strong | Q8 correct/cold |
| 2026-12-17 | 2.5 | Not assessed | Moderate | Q11 correct; confidence not recorded |
| 2026-12-17 | 2.6 | Not assessed | Strong | Q2 correct/reasoned |
| 2026-12-17 | 3.1 | Not assessed | Strong | Q9 correct/cold |
| 2026-12-17 | 3.2 | Not assessed | Moderate | Q14 and Q25 correct/educated guesses |
| 2026-12-17 | 3.3 | Not assessed | Moderate | Q19 correct/educated guess |
| 2026-12-17 | 3.4 | Not assessed | Strong | Q4 correct/reasoned |
| 2026-12-17 | 4.1 | Not assessed | Strong | Q7 correct/cold |
| 2026-12-17 | 4.3 | Not assessed | Strong | Q13 correct/reasoned |
| 2026-12-17 | 4.5 | Not assessed | Strong | Q1 correct/cold |
| 2026-12-17 | 4.7 | Not assessed | Strong | Q23 correct/cold |
| 2026-12-17 | 4.8 | Not assessed | Strong | Q18 correct/reasoned |
| 2026-12-17 | 5.1 | Not assessed | Strong | Q20 correct/cold |
| 2026-12-17 | 5.2 | Not assessed | Strong | Q5 correct/reasoned |
| 2026-12-17 | 5.3 | Not assessed | Strong | Q10 correct/reasoned |
| 2026-12-17 | 5.4 | Not assessed | Strong | Q15 correct/cold |
| 2026-12-17 | 5.5 | Not assessed | Strong | Q24 correct/cold |
| 2026-12-18 | 2.3 | Not assessed | Strong | Drill Q9 correct/reasoned; browser-based vector |
| 2026-12-18 | 3.2 | Moderate | Moderate | Drill Q2 screened subnet correct/cold; ZTNA still needs verification |
| 2026-12-18 | 3.3 | Moderate | Moderate | Drill Q4 data masking correct/reasoned; tokenization still needs verification |
| 2026-12-18 | 4.2 | Not assessed | Moderate | Drill Q8 correct/educated guess; SSD sanitization/disposal |
| 2026-12-18 | 4.4 | Not assessed | Moderate | Drill Q6 SIEM correct/cold; Q7 TAP vs SPAN wrong/lucky; Q10 TAP correct/reasoned |
| 2026-12-18 | 4.6 | Not assessed | Strong | Drill Q1 agentic AI correct/reasoned; Q3 AI-augmented baselines correct/reasoned; Q5 desired state management correct/cold |
