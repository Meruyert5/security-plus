# Security+ SY0-801 (V8) - Complete Acronym & Concept Glossary

An independent study glossary for the **CompTIA Security+ SY0-801 (V8)** exam. Not affiliated with or endorsed by CompTIA. It covers all **27 objectives across the 5 domains**:

| Domain | Weight |
|---|---|
| 1.0 General Security Concepts | 16% |
| 2.0 Threats, Vulnerabilities, and Attacks | 24% |
| 3.0 Security Architecture | 19% |
| 4.0 Security Operations | 27% |
| 5.0 Security Program Management and Oversight | 14% |

Organized by category. Decision rules for commonly confused groups appear in boxed sections after each group. Sections 1-47 cover the core body of knowledge that remains examinable; Sections 48-64 add V8-specific terms, expanded objective coverage, and quick decision rules.

---

## 1. Security Operations & Monitoring

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **SIEM** | Security Information and Event Management | Aggregates and correlates logs from all sources. Generates alerts. Passive — analysts investigate. Compliance reporting. |
| **XDR** | Extended Detection and Response | Unified detection + automated response across endpoint, network, cloud, email. One platform. Active. |
| **SOAR** | Security Orchestration, Automation, and Response | Automates IR workflows via playbooks. Orchestrates multiple separate tools (firewall + AD + ticketing). |
| **UEBA** | User and Entity Behavior Analytics | ML baselines of normal behavior per user/entity. Flags deviations. Insider threat detection. |
| **EDR** | Endpoint Detection and Response | Monitors + detects + auto-responds on endpoints only. Agent-based. Isolate, kill process. |
| **HIDS** | Host-based Intrusion Detection System | Monitors + alerts on a single host. Passive. No response capability. Old school. |
| **NIDS** | Network-based Intrusion Detection System | Monitors + alerts on network traffic. Passive. Placed on span/mirror port or network tap. |
| **IDS** | Intrusion Detection System | Umbrella term for HIDS/NIDS. Detect and alert only. No blocking. |
| **IPS** | Intrusion Prevention System | Detect + automatically block attacks inline. Network layer. Signatures + anomaly detection. |
| **FIM** | File Integrity Monitoring | Detects unauthorized changes to critical files by comparing against known-good baseline. |
| **DLP** | Data Loss Prevention | Prevents unauthorized data exfiltration. Network DLP (email/web), Endpoint DLP (USB/print), Cloud DLP (SaaS). |
| **SOC** | Security Operations Center | The team/facility that monitors and responds to security events 24/7. |
| **MSSP** | Managed Security Service Provider | Outsourced 24/7 security monitoring. "Small company can't afford a SOC." |
| **NOC** | Network Operations Center | Monitors network availability and performance. NOT security-focused (that's SOC). |

> **SIEM vs XDR vs SOAR vs UEBA — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Log aggregation, correlation, compliance reporting, retention | **SIEM** |
> | Unified detection + response across multiple layers in ONE platform | **XDR** |
> | Playbook, orchestrate multiple separate tools, automate IR workflow | **SOAR** |
> | Behavioral baseline, "unusual," "abnormal," "deviation from pattern," insider threat | **UEBA** |
>
> - Both SIEM and XDR "correlate." SIEM correlates **logs** passively. XDR correlates **telemetry across layers** and **responds** actively.
> - Both XDR and SOAR automate response. XDR does it **within its own platform**. SOAR **orchestrates separate tools** via playbooks.
> - Both SIEM and UEBA detect threats. SIEM uses **static rules** an analyst wrote. UEBA uses **ML behavioral baselines** per user.

> **IDS vs IPS vs Firewall vs WAF — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Block traffic by port/protocol/IP at network boundary | **Firewall** |
> | Automatically block attacks based on signatures (network layer) | **IPS** |
> | Detect and alert only, no blocking | **IDS** |
> | Block web application attacks (SQLi, XSS, OWASP Top 10) | **WAF** |

> **EDR vs XDR vs HIDS — Decision Rules:**
>
> - HIDS = monitor + alert only (passive, single host)
> - EDR = monitor + detect + respond (active, endpoint only)
> - XDR = EDR extended across endpoint + network + cloud + email (cross-layer)

---

## 2. Cloud Security

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **CASB** | Cloud Access Security Broker | Sits between users and SaaS apps. Shadow IT discovery, cloud DLP, access control. "Cloud bouncer for users." |
| **CSPM** | Cloud Security Posture Management | Monitors cloud infrastructure configs for misconfigurations and compliance drift. "Cloud auditor for configs." |
| **CWPP** | Cloud Workload Protection Platform | Protects running workloads (VMs, containers, serverless). Runtime threat detection. "Cloud bodyguard for workloads." |
| **CNAPP** | Cloud-Native Application Protection Platform | CSPM + CWPP unified in one platform. Pick when question says "single/consolidated/unified." |
| **SWG** | Secure Web Gateway | Filters all web traffic (URLs, malware scanning). "Web proxy on steroids." Not cloud-specific. |
| **SASE** | Secure Access Service Edge | Umbrella: CASB + SWG + ZTNA + SD-WAN in one cloud platform. Multiple capabilities = SASE. |
| **ZTNA** | Zero Trust Network Access | Identity-verified access to specific apps. Replaces VPN. No broad network access. Per-app, per-session. |
| **SDP** | Software-Defined Perimeter | Dynamic 1-to-1 connections. Resources invisible to unauthorized users ("black cloud"). Implements ZTNA. |
| **IaaS** | Infrastructure as a Service | Provider gives you VMs/storage/networking. You manage OS and up. (AWS EC2, Azure VMs) |
| **PaaS** | Platform as a Service | Provider manages through runtime. You manage app + data only. (Heroku, Azure App Service) |
| **SaaS** | Software as a Service | Provider manages everything. You manage data + access only. (Office 365, Salesforce) |
| **FaaS** | Function as a Service | Serverless. Code runs on events, no server management. No OS patching. (AWS Lambda, Azure Functions) |
| **CSP** | Cloud Service Provider | The company providing cloud services (AWS, Azure, GCP). |

> **CASB vs CSPM vs CWPP vs CNAPP — Decision Rules:**
>
> | Question describes... | Answer |
> |---|---|
> | Users accessing unauthorized SaaS, shadow IT, cloud DLP | **CASB** |
> | Misconfigured security groups, public buckets, compliance drift | **CSPM** |
> | Container escape, runtime malware, workload vulnerability at runtime | **CWPP** |
> | "Single/unified/consolidated" combining config + workload protection | **CNAPP** |
>
> - CASB watches **people using cloud apps**. CSPM watches **cloud infrastructure settings**. Different things entirely.
> - Open S3 bucket = config problem = CSPM. Employee uploading PII to Dropbox = user behavior = CASB.
> - CNAPP = CSPM + CWPP. Only pick CNAPP when the question asks for both in one.

> **Shared Responsibility Model:**
>
> - Customer ALWAYS responsible for: **data, access management, identity** (all service models)
> - Provider ALWAYS responsible for: **physical security, hypervisor**
> - IaaS: customer manages OS and up. PaaS: customer manages app + data. SaaS: customer manages data + access only.

> **SASE vs CASB vs SWG vs ZTNA:**
>
> - CASB = cloud app access control. SWG = web traffic filtering. ZTNA = per-app zero trust access.
> - SASE = all three combined + SD-WAN. If the question lists multiple capabilities in one cloud platform → SASE.

---

## 3. Vulnerability Management & Threat Intelligence

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **CVE** | Common Vulnerabilities and Exposures | Unique identifier for a vulnerability (CVE-2024-12345). The "license plate." Maintained by MITRE. |
| **CVSS** | Common Vulnerability Scoring System | Severity rating 0-10. The "danger rating." Prioritizes patching. |
| **NVD** | National Vulnerability Database | NIST-maintained searchable database of CVEs with CVSS scores. The "DMV database." |
| **SCAP** | Security Content Automation Protocol | Umbrella framework for automated vuln scanning and compliance checking. Multi-vendor interoperability. |
| **CPE** | Common Platform Enumeration | Standardized IDs for platforms/products. Part of SCAP. "Which platforms are affected." |
| **CCE** | Common Configuration Enumeration | Standardized IDs for configuration settings. Part of SCAP. |
| **OVAL** | Open Vulnerability and Assessment Language | Machine-readable vuln test definitions. Part of SCAP. "Automated assessment." |
| **XCCDF** | Extensible Configuration Checklist Description Format | Security benchmark checklists (CIS benchmarks use this). Part of SCAP. |
| **STIX** | Structured Threat Information Expression | Language/format for describing threat intelligence (IOCs, campaigns, threat actors). The "package." |
| **TAXII** | Trusted Automated Exchange of Intelligence Information | Transport mechanism for STIX data. Publish/subscribe model. The "delivery truck." |
| **IoC** | Indicator of Compromise | Evidence breach HAS occurred (IPs, hashes, domains). Reactive/forensic. |
| **IoA** | Indicator of Attack | Evidence attack is in progress. Focuses on behavior/TTPs. Proactive. |
| **TTP** | Tactics, Techniques, and Procedures | Behavioral patterns of threat actors. Hardest to change (top of Pyramid of Pain). |

> **SCAP vs STIX/TAXII — Two Separate Worlds:**
>
> | World | Purpose | Standards |
> |---|---|---|
> | Vulnerability Management | Scanning, scoring, compliance | SCAP (CVE, CVSS, CPE, CCE, OVAL, XCCDF), NVD |
> | Threat Intelligence Sharing | Describing and exchanging threat data | STIX (format), TAXII (transport) |
>
> - "Automated vulnerability scanning / compliance checking" → **SCAP** (always)
> - "Sharing threat intel between organizations" → **STIX/TAXII** (always)
> - They never overlap. STIX never scans. SCAP never shares threat intel.

> **IoC vs IoA:**
>
> - IoC = evidence breach happened (past tense, forensic). File hashes, malicious IPs.
> - IoA = evidence attack is in progress (present tense, behavioral). Unusual process activity, lateral movement.

---

## 4. Threat Frameworks

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **ATT&CK** | Adversarial Tactics, Techniques, and Common Knowledge | MITRE's catalog of adversary TTPs with T-numbers. "What did attacker DO." Non-linear matrix. |
| **Kill Chain** | Cyber Kill Chain | Lockheed Martin's 7 sequential phases: Recon → Weaponize → Deliver → Exploit → Install → C2 → Actions. "At which STAGE." |
| **Diamond Model** | Diamond Model of Intrusion Analysis | 4 vertices: adversary, capability, infrastructure, victim. Attribution and relationships. "Pivot between elements." |
| **NIST CSF** | NIST Cybersecurity Framework | Identify, Protect, Detect, Respond, Recover. Organizational governance functions. "How should ORG handle it." |
| **NIST 800-53** | NIST Special Publication 800-53 | Comprehensive catalog of security controls for federal systems. The control library. |
| **NIST 800-207** | NIST Special Publication 800-207 | Zero trust architecture guidelines. "Never trust, always verify." |
| **ISO 27001** | ISO/IEC 27001 | International standard for Information Security Management Systems (ISMS). Certification-based. |
| **CIS** | Center for Internet Security | Publishes CIS Controls (prioritized security actions) and CIS Benchmarks (hardening guides). |

> **Framework Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | T-numbers, matrix of techniques, specific TTPs, threat hunting | **MITRE ATT&CK** |
> | Sequential phases, linear progression, delivery/exploitation/C2 | **Cyber Kill Chain** |
> | 4 elements, relationships, attribution, "pivot between known/unknown" | **Diamond Model** |
> | Organizational functions: Identify/Protect/Detect/Respond/Recover | **NIST CSF** |
> | Federal security controls catalog, compliance baselines | **NIST 800-53** |
> | Zero trust architecture principles | **NIST 800-207** |
> | International ISMS certification | **ISO 27001** |
> | Prioritized security actions, hardening benchmarks | **CIS** |

---

## 5. Identity & Access Management

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **AAA** | Authentication, Authorization, and Accounting | Three-part framework: verify identity, grant permissions, log activity. |
| **SSO** | Single Sign-On | One login grants access to multiple applications. |
| **MFA** | Multi-Factor Authentication | Requires 2+ factors: something you know, have, are, somewhere you are. |
| **SAML** | Security Assertion Markup Language | XML-based enterprise SSO. IdP → SP. Browser-based. "Signed XML." |
| **OAuth** | Open Authorization (2.0) | Authorization framework (NOT authentication). Grants limited access tokens. "Let app access my stuff." |
| **OIDC** | OpenID Connect | Authentication layer ON TOP of OAuth 2.0. ID tokens. "Log in with Google." |
| **SCIM** | System for Cross-domain Identity Management | Automated user provisioning/deprovisioning across SaaS. "Disable in AD → removed everywhere." Solves orphaned accounts. |
| **RADIUS** | Remote Authentication Dial-In User Service | Network access auth (Wi-Fi, VPN). UDP. Not web SSO. |
| **TACACS+** | Terminal Access Controller Access-Control System Plus | Like RADIUS but TCP, encrypts full payload, separates AAA functions. Cisco-heavy. |
| **LDAP** | Lightweight Directory Access Protocol | Queries directory services (Active Directory). Port 389 (636 for LDAPS). |
| **Kerberos** | Kerberos | Ticket-based auth for on-prem/AD. Port 88. Uses KDC (Key Distribution Center), TGT (Ticket Granting Ticket). |
| **PAM** | Privileged Access Management | Controls/audits elevated admin access. Credential vaulting, session recording, JIT. |
| **JIT** | Just-in-Time Access | No standing privileges. Time-limited elevated access with approval. Auto-revoked. |
| **FIDO2** | Fast Identity Online 2 | Passwordless auth standard using public key crypto. Hardware keys or platform authenticators. Phishing-resistant. |
| **RBAC** | Role-Based Access Control | Access by role (Admin, Editor, Viewer). AD groups. |
| **ABAC** | Attribute-Based Access Control | Access by attributes (time, location, department, clearance). Most flexible. Policy rules with conditions. |
| **MAC** | Mandatory Access Control | System/policy enforced, users can't override. SELinux, AppArmor. "Even root can't bypass." |
| **DAC** | Discretionary Access Control | Owner controls access. chmod, ACLs. Standard file permissions. |
| **ACL** | Access Control List | List of permissions attached to a resource defining who can do what. |
| **NAC** | Network Access Control | Posture check at the network door. Remediation VLAN if fail. Health check before granting access. |
| **PDP** | Policy Decision Point | Zero trust brain. Evaluates access requests, makes allow/deny decision. |
| **PEP** | Policy Enforcement Point | Zero trust bouncer. Executes PDP's decision. Allows/blocks traffic. |

> **SAML vs OAuth vs OIDC vs SCIM — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Enterprise SSO, web-based, IdP → SP, XML assertions | **SAML** |
> | Third-party app access, "delegate permissions," API access tokens | **OAuth** |
> | "Log in with Google," prove identity via third party | **OIDC** |
> | Automated provisioning/deprovisioning, orphaned accounts, lifecycle | **SCIM** |
>
> - **OAuth ≠ authentication.** If question asks "prove identity" → OIDC, not OAuth.
> - **SAML stops login. SCIM removes the account.** SAML = authentication. SCIM = lifecycle management.

> **Access Control Models — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | System enforced, users can't override, labels/classifications, SELinux | **MAC** |
> | Owner controls access, chmod, file permissions | **DAC** |
> | Access by job role, AD groups, Admin/Editor/Viewer | **RBAC** |
> | Access by attributes/conditions (time, location, department) | **ABAC** |
>
> - MAC is the strictest (military/government). ABAC is the most flexible (policy engines with conditions).

> **NAC vs Zero Trust:**
>
> - NAC = posture check **to get on the network** (gate at the door)
> - Zero trust = verification **for every resource request regardless of network location** (already on LAN? still verified)

> **RADIUS vs TACACS+:**
>
> | | RADIUS | TACACS+ |
> |---|---|---|
> | Protocol | UDP | TCP |
> | Encryption | Password only | Entire payload |
> | AAA | Combined | Separated (more granular) |
> | Common use | Network access (Wi-Fi, VPN) | Device admin (routers, switches) |

---

## 6. Cryptography & PKI

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **AES** | Advanced Encryption Standard | Symmetric encryption. Current standard. 128/192/256-bit keys. Fast, bulk data. |
| **3DES** | Triple Data Encryption Standard | Symmetric. Legacy, being phased out. Three passes of DES. |
| **RSA** | Rivest-Shamir-Adleman | Asymmetric. Key exchange, digital signatures, encryption of small data. Most widely used. |
| **ECC** | Elliptic Curve Cryptography | Asymmetric. Smaller keys, same security as RSA. Mobile/IoT friendly. |
| **DH** | Diffie-Hellman | Key exchange algorithm. Establishes shared secret over untrusted network. |
| **ECDHE** | Elliptic Curve Diffie-Hellman Ephemeral | Key exchange with PFS. Ephemeral keys per session. Modern TLS default. |
| **DSA** | Digital Signature Algorithm | Asymmetric. Digital signatures only (not encryption). |
| **SHA** | Secure Hash Algorithm | Hashing (SHA-256, SHA-3). One-way, integrity verification. Not encryption. |
| **MD5** | Message Digest 5 | Hashing. **Weak/deprecated.** Collisions found. Legacy use only. |
| **HMAC** | Hash-based Message Authentication Code | Hash + secret key. Provides integrity AND authenticity. |
| **PFS** | Perfect Forward Secrecy | Compromising long-term keys doesn't compromise past sessions. Ephemeral key exchange (DHE/ECDHE). |
| **PKI** | Public Key Infrastructure | Framework for managing digital certificates and public keys. |
| **CA** | Certificate Authority | Issues and signs digital certificates. Root CA > Intermediate CA > End Entity. |
| **CRL** | Certificate Revocation List | CA publishes full list of revoked certs periodically. Old way, can be stale. |
| **OCSP** | Online Certificate Status Protocol | Real-time "is this cert revoked?" query. Modern, lighter than CRL. |
| **CSR** | Certificate Signing Request | What you submit to a CA to get a cert issued. Contains your public key. |
| **CT** | Certificate Transparency | Public logs of issued certs. Detect mis-issuance. Audit trail. |
| **CAA** | CA Authorization | DNS record specifying which CAs may issue certs for your domain. |
| **HSTS** | HTTP Strict Transport Security | Forces browsers to use HTTPS only. Prevents SSL stripping. |
| **HSM** | Hardware Security Module | Dedicated tamper-resistant appliance for crypto key management. Standalone. |
| **TPM** | Trusted Platform Module | Embedded motherboard chip. Secure boot, key storage, platform attestation. |
| **EAP-TLS** | Extensible Authentication Protocol - TLS | Client cert + server cert for Wi-Fi. Most secure wireless auth. |
| **PEAP** | Protected EAP | Server cert only, client uses username/password in TLS tunnel. No client certs needed. |
| **WPA3** | Wi-Fi Protected Access 3 | Latest wireless security. SAE (Simultaneous Authentication of Equals) replaces PSK handshake. |
| **SAE** | Simultaneous Authentication of Equals | WPA3's key exchange. Resistant to offline dictionary attacks. |
| **E2EE** | End-to-End Encryption | Data encrypted from sender to recipient. No intermediary can read it. |

> **Symmetric vs Asymmetric vs Hashing — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Bulk data encryption, speed, shared key, "encrypt database" | **Symmetric** (AES) |
> | Key exchange, digital signatures, non-repudiation, public/private pair | **Asymmetric** (RSA, ECC, DH) |
> | Integrity verification, password storage, "detect tampering," one-way | **Hashing** (SHA-256) |
>
> - Digital signatures = asymmetric (private key signs, public key verifies). Non-repudiation = always asymmetric.
> - "Two parties who never communicated need a shared secret" = Diffie-Hellman (asymmetric key exchange).

> **HSM vs TPM:**
>
> - TPM = embedded chip on motherboard. Built into the device.
> - HSM = standalone dedicated appliance. Enterprise key management for CAs.

> **CRL vs OCSP:**
>
> - CRL = periodic full list download. Can be stale.
> - OCSP = real-time single-cert query. Modern.
> - OCSP stapling = server pre-fetches its own OCSP response, includes in TLS handshake. Best performance.

> **EAP-TLS vs PEAP:**
>
> - EAP-TLS = client AND server certs. Most secure. "Each device gets a certificate."
> - PEAP = server cert only, client uses password. Easier to deploy, less secure.

---

## 7. Application Security & DevSecOps

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **SAST** | Static Application Security Testing | Scans source code for vulns. Build-time. No running app. White box. |
| **DAST** | Dynamic Application Security Testing | Tests a running app from outside. Runtime. Black box. Simulates attacker. |
| **IAST** | Interactive Application Security Testing | Agent inside running app. Combines SAST + DAST. Runtime. Lowest false positives. |
| **SCA** | Software Composition Analysis | Scans third-party dependencies for known CVEs. Build-time. Checks libraries, not your code. |
| **SBOM** | Software Bill of Materials | Inventory of all components/versions in software. The list, not the scanner. SCA reads the SBOM. |
| **RASP** | Runtime Application Self-Protection | Security built into the application itself. Detects and blocks attacks from inside at runtime. |
| **WAF** | Web Application Firewall | Protects web apps from HTTP attacks (SQLi, XSS). Application layer. |
| **SLSA** | Supply-chain Levels for Software Artifacts | Framework for software supply chain integrity ("Salsa"). Build provenance and verification. |
| **IaC** | Infrastructure as Code | Managing infrastructure via config files (Terraform, CloudFormation). Version-controlled, reproducible. |
| **CI/CD** | Continuous Integration / Continuous Delivery | Automated build, test, deploy pipeline. |
| **API** | Application Programming Interface | Programmatic interface between software components. REST, GraphQL. |
| **SDK** | Software Development Kit | Tools and libraries for building applications on a platform. |

> **SAST vs DAST vs IAST vs SCA — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Scan source code, no running app, build-time, white box | **SAST** |
> | Test running app from outside, black box, simulate attacker | **DAST** |
> | Agent inside running app, combines static + dynamic | **IAST** |
> | Third-party libraries, dependencies, known CVEs in components | **SCA** |
>
> - SAST/SCA = build-time (shift-left). DAST/IAST = runtime.
> - SAST scans YOUR code. SCA scans code YOU IMPORTED.

---

## 8. Web Vulnerabilities

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **XSS** | Cross-Site Scripting | Attacker's script runs in victims' browsers. Three types: stored, reflected, DOM-based. |
| **CSRF** | Cross-Site Request Forgery | Tricks logged-in browser into making unintended request. No script injection. Exploits auto cookie sending. |
| **SQLi** | SQL Injection | Malicious SQL in input fields to manipulate database. `' OR 1=1--` |
| **SSRF** | Server-Side Request Forgery | Tricks server into making requests to internal systems. Cloud metadata attack (169.254.169.254). |
| **LFI** | Local File Inclusion | Path manipulation to execute a local file on the server. |
| **RFI** | Remote File Inclusion | Like LFI but includes file from attacker's external URL. |
| **IDOR** | Insecure Direct Object Reference | Changing an object ID in URL to access another user's data. Authorization flaw. |
| **TOCTOU** | Time of Check to Time of Use | Race condition between validation and use. Application vulnerability. |
| **XXE** | XML External Entity | Exploits XML parser to read local files or make server-side requests via malicious XML input. |

> **XSS Types — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Script saved in database, affects ALL visitors, persistent | **Stored XSS** |
> | Victim clicks link, server reflects input back in response, in server logs | **Reflected XSS** |
> | Client-side JS, innerHTML/eval, URL fragment (#), server never sees payload | **DOM-based XSS** |
>
> - "Does the server process and return the payload?" YES = reflected. NO = DOM-based.
> - Fix stored/reflected = server-side. Fix DOM-based = client-side JavaScript.

> **XSS vs CSRF:**
>
> - XSS = attacker's script runs in browser. Script tag visible.
> - CSRF = no script injection. Tricks browser into making an unintended request. Fix: anti-CSRF tokens.

---

## 9. Attack Types & Techniques

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **APT** | Advanced Persistent Threat | Nation-state or well-funded group. Long-term, stealthy, targeted. |
| **BEC** | Business Email Compromise | Executive impersonation → financial fraud. The attack type, not the technique. |
| **DDoS** | Distributed Denial of Service | Overwhelm target with traffic from many sources. Availability attack. |
| **DoS** | Denial of Service | Overwhelm target from single source. |
| **MitM** | Man-in-the-Middle | Intercepts communication. SY0-801 calls this **"on-path attack."** |
| **MitB** | Man-in-the-Browser | Malware in browser intercepts/modifies web transactions. Banking trojans. |
| **RAT** | Remote Access Trojan | Malware providing attacker remote control of victim's system. |
| **C2/C&C** | Command and Control | Attacker's infrastructure for controlling compromised systems. |
| **PtH** | Pass the Hash | Authenticate using stolen NTLM hash without cracking the password. |
| **PtT** | Pass the Ticket | Authenticate using stolen Kerberos ticket. |

> **Password Attack Types:**
>
> | Attack | How It Works |
> |---|---|
> | **Brute force** | Try every possible combination. Slowest, guaranteed. |
> | **Dictionary** | Try common words/passwords from a list. |
> | **Password spraying** | Few common passwords against MANY accounts. Stays under lockout. |
> | **Credential stuffing** | Stolen creds from one breach tried on other services. Exploits reuse. |
> | **Rainbow table** | Pre-computed hash lookup table. Defeated by salting. |
> | **Kerberoasting** | Extract Kerberos service tickets from AD, crack offline. |

> **SY0-801 Terminology Updates:**
>
> - MitM → **"on-path attack"** (official exam term)
> - DMZ → **"screened subnet"** (official exam term)

---

## 10. Governance, Risk & Compliance

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **GRC** | Governance, Risk, and Compliance | Umbrella term for the discipline of managing risk, policies, and regulatory compliance. |
| **BIA** | Business Impact Analysis | Identifies critical business functions and impact of disruption. Prerequisite for BCP/DRP. |
| **BCP** | Business Continuity Plan | Keep business running during/after disaster. Broad — includes people, processes, facilities. |
| **DRP** | Disaster Recovery Plan | Restore IT systems after disaster. Narrow — subset of BCP, technical recovery. |
| **ALE** | Annual Loss Expectancy | SLE × ARO. Expected yearly financial loss from a threat. |
| **SLE** | Single Loss Expectancy | Asset Value × Exposure Factor. Cost of one incident. |
| **ARO** | Annual Rate of Occurrence | How often a threat is expected to occur per year. |
| **EF** | Exposure Factor | Percentage of asset value lost in one incident (0-100%). |
| **AV** | Asset Value | Dollar value of the asset. Starting point for quantitative risk. |
| **RPO** | Recovery Point Objective | Max acceptable data loss (time). "How old can the backup be?" Drives backup frequency. |
| **RTO** | Recovery Time Objective | Max acceptable downtime. "How fast must we recover?" Drives recovery infrastructure. |
| **MTTR** | Mean Time to Repair/Recover | Average time to restore operations after failure. |
| **MTTD** | Mean Time to Detect | Average time to discover an incident. SOC effectiveness metric. |
| **MTBF** | Mean Time Between Failures | Average time between repairable failures. Reliability metric. |
| **MTTF** | Mean Time to Failure | Expected lifespan of non-repairable component. |

> **Quantitative Risk Formulas (Memorize):**
>
> - SLE = AV × EF
> - ALE = SLE × ARO
> - Risk = Likelihood × Impact

> **Quantitative vs Qualitative:**
>
> - Quantitative = dollar amounts and numbers (ALE, SLE, ARO). "Calculate," "cost-benefit."
> - Qualitative = subjective ratings (high/medium/low), risk matrices, expert judgment. "Prioritize," "rank."

> **RPO vs RTO vs MTTR vs MTBF vs MTTF:**
>
> | Metric | Measures |
> |---|---|
> | RPO | Max acceptable DATA LOSS (drives backup frequency) |
> | RTO | Max acceptable DOWNTIME (drives recovery speed) |
> | MTTR | Average REPAIR time (maintainability) |
> | MTTD | Average DETECTION time (SOC speed) |
> | MTBF | Time between failures — REPAIRABLE devices |
> | MTTF | Time to failure — NON-REPAIRABLE devices |

> **BCP vs DRP:**
>
> - BCP = keep business running (broad, includes people/process/facilities)
> - DRP = restore IT systems (narrow, technical, subset of BCP)

---

## 11. Regulations & Compliance Frameworks

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **GDPR** | General Data Protection Regulation | EU data privacy law. Right to erasure, data portability, breach notification within 72 hours. |
| **HIPAA** | Health Insurance Portability and Accountability Act | US healthcare data protection. PHI (Protected Health Information). |
| **PCI DSS** | Payment Card Industry Data Security Standard | Credit card data protection. 12 requirements. Quarterly scans, annual audits. |
| **SOX** | Sarbanes-Oxley Act | US financial reporting integrity. Internal controls over financial data. |
| **FERPA** | Family Educational Rights and Privacy Act | US student education records privacy. |
| **COPPA** | Children's Online Privacy Protection Act | US children under 13 online data collection. |
| **FISMA** | Federal Information Security Management Act | US federal agency cybersecurity requirements. Uses NIST frameworks. |
| **SOC 1** | Service Organization Control Type 1 | Financial controls audit (SOX context). |
| **SOC 2** | Service Organization Control Type 2 | Security/trust controls audit (vendor risk). |
| **Type I** | Point-in-time | Control design assessment at a single point. "Exists today." |
| **Type II** | Over a period | Control effectiveness over 6-12 months. "Worked consistently." More valuable. |

> **SOC Reports:**
>
> - SOC 1 = financial controls. SOC 2 = security controls.
> - Type I = snapshot. Type II = over time. "Worked consistently" > "exists today."

> **PCI DSS Roles:**
>
> | Role | What They Do |
> |---|---|
> | **ASV** (Approved Scanning Vendor) | Quarterly external vulnerability scans |
> | **QSA** (Qualified Security Assessor) | On-site compliance audits |
> | **ISA** (Internal Security Assessor) | Employee trained for internal assessments |

---

## 12. Agreements & Policies

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **NDA** | Non-Disclosure Agreement | Prevents sharing confidential info. Sign FIRST before sharing anything proprietary. |
| **MSA** | Master Service Agreement | Foundational legal contract with vendor. Baseline terms for all future work. |
| **SOW** | Statement of Work | Specific project deliverables, timelines, milestones. References MSA. |
| **MOU** | Memorandum of Understanding | Informal agreement of mutual intent. Less binding than a contract. |
| **BPA** | Business Partners Agreement | Defines relationship/responsibilities between business partners. Joint ventures. |
| **SLA** | Service Level Agreement | Defines performance metrics (uptime, response time) a provider must meet. |
| **BAA** | Business Associate Agreement | HIPAA-required when vendor handles PHI. |
| **DPA** | Data Processing Agreement | GDPR-required when processor handles personal data. |
| **ISA** | Interconnection Security Agreement | Documents security requirements when connecting two organizations' networks. |
| **AUP** | Acceptable Use Policy | What users can/cannot do on org systems. Signed during onboarding. |
| **RoPA** | Records of Processing Activities | GDPR Art 30. Master register of ALL data processing org-wide. |
| **PIA/DPIA** | Privacy/Data Protection Impact Assessment | Evaluates privacy risks of ONE specific project or change. |

> **Agreement Order (typical vendor engagement):**
>
> 1. **NDA** — before sharing anything
> 2. **MSA** — baseline legal terms
> 3. **SOW** — specific project work
> 4. **SLA** — performance expectations

> **RoPA vs PIA/DPIA:**
>
> - RoPA = map of EVERYTHING (all processing activities org-wide)
> - PIA = assessment of ONE THING (single project's privacy impact)

---

## 13. Data Protection & Privacy

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **PII** | Personally Identifiable Information | Data that identifies an individual (name, SSN, email, biometrics). |
| **PHI** | Protected Health Information | Health-related PII (medical records, diagnoses, treatment). HIPAA-regulated. |
| **DLP** | Data Loss Prevention | Prevents unauthorized data exfiltration. Network, endpoint, or cloud variants. |
| **DRM** | Digital Rights Management | Controls how digital content can be used/distributed. Copy protection. |
| **CDE** | Cardholder Data Environment | Systems that store/process/transmit credit card data. PCI DSS scope boundary. |

> **Data Governance Roles:**
>
> | Role | Who | What They Do |
> |---|---|---|
> | **Data owner** | Business executive | Decides classification, access policies, retention. Makes the rules. |
> | **Data custodian** | IT staff | Implements owner's decisions. Backups, encryption, access provisioning. |
> | **Data steward** | Data management | Ensures data quality, consistency, metadata. "Data librarian." |
> | **Data controller** | Organization (GDPR) | Decides why/how data is processed. |
> | **Data processor** | Organization (GDPR) | Processes data on behalf of controller. |
>
> - Owner/custodian/steward = individual roles. Controller/processor = organizational/GDPR roles.
> - **Data owner is a BUSINESS role, not IT.** Exam will try to trick you.

> **De-identification Methods:**
>
> | Method | Reversible? | Context |
> |---|---|---|
> | **Tokenization** | Yes (vault) | PCI/payments, internal use |
> | **Pseudonymization** | Yes (mapping table) | GDPR/healthcare/research, external sharing |
> | **Anonymization** | No (permanent) | Irreversible, cannot re-link |
> | **Data masking** | No (for that copy) | Non-production environments, fictional values |
>
> - "Pseudo = sharing out, Token = keeping in." Hospital + research + re-link = pseudonymization.

---

## 14. Network & Infrastructure

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **VPN** | Virtual Private Network | Encrypted tunnel over untrusted network. Broad network access (vs ZTNA = per-app). |
| **VLAN** | Virtual Local Area Network | Logical network segmentation at Layer 2. |
| **SDN** | Software-Defined Networking | Separates control plane from data plane. Centralized programmable management. |
| **NFV** | Network Function Virtualization | Virtual firewalls/load balancers on commodity hardware. Replaces dedicated appliances. |
| **DMZ** | Demilitarized Zone | SY0-801 calls this **"screened subnet."** Network segment for public-facing services. |
| **ICS** | Industrial Control Systems | Umbrella for SCADA/DCS/PLCs. Availability > confidentiality. |
| **SCADA** | Supervisory Control and Data Acquisition | Monitors/controls industrial processes (power, water, manufacturing). Often air-gapped. |
| **DCS** | Distributed Control System | Controls industrial processes locally. Less geographically distributed than SCADA. |
| **PLC** | Programmable Logic Controller | Hardware device controlling physical processes (valves, motors). Component of ICS/SCADA. |
| **RTOS** | Real-Time Operating System | OS with guaranteed time constraints. Medical devices, avionics, manufacturing. |
| **IoT** | Internet of Things | Connected devices (cameras, sensors, appliances). Large attack surface, often unpatched. |
| **VPC** | Virtual Private Cloud | Isolated virtual network within a public cloud provider. |

---

## 15. Deception & Physical Security

| Term | What It Is |
|------|-----------|
| **Honeypot** | Single fake system, isolated from production. Attracts attackers. |
| **Honeynet** | Network of honeypots, still isolated/separate from production. |
| **Honeyfile** | Fake file (e.g., "passwords.txt") placed to detect unauthorized access. |
| **Honeytoken** | Fake credential or data element. Alerts when used. |
| **Deception technology** | Fake assets (servers, creds, files) deployed THROUGHOUT real production. Modern, automated, embedded. |

> **Deception Decision Rule:**
>
> - Isolated fake system(s) separate from production → **Honeypot/Honeynet**
> - Fake creds/files/tokens scattered throughout REAL production infrastructure → **Deception technology**
> - "Fake credentials in production network" = deception tech. Every time.

---

## 16. Incident Response & Forensics

| Acronym | Full Name | What It Does |
|---------|-----------|-------------|
| **CIRT/CSIRT** | Computer (Security) Incident Response Team | Team responsible for detecting, analyzing, responding to security incidents. |
| **IR** | Incident Response | The process of handling security incidents. |

> **IR Steps (order is sacred on the exam):**
>
> 1. **Preparation** — policies, tools, training, playbooks
> 2. **Detection/Identification** — alert fires, triage
> 3. **Containment** — stop the bleeding, isolate (DO NOT power off — preserve RAM)
> 4. **Eradication** — remove the threat (malware, compromised accounts)
> 5. **Recovery** — restore systems, verify clean
> 6. **Lessons Learned** — post-incident review, update procedures
>
> - Containment BEFORE eradication. Always.
> - "Pulling the plug" is almost always wrong. Isolate from network, preserve evidence.

> **Forensic Principles:**
>
> - **Order of volatility** — collect most volatile first: CPU registers → RAM → disk → logs → backups
> - **Chain of custody** — document every person, date, time, purpose. Any break = inadmissible.
> - **Legal hold** — suspends normal data retention/destruction. Overrides retention policies immediately.

---

## 17. Exam Terminology Quick Hits

| Exam Says | Means |
|-----------|-------|
| "On-path attack" | Man-in-the-middle |
| "Screened subnet" | DMZ |
| "Posture assessment" | Device health check (NAC context) or cloud config check (CSPM context) |
| "Shift left" | Integrate security earlier in SDLC |
| "Implicit trust zone" | Area where access granted by network location alone (zero trust eliminates these) |
| "Non-repudiation" | Digital signatures (asymmetric crypto) |
| "Key stretching" | bcrypt, PBKDF2 — makes password cracking computationally expensive |
| "Key escrow" | Third party holds copy of encryption keys |
| "Salting" | Random data added before hashing — defeats rainbow tables |
| "Credential vaulting" | PAM stores admin passwords, humans never know them |
| "Mantrap" | Access control vestibule — two-door interlocking entry |
| "Piggybacking" | Authorized person knowingly lets unauthorized person follow through |
| "Tailgating" | Unauthorized person follows without authorized person's knowledge |
| "Fail-open" | Device allows traffic when it fails (availability prioritized) |
| "Fail-closed" | Device blocks traffic when it fails (security prioritized) |
| "Jump box" | Jump server — hardened admin access point into a secure segment |
| "Policy Engine" | Zero trust brain — makes allow/deny decisions (also called PDP) |
| "Policy Administrator" | Zero trust intermediary — executes PE's decision, instructs PEP |
| "Adaptive identity" | Dynamic trust evaluation per-session based on real-time signals |
| "Threat scope reduction" | Zero trust principle — limit what any one identity can reach |
| "Open public ledger" | Blockchain — distributed tamper-evident record, publicly verifiable |
| "Steganography" | Hides data inside normal-looking files (image, audio, video) |
| "Secure enclave" | Hardware-isolated CPU region protecting sensitive data even from OS |
| "SAN certificate" | Subject Alternative Name — one cert covering multiple different domains |
| "Wildcard certificate" | `*.domain.com` — covers all subdomains of one domain |
| "Root of trust" | Foundational trusted CA at the top of certificate chain |
| "Journaling" | Write-ahead logging for database point-in-time recovery |
| "Managed PDU" | Smart power strip with remote monitoring and outlet control |
| "Platform diversity" | Using different vendors/OSes to reduce single-point vulnerability |

---

## 18. Security Control Categories and Types

### Control Categories

| Category | What It Covers | Examples |
|----------|---------------|---------|
| **Technical** | Technology-enforced controls. Hardware and software mechanisms. | Firewalls, encryption, IDS/IPS, MFA, access control lists |
| **Managerial / Administrative** | Policies, procedures, governance. People and paper controls. | Security policies, risk assessments, background checks, training programs |
| **Operational** | Day-to-day procedures carried out by people. Process-based controls. | Incident response procedures, change management, awareness training, guard patrols |
| **Physical** | Controls protecting physical access to facilities and hardware. | Locks, fencing, bollards, badge readers, security cameras, mantraps |

### Control Types

| Type | What It Does | When It Acts | Examples |
|------|-------------|-------------|---------|
| **Preventive** | Stops an incident before it occurs. | Before the event. | Firewalls, encryption, access badges, policies, fencing |
| **Detective** | Identifies that an incident has occurred or is occurring. | During or after the event. | IDS, SIEM, video surveillance, audit logs, motion sensors |
| **Corrective** | Reduces the impact after an incident occurs. Restores normal state. | After the event. | Backups/restore, patch deployment, incident response |
| **Deterrent** | Discourages potential attackers from attempting an attack. | Before the event (psychological effect). | Warning signs, visible cameras, security guards, lighting |
| **Compensating** | Alternative control used when primary control is not feasible. | Ongoing, supplements or replaces another control. | Network monitoring on a legacy system that cannot be patched |
| **Directive** | Instructs people on expected behavior. Policy and training controls. | Ongoing. | Security policies, acceptable use policies, compliance mandates |

> **Control Category × Type Matrix:**
>
> | Example | Category | Type |
> |---------|----------|------|
> | Firewall | Technical | Preventive |
> | Encryption | Technical | Preventive |
> | IDS alert | Technical | Detective |
> | Antivirus quarantine | Technical | Corrective |
> | Security policy | Managerial | Directive |
> | Risk assessment | Managerial | Detective (identifies gaps) |
> | Guard patrol schedule | Operational | Preventive / Detective |
> | Incident response plan | Operational | Corrective |
> | Fence / bollard | Physical | Preventive / Deterrent |
> | Security camera | Physical | Detective / Deterrent |
> | Warning signs | Physical | Deterrent |
> | Network monitoring on unpatched ICS | Technical | Compensating |

> **Control Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Stops attack before it happens, blocks access | **Preventive** |
> | Identifies / alerts after attack occurs, logs activity | **Detective** |
> | Fixes or restores after an incident | **Corrective** |
> | Discourages by being visible, "warning," "sign," "light" | **Deterrent** |
> | "Cannot patch," "legacy," used instead of primary control | **Compensating** |
> | Policy, mandate, training, acceptable use | **Directive** |
>
> - Deterrent vs Preventive: Deterrent works psychologically BEFORE an attempt (the attacker chooses not to try). Preventive physically/technically STOPS an attempt already in progress.
> - A control can belong to multiple types. A camera is both Detective (records evidence) and Deterrent (visible presence discourages).

---

## 19. Change Management

### Process Components

| Term | What It Means |
|------|--------------|
| **Approval process** | Formal authorization before changes are implemented. Change advisory board (CAB) reviews and approves. Prevents unauthorized changes. |
| **Ownership** | Individual or team accountable for the change. Owns the outcome and any rollback. |
| **Stakeholders** | All parties affected by or interested in the change. Must be notified and may need to approve. |
| **Impact analysis** | Assessment of how the change affects systems, users, security posture, and business operations before implementation. |
| **Test results** | Evidence from pre-production testing that the change works as intended. Required before production deployment. |
| **Backout plan** | Documented procedure to reverse the change if something goes wrong. Must be prepared before implementation begins. |
| **Maintenance window** | Pre-approved time period when changes are permitted, typically low-traffic hours. Minimizes business disruption. |
| **SOP (Standard Operating Procedure)** | Step-by-step documented process. Ensures changes are performed consistently and correctly by any operator. |

### Technical Implications of Changes

| Term | Security Implication |
|------|---------------------|
| **Allow list** | Only explicitly permitted items (apps, IPs, hashes) can execute or connect. More restrictive than deny list. |
| **Deny list / Block list** | Explicitly prohibited items are blocked. Everything else is permitted. Requires ongoing maintenance. |
| **Restricted activities** | Actions prohibited during change window (e.g., no additional changes while one is in progress, no access to production). |
| **Downtime** | Planned service interruption during the change. Must be communicated, scheduled, and minimized. |
| **Service restart** | Restarting a service to apply configuration changes. May cause brief interruption. Must be planned. |
| **Application restart** | Restarting an application (vs. OS service). Configuration and session state implications. |
| **Legacy applications** | Older systems that may not support modern patches or changes. May require compensating controls. Special handling needed. |
| **Dependencies** | Other systems or services that rely on the component being changed. Changes can break downstream dependencies unexpectedly. |

### Documentation and Version Control

| Term | What It Means |
|------|--------------|
| **Change documentation** | Records what changed, when, by whom, why, and the expected outcome. Audit trail. |
| **Version control** | Tracks changes to configurations, code, and scripts over time. Enables rollback to prior state. Examples: Git, SVN. |
| **Configuration baseline** | Approved, documented standard configuration. Changes measured against the baseline. |

> **Change Management Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Who approves changes before implementation | **Approval process / CAB** |
> | How to undo a failed change | **Backout plan** |
> | When changes are allowed to occur | **Maintenance window** |
> | Only approved software can run on endpoints | **Allow list** |
> | Old system that can't be updated | **Legacy application** — use compensating controls |
> | Track configuration history, rollback | **Version control** |
>
> - A backout plan must exist BEFORE the change. If asked "what should exist prior to making a change?" → backout plan.
> - Allow list is more secure than deny list. Deny list is easier to manage but harder to keep complete.

---

## 20. Physical Security

### Physical Barriers and Access Controls

| Term | What It Does |
|------|-------------|
| **Bollards** | Short, sturdy posts that prevent vehicle ramming attacks against buildings. Deterrent + preventive. |
| **Access control vestibule (mantrap)** | Two-door interlocking entry system. First door must close before second opens. Prevents tailgating/piggybacking. |
| **Fencing** | Perimeter barrier. Deters and delays unauthorized entry. Height and material determine security level. |
| **Video surveillance (CCTV)** | Cameras that record and/or monitor activity. Detective (evidence) and deterrent (visible presence). |
| **Security guards** | Human physical security. Flexible, can respond and use judgment. Expensive, subject to human error. |
| **Access badges** | RFID or smart card credentials that control physical entry. Logs who accessed where and when. |
| **Lighting** | Illuminates areas to deter unauthorized activity and support camera visibility. Low-cost deterrent. |

### Physical Sensors

| Sensor Type | How It Works | Best Used For |
|-------------|-------------|--------------|
| **Infrared (IR)** | Detects heat signatures from people and animals. Passive — senses emitted heat. | Indoor motion detection, perimeter alarms |
| **Pressure** | Detects weight applied to a surface (mat, floor panel). Triggers when someone steps on it. | Floors, safes, display cases, restricted access floors |
| **Microwave** | Emits microwave energy and detects movement based on reflection changes. Active sensor. Penetrates walls. | Large open areas, parking garages, outdoor perimeters |
| **Ultrasonic** | Emits ultrasonic sound waves and detects movement via reflection changes. Active. Does not penetrate walls. | Closed indoor spaces, offices, warehouses |

> **Sensor Type Decision Rules:**
>
> | If the scenario says... | Answer |
> |---|---|
> | Heat, body warmth, passive, interior rooms | **Infrared** |
> | Weight on floor, footstep triggers alarm, pressure mat | **Pressure** |
> | Large area, outdoor, penetrates walls or partitions | **Microwave** |
> | Closed room, indoor, sound-based, doesn't go through walls | **Ultrasonic** |
>
> - Microwave vs Ultrasonic: Both are active (emit and detect). Key differentiator is penetration. Microwave goes THROUGH walls. Ultrasonic does NOT.
> - Infrared is passive (detects, does not emit its own signal for detection — IR cameras differ). Context matters.

> **Tailgating vs Piggybacking:**
>
> - **Tailgating** — unauthorized person follows authorized person through a door WITHOUT their knowledge.
> - **Piggybacking** — unauthorized person follows WITH the authorized person's knowledge/consent (social engineering).
> - Both defeated by: access control vestibules (mantraps), security guards, policy enforcement.

---

## 21. Data Protection

### Data Types

| Data Type | What It Includes | Why It Matters |
|-----------|-----------------|---------------|
| **Regulated data** | Data governed by law or regulation (HIPAA PHI, PCI cardholder data, GDPR personal data). | Non-compliance results in legal penalties. Handling rules are externally mandated. |
| **Trade secret** | Proprietary business information providing competitive advantage. Formula, process, design. | Protected by law (trade secret law). Loss = competitive harm. |
| **Intellectual property (IP)** | Creations of the mind: patents, copyrights, trademarks, source code. | Legal protections apply. Unauthorized disclosure or theft is a legal and financial risk. |
| **Legal information** | Attorney-client communications, litigation strategy, contracts. | Often legally privileged. Exposure can compromise legal position. |
| **Financial information** | Earnings, forecasts, banking records, salary data. | Regulated (SOX for public companies). Insider trading risk if disclosed early. |
| **Human-readable data** | Plain text, documents, spreadsheets — directly readable by humans without processing. | Easier to exfiltrate covertly. No transformation needed by attacker. |
| **Non-human-readable data** | Binary files, encrypted data, proprietary formats — requires software or key to interpret. | Harder to use if stolen, but still requires proper protection. |

### Data Classification Levels

| Level | Description | Typical Use |
|-------|-------------|------------|
| **Public** | Intentionally available to anyone. No harm if disclosed. | Press releases, marketing materials, published documentation. |
| **Private** | Internal use only. Not for public release but lower sensitivity. | Internal memos, non-sensitive employee records. |
| **Sensitive** | Requires protection. Limited distribution. Harm if disclosed. | HR records, internal financial data, operational plans. |
| **Confidential** | Significant harm if disclosed. Restricted to specific authorized personnel. | Proprietary formulas, customer PII, merger plans. |
| **Restricted** | Highest internal classification. Severely limited access. | Encryption keys, source code, executive strategy. |
| **Critical** | Data whose loss or corruption would severely disrupt operations. | Core infrastructure configs, disaster recovery systems. |

### Data States

| State | When It Applies | Primary Protection Method |
|-------|----------------|--------------------------|
| **Data at rest** | Stored on disk, database, backup media, USB drive, cloud storage. | Encryption (full-disk encryption, database encryption, file-level encryption) |
| **Data in transit** | Moving across a network — between systems, to/from cloud, over internet. | TLS (Transport Layer Security), VPN, IPSec, HTTPS |
| **Data in use** | Actively being processed in memory, CPU, or application. | Secure enclaves, memory encryption, access controls, application security |

### Data Sovereignty and Geolocation

| Term | What It Means |
|------|--------------|
| **Data sovereignty** | Data is subject to the laws of the country where it is physically stored. GDPR data stored in the EU = EU jurisdiction. |
| **Geolocation** | Data or access is tied to a geographic location. Used to restrict processing or storage to specific regions. |
| **Geographic restrictions** | Controls that prevent data from being stored in or accessed from specific countries/regions. |

### Data Protection Methods

| Method | What It Does | Primary Data State Protected |
|--------|-------------|----------------------------|
| **Encryption** | Transforms data into unreadable ciphertext. Decryption requires key. | At rest and in transit |
| **Hashing** | One-way transformation for integrity verification. Cannot be reversed to original. | At rest (passwords, integrity checks) |
| **Masking** | Replaces real data with fictional but realistic values in non-production environments. | At rest (dev/test copies) |
| **Tokenization** | Replaces sensitive value with a token. Original stored in a vault. Reversible. | At rest and in transit (payment systems) |
| **Obfuscation** | Umbrella term — making data harder to understand or find. Masking, tokenization, steganography all qualify. | Any state |
| **Segmentation** | Isolates data by network, VLAN, or system boundary. Limits blast radius if breached. | At rest |
| **Permission restrictions** | ACLs, RBAC, ABAC controls limiting who can read, write, or delete data. | At rest and in use |

> **Data State Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Stored on a hard drive, database, USB, backup tape | **Data at rest** |
> | Sending email, uploading to cloud, API calls, FTP transfer | **Data in transit** |
> | Being processed by an application, loaded in RAM, in-memory database | **Data in use** |
>
> **Data Classification Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Anyone can see it, published externally | **Public** |
> | Internal only, general employees, low sensitivity | **Private** |
> | Requires care, limited audience, HR/financial | **Sensitive** |
> | Significant harm if disclosed, business-critical secrets | **Confidential** |
> | Highest classification, minimal access, keys/source code | **Restricted** |
>
> - The data owner (business role, not IT) decides classification level.
> - Sovereign jurisdiction follows WHERE data is stored, not where the organization is headquartered.

---

## 22. Resilience and Recovery

### High Availability

| Term | What It Does | Key Difference |
|------|-------------|---------------|
| **Load balancing** | Distributes traffic across multiple servers. Provides scalability and availability. If one node fails, others absorb load. | Active-active. Multiple servers handle live traffic simultaneously. |
| **Clustering** | Groups servers so they appear as one. Failover automatically shifts workload to surviving nodes. | Active-passive common. Focuses on automatic failover, not load distribution. |

> **Load Balancing vs Clustering:**
>
> - Load balancing = distribute traffic across servers for performance and availability. All nodes are active.
> - Clustering = group servers for failover. One node can be standby. Focus is fault tolerance.
> - A question about "distributing traffic" → load balancing. "Automatic failover if one server dies" → clustering.

### Site Types

| Site Type | Description | Cost | Recovery Time |
|-----------|-------------|------|--------------|
| **Hot site** | Fully operational duplicate. Live data replication. Staff can switch over in minutes to hours. | Highest | Minutes to hours |
| **Warm site** | Partially equipped. Systems present but not fully configured. Data must be restored. | Medium | Hours to days |
| **Cold site** | Empty facility with power and connectivity only. All hardware and software must be installed and configured. | Lowest | Days to weeks |

> **Site Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Immediately available, live data, failover in minutes | **Hot site** |
> | Partially configured, needs data restore, hours to recover | **Warm site** |
> | Empty building, install everything, days to weeks | **Cold site** |
>
> - Cost and RTO (Recovery Time Objective) are inversely related. Fastest recovery = highest cost.
> - Hot site = highest cost AND lowest RTO. Cold site = lowest cost AND highest RTO.

### Geographic and Platform Resilience

| Term | What It Does |
|------|-------------|
| **Geographic dispersion** | Distributes systems and data across physically separate locations. Protects against regional disasters. |
| **Platform diversity** | Uses different operating systems, vendors, or technologies across systems. Reduces risk of a single vulnerability affecting all systems. |
| **Multi-cloud** | Uses services from multiple cloud providers. Avoids vendor lock-in and reduces single-provider outage risk. |

### Capacity Planning

| Dimension | What to Plan For |
|-----------|-----------------|
| **People** | Sufficient trained staff to operate and maintain systems during normal operations and incidents. |
| **Technology** | Adequate compute, storage, and network capacity to handle peak load and support redundancy requirements. |
| **Infrastructure** | Physical space, power, cooling, and connectivity to support technology capacity. |

### Resilience Testing

| Test Type | What It Involves |
|-----------|-----------------|
| **Tabletop exercise** | Discussion-based walkthrough of a scenario. No live systems affected. Tests plans and decision-making. |
| **Failover testing** | Intentionally triggers a failover to verify that backup systems actually take over correctly. |
| **Simulation** | Full operational test that closely mimics a real disaster. More disruptive than tabletop. |
| **Parallel processing** | Running primary and backup systems simultaneously to compare output before fully switching over. |

> **Testing Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Discussion-based, no live systems, "walk through the plan" | **Tabletop exercise** |
> | Actually trigger the failover, test if backup works for real | **Failover testing** |
> | Full operational drill simulating real disaster, immersive | **Simulation** |
> | Run old and new systems side by side to compare | **Parallel processing** |

### Backups

| Term | What It Means |
|------|--------------|
| **Onsite backup** | Backup stored at the same physical location as production. Fast recovery. Vulnerable to same physical disaster. |
| **Offsite backup** | Backup stored at a separate physical location. Protected from local disasters. Slower recovery. |
| **Backup frequency** | How often backups are taken. Driven by RPO (Recovery Point Objective) — shorter RPO = more frequent backups. |
| **Backup encryption** | Encrypting backup data. Required to protect data at rest on backup media. Offline backups without encryption are a risk. |
| **Snapshot** | Point-in-time capture of a system or volume state. Fast to take, fast to restore. Common in VMs and cloud storage. |
| **Replication** | Continuous or near-continuous copying of data to another system or site. Near-zero data loss. Higher cost. |
| **Journaling** | Logs changes to data (write-ahead logging). Enables point-in-time recovery. Reduces data loss between full backups. |

> **Backup Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Point-in-time copy, VM, cloud volume | **Snapshot** |
> | Continuous copy to another site/system, near-zero data loss | **Replication** |
> | Transaction logs, write-ahead log, database recovery | **Journaling** |
> | Same location as production | **Onsite** |
> | Separate physical location | **Offsite** |
>
> - The 3-2-1 backup rule: 3 copies, 2 different media types, 1 offsite.
> - Onsite + offsite together satisfies the "geographically diverse" backup requirement.

### Power Resilience

| Term | What It Does |
|------|-------------|
| **UPS (Uninterruptible Power Supply)** | Battery backup that provides immediate power during outage. Buys time to gracefully shut down or switch to generator. |
| **Generator** | Provides sustained power during extended outage. Typically fueled by diesel or natural gas. Takes seconds to minutes to start. |
| **Dual supply** | Device has two separate power inputs from independent sources. If one power feed fails, the other maintains operation. |
| **Managed PDU (Power Distribution Unit)** | Smart power strip providing remote outlet monitoring and control. Enables remote power cycling. |

> **Power Resilience Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Instant power during outage, seconds of coverage | **UPS** |
> | Extended outage coverage, hours of power | **Generator** |
> | Two independent power feeds to one device | **Dual supply** |
> | Remote power cycling, monitoring individual outlets | **Managed PDU** |
>
> - UPS and generator work together: UPS provides instant power while generator starts up.

---

## 23. Security Architecture Expanded

### Modern Architecture Concepts

| Term | What It Does |
|------|-------------|
| **Microservices** | Architecture where applications are broken into small, independent services communicating via APIs. Each service is independently deployable. Attack surface is distributed. |
| **Containerization** | Packages an application and its dependencies into a portable container. Isolated from host OS. Enables consistent deployment. |
| **Docker** | Most common container runtime. Packages apps into images run as containers. |
| **Kubernetes (K8s)** | Container orchestration platform. Manages deployment, scaling, and failover of containers at scale. |
| **Virtualization** | Running multiple virtual machines on one physical host. Each VM is isolated with its own OS. Hypervisor manages resources. |
| **Embedded systems** | Purpose-built hardware running firmware for a specific function. Limited resources, often cannot be patched. Examples: printers, medical devices, routers. |
| **Hybrid cloud** | Combination of on-premises infrastructure and public cloud. Workloads can span both. Connectivity and data flow between the two must be secured. |
| **Sandboxing** | Executing code in an isolated environment to observe behavior without risking production systems. Used in malware analysis and application testing. |

### Infrastructure Considerations

| Consideration | What to Evaluate |
|---------------|-----------------|
| **Device placement** | Where network devices (firewalls, IDS, proxies) are positioned in the network topology. Determines what traffic they can inspect. |
| **Security zones** | Logical or physical network segments with consistent trust levels and controls. Screened subnet (DMZ), internal, and external zones. |
| **Attack surface** | All points where an attacker could attempt to enter or extract data. Fewer open ports, services, and interfaces = smaller attack surface. |
| **Connectivity** | How systems are connected (wired, wireless, VPN, leased line). Each connection type has different security implications. |
| **Failure modes** | How a device or control behaves when it fails. Critical design decision. |
| **Fail-open** | Device allows all traffic when it fails. Prioritizes availability. Lower security risk posture. |
| **Fail-closed** | Device blocks all traffic when it fails. Prioritizes security. Risks availability. |

> **Fail-Open vs Fail-Closed Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Security is paramount, block if unsure, high-security environment | **Fail-closed** |
> | Availability is paramount, life-safety system, cannot afford interruption | **Fail-open** |
>
> - Fail-closed = more secure, less available. Fail-open = more available, less secure.
> - Hospital ventilator system: fail-open (availability = life). Financial trading firewall: fail-closed (security = priority).

### Device Attributes

| Attribute | What It Means |
|-----------|--------------|
| **Active device** | Participates in traffic flow, can block or modify packets. IPS is active. Firewall is active. |
| **Passive device** | Monitors traffic without participating in the flow. Cannot block. IDS is passive. Uses span/mirror port. |
| **Inline** | Device sits directly in the traffic path. Can inspect AND block. IPS, firewalls. |
| **Tap / Monitor mode** | Connected to a copy of traffic (SPAN port or network tap). Cannot block. IDS, packet capture. |

### Network Appliances

| Appliance | What It Does |
|-----------|-------------|
| **Jump server (jump box)** | Hardened, isolated server used as a single controlled access point into a secure network segment. All admin access flows through it. |
| **Proxy server** | Intermediary between client and server. Caches content, filters requests, hides client identity. Forward proxy vs reverse proxy. |
| **Load balancer** | Distributes incoming traffic across multiple backend servers. Improves availability and performance. |
| **Sensors** | Network-connected devices (or software) that collect telemetry — traffic, environmental readings, physical access events — and feed data to monitoring systems. |

### Firewall Types

| Firewall Type | What It Inspects | Key Characteristic |
|--------------|-----------------|-------------------|
| **Layer 4 firewall** | IP addresses and ports (TCP/UDP). Network and transport layer. | Stateful packet filtering. Fast, no application awareness. |
| **Layer 7 firewall (NGFW)** | Application-layer content. URLs, application identity, user identity, payload. | Deep packet inspection. Identifies apps regardless of port. |
| **WAF (Web Application Firewall)** | HTTP/HTTPS traffic. Application-layer web attacks (SQLi, XSS). | Protects web applications specifically. OWASP Top 10. |
| **UTM (Unified Threat Management)** | All-in-one appliance combining firewall, IDS/IPS, antivirus, VPN, content filtering. | Single device, multiple functions. SMB-focused. |
| **NGFW (Next-Generation Firewall)** | Deep packet inspection, application awareness, user identity, SSL/TLS inspection. | Layer 7 awareness. Can detect applications on non-standard ports. |

> **Firewall Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Block by IP and port, basic filtering | **Layer 4 firewall** |
> | Application awareness, SSL inspection, user identity, deep packet | **NGFW** |
> | Web app attacks, SQLi, XSS, OWASP Top 10 | **WAF** |
> | All-in-one, single appliance for SMB, firewall + IPS + AV + VPN | **UTM** |
>
> - UTM and NGFW overlap. UTM = "everything in one box." NGFW = "deep inspection with application awareness." NGFW is enterprise; UTM is SMB.
> - WAF is always focused specifically on HTTP/HTTPS web application traffic.

### Port Security

| Term | What It Does |
|------|-------------|
| **802.1X** | IEEE standard for port-based Network Access Control (NAC). Device must authenticate before the switch port becomes active. Uses EAP (Extensible Authentication Protocol) for credentials. Works with RADIUS for authentication. |

### Secure Communication

| Term | What It Does |
|------|-------------|
| **IPSec** | Encrypts and authenticates IP packets. Two modes: Transport (encrypts payload only) and Tunnel (encrypts entire packet, used for VPNs). |
| **SD-WAN (Software-Defined Wide Area Network)** | Centrally managed WAN connectivity using software control. Can route traffic across MPLS, broadband, LTE. Optimizes path selection. Security policies applied centrally. |

### Secure Baselines

| Phase | What Happens |
|-------|-------------|
| **Establish** | Define the approved, hardened configuration standard for a system type (OS, application, network device). Reference configuration. |
| **Deploy** | Apply the baseline configuration to all systems of that type. Automate via IaC, configuration management tools (Ansible, Chef, Puppet). |
| **Maintain** | Continuously monitor for drift from the baseline. Enforce compliance. Update baseline when new patches or requirements emerge. |

> **Jump Server vs Proxy vs Bastion Host:**
>
> - Jump server = admin access point into a restricted network segment. Outbound admin sessions only.
> - Proxy server = intermediary for general user traffic. Content filtering, caching.
> - Bastion host = hardened server exposed to the internet, minimal services. Often used as jump server in cloud environments.

---

## 24. Cryptography Expanded

### Encryption Levels / Granularity

| Level | What Is Encrypted | Use Case |
|-------|------------------|---------|
| **Full-disk encryption (FDE)** | Entire storage device. Everything on the disk, including OS. | Laptop theft protection. BitLocker, FileVault. |
| **Partition encryption** | A specific disk partition or volume. Rest of disk may be unencrypted. | Encrypt data partition while leaving OS partition accessible. |
| **File encryption** | Individual files only. Encrypted regardless of where the file is stored. | Share a specific encrypted file without encrypting the whole system. |
| **Volume encryption** | A logical volume or container (may span multiple physical disks). | Encrypted virtual disk containers. VeraCrypt volumes. |
| **Database encryption** | Entire database or database files encrypted at rest. | Protects database files if storage is accessed directly. |
| **Record-level encryption** | Individual fields or records within a database encrypted separately. | Protecting specific sensitive fields (SSN, credit card) while leaving other fields searchable. |

> **Encryption Level Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Laptop stolen, entire drive protected, OS encrypted | **Full-disk encryption** |
> | Specific sensitive columns in a database encrypted | **Record-level encryption** |
> | Portable encrypted container, shared file vault | **Volume encryption** |
> | Individual file sent securely, file-level protection | **File encryption** |
>
> - Record-level encryption is most granular but most complex. Full-disk is simplest but least selective.
> - FDE protects data at rest but does NOT protect data while the system is running and unlocked.

### Obfuscation Techniques

| Term | What It Does |
|------|-------------|
| **Steganography** | Hides data inside other data (image, audio, video files). The existence of the hidden data is concealed. Not encryption — no key needed to see the file. Covert channel. |
| **Obfuscation** | Broad term for making data or code harder to understand. Includes steganography, masking, tokenization, code obfuscation. |

> **Steganography vs Encryption:**
>
> - Encryption = data is transformed and unreadable. Everyone knows something is encrypted.
> - Steganography = data is hidden inside another file. The hidden message is invisible — no one knows it exists.
> - Attacker who intercepts an encrypted file knows there is a secret. Attacker who intercepts a steganographic image sees only a normal image.

### Blockchain and Open Public Ledger

| Term | What It Does |
|------|-------------|
| **Blockchain** | Distributed, immutable ledger. Transactions recorded in blocks chained cryptographically. No central authority. Each block contains hash of previous block — tampering breaks the chain. |
| **Open public ledger** | A blockchain visible and verifiable by anyone. Provides transparency and tamper evidence. Used to prove that records have not been altered. |

> **Blockchain Exam Context:**
>
> - Blockchain provides non-repudiation and integrity for distributed systems — no single party controls the record.
> - "Prove data has not been tampered with" + "no central authority" + "distributed verification" → Blockchain.

### Key Management

| Term | What It Does |
|------|-------------|
| **Key management system (KMS)** | Software or service that creates, stores, rotates, and revokes cryptographic keys. Centralizes key lifecycle management. Cloud examples: AWS KMS, Azure Key Vault. |
| **Secure enclave** | Hardware-isolated region of a processor that protects code and data from the rest of the system — even the OS cannot access it. Examples: Apple Secure Enclave, Intel SGX. Used for biometric data, payment credentials. |

> **HSM vs KMS vs Secure Enclave:**
>
> - HSM = dedicated tamper-resistant hardware appliance. Enterprise CAs, financial systems.
> - KMS = software/service for key lifecycle management. Cloud-native key management.
> - Secure enclave = isolated CPU region. Device-level (phone, laptop). Protects from OS compromise.

### Certificate Types

| Certificate Type | What It Is |
|-----------------|-----------|
| **Self-signed certificate** | Certificate signed by its own private key, not a trusted CA. Free, no third-party validation. Browsers show warnings. Used in dev/test or internal systems where you control trust. |
| **Third-party certificate** | Issued by a trusted public CA (DigiCert, Let's Encrypt, Comodo). Trusted by default in browsers and OS. Required for public-facing services. |
| **Wildcard certificate** | A single certificate covering a domain and all its subdomains. `*.example.com` covers `mail.example.com`, `www.example.com`, etc. Does NOT cover multiple domains. |
| **SAN certificate (Subject Alternative Name)** | A certificate covering multiple different domain names explicitly listed. `example.com`, `example.org`, `mail.example.net` can all be covered by one SAN cert. |
| **Root of trust** | The foundational trusted anchor in a certificate chain. The Root CA certificate that all other certificates chain up to. Pre-installed in OS and browser trust stores. |

> **Certificate Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | All subdomains on one domain, `*.example.com` | **Wildcard certificate** |
> | Multiple different domains on one cert | **SAN certificate** |
> | No CA involved, browser warning, internal use, dev/test | **Self-signed certificate** |
> | Browsers trust it by default, public-facing website | **Third-party (CA-issued) certificate** |
> | Foundational trust anchor, root CA, pre-installed trust | **Root of trust** |
>
> - Wildcard = one domain + all subdomains. SAN = multiple different domains.
> - Self-signed = fine for internal tools. Never acceptable for public-facing services.

### Zero Trust Control Plane Details

| Component | Role |
|-----------|------|
| **Policy Engine (PE)** | The brain of zero trust. Evaluates access requests against policy. Makes the allow/deny decision. Considers identity, device posture, context, and risk signals. |
| **Policy Administrator (PA)** | Executes the Policy Engine's decision. Establishes or terminates sessions. Communicates the access decision to the Policy Enforcement Point. |
| **Policy Enforcement Point (PEP)** | The gatekeeper. Physically allows or blocks traffic based on PA's instruction. The bouncer. |
| **Adaptive identity** | Dynamically adjusts access based on real-time signals — device health, location, time, behavior. Identity trust is not static; it changes per-session or per-request. |
| **Threat scope reduction** | Principle of minimizing the blast radius by limiting what each identity/device/session can access. Least privilege applied dynamically. |
| **Policy-driven access control** | Access decisions are made by centralized policy rather than static network location. "You are on the LAN" is no longer sufficient to grant access. |

> **Zero Trust Control Plane Flow:**
>
> ```
> Subject requests resource
>       ↓
> Policy Enforcement Point (PEP) — intercepts all requests
>       ↓
> Policy Administrator (PA) — forwards to PE for evaluation
>       ↓
> Policy Engine (PE) — evaluates against policy (identity, device, context)
>       ↓
> PE decision returned to PA
>       ↓
> PA instructs PEP to allow or deny
>       ↓
> PEP permits or blocks the session
> ```

> **PDP vs Policy Engine:**
>
> - PDP (Policy Decision Point) and Policy Engine are the same concept. PDP is the older/generic term. "Policy Engine" is the NIST 800-207 zero trust specific term used on SY0-801.

---

## 25. Threat Actors and Motivations

### Threat Actor Types

| Term | Full Name / Category | What It Is |
|------|---------------------|------------|
| **Nation-state** | Nation-State Actor | Government-sponsored. Well-funded, highly sophisticated, long-term persistent access, stealthy. Motivations: espionage, sabotage, cyberwarfare. Example: APT (Advanced Persistent Threat) groups. |
| **Unskilled attacker** | Unskilled Attacker | SY0-801 term replacing "script kiddie." Uses pre-built tools without deep technical understanding. Low sophistication, limited funding. Motivation: disruption/chaos, notoriety. |
| **Hacktivist** | Hacktivist | Politically or ideologically motivated attacker. Targets organizations to make a statement. Motivation: philosophical/political beliefs. Tools: DDoS, defacement. |
| **Insider threat** | Insider Threat | Trusted individual with authorized access who causes harm. Three subtypes: malicious (intentional harm), negligent (accidental), compromised (outsider uses their account). |
| **Organized crime** | Organized Crime | Criminal organizations motivated by financial gain. Ransomware-as-a-service, data theft, fraud. Sophisticated but focused on profit, not espionage. |
| **Shadow IT** | Shadow IT | Unauthorized apps/devices used inside the organization without IT approval. Not a traditional attacker — creates risk through unmanaged data exposure, unpatched software, compliance gaps. |

### Threat Actor Attributes

| Attribute | Description |
|-----------|-------------|
| **Internal** | Has authorized access. Insider threats, negligent employees, compromised accounts. Harder to detect because activity blends with normal behavior. |
| **External** | No authorized access. Must breach perimeter. Most traditional attackers. |
| **Resources/funding** | Nation-states: unlimited. Organized crime: significant. Hacktivists: moderate. Unskilled: minimal. Determines tooling, persistence, and target scope. |
| **Sophistication** | Nation-states: highest (zero-days, custom malware). Organized crime: high (commercial tools, RaaS). Hacktivists: moderate. Unskilled: low (commodity tools). |

### Motivations

| Motivation | Typical Threat Actor |
|-----------|---------------------|
| **Data exfiltration** | Nation-state, organized crime, malicious insider |
| **Espionage** | Nation-state |
| **Financial gain** | Organized crime, ransomware operators |
| **Blackmail** | Organized crime, malicious insider |
| **Service disruption** | Hacktivist, nation-state, unskilled attacker |
| **Philosophical/political beliefs** | Hacktivist |
| **Ethical** | Authorized pentesters, security researchers |
| **Revenge** | Malicious insider (disgruntled employee) |
| **Disruption/chaos** | Unskilled attacker, hacktivist |
| **War** | Nation-state (cyberwarfare campaigns targeting critical infrastructure) |

> **Threat Actor Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Well-funded, stealthy, long-term, targeted, government interest | **Nation-state** |
> | Financial gain, ransomware, data theft for sale | **Organized crime** |
> | Pre-built tools, low skill, wants notoriety | **Unskilled attacker** |
> | Political/ideological cause, DDoS or defacement | **Hacktivist** |
> | Authorized access, disgruntled or negligent employee | **Insider threat** |
> | Unauthorized apps bypassing IT controls | **Shadow IT** |
>
> - Nation-state vs organized crime: nation-states want intelligence/disruption, organized crime wants money.
> - Malicious insider (revenge) vs compromised insider (their creds stolen by outsider) — the attacker is different, but the damage looks the same from inside.

---

## 26. Malware Types

| Term | What It Is |
|------|-----------|
| **Ransomware** | Encrypts victim's files or locks the system, demands payment for the key. Crypto ransomware = encrypts files. Locker ransomware = locks screen/device but data untouched. |
| **Trojan** | Malware disguised as legitimate software. Does not self-replicate. Requires user to execute it. RAT (Remote Access Trojan) is a common subtype. |
| **Worm** | Self-replicating malware that spreads across networks without user interaction. No host file needed. Exploits OS/network vulnerabilities automatically. |
| **Virus** | Requires a host file and user action to spread (opening the infected file). Attaches to legitimate programs. Does not self-propagate independently. |
| **Spyware** | Silently monitors user activity (keystrokes, browsing, credentials). Exfiltrates data without user knowledge. |
| **Bloatware** | Pre-installed unwanted software that consumes resources. Not inherently malicious but increases attack surface and degrades performance. |
| **Keylogger** | Records keystrokes to capture passwords, credit card numbers, and sensitive input. Can be software or hardware (USB keylogger). |
| **Logic bomb** | Malicious code that triggers on a specific condition: date/time, login event, file deletion. Lies dormant until condition is met. |
| **Rootkit** | Hides deep in the system to conceal attacker presence. Three levels: firmware (UEFI/BIOS — survives reinstall), kernel-mode (ring 0, hardest to detect), user-mode (ring 3, easier to detect). |

> **Malware Type Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Spreads automatically across network, no user action, exploits OS flaws | **Worm** |
> | Spreads via infected host file, needs user to open/execute | **Virus** |
> | Looks like legitimate software, no self-replication | **Trojan** |
> | Encrypted files, ransom demand, decryption key | **Ransomware (crypto)** |
> | Locked screen, locked device, ransom demand | **Ransomware (locker)** |
> | Hidden from OS, survives reboots, hides other malware | **Rootkit** |
> | Records keystrokes silently | **Keylogger** |
> | Triggers on date or event, planted by insider | **Logic bomb** |
> | Records activity, reports home, no visible damage | **Spyware** |
>
> - Worm vs virus: worm = no host file, spreads itself. Virus = needs a host file AND a user to execute.
> - Trojan vs virus: trojan = disguise, no spread. Virus = spreads to other files.
> - Rootkit vs trojan: trojan provides access, rootkit hides the access.
> - Logic bomb: insider threat signature — planted by someone with access who expects to leave.

---

## 27. Social Engineering and Human Vectors

| Term | What It Is |
|------|-----------|
| **Phishing** | Mass email campaign impersonating a trusted sender. Goal: steal credentials or deliver malware. Uses urgency, fear, and authority. Spear phishing = targeted at specific individual. Whaling = targets executives. |
| **Vishing** | Voice call-based social engineering. Attacker calls victim impersonating bank, IT support, or government. Collects credentials or account info verbally. |
| **Smishing** | SMS (Short Message Service)-based phishing. Malicious link in a text message. Often impersonates delivery services, banks, or toll systems. |
| **Pretexting** | Fabricating a believable scenario (pretext) to manipulate the victim. Attacker creates a false identity (IT support, auditor, vendor) before making a request. Foundation of most social engineering. |
| **Watering hole** | Compromises a website frequently visited by the target group. Victims infected when they browse the legitimate (now compromised) site. Targets a community, not an individual. |
| **Brand impersonation** | Creates fake websites, emails, or accounts mimicking a trusted brand (Microsoft, FedEx, PayPal). Drives credential harvesting or malware download. |
| **Typosquatting** | Registers misspelled domain names (gooogle.com, microosft.com) to catch mistyped URLs. Victims land on malicious site thinking it's legitimate. Also called URL hijacking. |
| **Impersonation** | Attacker poses as a trusted individual (executive, IT staff, vendor) to gain access or information. Differs from pretexting in that impersonation focuses on identity, pretexting focuses on the scenario. |
| **Misinformation** | False or inaccurate information spread without intent to deceive. Unintentional error. |
| **Disinformation** | False information spread deliberately to deceive or manipulate. Intentional. Security+ V8 addresses disinformation as an influence tactic under threat motivations and impersonation — nation-states use disinformation campaigns. |

> **Social Engineering Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Bulk email, impersonating a brand, credential link | **Phishing** |
> | Phone call, impersonating support or bank | **Vishing** |
> | Text message with malicious link | **Smishing** |
> | Attacker invented a fake backstory/role before requesting info | **Pretexting** |
> | Compromised legitimate website visited by target group | **Watering hole** |
> | Misspelled domain, catches typos in URL | **Typosquatting** |
> | Fake site/email that looks exactly like a real brand | **Brand impersonation** |
> | Posing as a specific person (CEO, IT admin) | **Impersonation** |
> | False info spread by mistake / spread on purpose | **Misinformation / Disinformation** |
>
> - Pretexting provides the story. Impersonation provides the identity. They often occur together.
> - Watering hole: attacker doesn't target victims directly — waits for them to come to the compromised site.
> - Misinformation vs disinformation: one word difference on the exam. Unintentional = mis. Deliberate = dis.

---

## 28. Threat Vectors and Attack Surfaces

### Message-Based Vectors

| Vector | What It Is |
|--------|-----------|
| **Email** | Most common threat vector. Delivers phishing links, malicious attachments (macros, executables), BEC (Business Email Compromise). Spoofed sender headers bypass untrained users. |
| **SMS** | Smishing via text. Malicious links or fake authentication prompts. No email filter protection. |
| **Instant messaging (IM)** | Slack, Teams, Discord used to deliver malicious files or links. Users trust IM more than email. Less monitored by security controls. |

### File and Image-Based Vectors

| Vector | What It Is |
|--------|-----------|
| **Image-based attacks** | Steganography hides malicious payloads inside image files. Malicious SVGs can execute scripts. Attacker exfiltrates data in image metadata. |
| **File-based attacks** | Malicious macros in Office documents, polyglot files (valid in two formats simultaneously, bypasses single-type scanners), PDF exploits, weaponized archives (.zip, .iso). |

### Voice and Removable Device Vectors

| Vector | What It Is |
|--------|-----------|
| **Voice calls (vishing/SPIM)** | Vishing = voice phishing. SPIM (Spam over Instant Messaging) = unsolicited IM-based attacks. Both bypass traditional email filters. |
| **Removable devices** | USB drop attack: attacker leaves infected USB drives in target's parking lot or lobby hoping employees plug them in. Rubber Ducky: USB device that types keystrokes at high speed — appears as keyboard, bypasses USB policies. |

### Software and System Vectors

| Vector | What It Is |
|--------|-----------|
| **Vulnerable software — client-based** | Installed applications (browsers, PDF readers, email clients) with unpatched vulnerabilities. Requires agent/install on endpoint. Larger attack surface. |
| **Vulnerable software — agentless** | Web apps or services with no local install. Vulnerability is server-side. Client is a browser. Harder to patch — requires server-side update. |
| **Unsupported/end-of-life systems** | Software or hardware the vendor no longer patches. Every new CVE (Common Vulnerability and Exposure) found is a permanent vulnerability. No fix ever comes. |
| **Open service ports** | Unnecessary listening ports increase attack surface. Attackers port-scan for open services (Nmap). Every open port is a potential entry point. Close what you don't use. |
| **Default credentials** | Factory-set usernames/passwords (admin/admin, admin/password) on routers, switches, IoT (Internet of Things) devices. Attackers try defaults against every discovered device. |

### Network-Based Vectors

| Vector | What It Is |
|--------|-----------|
| **Rogue access point** | Unauthorized Wi-Fi AP (Access Point) connected to internal network. Bypasses perimeter security. Can be physical (device plugged in) or software-based. |
| **Evil twin** | Attacker creates a Wi-Fi AP with the same SSID (Service Set Identifier) as a legitimate network. Victims connect and all traffic flows through attacker. |
| **Bluejacking** | Sending unsolicited Bluetooth messages to nearby devices. Annoying but not data-stealing. No pairing required. |
| **Bluesnarfing** | Unauthorized access to data (contacts, calendar, messages) on a Bluetooth device by exploiting pairing vulnerabilities. Actual data theft. |

### Supply Chain Vectors

| Vector | What It Is |
|--------|-----------|
| **Managed service providers (MSPs)** | MSPs have privileged access to many customer environments. Compromising one MSP (Managed Service Provider) reaches all their clients simultaneously. Example: SolarWinds-style attacks. |
| **Vendors** | Third-party software vendors can be compromised to deliver malicious updates to all customers (supply chain poisoning). |
| **Suppliers** | Hardware suppliers can embed malicious components (firmware backdoors, rogue chips) before products reach the customer. |

> **Threat Vector Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | USB device left in parking lot hoping someone plugs it in | **USB drop attack** |
> | USB device emulating a keyboard to type commands | **Rubber Ducky** |
> | Wi-Fi AP with same name as legitimate network | **Evil twin** |
> | Unauthorized AP plugged into internal network | **Rogue access point** |
> | Bluetooth data theft | **Bluesnarfing** |
> | Unsolicited Bluetooth messages | **Bluejacking** |
> | Compromising vendor to attack all its customers | **Supply chain / MSP vector** |
> | No more patches ever coming for a product | **End-of-life / unsupported system** |
>
> - Bluesnarfing vs bluejacking: snarfing = steals data. Jacking = sends messages. "Snarf" sounds like stealing.
> - Evil twin = attacker-controlled AP. Rogue AP = unauthorized AP connected to internal network (attacker or careless employee).

---

## 29. Vulnerability Types Expanded

### Application Vulnerabilities

| Term | What It Is |
|------|-----------|
| **Memory injection** | Attacker injects malicious code into a running process's memory space. DLL (Dynamic-Link Library) injection: forces a process to load a malicious DLL. Process injection: injects shellcode into a legitimate process (e.g., explorer.exe). Bypasses application whitelisting. |
| **Buffer overflow** | Writing more data to a buffer than it can hold, overwriting adjacent memory. Stack overflow: overwrites return address → redirects execution. Heap overflow: corrupts heap metadata → arbitrary code execution. Enables arbitrary code execution or crashes. |
| **Malicious update** | Compromising the software update mechanism to deliver malware as a trusted update. Users willingly install because it appears to be a legitimate patch. SolarWinds is the canonical example. |

### OS and Hardware Vulnerabilities

| Term | What It Is |
|------|-----------|
| **OS-based vulnerabilities** | Flaws in the operating system kernel, drivers, or core services. Exploited for privilege escalation, persistence, or lateral movement. Unpatched OS = permanent risk after end-of-life. |
| **Firmware vulnerabilities** | Bugs in low-level device firmware (UEFI/BIOS, router firmware, drive firmware). Can survive OS reinstallation. Firmware rootkits are extremely persistent. |
| **End-of-life hardware** | Hardware no longer receiving firmware or driver updates. Vulnerabilities discovered after EOL (End of Life) are never patched. |
| **Legacy hardware** | Older hardware that cannot support modern security controls (no TPM (Trusted Platform Module), no secure boot, no current OS). Risk cannot be fully mitigated. |

### Virtualization Vulnerabilities

| Term | What It Is |
|------|-----------|
| **VM escape** | Attacker breaks out of a VM (Virtual Machine) to access the hypervisor or other VMs on the same host. Crosses the virtualization boundary. Extremely serious — compromises all co-tenants. |
| **Resource reuse** | After a VM is deallocated or a container terminates, leftover data in memory or storage may be readable by the next tenant. Cloud-specific concern in shared infrastructure. |

### Cloud-Specific Vulnerabilities

| Term | What It Is |
|------|-----------|
| **Side-channel attack** | Extracts sensitive information by observing indirect system behavior — timing, power consumption, cache behavior — rather than attacking the algorithm directly. Especially relevant in shared cloud infrastructure where tenants share physical hardware (e.g., Spectre/Meltdown). |

### Cryptographic Vulnerabilities

| Term | What It Is |
|------|-----------|
| **Downgrade attack** | Forces a system to use a weaker protocol or cipher version (TLS 1.0 instead of TLS 1.3, SSL instead of TLS). Attacker manipulates the protocol negotiation handshake. POODLE and DROWN are classic examples. |
| **Collision attack** | Two different inputs that produce the same hash output. If found, integrity guarantees break. MD5 (Message Digest 5) is collision-vulnerable. SHA-1 (Secure Hash Algorithm 1) is deprecated for the same reason. |
| **Birthday attack** | Probability-based attack exploiting the birthday paradox: finding any two inputs with the same hash requires far fewer attempts than expected. The larger the hash output (SHA-256 vs MD5), the more resistant to birthday attacks. |

### Mobile Vulnerabilities

| Term | What It Is |
|------|-----------|
| **Sideloading** | Installing apps from outside the official app store (APK files on Android, .ipa files on iOS). Bypasses app store security review. Apps may contain malware or lack sandboxing controls. |
| **Jailbreaking / Rooting** | Removing manufacturer/OS restrictions to gain root access. iOS = jailbreaking. Android = rooting. Bypasses security controls: certificate pinning, sandboxing, MDM (Mobile Device Management) enforcement. |

### Zero-Day and Supply Chain Vulnerabilities

| Term | What It Is |
|------|-----------|
| **Zero-day** | A vulnerability unknown to the vendor with no patch available. "Day zero" = the day it's discovered is the same day exploitation is possible. High value to nation-states and organized crime. |
| **Supply chain — service provider** | Compromising a managed service, SaaS (Software as a Service), or cloud provider that many organizations depend on. One breach = many victims. |
| **Supply chain — hardware provider** | Malicious chips, firmware backdoors, or counterfeit components inserted during manufacturing or distribution. Very hard to detect. |
| **Supply chain — software provider** | Compromising a software vendor's build system or update server to distribute malware to all customers as a trusted update. |

> **Vulnerability Type Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Writing past a buffer boundary, redirecting execution | **Buffer overflow** |
> | Injecting code into a running legitimate process | **Memory injection / DLL injection** |
> | VM breaks out to hypervisor or host | **VM escape** |
> | Leftover data from previous VM/container tenant | **Resource reuse** |
> | Observing timing or cache behavior to extract crypto keys | **Side-channel attack** |
> | Forcing TLS 1.0 instead of TLS 1.3, POODLE | **Downgrade attack** |
> | Two inputs with the same hash output, MD5 weak | **Collision attack** |
> | Probability-based hash attack, birthday paradox | **Birthday attack** |
> | No patch exists yet, vendor unaware | **Zero-day** |
> | App installed from outside the official store | **Sideloading** |
> | Root access by removing OS restrictions | **Jailbreaking / Rooting** |
>
> - Downgrade vs on-path: downgrade manipulates protocol negotiation. On-path attack (MitM) intercepts content. Downgrade is often a prerequisite for a full on-path attack.
> - Collision vs birthday: a collision attack finds two specific inputs that collide. A birthday attack uses probability to find any collision faster than brute force.

---

## 30. Indicators of Malicious Activity

### Physical Attacks

| Term | What It Is |
|------|-----------|
| **Brute force (physical)** | Physically forcing entry — breaking locks, tailgating, ramming doors. No technical skill required. Bypasses logical controls entirely. |
| **RFID cloning** | Capturing RFID (Radio-Frequency Identification) signal from an access badge and copying it to a blank card. Attacker gains physical access using a cloned badge. |
| **Environmental attacks** | Targeting physical infrastructure: cutting power, manipulating temperature (data center cooling), flooding, or EMP (Electromagnetic Pulse) to destroy or disrupt systems. |

### Network Attacks

| Term | What It Is |
|------|-----------|
| **Amplified DDoS** | Attacker sends small requests to a third-party server that responds with a much larger reply — directed at the victim. DNS (Domain Name System) amplification: small query, large response. |
| **Reflected DDoS** | Spoofs victim's IP address in requests to legitimate servers. Servers send their responses to the victim, flooding it. Attacker never communicates with victim directly. |
| **DNS poisoning** | Corrupting a DNS (Domain Name System) server's cache to map a legitimate domain to a malicious IP. Victims are redirected without knowing. Also called DNS cache poisoning. |
| **DNS spoofing** | Broadly synonymous with DNS poisoning. Sometimes used to mean intercepting DNS queries in transit (on-path). |
| **DNS tunneling** | Encodes non-DNS data (C2 commands, exfiltrated data) inside DNS queries and responses. Bypasses firewalls that allow DNS. Hard to detect without DNS traffic analysis. |
| **Credential replay** | Capturing valid authentication credentials or tokens and retransmitting them to authenticate as the victim. Differs from brute force — no cracking needed. Countered by session tokens with short expiry and nonces. |
| **Protocol abuse** | Using legitimate protocols (HTTP, DNS, ICMP) for malicious purposes — C2 channels, data exfiltration, tunneling. Difficult to block without inspecting traffic content. |

### Application Attacks

| Term | What It Is |
|------|-----------|
| **Replay attack** | Capturing a valid data transmission (authentication request, session token) and retransmitting it to gain unauthorized access. Network-level version of credential replay. Countered by timestamps, nonces, and sequence numbers. |
| **Privilege escalation** | Gaining higher-level permissions than originally authorized. Vertical: user → admin. Horizontal: user → different user at same level. Exploits OS/application flaws or misconfigurations. |
| **Directory traversal** | Using `../` sequences in file paths to navigate outside the intended directory and access restricted files (e.g., `../../etc/passwd`). Related to LFI (Local File Inclusion) but specifically about path manipulation. |

### Behavioral Indicators of Malicious Activity

| Indicator | What It Signals |
|-----------|----------------|
| **Account lockout** | Multiple failed login attempts. May indicate password spraying or brute force against a specific account. |
| **Concurrent sessions** | Same account logged in from multiple geographic locations simultaneously. Often indicates credential theft or account sharing. |
| **Blocked content** | Security controls blocking unusual destinations or content categories — may indicate malware attempting C2 (Command and Control) communication. |
| **Impossible travel** | Account login from two geographically distant locations within a timeframe physically impossible to travel between. Strong indicator of credential compromise. |
| **Resource consumption** | Unusual CPU, memory, disk I/O, or bandwidth spike. May indicate cryptomining malware, data exfiltration, or ransomware encryption activity. |
| **Resource inaccessibility** | Systems or files suddenly unavailable. May indicate ransomware encrypting data, DoS (Denial of Service) attack, or destructive malware. |
| **Out-of-cycle logging** | Log entries appearing at unexpected times (3 AM, weekends) when normal users aren't active. May indicate automated attacker activity or insider misuse. |
| **Missing logs** | Gaps in log files or logs deleted. Common attacker anti-forensics behavior. Log deletion is a major red flag and should trigger immediate incident response. |
| **Published/documented indicators** | Threat intelligence feeds (IoC (Indicator of Compromise) databases, STIX (Structured Threat Information Expression)/TAXII (Trusted Automated Exchange of Intelligence Information), vendor bulletins) provide known-bad IPs, domains, file hashes. Matching these confirms compromise. |

> **DDoS Type Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Small request to third-party server generating large response directed at victim | **Amplified DDoS** |
> | Victim's spoofed IP receives responses from innocent third-party servers | **Reflected DDoS** |
> | Massive volume from many sources, no amplification mechanism | **Volumetric DDoS** |
>
> - Amplified and reflected often occur together (amplified reflection attack).
> - DNS amplification is the most common example: 1 query → 50x-100x response directed at victim.

> **Behavioral Indicator Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Login from New York at 8 AM, Tokyo at 9 AM | **Impossible travel** |
> | Same account active from three different IPs simultaneously | **Concurrent sessions** |
> | CPU at 100%, unusual outbound bandwidth, no user activity | **Resource consumption (cryptominer/exfiltration)** |
> | Log files empty or timestamps missing | **Missing logs (anti-forensics)** |
> | Activity at 3 AM on a weekend, no employees in | **Out-of-cycle logging** |
> | Files become encrypted and unreadable | **Resource inaccessibility (ransomware)** |

---

## 31. Mitigation Techniques Expanded

### Application Control

| Term | What It Is |
|------|-----------|
| **Application allow list** | Only pre-approved applications are permitted to execute. Everything else is blocked by default. Most restrictive, highest protection. Prevents unknown malware and unauthorized software. |
| **Application block list** | Known-bad applications are blocked. Everything else is allowed. Easier to manage but weaker — only stops known threats. |

### System and Network Mitigation

| Term | What It Is |
|------|-----------|
| **Isolation** | Separating a compromised, untrusted, or sensitive system from the rest of the network. Broader than IR (Incident Response) containment — includes network segmentation, air-gapping, sandbox isolation of suspicious files. |
| **Patching** | Applying vendor-released fixes for known vulnerabilities. Patch management process: inventory → test in staging → deploy → verify → document. Emergency patches (critical CVE) bypass normal schedule. |
| **Decommissioning** | Properly retiring end-of-life systems to eliminate attack surface. Includes: data wiping, certificate revocation, removing from network, updating asset inventory. Reduces exposure from unsupported systems. |
| **Configuration enforcement** | Continuously verifying and correcting system configurations against a known-good baseline. SCAP (Security Content Automation Protocol)/XCCDF (Extensible Configuration Checklist Description Format) benchmarks (CIS). Prevents configuration drift. |

### Host Hardening

| Term | What It Is |
|------|-----------|
| **Host-based firewall** | Firewall running on an individual endpoint (not a network device). Controls inbound/outbound traffic per host. Protects even when on a trusted internal network. Windows Defender Firewall, iptables. |
| **Host-based IPS** | IPS (Intrusion Prevention System) running as a software agent on an endpoint. Detects and blocks malicious behavior at the host level. Part of EDR (Endpoint Detection and Response) suites. |
| **Disabling ports/protocols** | Closing unnecessary network ports and disabling unused protocols (Telnet, FTP, SMBv1). Reduces attack surface by eliminating listening services that serve no business purpose. |
| **Default password changes** | Changing manufacturer-set credentials on all devices before deployment. Routers, switches, IoT (Internet of Things), servers. Default creds are publicly documented and scanned for by attackers. |
| **Removal of unnecessary software** | Uninstalling applications, services, and features not required for the system's function. Reduces attack surface and patch burden. Principle: minimum necessary software. |

> **Mitigation Technique Decision Rules:**
>
> | If the question asks how to... | Answer |
> |---|---|
> | Prevent unauthorized software from running | **Application allow list** |
> | Block known-bad applications | **Application block list** |
> | Protect an endpoint even inside the trusted network | **Host-based firewall** |
> | Stop attacks at the host level automatically | **Host-based IPS** |
> | Permanently reduce attack surface of legacy systems | **Decommissioning** |
> | Ensure configs match security baseline over time | **Configuration enforcement** |
> | Reduce attack surface from unused services | **Disabling ports/protocols + removing unnecessary software** |
>
> - Allow list vs block list: allow list is stronger but operationally harder. Pick allow list for high-security environments. Pick block list when you can't enumerate all legitimate software.
> - Decommissioning vs patching: patch if supported, decommission if end-of-life with no patch path.
> - Host-based firewall vs network IPS: host-based firewall controls traffic per endpoint. Network IPS sits inline on the network and protects all devices behind it.

---

## 32. Email Security

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **SPF** | Sender Policy Framework | DNS TXT record listing IP addresses authorized to send email for a domain. Validates the envelope sender. |
| **DKIM** | DomainKeys Identified Mail | Adds a cryptographic signature to email headers. Receiving server checks against sender's public DNS key to confirm message integrity. |
| **DMARC** | Domain-based Message Authentication, Reporting, and Conformance | Policy layer built on SPF + DKIM. Tells receivers what to do on auth failure (none / quarantine / reject) and enables aggregate reporting. |
| **Email gateway** | Secure Email Gateway | Inline appliance or cloud service that filters inbound/outbound email for spam, malware, and phishing before delivery. |

> **SPF vs DKIM vs DMARC — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | DNS record listing authorized mail servers, envelope sender, IP list | **SPF** |
> | Cryptographic signature on email headers, message integrity, tamper detection | **DKIM** |
> | Policy for what to do on SPF/DKIM failure, quarantine, reject, reporting | **DMARC** |
> | Filters spam/malware/phishing before it reaches the inbox | **Email gateway** |
>
> - SPF says "only these IPs may send for my domain." DKIM says "I signed this message, check my DNS for the key." DMARC says "if SPF or DKIM fail, do THIS — and send me a report."
> - SPF and DKIM each solve part of the problem. DMARC requires both and enforces consequences for failure.
> - You can have SPF pass and DKIM pass yet still fail DMARC if the "From" header domain doesn't align.

---

## 33. Asset Management

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Acquisition/procurement** | Secure Procurement | Vetting vendors, verifying supply chain integrity, and establishing security requirements before purchasing hardware or software. |
| **Asset tagging** | Asset Tagging | Attaching unique identifiers (barcodes, RFID, QR) to hardware assets for inventory and tracking. |
| **CMDB** | Configuration Management Database | Central repository tracking all IT assets, their configurations, and relationships. The authoritative asset inventory. |
| **Lifecycle tracking** | Asset Lifecycle Management | Monitoring assets from acquisition through deployment, maintenance, and disposal. |
| **Data sanitization** | Data Sanitization | Removing data from a device so it cannot be recovered before disposal or reuse. |
| **Overwrite/wipe** | Overwrite (Software Wipe) | Writes patterns of data over all storage sectors. Effective for functioning drives. |
| **Degaussing** | Degaussing | Applies a strong magnetic field to destroy data on magnetic media (HDDs, tapes). Renders media unusable. |
| **Cryptographic erase** | Cryptographic Erase | Deletes the encryption key for a self-encrypting drive. All data becomes unrecoverable ciphertext. Fast. |
| **Physical destruction** | Physical Destruction | Shredding, pulverizing, or incinerating media. The only guaranteed method. Used for SSDs and sensitive data. |
| **Certificate of destruction** | Certificate of Destruction | Document from a certified vendor confirming media was destroyed. Required for compliance and audit. |
| **Data retention policy** | Data Retention Policy | Defines how long data must be kept before destruction. Driven by regulations (e.g., HIPAA = 6 years). |
| **Legal hold** | Legal Hold | Suspends all data retention schedules and destruction. Overrides policy when litigation is anticipated. |

> **Sanitization Method Decision Rules:**
>
> | Scenario | Method |
> |---|---|
> | Functioning HDD, reuse within org | **Overwrite/wipe** |
> | Functioning HDD, transfer or disposal, no reuse of media needed | **Degaussing** (destroys media too) |
> | Self-encrypting drive (SED/SSD), fast, cryptographically secure | **Cryptographic erase** |
> | SSDs, NVMe, flash media with sensitive data | **Physical destruction** (overwrite not reliable on SSDs) |
> | Maximum assurance, classified, top secret | **Physical destruction** |
>
> - Degaussing does NOT work on SSDs or optical media. Only magnetic media.
> - Cryptographic erase is only valid if the drive was encrypted from day one. Post-hoc encryption doesn't retroactively protect old data.
> - Overwrite is NOT reliable for SSDs due to wear-leveling — data may persist in remapped sectors.

---

## 34. Common Ports and Secure Protocols

| Service | Insecure Port/Protocol | Secure Replacement | Port |
|---|---|---|---|
| **FTP** (File Transfer Protocol) | 21 | **SFTP** (SSH File Transfer Protocol) | 22 |
| **FTP** (File Transfer Protocol) | 21 | **FTPS** (FTP Secure / FTP over TLS) | 990 |
| **SSH** (Secure Shell) | — | **SSH** (already secure) | 22 |
| **Telnet** | 23 | **SSH** (Secure Shell) | 22 |
| **SMTP** (Simple Mail Transfer Protocol) | 25 | **SMTPS** / submission | 587 |
| **DNS** (Domain Name System) | 53 | **DoT** (DNS over TLS) / **DoH** (DNS over HTTPS) | 853 / 443 |
| **HTTP** (Hypertext Transfer Protocol) | 80 | **HTTPS** (HTTP Secure) | 443 |
| **POP3** (Post Office Protocol 3) | 110 | **POP3S** | 995 |
| **IMAP** (Internet Message Access Protocol) | 143 | **IMAPS** | 993 |
| **SNMP** (Simple Network Management Protocol) | 161 (queries) / 162 (traps) | SNMPv3 (encryption + auth) | 161/162 |
| **LDAP** (Lightweight Directory Access Protocol) | 389 | **LDAPS** | 636 |
| **RDP** (Remote Desktop Protocol) | 3389 | Use VPN + RDP or RD Gateway | 3389 |
| **Syslog** | 514 (UDP) | Syslog over TLS | 6514 |
| **Kerberos** | — | (already secure, ticket-based) | 88 |
| **RADIUS** (Remote Authentication Dial-In User Service) | — | 1812 (auth), 1813 (accounting) | 1812/1813 |
| **TACACS+** (Terminal Access Controller Access-Control System Plus) | — | TCP, full payload encryption | 49 |
| **NetBIOS** | 137–139 | Replace with DNS + SMB over TCP | — |
| **SMB** (Server Message Block) | 445 | SMB 3.x with encryption | 445 |
| **SQL Server** | — | 1433 (firewall-restrict) | 1433 |
| **MySQL** | — | 3306 (firewall-restrict) | 3306 |

> **Insecure → Secure Replacement Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Replace Telnet for remote admin | **SSH port 22** |
> | Replace FTP, keep same protocol family, add TLS wrapper | **FTPS port 990** |
> | Replace FTP, use SSH subsystem | **SFTP port 22** |
> | Replace HTTP | **HTTPS port 443** |
> | Replace POP3 | **POP3S port 995** |
> | Replace IMAP | **IMAPS port 993** |
> | Replace LDAP | **LDAPS port 636** |
> | Replace SMTP for sending | **SMTPS port 587** |
>
> - The pattern: add "S" (for Secure/SSL/TLS) and the port often changes. SFTP is the exception — it's SSH-based, not FTP+TLS.
> - SFTP (port 22) is NOT the same as FTPS (port 990). SFTP is SSH-subsystem. FTPS is FTP + TLS.
> - SNMPv1/v2 send community strings in cleartext. SNMPv3 adds authentication and encryption. Same port, different version.

---

## 35. Mobile Device Management

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **MDM** | Mobile Device Management | Centrally manages and enforces policy on mobile devices. |
| **Remote wipe** | Remote Wipe | Erases all data on a lost or stolen device via MDM command. |
| **Geofencing** | Geofencing | MDM policy triggered by device entering or leaving a geographic boundary. |
| **Containerization** | Mobile Containerization | Separates corporate apps/data from personal apps/data in an isolated encrypted container. |
| **BYOD** | Bring Your Own Device | Employee uses personally owned device for work. Org has limited control. |
| **COPE** | Corporate-Owned, Personally Enabled | Org owns the device, allows personal use. Full MDM control. |
| **CYOD** | Choose Your Own Device | Employee selects from an approved list of devices. Org owns or co-manages. |
| **Corporate-owned** | Corporate-Owned Only | Org owns and controls device, no personal use intended. Maximum control. |

> **MDM Capabilities Quick Reference:**
>
> | Capability | What It Enforces |
> |---|---|
> | Remote wipe | Erase on loss/theft |
> | Screen lock enforcement | PIN/biometric required |
> | Encryption enforcement | Storage must be encrypted |
> | App management (whitelist/blacklist) | Approved apps only |
> | Camera disable | Block camera in sensitive areas |
> | Geofencing | Restrict use by location |
> | Containerization | Separate work/personal data |

> **Deployment Model Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Employee's own device, partial org control, MDM limited | **BYOD** |
> | Org owns device, allows personal use, full MDM control | **COPE** |
> | Employee picks from approved options, org manages | **CYOD** |
> | Org owns, work-only, maximum control | **Corporate-owned** |
>
> - BYOD = least org control, lowest cost, highest risk. Corporate-owned = most org control, highest cost, lowest risk.
> - COPE = full control with personal use perk. Most common enterprise model.
> - The key distinguishing question: "Who owns the device?" Personal = BYOD. Org = COPE or Corporate-owned.

---

## 36. Automation and Orchestration

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Automation** | Security Automation | Using scripts, tools, or platforms to perform repetitive security tasks without manual intervention. |
| **Orchestration** | Security Orchestration | Coordinating multiple automated tools and systems to execute a multi-step workflow. |
| **Guard rails** | Automated Guard Rails | Policy-as-code enforcement that prevents misconfiguration or policy violations before they happen. |
| **Runbook** | Runbook | Step-by-step automated procedure for a specific task (e.g., disable compromised account, create firewall rule). |
| **Playbook** | Security Playbook | Orchestrated workflow for a specific incident type. Coordinates tools automatically. Used in SOAR. |

> **Automation Use Cases:**
>
> | Use Case | What It Does |
> |---|---|
> | User provisioning / deprovisioning | Auto-create or disable accounts when triggered by HR system |
> | Resource provisioning | Spin up/tear down cloud resources via IaC on demand |
> | Guard rails | Block deployment of non-compliant infrastructure (e.g., unencrypted S3 buckets) |
> | Security group management | Auto-update firewall/cloud security group rules based on policy |
> | Ticket creation | Auto-open incident ticket when alert fires |
> | Escalation | Auto-escalate unacknowledged alerts to on-call engineer |
> | Enabling/disabling services and access | Lock account on detection of compromise without human delay |
> | CI/CD security testing | Run SAST/DAST/SCA scans automatically in the pipeline |
> | API integrations | Connect disparate tools (SIEM → ticketing → AD → firewall) |

> **Benefits of Automation and Orchestration:**
>
> | Benefit | Why It Matters |
> |---|---|
> | Efficiency / time saving | Removes manual, repetitive work from analyst load |
> | Enforcing baselines | Consistent policy application — no human variance |
> | Standard infrastructure configs | Every deployment uses the same hardened template |
> | Scaling securely | New resources provisioned with security built in, no manual setup |
> | Reaction time | Response in seconds vs. hours for human-driven processes |
> | Workforce multiplier | One analyst can manage far more alerts with automation support |
> | Employee retention | Reduces burnout from low-value repetitive tasks |

### Other Considerations

| Consideration | What It Means |
|---------------|--------------|
| **Complexity** | Automation adds system dependencies. More integration points = more potential failure modes. Keep automations simple and well-documented. |
| **Cost** | Automation tools (SOAR platforms, IaC tools, custom scripts) require licensing, development, and maintenance investment. |
| **Single point of failure** | Over-reliance on one automation platform means if it goes down, all automated workflows stop. Design redundancy. |
| **Technical debt** | Hastily built automations accumulate technical debt. Scripts break when APIs change. Regular maintenance required. |
| **Ongoing supportability** | Automated systems need staff who understand them. If the person who built the automation leaves, can others maintain it? |

> **SOAR vs Automation vs Orchestration:**
>
> - Automation = a single tool does a task automatically.
> - Orchestration = coordinating multiple tools in a sequence.
> - SOAR (Security Orchestration, Automation, and Response) = platform that does both, with playbooks, for IR workflows.
> - "SOAR" is the specific product category. "Automation and orchestration" is the broader capability they provide.

---

## 37. Investigation Data Sources

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Firewall logs** | Firewall Logs | Record allowed/denied connection attempts (source/dest IP, port, protocol). First stop for network investigation. |
| **Application logs** | Application Logs | Application-generated records of events, errors, and user actions. Captures app-layer behavior. |
| **Endpoint logs** | Endpoint Logs | Activity logs from individual hosts (process execution, file access, registry changes). EDR source. |
| **Windows Event Log** | Windows Event Log | Windows OS audit log. Key event IDs: 4624 (logon success), 4625 (logon failure), 4688 (process created), 4648 (explicit credential use). |
| **Syslog** | System Log | Unix/Linux standard logging protocol. Sends log data to a central log server (port 514/UDP or 6514/TLS). |
| **journald** | systemd Journal Daemon | Modern Linux log manager (part of systemd). Structured binary logs, queried with `journalctl`. |
| **IPS/IDS logs** | IPS/IDS Logs | Alerts on detected attack signatures and anomalies. Contains signature names, severity, source/dest. |
| **Network logs** | Network Logs | Traffic metadata from routers, switches, proxies. Includes flow records and connection attempts. |
| **pcap** | Packet Capture | Full packet content captured by tools like Wireshark or tcpdump. Enables deep traffic inspection. |
| **NetFlow** | NetFlow | Network traffic metadata: source/dest IP, ports, protocol, bytes, duration. Flow summary — not full packet content. |
| **sFlow** | Sampled Flow | Like NetFlow but uses statistical sampling. Lower overhead, less granular. |
| **IPFIX** | IP Flow Information Export | IETF standard version of NetFlow. The open-standard successor. |
| **SNMP traps** | Simple Network Management Protocol Traps | Devices push unsolicited alerts to the management station when a threshold is breached. |
| **Email headers** | Email Metadata | Reveal routing path, originating IP, timestamps, authentication results (SPF/DKIM/DMARC). |
| **File metadata** | File Properties | Timestamps (created/modified/accessed), author, file size, location. Used in forensics. |
| **Vulnerability scan results** | Vulnerability Scan Output | Report of identified vulnerabilities per host, with CVE IDs and severity. Baseline for remediation. |
| **Dashboard** | Security Dashboard | Visual aggregation of metrics and alerts. Real-time status view from SIEM or monitoring platform. |

> **Log Source Decision Rules:**
>
> | Investigation Scenario | Best Source |
> |---|---|
> | "Who logged in to what server and when?" | **Windows Event Log** (Event ID 4624) or **endpoint logs** |
> | "What traffic passed through the firewall?" | **Firewall logs** |
> | "Was there an attack against the web server?" | **Application logs** + **WAF logs** |
> | "What is the network traffic pattern between these hosts?" | **NetFlow / IPFIX** |
> | "What exactly was in the malicious packet?" | **pcap / Wireshark** |
> | "Did any network device alert on an attack?" | **IPS/IDS logs** |
> | "Which devices are sending SNMP alerts?" | **SNMP traps** |
> | "Where did this email really come from?" | **Email headers** |
>
> - NetFlow = flow metadata (who talked to whom). pcap = full packet content (what they said). NetFlow is fast to search; pcap is the full record.
> - SNMP traps are PUSH (device notifies manager). SNMP polling is PULL (manager asks device). Traps are for threshold alerts.
> - Syslog is the transport. The application log is the content. They're different layers.

---

## 38. Web Filtering

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Agent-based filtering** | Endpoint Web Filtering Agent | Software installed on the endpoint that filters web traffic locally, regardless of network location. Effective for remote/roaming users. |
| **Centralized proxy** | Centralized Web Proxy | All web traffic routes through a proxy server for inspection, filtering, and logging. Single enforcement point for on-prem users. |
| **URL scanning** | URL Reputation Scanning | Checks requested URLs against threat intelligence databases to block known-malicious addresses. |
| **Content categorization** | Content Categorization | Classifies websites by type (social media, gambling, adult, malware) to apply category-based block policies. |
| **Block rules** | Block Rules | Administrator-defined allow/deny rules for specific domains, URLs, or categories. |
| **Reputation-based filtering** | Reputation-Based Filtering | Scores sites based on historical behavior, domain age, and threat history. Blocks low-reputation sites. |
| **DNS filtering** | DNS Filtering | Blocks resolution of known-bad domain names at the DNS layer. Prevents connection before it starts. |

> **Web Filtering Method Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Remote/roaming users, works off-network, software on device | **Agent-based filtering** |
> | All traffic routes through one point, on-prem, central logging | **Centralized proxy** |
> | Blocks domains before DNS resolves them, simplest enforcement | **DNS filtering** |
> | Blocks by site reputation score, threat history, domain age | **Reputation-based filtering** |
> | Blocks entire category (social media, gambling) | **Content categorization + block rules** |
>
> - Agent-based works when the device leaves the corporate network. Centralized proxy loses control when users go off-prem (unless combined with VPN).
> - DNS filtering is the fastest and cheapest to implement but only blocks at the domain level — not specific URLs or page content.
> - SWG (Secure Web Gateway) is a product that combines centralized proxy + URL scanning + content categorization + reputation filtering in one solution.

---

## 39. Vulnerability Management Expanded

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **White box pen test** | Known-Environment Penetration Test | Tester has full knowledge of the environment (architecture, source code, credentials). SY0-801 term: "known environment." |
| **Gray box pen test** | Partially Known Environment Penetration Test | Tester has partial knowledge (e.g., knows IP ranges, not internal architecture). SY0-801 term: "partially known environment." |
| **Black box pen test** | Unknown-Environment Penetration Test | Tester has no prior knowledge. Simulates external attacker. SY0-801 term: "unknown environment." |
| **Bug bounty** | Bug Bounty Program | Organization pays external researchers for responsibly disclosing security vulnerabilities. Crowd-sourced security testing. |
| **True positive** | True Positive (TP) | Scanner reports a vulnerability that actually exists. Correct detection. |
| **False positive** | False Positive (FP) | Scanner reports a vulnerability that does NOT exist. Alert fatigue; requires tuning. |
| **True negative** | True Negative (TN) | Scanner reports no vulnerability, and none exists. Correct non-detection. |
| **False negative** | False Negative (FN) | Scanner misses a vulnerability that actually exists. Most dangerous — undetected risk. |
| **Compensating control** | Compensating Control | Alternative security measure used when the primary control cannot be applied (e.g., legacy system can't be patched → network isolation). |
| **Exception** | Vulnerability Exception | Documented acknowledgment that a vulnerability will not be remediated, with justification and owner sign-off. Temporary. |
| **Exemption** | Vulnerability Exemption | Permanent or long-term acknowledgment that a system is excluded from a control requirement, with formal approval. |
| **Cyber insurance** | Cyber Liability Insurance | Transfers residual financial risk of a cyber incident to an insurer. Risk transference control. |
| **Rescanning** | Validation Rescan | Re-running the vulnerability scan after remediation to confirm the vulnerability is gone. |

> **Pen Test Environment Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Full knowledge — source code, architecture, credentials provided | **Known environment (white box)** |
> | Some information — IP ranges or user credentials, not full design | **Partially known environment (gray box)** |
> | No prior information — simulate external attacker from scratch | **Unknown environment (black box)** |
>
> - SY0-801 uses "known / partially known / unknown environment" — NOT "white/gray/black box." Know both; the exam uses the environment terms, and the old terms may appear as distractors.
> - Unknown environment (black box) = most realistic attacker simulation. Known environment (white box) = most thorough coverage.

> **Scan Result Interpretation:**
>
> | Result | Real Vuln? | Detected? | Impact |
> |---|---|---|---|
> | True Positive | YES | YES | Correct — act on it |
> | False Positive | NO | YES | Wasted effort — tune scanner |
> | True Negative | NO | NO | Correct — no action |
> | False Negative | YES | NO | DANGEROUS — missed risk |
>
> - False negatives are more dangerous than false positives. An undetected real vuln is an open door.

> **Remediation Options in Order of Preference:**
>
> 1. **Patch** — fix the vulnerability directly
> 2. **Compensating control** — mitigate risk when patching isn't possible
> 3. **Exception/Exemption** — document accepted risk, formal approval required
> 4. **Cyber insurance** — transfer residual financial risk

---

## 40. Incident Response Expanded

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Tabletop exercise** | Tabletop Exercise | Discussion-based IR rehearsal. No systems touched. Team talks through response to a scenario. Tests plans and communication. |
| **Simulation** | IR Simulation | Hands-on exercise using real or realistic systems. Simulates an actual incident to test technical response capability. |
| **Root cause analysis** | Root Cause Analysis (RCA) | Post-incident investigation to determine the underlying reason the incident occurred, not just what happened. Feeds lessons learned. |
| **Internal reporting** | Internal Incident Reporting | Notifying management, legal counsel, HR, and other internal stakeholders per the IR plan. |
| **External reporting** | External Incident Reporting | Mandatory notification to regulators, law enforcement, affected individuals, or media depending on breach type and jurisdiction. |
| **Breach notification** | Breach Notification | Legal requirement to notify affected parties after a data breach. GDPR: 72 hours. HIPAA: 60 days. |
| **Stakeholder management** | Stakeholder Management | Coordinating communication to internal and external parties throughout an incident. Manages expectations and legal obligations. |

> **Training Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Discussion-based, no real systems, talk through the scenario, test the plan | **Tabletop exercise** |
> | Hands-on, real or realistic environment, technical practice | **Simulation** |
> | Determine why the incident happened, prevent recurrence | **Root cause analysis** |
>
> - Tabletop = cheapest, most common, tests communication and process. No technical execution.
> - Simulation = tests actual technical capability. More expensive, requires preparation.
> - RCA is a post-incident activity, not a training type — but it's tested in the 4.7 objective.

> **External Reporting Triggers:**
>
> | Situation | Who to Notify |
> |---|---|
> | PII or PHI breach | Affected individuals + regulators (HHS for HIPAA, DPA for GDPR) |
> | Criminal activity (ransomware, fraud) | Law enforcement (FBI, CISA) |
> | Publicly traded company breach | SEC (Securities and Exchange Commission), shareholders |
> | Critical infrastructure attack | CISA (Cybersecurity and Infrastructure Security Agency) |
> | Media inquiry | Communications team, then media (controlled disclosure) |

---

## 41. Monitoring Activities Expanded

| Acronym/Term | Full Name | What It Does |
|---|---|---|
| **Alert tuning** | Alert Tuning | Adjusting alert thresholds, filters, and rules to reduce false positives without increasing false negatives. Ongoing process. |
| **Quarantine** | Security Quarantine | Isolating a suspicious file, email, or system from the rest of the environment pending investigation. |
| **Archiving** | Log Archiving | Long-term storage of logs for compliance, forensics, and historical analysis. Retention period driven by regulation. |
| **Signature-based AV** | Signature-Based Antivirus | Compares files against a database of known malware signatures. Fast but blind to new/unknown threats. |
| **Heuristic AV** | Heuristic Antivirus | Analyzes code structure and behavior patterns to detect malware without a known signature. Catches variants. |
| **Behavioral AV** | Behavioral Antivirus | Monitors running processes for malicious actions (file encryption, registry modification, network scanning). Catches zero-days in action. |
| **Scheduled reports** | Scheduled Security Reports | Pre-configured reports generated at regular intervals (daily/weekly/monthly) for management and compliance. |
| **Ad-hoc reports** | Ad-Hoc Reports | On-demand reports generated in response to a specific question or incident. |
| **Compliance reporting** | Compliance Reporting | Reports demonstrating adherence to regulatory requirements (PCI DSS quarterly scans, SOX controls). |

> **Antivirus Detection Method Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Known malware, hash match, signature database | **Signature-based** |
> | No known signature, code analysis, detects variants | **Heuristic** |
> | Monitors running process behavior, catches zero-days in action | **Behavioral** |
>
> - Signature-based is fastest but misses new threats (zero-days, polymorphic malware).
> - Behavioral detection has the highest false positive rate but is best for unknown threats.
> - Modern AV combines all three layers.

> **Alert Tuning Goal:**
>
> - Reduce false positives → raise threshold or add exceptions → risk: may increase false negatives
> - Reduce false negatives → lower threshold → risk: may increase false positives
> - The goal is balance: catch real threats without drowning analysts in noise
> - Document all tuning changes — untuned alerts are a compliance finding in many frameworks

---

## 42. Security Governance

### Document Hierarchy

| Term | What It Is |
|------|-----------|
| **Policy** | Mandatory, high-level statements of organizational intent. Senior leadership sets these. Non-compliance has consequences. (e.g., "All sensitive data must be encrypted.") |
| **Standard** | Specific, mandatory requirements for implementing a policy. Defines HOW policy is met with measurable criteria. (e.g., "AES-256 must be used for data at rest.") |
| **Procedure** | Step-by-step instructions for completing a specific task. Mandatory, operational. (e.g., "How to grant a new employee network access.") |
| **Guideline** | Recommendations and best practices. NOT mandatory — users may use judgment to deviate. (e.g., "It is recommended to use a password manager.") |

> **Policy vs Standard vs Procedure vs Guideline — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | "Mandatory," "organizational intent," "senior leadership," high-level "must" statement | **Policy** |
> | Specific requirements, measurable criteria, "how the policy is implemented," technical specs | **Standard** |
> | Step-by-step, "how to," operational instructions, checklist | **Procedure** |
> | "Recommended," "best practice," optional, "should" not "must" | **Guideline** |
>
> - Policies and standards are BOTH mandatory. Guidelines are NEVER mandatory.
> - Hierarchy: Policies define the WHAT → Standards define the HOW (measurable) → Procedures define the STEPS → Guidelines offer suggestions.

### Key Policy Types

| Policy | What It Governs |
|--------|----------------|
| **Information security policy** | Overarching policy covering the organization's approach to protecting information assets. Parent document for all other security policies. |
| **Acceptable Use Policy (AUP)** | Defines permitted and prohibited use of organizational systems and resources. Signed during employee onboarding. |
| **Business continuity policy** | Mandates the organization maintain operations during disruption. Governs who authorizes the BCP (Business Continuity Plan) and triggers activation. |
| **Disaster recovery policy** | Mandates restoration of IT systems after disaster. Defines RTO (Recovery Time Objective) and RPO (Recovery Point Objective) thresholds. |
| **Incident response policy** | Establishes authority, escalation, and communication framework for handling security incidents. Who can declare an incident, who must be notified. |
| **SDLC (Software Development Lifecycle) policy** | Mandates security integration at each development phase. Includes secure coding standards, code review, and testing requirements. |
| **Change management policy** | Requires all changes to systems go through a formal approval process. Prevents unauthorized modifications. |

### Key Standards

| Standard Type | What It Specifies |
|---------------|------------------|
| **Password standards** | Minimum length, complexity requirements, password history (no reuse), maximum age/expiration, and lockout thresholds. |
| **Access control standards** | Which access control model applies to which systems, minimum privilege requirements, review frequency. |
| **Physical security standards** | Badge access requirements, visitor log procedures, surveillance coverage, mantrap deployment, clean desk policy. |
| **Encryption standards** | Which algorithms are approved (e.g., AES-256 for data at rest, TLS 1.2+ for data in transit), key length minimums. |

### Key Procedures

| Procedure | What It Covers |
|-----------|---------------|
| **Onboarding** | Steps for granting system access, issuing credentials, collecting signed AUP (Acceptable Use Policy), provisioning accounts when an employee joins. |
| **Offboarding** | Steps for revoking all access, disabling accounts, recovering equipment, and preserving data when an employee leaves. |
| **Change management procedure** | Formal steps: submit change request → CAB (Change Advisory Board) review → approval → scheduled maintenance window → implement → test → document. Includes rollback plan. |
| **Playbook** | Step-by-step IR (Incident Response) procedure for a specific threat scenario. Operationalizes the incident response policy. |

### External Considerations

| Category | Examples | Impact on Governance |
|----------|----------|---------------------|
| **Regulatory** | GDPR (General Data Protection Regulation), HIPAA (Health Insurance Portability and Accountability Act), PCI DSS (Payment Card Industry Data Security Standard), SOX (Sarbanes-Oxley Act) | Mandatory compliance. Non-compliance = fines, sanctions. |
| **Legal** | Jurisdiction-specific laws, e-discovery requirements, legal hold obligations, liability standards | Legal hold must suspend normal data retention. Governs evidence preservation. |
| **Industry** | Sector-specific standards (e.g., NERC CIP (North American Electric Reliability Corporation Critical Infrastructure Protection) for power, SWIFT CSP (Customer Security Programme) for banking) | Often voluntary but become mandatory for market access. |
| **Local/regional** | State-level laws (e.g., CCPA — California Consumer Privacy Act), regional frameworks | May be more restrictive than national law. |
| **National** | Country-level laws (US FISMA — Federal Information Security Management Act, UK Cyber Essentials) | Jurisdiction determines which laws apply. |
| **Global** | Multi-national obligations, import/export controls (EAR — Export Administration Regulations, ITAR — International Traffic in Arms Regulations) | Products, software, and crypto algorithms may have export restrictions. |

### Policy Monitoring and Revision

| Concept | What It Means |
|---------|--------------|
| **Policy lifecycle** | Policies are created, approved, published, maintained, reviewed, revised, and retired — they are not static documents. |
| **Periodic review** | Policies should be reviewed on a scheduled cadence (commonly annually) to verify they remain accurate and relevant. |
| **Revision triggers** | Events that prompt out-of-cycle policy updates: new regulations, security incidents, technology changes, audit findings, organizational restructuring. |

### Governance Structures

| Structure | What It Is |
|-----------|-----------|
| **Board of directors** | Highest governance body. Sets organizational risk appetite and holds executive leadership accountable for security posture. |
| **Security committee** | Cross-functional body (IT, legal, HR, business) that makes security decisions, reviews policy, and oversees risk. |
| **Government entities** | Regulatory bodies (e.g., SEC — Securities and Exchange Commission, FTC — Federal Trade Commission) that impose compliance obligations and enforcement. |
| **Centralized governance** | Single authority makes all security decisions. Consistent policy enforcement. Less flexible but easier to audit. |
| **Decentralized governance** | Business units make local security decisions within a broad framework. More flexible, harder to maintain consistency. |

---

## 43. Risk Management Expanded

### Risk Identification Methods

| Method | How It Works |
|--------|-------------|
| **Brainstorming** | Structured group sessions to enumerate potential threats. Leverages collective experience. |
| **Interviews** | Subject matter experts queried individually to identify risks specific to their area. |
| **Historical data** | Past incidents, near-misses, and industry data used to identify likely future risks. |
| **Threat modeling** | Systematic analysis of system design to identify attack surfaces and potential threats before implementation. |

### Risk Assessment Types

| Type | When Used |
|------|----------|
| **Ad hoc** | Triggered by a specific event, change, or concern. Unscheduled, reactive. (e.g., after a vendor breach announcement) |
| **Recurring** | Scheduled assessments at regular intervals (quarterly, annually). Ongoing program. |
| **One-time** | Single assessment for a specific project or acquisition. Not repeated. |
| **Continuous** | Real-time or near-real-time risk monitoring. Automated tooling. Reflects current state. |

### Risk Tracking Tools

| Tool | What It Is |
|------|-----------|
| **Risk register** | Document (or database) listing all identified risks, their likelihood, impact, risk owner, current controls, and mitigation status. The master inventory of organizational risk. |
| **Risk matrix** | Grid plotting likelihood on one axis and impact on the other. Each cell represents a risk level. Qualitative prioritization tool. |
| **Risk heat map** | Visual version of the risk matrix. Uses color coding (red/yellow/green) to show concentration of high-risk areas at a glance. |
| **KRI (Key Risk Indicator)** | Metric that signals rising risk BEFORE an incident occurs. Leading indicator. (e.g., patch rate below 90% = elevated breach risk) |

### Risk Appetite vs Risk Tolerance

| Concept | Definition |
|---------|-----------|
| **Risk appetite** | How much risk the organization WANTS to take to achieve its objectives. Strategic, set by leadership. "We are willing to accept X level of risk." |
| **Risk tolerance** | How much risk the organization CAN accept — the acceptable variation around risk appetite. Operational boundary. |
| **Risk threshold** | The specific point at which risk exceeds tolerance and requires escalation or action. |

> **Risk Appetite Postures — Decision Rules:**
>
> | Posture | Description | When Exam Uses It |
> |---------|-------------|------------------|
> | **Expansionary** | Aggressive growth orientation. Higher risk accepted for competitive advantage. Startups, high-growth companies. | "Prioritize innovation over security controls," "accept higher risk for market speed" |
> | **Conservative** | Risk-averse. Stability and compliance over growth. Prefers proven approaches, minimal risk. Banks, healthcare, government. | "Minimize exposure," "prefer lower risk even at cost of opportunity" |
> | **Neutral** | Balanced. Accepts moderate risk proportional to reward. Most enterprises. | "Balance risk and reward," "moderate risk acceptance" |

### Risk Management Strategies

| Strategy | What It Means | Example |
|----------|--------------|---------|
| **Transfer** | Shift financial impact to a third party. Does NOT eliminate the risk. | Cyber liability insurance, outsourcing to a vendor who accepts liability |
| **Accept** | Acknowledge the risk exists and choose to live with it. Must be documented. | Deciding not to patch an isolated legacy system after cost-benefit analysis |
| **Avoid** | Eliminate the activity that creates the risk entirely. | Canceling a project that introduces unacceptable risk |
| **Mitigate** | Reduce the likelihood or impact of the risk. Most common strategy. | Patching, adding MFA (Multi-Factor Authentication), implementing controls |

> **Exemption vs Exception:**
>
> | Term | What It Means |
> |------|--------------|
> | **Exception** | Temporary, conditional deviation from a policy. Time-limited, requires approval, must be documented. (e.g., "Legacy system cannot meet password complexity — exception approved for 90 days while migration occurs.") |
> | **Exemption** | Permanent exclusion from a policy requirement. Granted when a policy provision structurally cannot apply. Requires senior approval. |
>
> - Exception = temporary. Exemption = permanent.
> - Both require documentation and approval. Neither means "ignore the policy."

> **Risk Strategy Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Insurance, outsource liability, third party absorbs financial loss | **Transfer** |
> | "We acknowledge and document," cost exceeds benefit, residual risk | **Accept** |
> | "We will not perform this activity," eliminate the source | **Avoid** |
> | Add controls, patch, implement safeguards, reduce likelihood or impact | **Mitigate** |
>
> - Transfer does NOT remove the risk — it shifts the financial consequence.
> - Accept requires documentation. Never just "ignore it."

### Risk Reporting

| Concept | What It Involves |
|---------|----------------|
| **Risk reporting** | Communicating risk status to stakeholders. Internal: board, executive team, risk committee. External: regulators, auditors, investors (as required). |
| **Risk dashboard** | Visual summary of current risk posture against appetite/tolerance thresholds. |

---

## 44. Third-Party Risk Management Expanded

### Vendor Assessment Methods

| Method | What It Is |
|--------|-----------|
| **Penetration testing of vendor** | Org or authorized third party tests the vendor's systems for vulnerabilities. Requires explicit authorization and rules of engagement. |
| **Right-to-audit clause** | Contractual provision allowing the organization to audit the vendor's security controls at any time. Included in vendor contracts during negotiation. |
| **Evidence of internal audits** | Vendor provides results of their own internal audit program as proof of ongoing compliance. Self-reported. |
| **Independent assessments** | Third-party auditor (not the org, not the vendor) evaluates the vendor's controls. Most objective. SOC 2 (Service Organization Control Type 2) Type II is an example. |
| **Supply chain analysis** | Evaluating the security of the vendor's own suppliers and sub-processors — the full upstream chain, not just the vendor themselves. |
| **Security questionnaire** | Standardized set of questions sent to vendor to assess their security posture. SIG (Standardized Information Gathering) and CAIQ (Consensus Assessments Initiative Questionnaire) are common frameworks. |

### Rules of Engagement

| Concept | What It Covers |
|---------|---------------|
| **Rules of engagement** | Formal document defining the scope, boundaries, permitted activities, timing, and notification requirements for a security assessment. Signed before any testing begins. Protects both parties. |
| **Scope** | Which systems, networks, and applications are in-scope for testing. |
| **Authorized activities** | What the assessor is permitted to do (e.g., scanning, exploitation, social engineering — each explicitly authorized or excluded). |

### Vendor Monitoring

| Activity | What It Involves |
|----------|----------------|
| **Ongoing monitoring** | Continuous or periodic review of vendor security posture after contract award. Not a one-time assessment. |
| **Performance metrics** | Measuring vendor against SLA (Service Level Agreement) terms and security KPIs (Key Performance Indicators). |
| **Compliance verification** | Confirming vendor maintains required certifications and controls over time (e.g., annual SOC 2 reports). |

### Vendor Selection

| Activity | What It Involves |
|----------|----------------|
| **Due diligence** | Research conducted BEFORE selecting a vendor. Evaluating security posture, financial stability, reputation, and compliance status. |
| **Conflict of interest** | Ensuring vendor selection decisions are made objectively, without personal relationships or financial interests influencing the outcome. |
| **Minimum security requirements** | Baseline security controls a vendor MUST meet to be eligible for selection. Non-negotiable thresholds. |

### Supply Chain Risks

| Risk Category | Specific Threats |
|---------------|----------------|
| **Hardware providers** | Tampered or counterfeit components inserted during manufacturing or shipping. Malicious firmware pre-installed. Difficult to detect after deployment. |
| **Software providers** | Compromised software updates pushing malware to customers (e.g., SolarWinds-style supply chain attack). Malicious code in legitimate packages. |
| **Managed service providers (MSPs)** | MSP (Managed Service Provider) has broad access to client networks. Compromise of MSP infrastructure grants attacker access to all managed clients simultaneously. |

> **Vendor Assessment Method Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | "Contractual right to review vendor controls," negotiate into contract | **Right-to-audit clause** |
> | Org hires third party to test vendor's systems | **Penetration testing (of vendor)** |
> | Vendor submits their own audit findings | **Evidence of internal audits** |
> | Independent auditor evaluates vendor, SOC 2 Type II report | **Independent assessment** |
> | Standardized questionnaire, SIG, CAIQ | **Security questionnaire** |
> | Review of vendor's own upstream suppliers | **Supply chain analysis** |

---

## 45. Security Compliance

### Compliance Monitoring

| Concept | What It Means |
|---------|--------------|
| **Due diligence** | Research and investigation performed BEFORE a decision or action. Proactive. Identifying risks before entering a relationship. "We evaluated their security controls before signing the contract." |
| **Due care** | Ongoing responsibility and reasonable action AFTER a decision. Reactive maintenance. "We continue to monitor and enforce controls throughout the relationship." |
| **Attestation** | Formal written declaration that controls exist and function as described. Required by many compliance frameworks. Management signs off that they have reviewed and the statements are accurate. |
| **Acknowledgement** | User or employee confirms (typically in writing) they have read, understood, and agree to comply with a policy. AUP (Acceptable Use Policy) sign-off is a form of acknowledgement. |
| **Internal monitoring** | Organization monitors its own compliance posture through internal audits, self-assessments, and control testing. |
| **External monitoring** | Third parties (regulators, auditors, customers) monitor organization's compliance through audits, certifications, and reporting requirements. |
| **Compliance automation** | Use of tools to continuously check configurations, access controls, and policies against compliance requirements. Reduces manual audit burden. |

> **Due Diligence vs Due Care — Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | "Before selecting," "prior to signing," research phase, vendor evaluation | **Due diligence** |
> | "Ongoing," "after implementation," "continuing responsibility," "monitoring," "maintaining" | **Due care** |
>
> - Due diligence = BEFORE. Due care = AFTER and ONGOING.
> - Failing due diligence = negligence for not researching. Failing due care = negligence for not maintaining.

### Privacy Compliance

| Concept | What It Means |
|---------|--------------|
| **Data subject** | The individual whose personal data is being collected, processed, or stored. The person the data is ABOUT. GDPR (General Data Protection Regulation) gives data subjects rights over their own data. |
| **Data inventory** | A catalog of all personal data the organization collects, stores, and processes — what data, where it lives, how long it's kept, who has access. Foundation for compliance. |
| **Data retention** | Policies defining how long different categories of data are kept before secure deletion. Balances business need, legal requirement, and privacy obligation. |
| **Right to be forgotten** | GDPR (General Data Protection Regulation) right allowing data subjects to request deletion of their personal data when it is no longer necessary for its original purpose. Also called "right to erasure." |

### Compliance Reporting

| Type | What It Covers |
|------|---------------|
| **Internal reporting** | Reports to board, executive management, risk committee, and audit committee on compliance posture, control gaps, and remediation status. |
| **External reporting** | Reports to regulators, external auditors, customers (as required by contract), and the public (breach notifications). Driven by legal and regulatory obligations. |

### Consequences of Non-Compliance

| Consequence | Description |
|-------------|-------------|
| **Fines** | Financial penalties imposed by regulators. GDPR (General Data Protection Regulation): up to 4% of global annual revenue. PCI DSS (Payment Card Industry Data Security Standard): monthly fines. |
| **Sanctions** | Regulatory restrictions on business operations. May include bans on processing certain data types or operating in specific markets. |
| **Reputational damage** | Loss of customer trust, negative press coverage, and reduced market position following a public compliance failure or breach. |
| **Loss of license** | Revocation of the legal authority to operate in a regulated industry (e.g., financial services, healthcare). Severe — can end the business. |
| **Contractual impacts** | Breach of contract with customers, partners, or vendors who required compliance as a contract term. May result in contract termination or civil liability. |

---

## 46. Audits and Assessments

### Attestation

| Concept | What It Means |
|---------|--------------|
| **Attestation** | A formal declaration by management or a qualified auditor that controls exist, are properly designed, and operate effectively. Written sign-off. "We attest that our controls meet the stated requirements." |

### Internal Audits

| Type | What It Involves |
|------|----------------|
| **Compliance audit (internal)** | Internal team evaluates whether the organization is adhering to its own policies and applicable regulatory requirements. |
| **Audit committee** | Board-level or senior management committee that oversees the internal audit function, reviews findings, and ensures independence of auditors from the teams they audit. |
| **Self-assessment** | Business unit or system owner evaluates their own controls against a standard. Less rigorous than independent audit — more frequent, lower cost. Used as a control testing mechanism between full audits. |

### External Audits

| Type | What It Involves |
|------|----------------|
| **Regulatory audit** | Audit conducted by or required by a government regulator (e.g., HIPAA (Health Insurance Portability and Accountability Act) audit by HHS, PCI DSS (Payment Card Industry Data Security Standard) audit required by card brands). |
| **Examination** | Formal review by a regulatory body, often without advance notice. Common in financial services (bank examiners). More authoritative than an assessment. |
| **Assessment** | Evaluation of controls against a framework or standard, typically by an external party. May or may not result in a formal certification. Risk-focused. |
| **Independent third-party audit** | Audit performed by a qualified external firm with no relationship to the organization. Most credible form — no conflict of interest. SOC 2 (Service Organization Control Type 2) Type II is the most common example in security. |

### Penetration Testing

| Term | What It Means |
|------|--------------|
| **Physical penetration testing** | Attempts to gain unauthorized physical access to facilities — lock picking, tailgating, badge cloning, social engineering security personnel. Tests physical controls. |
| **Offensive (red team)** | Simulates real-world attacker behavior. Attempts to achieve a defined objective (e.g., access to sensitive data) using any available technique. Tests detection AND prevention. |
| **Defensive (blue team)** | Detects, responds to, and contains simulated attacks. Evaluates the effectiveness of monitoring, alerting, and IR (Incident Response) processes. |
| **Integrated (purple team)** | Red team and blue team work collaboratively in real time. Red team shares TTPs (Tactics, Techniques, and Procedures) as they execute; blue team improves detection simultaneously. Maximum learning. |
| **Known environment** | Tester is given full information: network diagrams, source code, credentials, system architecture. Formerly called "white box." Most thorough — no time wasted on reconnaissance. |
| **Partially known environment** | Tester is given limited information (e.g., IP range but no credentials, or some documentation). Formerly called "gray box." Balances realism with efficiency. |
| **Unknown environment** | Tester is given no information — starts from zero, just like an external attacker. Formerly called "black box." Most realistic simulation of external threat. |

> **SY0-801 Terminology Note:**
>
> - White box → **Known environment**
> - Gray box → **Partially known environment**
> - Black box → **Unknown environment**
>
> The exam uses these terms. Know both in case old terms appear in distractor options.

### Reconnaissance

| Type | What It Is |
|------|-----------|
| **Passive reconnaissance** | Gathering information about a target WITHOUT directly interacting with the target's systems. Uses OSINT (Open Source Intelligence): public records, WHOIS, job postings, social media, DNS lookups. Target never knows it happened. |
| **Active reconnaissance** | Directly probing or scanning the target's systems to gather information. Port scanning, banner grabbing, vulnerability scanning. Target systems log the activity. Noisier, detectable. |

> **Pen Test Type Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Simulate real attacker, achieve objective, test all defenses | **Red team (offensive)** |
> | Detect and respond to attack, test monitoring and alerting | **Blue team (defensive)** |
> | Red and blue collaborate, share TTPs in real time, maximize learning | **Purple team (integrated)** |
> | Full info: diagrams, source code, credentials provided to tester | **Known environment** |
> | Some info provided, limited scope | **Partially known environment** |
> | No info given, start from scratch like an external attacker | **Unknown environment** |
> | OSINT, public records, no target contact, target unaware | **Passive reconnaissance** |
> | Port scanning, probing, direct interaction with target systems | **Active reconnaissance** |
>
> - Active recon touches the target. Passive recon never does.
> - Red/blue/purple = WHO is doing the testing and HOW they collaborate. Known/unknown = HOW MUCH information the tester starts with. These are separate dimensions — a red team can operate in known or unknown environment.

---

## 47. Security Awareness Practices

### Phishing Campaigns

| Concept | What It Means |
|---------|--------------|
| **Simulated phishing campaign** | Organization sends fake phishing emails to employees to test susceptibility. Click rates and credential submission rates are tracked. Employees who fail receive immediate training. |
| **Click rate** | Percentage of employees who clicked a link in a simulated phishing email. Key metric for program effectiveness. |
| **Reporting rate** | Percentage of employees who reported the suspicious email to the security team. High reporting rate = healthy security culture. |
| **Responding to reported messages** | Defined process for employees to report suspicious emails (e.g., "Report Phishing" button). Security team reviews and escalates if legitimate threat. |
| **Recognizing a phishing attempt** | Training employees to identify phishing indicators: mismatched sender domains, urgent language, unexpected attachments, hover-over URL inspection, generic greetings, requests for credentials. |

### Anomalous Behavior Recognition

| Behavior Type | What It Is | Example |
|---------------|-----------|---------|
| **Risky behavior** | Actions that are known to be dangerous or policy-violating. The employee knows (or should know) it is wrong. | Connecting unauthorized USB drives, sharing passwords, disabling antivirus |
| **Unexpected behavior** | Actions that are unusual for a specific user or context, even if not inherently wrong. May indicate account compromise. | Finance employee suddenly accessing engineering repos at 2am |
| **Unintentional behavior** | Accidental actions that create security risk with no malicious intent. | Emailing sensitive data to the wrong recipient, misconfiguring a cloud bucket |

> **Anomalous Behavior Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | "Knowingly violated policy," "ignored security rules," deliberate misuse | **Risky behavior** |
> | "Unusual for that user," "out of character," "never done this before," possible compromise | **Unexpected behavior** |
> | "Accidentally," "mistake," "didn't mean to," inadvertent | **Unintentional behavior** |

### User Training Topics

| Topic | What Training Covers |
|-------|---------------------|
| **Policy and handbooks** | Where to find security policies, how to read them, and the employee's responsibility to comply. Acknowledgement process. |
| **Situational awareness** | Recognizing social engineering attempts in real time: urgency, authority, pressure tactics, unusual requests, pretexting. |
| **Insider threat awareness** | Recognizing behavioral indicators in coworkers: sudden disgruntlement, unusual data access patterns, financial stress, policy violations. Clear reporting channels without fear of retaliation. |
| **Password management** | Creating strong, unique passwords; using password managers; never reusing passwords across accounts; recognizing credential phishing. |
| **Removable media and cables** | USB (Universal Serial Bus) drive risks (BadUSB, malware autorun); juice jacking (malicious charging cable or public charging port that exfiltrates data); policy on authorized vs unauthorized media. |
| **Social engineering recognition** | Red flags in emails (mismatched domains, urgency, unexpected attachments), phone calls (vishing), and physical access attempts (tailgating, piggybacking). |
| **OPSEC (Operational Security)** | Not disclosing sensitive org info on social media, in public spaces, or in unencrypted channels. Awareness of what information attackers can weaponize. |
| **Hybrid and remote work** | VPN (Virtual Private Network) usage requirements; securing home Wi-Fi; physical document security at home; shoulder surfing risks in public spaces; locking screens when stepping away. |

### Reporting and Monitoring

| Concept | What It Involves |
|---------|----------------|
| **Clear reporting channels** | Employees must know HOW and WHERE to report suspicious activity (IT helpdesk, SIEM (Security Information and Event Management) ticket, "Report Phishing" button, security hotline). |
| **Metrics tracking** | Click rates on phishing simulations, report rates, training completion rates, repeat offender identification. Used to measure program effectiveness. |
| **Improvement tracking** | Comparing metrics over time to show whether the program is reducing risky behavior. Reported to management. |
| **Initial reporting** | First report of a suspected incident or phishing email. Triggers investigation workflow. |
| **Recurring reporting** | Ongoing status updates to stakeholders throughout an incident or awareness campaign cycle. |

### Program Development

| Element | What It Involves |
|---------|----------------|
| **Role-based training** | Different training content for different job functions. Finance employees get wire fraud training. IT admins get privileged access training. Executives get spear-phishing training. |
| **Training frequency** | Annual minimum for most frameworks; high-risk roles may require quarterly. Phishing simulations typically monthly or quarterly. |
| **Gamification** | Using points, leaderboards, badges, and competition to increase engagement and retention in security training. |
| **Executive buy-in** | Leadership visibly supporting and participating in security awareness programs. Critical for culture change — employees follow what leadership models. |

> **Security Awareness vs Technical Controls:**
>
> - Security awareness training addresses the **human** layer — it changes behavior.
> - Technical controls (MFA, DLP, email filtering) address the **system** layer — they enforce regardless of behavior.
> - Exam will ask which addresses the "human element" or "social engineering risk" → always **security awareness training**.
> - Training does NOT replace technical controls. Both are required.

---

## 48. AI Threats and Vulnerabilities (2.6)

Artificial intelligence (AI) and machine learning (ML) systems learn from data, predict outcomes, and generate content. Defensively they support anomaly detection, phishing and malware analysis, alert triage, and vulnerability discovery; attackers use them for convincing phishing, deepfakes, and faster exploitation. Their attack surface includes training data, the model itself, prompts and context, users, and the tools or APIs the AI can reach.

| Term | Full Name / Category | What It Does |
|---|---|---|
| **AI** | Artificial Intelligence | Broad term for systems that perceive, learn, reason, or generate. In security, both a defensive tool and a new attack surface. |
| **LLM** | Large Language Model | Foundation model trained on large text corpora to generate and interpret text or code. Risks include prompt injection, data leakage, hallucination, insecure output handling, and excessive tool permissions. |
| **Model manipulation** | AI Threat | Umbrella for altering training data, prompts, or inputs to change model behavior or output. Includes data poisoning and input-level attacks. |
| **Data poisoning (Poisoning)** | AI Threat | Injecting false, biased, or malicious data into training or fine-tuning data so the model learns wrong behavior (for example, labeling malware as harmless). Corrupts the model itself. |
| **Prompt injection** | AI Threat | Hiding instructions in a user prompt or in content the model reads (documents, web pages, emails, tool output) so the model ignores its rules, leaks data, or misuses connected tools. Direct (typed by user) or indirect (via retrieved content). |
| **Jailbreaking** | AI Threat | Crafted prompts or role-play that bypass the model's safety guardrails and safety training to produce restricted content or perform disallowed actions. Bypasses policy, not necessarily tool permissions. |
| **Data loss** | AI Threat | Sensitive data (source code, PII, contracts, IP, credentials) entered into AI tools may be logged, reused for training, exposed to other users, or sent to over-permissive plugins. Also called data leakage. |
| **Privacy** | AI Threat | Improper collection, use, retention, or inference of personal data by AI systems. Includes re-identification of supposedly anonymous data and unclear consent or retention. |
| **Bias** | AI Threat | Skewed or unfair model output caused by unrepresentative or skewed training data, labeling, or design. Can produce discriminatory decisions and unreliable detections. |
| **Explainability** | AI Concept | Ability to understand and trace why a model produced a result. Black-box models resist tracing; white-box or interpretable models support auditing, bias detection, compliance, and accountability. Lack of explainability is the risk. |
| **Hallucinations** | AI Threat | The model confidently invents false or fabricated information (indicators, packages, commands, firewall rules, citations, procedures). Treat AI output as advisory and verify against logs, scanners, and authoritative sources. |
| **Evasion** | AI Threat | Altering inputs so AI/ML detectors misclassify them - adversarial images, renamed or obfuscated malware, mutated phishing text, encoded payloads. Counter with adversarial training, layered controls, and human review. |
| **Ethical considerations** | AI Threat | Misinformation, excessive surveillance, biased scoring, copyright and privacy violations, unclear accountability. Address with governance, human oversight, audits, and acceptable-use policies. |
| **Session hijacking** | AI Threat | Stealing or replaying a browser or API session token for an AI assistant, copilot, or agent to access chats, files, and connected apps. Counter with short sessions, token rotation, MFA, and browser hardening. |
| **Code execution** | AI Threat | AI agents, plugins, and workflows can run commands, scripts, or API calls. Prompt injection or a compromised integration turns this capability into unauthorized execution or destructive actions. Counter with sandboxing, least privilege, approval gates, validation, and action logging. |

### AI Controls and Oversight

| Control / Concept | What It Does |
|---|---|
| **AI governance** | Policies, acceptable use, ownership, risk management, testing, monitoring, and ethics standards for AI adoption. |
| **HITL (Human in the Loop)** | A human approves every consequential action. Used for high-risk or new AI systems. |
| **HOTL (Human on the Loop)** | A human monitors within defined bounds and handles exceptions while the AI acts. |
| **HOOTL (Human out of the Loop)** | Little or no human oversight. Only acceptable for low-risk, tightly bounded tasks. |
| **Sandboxing and least privilege** | Run AI agents and plugins with only the permissions and data they need, in an isolated environment, with approval gates for destructive actions. |
| **Input/output filtering** | Validate prompts, filter retrieved content, and check model output before acting on it or returning it to users. |
| **Provenance and integrity checks** | Verify the source and integrity of training and retrieval data; retrain on clean data and test adversarially. |
| **AI incident response** | Prepare playbooks and logging; detect anomalous prompts, outputs, and API calls; contain by disabling the model, agent, plugin, or credentials; eradicate by removing malicious prompts or data and retraining; then improve. |
| **EU AI Act** | EU regulation requiring risk-based controls for AI: human oversight, data governance and quality, robustness and cybersecurity testing, documentation, monitoring, and incident reporting. |

> **AI Threat Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Training data altered or false labels injected | **Data poisoning** (model manipulation) |
> | Hidden instructions in a prompt or retrieved document hijack the model | **Prompt injection** |
> | Role-play or crafted prompt bypasses safety filters | **Jailbreaking** |
> | Model invents a CVE, package, command, or rule that does not exist | **Hallucination** |
> | Slightly modified malware or image fools an ML detector | **Evasion** |
> | Stolen AI chat session token is replayed | **Session hijacking** |
> | Agent or plugin runs an unauthorized command or API call | **Code execution** |
> | Cannot explain why the model approved or denied something | **Explainability** (lack of) |
> | Sensitive data pasted into a public chatbot | **Data loss / privacy** |
> | Model treats all traffic from one region as malicious due to skewed data | **Bias** |
>
> - Poisoning corrupts the MODEL (training data). Prompt injection exploits the RUNTIME (prompt and context). Jailbreaking bypasses SAFETY alignment. Evasion fools the DETECTOR input.
> - Prompt injection is not the same as jailbreaking: injection hijacks instructions or actions; jailbreaking bypasses content policy for the user's own output.
> - AI output is advisory. Hallucinations are why logs, scanners, and baselines must verify AI recommendations.

---

## 49. AI in Automation and SecOps (4.6)

Automation and orchestration reduce manual, repetitive security work. AI extends them from fixed rules to learning, prediction, and autonomous action - which adds new governance and risk considerations.

### Automation, Orchestration, and Workflows

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Automation** | Security Automation | Executes a single repeatable, rule-based task without human action (for example, disable an account or scan a host). |
| **Orchestration** | Security Orchestration | Coordinates multiple automated tasks and separate tools into an end-to-end process. SOAR platforms combine orchestration and automation. |
| **Workflows** | Automated Workflows | Ordered sequence of tasks, conditions, and decisions that achieves an outcome such as onboarding or incident response. |
| **Integrations** | Tool Integrations | Connectors and APIs that let tools exchange data and trigger actions (for example, SIEM linked to identity provider, ticketing, endpoint protection, and threat intelligence). |
| **CI/CD** | Continuous Integration and Continuous Deployment | Automated pipeline that builds, tests, and releases software. CI merges code frequently and runs builds and tests; CD releases validated code. Security gates include SAST, SCA, secrets scanning, IaC scanning, and code signing. |
| **SecOps** | Security Operations | Continuous monitoring, detection, and response. Automation handles enrichment, ticketing, containment actions, and repetitive response steps. |
| **Desired state management** | Automation Use Case | Defines an approved configuration and continuously corrects drift (Ansible, Puppet, Chef, IaC). |
| **Anomaly detection** | Automation Use Case | Compares systems, networks, and user behavior against a baseline and flags unusual logins, data transfers, or process activity. |
| **User provisioning** | Automation Use Case | Automatically creates, updates, or disables accounts and permissions from approved identity or HR triggers. |
| **Resource provisioning** | Automation Use Case | Creates, configures, or tears down cloud resources and agents from approved templates. Automated deprovisioning prevents orphaned access. |
| **Ticket management** | Automation Use Case | Opens, enriches, prioritizes, routes, escalates, and closes tickets through ITSM or help-desk integrations, adding context and an audit trail. |

### AI Capabilities in Automation (4.6)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **AI in SecOps** | Artificial Intelligence | Applies AI/ML to monitoring, detection, triage, enrichment, and response. Improves speed and coverage but does not remove human accountability. |
| **Agentic AI (Agentic)** | AI Capability | Autonomous AI that plans and takes multi-step actions through tools and APIs. Risks: excessive permissions, unauthorized actions, prompt injection through tools. Controls: scoped permissions, approval gates, action logs, sandboxing. |
| **Chatbot** | AI Capability | Conversational assistant for triage help, policy questions, and analyst support. Risks: prompt injection, impersonation, data leakage, social engineering. Controls: input filtering, authentication, moderation, RBAC, logging, awareness. |
| **Predictive analysis** | AI Capability | Forecasts attacks, failures, or capacity problems from historical data. Risks: poisoned data, bias, false positives. Controls: provenance checks, clean retraining, explainability, adversarial testing. |
| **AI-augmented baselines** | AI Capability | ML models learn normal behavior dynamically instead of relying only on static thresholds. Risks: baseline drift and attackers blending in. Controls: baseline tuning, multi-source telemetry, retraining, analyst validation. |

> **AI Oversight Decision Rule:**
>
> - **HITL** = human approves every action (high-risk or new AI). **HOTL** = human monitors within bounds and handles exceptions. **HOOTL** = little or no oversight, only for low-risk bounded tasks.
> - **Agentic AI** = plans and acts through tools (highest risk). **Chatbot** = conversational support. **Predictive analysis** = forecasts future events. **AI-augmented baselines** = dynamic behavioral baselines.

### Automation Considerations

| Consideration | What It Means |
|---|---|
| **Guardrails** | Controls that keep automation inside safe boundaries: approval requirements, role-based permissions, rate limits, allow lists, safety checks, human sign-off for destructive actions, and a kill switch. |
| **Automation logic** | The rules, conditions, and decision paths an automation follows. Must be correct, tested, and auditable; flawed logic applies errors at scale. |
| **Process engineering** | Designing and optimizing the workflow before automating it. Automation scales the flaws of a bad process, so fix the process design first. |
| **Process risk (Process risks)** | Risk that automation errors, misconfigurations, or bad logic fail fast and cascade across systems. Also untested changes, excessive permissions, and brittle dependencies. |
| **Complexity** | Many integrations, dependencies, and branches make workflows brittle and hard to troubleshoot. |
| **Financial** | Tooling, licensing, development, and maintenance costs must be weighed against time and labor savings. |
| **Deployment** | Test in staging, roll out in phases, monitor results, and prepare rollback before production use. |
| **User provisioning / Resource provisioning / Desired state management / Anomaly detection / Ticket management** | Core automation use cases: identity lifecycle, cloud and agent resources, configuration drift correction, behavioral detection, and ITSM ticket handling. |

### Intended Outcomes of Automation and AI (4.6)

| Intended Outcome | Why It Matters |
|---|---|
| **Efficiency/time saving** | Removes manual repetitive work from analyst workload. |
| **Enforcing baselines** | Applies policy and hardened configuration consistently, without human variance. |
| **Continuous improvement** | Monitoring, feedback, and tuning steadily improve detection and response. |
| **Productivity improvements** | Staff handle more high-value work; automation handles volume. |
| **Reduced downtime** | Faster detection, response, and recovery reduce service interruption. |
| **Increased proactivity** | Shifts from waiting for alerts to hunting, predicting, and fixing root causes. |

> **Automation and AI Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | One automated action (disable account, scan host) | **Automation** |
> | Sequence across several tools (SIEM -> ticket -> firewall) | **Orchestration / workflow** |
> | Connector that lets two tools exchange data | **Integration** |
> | AI plans and executes multi-step actions through tools | **Agentic AI** |
> | Conversational helper for analysts or policy questions | **Chatbot** |
> | Forecast attacks, failures, or capacity from history | **Predictive analysis** |
> | Baseline that updates dynamically with ML | **AI-augmented baseline** |
> | Approvals, rate limits, allow lists, kill switch around automation | **Guardrails** |
> | Bad process automated and now fails faster | **Process risk / process engineering** |
> | Automated build, test, and deploy with security gates | **CI/CD** |
>
> - Automation does the task. Orchestration coordinates tasks. Integrations connect the tools. Agentic AI decides and acts through tools, so it carries the highest risk.
> - A guardrail is not a suggestion in a document; it is an enforced technical or procedural limit that prevents unsafe automated action.

---

## 50. Threat Vectors and Sources - V8 Expanded (2.3)

A threat vector is the path or tool an attacker uses to reach, compromise, or extract data from a target. V8 organizes vectors by source and adds messaging, browser, collaboration, QR, AI, IoT, OT, and signal-based details.

### Message-Based Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **Email** | Electronic Mail | Most common vector: phishing, malicious attachments, BEC, spoofed senders. Defend with SPF, DKIM, DMARC, filtering, sandboxing, and training. |
| **SMS** | Short Message Service | Text-based phishing (smishing) with links or fake authentication prompts. Legacy SS7 weaknesses, little enterprise visibility, no email filtering. |
| **RCS** | Rich Communication Services | Carrier messaging upgrade over SMS/MMS with typing indicators, read receipts, rich media, and group chat. Encryption is inconsistent across carriers and networks; enterprises have little visibility; used for smishing and quishing. |
| **Instant messaging (IM)** | Instant Messaging | Chat apps used to deliver malicious links, files, or fake requests. Users trust IM; content is often encrypted and hard to scan. |
| **Collaboration tools** | Collaboration Platforms | Team chat, video, and document platforms (Slack, Teams, Zoom). Risks: weak authentication or guest access, malicious integrations, exposed files, data leakage, and phishing from a trusted channel. |

### Image-Based and Attachment-Based Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **QR codes** | Quick Response Codes | Two-dimensional barcodes that hide their destination and can be swapped or reprinted. Used in phishing (quishing), malicious app installs, payment fraud, and fake MFA prompts. Verify the decoded URL before visiting. |
| **Embedded content** | Image and File Content | Hidden or active content inside files and images: SVG scripts, steganography, metadata, HTML, and malicious ads. Sanitize, restrict active content, and inspect with content disarm and reconstruction. |
| **CAPTCHA** | Completely Automated Public Turing test to tell Computers and Humans Apart | Challenge-response test intended to distinguish humans from bots. Abused in social engineering: fake CAPTCHA screens trick users into pasting or running malicious commands. Attackers also use AI and bot farms to solve or bypass CAPTCHAs. |
| **Embedded macros** | Office Macros | Scripts inside Office documents that execute code when enabled. Disable or block macros by policy, use Protected View, and filter attachments. |
| **RTF documents** | Rich Text Format | Document format that can embed objects and exploit payloads and may bypass naive filters. Open in Protected View; block or sandbox attachments. |
| **PDFs** | Portable Document Formats | Can contain JavaScript, launch actions, embedded links, and viewer exploits. Disable JavaScript, patch viewers, and sandbox documents. |

### Browser-Based Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **Browser extensions** | Add-ons | Third-party code installed in the browser with broad permissions. Malicious or compromised extensions can read pages, steal cookies and credentials, abuse password-manager autofill, and redirect traffic. Allow-list, review permissions, and patch. |
| **JavaScript** | Browser Scripting | Runs in the browser; abused through XSS, drive-by downloads, malicious ads, and script injection. Use output encoding, CSP, and browser isolation. |
| **Password managers** | Credential Vaults | Store and autofill credentials. Risks: autofill tricked on lookalike sites, malicious extension access, weak master password, vendor breach. Verify the site and domain before autofill. |
| **Cookies** | HTTP Cookies | Carry session state. A stolen cookie can hijack a session. Use Secure, HttpOnly, SameSite, short expiry, and avoid storing sensitive data in cookies. |
| **Session tokens** | Session and Access Tokens | Bearer credentials for authenticated sessions and APIs. Theft or replay enables session hijacking. Use short lifetimes, rotation, binding, and phishing-resistant MFA. |

### Network-Based and Remote Access Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **Infrastructure devices** | Network Infrastructure | Routers, switches, firewalls, access points, and hypervisors. Risks: default credentials, unpatched firmware, exposed management interfaces, weak protocols. Harden, patch, and restrict management access. |
| **Virtualized devices** | Virtual and Container Systems | VMs, containers, virtual switches, and virtual appliances. Risks: VM escape, resource reuse, misconfiguration, sprawl, and snapshot exposure. Patch hypervisors, segment, and monitor. |
| **Session keys** | Cryptographic Session Keys | Temporary symmetric keys generated for a session. Exposure enables decryption or impersonation; use ephemeral key exchange, short lifetimes, and rotation. |
| **Remote desktop (RDP)** | Remote Desktop Protocol | Remote GUI access on port 3389. Risks: brute force, stolen credentials, exposed Internet access, ransomware. Use NLA, MFA, VPN or gateway, and restrict access. |
| **VNC** | Virtual Network Computing | Cross-platform remote desktop protocol (RFB) that may lack encryption or strong authentication. Tunnel over SSH or VPN, restrict access, and log sessions. |
| **VPN** | Virtual Private Network | Encrypted tunnel for remote access. Risks: stolen credentials, unpatched VPN appliances, split tunneling, and misconfiguration. Use MFA, patching, and least privilege. |

### Endpoint-Based, Supply Chain, and External Media Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **Mobile devices / Tablets** | Endpoint Devices | Smartphones and tablets are prone to loss or theft, sideloading, jailbreaking or rooting, malicious apps, unpatched OS, and untrusted networks. Use MDM, encryption, and app control. |
| **Workstations / Servers** | Endpoint Devices | Primary targets for malware, unpatched software, weak credentials, and lateral movement. Use EDR, patching, hardening, and least privilege. |
| **Trusted devices** | Endpoint Concept | Registered or authorized devices (corporate laptops, MDM-enrolled phones) that are implicitly trusted. They can still be stolen, compromised, or spoofed. Revalidate posture and identity continuously. |
| **Built-in tools** | Native OS Utilities | Legitimate tools already present on the system: PowerShell, cmd, WMI, bash, curl, certutil, and drivers. Dual-use: admins rely on them, attackers abuse them. Restrict and audit through script logging and EDR. |
| **Living-off-the-land tools (LOTL)** | LoLBs | Built-in, signed system tools abused to perform attacks without custom malware, blending into normal activity. Detect through behavior analytics, command-line logging, and least privilege. |
| **Third-party providers** | Supply Chain | External suppliers, vendors, contractors, and partners. One weak link in the chain can introduce a backdoor or breach. Assess and monitor all providers. |
| **MSPs** | Managed Service Providers | Providers with privileged access to many customer environments. Compromise of one MSP can reach all clients. Vet, limit access, and monitor MSP activity. |
| **Logistics providers** | Supply Chain | Shipping, courier, and warehouse firms. Risks: hardware theft, tampering, or interception in transit, and exposure of shipment data. Use chain of custody and tamper-evident packaging. |
| **SaaS providers** | Software as a Service Providers | Cloud application providers. Risks: misconfigured sharing, missing MFA, insecure APIs, tenant-isolation failures, malicious integrations, and the provider's own supply chain. |
| **Malicious USB** | Universal Serial Bus Devices | Infected or attacker-controlled USB devices. Includes drop attacks (drives left in parking lots or lobbies), BadUSB or rubber-ducky devices that emulate keyboards, and rogue charging cables. Control USB media and endpoint device permissions. |

### Human-Based, IoT, OT, Physical, and Signal-Based Vectors

| Vector | Full Name / Category | What It Does |
|---|---|---|
| **Impersonation** | Human-Based | Pretending to be a trusted person or role (executive, IT support, vendor, government official) using persuasion or coercion. |
| **Contractor** | Human-Based | External worker with legitimate access. Risks: over-provisioned rights, unescorted physical access, rogue devices, and access that is not removed at contract end. |
| **Visitor** | Human-Based | Guest in a facility. Risks: shoulder surfing, tailgating, planting devices or USB media, theft. Use sign-in, badges, escorts, and cameras. |
| **Biometric impersonation** | Human-Based | Using voice cloning, synthetic faces, or deepfakes to defeat voice, video, or biometric verification. Counter with liveness detection, out-of-band verification, and MFA. |
| **Watering hole** | Human-Based | Compromising a website the target group frequently visits so visitors are infected. Targets a community, not one person. |
| **Deepfakes** | Synthetic Media | AI-generated images, audio, or video used for BEC, fake profiles, blackmail, synthetic identities, or remote-verification fraud. Counter with out-of-band verification, MFA, detection tools, watermarking, and training. |
| **IoT cameras** | Internet of Things | Surveillance and web cameras with default credentials, weak firmware, and exposed streams. Common botnet targets. Segment, change defaults, patch, and restrict outbound access. |
| **IoT sensors** | Internet of Things | Environmental, industrial, medical, and building sensors. Low power, weak cryptography, long lifecycles, and hard-to-patch firmware. Inventory, segment, and monitor. |
| **IoT printers** | Internet of Things | Network printers with embedded web servers, storage, and default credentials. Risks: data capture, lateral movement, and unpatched firmware. Segment, patch, disable unused services, and use secure print release. |
| **OT** | Operational Technology | Systems controlling physical processes (SCADA, DCS, PLCs, RTUs). Priority is safety, availability, and reliability over confidentiality. Legacy, long-lived, often air-gapped; segment, restrict remote access, and monitor passively. |
| **Lock and key** | Physical-Based | Traditional mechanical locks and keys. Low cost, but vulnerable to lock picking, key loss, duplication, and uncontrolled key sharing. Use key control and audit. |
| **Access vestibule** | Physical-Based | Mantrap: two interlocking doors that admit one person at a time. Defeats tailgating and piggybacking. |
| **Access passes** | Physical-Based | Badges, RFID, NFC, or smart cards used for entry. Electronic locks log use through a PACS. Risks: cloning, skimming, loss, and sharing. Deactivate on loss and combine with PIN or biometrics. |
| **Bluetooth** | Signal-Based | Short-range wireless. Risks: unauthorized pairing, bluejacking, bluesnarfing, and eavesdropping. Disable unused radios, require pairing, encrypt, and patch firmware. |
| **RF** | Radio Frequency | Wireless signals used by key fobs, remotes, and industrial controls. Risks: replay, jamming, and rogue transmitters. Use rolling codes, shielding, and monitoring. |
| **NFC** | Near-Field Communication | Very short-range contactless communication for badges, payments, and pairing. Risks: relay attacks that extend range, skimming, and rogue readers. Use tokenization, shielding, and transaction limits. |

> **Threat Vector Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Rich media texting with read receipts and inconsistent encryption | **RCS** |
> | Team chat or video platform used to phish or leak files | **Collaboration tools** |
> | Malicious link hidden in a QR code | **Quishing / QR code vector** |
> | Fake "I am not a robot" prompt that tricks user into running a command | **CAPTCHA abuse** |
> | Browser add-on stealing cookies or autofill data | **Browser extensions** |
> | Trusted admin tool (PowerShell, WMI, certutil) abused by attacker | **Living-off-the-land (LOTL) / built-in tools** |
> | Infected USB left in a parking lot | **Malicious USB / drop attack** |
> | Printer or camera with default credentials on the network | **IoT vector** |
> | Vendor with privileged access to many clients is compromised | **MSP supply chain vector** |
> | Shipment intercepted or hardware tampered in transit | **Logistics provider vector** |
> | AI-generated voice of the CEO requests a wire transfer | **Deepfake / impersonation** |
> | Two interlocking doors allowing one person at a time | **Access vestibule** |
> | Relay attack extending the range of a contactless badge | **NFC vector** |
>
> - Smishing = SMS; quishing = QR code; vishing = voice; phishing by email. RCS is not automatically encrypted end to end, so do not treat it as a secure channel.
> - Built-in and living-off-the-land tools are not malware. They are legitimate signed tools used maliciously, so detection depends on behavior and context.
> - SaaS risk is the provider's application and sharing configuration; MSP risk is privileged access to many clients; logistics risk is the physical chain of custody.

---

## 51. Indicators of Malicious Activity - V8 Expanded (2.5)

An indicator is a clue, not proof. Correlate multiple indicators across hosts, network, identity, and logs before declaring an incident.

### Malware Attacks

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Ransomware** | Malware | Encrypts files or locks the system and demands payment. Crypto ransomware encrypts data; locker ransomware locks the screen or device. |
| **Trojan** | Malware | Disguised as legitimate software. Does not self-replicate. A RAT (Remote Access Trojan) is a common subtype. |
| **Worm** | Malware | Self-replicating malware that spreads across networks without user action by exploiting vulnerabilities. |
| **Spyware** | Malware | Silently monitors user activity, keystrokes, and browsing, and exfiltrates data. |
| **Adware** | Malware / Unwanted Software | Displays unwanted ads, redirects browser searches, changes home pages, and installs browser extensions or PUPs. Often annoying rather than destructive, but can lead to malware and data exposure. |
| **Virus** | Malware | Attaches to a host file and needs user action to execute and spread. Does not self-propagate independently. |
| **Rootkit** | Malware | Hides attacker presence by subverting the OS or firmware. Firmware, kernel-mode, and user-mode variants. |
| **Keylogger** | Malware | Records keystrokes to steal credentials and sensitive input. Software or hardware (USB keylogger). |
| **Logic bomb** | Malware | Dormant malicious code that triggers on a condition such as a date, login, or file deletion. Often an insider threat. |
| **Fileless malware** | Malware | No executable file on disk; runs in memory through scripting hosts (PowerShell, WMI), shellcode, or registry persistence. Evades signature-based detection; investigate with memory forensics and behavioral analytics. |

### Physical Attacks

| Term | What It Does |
|---|---|
| **Tailgating** | Following an authorized person through a door without their knowledge. Piggybacking is the same act with the authorized person's consent. Defeated by access vestibules, guards, and policy enforcement. |
| **Shoulder surfing** | Watching a screen or keystrokes, or recording them with a phone, to capture credentials or sensitive data. Counter with privacy filters, screen locks, and awareness. |
| **Skimming** | Capturing card or badge data with a counterfeit reader or overlay (ATM, fuel pump, POS, door reader). Counter with tamper checks, chip/NFC tokenization, and monitoring. |
| **Forced entry** | Physically forcing entry: lock picking, prying doors, breaking windows, or bypassing barriers. Counter with strong locks, barriers, alarms, and guards. |

### Network Attacks

| Term | Full Name / Category | What It Does |
|---|---|---|
| **DDoS** | Distributed Denial of Service | Overwhelms a target with traffic from many sources to exhaust bandwidth, connections, or CPU. Availability attack. |
| **Protocol downgrade** | Downgrade Attack | Forces a system to negotiate an older, weaker protocol or cipher (SSL instead of TLS, TLS 1.0 instead of 1.3). Often a prerequisite for interception. |
| **Rogue** | Rogue Device / AP / VM | An unauthorized asset on the network: rogue access point, rogue switch, rogue DHCP server, rogue VM, or unauthorized service. Creates a hidden entry point for sniffing and lateral movement. |
| **Sniffing** | Packet Capture | Passively or actively capturing network traffic. Passive sniffing only observes; active sniffing uses MAC flooding or ARP spoofing to force traffic to the attacker. Plaintext protocols expose credentials. |
| **Spoofing** | Impersonation | Falsifying a trusted identity or address: ARP, IP, MAC, DNS, email, or URL. Enables on-path attacks and bypass of naive trust. |
| **On-path** | On-Path Attack (formerly MitM) | Attacker positions between two parties to intercept, read, or alter traffic. Counter with encryption, certificate validation, and mutual authentication. |
| **DNS attacks** | Domain Name System Attacks | Abuse name resolution: cache poisoning, spoofing, tunneling, domain hijacking, and malicious or typosquatted domains. Defend with DNSSEC, resolver hardening, and monitoring. |
| **Cache poisoning** | DNS Cache Poisoning | Corrupts a DNS resolver's cache so a legitimate domain resolves to a malicious IP. Victims are redirected without knowing. Also called DNS poisoning. |

### Social Engineering Attacks

| Term | What It Does |
|---|---|
| **Phishing** | Mass or targeted email impersonating a trusted sender to steal credentials or deliver malware. |
| **Spear phishing** | Phishing targeted at a specific person or small group using researched details. |
| **Whaling** | Phishing that targets executives or high-value individuals, often for wire fraud or BEC. |
| **Vishing** | Voice-based phishing by phone or VoIP, often impersonating support, a bank, or government. |
| **Smishing** | SMS-based phishing with malicious links or fake authentication prompts. |
| **Quishing** | QR-code phishing: a malicious or swapped QR code hides the destination URL and bypasses email link filters. |
| **Impersonation** | Posing as a trusted person or role (executive, IT, vendor, official) to obtain access, money, or data. |
| **Deepfakes** | Synthetic AI-generated audio, video, or images used for BEC, fake identities, blackmail, or verification fraud. Verify through an out-of-band channel. |

### Indicators of Compromise (IoCs)

| Indicator | What It Signals |
|---|---|
| **Hash** | File hash matches known malware or an unexpected hash appears on a critical file - indicates malware or tampering. |
| **IP address** | Known-bad or unusual external IP in logs or traffic - may indicate command and control, scanning, or exfiltration. |
| **Domain** | Known-bad, newly registered, or lookalike domain - may indicate phishing, C2, or payload hosting. |
| **Malicious processes** | Unexpected processes, suspicious parent-child relationships, lots of child processes, or known attack tools running on a host. |
| **File-system artifacts** | Dropped executables, altered system files, hidden files, suspicious shortcuts, or staged archives. |
| **Timestamp** | Anomalous creation or modification times, or timestomping (attacker altering file times to hide activity). |
| **Log manipulation** | Cleared logs, gaps, altered entries, disabled logging, or inconsistent timestamps - anti-forensics. |
| **Excessive resource consumption** | Sustained high CPU, memory, disk, or network use from cryptomining, DoS, compression, or data exfiltration. |
| **Plaintext strings** | Credentials, keys, commands, or URLs visible in files, memory, or traffic that should have been protected or encoded. |
| **Account lockout** | Repeated failed logins - may indicate brute force or password spraying against one account. |
| **Impossible travel** | Logins from geographically distant locations within a timeframe that makes physical travel impossible - credential compromise. |
| **Concurrent sessions** | Same account active from multiple locations or devices at once - credential theft or account sharing. |

### Application Attacks

| Term | What It Does |
|---|---|
| **Injection** | Untrusted input is interpreted as code or commands: SQL injection, command injection, XSS, LDAP injection. Use parameterized queries, input validation, and output encoding. |
| **Buffer overflow** | Writing more data than a buffer holds, overwriting adjacent memory to crash or redirect execution. Defend with bounds checking, ASLR, DEP, and safe languages. |
| **Replay** | Capturing and retransmitting a valid session token, credential, or authentication message to impersonate the victim. Counter with short lifetimes, nonces, and timestamps. |
| **Privilege escalation** | Gaining rights above the authorized level. Vertical: user to admin. Horizontal: user to another user at the same level. |
| **Forgery** | Fabricating or manipulating a request so a trusted system accepts it: CSRF makes the browser send an unwanted request with the victim's cookies; SSRF makes the server fetch internal or remote resources. |
| **Directory traversal** | Using `../` sequences in file paths to escape the intended directory and read or write restricted files. |

### Credential Attacks

| Term | What It Does |
|---|---|
| **Password spraying** | Tries a few common passwords against many accounts to stay under lockout thresholds. |
| **Brute force** | Tries every possible password or key combination. Slow but eventually guaranteed if unchecked. |
| **User enumeration** | Discovers valid accounts through different error messages, response times, or predictable email formats. |
| **Replay** | Reuses captured tokens, cookies, or authentication messages to impersonate a user. |
| **MFA bypass** | Defeats multifactor authentication through phishing or adversary-in-the-middle capture, stolen session tokens, SIM swapping, or MFA fatigue. Phishing-resistant FIDO2/passkeys and number matching resist. |
| **Prompt bombing / MFA fatigue** | Floods a victim with repeated MFA push prompts until they approve one to stop the noise. Counter with number matching, rate limits, and phishing-resistant MFA. |

> **Indicator Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Self-replicating malware with no user action | **Worm** |
> | Malware that needs a host file and user to open it | **Virus** |
> | Disguised software that does not self-replicate | **Trojan** |
> | No file on disk; runs in PowerShell or memory | **Fileless malware** |
> | Unwanted ads and browser redirects | **Adware** |
> | Attacker silently sits between client and server | **On-path attack** |
> | Attacker falsifies ARP or IP to redirect traffic | **Spoofing** |
> | Traffic capture using Wireshark or tcpdump | **Sniffing** |
> | QR code in an email hides a phishing URL | **Quishing** |
> | Repeated push approvals until the user clicks Approve | **MFA fatigue / prompt bombing** |
> | Log entries missing or cleared | **Log manipulation (anti-forensics)** |
> | File times altered to hide activity | **Timestamp / timestomping** |
> | Login from two distant countries in one hour | **Impossible travel** |
> | Login from New York and Tokyo at the same time | **Concurrent sessions** |
> | Browser tricked into sending a request with victim cookies | **CSRF (forgery)** |
> | Server tricked into fetching an internal URL | **SSRF (forgery)** |
>
> - On-path is the modern exam term for man-in-the-middle. Spoofing is the impersonation technique; on-path is the attacker's position in the traffic flow.
> - Prompt bombing is MFA fatigue. It targets the human approving the prompt, not a weakness in the MFA protocol itself.

---

## 52. Vulnerability Management and Attack Surfaces - V8 (2.4, 4.3)

### Vulnerability Types and Attack Surfaces (2.4)

| Vulnerability / Surface | What It Is |
|---|---|
| **Unsupported products** | Products the vendor no longer supports or patches (end-of-life). Every new flaw found is permanent, so replace or isolate them. |
| **Unpatched systems** | A fix exists but has not been applied. Usually a patch-management or change-process failure. |
| **Obsolete systems** | Outdated systems that are no longer appropriate and are often also unsupported, unpatched, and weakly configured. Retire or decommission. |
| **Unmanaged systems** | Assets outside inventory, configuration management, and monitoring - shadow IT, rogue devices, unowned cloud instances, forgotten VMs. Discover them with scanning and IPAM. |
| **Open ports and services** | Unnecessary listening ports and running services increase attack surface. Scan for open ports, disable or remove unused services, and restrict with firewalls. |
| **Applications** | Flaws in installed or web applications: injection, buffer overflow, race conditions, malicious update, insecure design, and third-party dependencies. |
| **Race conditions** | A flaw where system state can change between the moment it is checked and the moment it is used. |
| **TOC (Time-of-Check)** | The moment the system verifies a condition or permission. |
| **TOU (Time-of-Use)** | The moment the system acts on that condition. If an attacker swaps the resource between TOC and TOU, the check is bypassed. Fix with atomic operations, locks, and semaphores. |
| **Malicious update** | A compromised update channel delivers malware disguised as a trusted patch (SolarWinds, CCleaner, NotPetya). Verify signatures and secure the build and update pipeline. |
| **Hardcoded secrets** | Credentials, API keys, tokens, or private keys embedded in source code, configuration, or IaC. They leak through repositories and history. Use vaults, runtime injection, secrets scanning, and rotation. |
| **Unsafe exception handling** | Verbose error messages and stack traces leak internal paths, database details, or logic; overly broad exception handlers hide failures. Catch specific exceptions, log securely server-side, and return generic errors. |
| **Unmanaged / stale credentials** | Untracked, unrotated, or no-longer-needed credentials: orphaned accounts, leaver accounts, API keys, and tokens. Use vaults, automation, offboarding, and access reviews. |
| **Rogue devices** | Unauthorized hardware on the network: personal access points, fake switches, rogue IoT, laptops, or dropped USB devices. Use inventory, discovery, port security, and NAC. |
| **Shadow IT** | Unapproved apps, cloud services, storage, VPNs, or AI tools used outside IT procurement. Misses patching, monitoring, and governance; causes leaks and compliance gaps. |
| **Public repositories** | Public code repositories (GitHub, GitLab, and others) expose source code, secrets, internal files, and vulnerable dependencies. Run secrets scanning, protect branches, and manage dependencies. |
| **Public object storage** | Cloud buckets or blobs (S3, Google Cloud Storage, Azure Blob) with misconfigured permissions that expose objects by URL. Block public access by default, use least privilege IAM, presigned URLs, encryption, and logging. |
| **Identity provider (IdP) risks** | An IdP centralizes authentication and issues tokens trusted by applications for SSO and federation (Okta, Entra ID, Google). Risks: single point of failure, weak policy, token theft or replay, broad trust, IdP takeover, role-mapping escalation, weak session controls, phishing, poor logging, third-party integrations. |
| **Large language model (LLM) vulnerabilities** | Risks from LLMs: prompt injection, training data poisoning, data leakage, insecure output handling, plugin or tool abuse, excessive agency, hallucination, and unbounded resource use. Treat AI input and output as untrusted, apply guardrails and least privilege, and verify before acting. |
| **LLM vulnerabilities** | Shorthand for the risks above when LLMs are integrated into applications, agents, or workflows. |
| **Misconfiguration** | Weak or convenience defaults: default credentials, permissive IAM, open storage, unnecessary services, unreverted troubleshooting changes, and bypassed change control. |
| **Mobile devices** | Jailbreaking or rooting, sideloading, excessive app permissions, unpatched OS, lost or stolen devices, and untrusted networks. Manage with MDM and conditional access. |
| **Virtualization** | VM escape, resource reuse after VM deletion, hypervisor and management-plane exposure, and misconfigured virtual networks. Patch and segment. |
| **Cryptographic vulnerabilities** | Weak algorithms (MD5, SHA-1, DES, 3DES), short keys, weak randomness, padding oracles, protocol downgrade, and implementation flaws such as Heartbleed. |
| **Wireless and low-powered communications** | Bluetooth, RF, NFC, Zigbee, LoRaWAN, and other low-power protocols with weak or absent encryption, default pairing, replay, and relay risks. Short range is not a security control. |
| **Zero-day** | A vulnerability unknown to the vendor with no patch available. Layered defenses and behavior detection matter because signatures lag. |
| **OS-based** | Flaws in operating system kernels, drivers, and core services. Patch, harden, remove unnecessary components, and monitor with EDR. |

### Vulnerability Management Tasks (4.3)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Scanning** | Vulnerability Scanning | Probes networks, hosts, and applications for known flaws, missing patches, bad configuration, and outdated software. Internal or external, credentialed or non-credentialed, agent or agentless. Findings need validation and prioritization. |
| **IPAM** | Internet Protocol Address Management | Tracks IP address space, allocation, conflicts, and utilization. Helps discover unmanaged devices and open ports. |
| **CSPM** | Cloud Security Posture Management (CSPM) | Continuously checks cloud configuration for public storage, permissive IAM, missing encryption, drift, and compliance gaps. Provides inventory and remediation guidance. |
| **Source code review** | Code Review | Manual or automated inspection of source code for injection, authentication flaws, secrets, weak cryptography, validation gaps, race conditions, unsafe file handling, and risky libraries. |
| **Severity assessment** | Prioritization | Combines CVSS base score with exploitability, active exploitation, exposure, asset criticality, business impact, and compensating controls. A critical flaw on an isolated low-value host may rank below a moderate flaw on an Internet-facing system. |
| **Penetration test report review** | Prioritization | Review the executive summary, scope and methodology, findings (severity, exploitability, affected assets, evidence), risk validation, remediation plan, and lessons learned. Confirm findings before remediation. |
| **Remediation** | Fix | Reduce risk by patching, fixing configuration, adding compensating controls, segmenting, or decommissioning. Document exceptions and exemptions with formal approval. |
| **Verification** | Validation | Confirm remediation actually worked: rescan, manual check, audit, or log review. Also validate scanner findings to separate true positives from false positives. |
| **Internal reporting** | Reporting | Deliver findings and priorities to security, IT, management, and incident response teams. |
| **External reporting** | Reporting | Disclose findings to vendors, providers, regulators, or researchers as required or appropriate. Includes bug bounty programs and responsible disclosure policies. |
| **Bug bounty programs** | External Reporting Channel | Pay independent researchers for valid vulnerability reports. Define scope, rules, rewards, and disclosure terms. Crowd-sourced testing beyond internal capacity. |
| **Responsible disclosure policies** | External Reporting Channel | Published safe, private channel for researchers to report vulnerabilities. Sets expectations for acknowledgment, remediation timelines, and coordinated public disclosure. Protects both organization and researcher. |
| **CWE** | Common Weakness Enumeration | Catalog of weakness types (buffer overflow, SQL injection, race condition) that classifies root causes. CVE entries often map to one or more CWEs. |
| **CVE** | Common Vulnerabilities and Exposures | Unique public identifier (CVE-YYYY-####) for a specific known vulnerability. |
| **CVSS** | Common Vulnerability Scoring System | 0-10 severity score: Low 0.1-3.9, Medium 4.0-6.9, High 7.0-8.9, Critical 9.0-10.0. Describes severity, not likelihood of exploitation. |
| **EPSS** | Exploit Prediction Scoring System | Probability estimate (0-1) that a CVE will be exploited in the wild within the next 30 days. Complements CVSS by adding likelihood. |
| **NVD** | National Vulnerability Database | NIST database that enriches CVE entries with CVSS scores, severity, affected versions, and references. |
| **SCAP** | Security Content Automation Protocol | NIST standards suite for automated vulnerability and configuration assessment: CVE, CPE, CCE, OVAL, and XCCDF. |
| **False positive / False negative** | Scan Result Terms | False positive reports a flaw that does not exist. False negative misses a real flaw and is more dangerous. Validate with repeat scans, multiple tools, and manual checks. |
| **Vulnerability analysis** | Prioritization | Prioritize by severity, exploitability, asset value, business impact, exposure, and compensating controls. Must align with organizational risk tolerance. |

> **Vulnerability Management Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Unique ID for a specific vulnerability | **CVE** |
> | Weakness type or root-cause category | **CWE** |
> | 0-10 severity score | **CVSS** |
> | 30-day probability of exploitation in the wild | **EPSS** |
> | Tracks IP space and finds unmanaged devices | **IPAM** |
> | Finds misconfigured public cloud storage and IAM drift | **CSPM** |
> | Manual or automated inspection of application source | **Source code review** |
> | Private, coordinated researcher report channel | **Responsible disclosure policy** |
> | Reward for valid external vulnerability finds | **Bug bounty program** |
> | High CVSS on an isolated, low-value host | Lower priority after severity assessment |
> | Internet-facing, high CVSS, high EPSS | Urgent - remediate first |
> | Re-scan after patching to confirm fix | **Verification** |
>
> - CVSS = severity. EPSS = exploitation likelihood. CWE = weakness class. CVE = identifier. NVD = enrichment database.
> - Scanners find known issues; penetration tests chain and exploit; bug bounties crowd-source external research; source review finds flaws before deployment.
> - False negatives are more dangerous than false positives because a real vulnerability goes undetected.

---

## 53. Security Architecture and Infrastructure - V8 (3.1, 3.2)

### Architecture Models and Infrastructure Concepts (3.1)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Public cloud** | Cloud Deployment Model | Provider-owned, multi-tenant infrastructure shared across customers. Provider secures the cloud; customer secures data, identities, and configuration. |
| **Private cloud** | Cloud Deployment Model | Dedicated cloud environment for one organization, hosted on-premises or by a provider. Greater control and customization, higher cost and management burden. |
| **Hybrid cloud** | Cloud Deployment Model | Mix of private or on-premises infrastructure with public cloud. Workloads span both; identity, connectivity, and consistent policy must span both. |
| **Community cloud** | Cloud Deployment Model | Shared by organizations with common requirements (policy, compliance, mission, or industry). Shared cost, shared control, common baseline (for example, government or healthcare consortium). |
| **Multicloud** | Cloud Deployment Model | Using services from two or more cloud providers. Improves resilience and reduces lock-in, but adds identity, policy, monitoring, and data-transfer complexity. |
| **Serverless** | Cloud Architecture | Provider runs, scales, and patches infrastructure; code runs on events (FaaS, such as AWS Lambda or Azure Functions). Customer still secures code, IAM, secrets, event permissions, dependencies, and monitoring. |
| **Microservices** | Application Architecture | Small, independent services with one responsibility and a defined API, usually containerized and orchestrated. Risk shifts to integration, service-to-service authentication, and traffic sprawl. |
| **Containerization** | Virtualization | Packages an application and its dependencies into an isolated, portable image sharing the host OS kernel. Lightweight and consistent; risks include vulnerable images, registry poisoning, and host escape. |
| **IaC** | Infrastructure as Code | Defines infrastructure in machine-readable files (YAML, JSON, HCL; Terraform, CloudFormation, Ansible). Version-controlled and repeatable; a code mistake also repeats everywhere, so scan and review IaC. |
| **OT** | Operational Technology | Hardware and software that control physical processes (ICS, SCADA, DCS, PLC, RTU). Safety, availability, and reliability dominate. Legacy, long-lived, often air-gapped; segment, restrict remote access, and monitor passively. |
| **On-premises infrastructure** | Infrastructure Model | Organization owns and operates facilities and hardware. High capital expense, full control, direct responsibility for physical security, patching, power, cooling, scalability limits, and disaster recovery. |
| **Air-gapped network** | Network Isolation | A network with no external cabled or wireless connection, used for military, government, industrial, or root CA systems. Updates arrive on removable media that must be scanned. Still vulnerable to insiders, supply chain, and USB. |
| **Logical segmentation** | Network Segmentation | Divides a network using VLANs, subnets, ACLs, security groups, microsegmentation, or software-defined networking. Limits lateral movement but depends on correct configuration. |
| **Physical segmentation** | Network Segmentation | Physically separates networks, devices, and cabling (or uses an air gap). Strongest isolation, highest cost and operational burden. |

### Technical and Business Considerations (3.1)

| Consideration | What to Evaluate |
|---|---|
| **Availability** | Cost of downtime; uptime targets; redundancy and failover design. |
| **Resilience** | Ability to absorb and recover from failure; automatic recovery; distributed components. |
| **Proprietary vs. open source** | Proprietary: vendor support, licensing cost, lock-in. Open source: flexibility, transparency, community or in-house support. |
| **Usability** | Complex controls push users toward workarounds; security must remain usable. |
| **Responsibility** | Who patches, monitors, responds to incidents, and backs up under the deployment model. |
| **Compute** | CPU, memory, storage, and bandwidth capacity required by the workload. |
| **Power requirements** | Electrical capacity, redundancy, cooling, and physical infrastructure needs. |
| **Ease of recovery** | Backup, snapshot, rebuild, and disaster recovery complexity. |
| **Data sovereignty** | Which country or jurisdiction has legal control over the data. |
| **Data classification** | Protection level must match data sensitivity and handling requirements. |
| **Cost** | Capital expense (equipment, facilities) versus operating expense (licenses, cloud consumption, staff). |
| **Ownership** | Who owns and controls the infrastructure, data, and decision rights; accountability. |
| **Environmental requirements** | Space, power, cooling, cabling, physical security, and sustainability. |
| **Scalability** | Ability to grow capacity; cloud elasticity versus on-premises recabling or hardware refresh. |
| **Risk** | Residual risk, insurance, SLAs, and vendor dependence. |

### Infrastructure Security and Zero Trust (3.2)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Device placement** | Infrastructure Consideration | Positioning firewalls, IDS/IPS, proxies, load balancers, and monitoring sensors where they can inspect the right traffic. Places controls by zone and layer (defense in depth). |
| **Security zones** | Infrastructure Consideration | Groups of assets with the same trust level and policy: external, screened subnet (DMZ), internal, management, guest, and OT zones. Traffic between zones is restricted by default. |
| **Attack surface** | Infrastructure Consideration | Every point an attacker can reach: ports, services, applications, identities, interfaces, and physical access. Minimize it. |
| **Diversity** | Infrastructure Consideration | Mixing operating systems, vendors, hardware, hypervisors, and network paths so one vulnerability or outage cannot take down everything. |
| **Failure modes** | Infrastructure Consideration | How a device or control behaves when it fails. Chosen deliberately per zone and control. |
| **Fail-open** | Failure Mode | Device allows traffic when it fails. Prioritizes availability; creates a bypass risk. Used where safety or uptime dominates. |
| **Fail-closed** | Failure Mode | Device blocks traffic when it fails. Prioritizes security; creates a downtime risk. Used where protection dominates. |
| **Data diode / Unidirectional gateway** | Network Control | Hardware that enforces one-way data flow only (for example, OT telemetry out to IT monitoring). Prevents any return channel, remote control, or inbound attack. Used in OT and high-security segmented environments. |
| **Zero Trust architecture** | Security Model | "Never trust, always verify." No implicit trust from network location. Enforces user authentication, device health and inventory, application access control, least privilege, and continuous verification on every request. |
| **PDP / Policy Engine (PE)** | Zero Trust Component | Policy Decision Point: evaluates access requests against identity, device posture, context, and risk, and makes the allow or deny decision. "Policy Engine" is the NIST 800-207 term. |
| **Policy Administrator (PA)** | Zero Trust Component | Executes the Policy Engine's decision. Establishes or terminates sessions and instructs the Policy Enforcement Point. |
| **PEP** | Policy Enforcement Point | The gatekeeper that allows or blocks the connection based on the Policy Administrator's instruction. |
| **VPN** | Virtual Private Network | Encrypted tunnel over an untrusted network. Full tunnel sends all traffic through the gateway; split tunnel sends only corporate traffic. |
| **Remote access** | Secure Access | Connecting remote users and devices to internal resources through VPN, ZTNA, or remote desktop gateways with MFA, patching, and least privilege. |
| **Tunneling** | Secure Communication | Encapsulating one protocol inside another to protect or route traffic (TLS tunnels, IPsec, SSH tunnels). Inspect and restrict tunnels that bypass security controls. |
| **User management** | Access Management | Joining, moving, and leaving processes; provisioning and deprovisioning; role assignment; access reviews. |
| **Least privilege** | Access Principle | Grant only the rights and time needed for the task. Apply to users, services, devices, and AI agents. |
| **End-to-end encrypted messaging** | Secure Communication | Only sender and recipient can read message content; the service cannot. Metadata may still be visible, and endpoint compromise exposes plaintext. |
| **Out-of-band management** | Secure Communication | Separate management path or network (serial console, management Ethernet, dedicated VLAN, BMC) independent of production traffic. Survives production outages; never expose to the Internet. |
| **File transfer** | Secure Communication | Moving files with SFTP (SSH port 22), FTPS (TLS port 990), or SCP. Avoid FTP, TFTP, and unauthenticated shares; restrict and log transfers. |
| **SSE** | Security Service Edge | Cloud-delivered security stack placed near users: ZTNA, secure web gateway, CASB, and FWaaS (with DLP capabilities). Secures access to web, cloud, and private apps without backhauling traffic on-premises. |
| **SASE** | Secure Access Service Edge | Converges SSE (ZTNA, SWG, CASB, FWaaS) with WAN networking such as SD-WAN under a zero trust model. One cloud-delivered architecture for secure access and networking. |
| **gMSA** | Group Managed Service Accounts (gMSA) | Windows domain service accounts whose passwords are managed, rotated, and distributed automatically by Active Directory. Support multiple servers, avoid hardcoded service passwords, and use non-interactive logon. |
| **Least privilege access accounts** | Access Principle | Accounts configured with only the minimum rights needed. Use standard user accounts for daily work, separate admin accounts, JIT elevation, ephemeral credentials, and no shared admin accounts. |
| **Privilege creep** | Access Risk | Gradual buildup of permissions as users change roles, join groups, or receive temporary access. Counter with access reviews, expiry, group audits, and removing unused rights. |
| **Defense in depth** | Security Principle | Layered controls across people, process, and technology so no single failure exposes the organization. |

> **Architecture Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Cloud shared by organizations with common policy/compliance | **Community cloud** |
> | Services from two or more cloud providers | **Multicloud** |
> | Provider patches servers; code runs on events | **Serverless / FaaS** |
> | Small independent services communicating by APIs | **Microservices** |
> | Infrastructure defined in version-controlled files | **IaC** |
> | No external network connection at all | **Air-gapped network** |
> | One-way data flow enforced by hardware | **Data diode / unidirectional gateway** |
> | VLANs, subnets, ACLs, microsegmentation | **Logical segmentation** |
> | Separate cables, switches, and devices | **Physical segmentation** |
> | Device allows traffic when it fails | **Fail-open** |
> | Device blocks traffic when it fails | **Fail-closed** |
> | Domain-managed service account with automatic password rotation | **gMSA** |
> | Cloud security stack: ZTNA, SWG, CASB, FWaaS | **SSE** |
> | SSE plus SD-WAN under zero trust | **SASE** |
> | Evaluates policy and makes allow/deny decision | **PDP / Policy Engine** |
> | Physically allows or blocks the session | **PEP** |
>
> - SSE is the security half; SASE is SSE plus WAN/network convergence. If the scenario lists ZTNA, SWG, CASB, and SD-WAN together, pick SASE.
> - Fail-open favors availability (safety or uptime critical). Fail-closed favors security (high-protection zone). Choose deliberately and document it.
> - gMSA is for Windows services, not interactive user accounts. Use a regular least-privilege account with PAM for human privileged access.
> - Logical segmentation can fail through misconfiguration; physical segmentation or a data diode provides a stronger guarantee at higher cost.

---

## 54. Resilience, Recovery, and Site Security - V8 (3.4)

### Sites and Platform Diversity

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Hot site** | Alternate Site | Fully equipped facility with live data replication and staff ready to switch over in minutes to hours. Highest cost, lowest recovery time. |
| **Warm site** | Alternate Site | Partially equipped facility with power, connectivity, and some hardware ready; current data must be restored. Hours to days to recover. Medium cost. |
| **Cold site** | Alternate Site | Space with power and connectivity only. All hardware, software, and data must be installed and restored. Lowest cost, longest recovery time (days to weeks). |
| **Environmental** | Site Consideration | Facility conditions and controls: power, cooling, ventilation, fire suppression, flood protection, physical security, and geographic placement. Environmental services shrink from hot to cold sites. |
| **Geographic dispersion** | Resilience Strategy | Placing systems, backups, and sites in physically separate regions so a regional disaster cannot take out both primary and recovery capability. |
| **Platform diversity** | Resilience Strategy | Mixing operating systems, vendors, hardware, and hypervisors so a single vulnerability or vendor failure cannot compromise or halt everything. |
| **Vendor platform diversity** | Platform Diversity | Using multiple vendors for cloud, network, security, and hardware to avoid common-mode failure and lock-in. |
| **Hardware diversity** | Platform Diversity | Using different hardware models or suppliers to reduce the impact of a shared firmware or component flaw. |
| **Virtualization diversity** | Platform Diversity | Using more than one hypervisor or virtualization platform so a hypervisor exploit does not affect every workload. |
| **Multicloud** | Resilience Strategy | Spreading workloads across cloud providers for resilience, reduced lock-in, and access to different services. |
| **Defense in depth** | Resilience Strategy | Layered technical, administrative, and physical controls so failure of one layer does not cause total compromise. |

### Redundancy and Power

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Load balancing** | Redundancy | Distributes client requests across multiple servers for scalability and availability. If one node fails, others absorb the load. |
| **Clustering** | Redundancy | Presents multiple servers as one logical resource with shared data and automatic failover. Common for databases and file servers. |
| **Autoscaling** | Redundancy / Scalability | Automatically adds or removes compute capacity based on demand. Improves availability and cost efficiency in cloud environments. |
| **High availability (HA)** | Resilience | Redundant hardware, network, power, and sites designed to keep services running despite component failure. |
| **Failover** | Resilience Mechanism | Automatic transfer of workload to a standby component, cluster node, or site when the primary fails. Tested regularly. |
| **UPS** | Uninterruptible Power Supply | Battery backup that supplies immediate power during an outage, bridging the gap until a generator starts or systems shut down cleanly. |
| **RPS** | Redundant Power Supply | Multiple power supply units in a device, often hot-swappable, with separate power feeds. One failure does not power down the device. |
| **Power generator** | Power Resilience | Diesel, propane, or natural gas generator providing extended power during a long outage. Starts too slowly to replace a UPS. |
| **Surge protector** | Power Resilience | Diverts excess voltage to ground to protect equipment from spikes. Rated by joule absorption and let-through voltage. |
| **PDU** | Power Distribution Unit | Rack power distribution device; managed PDUs monitor load and can remotely switch outlets. |
| **RAID** | Redundant Array of Independent Disks | Disk redundancy through mirroring (RAID 1) or parity (RAID 5/6). Survives disk failure but is not a backup - it cannot undo deletion or corruption. |
| **Storage redundancy** | Resilience | Replication, mirroring, snapshots, and erasure coding that keep data available after a storage component failure. |
| **Replication** | Resilience | Copies data continuously or near-continuously to another system, storage array, or site. Synchronous for consistency, asynchronous for distance. |

### Backups and Recovery

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Retention** | Backup Policy | How long backups are kept. Driven by compliance, legal, and business needs; longer retention increases storage cost and exposure. |
| **Immutability** | Backup Protection | Backup copies cannot be altered or deleted for a defined period (WORM, object lock). Key defense against ransomware. |
| **Scope** | Backup Policy | What is backed up: servers, databases, SaaS data, endpoints, configuration, and identities. Missing scope creates unrecoverable gaps. |
| **Restoration testing** | Backup Validation | Actually restoring data (full or partial recovery test) to verify backups work and meet RTO/RPO. Backup success logs are not proof of restore capability. |
| **Full backup** | Backup Type | Copies all selected data. Simplest restore; most storage and time per backup. |
| **Differential backup** | Backup Type | Copies changes since the last full backup. Restore needs the last full plus the latest differential. |
| **Incremental backup** | Backup Type | Copies changes since the last backup of any type. Fastest backup, slowest restore (full plus every incremental). |
| **Snapshot** | Recovery Mechanism | Point-in-time copy of a VM, volume, or filesystem. Fast rollback; not a substitute for off-site backup. |
| **Journaling** | Recovery Mechanism | Logs changes so incomplete transactions can be undone or replayed after a crash. |
| **Deduplication** | Storage Efficiency | Stores one copy of duplicate file, block, or byte chunks and replaces duplicates with pointers. Saves storage and backup bandwidth. |
| **3-2-1 rule** | Backup Best Practice | Three copies of data, on two different media types, with one copy off-site. |

### Testing, Continuity, and Capacity

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Failover testing** | Resiliency Testing | Deliberately fails a primary component or site to confirm the standby takes over without unacceptable disruption. |
| **Simulation** | Resiliency Testing | Controlled, realistic exercise (disaster drill, red team attack, or full operational test) that tests response under pressure. More disruptive than a tabletop. |
| **Parallel processing** | Resiliency Testing | Runs primary and backup systems simultaneously to compare output and confirm the backup can handle the workload before cutover. |
| **Tabletop exercise** | Resiliency Testing | Discussion-based walkthrough of a scenario with no production impact. Tests plans, communication, and decision-making. |
| **DR** | Disaster Recovery | Restoring IT systems, applications, and data after a disaster or major outage. Technical, narrower than business continuity; uses the DR plan (DRP). |
| **BC** | Business Continuity | Keeping critical business functions running during and after disruption. Broader than DR; includes people, facilities, processes, and communications; uses the BC plan (BCP). |
| **COOP** | Continuity of Operations | Narrower component focused on keeping essential organizational functions running immediately after disruption. Tested with tabletop exercises and drills. |
| **BIA** | Business Impact Analysis | Identifies mission-essential functions, dependencies, and impact of disruption; sets MTD, RTO, RPO, and WRT. Prerequisite for BC and DR planning. |
| **Capacity planning** | Resilience Planning | Forecasts people, technology, and infrastructure needs using trend analysis, simulation modeling, and benchmarking. Prevents under-capacity overload and over-capacity waste. |
| **Trend analysis** | Capacity Planning Method | Uses historical patterns to forecast future resource demand. |
| **Simulation modeling** | Capacity Planning Method | What-if models that estimate how systems perform under different load or growth scenarios. |
| **Benchmarking** | Capacity Planning Method | Compares capacity and performance against industry best practice or peer metrics. |

### Recovery Metrics

| Metric | Full Name | What It Measures |
|---|---|---|
| **RTO** | Recovery Time Objective | Maximum acceptable downtime after disruption. "How fast must we restore service?" Drives recovery infrastructure. |
| **RPO** | Recovery Point Objective | Maximum acceptable data loss, measured in time. "How old can the recovered data be?" Drives backup frequency and replication. |
| **MTTR** | Mean Time to Repair | Average time to repair or restore a system after failure. Lower is better. |
| **MTBF** | Mean Time Between Failures | Average operating time between failures for a repairable system. Higher means more reliable. |
| **MTD** | Maximum Tolerable Downtime | Longest outage a business function can tolerate before irrecoverable harm. Sets the recovery ceiling. |
| **WRT** | Work Recovery Time | Time to reintegrate, test, and verify after systems return. RTO + WRT must be less than or equal to MTD. |
| **MTTF** | Mean Time to Failure | Expected lifespan of a non-repairable component. |
| **MTTD** | Mean Time to Detect | Average time to discover an incident. SOC detection metric. |

> **Resilience and Recovery Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Live data, fully equipped, failover in minutes | **Hot site** |
> | Equipment ready, data must be restored, hours to days | **Warm site** |
> | Empty space with power and connectivity only | **Cold site** |
> | Backups cannot be altered or deleted during retention | **Immutability** |
> | Restore a full or partial backup to prove it works | **Restoration testing** |
> | Deliberately fail the primary to test takeover | **Failover testing** |
> | Run primary and backup systems side by side | **Parallel processing** |
> | Discussion-based scenario with no systems touched | **Tabletop exercise** |
> | Full operational drill mimicking a real disaster | **Simulation** |
> | Max acceptable downtime | **RTO** |
> | Max acceptable data loss in time | **RPO** |
> | Average repair time | **MTTR** |
> | Average operating time between failures | **MTBF** |
> | Longest outage before business failure | **MTD** |
> | Time to verify and reintegrate after restore | **WRT** |
> | Automatically add capacity as demand rises | **Autoscaling** |
> | Two power supplies fed from separate sources | **RPS / dual supply** |
> | Battery covers immediate outage until generator starts | **UPS** |
>
> - RTO = downtime; RPO = data loss. Fastest recovery (hot site) costs the most; slowest (cold site) costs the least.
> - A backup is a copy. Redundancy (RAID, replication, clustering) is high availability, not a backup, because it replicates corruption and deletion too.
> - DR restores IT. BC keeps the whole business running. COOP keeps essential functions running during the disruption. BIA sets the targets for all three.
> - Restoration testing is the only proof that backups restore. Test restores must be part of the backup policy, not an afterthought.

---

## 55. Data Protection and the Data Life Cycle - V8 (3.3)

### Data Types

| Term | What It Is |
|---|---|
| **Structured data** | Organized in a fixed schema of rows and columns (databases, spreadsheets, transaction records). Easy to query with SQL; inflexible. |
| **Unstructured data** | No predefined schema: email, documents, images, video, chat, and audio. Requires advanced analysis tools to classify and search. |
| **Semi-structured data** | Has tags, labels, or metadata but no rigid table schema (JSON, XML, logs). |
| **Human-readable data** | Plain text and documents directly understood by people. Easier to monitor, filter, and leak. |
| **Non-human-readable data** | Binary, encrypted, or encoded data requiring software or a key to interpret. Protected with encryption, access control, and inspection tools. |
| **Regulated data** | Data protected by law or regulation: PII, PHI, financial records, cardholder data, children's data. Non-compliance brings penalties. |
| **Trade secret** | Proprietary, valuable business information (formula, process, customer list, pricing) protected by law and NDAs. |
| **Intellectual property (IP)** | Creations of the mind: patents, copyrights, trademarks, source code, designs. Legal protections apply. |
| **Legal data** | Attorney-client communications, litigation strategy, contracts, legal advice. Often privileged. |
| **Financial data** | Earnings, forecasts, bank records, salary, transactions. Regulated (SOX, GLBA) and a fraud target. |
| **Child/minor data** | Personal data about children; stricter consent and retention rules (COPPA, GDPR). |
| **Privacy data** | Personally identifiable or sensitive information whose exposure violates privacy rights and grants data-subject rights (access, correction, erasure). |
| **Confidential data** | Business information such as trade secrets, IP, and financials with confidentiality obligations; it does not grant privacy rights to individuals. |

### Data States

| State | When It Applies | Primary Protections |
|---|---|---|
| **Data at rest** | Stored on disk, database, backup media, USB, or cloud storage. | Encryption (full-disk, database, file, object), access controls, key management. |
| **Data in transit** | Moving across a network between systems, users, or clouds. | TLS, IPsec, VPN, HTTPS, SFTP, encrypted messaging. |
| **Data in use** | Actively processed in memory, CPU cache, or an application. | Secure enclaves and trusted execution environments, memory encryption, access controls, application security, DLP. |

### Data Classifications

| Classification | What It Means |
|---|---|
| **Public** | Unclassified data intended for anyone. Disclosure is harmless, though integrity and availability may still matter (press releases, marketing). |
| **Private** | Internal-only data for a limited audience, such as general internal memos or non-sensitive employee records. |
| **Sensitive** | Personal or business data requiring protection because exposure could harm the subject or organization (HR records, internal financials, special-category personal data). |
| **Confidential** | Sensitive internal information shared only with authorized parties or under NDA; significant harm if disclosed. |
| **Secret** | Government or highly restricted classification: disclosure could seriously damage national security or the organization; need-to-know only. |
| **Top secret** | Highest government classification: disclosure could cause exceptionally grave damage; tightly restricted and monitored. |
| **Restricted** | Highest internal commercial classification: highly confidential; stringent access controls and limited distribution (keys, source code, executive strategy). |
| **Critical** | Data whose loss, alteration, or exposure would severely damage the organization or operations: core IP, credentials, tokens, configuration, financial records. |
| **Proprietary** | Company-owned intellectual property (designs, code, formulas). |

### Methods Used to Secure Data

| Method | What It Does | Data State / Notes |
|---|---|---|
| **Encryption** | Transforms data into unreadable ciphertext; requires a key to decrypt. | At rest, in transit, and in use (enclaves). |
| **Hashing** | One-way digest for integrity verification and password storage. Cannot be reversed. | At rest; pair with salting for passwords. |
| **Masking** | Conceals values with fictional characters while keeping format and length (for example, ending in ****1234). | Non-production copies, displays, test data. |
| **Tokenization** | Replaces sensitive data with a random token; original stored in a secure vault. Reversible by the tokenization system. | Payment systems, PCI scope reduction. |
| **Deidentification** | Removes or alters personal identifiers so data cannot be linked back to an individual. Umbrella for anonymization, pseudonymization, masking, and tokenization. | Analytics, research, data sharing. |
| **Data transpose (transposition)** | Reorders elements, columns, or characters to hide meaning without changing the values. A form of obfuscation, not encryption. | Obfuscation. |
| **Obfuscation** | Makes data or code difficult to understand or reverse engineer. Includes masking, tokenization, data transpose, steganography, and code obfuscation. | Any state; not a substitute for encryption. |
| **Filtering** | Selects, blocks, or removes data by rules (DLP, content filtering, web filtering, egress filtering). | Prevents unauthorized data flows. |
| **Segmentation** | Divides networks, applications, or data sets to limit exposure and blast radius. | At rest and in use. |
| **Permission restrictions** | Enforces least privilege through ACLs, RBAC, MAC, ABAC, and rule-based access controls. | At rest and in use. |
| **DRM** | Digital Rights Management: controls copying, editing, printing, and distribution of digital content. | Protects copyrighted or sensitive files. |
| **DLP** | Data Loss Prevention: discovers, classifies, and blocks unauthorized transfer of sensitive data across endpoints, email, web, and cloud. | Data in use, in transit, at rest. |

> **Deidentification Decision Rule:**
>
> - "Reversible with a vault, payment data" = **Tokenization**. "Fictional values that keep the format, test environments" = **Masking**. "Reversible with a mapping table, research or sharing" = **Pseudonymization**. "Irreversible, cannot re-link" = **Anonymization**. "Umbrella term for removing identifiers" = **Deidentification**. "Reorder values to hide meaning" = **Data transpose**.

### Data Protection Roles

| Role | Who / What | Responsibility |
|---|---|---|
| **Data owner** | Business executive or senior manager | Decides data classification, permitted use, access rules, and protection requirements. Accountable for the data. A business role, not an IT role. |
| **Data custodian** | IT or security staff | Implements the owner's and controller's rules: storage, backups, encryption, access provisioning, and technical safeguards. |
| **Data steward** | Data management or business team | Maintains data quality, accuracy, consistency, metadata, and proper use. |
| **Data operator** | Day-to-day user or system operator | Enters, updates, and processes data under documented procedures. |
| **Data controller** | Organization (GDPR) | Determines the purposes, conditions, and means of processing personal data; accountable for lawful processing. |
| **Data processor** | Organization or vendor (GDPR) | Processes personal data only on the controller's documented instructions (cloud host, payroll provider). |
| **Data subprocessor** | Third party hired by a processor | Handles part of the processing on behalf of the processor (hosting, payment support). Requires contract flow-down and monitoring. |
| **Data subject** | Individual | The person the personal data is about; holds privacy rights (access, correction, erasure). |

### Data Handling, Geofencing, and Location

| Term | What It Does |
|---|---|
| **Endpoints** | Devices where data is created, viewed, stored, or transferred. Protect with disk encryption, DLP agents, endpoint controls, patching, and access controls. |
| **Marking and labeling** | Applying visible labels, headers, watermarks, or metadata that identify classification and handling requirements. Enables users and tools to apply the right controls. |
| **Geofencing** | Enforcing geographic boundaries on access, storage, or replication using GPS, IP geolocation, MDM policies, or cloud region controls. |
| **Data location** | Where data is physically or logically stored: data center, cloud region, availability zone, or jurisdiction. |
| **Data placement** | The architecture decision about which store, region, or service holds which data, based on classification, sovereignty, latency, and legal requirements. |
| **Data sovereignty** | Data is subject to the laws of the country where it is stored or processed. |
| **Data localization** | Legal or policy requirement to keep data within specific national or regional boundaries. |
| **Geolocation** | Location attributes tied to data, devices, or users; used to enforce regional restrictions and detect anomalous access. |
| **Geographic restrictions** | Controls that block storage or access from specific countries or regions. |

### Data Management Life Cycle

| Stage | What Happens |
|---|---|
| **Creation** | Users, sensors, or applications generate data. Classify, label, and apply handling controls at capture. |
| **Management** | Organize, store, and maintain data with access controls, encryption, backups, quality checks, and retention rules. |
| **Distribution** | Share or transfer data internally or externally with permissions, encryption, DLP, and contractual controls. |
| **Retention** | Keep data only for required legal, regulatory, or business periods; review and purge when no longer needed. Legal hold suspends deletion. |
| **Disposal** | Permanently delete, sanitize, or destroy data and media so it cannot be recovered (wipe, degauss, cryptographic erase, shredding, incineration). |

### Data Compliance Categories

| Category | Examples / Requirements |
|---|---|
| **Standards** | PCI DSS for cardholder data, ISO/IEC 27001/27002, NIST, HIPAA Security Rule, GDPR. |
| **Health data** | PHI and medical records protected by HIPAA and similar laws; strict access and breach notification. |
| **Personal information** | PII and sensitive personal data protected by GDPR, CCPA, and privacy laws; data-subject rights apply. |
| **Financial** | Bank, payment, tax, and financial-reporting data protected by PCI DSS, SOX, GLBA, and fraud laws. |
| **Child/minor data** | Data about children protected by COPPA, FERPA, and GDPR; verifiable consent and limited collection. |
| **Intellectual property** | Designs, code, trade secrets, and copyrighted works protected by IP law and NDAs. |
| **Legal data** | Contracts, litigation, and privileged communications protected by attorney-client privilege and legal hold. |

> **Data Protection Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Fixed rows and columns, SQL queries | **Structured data** |
> | Email, video, chat with no schema | **Unstructured data** |
> | JSON, XML, logs with tags but no rigid table | **Semi-structured data** |
> | Encrypted, binary, needs software to read | **Non-human-readable data** |
> | Being processed in RAM or CPU cache | **Data in use** |
> | Stored on disk, backup, or cloud bucket | **Data at rest** |
> | Moving across a network | **Data in transit** |
> | Highest government classification, grave damage | **Top secret** |
> | Business executive decides classification | **Data owner** |
> | IT applies backups, encryption, and access rules | **Data custodian** |
> | Maintains data quality and metadata | **Data steward** |
> | Enters and updates data daily | **Data operator** |
> | Determines why and how personal data is processed | **Data controller** |
> | Processes personal data on controller's instructions | **Data processor** |
> | Hired by a processor to handle part of processing | **Data subprocessor** |
> | Label or watermark showing classification | **Marking and labeling** |
> | Restrict storage to a geographic region | **Geofencing / data placement** |
> | Reorder values without changing them | **Data transpose** |
> | Umbrella for removing identifiers | **Deidentification** |
>
> - Owner, custodian, steward, and operator are operational roles. Controller, processor, and subprocessor are GDPR privacy roles. The controller decides why; the processor acts on instructions.
> - Data transpose rearranges values; masking replaces them; tokenization replaces them with a reference to a vault; hashing is one-way; encryption is reversible with a key.
> - Retention sets how long data is kept; legal hold suspends deletion when litigation is anticipated.

---

## 56. Change Management - V8 (1.2)

Change management is the controlled process for planning, approving, testing, and implementing changes so security, availability, and compliance are not broken by good intentions.

### Business Processes Impacting Security Operations

| Term | Full Name / Category | What It Does |
|---|---|---|
| **CAB** | Change Advisory Board | Cross-functional committee of stakeholders that reviews change requests for risk, impact, and feasibility and can approve, defer, or reject them. |
| **Approval process** | Change Governance | Formal authorization before implementation. Prevents unauthorized changes; defines who can approve normal, standard, and emergency changes. |
| **Ownership** | Change Accountability | A named change owner is accountable for implementation, risk management, communication, testing, and rollback. |
| **Stakeholders** | Change Governance | Parties affected by or interested in the change. Must be notified and may need to approve or test. |
| **Impact analysis** | Change Planning | Assessment of effects on users, business processes, dependencies, security, compliance, and cost before the change is approved. |
| **Test results** | Change Evidence | Documented evidence from a test or staging environment that the change works, does not break dependencies, and passes security checks. |
| **Backout planning** | Change Safety | Documented procedure to restore the prior state if the change fails. Prepared and tested before implementation. |
| **Fail forward** | Change Strategy | Fix a failed change with a new corrective change rather than rolling back. Requires approval, testing, and clear ownership. |
| **Maintenance window** | Change Scheduling | Pre-agreed low-activity period when changes, downtime, and restarts are allowed. Minimizes business disruption. |
| **SOP (Standard Operating Procedure)** | Procedure | Written step-by-step instructions for performing a routine task consistently and correctly by any qualified operator. |

### Technical Implications of Changes

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Allow lists** | Application / Change Control | Explicitly permitted software, hardware, hashes, or change types. Everything else is denied. More restrictive and secure; hash-based allow lists break when patched binaries change. |
| **Deny lists** | Application / Change Control | Explicitly prohibited software, hardware, changes, or people. Everything else is allowed. Easier to maintain but requires constant updates. |
| **Restricted activities** | Change Control | High-risk actions requiring extra scrutiny or higher approval: firewall changes, disabling controls, encryption changes, production access, or bulk deletions. |
| **Downtime** | Technical Impact | Planned or unplanned service interruption. Scheduled in maintenance windows, communicated to users, and minimized. |
| **Service restart** | Technical Impact | Restarting an OS service or daemon to apply configuration or updates. Brief interruption; dependent services may also fail. |
| **Application restart** | Technical Impact | Restarting the application tier or process. May drop sessions, clear caches, or require a service restart. |
| **Legacy applications** | Technical Impact | Outdated, unsupported, or heavily customized apps that are hard to patch or test. May need virtualization, emulation, compensating controls, and extensive testing. |
| **Dependencies** | Technical Impact | Other systems, services, or data flows that rely on the changed component. Map them; a small change can cascade into outages. |
| **Updating diagrams** | Documentation | Revising network, architecture, data-flow, and dependency diagrams after a change so they stay accurate for operations, incident response, and audits. |
| **Updating policies/procedures** | Documentation | Revising policies, SOPs, runbooks, and training materials when a change alters rules or steps. |
| **Change documentation** | Documentation | Record of what changed, when, by whom, why, approvals, test results, and outcome. Audit trail. |
| **Configuration baseline** | Configuration Management | Approved, documented standard configuration. Changes are measured against it and drift is detected. |
| **Version control** | Documentation | Tracks revisions to code, configuration, IaC, diagrams, and documents; enables rollback, comparison, and audit (Git, SVN). |

> **Change Management Decision Rules:**
>
> | If the question says... | Answer |
> |---|---|
> | Who reviews and approves changes | **CAB / approval process** |
> | Who is accountable for the change outcome | **Change owner** |
> | How to undo a failed change | **Backout plan** |
> | Fixing a failed update with a new corrective change | **Fail forward** |
> | Pre-approved low-traffic time for changes | **Maintenance window** |
> | High-risk change needing extra approval | **Restricted activity** |
> | Only approved software can run | **Allow list** |
> | Block known-bad software | **Deny list** |
> | Old application with no vendor support | **Legacy application** - compensate and test |
> | Restarting the app tier drops sessions | **Application restart** |
> | Other systems rely on the changed service | **Dependencies** |
> | Diagram is stale after a firewall change | **Updating diagrams** |
> | Track and roll back configuration changes | **Version control** |
>
> - A backout plan must exist before implementation. Fail forward is the deliberate alternative when rollback is impossible or riskier.
> - Allow lists are more secure than deny lists. Deny lists are easier to start but never complete.
> - Updating diagrams and procedures is part of the change, not optional cleanup. Stale documentation breaks incident response and audits.

---

## 57. Identity, Authentication, and Access Management - V8 (4.5)

### Access Control Models and Policies

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Logical/technical access policies** | Access Policy | System-enforced controls: OS permissions, ACLs, roles, firewall rules, conditional access. Enforced by technology, not people. |
| **Administrative/business access policies** | Access Policy | Governance controls: eligibility, approval, review, revocation, and accountability for access. Often organization-wide or departmental. |
| **Rule-based access control** | Access Control Model | Access decided by system-enforced rules, often independent of identity (router ACLs, conditional access). |
| **Role-based access control (RBAC)** | Access Control Model | Access assigned through job roles or groups; users inherit role permissions. Only role owners edit role permissions. |
| **Attribute-based access control (ABAC)** | Access Control Model | Finest-grained: Boolean policy on subject, object, and context attributes (department, time, device posture, location). |
| **Time-based access** | Access Control Model | Access limited by time of day, session duration, temporary membership expiry, or impossible-travel checks. |
| **MAC (Mandatory Access Control)** | Access Control Model | System-enforced labels and clearances that users cannot change. Read down, no write down; compartments enforce need-to-know (SELinux, AppArmor). |
| **DAC (Discretionary Access Control)** | Access Control Model | Resource owner sets ACLs and may transfer ownership. Flexible and common (standard file permissions), weaker centrally. |
| **JIT (Just-in-Time) access** | Access Control Model | Grants elevated rights on demand for a specific task, briefly, with approval, logging, and automatic revocation. No standing privilege. |

### Accounts, Provisioning, and Access Review

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Provisioning** | Identity Lifecycle | Creating accounts and assigning access: verify identity, issue credentials, supply hardware and software, train on policy, assign least-privilege permissions, flag privileged accounts. |
| **Deprovisioning** | Identity Lifecycle | Removing access at departure or role change: strip roles and groups, revoke tokens and sessions, disable or delete accounts, recover devices and credentials, wipe company data. |
| **Identity proofing** | Identity Assurance | Verifying a person's identity before issuing credentials, using identity documents, background checks, or trusted verification services. |
| **Permissions assignments and implications** | Authorization | Permissions are direct or inherited through groups and roles. Excess permissions expand blast radius and enable privilege escalation and lateral movement. Apply least privilege and separation of duties. |
| **Least privilege access accounts** | Authorization Principle | Accounts with only the rights required. Use standard accounts for daily work, separate admin accounts, JIT elevation, and no shared accounts. |
| **Privilege creep** | Authorization Risk | Gradual accumulation of rights through role changes, temporary assignments, and group nesting. Counter with periodic access reviews and expiry. |
| **Access review** | Access Governance | Periodic or event-driven review of who has access to what, compared to role requirements and policy. Removes excess rights and orphaned accounts. |
| **Account auditing** | Access Governance | Comparing accounts, permissions, and group memberships against policy and baselines; often at least annually. Detects privilege creep and stale accounts. |
| **Policy report** | Access Reporting | Report that flags accounts or passwords that violate policy: noncompliant passwords, stale accounts, privileged accounts, exceptions. |
| **Compromised credential monitoring** | Credential Security | Checking credentials against breach data, dark web leaks, and authentication anomalies; forcing a reset and requiring MFA when compromise is suspected. |

### Account Types (4.5)

| Account Type | What It Is |
|---|---|
| **User** | Standard account for everyday work with minimal rights. No administrative privilege. |
| **Privileged** | Account with elevated rights that can install software, change security settings, or manage systems and data. |
| **Privileged - Global** | Domain or enterprise-wide administrative account (domain admin, enterprise admin) with control across the environment. Highest risk; use sparingly and monitor. |
| **Privileged - Local** | Administrative account scoped to a single system or workstation. Lower blast radius than global admin. |
| **Service** | Non-human account used by an application, service, or scheduled task. Use least privilege, managed passwords (gMSA), and disable interactive logon. |
| **Third-party** | External vendor, contractor, or partner account. Time-limited, least privilege, monitored, and removed when the relationship ends. |
| **Emergency access** | Break-glass privileged account for outages or authentication failure. Sealed or vaulted credentials, monitored use, tested, and disabled when not needed. |

### Authentication, MFA, and Passwords

| Term | Full Name / Category | What It Does |
|---|---|---|
| **MFA** | Multifactor Authentication | Requires two or more different factor types: something you know, have, are, do, or somewhere you are. Factors must be independent. |
| **Hard token** | MFA Factor | Dedicated hardware that generates or stores credentials: OTP token, smart card, certificate, or FIDO security key. Resistant to endpoint malware, but can be lost. |
| **Soft token** | MFA Factor | Software-based OTP generated by an authenticator app or sent by SMS or email. Convenient, but SMS/email can be intercepted and devices can be infected. |
| **Biometrics** | MFA Factor | Something you are: fingerprint, face, iris, voice. Enrollment creates a template; verification compares a rescan within tolerance. |
| **FRR (False Rejection Rate)** | Biometric Metric | Legitimate user is rejected (Type I error). Inconvenience. |
| **FAR (False Acceptance Rate)** | Biometric Metric | Impostor is accepted (Type II error). Security breach, usually more serious. |
| **CER (Crossover Error Rate)** | Biometric Metric | Point where FRR equals FAR. Lower CER means a more reliable biometric system. |
| **OTP** | One-Time Password | Single-use code valid for one login or short period. Time-based (TOTP) or counter-based (HOTP). Vulnerable to phishing and interception if not bound to the session. |
| **Backup codes** | MFA Recovery | Single-use recovery codes issued at enrollment. Store securely offline; they bypass normal MFA if stolen. |
| **Passkeys** | Passwordless Credential | Phishing-resistant FIDO2/WebAuthn public-key credential bound to a domain. Private key stays on the device or secure enclave and is unlocked by biometric or PIN; the service stores the public key. Can sync across a user's devices. |
| **Passwordless** | Authentication Model | Removes passwords as a knowledge factor using FIDO2/WebAuthn, passkeys, platform authenticators (Windows Hello, Face ID), or roaming security keys. |
| **Password managers** | Credential Tool | Create, store, and autofill unique strong credentials in an encrypted vault protected by a master password. Risks: weak master password, fake-site autofill, malicious extension, vendor breach. |
| **Password best practices** | Policy / Practice | Long unique passwords or passphrases stored in a manager, screened against breached lists, never reused, protected with MFA, and changed on suspected compromise. |
| **Length** | Password Practice | Minimum number of characters. Longer passphrases increase entropy and resist brute force more than complexity alone. |
| **Complexity** | Password Practice | Requirements for character classes (upper, lower, digit, symbol). Useful only when paired with length and breached-password screening. |
| **Reuse** | Password Practice | Using the same password on multiple accounts. Defeated by unique credentials; reuse enables credential stuffing after a breach. |
| **Expiration** | Password Practice | Maximum lifetime of a password, after which it must be changed or sign-in is blocked. Modern guidance favors long lifetimes with compromise detection and MFA rather than arbitrary frequent rotation. |
| **Age** | Password Practice | How long a password has existed. Minimum age can prevent cycling through history to reuse an old password; aging approaches can warn or force a change at next sign-in. |
| **Federation** | Identity Architecture | Trust relationship where an identity provider (IdP) authenticates users and a service provider (SP) trusts its signed claims. Used for partners, suppliers, and customers. |
| **SSO** | Single Sign-On | One authentication grants access to multiple applications. Reduces password fatigue but makes the IdP a high-value target; protect with MFA and monitoring. |
| **SAML** | Security Assertions Markup Language | XML-based federated web SSO standard. The IdP issues signed assertions (claims) over HTTPS/SOAP; the SP validates the signature and grants access. |
| **LDAP** | Lightweight Directory Access Protocol | Protocol for querying and authenticating against directory services (Active Directory). Port 389; LDAPS 636. Not a web federation protocol. |
| **OAuth** | Open Authorization | Authorization framework for delegated API access. Issues access tokens without sharing the password. Authorization, not authentication. |
| **OIDC** | OpenID Connect | Identity layer on top of OAuth 2.0 that adds an ID token and authentication. "Log in with Google." |
| **SCIM** | System for Cross-domain Identity Management | Standard for automated user provisioning and deprovisioning across SaaS and identity systems. |

> **IAM Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Anything accessing RDP at 2 AM is denied by a system rule | **Rule-based access control** |
> | Department, device posture, and location conditions in policy | **Attribute-based access control** |
> | Permission expires or applies only during shift hours | **Time-based access** |
> | Labels and clearances, no write down | **MAC** |
> | File owner sets permissions | **DAC** |
> | Elevation approved for one task, auto-revoked | **JIT access** |
> | Login with Google | **OIDC** |
> | Enterprise XML SSO, signed assertions, IdP to SP | **SAML** |
> | Delegated API access token, not authentication | **OAuth** |
> | Directory lookup, port 389/636 | **LDAP** |
> | Device-bound phishing-resistant public-key login | **Passkey / passwordless** |
> | Hardware key or smart card | **Hard token** |
> | Authenticator app or SMS code | **Soft token** |
> | Legitimate user rejected by fingerprint scanner | **FRR (Type I)** |
> | Impostor accepted by face scanner | **FAR (Type II)** |
> | Break-glass account for outage | **Emergency access** |
> | Account with rights across the whole domain | **Privileged global account** |
> | Rights accumulated over years of role changes | **Privilege creep** |
> | Vendor account still active after contract ended | **Deprovisioning / access review** |
>
> - A passkey is a type of passwordless credential. "Passwordless" is the broader model; passkeys are its most common implementation.
> - OAuth authorizes; OIDC authenticates; SAML federates browser SSO; LDAP queries a directory; SCIM provisions accounts.
> - Access reviews and account audits catch privilege creep and orphaned accounts. Emergency access is monitored and tested, never shared.
> - MFA is only strong when the factors are independent and phishing-resistant. SMS and push prompts can be intercepted or fatigued. Passkeys/FIDO2 are resistant to phishing and MFA fatigue.

---

## 58. Monitoring, Logging, and Investigation - V8 (4.4, 4.8)

### Monitoring Activities (4.4)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Monitoring computing resources** | Monitoring Scope | Watching systems (servers, endpoints), applications, and infrastructure (network, cloud, storage) for availability, health, and security events. |
| **Log aggregation** | Monitoring Activity | Collecting logs from many sources into one platform (SIEM), normalizing fields and timestamps (UTC), and correlating events across systems. |
| **Alerting** | Monitoring Activity | Rules and correlation logic that turn log events or thresholds into notifications, cases, or tickets. Outcomes include log-only, alert, or alarm. |
| **Scanning** | Monitoring Activity | Proactive discovery, enumeration, vulnerability scanning, and configuration assessment. Findings are prioritized and rescanned after remediation. |
| **Archiving** | Monitoring Activity | Moving logs to long-term protected storage with retention and rotation for compliance, forensics, and threat hunting. |
| **Reporting** | Monitoring Activity | Scheduled, ad hoc, or compliance reports on security posture, incidents, control effectiveness, and trends. |
| **Alert tuning** | Monitoring Activity | Refining rules, thresholds, filters, suppression, and routing to reduce false positives without increasing false negatives. Document changes and review analyst feedback. |
| **Benchmarks** | Monitoring Tool / Baseline | Secure configuration templates (for example, CIS Benchmarks) used by compliance scans to compare systems against an approved baseline. |
| **Agents vs agentless** | Collection Architecture | Agent-based: software on the host reports detailed local telemetry, works off-network, but adds management overhead. Agentless: network probes, APIs, or remote queries without installing software; easier but less detailed. |
| **SIEM** | Tool | Security Information and Event Management: aggregates, correlates, alerts, reports, and retains logs. Passive detection and investigation platform. |
| **Antivirus** | Tool | Endpoint malware protection using signatures, heuristics, and behavior analysis. Modern endpoint protection adds EDR/XDR response. |
| **DLP** | Tool | Data Loss Prevention: discovers and classifies sensitive data and blocks unauthorized transfer via endpoint, network, email, and cloud. |
| **Vulnerability scanners** | Tool | Identify known vulnerabilities, missing patches, and misconfigurations across hosts, networks, and applications. |
| **Orchestration (SOAR)** | Tool | Security Orchestration, Automation, and Response: links tools and runs playbooks to enrich alerts and perform response actions such as blocking an IP or disabling an account. |
| **Packet analyzer** | Tool | Captures and decodes network packets (Wireshark, tcpdump). Provides full packet content for deep traffic inspection and forensics. |
| **Automated alerts** | Monitoring Output | System-generated notifications or tickets triggered by rules, thresholds, or machine learning. Require triage and tuning. |
| **Port mirroring (SPAN)** | Network Monitoring | Switch feature that copies traffic from selected ports or VLANs to a monitoring port for an IDS, packet analyzer, or capture host. May drop packets under load. |
| **Network TAP** | Network Monitoring | Passive hardware splitter that copies all frames, including malformed ones, without competing for switch resources. |
| **Dashboards** | Monitoring Visualization | Visual real-time view of alerts, metrics, health, and trends for analysts and managers. |
| **NMS** | Network Management System | Collects SNMP, syslog, NetFlow, and API data from network devices; monitors availability, performance, and health; alerts on deviations. |
| **Monitoring / alerting** | Control Capability | Continuous visibility plus notification so suspicious activity is detected and routed for response. |
| **Deception and disruption** | Monitoring Support | Honeypots, honeynets, honeyfiles, honeytokens, and canary accounts that alert on unauthorized access and waste attacker time. A DNS sinkhole redirects malicious traffic. |

### Monitoring Protocols (4.4)

| Protocol | Full Name | What It Does |
|---|---|---|
| **NetFlow** | Network Flow Metadata | Cisco-originated flow record format: source and destination IP, ports, protocol, bytes, packets, duration. Shows who talked to whom, not payload content. |
| **IPFIX** | IP Flow Information Export | IETF open-standard successor to NetFlow. Exports flow records; 5-tuple (src IP, dst IP, protocol, src port, dst port) or 7-tuple adds interface and type of service. |
| **SNMP** | Simple Network Management Protocol | Polls device health and state (UDP 161) and receives unsolicited traps (UDP 162). SNMPv3 adds authentication and encryption; v1/v2c send community strings in cleartext. |
| **Syslog** | System Logging Protocol | Standard transport for sending log messages to a central host (UDP 514; Syslog over TLS 6514). Message has PRI (facility and severity 0-7), header, and body. Severity 0 is emergency, 7 is debug. |
| **SCAP** | Security Content Automation Protocol | NIST suite for automated vulnerability and configuration assessment: CVE (vulnerabilities), CPE (platforms), CCE (configuration items), OVAL (checks), and XCCDF (benchmarks). |

### Log and Trace Data Types (4.8)

| Log / Trace Type | What It Records |
|---|---|
| **Access and accounting - logical** | Logical access: who logged in or accessed which system, application, file, or record, and when. Accounting records what they did after access. |
| **Access and accounting - physical** | Physical access: badge swipes, door entry, visitor logs, and CCTV events showing who entered restricted areas and when. |
| **Device logs** | Events from routers, switches, firewalls, access points, IDS/IPS appliances, and other infrastructure devices. |
| **Server logs** | Server OS events: user activity, file access, errors, service changes, configuration changes, and security events. |
| **Application logs** | Application-generated events: errors, transactions, user actions, authentication events, and business logic events. |
| **Authentication logs** | Logons, logoffs, failed attempts, privilege requests, MFA events, and account changes (for example, Windows 4624 success, 4625 failure). |
| **Communication / trace logs** | Communication metadata: source and destination addresses, ports, protocols, timing, session records, and flow data. |
| **Audit logs** | Security-relevant events with success and failure outcomes, used for compliance, accountability, and investigations. |
| **Endpoint logs** | Host security telemetry from EPP, EDR, XDR, antivirus, host firewall, HIDS, and script-block logging. |
| **Network logs** | Firewall, proxy, DNS, IDS/IPS, switch, and flow logs showing network traffic and access attempts. |
| **Metadata** | Properties about data: file timestamps, author, size, permissions, geolocation; web headers and cookies; email headers and routing. |

### Investigation Data Sources, Evidence, and Techniques (4.8)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Data sources** | Investigation Inputs | Vulnerability scans, automated reports, NetFlow/IPFIX, surveillance footage, security tools, dashboards, packet captures, plus logs, memory, file-system artifacts, and HR, accounts, or legal records. |
| **Vulnerability scans** | Data Source | Reports of known vulnerabilities and missing patches per host; show exposure and baseline gaps. |
| **Automated reports** | Data Source | System-generated summaries of alerts, threat levels, incident volume, control effectiveness, and compliance status. |
| **Surveillance footage** | Data Source | CCTV video used to verify physical access, tailgating, theft, or who was at a facility during an incident. |
| **Security tools** | Data Source | Alert and log output from SIEM, EDR, IDS/IPS, DLP, antivirus, and firewalls. |
| **Packet captures (PCAP)** | Data Source | Full packet headers and payloads recorded on the network for protocol analysis, exfiltration evidence, and IOC extraction. |
| **File/log integrity** | Evidence Integrity | Hashing logs and files (SHA-256), centralizing collection, restricting access, write-protecting storage, and synchronizing clocks so tampering or gaps are detectable. |
| **System image** | Forensic Artifact | Complete preserved copy of a system for analysis: memory dump, disk bit-level copy, or VM/container snapshot. |
| **Memory dump** | System Image | Capture of RAM before power loss. Contains running processes, connections, encryption keys, cached credentials, injected code, and fileless malware artifacts. Use Volatility and follow order of volatility. |
| **Bit-level copy** | System Image | Forensic disk image made with a write blocker (dd, dcfldd) that copies every sector, including slack and unallocated space. Hash the source and image and compare. |
| **Snapshot** | System Image | Point-in-time capture of a VM or container including memory, disk, processes, connections, users, and configuration. Fast but tied to the virtualization platform. |
| **Write blocker** | Forensic Tool | Hardware or software that prevents writes to evidence media during imaging and analysis. |
| **Order of volatility** | Forensic Principle | Collect the most volatile evidence first, roughly: CPU registers and cache -> RAM -> swap and temporary files -> disk -> remote logs and monitoring data -> archival media and printouts. |
| **Chain of custody** | Evidence Documentation | Record of who collected, when, where, from where, who handled, and how evidence was stored. Tamper-evident bags and signatures. Any break can make evidence inadmissible. |
| **E-discovery** | Legal Process | Identifying, preserving, collecting, processing, reviewing, and producing electronically stored information (ESI) for litigation. Uses de-duplication, keyword or semantic search, tagging, and disclosure to both parties. |
| **Preservation** | Evidence / Legal | Protecting evidence or data from alteration or deletion: legal hold, write blockers, hashing, isolated secure storage, and documented collection. |
| **Legal hold** | Legal Process | Suspends routine retention deletion for data relevant to anticipated litigation or investigation. |
| **Stakeholders** | Investigation Roles | HR for personnel and employment issues; Accounts for financial, payroll, and fraud records; Legal for privilege, holds, law enforcement, and regulatory obligations. |
| **Log-parsing techniques** | Analysis Method | Extracting structured fields (date, user, IP, event ID, action, status) from raw logs using regex, delimiters, JSON/CSV parsers, normalization, and correlation. Reads message data plus metadata and normalizes to UTC. |
| **Hash** | Evidence Integrity | Cryptographic digest used to prove evidence or logs were not altered. MD5/SHA-1 for legacy comparison, SHA-256 for integrity. |
| **Metadata analysis** | Analysis Method | Examining file timestamps and attributes, web headers/cookies, and email headers to reconstruct events and identify spoofing. |

> **Monitoring and Investigation Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Who accessed what and when | **Access log** |
> | What the user did after logging in | **Accounting log** |
> | Failed logons and privilege requests | **Authentication log** |
> | Router, switch, firewall, and AP events | **Device log** |
> | EDR, antivirus, host firewall telemetry | **Endpoint log** |
> | Full packet content, payload inspection | **Packet capture / packet analyzer (pcap)** |
> | Who talked to whom, ports, bytes, duration only | **NetFlow / IPFIX** |
> | Device pushes an unsolicited threshold alert | **SNMP trap** |
> | Unsolicited log message sent to central host | **Syslog** |
> | Automated configuration and vulnerability checks with XCCDF/OVAL | **SCAP** |
> | Copy switch traffic to a monitoring port | **Port mirroring (SPAN)** |
> | Poll device CPU, memory, and interface status | **SNMP / NMS** |
> | Capture RAM before shutdown | **Memory dump (order of volatility)** |
> | Full forensic copy of every disk sector | **Bit-level copy** |
> | Point-in-time VM state including memory | **Snapshot** |
> | Record of everyone who handled evidence | **Chain of custody** |
> | Preserve data for a lawsuit, filter and produce ESI | **E-discovery / preservation** |
> | HR, payroll, or legal records needed in an investigation | **HR / Accounts / Legal stakeholders** |
>
> - NetFlow/IPFIX = metadata about conversations. Packet capture = full content. Packet analyzer = the tool that reads captures.
> - SIEM collects and correlates logs. SOAR automates response. NMS monitors network device health. They overlap only in dashboards and alerting.
> - Agent-based collection gives deep local detail and works off-network; agentless is faster to deploy but shallower.
> - Order of volatility: collect RAM before disk; disk before archived logs and backups. Chain of custody proves integrity from collection to court.
> - Access logs say who got in. Accounting logs say what they did once inside.

---

## 59. Incident Response - V8 (4.7)

### Lifecycle and Preparation

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Incident response (IR)** | Process | The organized process for preparing for, detecting, containing, eradicating, recovering from, and learning from security incidents. |
| **Preparation** | IR Phase | All pre-incident work: policy and plan, roles, tools, secure communications, asset inventory, hardening, training, testing, and playbooks. |
| **Training** | Preparation Activity | Building team and organization readiness: reporting, cooperation, communication, technical skills, and role-specific practice. |
| **Testing** | Preparation Activity | Validating the IR plan through tabletop exercises, walkthroughs, simulations, and restore/failover tests. |
| **Tabletop exercises** | Testing Type | Discussion-based facilitated walkthrough of a scenario (ransomware, breach, outage). No production systems touched; cheapest; tests plans, roles, and communication. |
| **Playbooks** | Preparation Artifact | Scenario-specific SOP from alert detection through lessons learned (ransomware, DDoS, data exfiltration, BEC). A runbook gives exact commands, tools, and validation steps. |
| **Simulation** | Testing Type | Hands-on exercise in a realistic or sandboxed environment. Red team attacks, blue team defends, white team coordinates and evaluates. Tests technical capability under pressure. |
| **Roles** | Preparation Element | Defined responsibilities: CIRT/CSIRT/CERT, SOC, first responder, incident manager or commander, analysts and forensic investigators, legal, HR, PR/communications, and executive leadership. Use a need-to-know call list and out-of-band communication. |
| **Out-of-band communication** | Preparation Element | Separate communication channel (phone bridge, secure app, secondary email) not visible to an attacker who may have compromised normal email. |

### Identification and Investigation

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Identification** | IR Phase | Detecting, validating, triaging, and classifying an event to confirm whether it is an incident and set priority. |
| **Detection** | IR Activity | Noticing a potential incident through alerts, logs, IDS/IPS, threat hunting, employee or customer reports, or vendor and government advisories. |
| **Analysis and triage** | IR Activity | Correlating indicators, confirming a true positive or dismissing a false positive, and prioritizing based on data value and integrity, downtime, economic and publicity impact, scope, detection time, and recovery time. |
| **Internal advisory** | Identification Communication | Notice to internal staff and stakeholders about affected systems, IoCs, and immediate actions. Need-to-know; sent through out-of-band channels. |
| **External advisory** | Identification Communication | Notice to customers, partners, regulators, or the public about a threat or incident. Reviewed by legal, compliance, and PR before release. Also advisories published by CISA, NCSC, ENISA, and vendors. |
| **Threat hunting** | Proactive Detection | Proactively searching for attacker TTPs and hidden threats that automated alerts missed, using hypotheses, intelligence, and the MITRE ATT&CK framework. |
| **Investigation** | IR Activity | Gathering and analyzing evidence to determine scope, root cause, affected systems and data, and attacker actions. |
| **Digital forensics** | Investigation Discipline | Collecting, preserving, and analyzing digital evidence to a court standard. Must remain unbiased, repeatable, documented, and integrity-verified. |
| **Order of volatility** | Forensic Principle | Collect most volatile evidence first: CPU registers and cache -> RAM -> swap/temp -> disk -> remote logs -> archival media and printouts. |
| **Preservation** | Evidence Handling | Protecting evidence from alteration or destruction: legal hold, write blockers, hashing, bit-level copies, tamper-evident storage, and chain of custody. |
| **Chain of custody** | Evidence Documentation | Documented record of collection, handling, transfer, and storage. Any gap undermines admissibility. |
| **E-discovery** | Legal Process | Identifying, preserving, collecting, reviewing, and producing electronically stored information for litigation. |
| **Legal hold** | Legal Process | Suspends normal data deletion when litigation or investigation is anticipated; triggered by legal order or litigation notice. |
| **Write blocker** | Forensic Control | Prevents any write to evidence media during acquisition and analysis. |
| **Hashing** | Evidence Integrity | Hashing the source and the forensic image proves the copy is identical and unaltered. |

### Containment Through Recovery

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Containment** | IR Phase | Limiting the scope and damage of an incident while preserving evidence. Weighs cost, risk, tipping off the attacker, and notification needs. |
| **Quarantine** | Containment Method | Restricting a suspicious file, email, device, or application from interacting with other systems - isolating it pending analysis. |
| **Isolation** | Containment Method | Separating an affected host, account, application, or network segment from production (unplug cable, disable switch port, firewall block, disable account, segment VLAN). Do not power off if memory evidence matters. |
| **Negotiation** | Containment / Response Decision | Communicating with ransomware or extortion actors. High risk; involve legal, law enforcement, and CISA. Weigh data value, attacker reliability, sanctions, and payment consequences. Payment guarantees neither recovery nor silence. |
| **Eradication** | IR Phase | Removing the cause: deleting malware and attacker tools, closing the attack path, patching, resetting credentials, and rebuilding compromised systems. |
| **Recovery** | IR Phase | Restoring systems and data from clean backups, testing functionality and security, reconnecting cautiously, monitoring for recurrence, and re-auditing controls. |
| **Reconstitution** | Recovery Activity | Rebuilding systems from clean images, removing malicious files, and restoring correct baselines before returning to service. |

### Notification, Reporting, and Post-Incident

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Notification** | IR Communication | Telling required parties about the incident: internal leadership, legal, HR, board, affected customers, regulators, and law enforcement. |
| **External reporting** | IR Communication | Formal reporting outside the organization. Required by law, regulation, or contract; reviewed by legal and communications. |
| **Stakeholders** | Notification Audience | Boards, executives, employees, partners, investors, and media. Each receives tailored, need-to-know communication. |
| **Customers** | Notification Audience | Affected customers and individuals who need to know about data exposure, service impact, and protective steps (for example, credit monitoring). |
| **Law enforcement** | Notification Audience | FBI, CISA, or local police for criminal activity, ransomware, fraud, or threats to critical infrastructure. Coordinate with legal and preserve evidence. |
| **Mandatory reporting** | Legal Requirement | Legally required breach notices and regulatory reports: GDPR supervisory authority within 72 hours of awareness, HIPAA individuals without unreasonable delay and no later than 60 days, state breach laws, SEC disclosure, and sector regulators. |
| **Breach notification** | Legal Requirement | Telling affected individuals, regulators, and sometimes media when personal, health, or financial data is exposed. Content covers what happened, data affected, likely consequences, and remediation. |
| **Lessons learned** | Post-Incident Activity | A blameless review with involved and uninvolved staff after recovery: what worked, what failed, and what to change in plans, tools, and training. |
| **Root cause analysis (RCA)** | Post-Incident Activity | Determining the underlying cause of the incident, not just what happened. Uses techniques such as Five Whys to expose permission, tuning, process, or control failures. |
| **PIR** | Post-Incident Reporting | Formal report after recovery: timeline, detection, affected systems and data, root cause, IoCs, TTPs, impact, response evaluation, and recommendations. Technical version for teams and risk summary for executives. Feeds preparation. |
| **Post-incident** | IR Phase | The final phase that turns the incident into improvement: lessons learned, RCA, PIR, and updates to plans, controls, and training. |

> **Incident Response Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Discussion-based scenario, no systems touched, cheapest | **Tabletop exercise** |
> | Hands-on realistic attack/defense exercise | **Simulation** |
> | Scenario-specific procedure from alert to lessons learned | **Playbook** |
> | Exact commands and validation steps for a task | **Runbook** |
> | Notice to staff about affected systems and immediate steps | **Internal advisory** |
> | Notice to customers, regulators, or the public | **External advisory / external reporting** |
> | Proactive hunt for hidden attacker TTPs | **Threat hunting** |
> | Collect RAM before disk | **Order of volatility** |
> | Document every person who handled evidence | **Chain of custody** |
> | Preserve data for litigation and produce ESI | **E-discovery / preservation** |
> | Restrict a suspicious host from the network without powering off | **Quarantine / isolation** |
> | Remove malware and close the attack path | **Eradication** |
> | Restore from clean backups and verify controls | **Recovery** |
> | Decide whether to pay a ransomware demand | **Negotiation** (legal and law enforcement involved) |
> | What should change to prevent recurrence | **Lessons learned / RCA / PIR** |
> | Underlying reason the incident occurred | **Root cause analysis (RCA)** |
> | Formal incident report after recovery | **PIR (post-incident reporting)** |
>
> - Containment limits spread; eradication removes the cause; recovery restores service. Never skip containment and jump straight to eradication.
> - Do not power off a compromised host during containment if memory evidence is needed. Isolate it from the network instead.
> - Tabletop is discussion only. Simulation is hands-on. Walkthrough sits in between and demonstrates steps in a sandbox.
> - RCA finds why it happened. Lessons learned improve the process. PIR documents the incident and recommendations for stakeholders.
> - Notification is not optional goodwill; mandatory reporting deadlines (GDPR 72 hours, HIPAA 60 days) are legal requirements.

---

## 60. Governance and Risk Management - V8 (5.1, 5.2)

### Governance Document Hierarchy (5.1)

| Artifact | What It Is | Mandatory? | Example |
|---|---|---|---|
| **Policy** | High-level statement of management intent: what and why. | Yes | "Sensitive data must be encrypted." |
| **Standard** | Specific, measurable requirement that implements policy: which requirement. | Yes | "Use AES-256 for data at rest." |
| **Procedure** | Step-by-step instructions for a specific task: how exactly. | Yes, for the task | "How to disable a leaver's account." |
| **Guideline** | Recommended best practice; optional judgment. | No | "Consider annual tabletop exercises." |

### Guidelines as Artifacts (5.1)

| Guideline Artifact | What It Is |
|---|---|
| **Benchmarks** | Consensus secure configuration baselines for specific products (CIS Benchmarks, DISA STIGs). Used to harden and audit systems. |
| **Advisories** | Notices of vulnerabilities, threats, and mitigations from vendors, CISA, NCSC, or researchers. Feed patch management and threat hunting. |
| **Implementation guides** | Practical how-to documents for applying a framework, control, or product securely (for example, NIST SP 800-53 or 800-63 guidance). |
| **Reference architecture** | Blueprint of components, relationships, data flows, and security controls for a solution or technology area. Speeds secure design and review. |

### Standards as Artifacts (5.1)

| Standard | What It Specifies |
|---|---|
| **Baselines** | Minimum approved secure configuration for a class of system (OS, server role, network device, cloud account). Establish, deploy, and maintain with drift monitoring. |
| **Passwords** | Password rules: length, complexity, history/reuse, age/expiration, hashing and salting, secure transmission, reset verification, MFA. |
| **Physical security** | Badge and visitor procedures, escorts, CCTV coverage, locked server rooms, clean desk rules, disposal, and access zones. |
| **RFC** | Request for Comments: a structured proposal for changing a protocol, system, policy, or control. Records purpose, scope, risk, plan, rollback, and approvals as an audit trail. IETF standards are also published as RFCs. |
| **Encryption** | Approved algorithms and key lengths (AES-256, TLS 1.2+/1.3), key generation, storage, rotation, revocation, and crypto module requirements. |

### Procedures and Plans (5.1)

| Artifact | What It Does |
|---|---|
| **SOP** | Standard Operating Procedure: documented steps for a routine, repeatable task. |
| **Runbooks** | Maintained operational steps for a recurring task or scenario such as malware containment or system recovery. |
| **BC** | Business Continuity plan: keeps critical business functions running during disruption. Covers people, facilities, processes, and communications. |
| **DR** | Disaster Recovery plan: restores IT systems, applications, and data after a disaster. Subset of BC; technical focus. |
| **COOP** | Continuity of Operations plan: keeps essential organizational functions running immediately after a disruption. |

### Security Policies (5.1)

| Policy | What It Governs |
|---|---|
| **BYOD** | Personally owned devices accessing organizational data: enrollment, encryption, authentication, remote wipe, and acceptable personal use. |
| **AUP** | Acceptable Use Policy: permitted and prohibited use of organizational systems and resources. Signed at onboarding. |
| **Clean desk** | Leaving no sensitive papers, notes, media, or unlocked screens unattended in workspaces. |
| **Information security** | Umbrella policy establishing the security program, roles, responsibilities, protection requirements, and consequences. Parent of other policies. |
| **Incident response** | Authority, escalation, reporting, triage, containment, investigation, communication, and notification during incidents. |
| **Data classification and retention** | Classification levels, labeling, handling rules, and how long each data category must be kept before disposal. |
| **Access control** | Who may access which resources, under what conditions, how access is approved, reviewed, and revoked. |
| **Data disposal** | Approved sanitization and destruction methods for media and devices at end of life. |
| **Vulnerability disclosure** | Safe, coordinated channel for researchers to report vulnerabilities; sets expectations for response and disclosure. |
| **Privacy** | Lawful collection, use, sharing, retention, protection, and subject rights for personal data. |
| **SDLC / change management** | Rules for secure development, code review, testing, and formal change approval. |

### Governance Operations

| Concept | What It Means |
|---|---|
| **External considerations** | Regulatory, legal, industry, local/regional, national, and global obligations that shape policy. |
| **Policy lifecycle** | Policies are created, approved, published, maintained, reviewed, revised, and retired. Review at least annually and after incidents, audits, or legal changes. |
| **Governance structures** | Board of directors sets risk appetite and accountability; security committee coordinates cross-functionally; centralized governance is consistent, decentralized is flexible, hybrid blends both. |
| **Due diligence** | Research and reasonable care before a decision or relationship (vendor selection, policy design). |
| **Due care** | Ongoing maintenance and reasonable action after a decision to keep controls effective. |
| **Acknowledgement** | User or employee confirms they read, understood, and will comply with a policy (AUP sign-off, training completion). |
| **Attestation** | Formal declaration that controls exist and operate as described, usually by management or an independent auditor. |

### Risk Identification, Assessment, and Analysis (5.2)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Risk identification** | Risk Process | Finding risks: threats, vulnerabilities, and business impact across assets and processes. Uses vulnerability assessments, penetration tests, audits, threat intelligence, brainstorming, interviews, and historical data. |
| **Asset identification** | Risk Identification | Inventorying assets (people, tangible, intangible, procedures) and classifying them by value, sensitivity, and criticality. |
| **Stakeholder ownership** | Risk Identification | Every asset and risk has a named business owner accountable for its protection and risk decisions. |
| **Risk assessment** | Risk Process | Ranking and evaluating risks by likelihood and impact. |
| **Scoring** | Risk Assessment | Assigning numeric or qualitative scores (low/medium/high, 1-5, CVSS, monetary values) to compare risks. |
| **Categorization** | Risk Assessment | Grouping risks by type (strategic, operational, financial, compliance/legal, cybersecurity, safety, environmental, reputational) and impact severity (FIPS 199 Low, Moderate, High). |
| **Risk analysis** | Risk Process | Examining causes, likelihood/probability, impact, current mitigations, and risk owner to understand each risk and choose a treatment. |
| **Impact** | Risk Analysis | Severity of harm if the risk occurs: financial, operational, reputational, legal, safety. |
| **Likelihood / probability** | Risk Analysis | Chance the risk occurs. Likelihood is often qualitative (low/medium/high); probability is quantitative (0-1 or percentage). |
| **Risk owner** | Risk Analysis | Leader accountable for assessing, mitigating, monitoring, and reporting a specific risk. |
| **Current mitigations** | Risk Analysis | Existing controls that reduce likelihood or impact; residual risk is what remains after them. |
| **Qualitative vs quantitative** | Risk Analysis | Qualitative uses judgment and rating scales (fast, subjective). Quantitative assigns monetary values and calculates SLE/ALE (objective, data-intensive). |
| **Risk register** | Risk Tracking | Master record of identified risks with description, impact, likelihood, score, owner, current controls, treatment, and status. Reviewed regularly. |
| **Risk matrix / heat map** | Risk Tool | Grid plotting likelihood against impact; heat map color-codes risk (red/yellow/green) for quick prioritization. |
| **KRI** | Key Risk Indicator | Leading metric that signals rising risk before an incident (for example, falling patch compliance). |
| **ERM / RCSA** | Risk Frameworks | Enterprise Risk Management integrates risk across the organization. Risk and Control Self-Assessment uses questionnaires and workshops to evaluate controls. |
| **Inherent risk** | Risk Concept | Risk before controls or mitigation are applied. |
| **Residual risk** | Risk Concept | Risk that remains after mitigation, transfer, or acceptance. Still evaluated, monitored, and owned. |
| **Risk exception** | Risk Documentation | Temporary, constraint-driven approval to operate above risk limits; requires executive approval and a review date. |
| **Risk exemption** | Risk Documentation | Documented acceptance that a requirement does not apply or is not mitigated by strategic choice; requires approval and periodic review. |

### Risk Treatment (5.2)

| Treatment | What It Does | Example |
|---|---|---|
| **Mitigate (Mitigating)** | Reduce likelihood or impact by adding or improving controls. | Patch, MFA, segmentation, backups, training. |
| **Transfer (Transferring)** | Shift financial risk to a third party; risk is not eliminated. | Cyber liability insurance, outsourcing with contractual liability. |
| **Avoid (Avoiding)** | Stop the activity that creates the risk. | Cancel an insecure product launch or risky project. |
| **Accept (Accepting)** | Acknowledge and retain residual risk with owner approval and monitoring. | Document and watch a low-rated risk on an isolated system. |

### Business-Level Risk Considerations (5.2)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **BIA** | Business Impact Analysis | Identifies mission-essential functions, dependencies, and disruption impact; sets MTD, RTO, WRT, and RPO. Prerequisite for BC and DR. |
| **Risk appetite** | Risk Governance | Amount and type of risk the organization is willing to accept to achieve objectives. Set by leadership. Postures: expansionary, conservative, neutral. |
| **Risk tolerance** | Risk Governance | Acceptable variation around risk appetite; operational boundary before escalation. |
| **Risk threshold** | Risk Governance | Specific point where risk exceeds tolerance and requires action. |
| **Stakeholder involvement** | Risk Governance | Business owners, executives, legal, and IT participate in risk decisions; risk is owned by the business, not only security. |
| **Management oversight** | Risk Governance | Senior leadership reviews risk posture, approves appetite, and holds owners accountable. |
| **Regulatory / Legal** | Risk Context | Compliance obligations and legal liability shape risk tolerance and treatment. |
| **SLE** | Single Loss Expectancy | Cost of one occurrence: Asset Value (AV) x Exposure Factor (EF). |
| **ALE** | Annualized Loss Expectancy | Expected yearly loss: SLE x Annualized Rate of Occurrence (ARO). |
| **ARO** | Annualized Rate of Occurrence | Expected number of occurrences per year (can be less than 1). |
| **AV / EF** | Asset Value / Exposure Factor | AV is asset worth; EF is percentage lost in one event. |
| **Risk reporting** | Risk Communication | Communicating risk status and trends to the board, executives, and risk committee; recommends treatment. |
| **Risk assessment types** | Timing | Ad hoc (event-driven), recurring (scheduled), one-time (project or acquisition), continuous (automated, real-time). |

> **Governance and Risk Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | High-level mandatory statement of intent | **Policy** |
> | Specific measurable requirement | **Standard** |
> | Step-by-step task instructions | **Procedure** |
> | Recommended, non-mandatory practice | **Guideline** |
> | Hardening checklist for a specific product | **Benchmark** |
> | Vendor or government vulnerability notice | **Advisory** |
> | Blueprint of components and controls for a solution | **Reference architecture** |
> | Non-binding statement of intent between parties | **MOU** |
> | Binding agreement with obligations | **MOA** |
> | Plan to restore IT after disaster | **DR** |
> | Plan to keep the business running | **BC** |
> | Organizational risk willingness set by leadership | **Risk appetite** |
> | Acceptable variation around appetite | **Risk tolerance** |
> | Risk remaining after controls | **Residual risk** |
> | Cost of one incident | **SLE = AV x EF** |
> | Expected yearly loss | **ALE = SLE x ARO** |
> | Buy cyber insurance | **Transfer** |
> | Stop the risky activity | **Avoid** |
> | Add controls to reduce likelihood or impact | **Mitigate** |
> | Document and monitor a low risk | **Accept** |
> | Temporary approved deviation above risk limit | **Risk exception** |
> | Permanent exclusion from a requirement | **Risk exemption** |
> | Identifies critical functions and sets recovery targets | **BIA** |
>
> - Policies and standards are mandatory. Guidelines are not. Procedures are mandatory for the task they describe.
> - Risk appetite is strategic and set by leadership. Risk tolerance is the operational variation allowed. Risk threshold is the trigger for action.
> - Transfer shifts financial impact only; the reputation and operational risk remain. Acceptance must be documented and owned.
> - Inherent risk is before controls. Residual risk is after controls. Exceptions are temporary; exemptions are permanent or long-term with approval.
> - Risk identification finds risks; risk analysis understands them; risk assessment ranks them; risk treatment selects a response.

---

## 61. Third-Party Risk and Vendor Agreements - V8 (5.3)

### Vendor Selection and Procurement

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Vendor selection** | Procurement | Defining requirements and risk criteria, performing due diligence, and choosing a provider that fits risk tolerance and business needs. |
| **EOI** | Expression of Interest | Early-stage request to gauge market interest and build a shortlist of suppliers. No detailed pricing. |
| **RFI** | Request for Information | Exploratory request for vendor capabilities, technologies, and market information. No pricing or commitment. Early stage. |
| **RFP** | Request for Proposal | Detailed request for solutions to a defined problem, scored on weighted criteria (not price alone). Later stage. |
| **RFQ** | Request for Quote | Request for pricing and delivery terms for well-defined goods or services. Evaluated mainly on cost. Late stage. |
| **Due diligence** | Vendor Selection | Research before signing: financial stability, reputation, capability, security posture, compliance, past performance, and supply chain. |
| **Conflict of interest** | Vendor Selection | Personal relationships, financial interests, competitive ties, or insider information that compromise impartial selection. Disclose and recuse. |
| **Pre-qualification / RFQual** | Vendor Selection | Screening suppliers on minimum financial, insurance, compliance, security, and capacity standards before detailed proposals. |

### Agreement Types

| Agreement | Full Name | What It Does |
|---|---|---|
| **NDA** | Non-Disclosure Agreement | Binding confidentiality agreement. Sign before sharing proprietary or sensitive information. |
| **MSA** | Master Service Agreement | Overarching legal contract establishing baseline terms (liability, payment, confidentiality) for all future work with a vendor. |
| **SOW** | Statement of Work | Specific project scope, deliverables, milestones, timeline, and pricing. References the MSA. |
| **SLA** | Service-Level Agreement | Contract defining measurable service levels (uptime, response time, resolution time) with remedies or penalties. |
| **SLO** | Service-Level Objective | Specific measurable target within an SLA (for example, 99.9% uptime or 15-minute response). |
| **MOU** | Memorandum of Understanding | Formal but usually non-binding statement of mutual intent, roles, and cooperation. Not a contract; no enforceable obligations. |
| **MOA** | Memorandum of Agreement | More formal than an MOU: documents binding terms, responsibilities, and obligations between parties. |
| **BPA** | Business Partners Agreement | Defines a business partnership: responsibilities, revenue sharing, investment, and exit terms. |
| **BAA** | Business Associate Agreement | HIPAA-required contract when a vendor handles PHI. |
| **DPA** | Data Processing Agreement | GDPR-required contract when a processor handles personal data on a controller's behalf. |
| **ISA** | Interconnection Security Agreement | Documents security requirements for connecting two organizations' networks. |

### Vendor Monitoring and Assessment

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Right to audit** | Contract Right | Clause allowing the organization to audit or review the vendor's controls, records, and operations. Negotiate into the contract. |
| **Service-level monitoring** | Vendor Monitoring | Tracking vendor performance against SLA and SLO metrics through reports and periodic reviews. |
| **Vendor registry** | Vendor Management | Central record of vendors, services, risk tier/criticality, contracts, assessments, attestation status, and monitoring history. |
| **Vendor assessment** | Vendor Risk | Evaluating the vendor's security posture before and during the relationship: questionnaires, evidence review, audits, site visits, and testing. |
| **Compliance attestation** | Vendor Assurance | Formal vendor declaration or independent report that controls meet a standard: SOC 2, ISO 27001, HIPAA, PCI DSS, or GDPR. |
| **Penetration testing** | Vendor Assessment Method | Authorized testing of vendor systems (or review of prior test reports) to validate security. Requires written authorization, scope, and rules of engagement. |
| **Independent assessment** | Vendor Assessment Method | Third-party auditor (not the org, not the vendor) evaluates controls. Most objective; SOC 2 Type II is typical. |
| **Evidence of internal audits** | Vendor Assessment Method | Vendor provides its own internal audit results and findings. Self-reported and needs validation. |
| **Supply chain analysis** | Vendor Assessment Method | Maps the vendor's own suppliers, subprocessors, hosting, and logistics to find upstream weak links. |
| **Site visits** | Vendor Assessment Method | Direct observation of the vendor's facilities and controls. |
| **Security questionnaires** | Vendor Assessment Method | Standardized assessment (SIG, CAIQ) covering policies, access control, incident response, recovery, compliance, training, breaches, and insurance. |
| **SOC reports** | Compliance Attestation | SOC 1 covers financial-reporting controls. SOC 2 covers security, availability, processing integrity, confidentiality, and privacy. Type I is design at a point in time; Type II is operating effectiveness over a period. |

### Limitations and Constraints (5.3)

| Constraint | What It Means |
|---|---|
| **Staffing limitations** | Too few staff, skills gaps, or turnover reduce assessment and monitoring capability. |
| **Resource availability** | Limited tools, budget, time, or infrastructure restrict what can be tested or monitored. |
| **Environment** | Disasters, unsafe conditions, or infrastructure limitations affect assessments and third-party operations. |
| **Legal and regulatory factors** | Changing laws, fines, sanctions, privacy rules, and sector regulations constrain vendor relationships and data handling. |
| **Geography/jurisdiction** | Data residency, privacy law, political instability, and cross-border legal differences affect where and how data is processed. |
| **Financial/ROI** | Vendor financial health, cost-benefit, switching cost, and return on investment drive decisions. |
| **Vendor lock-in** | Proprietary technology, data formats, or contracts make migration costly and reduce negotiating power. |
| **Assurance mechanisms** | Weak audits, certifications, reporting, or monitoring give little confidence in vendor controls. |

### Rules of Engagement (5.3)

| Term | What It Covers |
|---|---|
| **Rules of engagement (RoE)** | Formal agreement defining scope, authorization, permitted activities, timing, data handling, communication, reporting, and legal terms before any security testing or assessment. |
| **Scope** | Systems, networks, applications, and locations included or excluded from testing. |
| **Authorized activities** | What the assessor may do (scanning, exploitation, social engineering) and what is prohibited. |
| **Timing and notification** | Test windows, emergency contacts, and stop conditions. |
| **Reporting and data handling** | Deliverable format, confidentiality, evidence handling, and escalation path. |
| **Legal terms** | Indemnification, liability, insurance, and termination clauses protecting both parties. |

> **Third-Party Risk Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Early market interest, shortlist suppliers | **EOI** |
> | Exploratory capabilities, no pricing | **RFI** |
> | Detailed solution scored on weighted criteria | **RFP** |
> | Pricing for well-defined goods, mainly cost | **RFQ** |
> | Non-binding statement of intent | **MOU** |
> | Binding obligations and responsibilities | **MOA** |
> | Baseline legal terms for all future work | **MSA** |
> | Project deliverables, scope, and pricing | **SOW** |
> | Contractual commitment to uptime and response times | **SLA** |
> | Specific measurable target within the SLA | **SLO** |
> | Contract clause permitting an audit of the vendor | **Right to audit** |
> | Vendor says it meets SOC 2 or ISO 27001 | **Compliance attestation** |
> | Organization hires a tester for the vendor's systems | **Penetration testing of vendor** |
> | Independent auditor evaluates vendor controls | **Independent assessment** |
> | Vendor submits its own audit results | **Evidence of internal audits** |
> | Review vendor's upstream suppliers and subprocessors | **Supply chain analysis** |
> | Standardized vendor questionnaire (SIG, CAIQ) | **Security questionnaire** |
> | Vendor's security posture must be tracked over time | **Vendor registry / vendor monitoring** |
> | Formal scope and authorization before testing | **Rules of engagement** |
>
> - NDA first, then MSA, then SOW, then SLA/SLO. Due diligence happens before signing; vendor monitoring continues after.
> - MOU is intent (usually non-binding). MOA is a binding agreement. MSA is the master contract; SOW is the specific work order.
> - Compliance attestation is the vendor's assurance report. Independent assessment is done by an outside expert. Evidence of internal audits is self-reported.
> - Vendor lock-in is a constraint on exit, not a security control. Right to audit is negotiated before the relationship, not after an incident.

---

## 62. Compliance, Audits, and Assessments - V8 (5.4, 5.5)

### Compliance Training and Monitoring (5.4)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Compliance training** | Awareness | Role-appropriate training on laws, policies, and ethical obligations that keep the organization compliant. |
| **Data handling** | Compliance Training Topic | How to classify, access, share, store, transmit, retain, and dispose of data according to policy and law. |
| **AML/CTF** | Anti-Money Laundering / Counter-Terrorism Financing | Training on suspicious transactions, customer due diligence, sanctions, and reporting suspected money laundering or terrorist financing. |
| **Anti-bribery** | Compliance Training Topic | Rules on gifts, hospitality, facilitation payments, conflicts of interest, and reporting bribery concerns (FCPA and similar laws). |
| **Compliance monitoring** | Compliance Activity | Ongoing checks that controls and behavior meet legal, regulatory, and policy requirements: self-assessments, internal and external audits, regulatory inspections, and third-party due diligence. |
| **Attestations** | Compliance Evidence | Formal declarations by management or auditors that controls exist and operate as described. |
| **Acknowledgements** | Compliance Evidence | Signed or electronic confirmation that an employee read, understood, and will follow a policy or training (AUP sign-off, training completion). |
| **Due diligence** | Compliance Principle | Ongoing assessment and reasonable care that controls and third-party relationships are adequate. |
| **Due care** | Compliance Principle | Continued maintenance and reasonable action after a decision to keep controls effective. |
| **Compliance automation** | Compliance Tooling | Software that continuously checks configurations, access, and policies against requirements and collects evidence for audits. |
| **Internal reporting** | Compliance Reporting | Detailed operational compliance reports to executives, risk managers, security, and privacy officers. |
| **External reporting** | Compliance Reporting | High-level status reports to regulators, shareholders, customers, vendors, and partners as required. |
| **Reputational damage** | Non-Compliance Consequence | Loss of customer trust, negative press, and market position after a breach or compliance failure. |
| **Financial** | Non-Compliance Consequence | Fines, penalties, remediation costs, legal fees, and lost business. GDPR fines can reach 4% of global annual revenue. |
| **Legal** | Non-Compliance Consequence | Lawsuits, liability, consent orders, and criminal exposure for officers or the organization. |
| **Contractual** | Non-Compliance Consequence | Breach of contract, termination, contractual penalties, and indemnification obligations. Software licensing violations can revoke rights and bring fines. |
| **Sanctions** | Non-Compliance Consequence | Regulatory restrictions on business operations or on processing certain data. |
| **Loss of license** | Non-Compliance Consequence | Revocation of authority to operate in a regulated industry or market. |
| **Indemnification** | Contractual Consequence | Contract clause shifting liability for losses to the party at fault. |
| **Compliance** | Compliance Concept | Adherence to applicable standards, laws, regulations, and contracts through policies, procedures, controls, and technical measures. |

### Privacy and Legal Compliance (5.4)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Privacy** | Compliance Domain | Lawful and ethical collection, use, sharing, retention, and protection of personal data, plus honoring data-subject rights. |
| **Right to be forgotten** | Privacy Right (GDPR) | Data subject's right to request erasure of personal data when it is no longer necessary or lawful to keep ("right to erasure"). |
| **Opt-in or opt-out** | Consent Model | Opt-in requires affirmative consent before data is collected or shared (stronger privacy). Opt-out allows collection until the user objects (for example, CCPA sale opt-out). |
| **Data correction** | Privacy Right | Right to have inaccurate or incomplete personal data rectified. |
| **Processing restrictions** | Privacy Control | Limiting how data is used while a dispute, objection, or legal hold is pending, or marking it so it cannot be processed. |
| **Processing prevention** | Privacy Control | Right to object to or prevent certain processing, withdraw consent, or block processing entirely. |
| **Controller vs processor** | Privacy Roles | The controller determines why and how personal data is processed and is accountable. The processor acts only on the controller's documented instructions. Subprocessors are hired by the processor. |
| **Ownership** | Privacy Concept | Individuals retain rights and control over their personal data; organizations act as custodians and stewards, not owners. |
| **Data subject** | Privacy Subject | The individual whose personal data is processed. |
| **Data inventory** | Privacy Documentation | Catalog of personal data collected, purpose, legal basis, location, recipients, and retention period. Supports subject requests and minimization. |
| **Privacy policy** | Policy | Public and internal statement of how personal data is collected, used, shared, stored, protected, and retained. |
| **Privacy breach** | Incident Type | Loss or disclosure of personal or sensitive data. May require notification even if no confirmed misuse occurred. |
| **Data breach** | Incident Type | Unauthorized reading, modification, or deletion of any information, including corporate data and IP. |
| **Data retention requirements** | Legal / Policy | Minimum and maximum periods data must be kept by law, regulation, or business need. Afterward it must be securely disposed. |
| **Legal hold** | Legal Requirement | Obligation to preserve data relevant to litigation or investigation; suspends routine deletion and retention schedules. |
| **Legal orders** | Legal Requirement | Court orders, subpoenas, warrants, or regulatory demands to preserve, produce, or allow access to data. Consult legal and preserve evidence. |
| **Due process** | Legal Principle | Fair legal procedure: notice of allegations, right to respond, and lawful handling of evidence and discipline. |
| **Breach notification** | Legal Requirement | Notifying affected individuals, regulators, and sometimes media after a breach: GDPR supervisory authority within 72 hours of awareness; HIPAA individuals within 60 days; HHS and media for breaches affecting 500 or more. |

### Data Gathering and Scoping (5.5)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Data gathering** | Assessment Activity | Collecting evidence for an audit or assessment: configurations, access records, policies, traffic, vulnerability and incident data, and employee input. |
| **Sampling** | Data Gathering Method | Reviewing a representative subset (for example, a selection of servers for patch compliance) to draw conclusions quickly. Risk-based sampling focuses on high-risk areas. |
| **Questionnaires/surveys** | Data Gathering Method | Standardized written inputs on policies, awareness, compliance, and perceived risk. Scalable, but self-reported and needs validation. |
| **Interviews** | Data Gathering Method | Discussions with administrators, executives, and users to clarify processes and uncover undocumented practices. |
| **Assertion** | Data Gathering Evidence | Management or owner statement that a control exists or works. Preliminary evidence that still requires validation. |
| **Reference sources** | Assessment Frameworks | Recognized models used as a reference for testing and mapping findings: MITRE ATT&CK, Cyber Kill Chain, and Diamond Model. |
| **MITRE ATT&CK** | Reference Source | Knowledge base of real-world adversary tactics and techniques organized in a matrix with T-numbers. Maps what an attacker does. |
| **Cyber Kill Chain** | Reference Source | Lockheed Martin's seven sequential attack phases: reconnaissance, weaponization, delivery, exploitation, installation, command and control, actions on objectives. Maps attack stage. |
| **Diamond Model** | Reference Source | Intrusion analysis model relating four vertices: adversary, capability, infrastructure, and victim. Used for attribution and pivoting between elements. |
| **Scoping** | Audit / Assessment Planning | Defining boundaries, objectives, systems, locations, and exclusions so the assessment stays focused and achievable. |
| **Audit charter** | Governance Document | Formal document that authorizes an audit, defines its scope, authority, responsibilities, access rights, independence, and reporting lines. |
| **Frequency** | Audit Planning | How often an audit or assessment occurs. Risk-based: high-risk or regulated systems are audited more often or continuously; low-risk areas less often. |

### Engagement Types and Benchmarking (5.5)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Gap analysis** | Assessment Type | Compares the current posture against a framework, baseline, regulation, or target state and prioritizes remediation of the gaps. Findings are tracked to closure. |
| **Internal audits** | Engagement Type | Audits performed by the organization's own staff. Enable continuous monitoring, earlier detection, and lower cost, but may lack independence. |
| **Compliance assessment** | Internal Audit Type | Internal review of alignment with laws, regulations, standards, policies, and ethics. |
| **Audit committee** | Governance Body | Board-level or senior management committee that oversees internal audit, reviews findings, and ensures auditor independence from the teams they audit. |
| **Self-assessments** | Internal Audit Type | Internal experts or business units evaluate their own controls against set criteria. Less rigorous than independent audit; used between full audits. |
| **External audits** | Engagement Type | Independent outsiders evaluate controls and compliance. Provide impartial validation and catch issues internal teams miss. |
| **Examinations** | External Audit Type | Formal independent review by a regulator or auditor, sometimes without advance notice (for example, financial services examinations). More authoritative than an assessment. |
| **Assessments** | External Audit Type | Broad outside review of strategy, efficiency, risk, cybersecurity, and compliance against a framework. May not result in certification. |
| **Regulatory audits** | External Audit Type | Audits required or conducted by a government regulator (for example, HIPAA audit by HHS, PCI DSS assessment by a QSA). |
| **Independent third-party audits** | External Audit Type | Unbiased audit by an external firm with no relationship to the organization (CPA firms, specialized security firms). SOC 2 Type II is a common example. |
| **Benchmarking** | Assessment Method | Comparing the organization's metrics, maturity, and practices against peers, industry standards, or best practice (for example, peer breach detection time versus its own). |
| **Attestation** | Assurance Statement | Independent or management declaration that controls are accurate, reliable, and effective. SOC 1 covers financial-reporting controls; SOC 2 covers security, availability, processing integrity, confidentiality, and privacy. Type I is design at a point in time; Type II is operating effectiveness over a period. |

### Penetration Testing and Testing Types (5.5)

| Term | Full Name / Category | What It Does |
|---|---|---|
| **Penetration testing** | Security Assessment | Authorized simulation of an attacker to find exploitable weaknesses, validate risk, and test controls. Complements scanners by chaining and exploiting vulnerabilities. |
| **Known environment** | Pen Test Scope | Tester receives full information: architecture, configurations, source code, credentials. Formerly white box. Thorough coverage, less time on reconnaissance. |
| **Partially known environment** | Pen Test Scope | Tester receives limited information (for example, IP ranges or some documentation). Formerly gray box. |
| **Unknown environment** | Pen Test Scope | Tester receives little or no prior information and must perform extensive reconnaissance. Formerly black box. Most realistic outsider simulation. |
| **Physical penetration testing** | Pen Test Type | Attempts unauthorized physical access: lock picking, tailgating, badge cloning, social engineering. Tests physical and personnel controls. |
| **Offensive (red team)** | Pen Test Team | Simulates real-world attacker behavior to achieve an objective using any available technique. Tests detection and prevention. |
| **Defensive (blue team)** | Pen Test Team | Detects, responds to, and contains simulated attacks. Tests monitoring, alerting, and incident response. |
| **Integrated (purple team)** | Pen Test Team | Red and blue teams collaborate in real time, sharing TTPs to improve detection while testing. Maximum learning. |
| **White team** | Exercise Role | Coordinates the exercise, sets rules of engagement, and evaluates results. |
| **Reconnaissance** | Pen Test Phase | Information gathering before exploitation. Active or passive. |
| **Passive reconnaissance** | Recon Type | Gathers information without directly interacting with the target: OSINT, WHOIS, social media, job postings, DNS lookups. Target is unaware. |
| **Active reconnaissance** | Recon Type | Directly probes the target: port scanning, service enumeration, banner grabbing, DNS enumeration, vulnerability scanning. Generates traffic and is detectable. |
| **Functional testing** | Test Type | Asks whether the system works as intended: authentication, authorization, MFA, password policy, session expiration, encryption, input validation, access control. |
| **Behavioral testing** | Test Type | Asks how the system reacts to abuse: malformed inputs, race conditions, privilege escalation, session manipulation, workflow abuse, chained exploits. |
| **Related testing approaches** | Test Types | Security regression testing (fixed flaws stay fixed), adversarial testing (attack to measure resilience), chaos engineering (inject controlled failures), abuse-case driven development (design against attacker misuse), threat-informed testing (align tests with attacker TTPs). |

### Frameworks and Standards (5.5)

| Category | Examples |
|---|---|
| **Industry-based standards** | PCI DSS for card payment data, HIPAA Security Rule for protected health information, CIS Controls and Benchmarks for hardening. |
| **International standards** | ISO/IEC 27001 (ISMS requirements), ISO/IEC 27002 (control guidance), ISO/IEC 27017/27018 (cloud), NIST frameworks as reference models. |
| **Region-specific standards** | NIST CSF and NIST SP 800-115 in the US; GDPR in the EU; Cyber Essentials and the Computer Misuse Act in the UK; state and national privacy laws. |

> **Compliance and Audit Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Notice to staff about affected systems and immediate actions | **Internal advisory** |
> | Report to regulators, shareholders, or the public | **External reporting** |
> | Right to have inaccurate personal data fixed | **Data correction** |
> | Right to erasure under GDPR | **Right to be forgotten** |
> | Consent required before collection | **Opt-in** |
> | Data collected until user objects (CCPA sale) | **Opt-out** |
> | Suspend deletion because of litigation | **Legal hold** |
> | Dataset reduced to a representative subset | **Sampling** |
> | Standardized written questions | **Questionnaires / surveys** |
> | Direct conversation with administrators | **Interviews** |
> | Manager states a control exists, needs proof | **Assertion** |
> | Authorizes an audit and defines scope and authority | **Audit charter** |
> | Compare current state with target and list missing controls | **Gap analysis** |
> | Compare maturity against peer organizations | **Benchmarking** |
> | Board committee overseeing audit independence | **Audit committee** |
> | Regulatory inspection with little notice | **Examination** |
> | Full info given to tester | **Known environment** |
> | No info given to tester | **Unknown environment** |
> | Some information given to tester | **Partially known environment** |
> | Red and blue collaborate in real time | **Integrated (purple team)** |
> | Target unaware, OSINT only | **Passive reconnaissance** |
> | Port scanning the target | **Active reconnaissance** |
> | Does the control work as designed? | **Functional testing** |
> | How does it behave under abuse? | **Behavioral testing** |
>
> - Functional testing checks intended behavior (login, MFA, encryption). Behavioral testing probes misuse and edge cases (race conditions, chained abuse, privilege escalation).
> - Audit evidence is a hierarchy: assertion is weakest, then self-assessment, then internal audit, then independent third-party audit or regulatory examination.
> - Internal audits check the organization against its own policies and applicable requirements. External audits provide independent validation.
> - Gap analysis compares to a target framework; benchmarking compares to peers or industry metrics.

---

## 63. Security Awareness Training - V8 (5.6)

### Types of Training (5.6)

| Type | What It Is |
|---|---|
| **Initial/onboarding** | Delivered to new hires before or at the start of access: policies, culture, responsibilities, tools, and reporting channels. |
| **Ongoing** | Continuous refreshers and development throughout employment to keep awareness current. |
| **Targeted** | Focused instruction for a specific skill gap, role, technology, or compliance need (also called role-based training). |
| **Corrective** | Required after a policy violation, failed phishing simulation, incident, or performance deficiency. |
| **Offboarding** | Knowledge transfer, asset return, data protection reminders, and access revocation for departing staff. |
| **Role-based training** | Content matched to job function: finance gets wire-fraud and BEC training; IT admins get privileged access and secure administration; executives get spear-phishing and deepfake awareness. |

### Delivery Mechanisms (5.6)

| Mechanism | What It Does |
|---|---|
| **LMS** | Learning Management System: centralized modules, quizzes, and completion tracking at scale. |
| **Self-service portals** | On-demand knowledge base and microlearning for just-in-time learning and reference. |
| **One-to-one** | Personalized coaching or remediation for high-risk users. Effective but resource-intensive. |
| **One-to-many** | Classroom, webinar, or group sessions delivering consistent messaging to many people at once. |

### Reporting, Monitoring, and Effectiveness (5.6)

| Term | What It Does |
|---|---|
| **Metrics** | Measurements of program performance: training completion rate, phishing click rate, reporting rate, quiz scores, policy compliance, incident counts, repeat failures. |
| **Managerial reports** | Results summarized for leaders so they can target resources, follow up on gaps, and hold teams accountable. |
| **Personnel behavior risk scoring** | Scoring individual risk from repeated risky actions (failed simulations, weak passwords, policy bypass, unsafe browsing). Rising or stagnant scores trigger targeted or corrective training. |
| **Initial effectiveness** | Immediate knowledge gain measured by pre- and post-training assessments. |
| **Recurring effectiveness** | Long-term retention and sustained behavior change measured over time and through phishing simulations. |
| **Phishing simulations** | Simulated phishing emails that measure susceptibility and reinforce recognition. Click and credential-entry rates show gaps. |
| **Observations and feedback** | Manager input and real-world observations of employee behavior. |
| **Training completion rates** | Percentage of assigned staff who completed required training. An engagement and compliance metric. |
| **Improvement tracking** | Comparing metrics over time to show whether risky behavior is decreasing; reported to management. |
| **Training lifecycle** | Assess needs -> plan and design -> develop engaging content -> deliver -> evaluate and gather feedback -> reinforce with refreshers -> monitor and adapt. |

### Common Training Topics (5.6)

| Topic | What Training Covers |
|---|---|
| **Social engineering** | Recognizing phishing, vishing, smishing, quishing, pretexting, impersonation, and tailgating; verifying requests out of band; reporting suspicious contact. |
| **Emerging security topics** | New threats such as AI risks, deepfakes, cloud security, ransomware, zero trust, and privacy. |
| **Password and credential management** | Strong unique passphrases, password managers, MFA, passkeys, never reusing passwords, recognizing credential phishing, reporting suspected compromise. |
| **Remote work/teleworking/hybrid** | Secure home Wi-Fi, VPN use, physical workspace privacy, shoulder surfing, screen locking, safe data handling at home. |
| **BYOD** | Secure personal device use, MDM enrollment, encryption, updates, separating work and personal data, reporting loss or theft. |
| **Business email compromise (BEC)** | Recognizing executive or vendor impersonation, urgent payment or gift-card requests, out-of-band payment verification. |
| **Removable media and cables** | Risks of unauthorized USB drives, BadUSB, infected media, and malicious charging cables (juice jacking); policy on authorized media. |
| **Situational awareness** | Recognizing suspicious people, behavior, emails, and physical circumstances; knowing how and where to report. |
| **Operational security (OPSEC)** | Discipline about what is shared publicly or on social media, sensitive information handling, physical and communications security, and understanding what attackers can collect. |
| **Insider threat** | Recognizing warning signs (disgruntlement, unusual access, financial stress, policy violations) and reporting without fear of retaliation. |
| **Policies and handbooks** | Where to find security policies, how to read them, acknowledgement, and consequences of non-compliance. |
| **Personal devices and shadow IT** | Risks of unapproved apps, cloud services, VPNs, and AI tools; how to request approval for needed tools. |

### Phishing Campaigns and Behavior

| Term | What It Does |
|---|---|
| **Phishing campaign** | Simulated phishing messages sent to employees to measure susceptibility and deliver immediate training to those who fail. |
| **Click rate** | Percentage of recipients who clicked a link in a simulated phishing email. Key susceptibility metric. |
| **Reporting rate** | Percentage of recipients who reported the suspicious email to security. Higher is healthier culture. |
| **Responding to reported messages** | Defined workflow for a "Report Phishing" button or mailbox: security reviews, removes the message, and escalates if a real threat. |
| **Recognizing a phishing attempt** | Training on red flags: mismatched sender domain, urgency, unexpected attachment, generic greeting, credential request, hover-over URL check, lookalike domain, QR code in email. |
| **Anomalous behavior** | Behavior that deviates from normal baseline for a user or context; may signal account compromise or insider risk. |
| **Risky behavior** | Knowingly dangerous or policy-violating action: sharing passwords, disabling antivirus, plugging in unauthorized USB drives. |
| **Unexpected behavior** | Unusual action for that user or context that is not inherently wrong (finance user accessing engineering repos at 2 AM); may indicate compromise. |
| **Unintentional behavior** | Accidental action that creates risk with no malicious intent: emailing sensitive data to the wrong recipient, misconfiguring a cloud bucket. |

### Program Development

| Element | What It Involves |
|---|---|
| **Role-based training** | Content matched to role and risk rather than generic annual slides. |
| **Training frequency** | Annual minimum for most frameworks; high-risk roles quarterly; phishing simulations monthly or quarterly; corrective training after failures. |
| **Gamification** | Points, leaderboards, badges, and friendly competition to increase engagement and retention. |
| **Executive buy-in** | Leadership visibly supports and participates in security awareness; employees follow what leaders model. |
| **Clear reporting channels** | Employees know how and where to report (helpdesk, security hotline, "Report Phishing" button, SIEM ticket). |
| **Continuous program** | Awareness is ongoing, measured, and adapted to new threats; not a one-time annual event. |

> **Security Awareness Decision Rules:**
>
> | If the question describes... | Answer |
> |---|---|
> | Training for new hires before access | **Initial/onboarding training** |
> | Continuous refreshers through employment | **Ongoing training** |
> | Training after a policy violation or failed simulation | **Corrective training** |
> | Focused instruction for a skill gap or role | **Targeted / role-based training** |
> | Training for departing employees | **Offboarding training** |
> | Centralized modules, quizzes, completion tracking | **LMS** |
> | On-demand knowledge base | **Self-service portals** |
> | Personalized coaching for a high-risk user | **One-to-one** |
> | Classroom or webinar for a group | **One-to-many** |
> | Immediate knowledge gain after training | **Initial effectiveness** |
> | Long-term retention and behavior change | **Recurring effectiveness** |
> | Repeated risky actions produce a score | **Personnel behavior risk scoring** |
> | Percentage of employees who clicked simulated phish | **Click rate** |
> | Percentage of employees who reported suspicious email | **Reporting rate** |
> | Unknowingly violated policy by mistake | **Unintentional behavior** |
> | Deliberately plugged in unauthorized USB drive | **Risky behavior** |
> | Finance user logging in at 2 AM from a new country | **Unexpected behavior** |
> | Summarized results for leadership | **Managerial reports** |
>
> - Awareness training addresses the human layer. Technical controls enforce regardless of behavior. Both are required; training does not replace MFA, DLP, or filtering.
> - Risky = deliberate violation. Unexpected = out of character, possible compromise. Unintentional = accidental mistake.
> - High click rate is bad; high reporting rate is good. Track both and reward reporting.
> - Personnel behavior risk scoring identifies who needs targeted or corrective training; it is not a replacement for disciplinary or technical controls.

---

## 64. SY0-801 Acronyms and Final Quick Reference

### New or Notable SY0-801 Acronyms

| Acronym | Full Name | Quick Note |
|---|---|---|
| **AI** | Artificial Intelligence | Learning and generative systems; new attack surface and security tool. |
| **BIMI** | Brand Indicators for Message Identification | Displays a verified brand logo in email when SPF, DKIM, and DMARC pass. Builds trust; does not block spoofing by itself. |
| **CAPTCHA** | Completely Automated Public Turing test to tell Computers and Humans Apart | Human/bot challenge; abused with fake prompts and solved by AI. |
| **CWE** | Common Weakness Enumeration | Catalog of weakness types and root causes; CVE entries map to CWEs. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP address, mask, gateway, and DNS; rogue DHCP servers are an attack, DHCP snooping is a defense. |
| **EOI** | Expression of Interest | Early vendor market-interest request and shortlisting step. |
| **GBIC** | Gigabit Interface Converter | Hot-swappable transceiver converting electrical signals to fiber or copper gigabit links. |
| **gMSA** | Group Managed Service Accounts | AD-managed Windows service accounts with automatic password rotation. |
| **LLM** | Large Language Model | Generative AI model with prompt injection, data leakage, and hallucination risks. |
| **LMS** | Learning Management System | Central platform for security awareness modules, quizzes, and completion tracking. |
| **MOA** | Memorandum of Agreement | Binding agreement documenting obligations and responsibilities. |
| **NIC** | Network Interface Card | Hardware network adapter with a MAC address connecting a device to the network. |
| **OT** | Operational Technology | Systems controlling physical processes; safety and availability prioritized. |
| **PIR** | Post-Incident Reporting | Formal report after recovery covering timeline, root cause, impact, and recommendations. |
| **QR** | Quick Response | 2D barcode; quishing hides malicious links in QR codes. |
| **RCS** | Rich Communication Services | Carrier messaging upgrade over SMS/MMS with rich features and inconsistent encryption. |
| **RF** | Radio Frequency | Wireless signal vector; replay and jamming risks. |
| **RFC** | Request for Comments | Structured change proposal or, in networking, an IETF standards document. |
| **RFI** | Request for Information | Exploratory vendor capabilities request; no pricing. |
| **RFP** | Request for Proposal | Detailed solution proposal scored on weighted criteria. |
| **RFQ** | Request for Quote | Pricing and delivery request for well-defined goods. |
| **ROI** | Return on Investment | Cost-benefit measure for security and capacity investments. |
| **RPS** | Redundant Power Supply | Multiple power supplies with separate feeds; one failure does not power down the system. |
| **RTF** | Rich Text Format | Document format that can embed exploits; open in Protected View. |
| **SFP** | Small Form-factor Pluggable | Compact hot-pluggable network transceiver for fiber or copper; higher density than GBIC. |
| **SOP** | Standard Operating Procedure | Documented steps for performing a routine task consistently. |
| **SSE** | Security Service Edge | Cloud security stack: ZTNA, SWG, CASB, FWaaS. SASE adds WAN/SD-WAN. |
| **TOC** | Time-of-Check | The moment a condition or permission is verified. |
| **TOU** | Time-of-Use | The moment the checked resource is used; race condition occurs between TOC and TOU. |
| **VNC** | Virtual Network Computing | Remote desktop protocol (RFB), often weak or unencrypted; tunnel and restrict. |
| **WIPS** | Wireless Intrusion Prevention System | Monitors wireless for rogue APs, evil twins, and malicious associations; can block or deauthenticate. |
| **SASE** | Secure Access Service Edge | SSE plus SD-WAN/WAN convergence under zero trust. |
| **EPSS** | Exploit Prediction Scoring System | Probability a CVE is exploited in the wild within 30 days. |
| **IPAM** | Internet Protocol Address Management | Tracks IP allocation and finds unmanaged devices. |
| **SLO** | Service-Level Objective | Measurable target inside an SLA (uptime, response time). |
| **DoS / DDoS** | Denial of Service / Distributed Denial of Service | Availability attack from one or many sources. |
| **SELinux** | Security-Enhanced Linux | Linux mandatory access control (MAC) enforcement. |
| **Vulnerability / Threat / Risk** | Concepts | Vulnerability is a weakness; threat is the potential exploiter; risk = likelihood x impact. |

### Final High-Yield Distinctions

| Contrast | Quick Decision Rule |
|---|---|
| **Prompt injection vs jailbreaking vs poisoning vs evasion** | Injection hijacks runtime instructions; jailbreaking bypasses safety filters; poisoning corrupts training data; evasion fools detector inputs. |
| **Automation vs orchestration vs agentic AI** | Automation does one task; orchestration coordinates tasks across tools; agentic AI decides and acts through tools. |
| **Guardrails vs process engineering** | Guardrails limit what automation or AI can do; process engineering fixes the workflow before automating it. |
| **CVE vs CWE vs CVSS vs EPSS** | CVE = ID; CWE = weakness class; CVSS = severity score; EPSS = exploitation probability. |
| **Vulnerability scan vs penetration test vs bug bounty** | Scanner finds known flaws; pentest exploits and chains; bounty crowd-sources external researchers. |
| **Severity assessment vs verification** | Severity assessment prioritizes findings; verification confirms remediation with rescans or checks. |
| **Logical vs physical segmentation** | Logical uses VLANs, ACLs, subnets, and microsegmentation; physical uses separate devices, cabling, or air gaps. |
| **SSE vs SASE** | SSE is the cloud security edge (ZTNA, SWG, CASB, FWaaS); SASE is SSE plus SD-WAN/WAN. |
| **Fail-open vs fail-closed** | Fail-open keeps traffic flowing when a device fails (availability); fail-closed blocks traffic (security). |
| **Failover testing vs simulation vs parallel processing** | Failover deliberately breaks primary; simulation is a realistic full drill; parallel runs primary and backup side by side. |
| **RTO vs RPO vs MTTR vs MTBF** | RTO = max downtime; RPO = max data loss in time; MTTR = average repair time; MTBF = average time between failures. |
| **Tokenization vs masking vs hashing vs encryption** | Tokenization is reversible via vault; masking replaces with fictional values; hashing is one-way; encryption is reversible with a key. |
| **Data owner vs custodian vs controller vs processor** | Owner decides classification and use; custodian implements technical controls; controller decides why/how personal data is processed; processor acts on instructions. |
| **Access vs accounting logs** | Access = who got in and when; accounting = what they did after access. |
| **NetFlow vs packet capture** | NetFlow is flow metadata (who talked to whom, ports, bytes); pcap is full packet content. |
| **Memory dump vs bit-level copy vs snapshot** | Memory dump = RAM; bit-level copy = every disk sector; snapshot = point-in-time VM/container state. |
| **Order of volatility vs chain of custody** | Order of volatility = what to collect first (most volatile first); chain of custody = who handled evidence and how. |
| **Quarantine vs isolation vs eradication** | Quarantine restricts a suspicious item; isolation separates an affected host/account/segment; eradication removes the cause. |
| **Tabletop vs simulation vs walkthrough** | Tabletop = discussion only; walkthrough = demonstrated steps in a sandbox; simulation = hands-on realistic exercise. |
| **RCA vs lessons learned vs PIR** | RCA finds the underlying cause; lessons learned improves the process; PIR is the formal post-incident report. |
| **MOU vs MOA vs MSA vs SOW** | MOU = non-binding intent; MOA = binding obligations; MSA = master contract terms; SOW = project scope and deliverables. |
| **RFP vs RFI vs RFQ vs EOI** | EOI gauges interest; RFI gathers capabilities; RFP seeks detailed solutions; RFQ seeks pricing. |
| **Functional vs behavioral testing** | Functional asks whether controls work as intended; behavioral asks how the system reacts to abuse. |
| **Gap analysis vs benchmarking** | Gap analysis compares current state to a framework or target; benchmarking compares against peers or industry metrics. |
| **Initial vs recurring effectiveness** | Initial = immediate knowledge gain; recurring = long-term retention and behavior change. |
| **Risky vs unexpected vs unintentional behavior** | Risky = deliberate violation; unexpected = out of character (possible compromise); unintentional = accidental mistake. |
