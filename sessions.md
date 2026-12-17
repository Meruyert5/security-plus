# Security+ SY0-801 - Session Log

## Session History

## 2026-12-17: Onboarding and Baseline Evaluation

**Duration**: ~30m
**Phase**: Baseline
**Domains covered**: D1, D2, D3, D4, D5
**Questions asked**: 25 (25 correct / 25 total)
**Confidence summary**: 12 knew cold / 9 reasoned it out / 3 educated guesses / 0 lucky guesses / 1 not recorded
**Key improvements**: Baseline established for 22 of 27 objectives; strong start across all five domains
**Persistent gaps**: 3.2 (screened subnet and ZTNA were educated guesses), 3.3 (tokenization was an educated guess), 2.5 (confidence not recorded); 2.3, 4.2, 4.4, 4.6, and 5.6 were not sampled
**Next session**: Targeted drilling — start with 4.6 (AI/automation in SecOps), then 4.4 and 4.2; mix in 2.3; verify 3.2 and 3.3; finish with 5.6.

## 2026-12-18: Targeted Drilling — AI Automation and Mixed Review

**Duration**: ~20m
**Phase**: Drilling
**Domains covered**: D2, D3, D4
**Questions asked**: 10 (9 correct / 10 total)
**Confidence summary**: 3 knew cold / 5 reasoned it out / 1 educated guess / 1 lucky guess
**Key improvements**: 4.6 moved to Strong (agentic AI, AI-augmented baselines, desired state management — 3/3); 2.3 moved to Strong; screened subnet (3.2) verified cold; data masking (3.3) verified with reasoning
**Persistent gaps**: 4.4 TAP vs SPAN miss (corrected later in session); 4.2 SSD sanitization/disposal was an educated guess; 3.2 ZTNA and 3.3 tokenization still need verification; 5.6 remains unassessed
**Next session**: Start with 4.4 (TAP vs SPAN, then logs/protocols/alert tuning/agents vs agentless), then 4.2; verify 3.2 ZTNA and 3.3 tokenization; assess 5.6; mix 2.5 confidence check.

## 2026-12-18: Targeted Drilling — Session 2 (All Objectives Assessed)

**Duration**: ~20m
**Phase**: Drilling
**Domains covered**: D2, D3, D4, D5
**Questions asked**: 10 (10 correct / 10 total)
**Confidence summary**: 2 knew cold / 6 reasoned it out / 2 not recorded
**Key improvements**: 4.4 moved to Strong (TAP vs SPAN verified cold; SNMP trap, alert tuning, agentless collection correct — cumulative 6/7 with earlier miss corrected); 3.2 moved to Strong (ZTNA verified reasoned); 3.3 moved to Strong (tokenization verified reasoned); 4.2 moved to Strong (assignment/accounting and asset tracking reasoned); 5.6 assessed Strong (corrective training)
**Persistent gaps**: 2.5 is 2/2 correct but confidence has not been recorded; 4.2 SSD sanitization/disposal detail from Session 1 was an educated guess and should be rechecked once in mixed review
**Next session**: 2.5 confidence check first, then 4.2 SSD sanitization quick recheck, then mixed scenario drill across all domains and a timed practice set.

## 2026-12-18: Confidence Correction (User Clarification)

**User clarification**: Every confidence prompt that came back unanswered was actually **knew it cold**; the response was sent before the button click registered.
**Affected items**:
- Baseline Q11 (2.5 malicious activity indicators) — correct, knew cold
- Drill Session 2 Q9 (agentless collection, 4.4) — correct, knew cold
- Drill Session 2 Q10 (excessive resource consumption, 2.5) — correct, knew cold
**Score changes**: Objective 2.5 moves Moderate → Strong. All 27 objectives are now Strong.
**Revised confidence totals**: 45 questions: 20 knew cold, 20 reasoned it out, 4 educated guesses, 1 lucky guess, 0 unrecorded.
**Next session**: Recheck 4.2 SSD sanitization/disposal, then run a mixed scenario drill across all domains; move to a timed practice set next.

## 2026-12-18: Mixed Maintenance Drill (Session 3)

