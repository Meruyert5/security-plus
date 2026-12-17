# Security+ SY0-801 - Study Notes

Running notes from study sessions. Grows over time. Review before the exam.

---

## Missed Questions & Corrections

_Notes added here after each wrong answer during quizzing. Include the objective, what you chose, why it was wrong, and the correct idea._

- **2026-12-17 baseline:** No incorrect answers (25/25). Three correct answers were educated guesses and are logged under Decision Rules for revisit: 3.2 screened subnet, 3.2 ZTNA, and 3.3 tokenization.
- **2026-12-18 Drill Q7 (4.4):** Question described a passive device copying every frame, including malformed frames, regardless of switch load. I chose **SPAN port**; correct answer is **Network TAP**. Confidence: lucky guess. Why SPAN is wrong: a SPAN (Switched Port Analyzer) port is a switch feature that mirrors selected traffic; it can drop frames under load and skip errored frames. A network TAP is a dedicated hardware splitter that copies traffic at the physical layer without competing for switch resources. **Retrieval:** Drill Q10 later asked the same distinction and I answered **Network TAP** correctly with reasoning; Drill S2 Q1 then verified it **knew cold**. Resolved.
- **2026-12-18 Drill Session 2:** 10/10 correct — no misses. Q9 (agentless collection) and Q10 (excessive resource consumption) were correct; the user later confirmed both unrecorded confidence ratings were **knew it cold** (button timing), so 2.5 is now Strong.
- **2026-12-18 Mixed Drill (Session 3):** 10/10 correct — no misses. Q2 confidence came back unanswered and is counted as **knew it cold** per the user’s clarification. The last open detail, 4.2 sanitization, is resolved cold.
- **2026-12-18 PBQ Quick Drill:** 4/5 correct.
  - **PBQ 1 (3.2 screened-subnet placement) — WRONG.** Selected Internal HR database, Domain controller, and Employee workstation. Correct: Public web server, Public DNS server, Internet-facing mail relay. Confidence: reasoned. Fix: screened subnet holds only internet-facing systems between the outer and inner firewalls; internal databases, domain controllers, and workstations stay on the protected internal network. This is an application gap, so 3.2 is back to Moderate until a fresh placement check.
  - **PBQ 2 (1.1 control types):** correct — knew cold.
  - **PBQ 3 (2.5 directory traversal log):** correct — reasoned.
  - **PBQ 4 (4.7 IR order):** correct — reasoned.
  - **PBQ 5 (1.3 ports 443/22/636/465):** correct but **educated guess** — drill default ports once.
- **2026-12-18 Pre-timed recheck:** 5/7 correct.
  - **Multi-select port drill (1.3) — WRONG:** selected LDAP — 636/TCP; LDAP is 389/TCP and LDAPS is 636/TCP. Confidence: reasoned. Recheck then answered **LDAPS — 636/TCP** correctly and **knew cold** — corrected.
  - **AI threat quick check (2.6) — WRONG:** chose model evasion for a role-play prompt bypassing safety rules; correct is **jailbreaking**. Confidence: educated guess. Recheck then answered **model evasion** correctly and reasoned (input perturbation fools a detector, model unchanged). Jailbreaking still needs one fresh check.
  - Backout plan (1.2), MTBF (3.4), fresh screened-subnet placement PBQ (3.2), and the LDAPS port recheck were all correct and knew cold; model-evasion recheck was correct and reasoned.

---

## Decision Rules

_Distinguishing patterns for commonly confused concepts. Added when a wrong answer reveals a useful heuristic._

### 2026-12-17 — Baseline confidence flags

