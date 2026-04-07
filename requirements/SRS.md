# Software Requirements Specification (SRS)
**Project Name:** Hybrid AI-Assisted Patient Journey Web App
**Date:** 2026-04-07

---

## 1. Introduction
### 1.1 Purpose
This Software Requirements Specification (SRS) document provides a comprehensive overview of the technical and functional requirements for the Hybrid AI-Assisted Patient Journey Web App. The intended audience includes the AI engineering team, frontend/backend developers, project managers, and regulatory compliance officers. 

### 1.2 Scope
The system is designed to streamline the clinical encounter by providing a hybrid asynchronous/synchronous workflow. It features a patient-facing application for pre-visit data collection and a provider-facing portal equipped with ambient AI for real-time SOAP note generation. It fundamentally changes how clinical data is captured to eliminate the administrative burden on physicians.

### 1.3 Definitions, Acronyms, and Abbreviations
* **OCR**: Optical Character Recognition
* **SOAP**: Subjective, Objective, Assessment, and Plan
* **CDSS**: Clinical Decision Support System
* **XAI**: Explainable AI
* **EHR**: Electronic Health Record
* **HL7 / FHIR**: Standard protocols for healthcare data exchange
* **RBAC**: Role-Based Access Control

---

## 2. Overall Description
### 2.1 Product Perspective
The system functions as an autonomous intake and intelligent assistant layered over existing EHR ecosystems. It comprises a patient-facing module and a provider-facing module, bridged by a continuous AI data persistence layer.

### 2.2 Product Functions
* Digitization of patient intake via dynamic symptom checking and medical document OCR.
* Real-time triage reporting and risk stratification.
* Ambient speech-to-text recording during synchronous clinic visits to auto-draft SOAP notes.
* A comprehensive data persistence loop mapping patient input, AI output, and the doctor’s final diagnosis.

### 2.3 User Characteristics & Stakeholders
* **Patients:** Require high accessibility, simple UI (WCAG 2.1 AA compliant, 8th-grade reading level), and data privacy constraints.
* **Physicians:** Require an “invisible UI” to focus entirely on patients, highly accurate ambient listening, and transparent Explainable AI rationale.
* **Support Staff (Admins):** Need real-time visibility over asynchronous queues and smart scheduling tools.
* **AI & Data Engineers:** Rely on high-quality transactional logs to compute AI correction rates for iterative model improvement.
* **Compliance Officers:** Require robust audit trails and stringent access controls (HIPAA/GDPR compliance).

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### 3.1.1 Patient-Facing App (Asynchronous Flow)
* **FR-1 [Intelligent Intake]:** The system shall provide an adaptive symptom checker capable of presenting follow-up questions dynamically based on initial patient input.
* **FR-2 [Smart Uploads]:** The system shall allow patients to upload medical records and employ AI OCR to automatically extract and map clinical data.
* **FR-3 [Asynchronous Feedback]:** The system shall allow physicians to send direct messages/requests to the patient to clarify symptoms or gather additional documents prior to a visit.
* **FR-4 [Post-Visit Interaction]:** The system shall generate simplified treatment plans, manage smart medication reminders, and enable chatbot-based follow-ups for the patient.

#### 3.1.2 Provider-Facing Portal (Synchronous Flow)
* **FR-5 [Triage Dashboard]:** The system shall present an AI-ranked queue of patients with synthesized pre-visit reports and flagged EHR care gaps.
* **FR-6 [In-Visit Ambient AI]:** The system shall execute real-time speech-to-text recording during patient-provider conversations, integrating triage data and speech to automatically draft structured SOAP notes.
* **FR-7 [CDSS Assistance]:** The Clinical Decision Support System shall produce alerts for drug interactions and condition correlations prior to the provider finalizing a diagnosis.
* **FR-8 [Explainable AI (XAI)]:** The system shall use visual markers to indicate the logical origin of AI-suggested diagnoses within the SOAP note body.

#### 3.1.3 Backend & Data Governance
* **FR-9 [Persist All Data Protocol]:** The system shall continuously monitor and store a 4-step data sequence:
  1. Raw Patient Input
  2. Intermediate AI Output
  3. Final Doctor Diagnosis
  4. Decision Logs (deltas between AI output and doctor's final entry)
* **FR-10 [AI Governance Loop]:** The system shall compute "Correction Rates" continuously to generate data bundles for LLM fine-tuning and future model training.

### 3.2 Non-Functional Requirements
* **NFR-1 [Performance - Latency]:** Real-time audio processing latency shall remain under 500ms. Logic transitions in the patient intake questionnaire shall evaluate and load in under 1 second.
* **NFR-2 [Usability]:** The patient interface shall be WCAG 2.1 AA compliant. The provider interface shall adopt an "invisible UI" strategy.
* **NFR-3 [Scalability/Uptime]:** The application infrastructure must tolerate 300% traffic spikes (such as during flu season) while maintaining a strict 99.9% uptime Service Level Agreement (SLA).
* **NFR-4 [Security]:** The system must employ AES-256 for symmetric encryption of data at rest and utilize TLS 1.3 for data in transit. It must strictly follow regional healthcare laws (e.g., HIPAA).
* **NFR-5 [Interoperability]:** The backend architecture must support HL7 v2 and FHIR APIs for universal EHR compatibility.

---

## 4. System Business Logic (Workflow)

### 4.1 Phase 1: Intake & Triage (Asynchronous)
Patients initiate the process by completing the adaptive questionnaire and uploading documents. The AI processes these inputs and creates a Triage Report. If information is insufficient, physicians may request additional inputs without requiring a synchronous meeting. If sufficient, the patient is scheduled.

### 4.2 Phase 2: Examination & Analysis (Synchronous)
During the consultation (telehealth or in-person), ambient AI performs continuous speech-to-text tracking. Incorporating pre-compiled triage data, the system drafts the SOAP note and presents findings. The physician reviews the note, potentially responding to CDSS alerts, and formalizes a diagnosis.

### 4.3 Phase 3: Persistence & Treatment
Once finalized, the treatment plan is mapped to the EHR. Simultaneously, the system enforces the "Persist All Data Protocol", storing the entire pipeline data (Input ➝ AI Suggestion ➝ Doctor Diagnosis ➝ Delta) for compliance and analysis.

### 4.4 Phase 4: Governance & Iterative Learning
Post-consultation follow-up ensures patient adherence while system logs measure "Correction Rates" or model derivations. This drives continuous model re-training and comprehensive clinical auditing.
