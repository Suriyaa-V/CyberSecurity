# 90-Day Cybersecurity Career Transition Roadmap

---

## How to use this roadmap

- Each phase builds on the last. Do not skip the foundations phase even if some topics feel familiar, since security framing of networking and OS concepts differs from development framing.
- Every topic lists a lab or deliverable. Complete and document it with a short write-up, a GitHub repo, or a screenshot log. These become your portfolio and your interview talking points.
- By day 90 you should have a public GitHub portfolio, three to five documented security projects, one vulnerable-app writeup in the style of a bug bounty report, and a working knowledge base across networking, AppSec, cloud, and at least one specialization track.
- Pick one specialization track (AppSec, Cloud Security, or DevSecOps) to go deep on by Day 45. The roadmap covers shared foundations first, then branches.

---

## Phase 1: Foundations (Days 1 to 30)

### Week 1: Networking and protocols for security

Topics: OSI and TCP/IP models, TCP vs UDP, DNS resolution flow, HTTP and HTTPS request lifecycle, TLS handshake, ports and common services, firewalls and NAT basics.

Labs:

- Capture live traffic with Wireshark on your own machine and identify a full TCP handshake, a DNS query, and a TLS handshake in the capture.
- Use curl with verbose output and openssl s\_client to manually inspect an HTTPS handshake against a real site.
- Document: a one-page write-up explaining the TLS handshake in your own words with your own packet capture screenshots.

### Week 2: Linux and systems fundamentals

Topics: file permissions and ownership, users and groups, process management, systemd services, package management, log locations under /var/log, SSH configuration and key-based auth, basic firewall rules with iptables or ufw.

Labs:

- Spin up a free-tier Linux VM (DigitalOcean, AWS EC2 free tier, or local VirtualBox).
- Harden SSH by disabling password auth, changing the default port, and setting up fail2ban.
- Write a bash script that audits file permissions across a directory tree and flags world-writable files.
- Document: a GitHub repo with the hardening script and a before and after checklist.

### Week 3: Security fundamentals and threat modeling

Topics: the CIA triad, authentication vs authorization, common attack classes such as injection, broken access control, misconfiguration, SSRF, and deserialization, the OWASP Top 10, STRIDE threat modeling, and the MITRE ATT&CK framework at a conceptual level.

Labs:

- Pick one application you have built in your SDE career, or a sample app, and produce a STRIDE threat model for it: diagram the data flow, list trust boundaries, and identify at least five threats per STRIDE category.
- Map a recent public CVE, relevant to a language or framework you know, to the OWASP Top 10 category it falls under, and write a short technical summary of root cause and fix.
- Document: a threat model diagram plus a written analysis, stored in your portfolio repo.

### Week 4: Cryptography and identity basics

Topics: symmetric vs asymmetric encryption, hashing vs encryption, HMAC, digital signatures, certificate chains and PKI, password storage with bcrypt or argon2 and salting, OAuth 2.0 and OIDC flows, JWT structure and common JWT vulnerabilities such as algorithm confusion and missing signature verification.

Labs:

- Decode a JWT manually, header, payload, and signature, using base64, then verify or forge a token against a deliberately weak secret using a tool such as jwt\_tool.
- Implement a small script that correctly hashes and verifies passwords with bcrypt, and a second version with a common mistake such as unsalted MD5, and document why one is broken.
- Document: a write-up comparing the two implementations with a clear vulnerability explanation.

End of Phase 1 checkpoint: you should be able to explain networking, Linux hardening, the OWASP Top 10, and JWT and auth flaws fluently, each backed by a lab artifact in your portfolio repo.

---

## Phase 2: Core Security Skills and Specialization (Days 31 to 60)

Continue all three sub-tracks lightly through Week 5, then commit to one deep track for Weeks 6 to 8.

### Week 5 (shared): Web application security practice

Topics: SQL injection, XSS in its reflected, stored, and DOM-based forms, CSRF, SSRF, IDOR and broken access control, security headers such as CSP, HSTS, and X-Frame-Options, and API security basics such as rate limiting, auth, and mass assignment.

Labs:

- Work through PortSwigger Web Security Academy, which is free, completing the labs for SQLi, all three XSS types, CSRF, SSRF, and access control. This is the single best resource for hands-on, legal, structured AppSec practice.
- Set up OWASP Juice Shop or DVWA locally in Docker and manually find and document five distinct vulnerabilities across different classes.
- Document: a findings report for each vulnerability in the style of a real bug bounty submission, including steps to reproduce, impact, proof of concept, and a suggested fix.

### Choose your track for Weeks 6 to 8

---

#### Track A: Application Security (AppSec)

