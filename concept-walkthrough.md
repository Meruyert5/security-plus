# Security+ SY0-801 (V8) - Concept Walkthrough

Quick-reference for SY0-801 (V8): persistent confusions, new V8 topics, mental models, and decision rules. Pair with hands-on practice; no exam dumps.

---

## 1. CASB - "The Bouncer at the Cloud Door"

**CASB (Cloud Access Security Broker)** gives visibility and control over cloud app use; inline (proxy) or API-based. Jobs: **discover** shadow IT, **assess** app risk, **enforce** policy, apply **DLP/threat protection**. In V8, it is one component of **SSE/SASE**.

**CASB vs DLP:** CASB asks *which app and who*; DLP asks *what data is moving* (e.g., an SSN sent via Outlook, USB, or cloud).

| Question | Tool | Key word |
|---|---|---|
| Who uses which cloud app? | CASB | app visibility, shadow IT |
| How is cloud infrastructure configured? | CSPM | posture = configuration |
| What runs inside the cloud? | CWPP | workload = VM, container, function |
| Where is sensitive data going? | DLP | content = data loss |

**Decision:** shadow IT → **CASB**; public bucket/overbroad IAM → **CSPM**; workload runtime → **CWPP**; data exfiltration → **DLP**; CSPM + CWPP suite → **CNAPP**. **Trigger:** "unauthorized cloud apps" / "shadow IT" → **CASB**.

---

## 2. NIST CSF - "The Blueprint, Not the Building Code"

| Framework | Analogy | Key word |
|---|---|---|
| **NIST CSF** | Blueprint | voluntary, outcome-based framework |
| **NIST SP 800-53** | Building code | federal control catalog, prescriptive |
| **ISO/IEC 27001** | Inspection certificate | international, certifiable ISMS |
| **CIS Controls** | Prioritized to-do list | ranked, practical, implementation groups |

**NIST CSF 2.0** functions: **Govern, Identify, Protect, Detect, Respond, Recover**; Govern was added in CSF 2.0. **SP 800-53** is the detailed federal control catalog; **SP 800-171** adapts it for nonfederal contractors handling **CUI (Controlled Unclassified Information)**. **ISO 27001** certifies an ISMS.

| You see... | Pick... |
|---|---|
| "voluntary," "core functions," "board" | **NIST CSF** |
| "federal agency," "control catalog" | **NIST SP 800-53** |
| "contractor," "CUI" | **NIST SP 800-171** |
| "international," "certifiable ISMS" | **ISO 27001** |
| "prioritized," "implementation groups" | **CIS Controls** |

---

## 3. DPIA vs RoPA - "The Safety Inspection vs the Inventory"

**RoPA (Record of Processing Activities)** = the **inventory** of personal-data processing: what, why, who receives it, where stored, retention. Maintained continuously (GDPR Art. 30). "RoPA = Rolodex of Processing Activities."

**DPIA (Data Protection Impact Assessment)** = the **safety inspection before risky work**: done *before* high-risk processing (biometrics, health profiling, mass monitoring, new tech) to assess risks and mitigations (GDPR Art. 35). "DPIA = Danger Probe In Advance."

| You see... | Pick... |
|---|---|
| "What data do we process and why?" / "maintain ongoing documentation" | **RoPA** (catalog) |
| "Before launching," "new system," "high-risk processing," "assess risk" | **DPIA** (project check) |

Every organization maintains the inventory; only high-risk work gets the impact assessment.

---

## 4. Agreements - "Umbrella, Job Order, Handshake"

| Agreement | Analogy | Binding? | Key word |
|---|---|---|---|
| **MOU** | Coffee handshake | Normally no | intent, cooperation, no firm commitment |
| **MOA** | Signed responsibilities charter | Yes, per obligations | formal roles and obligations |
| **MSA** | Umbrella contract | Yes | master terms: liability, IP, payment, termination |
| **SOW** | Project work order | Yes | deliverables, timeline, scope, price |
| **BPA** | Purchasing account | Yes | pre-negotiated terms/pricing for repeat purchases |