- **Screened subnet (3.2):** Public-facing servers placed in their own subnet between an outer firewall (allows required internet traffic in) and an inner firewall (blocks most traffic toward the internal network). This is the modern term for a DMZ (Demilitarized Zone). If the question describes one subnet sandwiched between two firewalls with public servers in it, pick **screened subnet**. **Status 2026-12-18:** verified cold in Drill Q2 — resolved.
- **ZTNA (Zero Trust Network Access) (3.2):** Per-application, per-request access to internal apps based on user identity and device health, without placing the user on the corporate network. Trigger words: "only the app they need," "per request," "identity and device posture," "not by VPN." A traditional VPN places the user on the network; a CASB (Cloud Access Security Broker) governs cloud-app use; ZTNA brokers access to private apps. **Status 2026-12-18:** verified reasoned in Drill S2 Q3 — resolved.
- **Tokenization (3.3):** Replaces sensitive data with a random token and stores the mapping in a separate token vault; reversible only through the vault. Triggers: "random value," "lookup table," "format-preserving," "can map back through a protected vault." Hashing is one-way; salting adds a random value before hashing a password; masking hides part of a value but is not a vault-based token system. **Status 2026-12-18:** verified reasoned in Drill S2 Q5 — resolved.

### 2026-12-18 — Drill Session 1 rules

- **Network TAP vs SPAN/port mirroring (4.4):** A **network TAP (Test Access Point)** is a passive hardware device that splits a physical link and copies every frame, including malformed frames, without competing for switch CPU or dropping under normal bursts. A **SPAN (Switched Port Analyzer) port / port mirroring** is a switch feature that copies selected ports or VLANs to a monitoring port; it is convenient and agentless but can drop frames under load and may skip errored frames. Triggers for TAP: "passive device," "every frame," "malformed frames," "regardless of switch load," "does not use switch resources." Triggers for SPAN: "switch feature," "mirror port," "copies selected VLANs," "may drop packets under load." NetFlow is flow metadata, not full frames; SNMP trap is a device alert.
- **Data masking vs tokenization vs hashing vs encryption (3.3):** **Masking** hides or redacts part of a value while preserving format; it does not require reversibility. **Tokenization** replaces a value with a random token stored via a protected token vault and is reversible through authorized lookup. **Hashing** is one-way and produces a fixed digest; it does not preserve the original format or act as a reversible vault. **Encryption** is reversible with a key. **Status 2026-12-18:** data masking verified with reasoning and tokenization verified with reasoning in Drill S2 Q5 — both resolved.
- **SSD sanitization and disposal (4.2/3.3):** Deleting files or quick-formatting removes references, not data. Overwriting is unreliable on SSDs because of wear leveling and bad-block management. Use the drive’s built-in **ATA Secure Erase** or cryptographic erase/factory reset where supported, verify, document the sanitization, and update the inventory. Degaussing works only on magnetic media, not SSDs. **Status 2026-12-18:** Drill S1 Q8 was initially an educated guess; Drill S2 verified assignment/accounting and tracking with reasoning; **Mixed Q1 verified secure erase and documentation cold — resolved.**

### 2026-12-18 — Mixed Drill rules