Week 6, secure code review and SAST/DAST:

- Topics: manual code review methodology, common vulnerable code patterns per language, SAST tools such as Semgrep, CodeQL, and SonarQube, and DAST tools such as OWASP ZAP and Burp Suite Community.
- Labs: run Semgrep and CodeQL against an intentionally vulnerable open-source repo, such as the OWASP Juice Shop source or NodeGoat. Triage the findings, eliminate false positives, and write remediation pull requests for three real findings.
- Document: a GitHub pull request, even against your own fork, showing the vulnerable code, the scanner finding, and your fix with explanation.

Week 7, API security and authentication deep dive:

- Topics: the OWASP API Security Top 10, GraphQL-specific risks such as introspection abuse and batching attacks, OAuth misconfigurations, and rate limiting and abuse prevention.
- Labs: use crAPI (Completely Ridiculous API) or another OWASP vulnerable API project to practice finding BOLA and IDOR, mass assignment, and broken object-level authorization.
- Document: an API security assessment report with Postman or Insomnia collections demonstrating each exploit.

Week 8, secure SDLC and AppSec program design:

- Topics: shifting security left, security requirements gathering, dependency and SCA scanning with tools such as Dependabot and Snyk, secrets scanning with gitleaks or trufflehog, and security champions programs.
- Labs: add a full security pipeline to one of your own GitHub repos, with SAST, dependency scanning, and secrets scanning as GitHub Actions, failing the build on high-severity findings.
- Document: the working CI/CD pipeline config in your portfolio repo with a README explaining each gate.

---

#### Track B: Cloud Security

Week 6, cloud fundamentals and IAM:

- Topics: the shared responsibility model, AWS, Azure, or GCP core services, IAM policies and least privilege, cloud-native logging such as CloudTrail and VPC Flow Logs, and identity federation.
- Labs: build a deliberately over-permissioned IAM policy, then use a tool such as Prowler or ScoutSuite to detect the misconfiguration. Fix it to least privilege and re-scan.
- Document: before and after IAM policy JSON with scan reports.

Week 7, cloud misconfigurations and container security:

- Topics: public storage buckets, exposed secrets in cloud metadata, security groups and network security groups, Kubernetes security basics such as RBAC, network policies, and pod security standards, and container image scanning.
- Labs: deploy a small Kubernetes cluster using kind or minikube, misconfigure RBAC deliberately, then detect and fix it. Scan a container image with Trivy and remediate the findings.
- Document: a cluster security assessment write-up with before and after Trivy and kube-bench scan output.

Week 8, infrastructure as code security and cloud detection:

- Topics: Terraform and CloudFormation security scanning with Checkov or tfsec, cloud security posture management concepts, basic SIEM and log analysis, and incident response fundamentals in cloud environments.
- Labs: write a Terraform module for a small AWS environment, intentionally include two or three misconfigurations, scan with Checkov, and fix them. Set up CloudTrail plus a simple alert for a risky API call such as an IAM policy change.
- Document: a Terraform repo with Checkov CI integration and an incident response runbook for the alert you built.

---

#### Track C: DevSecOps

Week 6, CI/CD pipeline security:

- Topics: pipeline threat models such as poisoned pipeline execution and dependency confusion, secrets management with Vault or AWS Secrets Manager, signed commits and artifact signing with Sigstore or cosign, and SBOM generation.
- Labs: harden a GitHub Actions pipeline by adding OIDC-based cloud auth with no long-lived keys, generate an SBOM with Syft, and sign a container image with cosign and verify the signature.
- Document: pipeline config plus SBOM output and signature verification log in your portfolio repo.

Week 7, automated security gates:

- Topics: integrating SAST, DAST, SCA, and secrets scanning into pipelines, policy as code with OPA or Conftest, break-the-build thresholds, and security testing in staging environments.
- Labs: build a full pipeline with sequential gates, lint, then SAST, then SCA, then container scan, then deploy, using OPA to enforce a policy such as no containers running as root.
- Document: a pipeline-as-code repo with a README diagramming each gate and what it blocks.

Week 8, observability and automated response:

- Topics: centralized logging for security events, basic detection engineering, automated remediation such as a function reacting to a cloud security finding, and security game days.
- Labs: trigger a simulated cloud misconfiguration and build an automated function-based response that remediates it, such as auto-revoking an overly permissive security group rule, and sends an alert.
- Document: an architecture diagram, the code, and a short incident timeline write-up.

---

## Phase 3: Integration, Portfolio, and Interview Readiness (Days 61 to 90)

### Week 9: Capture the Flag practice and applied pentesting mindset