- **MOU vs MOA:** MOU = "we intend to work together" (no teeth). MOA = formal commitments and responsibilities. "MOU = Mostly Our Understanding"; "MOA = Mutually Obligated Agreement."
- **MSA vs SOW:** MSA is signed once for the relationship; each project gets an SOW under it. "MSA = Master = boss contract"; "SOW = Specific Order of Work."
- **BPA:** Blanket Purchase Agreement for repeat procurement; not in SY0-801's 5.3 agreement list. Don't confuse it with **MOA** (formal obligations).
- **Nearby:** **SLA** = service target with remedies; **SLO** = measurable target in an SLA; **NDA** = confidentiality only.

**Triggers:** non-binding intent → **MOU**; binding obligations → **MOA**; umbrella commercial terms → **MSA**; deliverables/timeline → **SOW**; repeat-purchase pricing → **BPA**.

---

## 5. XDR vs SOAR - "One Platform vs the Conductor"

| Tool / idea | Job | Trigger |
|---|---|---|
| **SIEM** | Collect, correlate, and alert on logs | "log correlation," "single log view" |
| **XDR** | One platform with native telemetry and detection/response across endpoint, network, email, cloud | "single platform across layers" |
| **SOAR** | Playbooks and case management that orchestrate existing tools and automate steps | "playbook across firewall, IdP, ticketing" |
| **Automation** | Execute one rule-based task | "auto-disable account" |
| **Orchestration** | Coordinate multiple tasks/tools end to end | "connect scanner, ticket, firewall" |

**XDR is a platform; SOAR is the conductor.** XDR has native cross-layer telemetry and response; SOAR connects existing tools (SIEM, firewall, EDR, ticketing, IdP), and its playbook may call XDR. XDR does not replace multi-vendor SOAR workflows.

---

## 6. UEBA - "The Behavioral Baseline"

**UEBA (User and Entity Behavior Analytics)** learns "normal" for each user, host, and entity, then alerts on deviations. A SIEM rule fires on "5 failed logins in 10 minutes"; UEBA notices Bob (normally New York, 8 a.m.) logging in from Romania at 3 a.m. and opening an unfamiliar finance share. No static rule fired.

Modern SIEMs often embed UEBA; V8 **AI-augmented baselines** (4.6) apply the idea broadly. Tune baselines: an anomaly is a clue, not a verdict. **Trigger:** "unusual behavior," "baseline deviation," "never accessed before" → **UEBA**.

---

## 7. SCAP - "The Scanner's Common Language"

**SCAP (Security Content Automation Protocol)** is NIST's standard for expressing and automating vulnerability, configuration, and compliance checks. It is not a scanner; it is the common language scanners and benchmarks use. Components: **CVE**, **CCE** (configuration), **CPE** (platform), **CVSS**, checklists (**XCCDF/OVAL**).

| World | Standard | Purpose |
|---|---|---|
| Vulnerability/configuration scanning | **SCAP** | automated checks, CIS/STIG benchmark compliance |
| Threat intelligence sharing | **STIX/TAXII** | STIX = structured threat info (JSON); TAXII = transport protocol |

**Exam triggers:** "automate CIS benchmark compliance" → **SCAP**; "share IOCs between organizations/ISACs" → **STIX/TAXII**. IDs and metrics: Section 21.

---

## 8. CWPP and CSPM - "Bodyguard vs Auditor"

**CSPM (Cloud Security Posture Management)** is the **auditor** checking cloud configuration: public buckets, overbroad IAM, open security groups, disabled logging, missing encryption, drift. "Is our cloud configured safely?"

**CWPP (Cloud Workload Protection Platform)** is the **bodyguard** inside workloads: runtime and vulnerability protection for VMs, containers, and serverless. It catches malicious processes, container escapes, abnormal behavior, and image weaknesses. "Is anything malicious running?"

**CWPP is EDR for cloud workloads.** CSPM checks configuration; CWPP protects runtime. V8 also lists CSPM as a 4.3 identification method. **Trigger:** public bucket/overprivileged role/logging off → **CSPM**; container escape/runtime alert/serverless protection → **CWPP**.

---

## 9. ICS/SCADA - "The Factory Floor"

- **ICS:** umbrella term for systems controlling physical processes.
- **SCADA:** supervisory control and telemetry across dispersed sites (pipelines, grids, water). "SCADA = spread-out supervision."
- **DCS:** process control at one site; **PLC/RTU:** field controllers; **HMI:** operator panel; **historian:** process archive.

