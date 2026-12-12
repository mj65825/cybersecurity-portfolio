# Melvin Jackson

### Cybersecurity Associate · Threat Researcher at KnowBe4


[![Security+](https://img.shields.io/badge/CompTIA%20Security%2B-Certified-E2231A?style=for-the-badge&logo=comptia&logoColor=white)](https://www.comptia.org/certifications/security) [![AWS CCP](https://img.shields.io/badge/AWS%20Cloud%20Practitioner-Certified-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/certification/certified-cloud-practitioner/)

---

## Profile

Cybersecurity associate and Threat Researcher at KnowBe4, focused on phishing and malware analysis. Earlier internships covered mobile app security, AI risk and governance, and federal vulnerability assessment. B.S. in Information Technology (Cybersecurity) from George Mason University, 3.7 GPA.

This repository holds my personal projects, built to learn how things work under the hood.

---

## Projects

### [Cooling CRM](https://github.com/mj65825/cooling-crm)

A free, self-hosted CRM I built in one month as a volunteer project for a data center cooling-liquid supplier, replacing Excel sheets and handwritten notes. It has a multi-currency deal pipeline, role-based access (Admin, Manager, Rep), TOTP two-factor sign-in, encrypted backups, an append-only audit log, privacy tools, and 152 automated tests. Built with AI-assisted development (Claude Code) using specification-driven prompts and test-first review. Security-tested and self-reviewed, with no third-party review yet, and not yet measured in daily use.

[Live demo (entirely fictional data)](https://mj65825.github.io/cooling-crm/)

### [Free AI Chatbot](https://github.com/mj65825/ai-chatbot)

A browser-based AI chatbot built from scratch in Python. It has three switchable bot personalities, conversation memory, streaming replies, a model picker, and save/load for past chats. It runs on Google's free Gemini API tier, or fully offline with a local model through Ollama.

- Python, Gradio, Google Gemini API (`google-genai`), Ollama, python-dotenv
- Provider layer keeps cloud and local AI interchangeable with a one-line config change
- API key kept in a gitignored `.env` file, never in source
- Offline pytest suite covering message handling, memory, error handling, and save/load

[Source, tests, and full documentation](https://github.com/mj65825/ai-chatbot)

### [Vulnerability Assessment Labs](Projects/Vulnerability-Assessment-Labs)

Hands-on scanning with Nmap, Nessus, and OpenVAS on my own machine and a Hack The Box Academy target. Compared scanner results, found an unpatched CVE, and wrote a report with CVSS scores and remediation steps.

### [Wireshark Traffic Analysis](Projects/Wireshark-Traffic-Analysis)

SIEM lab analyzing real traffic: Teams calls, DNS, TLS handshakes, and ARP, and what metadata reveals even when traffic is encrypted.

### [Productivity Dashboard with Amazon Kiro](Projects/AWS-Kiro-Dashboard)

Built at an AWS workshop with AI-assisted development: Pomodoro timer, task tracker, and live weather.

### [ATCAP Senior Capstone](Projects/ATCAP-Capstone)

Led a five-person team delivering a website, job application system, and Python review script for a home healthcare client.

---

## Experience

### Threat Researcher · KnowBe4
July 2026 to present

- Phishing and malware analysis
- Email classification

### Internships and capstone

- **NowSecure:** mobile application security
- **InterSec:** AI risk and governance
- **DHS:** vulnerability assessment using Nmap, OpenVAS, and Tenable, with CVE and CVSS
- **ATCAP:** healthcare IT consulting capstone, team lead

---

## Education

**George Mason University**: B.S. Information Technology (Cybersecurity), 2026 · GPA 3.7

---

## Certifications

- **CompTIA Security+**
- **AWS Certified Cloud Practitioner**

---

## Skills

**Security and Frameworks:** SIEM · NIST · MITRE ATT&CK · FedRAMP · Zero Trust · ISO 27001
**Vulnerability Assessment:** Nmap · OpenVAS · Tenable · CVE / CVSS
**Programming and Data:** Python · SQL · MongoDB

---

## Contact

- **LinkedIn:** [linkedin.com/in/melvin-jackson](https://www.linkedin.com/in/melvin-jackson)
- **GitHub:** [@mj65825](https://github.com/mj65825)

---

*All work in this repository is original.*
