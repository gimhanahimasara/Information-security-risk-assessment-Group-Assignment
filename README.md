## CyberneticsNexa Cybersecurity Risk Assessment Summary

This document details a comprehensive cybersecurity risk assessment for **CyberneticsNexa**, a digital services firm based in Gampola, Sri Lanka. Conducted by **Group K03** from the **Sri Lanka Institute of Information Technology (SLIIT)**, the project was executed under the SLIIT Cybersecurity Clinics Initiative.

### Key Assessment Details

* **Target Organization:** CyberneticsNexa is a micro-enterprise consisting of six employees, serving approximately 25 international and local clients annually. 
* **Methodology:** The team utilized a hybrid framework combining **ISO/IEC 27005:2022** for the risk management lifecycle and **NIST SP 800-30 Rev. 1** for qualitative likelihood and impact quantification. 
* **Timeline:** Initial engagement began with a questionnaire on 17 March 2026, followed by a formal Memorandum of Understanding (MoU) signed on 3 April 2026.

---

### Critical Risk Findings

The assessment identified **two Critical** and **five High** risks that threaten the firm's operations and client data integrity:

* **Expired Domain (R-01):** The company domain (*cyberneticsnexa.com*) was found to be expired during the assessment, creating a high-priority window for domain hijacking and brand impersonation. It has since been renewed.
* **Lack of Monitoring (R-02):** The network lacks traffic monitoring, which could allow an intruder to operate undetected for weeks.
* **Unmanaged BYOD (R-03):** Employees use personal laptops and phones for work without a centralized system to enforce encryption or remote wipe capabilities.
* **Regulatory Exposure (R-05):** There are identified gaps regarding compliance with the **Sri Lanka Personal Data Protection Act No. 9 of 2022** and the **EU GDPR**.

---

### Strategic Recommendations & Roadmap

The team proposed a three-phase remediation plan tailored to a small firm with limited financial resources:

* **Phase 1 (Immediate):** Focuses on domain renewal with DNSSEC and enabling audit logs on existing cloud platforms like Google Drive and OneDrive.
* **Phase 2 (Short term):** Involves deploying the open-source **Wazuh SIEM** for log aggregation and **Microsoft Intune** for mobile device management.
* **Phase 3 (Medium term):** Centers on drafting a formal **Information Security Policy** and performing a full compliance gap mapping for data protection regulations.

The engagement concluded with a one-hour cybersecurity awareness training session for all staff members, focusing on phishing identification, password hygiene, and secure cloud data handling to strengthen the firm's human defense layer.