**Challenge:** prioritize **availability, integrity, safety** (AIC, not CIA first); long-lived/unsupported systems, RTOS/legacy OS, plaintext protocols, patching downtime/physical risk, endpoint agents may be impossible.

**Protect:** segmentation and industrial DMZ/conduits; allowlisting; passive **NIDS**; compensating controls; physical security; vendor-approved patches in maintenance windows; one-way **data diode** for outbound telemetry.

**Triggers:** multi-site telemetry → **SCADA**; single-site process control → **DCS**; unpatchable PLC → **NIDS/segmentation/compensating controls**; unidirectional gateway → **data diode**.

---

## 10. SCIM - "The Account Lifecycle Manager"

**SCIM (System for Cross-domain Identity Management)** is a REST/JSON standard for automated provisioning, updating, group push, and deprovisioning between an IdP (Okta, Microsoft Entra ID) and SaaS apps.

**Problem:** a leaver's directory account is disabled, but accounts in Salesforce, Slack, GitHub, and AWS stay active as **orphaned accounts**. SCIM closes them automatically.

| Protocol | Purpose |
|---|---|
| **SAML** | Authentication: "prove who you are." |
| **SCIM** | Provisioning: "create, update, disable, or delete the account." |

SAML logs you in; SCIM controls whether the account exists. **Trigger:** "orphaned accounts," "automated SaaS onboarding/offboarding," "sync users/groups from IdP" → **SCIM**.

---

## 11. OCSP and the Revocation Family

| Method | Analogy | How it works |
|---|---|---|
| **CRL** | Phone book | CA periodically publishes a signed list of revoked serial numbers; large, can be stale. |
| **OCSP** | Calling 411 | Client asks the CA responder about one certificate in real time; latency, privacy cost. |
| **OCSP stapling** | Server does homework | Server staples a cached signed OCSP response into the TLS handshake; faster, more private. |
| **Certificate pinning** | Hard-coded trust | App accepts only a specific cert/public key/hash for a host; blocks rogue-CA MitM, breaks on cert rotation. Not revocation. |

**Triggers:** "downloads a revoked list" → **CRL**; "real-time check for one cert" → **OCSP**; "server includes revocation proof in TLS handshake" → **OCSP stapling**; "app trusts only this key/cert" → **certificate pinning**.

---

## 12. Pass-the-Ticket/Hash and ATT&CK vs Diamond

| Artifact | Attack | Protocol |
|---|---|---|
| Kerberos TGT or service ticket | **Pass the ticket** | Kerberos |
| NTLM password hash | **Pass the hash** | NTLM |

The tool (e.g., Mimikatz) can extract both; the **artifact** decides. "Kerberos/TGT/service ticket" → **pass the ticket**; "NTLM hash" → **pass the hash**.

| Framework | Purpose | Trigger |
|---|---|---|
| **MITRE ATT&CK** | Knowledge base of adversary tactics, techniques, procedures | "T-numbers," "compare techniques," "matrix" |
| **Diamond Model** | Relates four features: adversary, infrastructure, capability, victim | "relationships," "pivot," "shared infrastructure" |
| **Cyber Kill Chain** | Seven sequential attack stages, reconnaissance → actions on objectives | "which phase/stage?" |

ATT&CK = techniques; Diamond = relationships; Kill Chain = phase.

---

## 13. Adaptive Auth vs Conditional Access vs Zero Trust

| Concept | What it is | Trigger |
|---|---|---|
| **Zero trust** | Architecture philosophy: never trust, always verify; assume breach; least privilege; continuous verification | "strategy," "architecture," "no implicit trust" |
| **Conditional access** | Admin-defined IF/THEN rules using user/group, app, device compliance, location, risk | "policy requires MFA for finance on unmanaged devices" |
| **Adaptive authentication** | Risk-based mechanism that adjusts authentication in real time (step-up MFA, block, allow) from context/behavior | "same user, different risk context, different login experience" |

Philosophy → **zero trust**; admin-written IF/THEN rules → **conditional access**; automatic risk adjustment → **adaptive authentication** (often implemented with conditional-access policies). Azure AD is now **Microsoft Entra ID**.

---

## 14. AI Threats (2.6) - "Poison the Recipe, Hijack the Order"

