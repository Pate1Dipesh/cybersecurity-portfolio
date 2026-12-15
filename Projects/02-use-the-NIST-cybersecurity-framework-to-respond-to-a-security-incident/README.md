# NIST Cybersecurity Framework: Security Incident Response

## 1. Project Overview

This project involved analyzing a Denial of Service (DoS) attack against a multimedia company using the NIST Cybersecurity Framework (CSF 2.0).

The company experienced a network disruption caused by an incoming flood of ICMP packets that overwhelmed its internal network. The attack was possible because of an unconfigured firewall, resulting in network services becoming unavailable for two hours.

The objective was to analyze the incident and develop a security improvement plan using the six core functions of NIST CSF 2.0: Govern, Identify, Protect, Detect, Respond, and Recover.

## 2. Incident Scenario

The company experienced a DoS attack in which a malicious actor flooded its network with ICMP packets.

The attack disrupted internal network traffic and prevented employees from accessing normal network resources for approximately two hours.

The investigation identified an unconfigured firewall as the primary vulnerability that allowed the attack to overwhelm the network.

### Initial Response

The incident management team took the following actions:

- Blocked incoming ICMP packets.
- Temporarily took non-critical network services offline.
- Restored critical network services.

### Security Improvements Implemented

Following the investigation, the network security team implemented:

- A new firewall rule to limit the rate of incoming ICMP packets.
- Source IP address verification to identify and block spoofed IP addresses.
- Network monitoring software to detect abnormal traffic patterns.
- An IDS/IPS system to filter suspicious ICMP traffic.

## 3. NIST Cybersecurity Framework (CSF 2.0) Analysis

I used the six core functions of NIST CSF 2.0 to analyze the incident and identify improvements needed to strengthen the company's network security.

### 3.1 Govern

The organization needs a formal network configuration and change management policy to prevent future firewall misconfigurations.

Key improvements identified:

- Establish a formal network configuration and change management policy.
- Require regular firewall audits before deploying configuration changes.
- Define clear roles and responsibilities between the network security and incident management teams.
- Establish approval procedures for firewall rule changes.
- Define escalation responsibilities during security incidents.
- Ensure management reviews and approves budgets for monitoring tools and security improvements.
- Conduct periodic incident response reviews.

### 3.2 Identify

The investigation identified an ICMP flood attack that disrupted internal network services and affected the company's business operations, including web design, graphic design, and social media marketing workflows.

Key findings:

- An unconfigured firewall was the primary vulnerability.
- Incoming ICMP traffic was not properly restricted.
- Internal network services and business operations were affected.
- Critical systems and employees requiring access to network resources needed to be identified.

The organization should maintain an inventory of affected systems, network infrastructure, and business-critical resources to better understand potential risks and prioritize protection.

### 3.3 Protect

The network security team implemented additional protective measures to reduce the likelihood and impact of similar attacks.

Implemented security improvements:

- Configured firewall rules to rate-limit incoming ICMP packets.
- Enabled source IP address verification to identify spoofed IP addresses.
- Implemented an Intrusion Prevention System (IPS) to filter suspicious ICMP traffic.

Additional improvements identified:

- Update firewall configuration and change management procedures.
- Provide staff awareness training to help prevent configuration mistakes.
- Review network security configurations regularly to reduce the risk of similar vulnerabilities.

### 3.4 Detect

The incident highlighted the importance of continuous network monitoring and early detection of abnormal traffic patterns.

The following improvements were identified:

- Deploy network monitoring software to identify unusual incoming traffic.
- Implement an Intrusion Detection System (IDS) to monitor network activity and identify suspicious traffic.
- Use monitoring and alerting capabilities to identify unusual increases in ICMP traffic.
- Consider implementing a Security Information and Event Management (SIEM) solution to centralize log analysis and generate real-time alerts.

A SIEM solution was identified as an additional recommendation to improve visibility and incident detection.

### 3.5 Respond

The organization needs a structured incident response plan to minimize disruption and manage future DoS attacks effectively.

Recommended response procedures:

1. Identify the attack by reviewing network activity and security alerts.
2. Isolate affected systems where necessary to prevent further disruption.
3. Block malicious traffic through appropriate firewall rules.
4. Analyze firewall and network logs to investigate the source and cause of the incident.
5. Prioritize critical network services and restore essential business operations.
6. Notify upper management and communicate service disruptions to affected clients when applicable.
7. Report the incident to appropriate legal authorities when required.

The response procedures should be documented and communicated to the cybersecurity team, incident management team, IT staff, and other relevant stakeholders.

### 3.6 Recover

The recovery process should focus on restoring affected network services and returning business operations to normal.

Recommended recovery procedures:

- Temporarily keep non-critical network services offline to reduce network congestion.
- Maintain firewall restrictions against malicious incoming ICMP traffic.
- Restore critical network services first.
- Monitor network activity to confirm that the attack has subsided.
- Once malicious traffic has subsided and existing ICMP packets have timed out, gradually restore non-critical systems and services.
- Verify that restored network services are functioning normally.

The organization should also review its recovery procedures and identify improvements that could reduce downtime during future incidents.

## 4. Post-Incident Improvements

The incident highlighted the importance of reviewing security weaknesses after an attack rather than focusing only on restoring services.

The following areas should receive continued attention:

- **Root Cause:** Review firewall configurations and identify why the unconfigured firewall allowed the attack.
- **Network Monitoring:** Evaluate monitoring capabilities and identify gaps in detecting abnormal traffic.
- **Security Controls:** Regularly review firewall rules, IDS/IPS configurations, and network protection measures.
- **Incident Response:** Update incident response procedures based on lessons learned from the attack.
- **Staff Awareness:** Provide appropriate training to reduce configuration mistakes.
- **Continuous Improvement:** Regularly review network security policies and monitoring procedures to improve the organization's security posture.

## 5. Key Skills Demonstrated

- NIST Cybersecurity Framework (CSF 2.0)
- Security incident analysis
- Denial of Service (DoS) attack analysis
- ICMP flood attack concepts
- Firewall security and configuration management
- Network monitoring
- Intrusion Detection and Prevention Systems (IDS/IPS)
- Incident response planning
- Security risk identification
- Business continuity and recovery planning

## 6. Project Disclaimer

This project was completed as part of the Google Cybersecurity Certificate program using a simulated cybersecurity incident scenario. The analysis and recommendations are based on the scenario and course materials.