- **RTO vs RPO vs MTD (3.4):** **RTO (Recovery Time Objective)** = maximum time to restore systems after a disruption. **RPO (Recovery Point Objective)** = maximum acceptable data loss measured in time, which sets backup frequency. **MTD (Maximum Tolerable Downtime)** = longest outage the business process can survive; RTO must fit inside MTD. **MTBF (Mean Time Between Failures)** = reliability between failures; **MTTR (Mean Time To Repair)** = average repair time. Trigger: "restore within two hours" = RTO; "backups no more than 15 minutes old" = RPO.
- **Risk treatment — avoid vs transfer vs mitigate vs accept (5.2):** **Avoid** = stop the risky activity entirely (shut down the service). **Transfer** = shift financial impact, such as cyber insurance. **Mitigate** = add controls to reduce likelihood or impact. **Accept** = retain the risk with management sign-off. Trigger: "liability outweighs the revenue, so it shuts the service down" = **avoidance**.
- **OCSP vs CRL vs CSR vs SAN (1.3):** **OCSP (Online Certificate Status Protocol)** = real-time status of one certificate by contacting the issuing CA (Certificate Authority). **CRL (Certificate Revocation List)** = CA-published signed list of revoked serial numbers, downloaded periodically. **CSR (Certificate Signing Request)** = file asking the CA to issue a certificate. **SAN (Subject Alternative Name)** = certificate field listing the hostnames or IPs it covers. Trigger: "single certificate, real-time, no full list" = **OCSP**.
- **Automation guardrails vs process engineering vs complexity vs financial (4.6):** **Guardrails** = limits that keep automation safe: least-privilege automation account, human approval for high-impact actions, staged testing, logging, rate limits, rollback/kill switch. **Process engineering** = redesigning the workflow before automating it. **Complexity** = brittle dependencies and many integrations. **Financial** = cost versus savings. Trigger: "limits permissions, approval required, tests in staging" = **guardrails**.
- **Controller vs processor vs subject vs owner (3.3/5.4):** **Controller** = decides why and how personal data is processed (the hospital). **Processor** = processes on the controller’s documented instructions (the cloud vendor). **Subprocessor** = hired by a processor. **Data subject** = the individual the data is about. **Data owner** = internal role accountable for classification and protection. Trigger: "decides why and how" = **controller**; "under written instructions, on behalf of" = **processor**.
- **Benchmarking vs attestation vs penetration testing vs vulnerability scanning (5.5):** **Benchmarking** = comparing practices and metrics with peers or industry leaders. **Attestation** = formal declaration/validation that controls meet requirements. **Penetration testing** = authorized simulated attack. **Vulnerability scanning** = automated search for known weaknesses. Trigger: "compare with peers/industry leaders" = **benchmarking**.
- **Data poisoning vs prompt injection vs jailbreaking vs hallucination (2.6):** **Data poisoning** = corrupt training/fine-tuning data or labels so the model learns wrong behavior. **Prompt injection** = hidden instructions hijack runtime behavior. **Jailbreaking** = crafted prompt bypasses safety guardrails. **Hallucination** = model fabricates false information. Trigger: "labels changed during training" = **data poisoning**.
- **Ownership vs impact analysis vs backout planning vs maintenance window (1.2):** **Ownership** = named person accountable for the change. **Impact analysis** = what could be affected. **Backout planning** = how to restore prior state. **Maintenance window** = approved time period for the change. Trigger: "which named person is accountable" = **ownership**.
- **Log manipulation as an IoC (Indicator of Compromise) (2.5):** Deleted or altered logs, gaps, changed timestamps, or modified event details indicate an attacker trying to hide activity. Compare with account lockout, impossible travel, concurrent sessions, excessive resource consumption, and unusual outbound connections. Trigger: "deleted entries and changed timestamps" = **log manipulation**.

### 2026-12-18 — PBQ Quick Drill rules