| Term | Trigger | Distinction / control |
|---|---|---|
| **Poisoning** | False training/RAG data ("malware is benign") | Corrupts learning; validate provenance, restrict writes, retrain/rollback. |
| **Model manipulation** | Tampered weights, backdoored fine-tune, trigger | Broad model/training/input tampering; verify supply chain, test. |
| **Prompt injection** | Hidden text in email/page/tool says "ignore rules" | Runtime instruction hijack; external content is data, least privilege. |
| **Jailbreaking** | Role-play or encoding bypasses safety rules | User-driven guardrail bypass; red-team, output filters. |
| **Evasion** | Packed malware/adversarial image fools detector | Input changed, model unchanged; adversarial testing, layers. |
| **Hallucination** | Confident fake CVE, command, or rule | Plausible, not malicious; verify, require human approval. |
| **Bias** | Model unfairly disadvantages a group | Skewed data/design; representative data, fairness tests. |
| **Explainability** | Why did the model deny the loan? | Tracing reasons is a governance need; docs, explainability tools. |
| **Data loss** | Code/PII/contract pasted into public chatbot | Leak; DLP, approved enterprise AI, no-training terms. |
| **Privacy** | Personal data trained without consent; prompts with PII | DPIA, lawful basis, retention limits, de-identification. |
| **Session hijacking** | Stolen cookie/token replays assistant session | Session compromise, not model flaw; short sessions, MFA, revoke. |
| **Code execution** | Injected agent with shell/plugin runs commands | Excessive agency; sandbox, least privilege, approval gates. |
| **Ethics** | Surveillance, deepfakes, opaque decisions | Governance, transparency, consent, accountability. |

**Triggers:** fabricated answer → **hallucination**; hidden doc instructions → **indirect prompt injection**; safety bypass → **jailbreaking**; altered input fools detector → **evasion**.

---

## 15. AI in Security Operations (4.6)

| Capability | What it does | SOC example | Guardrail |
|---|---|---|---|
| **Chatbot** | Conversational Q&A; no autonomous actions | "Summarize this alert" | Verify; no sensitive prompts; injection/hallucination risk. |
| **Agentic AI** | Plans and executes multi-step actions via tools/APIs | Enrich alert → open ticket → isolate host | Scoped permissions, approval gates/HITL, logs, kill switch. |
| **Predictive analysis** | Forecasts likelihood/trends from historical data | Rank likely true-positive alerts; predict failures | Validate, monitor bias/drift; score is not certainty. |
| **AI-augmented baselines** | Learns dynamic "normal" for users/devices/entities | Flag unusual login without a fixed threshold | Trusted telemetry, tuning, analyst review; slow drift poisons it. |

**Not synonyms:** **Automation** = one IF/THEN task; **Orchestration** = workflow across tools; **SOAR** = playbook/orchestration platform; **XDR** = cross-layer detection/response platform (both may embed AI). **AI** is the learned/probabilistic component.

**Outcomes/risks:** less toil, consistent baselines, faster triage, uptime, proactivity; yet hallucination, prompt injection via logs/tool output, overprivileged agents, faulty logic, cascading failures, leakage. Guardrails: least privilege, human approval/monitoring by risk, dry runs, staged rollout, logging, rollback, kill switch. Automating a broken process fails faster.

---

## 16. Phishing, Lures, and Modern Vectors (2.3, 2.5)

| Term | Channel / target | Trigger |
|---|---|---|
| **Phishing** | Mass email/message | Fake login, invoice, or attachment. |
| **Spear phishing** | Specific person/team, researched | Names your project, manager, or supplier. |
| **Whaling** | Executive/high-value target | CEO/CFO wire; often BEC. |
| **Vishing** | Voice call/voicemail | Caller-ID spoof, "read me the code." |
| **Smishing** | SMS text | Short link, delivery/bank alert. |
| **Quishing** | QR code | Hidden URL; bypasses text URL filters. |
| **Deepfake/impersonation** | Cloned voice/video, fake persona | Verify urgent wire out of band; liveness, payment controls. |