**Duration**: ~20m
**Phase**: Mixed maintenance drill
**Domains covered**: D1, D2, D3, D4, D5 (2 questions each)
**Questions asked**: 10 (10 correct / 10 total)
**Confidence summary**: 8 knew cold / 2 reasoned it out / 0 educated / 0 lucky (one confidence prompt came back unanswered and is counted as knew cold per user clarification)
**Key improvements**: 4.2 SSD sanitization verified cold (secure erase and document); ownership (1.2), data poisoning (2.6), RTO/RPO (3.4), risk avoidance (5.2), OCSP vs CRL (1.3), automation guardrails (4.6), data processor (3.3), benchmarking (5.5), and log manipulation (2.5) all correct
**Persistent gaps**: None — all 27 objectives are Strong and no confidence flag remains open
**Next session**: Timed practice set in exam proportions (up to 90 questions, 90 minutes), then review misses and confidence; keep mixed maintenance rotation on 4.4 monitoring breadth, 4.6 AI/automation, 1.2 change management, 2.6 AI threats, 3.2/3.3 architecture/data, 5.2/5.3 formulas/agreements, and 5.5 audits.

## 2026-12-18: PBQ Quick Drill

**Duration**: ~15m
**Phase**: PBQ-style quick drill
**Domains covered**: D1, D2, D3, D4, D5
**Questions asked**: 5 PBQ-style tasks
**Correct**: 4/5
**Confidence summary**: 1 knew cold / 3 reasoned it out / 1 educated guess / 0 lucky
**Results**:
- PBQ 1 screened-subnet placement (3.2) — WRONG (picked Internal HR database, Domain controller, Employee workstation; correct is Public web server, Public DNS server, Internet-facing mail relay); reasoned.
- PBQ 2 control-type matching (1.1) — correct, knew cold.
- PBQ 3 directory traversal log analysis (2.5) — correct, reasoned.
- PBQ 4 incident response ordering (4.7) — correct, reasoned.
- PBQ 5 secure protocol ports (1.3) — correct, educated guess (443, 22, 636, 465).
**Persistent gaps**: 3.2 downgraded to Moderate due to screened-subnet placement PBQ; 1.3 port mapping is a confidence follow-up.
**Next session**: Recheck 3.2 with a new placement PBQ, drill secure protocol ports, then take the timed practice exam.

## 2026-12-18: Pre-Timed Recheck

**Duration**: ~15m
**Phase**: Targeted recheck
**Domains covered**: D1, D2, D3
**Questions asked**: 7 (5 correct / 7 total)
**Confidence summary**: 4 knew cold / 2 reasoned it out / 1 educated guess / 0 lucky
**Results**:
- Fresh screened-subnet placement PBQ (3.2) — correct, knew cold. 3.2 returns to Strong.
- Multi-select port drill (1.3) — wrong, reasoned (selected LDAP 636/TCP; LDAP is 389, LDAPS is 636).
- AI threat quick check (2.6) — wrong, educated guess (chose model evasion for a role-play safety-bypass prompt; correct is jailbreaking).
- Backout plan (1.2) — correct, knew cold.
- MTBF (3.4) — correct, knew cold.
- Port recheck (1.3) — correct, knew cold (LDAPS 636/TCP); port error corrected.
- AI recheck (2.6) — correct, reasoned (model evasion: input perturbation fools detector, model unchanged).
**Key improvements**: 3.2 corrected to Strong; port mapping corrected; 1.2 and 3.4 confirmed.
**Persistent gaps**: 2.6 drops to Moderate (3/4) until jailbreaking vs evasion is confirmed with one fresh check.
**Next session**: Fresh 2.6 jailbreaking check, then start the timed practice set.

<!--
Template for new entries:

## YYYY-MM-DD: Session Title

**Duration**: ~Xm
**Phase**: Baseline / Drilling / Practice Exam / Review
**Domains covered**: D1, D2, D3, D4, D5
**Questions asked**: N (correct/total)
**Confidence summary**: X cold / X reasoned / X guessed / X lucky
**Key improvements**: Objective X.Y moved from weak to moderate
**Persistent gaps**: Objective X.Y -- concept still confused
**Next session**: Pick up with...
-->
