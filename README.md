
# EternalBlue (MS17-010) — Windows Vulnerability Assessment

## Project Overview

This project documents an academic cybersecurity practical focused on understanding and assessing the MS17-010 vulnerability, commonly known as EternalBlue.

The assessment was conducted in a controlled virtual lab environment using Kali Linux and an intentionally vulnerable Windows 7 virtual machine hosted in Oracle VirtualBox.

The purpose of this practical was to understand vulnerability assessment, identify security weaknesses associated with SMB, observe the assessment process, and study appropriate remediation measures.

## Objectives

- Understand the MS17-010 vulnerability and its security implications.
- Explore SMB vulnerability assessment concepts.
- Use network security assessment tools in a controlled lab.
- Observe and document the assessment results.
- Understand security recommendations and remediation measures.

## Lab Environment

| Component | Description |
|---|---|
| Attacker Environment | Kali Linux |
| Target Environment | Windows 7 Virtual Machine |
| Virtualization | Oracle VirtualBox |
| Network | Virtual lab network |
| Assessment Type | Controlled vulnerability assessment |

## Tools Used

- Nmap
- Metasploit Framework
- SearchSploit (where applicable)
- Kali Linux
- Oracle VirtualBox

## Methodology

The practical followed a structured vulnerability assessment workflow:

1. Lab environment preparation.
2. Target system identification.
3. Network and service assessment.
4. MS17-010 vulnerability assessment.
5. Controlled validation within the virtual lab.
6. Documentation of observations.
7. Security recommendations and remediation.

Detailed operational steps and original practical evidence are maintained in the accompanying lab report.

## Key Learning Outcomes

Through this practical, I gained experience with:

- Understanding the security risks associated with vulnerable SMB services.
- Working with Kali Linux security assessment tools.
- Understanding vulnerability identification and validation.
- Configuring and working with virtual machines.
- Documenting technical observations.
- Recognizing the importance of security patching and secure configurations.

## Security Recommendations

- Apply the official Microsoft security updates relevant to MS17-010.
- Disable SMBv1 where it is not required.
- Restrict unnecessary SMB network exposure.
- Maintain updated operating systems and security configurations.
- Monitor network activity for suspicious SMB-related behavior.

## Project Documentation

The original practical report is available in the `Report/` directory.

It contains the lab documentation, methodology, observations, assessment results, recommendations, and practical screenshots.

## Disclaimer

This project was conducted for academic learning in a controlled virtual lab using a Windows 7 virtual machine owned and configured by me.

All assessment activities were limited to the isolated educational environment. This documentation is intended for cybersecurity education and defensive security awareness.

---

**Project Type:** Academic Cybersecurity Practical  
**Topic:** Windows Vulnerability Assessment  
**Vulnerability:** MS17-010 (EternalBlue)