| Trigger | Term | Rule |
|---|---|---|
| Carrier chat with typing/read receipts, rich media, branded sender | **RCS** | SMS upgrade; E2EE not guaranteed; still smishing. |
| "Paste command into Run/Terminal to prove you are human" | **Fake CAPTCHA lure** | Tricks user into malware; never paste; app control. |
| Extension reads pages, injects ads, steals cookies | **Malicious extension** | Vetted/allowlisted extensions only. |
| Stolen cookie/token replayed without MFA prompt | **Session hijacking** | HttpOnly/Secure/SameSite, short life, revoke, token binding. |
| Found USB; emulates keyboard/NIC | **Malicious USB/BadUSB** | Disable ports/autorun, device control, sheep dip. |
| Only signed built-ins (PowerShell, certutil, WMI), no dropper | **Living-off-the-land (LotL)** | Command-line logging, EDR behavior, app control, least privilege. |
| Macro, RTF, PDF, SVG | **Attachment/embedded content** | Disable macros, sandbox/convert, patch viewers. |
| Link/file in Teams, Slack, or IM | **Collaboration/IM vector** | Verify sender, MFA, scanning, limit integrations. |

---

## 17. SSE vs SASE vs CASB vs SWG vs ZTNA

**Formula:** **SASE = SSE + SD-WAN/WAN edge** (routing, optimization, threat prevention). **SSE = ZTNA + SWG + CASB** (+ FWaaS/DLP).

| Need | Pick | Role / boundary |
|---|---|---|
| Inspect/filter outbound web; malicious URLs, web DLP | **SWG** | Cloud secure web gateway/proxy; not SaaS discovery or VPN replacement |
| Discover/control SaaS; shadow IT, cloud DLP | **CASB** | Visibility/policy for cloud apps; not WAN or web-only filter |
| Replace VPN with per-app access to internal apps by identity/posture/context | **ZTNA** | Per-request private access; not web filter or broad LAN access |
| Cloud security stack for web/cloud/private apps, no WAN routing | **SSE** | ZTNA + SWG + CASB + FWaaS/DLP; no SD-WAN |
| One cloud edge converging security with branch WAN | **SASE** | SSE + SD-WAN/WAN optimization; not just SSE or firewall |
| Branch links, app-aware routing, encrypted WAN, central policy | **SD-WAN** | Software-defined WAN connectivity; networking half of SASE |

**Triggers:** "SASE without WAN" → **SSE**; "SSE + SD-WAN" → **SASE**; "replace VPN for private apps" → **ZTNA**; "SaaS visibility/DLP" → **CASB**; "inspect outbound web" → **SWG**.

---

## 18. Change Management (1.2)

Change management makes changes **authorized, tested, reversible, and documented**.

| Term | Meaning / trigger |
|---|---|
| **CAB/approval** | Board approves, defers, or rejects; "who authorizes?" |
| **Impact analysis** | Effects on users, dependencies, security, compliance; "what could break?" |
| **Backout plan** | Steps to restore prior state if change fails; "rollback." |
| **Fail forward** | Fix a failed change with a new corrective change when rollback is impractical. |
| **Maintenance window** | Agreed low-activity period for downtime/restarts/cutover. |
| **SOP/runbook** | Written repeatable execution steps. |
| **Allow list** | Deny by default; permit named items. Hash lists break after patching. |
| **Deny list** | Allow by default; block named items; easier, misses unknown. |

- **People:** named **owner** is accountable; **stakeholders** affected/interested; **test results** = staging evidence; **restricted activities** (firewall, encryption, disabling controls) need higher approval.
- **Technical:** service restart vs application restart vs reboot; downtime/dependencies multiply impact. **Legacy apps** are unsupported, undocumented, customized, dependency-heavy: add testing, compensating controls, longer windows, vendor validation.
- **Documentation/version control:** update diagrams, policies, procedures, config records; version-control code, IaC, scripts, configs, docs for audit trail, approved versions, and reversion.

---

## 19. Identity V8 (4.5, 3.2) - Accounts, Factors, Federation

| Term | Meaning |
|---|---|
| **gMSA** | AD-managed multi-server Windows service account; auto-rotated password; no human knows it; non-interactive. |
| **Ordinary service account** | Regular app account; often shared, hardcoded, manually rotated, overprivileged. Linux/non-AD: vault/workload identity. |
| **Least privilege** | Minimum rights for task/duration; default deny; JIT elevation. |
| **Privilege creep** | Rights accumulate via role changes, stale temporary access, nested groups; fix with reviews/expiry/deprovisioning. |
| **Access review** | Periodic manager/owner recertification; removes excess. Not log monitoring. |
| **Backup code** | Static single-use recovery codes if MFA device is lost; store offline. |
| **OTP** | One-time passcode: HOTP (counter) or TOTP (time); app, hardware, email, SMS; phishable/relayable. |
| **Passkey/passwordless** | FIDO2/WebAuthn origin-bound key pair; phishing-resistant; no shared secret; private key on device (may sync); biometric/PIN only local unlock; passwordless includes weaker email OTP/magic links. |
| **Identity proofing** | Verify identity before issuing credentials (documents/background checks). |