- **Screened-subnet placement (3.2) — fix this first:** The screened subnet (formerly DMZ, Demilitarized Zone) sits between two firewalls and holds ONLY systems that must accept or broker traffic from untrusted networks: public web servers, public DNS (Domain Name System) servers, internet-facing mail relays, reverse proxies, and similar public-facing services. **Never place** internal HR (Human Resources) databases, domain controllers, employee workstations, file shares, or internal application servers there. Triggers: "public-facing / must accept internet traffic" = screened subnet; "internal / HR / domain controller / workstation" = protected internal network. The outer firewall allows required inbound traffic to the screened subnet; the inner firewall blocks almost all traffic from the screened subnet into the internal network.
- **Directory traversal (2.5):** `../` sequences in a file parameter attempt to escape the intended web root and read files outside it. `200 OK` responses suggest possible success. Validate and canonicalize requested paths, use allowlists or fixed file identifiers, and run the web service with least privilege. SQL injection uses query syntax, XSS (Cross-Site Scripting) injects browser scripts, and command injection runs operating-system commands.
- **Secure protocol default ports (1.3) — drill:** HTTPS (Hypertext Transfer Protocol Secure) 443/TCP; SSH (Secure Shell) and SFTP (SSH File Transfer Protocol) 22/TCP; LDAPS (Lightweight Directory Access Protocol over TLS/SSL) 636/TCP; SMTPS (Simple Mail Transfer Protocol Secure) 465/TCP. Compare with HTTP 80, FTP 21, Telnet 23, LDAP 389, SMTP relay 25, SMTP submission 587 (STARTTLS), and DNS 53. HTTPS = 443, SFTP = 22, LDAPS = 636, SMTPS = 465.
- **Incident response order (4.7):** Detect/validate the alert → contain (isolate) → eradicate (remove malware and close the vector) → recover/restore from clean backup → monitor and capture lessons learned. Do not eradicate before containing, and do not restore before the cause is removed.
- **Jailbreaking vs model evasion vs prompt injection vs data poisoning (2.6):** **Jailbreaking** = a user prompt or role-play gets the model to bypass its safety guardrails (“pretend you have no restrictions”). **Model evasion** = modifying the input so a detector misclassifies it (adversarial noise on malware or images); the model itself is unchanged. **Prompt injection** = hidden instructions in a user prompt or external content hijack runtime behavior. **Data poisoning** = corrupting training or fine-tuning data/labels. Triggers: "pretend/role-play/no restrictions" = **jailbreaking**; "slightly modified malware fools the ML detector" = **evasion**; "hidden text in a PDF" = **prompt injection**; "false labels during training" = **poisoning**.
- **Ports after correction (1.3):** LDAPS = 636/TCP; LDAP = 389/TCP; SMTPS = 465/TCP; SMTP submission with STARTTLS = 587/TCP; SFTP = 22/TCP; FTP control = 21/TCP; HTTPS = 443/TCP; HTTP = 80/TCP. The earlier LDAP/LDAPS mix-up was corrected with a cold answer, but keep ports in rotation.

### 2026-12-18 — Drill Session 2 rules

- **Network TAP vs SPAN (4.4) — resolved:** verified **cold** in Drill S2 Q1. Network TAP = passive hardware splitter on the link, copies every frame without switch load. SPAN port = switch feature that mirrors selected traffic and may drop under load. If the stem says "100% of traffic," "fiber link," "no switch CPU," or "rejects a mirror port," choose **Network TAP**.
- **SNMP trap vs NetFlow vs IPFIX vs Syslog (4.4):** **SNMP trap** = unsolicited alert pushed by a device agent to a manager (UDP 162); polling uses UDP 161. **NetFlow** and **IPFIX (IP Flow Information Export)** = flow metadata (who talked to whom, ports, bytes, duration), not full packets or alert thresholds. **Syslog** = log messages sent to a central host (UDP 514; Syslog over TLS 6514). Trigger for "interface goes down" or "CPU crosses threshold" alert pushed to the management station = **SNMP trap**.
- **Agent-based vs agentless collection (4.4):** **Agent-based** installs software on the host for deeper telemetry and control, but needs management and cannot cover devices that do not support agents. **Agentless** uses network scans, DHCP (Dynamic Host Configuration Protocol) fingerprinting, APIs, or remote queries; easier for guests, IoT (Internet of Things), and medical devices, but shallower detail. Trigger: "cannot install software" or "guest/medical device" = **agentless**.
- **Alert tuning (4.4):** Adjusting thresholds, filters, suppression, and routing to reduce false positives without hiding true threats (false negatives); document every change and review analyst feedback. Trigger: "too many alerts," "analysts ignore them," "adjust thresholds/suppress known-good" = **alert tuning**.
- **Assignment/accounting vs monitoring/asset tracking (4.2):** **Assignment/accounting** assigns an asset to a user or owner and records accountability. **Monitoring/asset tracking** keeps location, owner, and status current as the asset moves, using tools such as barcode scanners and RFID (Radio Frequency Identification) tags. Trigger: "who is accountable?" = assignment/accounting; "location and owner updated as it moves" = monitoring/asset tracking.
- **Corrective vs initial vs ongoing vs targeted training (5.6):** **Initial/onboarding** = new hires. **Ongoing** = continuous refreshers for everyone. **Targeted** = focused instruction for a specific role, skill gap, or compliance need. **Corrective** = mandatory remediation required after a violation, incident, or performance deficiency. Trigger: "clicked the simulated phish, must complete a remedial module before regaining access" = **corrective training**.