Topics: methodology for approaching unknown targets, enumeration, and privilege escalation basics.

Labs:

- Complete five to ten boxes on TryHackMe, starting with its Junior Penetration Tester path, or HackTheBox starting boxes.
- Document: write-ups for three machines, each following a consistent structure of recon, vulnerability, exploitation, privilege escalation, and lessons learned.

### Week 10: Bug bounty practice, legal and real-world

Topics: responsible disclosure, bug bounty platform mechanics, and report writing standards.

Labs:

- Create accounts on HackerOne and Bugcrowd. Review public disclosed reports to study report quality and severity reasoning.
- Attempt a few in-scope public programs or their training labs, since many platforms have sandbox programs for beginners.
- Document: even if you do not find a live bug, produce one polished mock report based on a lab finding from Phase 2, written to the same standard as a real submission.

### Week 11: Certification and structured validation

Topics: choose based on your track, since these validate your 90 days of practice to employers.

- AppSec: eJPT or OSCP for the longer term, or GWAPT.
- Cloud Security: AWS Certified Security Specialty, or a cloud provider’s security fundamentals certification.
- DevSecOps: Certified Kubernetes Security Specialist, or a GitLab or GitHub security certification.

Action: register for and begin studying toward one exam relevant to your track. Even if the exam date lands after Day 90, having it scheduled is a strong interview signal.

### Week 12: Portfolio consolidation and interview preparation

Deliverables to finalize:

1. A single GitHub portfolio repo, or a set of pinned repos, containing your threat model, vulnerability write-ups, hardened CI/CD pipeline, cloud and IaC security configs, and CTF or bug bounty write-ups.
2. A one-page summary document mapping each project to the skills and OWASP or MITRE categories it demonstrates.
3. A resume rewrite that reframes your SDE experience through a security lens. For example, built authentication service becomes designed and implemented an OAuth2-based authentication service, including threat modeling of token handling and session fixation risks.

Interview preparation topics to drill:

- Walk through your threat model project end to end, unprompted.
- Explain the difference between reflected, stored, and DOM-based XSS with an example of each.
- Explain least-privilege IAM design with a real example from your labs.
- Describe a full attack chain you reproduced in your CTF or vulnerable-app work, including root cause and fix.
- Be ready for a live or take-home practical exercise: reviewing a vulnerable code snippet, a misconfigured IAM policy, or a Dockerfile, and identifying issues on the spot.

---

## Free-Tier Notes and Alternatives (verified December 2026)

Two tools in this roadmap have real limits worth knowing before you rely on them. Both have a genuinely free workaround.

### AWS EC2 (Week 2 Linux VM lab)

AWS changed its free tier structure on July 15, 2025. New accounts no longer get the old 12 months of 750 free EC2 hours. Instead, new accounts get a Free plan with $100 to $200 in credits that expire after 6 months, and access to a limited set of services.

- Still works for this lab, but track usage and budget the 6-month window.
- Free alternative with no account, no time limit, and no credit card: run the VM locally in VirtualBox (free, open source) or in Hyper-V/KVM if already available on your machine. This is the simpler default for the Week 2 Linux hardening lab.
- Other free alternative: Oracle Cloud’s Always Free tier still offers small compute instances with no expiry, if a cloud-hosted VM is preferred over local.

### TryHackMe and HackTheBox (Week 9 CTF practice)

- TryHackMe’s free tier includes hundreds of free rooms, but only 1 hour per day of their in-browser AttackBox, and most full learning paths require Premium.
- Free workaround: connect to TryHackMe’s free rooms over OpenVPN from your own local VM instead of the AttackBox. This removes the daily time cap entirely.
- HackTheBox’s free tier gives full access to older and retired machines and a portion of challenges; current active machines require VIP. The guided Academy content is a separate paid product.
- Free alternative covering the same ground: picoCTF (free, beginner-friendly, now run by Carnegie Mellon’s CyLab Security Academy) and OverTheWire’s Bandit/Natas wargames (free, no account limits) both substitute well for the Week 9 CTF practice if avoiding paid tiers entirely.

Everything else listed in this roadmap (PortSwigger Web Security Academy, OWASP Juice Shop, DVWA, NodeGoat, crAPI, Semgrep, CodeQL, OWASP ZAP, Burp Suite Community, Prowler, ScoutSuite, Checkov, tfsec, Trivy, kube-bench, gitleaks, trufflehog, Atomic Red Team, Cryptopals, pwn.college, Sigstore/cosign, Syft, Vault Community Edition, OPA/Conftest) remains fully free with no time limit or credit requirement for the practice this roadmap asks for.

## Core Resource List