| Term | Distinction |
|---|---|
| **SSO** | One login unlocks many apps; not necessarily cross-org. |
| **Federation** | Cross-org trust: IdP authenticates; SP accepts signed claims. |
| **SAML** | XML signed assertions for browser federated SSO/auth; not API auth. |
| **OAuth** | Delegated API authorization via access tokens/scopes; not authentication; OIDC adds identity. |
| **LDAP** | Directory query/auth (AD); DN/RDN; not web SSO. |
| **Conditional access** | Admin IF/THEN rules on user/group, app, device compliance, location, risk; allow/block/require MFA. |

**Triggers:** multi-server service + auto-rotating password → **gMSA**; recertification → **access review**; lost phone → **backup code**; origin-bound, no secret → **passkey**; partner IdP → **federation**; API token/scopes → **OAuth**; directory query → **LDAP**; one login, many apps → **SSO**.

---

## 20. Data Protection V8 (3.3) - Roles, Labels, Methods

| Role | Meaning / trigger |
|---|---|
| **Owner** | Accountable executive; sets classification, use, protection. |
| **Custodian** | IT/ops; implements storage, backups, encryption, access per owner. |
| **Steward** | Data quality, accuracy, consistency, definitions, metadata. |
| **Operator** | Daily data entry/processing under procedures. |
| **Controller** | Sets purpose/means of personal-data processing; lawful basis. |
| **Processor** | Processes personal data on controller's instructions (cloud, payroll). |
| **Subprocessor** | Processor's third party; controller authorization + flowed-down terms. |

**Labels:** **Confidentiality labels** (Public, Confidential, Secret, Top Secret) rank disclosure harm; **content-based labels** (Proprietary, Private/personal, Sensitive, Restricted, Critical) describe what the data is and its handling. Use the stem's basis.

| Method | What it does / trigger |
|---|---|
| **Masking** | Hide part, keep format/length (`****-1234`); display/test only, not encryption. |
| **Tokenization** | Replace with token; original in secure vault; reversible via vault; may cut PCI scope. |
| **Hashing** | One-way digest; integrity/passwords; no key/recovery; salt; not encryption. |
| **Encryption** | Reversible with key; protects at rest, in transit, in use. |
| **Data transpose** | Reorder characters/fields; values unchanged; weak obfuscation, not crypto. |
| **De-identification** | Remove/alter identifiers so data cannot identify a person. |
| **Obfuscation** | Make data/code hard to understand (encoding, renaming, junk); not encryption. |
| **Filtering** | Allow/block/remove data by rule; DLP/web filter. |

---

## 21. Vulnerability Metrics and Disclosure (2.1, 4.3)

| Term | What it answers |
|---|---|
| **CVE** | ID for one public vulnerability (CVE-2025-12345); no severity. |
| **CWE** | Weakness class/root cause (CWE-79 XSS, CWE-89 SQLi). |
| **CVSS** | Severity 0-10: Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10.0; not probability. |
| **EPSS** | Probability of wild exploitation within 30 days (0-1). |
| **NVD** | NIST database enriching CVEs with CVSS, CWE, products, fixes. |
| **SCAP** | NIST content for automated vuln/config/compliance checks. |

**Prioritize by risk:** CVSS + EPSS + exposure + asset criticality + active exploitation + compensating controls. Critical on an isolated lab host may wait; high on an Internet-facing payment server may not.

| Scanner result | Meaning / impact |
|---|---|
| **False positive** | Reports a flaw that is not present; wastes effort, alert fatigue. |
| **False negative** | Misses real flaw; dangerous. Credentialed scans, fresh feeds, multiple engines, manual review. |

- **Responsible disclosure:** private vendor report, time to fix, then publication; policy sets scope/safe harbor/timeline; usually unpaid.
- **Bug bounty:** scoped program paying for valid findings; coordinated; not a free pentest.
- **Other identification (4.3):** scanning; **IPAM** (IP/DHCP/DNS inventory, unknown/rogue hosts, conflicts, open ports); **CSPM** (cloud config); **source review/SAST** (injection, auth, secrets, unsafe deps); pentest report review.

