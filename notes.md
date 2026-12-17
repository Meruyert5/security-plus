# Security+ SY0-801 - Study Notes

Running notes from study sessions. Grows over time. Review before the exam.

---

## Missed Questions & Corrections

_Notes added here after each wrong answer during quizzing. Include the objective, what you chose, why it was wrong, and the correct idea._

- **2026-12-17 baseline:** No incorrect answers (25/25). Three correct answers were educated guesses and are logged under Decision Rules for revisit: 3.2 screened subnet, 3.2 ZTNA, and 3.3 tokenization.
- **2026-12-18 Drill Q7 (4.4):** Question described a passive device copying every frame, including malformed frames, regardless of switch load. I chose **SPAN port**; correct answer is **Network TAP**. Confidence: lucky guess. Why SPAN is wrong: a SPAN (Switched Port Analyzer) port is a switch feature that mirrors selected traffic; it can drop frames under load and skip errored frames. A network TAP is a dedicated hardware splitter that copies traffic at the physical layer without competing for switch resources. **Retrieval:** Drill Q10 later asked the same distinction and I answered **Network TAP** correctly with reasoning, so the correction is working, but it stays on the priority list.

---

## Decision Rules

_Distinguishing patterns for commonly confused concepts. Added when a wrong answer reveals a useful heuristic._

### 2026-12-17 — Baseline confidence flags

- **Screened subnet (3.2):** Public-facing servers placed in their own subnet between an outer firewall (allows required internet traffic in) and an inner firewall (blocks most traffic toward the internal network). This is the modern term for a DMZ (Demilitarized Zone). If the question describes one subnet sandwiched between two firewalls with public servers in it, pick **screened subnet**. **Status 2026-12-18:** verified cold in Drill Q2 — resolved.
- **ZTNA (Zero Trust Network Access) (3.2):** Per-application, per-request access to internal apps based on user identity and device health, without placing the user on the corporate network. Trigger words: "only the app they need," "per request," "identity and device posture," "not by VPN." A traditional VPN places the user on the network; a CASB (Cloud Access Security Broker) governs cloud-app use; ZTNA brokers access to private apps. **Status:** still needs a fresh verification question.
- **Tokenization (3.3):** Replaces sensitive data with a random token and stores the mapping in a separate token vault; reversible only through the vault. Triggers: "random value," "lookup table," "format-preserving," "can map back through a protected vault." Hashing is one-way; salting adds a random value before hashing a password; masking hides part of a value but is not a vault-based token system. **Status:** still needs a fresh verification question.

### 2026-12-18 — Drill Session 1 rules

- **Network TAP vs SPAN/port mirroring (4.4):** A **network TAP (Test Access Point)** is a passive hardware device that splits a physical link and copies every frame, including malformed frames, without competing for switch CPU or dropping under normal bursts. A **SPAN (Switched Port Analyzer) port / port mirroring** is a switch feature that copies selected ports or VLANs to a monitoring port; it is convenient and agentless but can drop frames under load and may skip errored frames. Triggers for TAP: "passive device," "every frame," "malformed frames," "regardless of switch load," "does not use switch resources." Triggers for SPAN: "switch feature," "mirror port," "copies selected VLANs," "may drop packets under load." NetFlow is flow metadata, not full frames; SNMP trap is a device alert.
- **Data masking vs tokenization vs hashing vs encryption (3.3):** **Masking** hides or redacts part of a value while preserving format; it does not require reversibility. **Tokenization** replaces a value with a random token stored via a protected token vault and is reversible through authorized lookup. **Hashing** is one-way and produces a fixed digest; it does not preserve the original format or act as a reversible vault. **Encryption** is reversible with a key. **Status 2026-12-18:** data masking verified with reasoning; tokenization still needs a fresh check.
- **SSD sanitization and disposal (4.2/3.3):** Deleting files or quick-formatting removes references, not data. Overwriting is unreliable on SSDs because of wear leveling and bad-block management. Use the drive’s built-in **ATA Secure Erase** or cryptographic erase/factory reset where supported, verify, document the sanitization, and update the inventory. Degaussing works only on magnetic media, not SSDs. **Status 2026-12-18:** answered correctly in Drill Q8 but confidence was an educated guess — revisit.

---

## Mnemonics & Memory Aids

_Memorable phrases, acronyms-within-acronyms, and other recall helpers._

- **TAP = physically splits the wire. SPAN = the switch copies what it can.** If the stem says "passive device" or "malformed frames, regardless of switch load," choose TAP.
- **SSD sanitization = erase the controller’s way** (ATA Secure Erase or crypto erase), not "overwrite it seven times" and never degaussing.

---

## Exam Traps

_Patterns where real-world experience leads to the wrong exam answer. The exam often takes a strict, policy-based, or legalistic view._

- **CVSS (Common Vulnerability Scoring System) base score is technical severity, not complete organizational risk.** A 9.8 on an isolated lab system with no sensitive data is still high severity, but contextual risk is lower than the same score on an exposed, regulated production host. Do not say "ignore it," and do not assume the CVSS number alone sets patch order.
- **SPAN is not a TAP.** A SPAN port is a switch mirroring feature. A TAP is a separate hardware splitter that copies every frame. Do not treat them as interchangeable in monitoring design questions.
- **Tokenization is not masking.** If the scenario needs a protected lookup table or vault to recover the original value, that is tokenization. If the format is preserved and the original is not needed, that is masking.
- **Correct answers with "Educated guess" are fragile knowledge.** Revisit 3.2 ZTNA, 3.3 tokenization, and 4.2 SSD disposal before calling them strong.

---

## High-Yield V8 Watchlist

_Seeded from the SY0-801 objectives; update as your baseline reveals strengths and gaps._

- **AI threats (2.6):** distinguish data poisoning, prompt injection, jailbreaking, evasion, hallucinations, bias, privacy, and code execution.
- **AI in SecOps (4.6):** distinguish agentic AI, chatbots, predictive analysis, and AI-augmented baselines.
- **Change management (1.2):** know CAB approval, impact analysis, backout planning, fail forward, maintenance windows, dependencies, and documentation/version control.
- **New vectors (2.3):** RCS, collaboration tools, QR codes/quishing, deepfakes, CAPTCHA lures, browser extensions, session tokens, and living-off-the-land tools.
- **Vulnerability metrics (2.1/4.3):** CVE is an identifier, CVSS is severity, CWE is weakness class, EPSS is exploitation probability, and CVSS is not a substitute for asset context.
- **Architecture (3.x):** compare serverless, multicloud, IaC, microservices, segmentation, OT, air gaps, SSE/SASE, and Zero Trust.
- **Monitoring (4.4):** distinguish network TAP vs SPAN port, SIEM vs SOAR, packet capture vs flow records, and agent-based vs agentless collection.
- **Data roles and methods (3.3/5.4):** owner, custodian, steward, operator, controller, processor, and subprocessor; masking vs tokenization vs hashing vs encryption.
- **Risk and recovery (5.2/3.4):** SLE, ALE, ARO, RTO, RPO, MTTR, and MTBF.
