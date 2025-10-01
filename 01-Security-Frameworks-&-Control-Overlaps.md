# 📘 Security Frameworks & Control Overlaps

## 🔹 NIST Frameworks
- **NIST CSF (Cybersecurity Framework)**
  - High-level roadmap for managing cyber risk.
  - 5 Functions: Identify, Protect, Detect, Respond, Recover.
  - Audience: Any business, public or private.
  - 👉 *Think: “The playbook.”*

- **NIST SP 800-53**
  - Detailed catalog of security and privacy controls.
  - Audience: U.S. federal agencies (and contractors).
  - Purpose: Comprehensive set of hundreds of controls (e.g., Access Control, Audit, Incident Response).
  - 👉 *Think: “The parts list & instruction manual.”*

- **NIST SP 800-171**
  - Subset of 800-53 (110 requirements).
  - Audience: Contractors handling **Controlled Unclassified Information (CUI)**.
  - Purpose: Protect sensitive government data outside federal systems.
  - 👉 *Think: “The trimmed-down recipe list for government contractors.”*

---

## 🔹 ISO 27001
- Published by **ISO/IEC**, globally recognized.
- Applies to **any organization** that wants to demonstrate strong security.
- Focus: Establish an **Information Security Management System (ISMS)**.
- Requires **independent certification audits**.
- 👉 *Think: “The global passport for information security.”*

---

## 🔹 HIPAA
- U.S. law protecting **health information (PHI/ePHI)**.
- Safeguards:
  - Administrative (policies, risk analysis).
  - Technical (encryption, audit controls, access control).
  - Physical (facility security).
- Includes **patient rights** (access to records, amendments).
- 👉 *Think: “The privacy doctor’s oath.”*

---

## 🔹 PCI-DSS
- Global standard for **cardholder data protection**.
- Very **prescriptive** requirements (encryption, segmentation, scanning).
- Requires **annual audits** by QSAs (large merchants) or self-assessment.
- Unique: Quarterly **ASV vulnerability scans**.
- 👉 *Think: “The security guard at the credit card terminal.”*

---

## 🔄 Common Control Overlaps
Across **NIST, ISO, HIPAA, PCI-DSS**, the same themes show up:

1. **Access Control** → Least privilege, restrict sensitive data access.
2. **Encryption & Data Protection** → Data at rest + in transit.
3. **Audit Logging & Monitoring** → Track who did what, detect anomalies.
4. **Incident Response** → Breach plans + reporting.
5. **Risk Assessment** → Identify threats, adjust controls.

✅ These are **the shared backbone of compliance frameworks.**

---

## ⚖️ Why a Company Can Pass One but Fail Another
1. **Different Scopes**
   - HIPAA → Only PHI.
   - PCI-DSS → Only cardholder data.
   - ISO → All information assets.
   - NIST 800-171 → Only CUI.

2. **Different Control Strengths**
   - PCI = strict (e.g., TLS 1.2 minimum).
   - ISO = flexible, risk-based.

3. **Different Proof Requirements**
   - NIST CSF = voluntary alignment.
   - ISO = independent certification.
   - PCI = QSA audit.
   - HIPAA = government enforcement/fines.

4. **Industry-Specific Extras**
   - HIPAA = patient rights.
   - PCI = quarterly vendor scans.
   - ISO = continuous improvement cycle.

---

## 📊 Framework Comparison Table

| Framework     | Scope             | Control Style            | Audit Requirement              | Unique Extras |
|---------------|------------------|--------------------------|--------------------------------|---------------|
| **NIST CSF**  | Broad (any org)  | High-level, flexible     | Voluntary                      | 5 core functions (Identify, Protect, Detect, Respond, Recover) |
| **NIST 800-53** | Federal systems | Detailed control catalog | Required for federal agencies  | Hundreds of controls by impact level |
| **NIST 800-171** | Contractors w/ CUI | Subset of 800-53 | Self-attestation → CMMC audits | Federal contracting compliance |
| **ISO 27001** | Any org, global  | Risk-based, flexible     | Independent certification audit | Requires ISMS + continuous improvement |
| **HIPAA**     | U.S. healthcare PHI | Prescriptive + flexible | OCR audits, fines              | Patient access & rights |
| **PCI-DSS**   | Cardholder data  | Very prescriptive        | QSA audit or SAQ               | Quarterly ASV scans |

---

## 🎯 Key Takeaway
- The **controls overlap heavily** (access control, encryption, logging, incident response, risk mgmt).
- But **scope, strictness, and proof differ**, which is why being compliant with one doesn’t guarantee compliance with another.