---

## 22. Resilience and Recovery (3.4)

| Metric | Meaning / trigger |
|---|---|
| **RTO** | Max acceptable offline time before service restored ("How long can we be down?"). |
| **RPO** | Max acceptable data loss in time ("How old can the backup be?"); drives backup/replication frequency. |
| **MTTR** | Average actual repair time after failure; lower is better. |
| **MTBF** | Average operating time between failures; higher is better. |
| **MTD** | Max tolerable downtime before unacceptable harm; RTO + WRT ≤ MTD. |
| **WRT** | Post-restore validate, reintegrate, brief users. |

**Sites:** **hot** = equipped/staffed/current data, near-immediate failover, highest cost; **warm** = facility ready, data/config must be loaded, hours-days, medium cost; **cold** = space/power/cooling only, hardware/data brought in, days-weeks, lowest cost.

**Plans:** **BC** = whole organization keeps critical business functions running; **DR** = IT subset restoring systems/apps/data; **COOP** = essential functions/agency continuity, narrower/immediate, drills; **BIA** = finds critical functions, sets RTO/RPO/MTD.

| Backup | Copies / restore / trade-off |
|---|---|
| **Full** | All data; restore last full; simplest restore, slowest/largest backup. |
| **Differential** | Changes since last full; restore full + latest differential; grows until next full. |
| **Incremental** | Changes since last backup; restore full + all incrementals; fastest backup, slowest restore. |
| **Synthetic full** | Server merges last full + incrementals into new full; no production re-read. |

**Rules:** **3-2-1** = 3 copies, 2 media, 1 off-site; **3-2-1-1-0** adds 1 offline/immutable and 0 unverified errors. **Immutable** backups (WORM, object lock) resist ransomware/deletion. Test restores; snapshots/RAID are not backups. **Triggers:** data loss → **RPO**; downtime → **RTO**; outage ceiling → **MTD**; data not current → **warm**; restores IT → **DR**; keeps business running → **BC**.

---

## 23. Segmentation, Cloud Models, and Failure Modes

| Type / control | How it works / trade-off |
|---|---|
| **Logical segmentation** | VLANs, subnets, ACLs, firewalls, security groups, microsegmentation, SDN policy; flexible, but misconfig/shared hardware can bypass. |
| **Physical segmentation** | Separate switches, cabling, racks, networks; strongest isolation, costlier/harder. |
| **Air-gapped** | No wired/wireless link to other networks/Internet; blocks remote attacks, but USB/supply-chain/insider risk; updates via scanned media. |
| **Data diode** | One-way hardware gateway (e.g., OT telemetry out); blocks inbound path, cannot fix false data from compromised source. |

**Cloud models:** public = shared CSP; private = dedicated; hybrid = mix; **community** = shared by common-mission/policy/compliance organizations (shared cost/control); **multicloud** = several CSPs (resilience, less lock-in, more complexity); **microservices** = small independent API services (API sprawl, service identity, secrets, lateral movement); **serverless/FaaS** = event-triggered functions, provider patches servers, customer secures code/IAM/secrets/event permissions/data (overprivileged functions, event injection); **IaC** = versioned templates/code (Terraform, CloudFormation, YAML/HCL), mistakes repeat at scale (scan, review, protect state, no hardcoded secrets/wildcard roles).

**Placement:** edge firewall at Internet boundary; **screened subnet/DMZ** between outer/inner firewalls; **WAF** before web servers; IDS/IPS behind border or at critical segments; load balancer before server farm; jump host in hardened management zone; HIDS/HIPS on endpoints. Passive IDS loses visibility, not traffic.

**Failure modes:** **fail-open** = failure lets traffic continue (availability kept, security bypassed); **fail-closed** = failure blocks traffic (security kept, outage). Boundary firewalls/IPS usually fail closed; availability/safety-critical paths may fail open with compensating monitoring.

**Triggers:** VLAN/security group → **logical**; separate cabling/air gap → **physical**; unidirectional OT telemetry → **data diode**; several CSPs → **multicloud**; common-policy shared cloud → **community**; event-driven functions → **serverless**; independent APIs → **microservices**; versioned templates → **IaC**.
