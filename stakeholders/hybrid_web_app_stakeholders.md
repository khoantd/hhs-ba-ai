# Stakeholder Analysis: Hybrid AI-Assisted Patient Journey Web App

This document outlines the key stakeholders involved in the development, deployment, and ongoing usage of the AI-Assisted Patient Journey system.

## 1. Primary Users (Direct Interaction)

### 1.1. Patients & Caregivers
* **Role:** The end-users of the patient-facing application.
* **Key Interactions:** Registering profile, filling out dynamic symptom checkers, uploading medical documents for OCR, responding to asynchronous data requests, and viewing post-visit care plans.
* **Core Interests:** Easy-to-use interface, clear explanations of health conditions (8th-grade reading level), data privacy, less waiting time at the clinic, and convenient follow-up care.

### 1.2. Physicians / Medical Doctors
* **Role:** The primary medical decision-makers using the provider-facing portal.
* **Key Interactions:** Reviewing AI-generated triage summaries, triggering asynchronous information loops, conducting visits entirely free from screen-typing (using ambient AI listening), reviewing/correcting AI-generated SOAP notes, and prescribing treatments.
* **Core Interests:** Reducing administrative burden (time saved on typing notes), having accurate and explainable AI insights (XAI), intuitive "invisible UI," and robust clinical decision support (drug interaction alerts).

## 2. Secondary Users (Operational & Support)

### 2.1. Clinical Support Staff (Nurses & Medical Assistants)
* **Role:** Operations facilitators.
* **Key Interactions:** Monitoring patient triage queues, verifying manually if automated workflows fail, and scheduling final tele-health or in-person visits.
* **Core Interests:** Smooth hand-offs between system queues, clear visibility into patient status, and reliable scheduling tools.

### 2.2. Data Science & AI Engineering Team
* **Role:** Maintainers of the core AI intelligence.
* **Key Interactions:** Monitoring the "AI Correction Rate," resolving model drift, retraining LLMs using the Data Lake (Input -> AI Prediction -> Final Record), and tweaking the symptom logic.
* **Core Interests:** High-quality, clean, persisted data loops (Raw Input + Final Doctor Diagnosis) to act as ground truth for continuous model improvement.

## 3. Executive & Regulatory Stakeholders

### 3.1. Clinic / Hospital Management (C-Suite & Administrators)
* **Role:** The business sponsors of the project.
* **Key Interactions:** Viewing high-level population health dashboards, analyzing time-saved metrics, and reviewing overall system ROI.
* **Core Interests:** Increased clinic throughput, cost reduction, patient satisfaction scores, and overall population health improvements.

### 3.2. Legal & Compliance Officers
* **Role:** Observers ensuring the system operates within legal bounds.
* **Key Interactions:** Auditing the "Decision Logs" tracking when and why doctors changed AI outputs.
* **Core Interests:** Adherence to healthcare data laws (e.g., HIPAA, GDPR, regional MoH guidelines), robust audit trails (Persist All Data protocol), and strict role-based access controls (RBAC).

### 3.3. IT Operations & Enterprise Architects
* **Role:** Maintainers of the technical infrastructure.
* **Key Interactions:** Monitoring system uptime, managing cloud integrations, and maintaining standard EHR interoperability APIs (HL7/FHIR).
* **Core Interests:** Scalability, system security (encryption at rest/transit), and minimizing system-down emergencies.
