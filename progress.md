# Security+ SY0-801 - Progress Tracker

## Overall Readiness

**Status**: Baseline complete — targeted drilling
**Estimated score**: 25/25 on the baseline (100%); full exam score not yet estimated
**Last updated**: 2026-12-17
**Trajectory**: Strong start; confidence gaps in Domain 3

## Baseline Summary

**Date**: 2026-12-17
**Questions**: 25 (5 per domain)
**Correct**: 25/25
**Confidence**: 12 knew cold, 9 reasoned it out, 3 educated guesses, 0 lucky guesses, 1 not recorded
**Not sampled**: 2.3, 4.2, 4.4, 4.6, 5.6
**Confidence flags**: 3.2 (two educated guesses), 3.3 (one educated guess), 2.5 (confidence not recorded)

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
| 2.3 Describe threat vectors and sources | Not assessed | - | Not sampled in baseline; drill next |
| 2.4 Explain types of vulnerabilities and attack surfaces | Strong | 2026-12-17 | Q8 (cold); TOCTOU race condition |
| 2.5 Given a scenario, analyze indicators of malicious activity | Moderate | 2026-12-17 | Q11 correct; confidence not recorded; quick check |
| 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage | Strong | 2026-12-17 | Q2 (reasoned); indirect prompt injection |

**Domain score**: 5/5 correct — Strong (2.3 unassessed; 2.5 confidence unrecorded)

---

## Domain 3: Security Architecture (19%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 3.1 Compare and contrast security implications of different architecture models | Strong | 2026-12-17 | Q9 (cold); serverless and multicloud |
| 3.2 Given a scenario, manage the security architecture to best protect the infrastructure | Moderate | 2026-12-17 | Q14 and Q25 correct, but both were educated guesses; revisit screened subnet and ZTNA |
| 3.3 Summarize concepts and strategies used to protect data | Moderate | 2026-12-17 | Q19 correct, but educated guess; revisit tokenization vs hashing/masking |
| 3.4 Explain the importance of resilience and recovery in security architecture | Strong | 2026-12-17 | Q4 (reasoned); differential restore set |

**Domain score**: 5/5 correct — Moderate confidence (3.2 and 3.3 were educated guesses)

---

## Domain 4: Security Operations (27%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment | Strong | 2026-12-17 | Q7 (cold); web application firewall |
| 4.2 Explain the security implications of proper hardware, software, and data asset management | Not assessed | - | Not sampled in baseline; drill next |
| 4.3 Given a scenario, perform tasks associated with vulnerability management | Strong | 2026-12-17 | Q13 (reasoned); exposure and criticality |
| 4.4 Explain security alerting and monitoring concepts and tools | Not assessed | - | Not sampled in baseline; drill next |
| 4.5 Given a scenario, apply concepts related to identity and access management | Strong | 2026-12-17 | Q1 (cold); privilege creep |
| 4.6 Given a scenario, apply automation and orchestration solutions to secure operations | Not assessed | - | Not sampled in baseline; high-priority new V8 content |
| 4.7 Summarize concepts associated with incident response activities | Strong | 2026-12-17 | Q23 (cold); containment |
| 4.8 Given a scenario, use data, artifacts and sources to support a security investigation | Strong | 2026-12-17 | Q18 (reasoned); NetFlow/IPFIX records |

**Domain score**: 5/5 correct — Strong (4.2, 4.4, and 4.6 unassessed)

---

## Domain 5: Security Program Management and Oversight (14%)

| Objective | Score | Last Assessed | Notes |
| --- | --- | --- | --- |
| 5.1 Explain the importance of governance, risk, and compliance artifacts | Strong | 2026-12-17 | Q20 (cold); standard vs policy/procedure/guideline |
| 5.2 Explain the impact of risk management processes on the security of the organization | Strong | 2026-12-17 | Q5 (reasoned); ALE calculation |
| 5.3 Explain the assessment and management processes associated with third-party risk | Strong | 2026-12-17 | Q10 (reasoned); MOU vs binding agreements |
| 5.4 Summarize elements of effective security compliance | Strong | 2026-12-17 | Q15 (cold); GDPR right to erasure |
| 5.5 Explain concepts associated with audit and assessment activities | Strong | 2026-12-17 | Q24 (cold); independent third-party audit |
| 5.6 Given a scenario, apply security awareness concepts to improve organizational security | Not assessed | - | Not sampled in baseline; drill next |

**Domain score**: 5/5 correct — Strong (5.6 unassessed)

---

## Priority Queue

| Priority | Objective | Domain Weight | Why | Next Action |
| ---: | --- | ---: | --- | --- |
| 1 | 4.6 Automation and orchestration | 27% | Unassessed; major new V8 AI/automation content | Drill AI capabilities, use cases, guardrails, CI/CD, workflows, and integrations |
| 2 | 4.4 Alerting and monitoring | 27% | Unassessed in heaviest domain | Drill SIEM, SOAR, log sources, protocols, alert tuning, agents vs agentless |
| 3 | 4.2 Asset management | 27% | Unassessed in heaviest domain | Drill asset lifecycle, tracking, assignment, disposal |
| 4 | 2.3 Threat vectors and sources | 24% | Unassessed in second-heaviest domain | Drill message, image, browser, network, endpoint, supply chain, human, IoT, OT, and signal vectors |
| 5 | 3.2 Security architecture protection | 19% | 2/2 correct but both were educated guesses | Verify screened subnet, ZTNA, SSE/SASE, segmentation, placement, failure modes |
| 6 | 3.3 Data protection | 19% | Correct by educated guess | Verify tokenization vs hashing/masking, data roles, classifications and states |
| 7 | 5.6 Security awareness | 14% | Unassessed | Drill training types, delivery, effectiveness metrics, and topics |
| 8 | 2.5 Malicious activity indicators | 24% | Correct, but confidence was not recorded | Mix in one or two indicator checks to confirm |

All other objectives scored Strong on the baseline. Keep mixing them in for 30–40% of questions so they do not decay.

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