- PortSwigger Web Security Academy, free, the gold standard for AppSec hands-on learning.
- OWASP Juice Shop, DVWA, and NodeGoat, intentionally vulnerable apps for safe practice.
- TryHackMe and HackTheBox, structured, legal offensive security practice.
- crAPI, a vulnerable API for API security practice.
- Prowler, ScoutSuite, Checkov, tfsec, Trivy, Semgrep, CodeQL, and gitleaks, open-source scanning tools to install and use directly in labs.
- MITRE ATT&CK and the OWASP Top 10 and API Security Top 10, reference frameworks to anchor your write-ups in industry-standard language.

---

## Summary Timeline

| Days | Focus |
| --- | --- |
| 1 to 7 | Networking for security |
| 8 to 14 | Linux hardening |
| 15 to 21 | Security fundamentals, threat modeling |
| 22 to 30 | Cryptography, auth, JWT |
| 31 to 37 | Core web app vulnerabilities, shared |
| 38 to 58 | Deep specialization track: AppSec, Cloud, or DevSecOps |
| 59 to 65 | CTF practice |
| 66 to 72 | Bug bounty practice and reporting |
| 73 to 79 | Certification study |
| 80 to 90 | Portfolio consolidation and interview prep |

By Day 90, every claim on your resume should trace back to a specific repo, report, or scan output you can open and walk through live in an interview.

---

---

## Beyond Day 90: Closing the Gap to Senior-Level Readiness

This roadmap gets you to interview-ready at the entry to associate level. The three gaps below are what separate that from senior or specialist-level readiness, with the specific practice and tools to close each one. Plan to pick this up once the 90-day plan is complete.

### 1. Real incident history and scale experience

The 90-day plan teaches you to find and fix issues in small, controlled labs. Senior roles expect you to have handled live incidents and systems at scale. Ways to build this without a security job yet:

- Practice structured incident response on blue-team platforms built for this: **LetsDefend**, **Blue Team Labs Online**, and **CyberDefenders** all give realistic SOC-analyst scenarios with logs, alerts, and a timeline to reconstruct.
- Stand up a home SIEM and feed it real log volume: install the free **ELK stack** or **Splunk Free**, forward logs from several VMs, and practice writing detection rules and triaging the alerts they generate.
- Run or join a **purple team exercise**: use **Atomic Red Team** to simulate real attacker techniques (mapped to MITRE ATT&CK) against your home lab, then detect and respond to your own simulated attack.
- Volunteer for on-call or incident-response shadowing if your current company has a security team, even informally, to see real triage and postmortems.
- Write blameless postmortems for your own lab incidents (the CTF boxes and misconfigurations you already found) using a real postmortem template, since the format itself is what interviewers expect you to know.

### 2. Narrow, deep technical areas

Some interviewers test one subject in real depth rather than breadth. Pick based on your target track:

- Cryptography internals: work through the **Cryptopals Crypto Challenges** (free, hands-on, builds real attacks against weak crypto implementations).
- Kernel and binary exploitation: start with **pwn.college**, then **Open Security Training 2**, moving toward the **OSED** (Offensive Security Exploit Developer) certification path if this becomes your specialty.
- Compliance frameworks in depth: read the actual **NIST SP 800-53** control catalog and the **ISO/IEC 27001** standard rather than summaries, and consider shadowing or assisting on a real SOC 2 or ISO audit if your company runs one.
- Cloud-specific depth: go beyond Prowler/Checkov scans into **AWS Certified Security – Specialty** or **CKS** exam-level material, which forces depth over breadth in one platform.

### 3. System-design-level security interviews

This is a distinct interview format: given an open-ended prompt (“design a secure file-sharing service”, “secure a multi-tenant SaaS platform”), you must design the system live, narrating security trade-offs the way an SDE narrates scalability trade-offs in a normal system design interview. To build this skill:

- Practice designing systems against prompts that specifically require reasoning about authentication, authorization boundaries, data encryption at rest and in transit, network segmentation, and secrets management, not just functional architecture.
- Use **Adam Shostack’s “Threat Modeling: Designing for Security”** as a working method, not just a reference, by applying it live to a system you sketch out loud.
- Rehearse by taking a normal SDE system design prompt (such as a URL shortener or a chat app) and re-doing it with security as the primary lens: where are the trust boundaries, what happens if each component is compromised, what is logged and alerted on.
- Do mock interviews specifically in this format, with a peer or using Claude as the interviewer, and practice narrating trade-offs out loud rather than just producing a correct diagram silently.
- Study a handful of real post-incident public write-ups (major breaches with public root-cause analyses) and practice explaining, from the design level, what architectural change would have prevented each one.
