# Incident Handler's Journal

## Project Overview

This project involved maintaining an incident handler's journal to document cybersecurity investigations, network traffic analysis, threat intelligence activities, and incident response procedures.

Throughout the project, I applied structured incident documentation techniques, explored different phases of the incident response lifecycle, and used cybersecurity tools to analyse network traffic and investigate a suspicious file hash.

The journal contains four documented entries covering ransomware incident analysis, packet capture analysis, command-line network traffic capture, and malicious file hash investigation.

## Project Objectives

- Develop structured incident documentation skills.
- Apply the NIST Incident Response Lifecycle to simulated security incidents.
- Document security incidents using the 5 W's methodology.
- Analyse network traffic using Wireshark and tcpdump.
- Investigate a suspicious file hash using VirusTotal.
- Identify potential preventive security controls.
- Strengthen incident detection and analysis skills.

## Journal Entries

| Entry | Date | Activity | Tool Used |
|---|---|---|---|
| #1 | December 22, 2026 | Ransomware Incident Documentation | N/A |
| #2 | December 23, 2026 | Network Packet Capture Analysis | Wireshark |
| #3 | December 25, 2026 | Command-Line Network Traffic Capture | tcpdump |
| #4 | December 27, 2026 | Suspicious File Hash Investigation | VirusTotal |

## Entry 1: Ransomware Incident Documentation

### Incident Overview

Documented a simulated ransomware incident affecting a healthcare organization. The incident involved a phishing email that led to the encryption of critical files and disruption of business operations.

### Incident Response Phases

**Detection and Analysis**

- Reviewed the circumstances surrounding the ransomware incident.
- Documented the organization's initial detection of the attack.
- Identified the involvement of external technical support in analysing the incident.

**Containment, Eradication, and Recovery**

- Documented the organization's decision to shut down affected systems to limit the spread of ransomware.
- Reviewed the organization's reliance on external assistance for remediation and recovery.

### Incident Documentation: The 5 W's

| Category | Findings |
|---|---|
| Who | An organized group of malicious threat actors. |
| What | A ransomware attack. |
| When | Tuesday at 9:00 AM. |
| Where | A healthcare organization. |
| Why | Financial gain through ransom demands. |

### Additional Security Considerations

Identified areas requiring further investigation and potential security improvements:

- Email filtering and phishing protection.
- Endpoint detection capabilities.
- Offline backup availability.
- Employee security awareness training.
- Effectiveness of existing preventive security controls.

## Entry 2: Network Packet Capture Analysis

### Tool Used: Wireshark

Used Wireshark, a graphical network protocol analyzer, to inspect a network packet capture file and reinforce my existing network traffic analysis skills.

### Activities Performed

- Examined a network packet capture file.
- Reviewed network traffic using the Wireshark graphical interface.
- Practised packet inspection and traffic analysis.
- Reinforced my understanding of network visibility in security investigations.

### Key Takeaway

This activity strengthened my familiarity with packet capture analysis and reinforced the importance of network traffic visibility when investigating potential security incidents.

## Entry 3: Command-Line Network Traffic Capture

### Tool Used: tcpdump

Used tcpdump, a command-line network packet analyzer, to capture and inspect network traffic through a terminal-based interface.

### Activities Performed

- Captured network traffic using tcpdump.
- Practised command-line syntax and filtering options.
- Reviewed command flags to obtain relevant network traffic.
- Reinforced my existing command-line network analysis skills.

### Key Takeaway

This activity highlighted the importance of command-line accuracy, appropriate traffic filters, and output verification when performing network traffic analysis.

## Entry 4: Suspicious File Hash Investigation

### Incident Response Phase

Detection and Analysis

### Tool Used: VirusTotal

Investigated a suspicious file hash associated with a simulated phishing incident at a financial services organization.

Acting as a SOC analyst within the scenario, I reviewed an automated security alert and used VirusTotal to investigate the suspicious file.

### Indicator of Compromise (IOC)

**Indicator Type:** SHA-256 file hash

```text
54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b
```

### Activities Performed

- Reviewed the automated security alert.
- Investigated the suspicious SHA-256 file hash using VirusTotal.
- Examined available malware detection information.
- Identified the file as malicious based on the investigation findings.
- Documented the incident using the 5 W's methodology.

### Incident Documentation: The 5 W's

| Category | Findings |
|---|---|
| Who | An unknown malicious threat actor. |
| What | A phishing email containing a malicious attachment. |
| When | 1:20 PM, when the IDS generated an alert to the SOC. |
| Where | An employee's computer at a financial services organization. |
| Why | The incident occurred after an employee downloaded and executed the malicious attachment. The attacker's underlying motive was unknown. |

### Security Recommendations

Identified employee security awareness training as an area for improvement to reduce the risks associated with malicious email attachments and phishing attacks.

## Tools and Technologies

| Tool | Category | Application |
|---|---|---|
| Wireshark | Network Protocol Analysis | Packet capture inspection and network traffic analysis. |
| tcpdump | Command-Line Network Analysis | Network traffic capture and filtering. |
| VirusTotal | Threat Intelligence | Suspicious file hash investigation and malware identification. |
| SHA-256 | Cryptographic Hashing | File identification and IOC investigation. |

## Security Frameworks and Methodologies

| Framework or Methodology | Application |
|---|---|
| NIST Incident Response Lifecycle | Understanding and documenting incident response phases. |
| 5 W's Methodology | Structured documentation of security incidents. |
| Indicator of Compromise (IOC) Analysis | Investigating suspicious file hashes. |
| Network Traffic Analysis | Examining packet captures and network activity. |
| Threat Intelligence | Evaluating suspicious artifacts using available detection information. |

## Key Skills Demonstrated

- Incident documentation and reporting.
- Incident detection and analysis.
- Network packet capture and inspection.
- Command-line network traffic analysis.
- Threat intelligence investigation.
- SHA-256 file hash analysis.
- Indicator of Compromise investigation.
- Phishing and ransomware incident analysis.
- Security control recommendations.
- Analytical thinking and technical documentation.

## Reflections and Lessons Learned

### Technical Accuracy

Working with tcpdump reinforced the importance of precise command-line syntax, appropriate filtering, and verification of results during network traffic analysis.

### Incident Response

This project expanded my understanding of incident detection and response by demonstrating how preparation, investigation, containment, recovery, and documentation contribute to an organized response process.

### Network Traffic Analysis

Using familiar tools such as Wireshark and tcpdump within structured cybersecurity exercises helped me strengthen my network analysis skills and understand their relevance to security operations.

## Project Evidence

The accompanying incident handler's journal contains four dated entries documenting the incident scenarios, cybersecurity tools used, investigation findings, additional security considerations, and personal learning reflections.

## Summary

Through this project, I applied structured incident documentation techniques, analysed network traffic, investigated a suspicious file hash, and reviewed incident response procedures.

The activity strengthened my understanding of how technical analysis, threat intelligence, incident documentation, and preventive security controls contribute to effective cybersecurity operations.

## Disclaimer

This project was completed as part of the Google Cybersecurity Professional Certificate, specifically the Detection and Response course. All incident investigations were conducted using educational scenarios and lab environments rather than live organizational security incidents.
