# 🛡️ Cybersecurity Roadmap 2027 — Learn Cybersecurity From Zero to Hired

> **A free, structured cybersecurity roadmap for beginners, career switchers, and IT pros in 2027.** Networking and OS fundamentals, agentic AI hacking and defense, a current offensive and defensive toolkit, hands-on labs, certifications (Security+ SY0-801, CySA+, SecAI+, OSCP+, OSAI, CISSP), specialization tracks, salary data, and a realistic month-by-month study plan.

Welcome! 🎉 This guide helps you navigate a path into cybersecurity, from foundational knowledge to practical experience and career tips. Whether you're a complete beginner, a career switcher, or an IT professional pivoting into security, this roadmap gives you a clear, structured path. Let's build a secure world together. 🌐🔐

[![GitHub Stars](https://img.shields.io/github/stars/carlcastanas/Cybersecurity-Roadmap)](https://github.com/carlcastanas/Cybersecurity-Roadmap/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/carlcastanas/Cybersecurity-Roadmap)](https://github.com/carlcastanas/Cybersecurity-Roadmap/network/members)
[![Follow on GitHub](https://img.shields.io/github/followers/carlcastanas?label=Follow%20%40carlcastanas&style=social)](https://github.com/carlcastanas)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/carlcastanas/Cybersecurity-Roadmap/pulls)
![Visitor Badge](https://visitor-badge.laobi.icu/badge?page_id=carlcastanas.Cybersecurity-Roadmap)

**Keywords:** cybersecurity roadmap 2027, learn cybersecurity, agentic AI hacking, AI pentesting tools, AI red teaming, AI SOC, how to become a cybersecurity analyst, SOC analyst path, penetration testing roadmap, cloud security career, Security+ SY0-801, OSCP, OSAI, CISSP, SecAI+, free cybersecurity resources.

> **🆕 What's new in the 2027 edition**
> - **Agentic hacking and defense:** a [new section](#-agentic-ai-hacking--defense) on how AI agents attack, how defenders use them, and how to secure them.
> - **More hands-on help:** an [attack vs. defense map](#-attack-vs-defense-map), portfolio projects, a months 7–12 plan, interview questions, an incident response guide, and a glossary.
> - **A current toolkit:** [what people use now](#-2027-toolkit) for offense, defense, cloud, and AI security. Unmaintained projects were removed.
> - **Security+ changed:** **SY0-801** launched November 17, 2026, and **SY0-701** (English) retires **June 11, 2027**.
> - **CySA+ changed:** **CS0-004** is current; the English CS0-003 exam retired December 22, 2026.
> - **New standards:** OWASP Top 10:2025, OWASP Top 10 for LLM Applications 2026, OWASP Top 10 for Agentic Applications, and MITRE ATT&CK v20.
> - **New rules:** EU Cyber Resilience Act reporting is live, and NIST finalized its post-quantum transition report.

---

## 🗂️ Table of Contents

1. [👤 Who This Roadmap Is For](#-who-this-roadmap-is-for)
2. [🚀 Foundation](#-foundation)
3. [🔎 Fundamentals](#-fundamentals)
4. [💻 Programming & Scripting](#-programming--scripting)
5. [🤖 Agentic AI: Hacking & Defense](#-agentic-ai-hacking--defense)
6. [🧰 2027 Toolkit](#-2027-toolkit)
7. [🎯 Attack vs. Defense Map](#-attack-vs-defense-map)
8. [🌐 Specialization Tracks](#-specialization-tracks)
9. [🔮 Emerging Areas (2027 Focus)](#-emerging-areas-2027-focus)
10. [🧪 Practical Experience & Labs](#-practical-experience--labs)
11. [📚 Continuous Learning](#-continuous-learning)
12. [📺 YouTube Channels](#-youtube-channels)
13. [💼 Job Roles & Salaries](#-job-roles--salaries)
14. [🔐 Improving Your Skills](#-improving-your-skills)
15. [💼 Finding a Job](#-finding-a-job)
16. [🎤 Interview Questions to Practice](#-interview-questions-to-practice)
17. [🚨 Incident Response Quick Guide](#-incident-response-quick-guide)
18. [📜 Certifications](#-certifications)
19. [📅 6-Month Roadmap](#-6-month-roadmap)
20. [🚀 Months 7–12: Go Deeper](#-months-712-go-deeper)
21. [🛠 Portfolio Projects](#-portfolio-projects)
22. [📈 Tips for Success](#-tips-for-success)
23. [📚 Recommended Books](#-recommended-books)
24. [🤝 Communities](#-communities)
25. [📖 Glossary](#-glossary)
26. [❓ Frequently Asked Questions](#-frequently-asked-questions)
27. [🤗 Contributing](#-contributing)
28. [🔔 Follow for Updates](#-follow-for-updates)

---

## 👤 Who This Roadmap Is For

This roadmap works for three kinds of people:

- **Complete beginners** with no IT background who want a realistic, no-hype path into security.
- **Career switchers** (help desk, sysadmin, developer, or non-tech) who already have transferable skills and want to specialize.
- **Students and self-learners** building a portfolio to break into their first SOC, GRC, or junior analyst role.

You don't need a degree. You *do* need consistency, hands-on practice, and a visible portfolio. Pick a track, follow the plan, and document everything publicly. Skills and a portfolio open more doors than credentials alone.

---

## 🚀 Foundation

Before you can defend systems, you need to understand how they work. These foundational skills — networking, operating systems, and core IT concepts — are non-negotiable. Hiring managers consistently cite weak fundamentals as the biggest gap in entry-level candidates.

- **Networking Basics** 🌐 — how devices share data and connect through networks.
  - [The Bits and Bytes of Computer Networking — Coursera (Google)](https://www.coursera.org/learn/computer-networking)
  - [Cisco Networking Academy (free courses)](https://www.netacad.com/)
  - [Professor Messer's free Network+ course (N10-009)](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/)

- **Operating System Fundamentals** 🖥️ — how Windows and Linux internals work: process management, memory, permissions, the boot process.
  - [Operating System Concepts — Coursera](https://www.coursera.org/learn/os-pku)

- **Linux Essentials** 🐧 — most security tools (and most servers) run on Linux. Command-line fluency is mandatory.
  - [Linux Journey (free, interactive)](https://linuxjourney.com/)
  - [OverTheWire: Bandit (learn Linux through challenges)](https://overthewire.org/wargames/bandit/)
  - [Linux Essentials — LPI](https://www.lpi.org/our-certifications/linux-essentials-overview/)

- **TCP/IP Networking** 🌐 — the protocol stack the entire internet runs on.
  - [Beej's Guide to Network Programming (free)](https://beej.us/guide/bgnet/)
  - [Introduction to TCP/IP — Coursera](https://www.coursera.org/learn/tcpip)

- **Introduction to Cybersecurity** 🔒 — start with the *why* and the big picture.
  - [ISC2 Certified in Cybersecurity (CC)](https://www.isc2.org/certifications/cc) — vendor-neutral entry cert with a refreshed outline (September 2026) that adds a dedicated Security Governance domain. The free "One Million Certified" program closed to new enrollments on May 20, 2026, so budget for the exam and the annual maintenance fee, and check ISC2 for current pricing.
  - [Introduction to Cyber Security Specialization — Coursera](https://www.coursera.org/specializations/intro-cyber-security)

- **CompTIA Network+** 📜 — the industry-recognized credential validating your networking knowledge.
  - [CompTIA Network+ official](https://www.comptia.org/en-us/certifications/network/) — current exam is **N10-009**. CompTIA estimates it will retire in 2027, so check for a successor before you book.

- **Virtualization Basics** 🌪️ — you'll spin up virtual labs constantly.
  - [VirtualBox (free)](https://www.virtualbox.org/)
  - [VMware Workstation (now free for personal *and* commercial use)](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

---

## 🔎 Fundamentals

With the basics in place, dive into core security concepts and the tools security teams use every day.

- **Security Fundamentals**
  - [CompTIA Security+ — official](https://www.comptia.org/en-us/certifications/security/) — the current exam is **SY0-801** (V8, launched November 17, 2026). **SY0-701** in English retires on **June 11, 2027**. Starting fresh? Study SY0-801. Already deep into SY0-701? Finish it before the deadline.
  - Professor Messer: [SY0-801 course page](https://www.professormesser.com/sy0-801-certification-course/) · [free SY0-701 videos](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
  - [Google Cybersecurity Professional Certificate — Coursera](https://www.coursera.org/professional-certificates/google-cybersecurity)

- **The CIA Triad & Core Principles** — Confidentiality, Integrity, Availability: the bedrock of every security decision.
  - [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

- **Common Vulnerabilities** ⚠️
  - [OWASP Top 10:2025 (web app risks)](https://top10.owasp.org/2025/) — the current edition. New entries include **Software Supply Chain Failures** (A03) and **Mishandling of Exceptional Conditions** (A10).
  - [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
  - [CWE Top 25 Most Dangerous Software Weaknesses](https://cwe.mitre.org/top25/)
  - [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) and [EPSS](https://www.first.org/epss/) — use these to decide what to patch first. CVSS alone is not enough.

- **Threat Modeling & Attacker Mindset**
  - [MITRE ATT&CK Framework](https://attack.mitre.org/) — the standard map of how real attackers operate, now at **v20** (October 2026). Learn it cold.
  - [MITRE D3FEND](https://d3fend.mitre.org/) — the defensive-countermeasures companion to ATT&CK.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the ATT&CK-style knowledge base for attacks on **AI/ML systems** (essential in 2027).

- **Cybersecurity Frameworks** 📏
  - [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
  - [CIS Critical Security Controls](https://www.cisecurity.org/controls)
  - [ISO/IEC 27001](https://www.iso.org/standard/27001)

- **Incident Response Fundamentals** 🚨
  - [NIST SP 800-61 Rev. 3 (April 2025) — Incident Response for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — fully rewritten to align with CSF 2.0's six Functions (Govern, Identify, Protect, Detect, Respond, Recover). This supersedes Rev. 2.
  - [SANS Reading Room — Incident Handling papers (free)](https://www.sans.org/white-papers/)

- **Introduction to Malware Analysis** 🦠
  - [Malware Unicorn — Reverse Engineering 101](https://malwareunicorn.org/workshops/re101.html)
  - [ANY.RUN sandbox (analyze samples in-browser)](https://any.run/)

- **Phishing & Social Engineering Awareness** 📧
  - [Social Engineering Framework — Security Through Education](https://www.social-engineer.org/framework/general-discussion/)
  - [PhishTank — known phishing sites](https://phishtank.org/)

- **Cryptography Basics** 🔐
  - [Cryptopals Crypto Challenges (free, hands-on)](https://cryptopals.com/)
  - [Khan Academy: Journey into Cryptography](https://www.khanacademy.org/computing/computer-science/cryptography)

- **Data Privacy & Compliance** 🔒
  - [GDPR overview](https://gdpr.eu/what-is-gdpr/)
  - [HIPAA basics](https://www.hhs.gov/hipaa/for-professionals/index.html)
  - [PCI DSS](https://www.pcisecuritystandards.org/)

---

## 💻 Programming & Scripting

You don't need to be a software engineer, but you do need to read and write code. Automation, tooling, and analysis all live here.

- **Python** 🐍 — the lingua franca of security tooling.
  - [Automate the Boring Stuff with Python (free online)](https://automatetheboringstuff.com/)
  - [Python for Cybersecurity Specialization — Coursera](https://www.coursera.org/specializations/pythonforcybersecurity)

- **Bash & Shell Scripting** 🐚
  - [The Bash Guide](https://guide.bash.academy/)
  - [ShellCheck (lint your scripts)](https://www.shellcheck.net/)

- **PowerShell** 💠 — essential for Windows / Active Directory work.
  - [Microsoft PowerShell 101](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/00-introduction)

- **Understanding code you'll see in the wild**
  - JavaScript (web exploitation, XSS)
  - SQL (injection attacks, database hardening)
  - C / C++ (memory corruption, deeper malware analysis)

- **Regular Expressions** — [RegexOne (interactive)](https://regexone.com/)

---

## 🤖 Agentic AI: Hacking & Defense

This is the biggest shift in the field. An **AI agent** is a model that can plan, run tools, read the results, and decide what to do next. Attackers use agents to work faster, defenders use them to triage and patch faster, and the agents themselves are now targets.

> ⚠️ **Only test what you own or have written permission to test.** An autonomous agent can leave scope, delete data, or take down a service without asking. Run it in an isolated VM or container, against a lab target, with a spending limit and no real credentials.

### What has actually happened
- **AI-orchestrated attacks are real.** In November 2025, [Anthropic reported a state-sponsored espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage) that used an AI agent for an estimated 80–90% of the work against roughly 30 targets. Only a few intrusions succeeded, and the AI sometimes invented credentials.
- **AI is finding bugs at scale.** Efforts such as [Project Glasswing](https://www.anthropic.com/glasswing) use frontier models to find flaws in critical software. The bottleneck is moving from *finding* bugs to *validating and fixing* them.
- **Humans still matter.** Agents miss business logic, report false positives, and need someone to set scope and verify results. That someone can be you.

### How agentic hacking works
| Stage | What an agent does | What the human does |
|---|---|---|
| Recon | Maps hosts, endpoints, and technologies | Sets scope and rules of engagement |
| Discovery | Picks and runs scanners, reads source code | Removes noise and adds business context |
| Validation | Tries to prove a finding with a working proof of concept | Confirms impact and stops unsafe actions |
| Reporting | Drafts findings and fixes | Verifies every claim and owns the report |

### AI pentesting agents to study
| Tool | Best for | Notes |
|---|---|---|
| [Strix](https://github.com/usestrix/strix) | Testing code, web apps, and APIs | Open source (Apache-2.0) |
| [Shannon](https://github.com/KeygraphHQ/shannon) | White-box web and API testing | Needs source code; AGPL-3.0 |
| [PentAGI](https://github.com/vxcontrol/pentagi) | Self-hosted multi-agent testing | Runs in Docker |
| [PentestGPT](https://github.com/GreyDGL/PentestGPT) | Learning how these agents work | Started as academic research |
| [HexStrike AI](https://github.com/0x4m4/hexstrike-ai) | Connecting AI clients to security tools over MCP | Very broad tool access, so isolate it |
| [XBOW](https://xbow.com/) | Autonomous testing for companies | Commercial |

### Attacks against AI systems
Learn these three lists:
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/) — led by Prompt Injection, Sensitive Information Disclosure, and Excessive Agency.
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026) — covers goal hijacking, tool misuse, identity and privilege abuse, memory poisoning, and rogue agents.
- [MITRE ATLAS](https://atlas.mitre.org/) — attacker tactics and techniques against AI systems.

**Test AI systems with:**
- [garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner
- [PyRIT](https://github.com/microsoft/PyRIT) — Microsoft's AI red teaming toolkit
- [promptfoo](https://github.com/promptfoo/promptfoo) — red teaming and regression tests for prompts, agents, and RAG
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) (formerly mcp-scan) and [Cisco MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) — check MCP servers and agent skills

### How to defend AI agents
1. **Least privilege** — give each agent its own identity, short-lived credentials, and only the tools it needs.
2. **Treat all input as untrusted** — web pages, emails, files, and tool output can carry prompt injection.
3. **Human approval** for risky actions such as payments, deletions, deployments, and permission changes.
4. **Sandbox and limit egress** — isolate code execution and control where data can go.
5. **Vet MCP servers, plugins, and skills** — treat them as software supply chain. See the [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices).
6. **Log every tool call** and keep a tested kill switch.
7. **Do not rely on one filter** — guardrails such as [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) and [Purple Llama](https://github.com/meta-llama/PurpleLlama) help, but they can be bypassed.

### How defenders use AI
- **AI-assisted SOC:** [Microsoft Security Copilot](https://www.microsoft.com/en-us/security/business/ai-machine-learning/microsoft-security-copilot), [CrowdStrike Charlotte AI](https://www.crowdstrike.com/en-us/platform/charlotte-ai/), [Google Security Operations](https://cloud.google.com/security/products/security-operations), and [SentinelOne Purple AI](https://www.sentinelone.com/platform/purple/) triage alerts, summarize incidents, and help write queries.
- **Code review:** AI reviewers and scanners such as [CodeQL](https://codeql.github.com/) check pull requests for vulnerabilities before they ship.
- **Your job:** check the evidence behind an AI verdict, tune detections, and decide on containment.

---

## 🧰 2027 Toolkit

You do not need every tool here. Learn the **bold** ones first, then go deep in your track.

### Offense (authorized testing only)
| Purpose | Tools |
|---|---|
| Operating system | **[Kali Linux](https://www.kali.org/)** ([2026.4](https://www.kali.org/blog/kali-linux-2026.4-release/) was released December 24, 2026) |
| Recon and scanning | **[Nmap](https://nmap.org/)**, [Nuclei](https://github.com/projectdiscovery/nuclei), [ffuf](https://github.com/ffuf/ffuf) |
| Web and API | **[Burp Suite](https://portswigger.net/burp)**, [Caido](https://caido.io/) |
| Exploitation | **[Metasploit](https://www.metasploit.com/)** |
| Active Directory and identity | **[BloodHound](https://github.com/SpecterOps/BloodHound)**, [NetExec](https://github.com/Pennyw0rth/NetExec) (the maintained successor to CrackMapExec) |
| Password auditing | [Hashcat](https://hashcat.net/hashcat/) |
| Adversary emulation | [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team), [Caldera](https://github.com/apache/caldera), [Sliver](https://github.com/BishopFox/sliver) |

### Defense
| Purpose | Tools |
|---|---|
| SIEM and XDR | **[Splunk](https://www.splunk.com/)**, **[Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/)**, [Elastic Security](https://www.elastic.co/security), [Wazuh](https://wazuh.com/) (free) |
| Network monitoring | **[Wireshark](https://www.wireshark.org/)**, [Zeek](https://zeek.org/), [Suricata](https://suricata.io/), [Security Onion](https://securityonionsolutions.com/) |
| Detection engineering | **[Sigma](https://github.com/SigmaHQ/sigma)**, [YARA](https://virustotal.github.io/yara/) |
| Forensics and response | [Velociraptor](https://github.com/Velocidex/velociraptor), [Volatility](https://volatilityfoundation.org/), [Hayabusa](https://github.com/Yamato-Security/hayabusa) |
| Threat intelligence | [MISP](https://github.com/MISP/MISP), [OpenCTI](https://github.com/OpenCTI-Platform/opencti) |
| Reverse engineering | [Ghidra](https://github.com/NationalSecurityAgency/ghidra) |

### Cloud, code, and supply chain
| Purpose | Tools |
|---|---|
| Cloud posture | [Prowler](https://github.com/prowler-cloud/prowler) (open source), [Wiz](https://www.wiz.io/) (commercial) |
| Containers and Kubernetes | **[Trivy](https://github.com/aquasecurity/trivy)**, [Falco](https://github.com/falcosecurity/falco) |
| Code scanning | **[Semgrep](https://github.com/semgrep/semgrep)** |
| Secret scanning | [TruffleHog](https://github.com/trufflesecurity/trufflehog), [Gitleaks](https://github.com/gitleaks/gitleaks) |
| SBOM and signing | [Syft](https://github.com/anchore/syft), [Cosign](https://github.com/sigstore/cosign) |

### What organizations rely on to defend themselves
- **Phishing-resistant MFA and passkeys** instead of SMS codes.
- **EDR/XDR plus identity threat detection**, because attackers often log in rather than break in.
- **Risk-based patching** driven by CISA KEV and EPSS.
- **Zero Trust access** and network segmentation.
- **Immutable, tested backups** against ransomware.
- **An inventory of AI tools and agents**, including unapproved "shadow AI."

---

## 🎯 Attack vs. Defense Map

Learn every attack together with its defense. This is how strong analysts and pentesters think.

| Attack | How it works | How to detect it | How to stop it |
|---|---|---|---|
| Phishing and AI-made lures | Tricks a person into giving access | Mail gateway alerts, user reports, unusual sign-ins | Passkeys, email authentication (SPF, DKIM, DMARC), training |
| Deepfake voice or video fraud | Impersonates an executive or relative | Urgent, unusual payment requests | Call back on a known number; require two approvers |
| Infostealers and session theft | Steals passwords and browser cookies | Sign-ins from new devices, reused sessions | EDR, short sessions, device-bound credentials |
| MFA fatigue | Sends push prompts until one is approved | Many denied prompts | Phishing-resistant MFA, number matching |
| Ransomware | Steals and encrypts data | Mass file changes, deleted backups | Segmentation, EDR, offline or immutable backups |
| Active Directory abuse | Kerberoasting, weak delegation, relayed logins | Unusual ticket requests, new admin accounts | Tiered admin, strong service passwords, remove old protocols |
| Cloud misconfiguration | Public storage or excessive permissions | Posture scans, audit logs | Least privilege, policy as code |
| Supply chain compromise | A malicious package or build step | Unexpected install scripts or network calls | Lockfiles, SBOMs, signed builds, delayed updates |
| Web application attacks | Broken access control, injection, SSRF | WAF and application logs | Server-side checks, safe queries, testing |
| Prompt injection | Hidden instructions hijack an AI agent | Unexpected tool calls | Least privilege, human approval, isolation |

---

## 🌐 Specialization Tracks

After fundamentals, pick a track. Specialists tend to out-earn generalists, and most 2027 roles expect depth, not just breadth. Below are the major tracks with the certifications that signal expertise in each.

### 1. Security Operations / SOC Analyst (Blue Team) 🛡️
**You'll do:** monitor SIEM alerts, investigate incidents, respond to threats.
- [CompTIA Security+ (SY0-801)](https://www.comptia.org/en-us/certifications/security/)
- [CompTIA CySA+ (CS0-004)](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/)
- [TryHackMe Security Analyst Level 1 (SAL1)](https://tryhackme.com/certification/security-analyst-level-1) — includes live SOC simulations
- [Blue Team Level 1 (BTL1)](https://www.securityblue.team/why-btl1)
- [Microsoft SC-200: Security Operations Analyst](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/)

**2027 skill to add:** reviewing and correcting AI triage. Learn to check an AI verdict against raw logs.

### 2. Penetration Testing / Red Team 💻
**You'll do:** simulate attacks to find weaknesses before real adversaries do.
- [CompTIA PenTest+ (PT0-003)](https://www.comptia.org/en-us/certifications/pentest/)
- [INE eJPT (great entry-level practical)](https://security.ine.com/certifications/ejpt-certification/)
- [Certified Ethical Hacker (CEH)](https://www.eccouncil.org/programs/certified-ethical-hacker-ceh/)
- [OffSec PEN-200 → OSCP / OSCP+](https://www.offsec.com/courses/pen-200/) — the gold-standard hands-on cert. Since **November 2024**, passing awards both the lifetime **OSCP** and the 3-year **OSCP+**; the exam now includes a mandatory Active Directory "assumed compromise" set and no longer awards bonus points.

**2027 skill to add:** supervising AI pentesting agents, and testing AI features inside normal web apps.

### 3. Incident Response & Digital Forensics 🔍
**You'll do:** investigate breaches, recover evidence, write up what happened.
- [GIAC Certified Incident Handler (GCIH)](https://www.giac.org/certifications/certified-incident-handler-gcih/)
- [GIAC Certified Forensic Analyst (GCFA)](https://www.giac.org/certifications/certified-forensic-analyst-gcfa/)

### 4. Governance, Risk & Compliance (GRC) 📝
**You'll do:** map controls to frameworks, manage audits, translate security to business.
- [ISACA CISA — Certified Information Systems Auditor](https://www.isaca.org/credentialing/cisa)
- [ISACA CRISC — Risk and Information Systems Control](https://www.isaca.org/credentialing/crisc)
- [ISO/IEC 27001 Lead Auditor (PECB)](https://www.pecb.com/en/education-and-certification-for-individuals/iso-iec-27001)

### 5. Security Architecture & Leadership 🏛️
**You'll do:** design enterprise security, make build-vs-buy calls, run programs.
- [ISC2 CISSP](https://www.isc2.org/certifications/cissp)
- [ISC2 CISSP-ISSAP (Architecture concentration)](https://www.isc2.org/certifications/issap)
- [ISACA CISM — Information Security Manager](https://www.isaca.org/credentialing/cism)
- [CompTIA SecurityX (the successor to CASP+)](https://www.comptia.org/en-us/certifications/securityx/) — vendor-neutral advanced/architect-level cert. Existing CASP+ holders transition automatically, no retake required.

### 6. Cloud Security ☁️
The fastest-growing specialization. Almost every org runs hybrid/multi-cloud now.
- [ISC2 CCSP](https://www.isc2.org/certifications/ccsp) — outline refreshed August 2026 with AI/ML topics
- [AWS Certified Security – Specialty (SCS-C03)](https://aws.amazon.com/certification/certified-security-specialty/)
- [Microsoft SC-100: Cybersecurity Architect Expert](https://learn.microsoft.com/en-us/credentials/certifications/cybersecurity-architect-expert/)
- [Google Cloud Professional Cloud Security Engineer](https://cloud.google.com/learn/certification/cloud-security-engineer)

### 7. Application Security (AppSec) / DevSecOps 📱
- [GIAC Web Application Penetration Tester (GWAPT)](https://www.giac.org/certifications/web-application-penetration-tester-gwapt/)
- [OffSec WEB-200 → OSWA](https://www.offsec.com/courses/web-200/)
- [Certified DevSecOps Professional (CDP)](https://www.practical-devsecops.com/certified-devsecops-professional/)

### 8. Identity & Access Management (IAM) 🪪
Identity is the new perimeter — and **non-human / machine identity** (service accounts, API keys, and AI agents) is now one of the fastest-growing attack surfaces.
- [Microsoft SC-300: Identity and Access Administrator](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)
- [Okta certifications](https://www.okta.com/services/certification/)

### 9. AI Security & AI Red Teaming 🧠
Securing AI systems — and using AI safely inside security operations — is now its own career path.
- [CompTIA SecAI+ (CY0-001)](https://www.comptia.org/en-us/certifications/secai/) — launched **February 17, 2026**, the first vendor-neutral certification focused on securing AI systems *and* leveraging AI in security operations. Recommended after Security+/CySA+/PenTest+.
- [OffSec AI-300 → OSAI / OSAI+](https://www.offsec.com/courses/ai-300/) — advanced AI red teaming with a 24-hour practical exam. OSAI does not expire; OSAI+ lasts three years. Take it after OSCP-level experience.
- [HTB Academy AI Red Teamer path](https://academy.hackthebox.com/path/preview/ai-red-teamer) — built in collaboration with Google.
- Free foundations: [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/), [OWASP AI Testing Guide](https://owasp.org/www-project-ai-testing-guide/), [MITRE ATLAS](https://atlas.mitre.org/), and the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

---

## 🔮 Emerging Areas (2027 Focus)

These aren't fringe topics anymore — they appear in mainstream job descriptions. Building familiarity here will set you apart.

- **Agentic AI security** 🧠 — covered in depth in [Agentic AI: Hacking & Defense](#-agentic-ai-hacking--defense). For governance, start with the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) and [Google's Secure AI Framework (SAIF)](https://saif.google/).

- **Faster exploitation** ⏱️ — AI shortens the time between a vulnerability becoming public and being exploited. Exposure management, KEV-driven patching, and quick isolation matter more than long scan reports.

- **Deepfakes & AI-Enabled Social Engineering** 🎭 — voice- and video-cloning are now routinely used in fraud and business-email-compromise. The defensive shift is toward *contextual verification* (out-of-band callbacks, code words, verifying intent) rather than trying to spot fakes visually.

- **Non-Human Identity (NHI) & Machine Identity** 🤖🪪 — service accounts, API keys, secrets, and AI-agent credentials now vastly outnumber human identities and are a top lateral-movement vector. Expect to see NHI governance in more job descriptions.
  - [SPIFFE — workload identity standard](https://spiffe.io/)

- **Zero Trust Architecture** 🚧 — "never trust, always verify." The replacement for perimeter-based security, now extended to devices, workloads, APIs, and AI systems.
  - [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
  - [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)

- **Post-Quantum Cryptography (PQC)** 🔮 — three standards are final: **ML-KEM (FIPS 203)** for key exchange, and **ML-DSA (FIPS 204)** and **SLH-DSA (FIPS 205)** for signatures. **HQC** and **FN-DSA (planned FIPS 206)** are still in development. NIST's transition report, finalized in October 2026, deprecates quantum-vulnerable public-key algorithms after **2030** and disallows them after **2035**. Start with a cryptographic inventory, because "harvest now, decrypt later" makes long-lived data a target today.
  - [NIST IR 8547 — Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final)
  - [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography)

- **Security regulation** ⚖️ — under the EU **Cyber Resilience Act**, manufacturers have had to report actively exploited vulnerabilities and severe incidents since **September 11, 2026**, with an early warning due within 24 hours. The main obligations apply from **December 11, 2027**. This affects anyone selling connected products in the EU and creates GRC and product security work.
  - [European Commission — CRA reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)

- **Supply Chain & Software Bill of Materials (SBOM)** — now A03 in the OWASP Top 10:2025. It includes packages, CI/CD pipelines, AI models, and MCP servers.
  - [CISA SBOM resources](https://www.cisa.gov/sbom)
  - [SLSA — Supply-chain Levels for Software Artifacts](https://slsa.dev/)

- **Container & Kubernetes Security**
  - [OWASP Kubernetes Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html)
  - [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)

- **OT / ICS Security** ⚙️ — securing industrial control systems and critical infrastructure. A high-paying specialization with a large talent gap.
  - [SANS Industrial Control Systems (ICS) training](https://www.sans.org/industrial-control-systems-security/)

---

## 🧪 Practical Experience & Labs

Certifications open doors; hands-on skills get you hired. Hiring managers consistently say practical experience matters more than credentials alone.

- **TryHackMe** 🔐 — guided, beginner-friendly rooms — [tryhackme.com](https://tryhackme.com/)
- **Hack The Box** 🕵️ — more advanced, CTF-style — [hackthebox.com](https://www.hackthebox.com/)
- **OverTheWire** ⚔️ — classic wargames, great for Linux — [overthewire.org/wargames](https://overthewire.org/wargames/)
- **VulnHub** 🏴‍☠️ — downloadable vulnerable VMs — [vulnhub.com](https://www.vulnhub.com/)
- **PortSwigger Web Security Academy** 🌐 — best free web-app security training, by the makers of Burp Suite — [portswigger.net/web-security](https://portswigger.net/web-security)
- **picoCTF** 🚩 — free, beginner-friendly CTF platform — [picoctf.org](https://picoctf.org/)
- **CTFtime** 📅 — calendar of running CTF competitions worldwide — [ctftime.org](https://ctftime.org/)
- **Blue Team Labs Online** 🔵 — defender-focused challenges — [blueteamlabs.online](https://blueteamlabs.online/)
- **LetsDefend** — SOC analyst simulation — [letsdefend.io](https://letsdefend.io/)
- **Proving Grounds (OffSec)** — OSCP-like practice — [offsec.com/labs](https://www.offsec.com/labs/individual/)
- **CyberDefenders** 🔵 — blue team and forensics challenges — [cyberdefenders.org](https://cyberdefenders.org/)
- **pwn.college** 🎓 — free, structured systems security and exploitation — [pwn.college](https://pwn.college/)
- **flaws.cloud** ☁️ — free AWS security challenges — [flaws.cloud](http://flaws.cloud/)
- **CloudGoat** 🐐 — vulnerable-by-design AWS labs — [github.com/RhinoSecurityLabs/cloudgoat](https://github.com/RhinoSecurityLabs/cloudgoat)
- **RangeForce** — interactive defense labs — [rangeforce.com](https://www.rangeforce.com/)

### AI Hacking Labs
- [PortSwigger — Web LLM attacks](https://portswigger.net/web-security/llm-attacks) (free) — the best starting point
- [Lakera Gandalf](https://gandalf.lakera.ai/) — a prompt injection game
- [HackAPrompt](https://www.hackaprompt.com/) — AI red teaming challenges
- [Microsoft AI Red Teaming Playground Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) — self-hosted labs
- [Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) — practice MCP attacks locally

### Build a Home Lab
A home lab is one of the best portfolio builders. Common setups:
- **Active Directory lab** — [GOAD (Game of Active Directory)](https://github.com/Orange-Cyberdefense/GOAD) deploys a vulnerable AD environment. You can also build your own domain controller, a couple of Windows clients, and a Kali attacker.
- **Detection lab** — run [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) tests against a Windows VM with Sysmon, then write [Sigma](https://github.com/SigmaHQ/sigma) rules to catch them. (The older DetectionLab project is no longer maintained.)
- **SOC-in-a-box** — [Security Onion](https://securityonionsolutions.com/), the Elastic Stack, or [Wazuh](https://wazuh.com/).
- **Agentic AI lab** — run an AI pentesting agent in an isolated VM against a deliberately vulnerable app. Record what it found, what it missed, and what it got wrong. This makes an excellent portfolio project.

---

## 📚 Continuous Learning

Cybersecurity changes faster than any other IT discipline. Staying current is part of the job.

- **The Hacker News** 👨‍💻 — [thehackernews.com](https://thehackernews.com/)
- **BleepingComputer** 💻 — [bleepingcomputer.com](https://www.bleepingcomputer.com/)
- **Krebs on Security** 🔍 — [krebsonsecurity.com](https://krebsonsecurity.com/)
- **Dark Reading** 📰 — [darkreading.com](https://www.darkreading.com/)
- **CyberScoop** 🌐 — [cyberscoop.com](https://cyberscoop.com/)
- **Risky Business** 🎙️ (podcast) — [risky.biz](https://risky.biz/)
- **TLDR Sec** 📩 (newsletter) — [tldrsec.com](https://tldrsec.com/)
- **SANS Internet Storm Center** 🌪️ — [isc.sans.edu](https://isc.sans.edu/)
- **CISA Advisories** 🚨 — [cisa.gov/news-events/cybersecurity-advisories](https://www.cisa.gov/news-events/cybersecurity-advisories)
- **Schneier on Security** 🔐 — [schneier.com](https://www.schneier.com/)

### Reddit Communities
[r/cybersecurity](https://www.reddit.com/r/cybersecurity/) · [r/netsec](https://www.reddit.com/r/netsec/) · [r/AskNetsec](https://www.reddit.com/r/AskNetsec/) · [r/blueteamsec](https://www.reddit.com/r/blueteamsec/) · [r/redteamsec](https://www.reddit.com/r/redteamsec/)

### People to Follow
Brian Krebs · Bruce Schneier · SwiftOnSecurity · Marcus Hutchins (MalwareTech) · Katie Nickels (threat intel) · John Hammond.

---

## 📺 YouTube Channels

- [John Hammond](https://www.youtube.com/@_JohnHammond) — CTFs, malware analysis, practical projects
- [NetworkChuck](https://www.youtube.com/@NetworkChuck) — networking, Linux, cloud, fun and accessible
- [Professor Messer](https://www.youtube.com/@professormesser) — complete free CompTIA training
- [The Cyber Mentor (TCM Security)](https://www.youtube.com/@TCMSecurityAcademy) — ethical hacking and pentesting
- [IppSec](https://www.youtube.com/@ippsec) — Hack The Box walkthroughs (gold standard)
- [LiveOverflow](https://www.youtube.com/@LiveOverflow) — deep technical hacking content
- [HackerSploit](https://www.youtube.com/@HackerSploit) — penetration testing tutorials
- [David Bombal](https://www.youtube.com/@davidbombal) — networking, security, career advice
- [Hak5](https://www.youtube.com/@hak5) — hacking gear and techniques
- [STÖK](https://www.youtube.com/@STOKfredrik) — bug bounty hunting
- [InsiderPhD](https://www.youtube.com/@InsiderPhD) — bug bounty and API security
- [Low Level](https://www.youtube.com/@LowLevelTV) — low-level systems and security

---

## 💼 Job Roles & Salaries

The ranges below are **rough estimates carried over from the 2026 edition** and vary widely by experience, location, industry, and certifications. Always check current sources before making decisions.

| Job Role                  | Avg. Salary (PHP) | Avg. Salary (USD)  | Avg. Salary (AUD) |
|---------------------------|-------------------|--------------------|-------------------|
| SOC Analyst (Tier 1)      | ₱600,000          | $55,000–$75,000    | AU$70,000         |
| Security Analyst          | ₱850,000          | $75,000–$95,000    | AU$95,000         |
| Network Security Engineer | ₱1,200,000        | $95,000–$120,000   | AU$110,000        |
| Penetration Tester        | ₱1,100,000        | $90,000–$130,000   | AU$115,000        |
| Incident Responder        | ₱1,300,000        | $100,000–$140,000  | AU$125,000        |
| Forensic Analyst          | ₱1,150,000        | $85,000–$115,000   | AU$105,000        |
| Malware Analyst           | ₱1,400,000        | $100,000–$140,000  | AU$120,000        |
| Cloud Security Engineer   | ₱1,500,000        | $120,000–$160,000  | AU$140,000        |
| AI Security Engineer      | ₱1,600,000        | $130,000–$180,000  | AU$150,000        |
| Security Consultant       | ₱1,600,000        | $110,000–$160,000  | AU$130,000        |
| GRC Analyst               | ₱1,000,000        | $85,000–$115,000   | AU$105,000        |
| Security Architect        | ₱2,200,000        | $140,000–$200,000  | AU$170,000        |
| CISO                      | ₱4,000,000+       | $200,000–$400,000+ | AU$250,000+       |

### Verify current numbers here
- **Philippines:** [JobStreet](https://www.jobstreet.com.ph/), [Kalibrr](https://www.kalibrr.com/)
- **United States:** [BLS Occupational Outlook Handbook](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm), [Glassdoor](https://www.glassdoor.com/), [Levels.fyi](https://www.levels.fyi/)
- **Australia:** [SEEK — Cyber Security Analyst salary](https://www.seek.com.au/career-advice/role/cyber-security-analyst/salary), [Hays Salary Guide](https://www.hays.com.au/salary-guide)

> **Market note (2027):**
> - **US demand:** the [BLS](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm) reports a median of **$129,180** for information security analysts (May 2025) and projects **21% growth** from 2025 to 2035.
> - **Skills in demand:** in the [2026 ISC2 Workforce Study](https://www.isc2.org/Insights/2026/12/2026-ISC2-Cybersecurity-Workforce-Study), **AI/ML** was the top skills need (41%), and **63%** reported staffing shortages.
> - **Reality check:** **25%** of respondents also reported cybersecurity layoffs. Entry-level competition is tough, so hands-on skills and a visible portfolio matter.

---

## 🔐 Improving Your Skills

1. **Practice secure online behavior** 🕵️
   - Use unique passwords with a password manager (Bitwarden, 1Password).
   - Enable multi-factor authentication everywhere — prefer hardware keys (YubiKey) or passkeys over SMS.
   - Be cautious about oversharing personal info online.

2. **Keep everything updated** 🔄 — auto-update your OS, browser, and apps; subscribe to vendor security advisories for tools you rely on.

3. **Secure your home network** 🛡️ — use WPA3 where possible, change default router credentials, segment IoT devices onto a guest network, and consider pfSense/OPNsense for serious labs.

4. **Educate yourself daily** 📚 — 15 minutes of news plus one TryHackMe room a day adds up fast.

5. **Use security tools** 🔧 — a VPN on untrusted networks, reputable EDR/antivirus, a password manager (mandatory), and DNS filtering (NextDNS, Cloudflare 1.1.1.1 for Families).

6. **Practice hands-on** 💻 — CTFs, home labs, write-ups. Document everything on GitHub — your portfolio is your proof.

7. **Join communities** 🌐 — Discord servers, Reddit, local DEF CON groups, OWASP and ISC2 chapters.

8. **Use AI safely** 🤖 — never paste secrets, client data, or private code into unapproved AI tools. Verify AI output before acting on it, and limit what connected agents can access.

9. **Self-audit regularly** 🔍 — review your digital footprint quarterly and run [Have I Been Pwned](https://haveibeenpwned.com/) checks.

---

## 💼 Finding a Job

### 1. Build your portfolio
A resume tells; a portfolio shows. At minimum: a clean GitHub with lab and CTF write-ups, a technical blog (Medium, Hashnode, or self-hosted), and documented home-lab projects.

### 2. Tailor your resume
Use keywords from the job description (ATS systems screen aggressively), quantify wins ("reduced false-positive alerts by 30%"), and put relevant certs up top.

### 3. Apply broadly — especially to adjacent roles
You won't land Senior Pentester first. Realistic entry points: SOC Analyst Tier 1, Junior Security Analyst, IT Support → Security pivot, Help Desk → SOC pivot, GRC Analyst (often an easier entry for non-tech backgrounds), and internships/apprenticeships.

### 4. Job boards
[LinkedIn](https://www.linkedin.com/) · [Indeed](https://www.indeed.com/) · [Glassdoor](https://www.glassdoor.com/) · [CyberSecJobs](https://www.cybersecjobs.com/) · [JobStreet (PH/SEA)](https://www.jobstreet.com/) · [Kalibrr (PH)](https://www.kalibrr.com/) · [Wellfound (startups)](https://wellfound.com/) · [FortHire](https://forthire.com/?utm_source=cybersecurity-roadmap&utm_medium=directory&utm_campaign=directories-20261230) (Cybersecurity-only job listings with zero reposts. Free browsing; optional paid plan.)

### 5. Network intentionally
Attend conferences (DEF CON, BSides, RSA, ROOTCON in PH), local meetups, and OWASP chapter events. On LinkedIn, comment thoughtfully — don't just spam connections.

### 6. Prepare for interviews
Common technical topics: networking (OSI/TCP), the cyber kill chain, MITRE ATT&CK, common attacks (XSS, SQLi, phishing), prompt injection, and IR basics. Be ready to explain how you use AI tools and how you verify their output. Behavioral: "tell me about a time you handled a difficult problem." Practical: many companies use scenario-based interviews or take-home labs.

### 7. Stay persistent
Track applications in a spreadsheet, ask for feedback on rejections, and keep learning while you apply.

---

## 🎤 Interview Questions to Practice

**Fundamentals**
- What happens when you type a URL into a browser?
- What is the difference between encryption, hashing, and encoding?
- What is the difference between a vulnerability, a threat, and a risk?

**Blue team**
- A user clicked a phishing link. What do you do in the first 30 minutes?
- How do you tell a true positive from a false positive?
- Which Windows logs would you check for a suspicious login?

**Red team**
- How do you agree on scope before a test?
- Explain Kerberoasting, and how you would detect and prevent it.
- How would you explain a critical finding to an executive?

**AI security**
- What is the difference between direct and indirect prompt injection?
- An AI triage tool closed an alert as harmless. How do you check it?
- What permissions would you give an AI agent that reads support tickets?

---

## 🚨 Incident Response Quick Guide

1. **Confirm** — check the evidence and record the time, systems, and accounts involved.
2. **Escalate** — tell the incident lead. Use a separate channel if email or chat may be compromised.
3. **Contain** — isolate affected devices, but avoid powering them off, because memory holds evidence.
4. **Cut off access** — revoke sessions and tokens, then reset credentials, including service accounts and API keys.
5. **Preserve** — save logs, disk images, and memory before cleaning up.
6. **Remove and recover** — fix the cause, restore from known-good backups, and watch closely.
7. **Report** — involve legal early, because notification deadlines can be short.
8. **Learn** — hold a blameless review and improve your detections.

For ransomware, start with [CISA StopRansomware](https://www.cisa.gov/stopransomware) and check [No More Ransom](https://www.nomoreransom.org/) for free decryption tools.

---

## 📜 Certifications

Certifications build credibility, validate knowledge, and unlock job filters — but they don't replace experience. Be strategic about which ones you pursue.

### Entry-Level (start here)

- **CompTIA Security+ (SY0-801)** — [comptia.org](https://www.comptia.org/en-us/certifications/security/)
  Appears in a large share of entry-level postings, and the most universally useful first cert. SY0-801 is current; SY0-701 (English) can be taken until **June 11, 2027**. Both earn the same three-year credential.
- **Google Cybersecurity Professional Certificate** — [Coursera](https://www.coursera.org/professional-certificates/google-cybersecurity)
  Great for career switchers; budget-friendly with hands-on labs.
- **ISC2 Certified in Cybersecurity (CC)** — [isc2.org/certifications/cc](https://www.isc2.org/certifications/cc)
  Vendor-neutral and foundational, with an updated outline since September 2026. The free program closed in May 2026.
- **CompTIA Network+ (N10-009)** — [comptia.org](https://www.comptia.org/en-us/certifications/network/)
  Networking foundation. Recommended before Security+ if you lack a networking background.

### Intermediate (after a year or two)

- **TryHackMe SAL1** — [tryhackme.com](https://tryhackme.com/certification/security-analyst-level-1) — practical SOC exam. Pair it with Security+, which HR filters recognize more.
- **CompTIA CySA+ (CS0-004)** — [comptia.org](https://www.comptia.org/en-us/certifications/cybersecurity-analyst/) — new version since June 2026; best second cert for SOC/blue-team careers.
- **CompTIA PenTest+ (PT0-003)** — [comptia.org](https://www.comptia.org/en-us/certifications/pentest/) — bridge to offensive security before OSCP.
- **CompTIA SecAI+ (CY0-001)** — [comptia.org/en-us/certifications/secai](https://www.comptia.org/en-us/certifications/secai/) — launched **Feb 17, 2026**; the first vendor-neutral AI-security cert. Builds on Security+/CySA+/PenTest+ and covers securing AI systems, AI-assisted security operations, and AI governance/risk/compliance.
- **Certified Ethical Hacker (CEH)** — [eccouncil.org](https://www.eccouncil.org/programs/certified-ethical-hacker-ceh/) — HR-friendly but criticized as theory-heavy; often required for government roles.
- **INE eJPT** — [security.ine.com](https://security.ine.com/certifications/ejpt-certification/) — affordable, practical entry to pentesting.

### Advanced / Specialist

- **OSCP / OSCP+ (OffSec)** — [offsec.com/courses/pen-200](https://www.offsec.com/courses/pen-200/) — gold standard for hands-on pentesting. OSCP is lifetime; **OSCP+** carries a 3-year validity (renewable via the OffSec CPE program, a recert exam, or another qualifying OffSec exam). Both are awarded on passing.
- **OSAI / OSAI+ (OffSec AI-300)** — [offsec.com/courses/ai-300](https://www.offsec.com/courses/ai-300/) — advanced AI red teaming with a 24-hour practical exam.
- **CompTIA SecurityX (formerly CASP+)** — [comptia.org](https://www.comptia.org/en-us/certifications/securityx/) — advanced/architect-level; CASP+ holders transition automatically.
- **GIAC GCIH / GSEC / GCFA / GPEN / GWAPT** — [giac.org/certifications](https://www.giac.org/certifications/) — highly respected but expensive (typically paired with SANS training).
- **ISC2 CISSP** — [isc2.org/certifications/cissp](https://www.isc2.org/certifications/cissp) — the leadership/architecture gold standard. Requires 5 years' experience. **A new exam outline takes effect April 15, 2027**, so match your study materials to your exam date.
- **ISC2 CCSP** — [isc2.org/certifications/ccsp](https://www.isc2.org/certifications/ccsp) — cloud security expert. The outline changed in August 2026, so avoid older study guides.
- **ISACA CISA / CISM / CRISC** — [isaca.org](https://www.isaca.org/credentialing/cisa) — audit, management, and risk; the GRC gold standards.
- **AWS Certified Security – Specialty (SCS-C03)** — [aws.amazon.com](https://aws.amazon.com/certification/certified-security-specialty/)
- **Microsoft SC-100 Cybersecurity Architect Expert** — [learn.microsoft.com](https://learn.microsoft.com/en-us/credentials/certifications/cybersecurity-architect-expert/) — the English exam is updated January 19, 2027.

> **A practical path for most beginners:**
> Google Cybersecurity Cert → Security+ → CySA+ (or PenTest+) → then a track cert (OSCP+ for offense, CCSP/SC-100 for cloud, CISA/CISM for GRC, SecAI+ then OSAI for AI) → CISSP once you have the experience.

---

## 📅 6-Month Roadmap

A realistic plan. Adjust the pace to your schedule — full-time learners can compress this; nights/weekends learners may stretch to 9–12 months.

| Month | Focus Area | Activities | Resources |
|---|---|---|---|
| **Month 1** | Networking + Linux | Set up VirtualBox with Ubuntu and Kali; learn networking basics; practice the Linux CLI | [Cisco NetAcad](https://www.netacad.com/), [Linux Journey](https://linuxjourney.com/), [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) |
| **Month 2** | Security fundamentals + Python | Begin Security+ (SY0-801); learn the CIA triad, AAA, and common threats; write small Python scripts | [Professor Messer SY0-801](https://www.professormesser.com/sy0-801-certification-course/), [Automate the Boring Stuff](https://automatetheboringstuff.com/), [NIST CSF](https://www.nist.gov/cyberframework) |
| **Month 3** | Threats, web + ATT&CK | Study the OWASP Top 10:2025 and MITRE ATT&CK; read breach case studies; learn ransomware, phishing, and supply chain attacks | [OWASP Top 10](https://top10.owasp.org/2025/), [MITRE ATT&CK](https://attack.mitre.org/), [PortSwigger Academy](https://portswigger.net/web-security) |
| **Month 4** | Hands-on tools | Wireshark, Nmap, Burp Suite, Metasploit, and one SIEM; start the TryHackMe beginner path | [TryHackMe](https://tryhackme.com/), [Wireshark](https://www.wireshark.org/), [Wazuh](https://wazuh.com/) |
| **Month 5** | AI security + projects | Complete the Web LLM attack labs; scan a local model with garak; build an AD, SOC, or agentic AI lab; publish write-ups | [Web LLM attacks](https://portswigger.net/web-security/llm-attacks), [garak](https://github.com/NVIDIA/garak), [GOAD](https://github.com/Orange-Cyberdefense/GOAD) |
| **Month 6** | Certify, specialize + network | Take Security+; pick a track; join a CTF and a local meetup; polish LinkedIn; start applying | [Security+](https://www.comptia.org/en-us/certifications/security/), [CTFtime](https://ctftime.org/), [BSides](https://bsides.org/) |

---

## 🚀 Months 7–12: Go Deeper

Pick **one** track after the 6-month plan and finish the proof of work.

| Track | Months 7–9 | Months 10–12 | Proof of work |
|---|---|---|---|
| **SOC / blue team** | SIEM queries, Windows logs, Sigma rules | Threat hunting, CySA+ | 10 detections mapped to ATT&CK |
| **Pentesting** | Web Academy labs, Active Directory | OSCP-style practice, report writing | 3 professional reports on lab targets |
| **Cloud security** | IAM, logging, flaws.cloud, CloudGoat | Infrastructure as code scanning, cloud certification | A hardened cloud project with before-and-after results |
| **GRC** | NIST CSF 2.0, ISO 27001, risk registers | Vendor and AI risk, privacy law | A sample risk assessment and policy set |
| **AI security** | OWASP LLM and Agentic lists, garak, PyRIT | Agent testing, SecAI+ | An AI red team report with fixes |

---

## 🛠 Portfolio Projects

**Beginner**
1. Scan your own home network with Nmap and document how you hardened it.
2. Analyze a phishing email and write a one-page report.
3. Write a Python script that finds failed logins in a log file.

**Intermediate**

4. Build a Wazuh or Elastic lab, simulate five attacks with Atomic Red Team, and detect them.
5. Deploy GOAD, map attack paths in BloodHound, then fix them.
6. Add Semgrep, Trivy, and Gitleaks to a CI/CD pipeline.

**Advanced**

7. Compare an AI pentesting agent with your own manual test of the same vulnerable app.
8. Red team a chatbot or MCP server you built, then fix the weaknesses and retest.
9. Create a cryptographic inventory and a post-quantum migration plan for a sample company.

> Each write-up should cover the **goal, setup, steps, evidence, fix, and lessons learned**. Remove real IP addresses, credentials, and personal data before publishing.

---

## 📈 Tips for Success

- **Build a portfolio** — a GitHub repo with documented labs, CTF write-ups, and tools you've written often beats certifications in technical interviews.
- **Stay updated** 🔄 — subscribe to 2–3 newsletters *max* (avoid overload). [Risky Business](https://risky.biz/), [TLDR Sec](https://tldrsec.com/), and [BleepingComputer](https://www.bleepingcomputer.com/) are great starts.
- **Master core tools** 🔧 — Wireshark, Nmap, Burp Suite, Metasploit, Splunk, the Linux CLI, and basic SIEM querying appear in nearly every job description.
- **Use AI as a tutor, not a crutch** 🤖 — ask it to explain and quiz you, but solve labs yourself first. You cannot supervise an agent doing work you do not understand.
- **Develop soft skills** — communication separates senior people from technicians. Practice writing clear reports and explaining technical concepts to non-technical stakeholders.
- **Find a mentor** — ISC2 chapters, meetups, and thoughtful LinkedIn outreach. Most professionals will give 30 minutes to someone making genuine effort.
- **Do CTFs** 🚩 — pick one per month from [CTFtime](https://ctftime.org/). Even failing teaches a lot.
- **Ethics first** — never use your skills on systems you don't have written permission to test. One unethical act can end a security career.
- **Contribute to open source** 🛠️ — bug reports, docs, and small fixes are great resume material.
- **Embrace "Try Harder"** — persistence beats genius. Most senior pros got there by being stubborn, not brilliant.

---

## 📚 Recommended Books

- *The Web Application Hacker's Handbook* — Dafydd Stuttard & Marcus Pinto
- *Hacking: The Art of Exploitation* — Jon Erickson
- *The Tangled Web* — Michał Zalewski
- *Practical Malware Analysis* — Sikorski & Honig
- *Cybersecurity Essentials* — Charles J. Brooks et al. (great intro)
- *Sandworm* — Andy Greenberg (nation-state threats)
- *Countdown to Zero Day* — Kim Zetter (the Stuxnet story)
- *The Cuckoo's Egg* — Cliff Stoll (a classic)
- *Permanent Record* — Edward Snowden
- *Click Here to Kill Everybody* — Bruce Schneier
- *Blue Team Handbook* — Don Murdoch
- *RTFM / BTFM* (Red/Blue Team Field Manuals) — Ben Clark / Alan White (cheat-sheet style)

---

## 🤝 Communities

- [OWASP](https://owasp.org/) — open web application security; local chapters worldwide
- [DEF CON Groups](https://defcongroups.org/) — local hacker meetups
- [BSides](https://bsides.org/) — community-driven conferences globally
- [AI Village](https://aivillage.org/) — AI security and red teaming community
- [ISC2 Chapters](https://www.isc2.org/chapters)
- [ISACA Chapters](https://engage.isaca.org/home)
- **Philippines:** [ROOTCON](https://www.rootcon.org/) — the premier PH hacking conference
- **Discord:** TCM Security, John Hammond, NetworkChuck, and the official Hack The Box community servers

---

## 📖 Glossary

| Term | Meaning |
|---|---|
| **Agentic AI** | AI that plans and takes actions with tools, not just text |
| **EDR / XDR** | Detection and response on devices / across devices, identity, email, and cloud |
| **IOC / TTP** | Evidence of an attack / how an attacker operates |
| **Lateral movement** | Moving from one compromised system to others |
| **LOLBins** | Built-in system tools abused by attackers |
| **MCP** | Model Context Protocol, a standard for connecting AI apps to tools and data |
| **NHI** | Non-human identity, such as a service account, API key, or AI agent |
| **RAG** | Giving an AI model relevant documents before it answers |
| **SIEM / SOAR** | Collects and searches logs / automates the response |
| **SBOM** | A list of the components inside a piece of software |
| **Zero-day** | A flaw exploited before a fix is available |

---

## ❓ Frequently Asked Questions

### How do I start cybersecurity with no experience?
Start with networking and Linux fundamentals, then Security+ concepts. Do one hands-on lab (TryHackMe) per day and document what you learn publicly on GitHub. Aim for a first role like SOC Analyst Tier 1, junior analyst, or a help-desk → security pivot.

### Which certification should I get first?
For most people, **CompTIA Security+** is the best first cert — it's widely requested by employers. If budget is tight, the **Google Cybersecurity Certificate** is a strong, affordable starting point. **Network+** first if you lack networking background.

### Is the ISC2 CC still free?
No. The free "One Million Certified in Cybersecurity" program **closed to new enrollments on May 20, 2026**. The CC is now a paid exam with an annual maintenance fee, and its refreshed outline has applied since September 2026.

### Should I take Security+ SY0-701 or SY0-801?
If you are starting now, study for **SY0-801**. If you are well into **SY0-701** material, finish and pass the English exam before it retires on **June 11, 2027**. Both earn the same Security+ credential, valid for three years.

### Will AI replace cybersecurity jobs?
It is changing them more than erasing them. AI handles more repetitive triage and scanning, while people set scope, verify findings, make risk decisions, and secure the AI itself. In the 2026 ISC2 study, 69% of professionals said their role will stay relevant as AI improves. Entry-level work is shifting, so learn the fundamentals *and* how to supervise AI tools.

### Is agentic hacking legal?
Only with permission. The same laws apply whether you or an AI agent sends the traffic, and you are responsible for what your agent does. Stick to your own lab, CTFs, and bug bounty programs whose rules allow automated tools.

### Do I need to know how to code?
You don't need to be a software engineer, but you should be able to read and write scripts. Learn **Python** first, then **Bash**, and **PowerShell** if you'll work with Windows/Active Directory.

### Is a degree required for cybersecurity?
No. A degree helps with some employers, but hands-on skills, a portfolio, and relevant certs are what most hiring managers actually screen for.

### What are the fastest-growing cybersecurity areas in 2027?
**Cloud security**, **AI security** (including AI red teaming and securing agents), **identity/IAM** (including non-human/machine identity), and **OT/ICS security** — all with significant talent gaps.

### How long does it take to get a cybersecurity job?
With consistent effort, many people go from zero to a first entry-level role in roughly **6–12 months** — faster with prior IT experience, slower if studying part-time. The 6-month roadmap above is a realistic backbone.

---

## 🤗 Contributing

Contributions are welcome! If you spot a broken link, an outdated fact, or have a resource to add, please [open an issue or a pull request](https://github.com/carlcastanas/Cybersecurity-Roadmap/pulls). Please keep resources free or clearly labeled, and prefer official/canonical sources.

---

## 🔔 Follow for Updates

Tools, exams, and AI threats change fast, and this roadmap is updated to match. **Follow me on GitHub to get the latest updates in cybersecurity:**

[![Follow @carlcastanas on GitHub](https://img.shields.io/badge/Follow-%40carlcastanas-181717?style=for-the-badge&logo=github)](https://github.com/carlcastanas)
[![Star this repo](https://img.shields.io/badge/Star-this%20roadmap-FFD700?style=for-the-badge&logo=github&logoColor=white)](https://github.com/carlcastanas/Cybersecurity-Roadmap)

- 👤 **Follow** [@carlcastanas](https://github.com/carlcastanas) for new cybersecurity projects and guides.
- ⭐ **Star** this repo to save it and help others find it.
- 👀 **Watch** this repo to be notified about its activity.

### 🗺️ More Roadmaps

- [IT Curriculum and Training Guide](https://github.com/carlcastanas/IT-curriculum-guide) — a broad 2-year IT curriculum
- [Web Development Roadmap](https://github.com/carlcastanas/Web-Development-Roadmap) — frontend to full stack in 6 months
- [Computer Science Roadmap](https://github.com/carlcastanas/Computer-Science-Roadmap) — a 4-year computer science path
- [Software Engineer Roadmap](https://github.com/carlcastanas/Software-Engineer-Roadmap-2) — skills, portfolio, and career growth
- [IT Beginners Guide](https://github.com/carlcastanas/IT-GUIDE) — BSIT subjects with matching resources

---

## Connect with Me

- **GitHub:** [carlcastanas](https://github.com/carlcastanas)
- **LinkedIn:** [Carl Andrew Castañas](https://linkedin.com/in/carlcastanas)
- **Email:** [cacastanas@gmail.com](mailto:cacastanas@gmail.com)

---

## 🕒 Last Updated

- **Timezone:** Philippine Standard Time (PHT) — UTC+8
- **Last Updated:** December 28, 2026
- **Version:** 3.1 — 2027 Edition

> If this roadmap helped you, please ⭐ the repo — it helps others find it. Happy learning, and stay safe online! 🎉🔐
