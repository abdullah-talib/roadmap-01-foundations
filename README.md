# Stage 1: Security Foundations

Part of the [Blue Team Roadmap](https://github.com/abdullah-talib/blue-team-roadmap). Next stage: [Networking and Linux](https://github.com/abdullah-talib/roadmap-02-networking-linux)

**Goal:** understand the language of security well enough to follow a SOC meeting, read an incident report and pass an entry-level exam such as CompTIA Security+.

**Time:** 4 to 6 weeks at about 10 hours a week.

## What to learn

- [ ] CIA triad: confidentiality, integrity, availability
- [ ] Authentication vs authorisation, MFA, password storage (hashing and salting)
- [ ] Common threats: phishing, malware types, ransomware, social engineering, insider threats
- [ ] Vulnerabilities, exploits and risk (likelihood times impact)
- [ ] Cryptography basics: symmetric vs asymmetric, hashing, certificates, TLS
- [ ] Security controls: preventive, detective, corrective; defence in depth
- [ ] The attack lifecycle: Cyber Kill Chain and an introduction to MITRE ATT&CK
- [ ] Security roles: SOC analyst, incident responder, forensic analyst, pentester, GRC
- [ ] Basics of law and compliance: GDPR, ISO 27001 at a high level

## Free resources

| Resource | Type | Why |
|---|---|---|
| [Professor Messer: CompTIA Security+](https://www.professormesser.com) | Video course | Complete, free, exam-aligned course |
| [Google Cybersecurity Certificate](https://grow.google/certificates/cybersecurity/) | Structured course | Beginner friendly, includes SIEM and Python basics; financial aid is available on Coursera |
| [Cisco Networking Academy: Introduction to Cybersecurity](https://www.netacad.com) | Short course | Free, good first overview |
| [TryHackMe: Pre Security and Cyber Security 101 paths](https://tryhackme.com) | Hands-on labs | Learn by doing in the browser; many rooms are free |
| [MITRE ATT&CK](https://attack.mitre.org) | Reference | The shared language for attacker behaviour used in every SOC |

## Hands-on labs

1. Complete the free introductory TryHackMe rooms on security principles and phishing.
2. Analyse three real phishing emails from your own spam folder: check sender headers, links (without clicking) and attachments. Write down the red flags.
3. Hash a file with `sha256sum` (Linux) or `Get-FileHash` (PowerShell), change one byte, hash it again and explain the difference.

## Portfolio project

Create a repository called `security-notes` and write a one-page explanation, in your own words, for each topic in the checklist above. Add a diagram of the Cyber Kill Chain with one real-world example for each phase.

## Done when

- [ ] You can explain each checklist topic to a non-technical friend in two minutes
- [ ] You can name five ATT&CK tactics and give one technique for each
- [ ] You score above 80% on practice questions for Security+

## License

[MIT](LICENSE)