---

## Mnemonics & Memory Aids

_Memorable phrases, acronyms-within-acronyms, and other recall helpers._

- **TAP = physically splits the wire. SPAN = the switch copies what it can.** If the stem says "passive device" or "malformed frames, regardless of switch load," choose TAP.
- **SSD sanitization = erase the controller’s way** (ATA Secure Erase or crypto erase), not "overwrite it seven times" and never degaussing.
- **SNMP trap = the device calls the manager.** Interface down or CPU threshold pushed to the management station = trap, not a flow record or syslog.
- **Agentless = no software to install; shallower detail.** If the endpoint cannot install an agent (guest, medical device, IoT), pick agentless.
- **Initial = new hire · Ongoing = everyone · Targeted = specific gap · Corrective = after a failure.**
- **Controller decides WHY and HOW; processor follows instructions.** Subprocessor is below processor.
- **OCSP = one cert, real time. CRL = full list, periodic.**
- **Avoid = stop doing it · Transfer = insure it · Mitigate = add controls · Accept = sign off.**
- **RTO = time to restore · RPO = data loss in time · MTD = business’s maximum outage · MTTR = repair time · MTBF = time between failures.**
- **Guardrails: least privilege, approvals, staging, logging, kill switch.**
- **Screened subnet = public faces only.** Web server, public DNS server, internet-facing mail relay go there; HR database, domain controller, workstation stay inside.
- **Ports to burn in: HTTPS 443 · SSH/SFTP 22 · LDAPS 636 · SMTPS 465.** Then recall 587 = submission STARTTLS, 389 = LDAP, 21 = FTP, 25 = SMTP relay.
- **Jailbreak = talk the model out of its rules. Evasion = disguise the input from the detector.** Poisoning changes the training data; injection hides instructions in content.

---

## Exam Traps

_Patterns where real-world experience leads to the wrong exam answer. The exam often takes a strict, policy-based, or legalistic view._

- **CVSS (Common Vulnerability Scoring System) base score is technical severity, not complete organizational risk.** A 9.8 on an isolated lab system with no sensitive data is still high severity, but contextual risk is lower than the same score on an exposed, regulated production host. Do not say "ignore it," and do not assume the CVSS number alone sets patch order.
- **SPAN is not a TAP.** A SPAN port is a switch mirroring feature. A TAP is a separate hardware splitter that copies every frame. Do not treat them as interchangeable in monitoring design questions.
- **Tokenization is not masking.** If the scenario needs a protected lookup table or vault to recover the original value, that is tokenization. If the format is preserved and the original is not needed, that is masking.
- **The latest AI confusion is jailbreaking vs model evasion (2.6).** Jailbreaking is a user prompt/role-play that bypasses safety rules; evasion changes an input to fool a detector without changing the model. 2.6 is Moderate (3/4) until jailbreaking is confirmed cold.
- **Screened-subnet placement was corrected.** The fresh placement PBQ was correct cold. Keep the boundary rule: only public-facing systems go between the firewalls; internal HR databases, domain controllers, and workstations stay inside.
- **Port 587 is not SMTPS 465.** 587 is authenticated client submission with STARTTLS; 465 is implicit TLS SMTPS. 636 is LDAPS; 389 is plain LDAP. The LDAPS 636 recheck was correct cold; keep ports warm.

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
