# 🔐 Enhancing Cybersecurity through Zero Trust Implementation

<div align="center">

![Security](https://img.shields.io/badge/Zero%20Trust%20Architecture-CC0000?style=for-the-badge&logo=cisco&logoColor=white)
![IAM](https://img.shields.io/badge/Identity%20%26%20Access%20Management-8B0000?style=for-the-badge&logo=auth0&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM%20Monitoring-222222?style=for-the-badge)
![HIPAA](https://img.shields.io/badge/HIPAA%20Compliance-006400?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2ECC71?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-INFO%205737-blueviolet?style=for-the-badge)

**A comprehensive research and implementation framework for Zero Trust Security in healthcare — covering IAM, network segmentation, continuous monitoring, and HIPAA compliance.**

[📌 Overview](#-overview) • [🏗 Architecture](#-zero-trust-architecture) • [🔍 Case Studies](#-case-studies) • [📂 Structure](#-project-structure)

</div>

---

## 📌 Overview

Traditional perimeter-based security assumes that once someone is inside a network, they can be trusted. In today's threat landscape — with insider attacks, advanced persistent threats, and sprawling connected devices — this assumption is **dangerously wrong**.

This project implements and evaluates **Zero Trust Architecture (ZTA)** with a specific focus on the **healthcare sector**, where sensitive patient data and HIPAA compliance requirements create some of the highest stakes in cybersecurity.

> **Core Principle:** *"Never trust. Always verify."*

---

## 🎯 Research Objectives

1. Design a Zero Trust framework tailored for healthcare organizations
2. Implement Identity and Access Management (IAM) with MFA and RBAC
3. Evaluate network segmentation strategies to contain breach impact
4. Deploy SIEM-based continuous monitoring for real-time threat detection
5. Validate compliance alignment with HIPAA regulations
6. Analyze real-world case studies (Mayo Clinic, telemedicine platforms)

---

## 🏗 Zero Trust Architecture

### Domain 1 — Identity & Access Management (IAM)

| Component | Description |
|---|---|
| **Multi-Factor Authentication (MFA)** | Biometrics + one-time passwords to prevent unauthorized access |
| **Role-Based Access Control (RBAC)** | Permissions tied to job roles — limits lateral movement |
| **Continuous User Validation** | Session-level monitoring adjusting access by time, location & device |

### Domain 2 — Network Security

| Component | Description |
|---|---|
| **Network Segmentation** | Divides infrastructure into isolated zones to contain breaches |
| **Micro-Segmentation** | Granular control between individual workloads and services |
| **SIEM Integration** | Real-time threat detection and automated incident response |
| **IoT Security** | Securing connected medical devices (monitors, imaging equipment) |

---

## 🔍 Case Studies

### 🏥 Case Study 1: Mayo Clinic
- Implemented MFA + RBAC across clinical systems
- Achieved measurable reduction in unauthorized access incidents
- HIPAA-compliant access controls with audit trails for all sensitive data

### 💻 Case Study 2: Telemedicine Platform
- Zero Trust applied to remote patient-provider interactions
- Encrypted sessions with continuous device trust validation
- Micro-segmented architecture to isolate patient records from billing systems

---

## 🚀 Key Outcomes

- Defined a **3-milestone implementation roadmap**: IAM → Network Segmentation → Continuous Monitoring
- Produced a **concept map** linking ZTA principles to healthcare-specific threats
- Demonstrated how ZTA reduces the attack surface for ransomware, insider threats, and credential theft
- Outlined future enhancements: **AI-powered threat detection** and **blockchain-based decentralized authentication**

---

## 📂 Project Structure

```
📁 zero-trust-cybersecurity/
│
├── 📊 INFO-5737_GROUP-3_FINAL_PPT.pptx      ← Presentation deck
├── 📄 project_report.docx                   ← Full research report
├── 📄 README.md
│
└── 📁 docs/
    ├── concept_map.png                       ← ZTA concept map
    ├── iam_framework.md                      ← IAM implementation notes
    └── network_segmentation.md               ← Network architecture notes
```

---

## 🛡 Security Concepts Covered

`Zero Trust Architecture` `Identity & Access Management` `Multi-Factor Authentication` `Role-Based Access Control` `Network Segmentation` `Micro-Segmentation` `SIEM` `HIPAA Compliance` `IoT Security` `Continuous Monitoring` `Ransomware Defense` `Insider Threat Mitigation`

---

## 👥 Team

| Member | Role |
|---|---|
| Tharun Reddy Marreddy | IAM framework & network security analysis |presentation|Team Lead
| Blessy Peddada | Research & case study development |
| Sashi Kiran Maddineni | Concept mapping & documentation |
| Vijaya Rama Reddy Mallidi | SIEM & monitoring research |
| Yusmitha Lekha Prathi | Compliance & reporting |

**Course:** INFO 5737 — Information Security | University of North Texas  
**Professor:** Dr. Tae Hee Lee

---

<div align="center">
Made with ❤️ | <a href="https://github.com/Tharun3052">Tharun Reddy</a>
</div>
