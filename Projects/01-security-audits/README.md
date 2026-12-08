# Security Audit: Botium Toys

## 1. Project Overview

This project involved conducting a security audit of Botium Toys, a fictional small business. The purpose was to review the company's existing security controls and compliance practices, identify gaps, and recommend improvements to strengthen its overall security posture.

## 2. Scope

The audit covered the company's overall security program, including:

- On-premises equipment and employee devices.
- Internal network and internet access.
- Business systems, software, and services.
- Customer information and data storage.
- Storefront products and warehouse assets.
- Legacy systems requiring manual monitoring and maintenance.

## 3. Project Objectives

- Review the assets managed by the IT department.
- Assess existing security controls.
- Evaluate compliance with relevant security best practices.
- Identify weaknesses that could expose business and customer information.
- Provide recommendations to improve security and reduce potential risks.

## 4. Risk Assessment

The overall risk score provided for Botium Toys was **8 out of 10**, indicating a fairly high level of risk.

The main concerns identified during the assessment included:

- All employees had access to internally stored data, including potentially sensitive customer information.
- Credit card information was not encrypted.
- Least privilege and separation of duties were not implemented.
- No intrusion detection system was installed.
- Disaster recovery plans and backups were not in place.
- Password requirements were basic, with no centralized password management system.
- Legacy systems lacked a regular maintenance schedule and clearly defined intervention procedures.

The assessment also identified existing security measures, including firewall protection, antivirus software, data integrity controls, and physical security measures.

## 5. Controls Assessment

I reviewed the existing security controls and determined whether each control was currently implemented based on the information provided in the assessment.

### Controls Currently in Place

- Firewall
- Antivirus software
- Locks at offices, storefront, and warehouse
- CCTV surveillance
- Fire detection and prevention systems

### Controls Requiring Implementation or Improvement

- Least privilege
- Disaster recovery plans
- Stronger password policies
- Separation of duties
- Intrusion detection system (IDS)
- Regular data backups
- Scheduled legacy system monitoring and maintenance
- Data encryption
- Centralized password management system

## 6. Compliance Assessment

I reviewed the compliance best practices associated with PCI DSS, GDPR, and SOC 1/SOC 2.

### Payment Card Industry Data Security Standard (PCI DSS)

The assessment identified gaps in protecting customer payment information.

Key areas requiring improvement:

- Restrict access to credit card information to authorized employees.
- Secure the storage, processing, and transmission of payment information.
- Implement encryption to protect sensitive payment data.
- Improve password management policies and practices.

### General Data Protection Regulation (GDPR)

The assessment identified concerns regarding the protection and management of EU customer information.

Existing practices included a breach notification plan and established privacy policies, procedures, and processes.

Areas requiring improvement:

- Protect EU customer information through appropriate security controls.
- Properly classify and manage customer data.

### System and Organization Controls (SOC 1 and SOC 2)

The assessment identified weaknesses in access management and the protection of sensitive information.

Key areas requiring improvement:

- Establish appropriate user access policies.
- Protect personally identifiable information (PII) and sensitive personally identifiable information (SPII).
- Restrict access to sensitive data to authorized individuals.

Data integrity controls were identified as an existing strength.

## 7. Recommendations

Based on the assessment, I recommended implementing or improving the following security controls:

1. **Least Privilege:** Restrict employee access to only the information and systems required for their job responsibilities.

2. **Disaster Recovery and Backups:** Establish disaster recovery plans and regular backups to support business continuity and data recovery.

3. **Password Policies:** Strengthen password requirements. The assessment recommendation was to increase the minimum password length from 8 to 16 characters and include special characters.

4. **Separation of Duties:** Divide responsibilities to reduce unauthorized access and potential misuse of sensitive business information.

5. **Intrusion Detection System:** Implement an IDS to monitor network and system activity for suspicious behaviour.

6. **Legacy System Management:** Establish regular monitoring and maintenance schedules for legacy systems.

7. **Encryption:** Implement encryption to protect sensitive customer information, particularly payment card data.

8. **Password Management:** Introduce a centralized password management system to support stronger password practices.

9. **Access Management:** Implement appropriate security groups and access restrictions to ensure that only authorized employees can access sensitive information.

## 8. Key Learnings

Through this project, I gained practical experience in reviewing an organization's security controls, identifying weaknesses, and evaluating compliance-related security practices.

I also developed a better understanding of how access management, encryption, password policies, disaster recovery, and data protection contribute to an organization's overall security posture.

## 9. Skills Demonstrated

- Security auditing
- Risk assessment
- Security controls assessment
- Access control and least privilege
- Data protection and encryption concepts
- PCI DSS, GDPR, and SOC compliance awareness
- Security recommendations and documentation
- Business continuity considerations

## 10. Project Disclaimer

This project was completed as part of the Google Cybersecurity Certificate program using the Botium Toys fictional business scenario. The assessment and recommendations are based on the information provided in the course materials.
