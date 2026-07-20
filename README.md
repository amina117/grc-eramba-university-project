# GRC Implementation with Eramba — Asset & Risk Management

A Governance, Risk, and Compliance (GRC) system built for a university-style organization using **Eramba**, covering asset identification, risk scoring, and risk treatment mapping.

**Author:** Amina Albalushi — Cyber Security Student, Bahrain Polytechnic
**Role on this project: Asset and Risk Lead**

> 📌 **Note:** This was a 4-person group project for a university GRC module. My role covered the **Asset Register, Risk Classification methodology, and Asset Risk Register** sections shown below. Policy management, compliance mapping, privacy records, and incident reporting were handled by teammates as part of the same shared Eramba system.

---

## 📌 Overview

The project simulates a GRC system for a university providing online education, student records, research services, and campus IT. Using **Eramba Community Edition 3.27.3**, the team built a connected system linking organizational structure, assets, risks, policies, controls, compliance requirements, and incidents — all in one platform.

**Frameworks referenced:** NIST CSF 2.0 and ISO 27001:2022

**Lab environment:**
| Component | Details |
|---|---|
| GRC Tool | Eramba Community Edition 3.27.3 |
| Environment | Isolated local lab |
| Main modules used | Organization, Asset Management, Risk Management, Control Catalog, Compliance Management, Security Operations, Dashboard |

---

## 🏢 Organization Setup

The organization was structured into three business units — **Research & Faculty, Student Affairs, and IT Infrastructure** — so that every asset and risk has a clear, accountable owner.

![Business Units](images/01-business-units.png)
*Business units configured in Eramba, showing risks linked to responsible university areas.*

---

## 📊 Risk Classification & Calculation Method

*(My section starts here — Asset and Risk Lead)*

Before assets could be risk-scored, a consistent classification model was configured: **likelihood** (Rare → Frequent) and **impact** (Insignificant → Catastrophic), scored together on a single matrix so results are comparable across all assets.

![Risk Classification Values](images/02-risk-classification-values.png)
*Likelihood and impact categories used to score risk consistently.*

![Risk Calculation Method](images/03-risk-calculation-method.png)
*Risk calculation method configured and enabled in Eramba.*

![Risk Appetite Matrix](images/04-risk-appetite-matrix.png)
*Risk appetite matrix — how Eramba classifies scores as tolerable, moderate, or severe.*

---

## 🖥️ Asset Register

Five assets were registered, spanning hardware, software, and data — the data assets were prioritized since they carry the most privacy/protection relevance.

| Asset | Type | Business Unit | Main Risk |
|---|---|---|---|
| Faculty Laptops | Hardware | IT Infrastructure | Phishing – Staff Credentials |
| Core Switch | Hardware | IT Infrastructure | Hardware Failure – Core Switch |
| LMS Platform | Software | IT Infrastructure | DDoS – LMS Platform |
| Research IP Data | Data Asset | Research & Faculty | Unauthorized Access – Research Data |
| Student Grade DB | Data Asset | Student Affairs | Ransomware – Student Grade DB |

![Asset Register](images/05-asset-register.png)
*Asset register with five assets, including at least two data assets.*

---

## ⚠️ Asset Risk Register

Each identified risk was scored, given a treatment decision, and linked to a specific control. Most severe risks were mitigated; the hardware failure risk was formally **accepted** rather than treated, since accepting lower-impact risks is a valid GRC decision when mitigation cost outweighs the risk.

| Risk | Asset | Score / Level | Treatment | Linked Control |
|---|---|---|---|---|
| Phishing – Staff Credentials | Faculty Laptops | 8 / Severe | Mitigate | Password Management & MFA |
| Hardware Failure – Core Switch | Core Switch | 7 / Moderate | Accept | Data Encryption |
| DDoS – LMS Platform | LMS Platform | 9 / Severe | Mitigate | Incident Detection & Response |
| Unauthorized Access – Research Data | Research IP Data | 6 / Moderate | Mitigate | Data Encryption |
| Ransomware – Student Grade DB | Student Grade DB | 10 / Severe | Mitigate | Daily Automated Backups |

![Asset Risk Register](images/06-asset-risk-register.png)
*Asset risk register showing all five risks, linked to their respective assets and controls.*

![Risk Matrix Dashboard](images/07-risk-matrix-dashboard.png)
*Asset-based risk matrix on the Eramba dashboard, showing risk distribution across likelihood and impact.*

---

## ✅ Key Findings (My Section)

- Identified and registered **5 organizational assets** across hardware, software, and data categories
- Configured a consistent **likelihood × impact risk scoring model** used across the entire GRC system
- Built the **Asset Risk Register**, linking every risk to a specific asset, a treatment decision, and a control
- Highest-scoring risks were **Ransomware (Student Grade DB)** and **DDoS (LMS Platform)** — both scored Severe and mitigated with automated backups and incident detection/response controls respectively

## 🛠️ Skills Demonstrated

- Asset identification and classification (hardware, software, data)
- Risk assessment methodology (likelihood × impact scoring)
- Risk treatment decision-making (mitigate vs. accept)
- GRC platform administration (Eramba)
- Mapping risks to organizational business units and ownership
- Alignment with recognized frameworks (NIST CSF 2.0, ISO 27001:2022)

---

*This project was completed as part of a university Governance, Risk & Compliance module at Bahrain Polytechnic. Full system also includes policy management, compliance mapping, privacy records, and incident handling — completed by teammates as part of the shared group deliverable.*
