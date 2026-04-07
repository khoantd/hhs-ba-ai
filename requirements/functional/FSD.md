# Functional Specification Document (FSD)
**Project Name:** Hybrid AI-Assisted Patient Journey Web App
**Date:** 2026-04-07

---

## 1. Introduction

### 1.1 Purpose
This Functional Specification Document (FSD) dictates how the Hybrid AI-Assisted Patient Journey Web App will operate to meet the business needs and software requirements delineated in the BRD and SRS. It acts as the blueprint for software engineers, UX/UI designers, and QA testers to design, build, and validate the system's features.

### 1.2 Scope
The system handles a hybrid healthcare workflow spanning two modules:
1. **Asynchronous Patient Module:** Patient intake, symptom checking, document OCR, and post-visit followup.
2. **Synchronous Provider Module:** Triage dashboard, ambient clinical listening, AI SOAP note generation, and data persistence for AI retraining.

---

## 2. System Workflow & Data Flow Overview

The platform uses a 4-phase "Hybrid Flow":
1. **Intake & Triage (Async):** Patient inputs data $\rightarrow$ OCR/AI analysis $\rightarrow$ Doctor reviews pre-visit $\rightarrow$ Request missing info or Schedule.
2. **Examination (Sync):** Doctor $\leftrightarrow$ Patient interaction $\rightarrow$ Ambient AI listens $\rightarrow$ Contextual NLP $\rightarrow$ Auto-draft SOAP.
3. **Decision & Persistence:** Doctor finalizes diagnosis $\rightarrow$ CDSS flags issues $\rightarrow$ Final record saved $\rightarrow$ *Persist All Data Protocol* logs (Input, AI Output, Doctor Diagnosis, Delta).
4. **Governance:** AI correction rates calculated for future model fine-tuning.

---

## 3. Functional Modules & Details

### 3.1 Patient-Facing Application (Asynchronous Module)

#### 3.1.1 Feature: Adaptive Intelligent Intake
* **Description:** A dynamic questionnaire that adapts next questions based on current answers.
* **Inputs:** Patient demographics, chief complaint, medical history, behavioral/lifestyle factors.
* **Process:** 
    * Patient selects a symptom.
    * Decision tree logic triggers follow-up specifics (e.g., if "headache", ask for "duration" and "severity").
* **Outputs:** Structured JSON payload representing the patient's self-reported baseline.
* **Validation:** Form fields must load transitions in < 1s. Mandatory fields must be completed.

#### 3.1.2 Feature: Smart Document Upload & OCR
* **Description:** Patients upload prior lab results or medical history securely.
* **Inputs:** PDF, JPEG, or PNG files.
* **Process:** 
    * System scans document using AI OCR.
    * NLP pipeline extracts key clinical entities (e.g., diagnoses, medications, lab values).
    * Maps extracted values to standardized codes (e.g., ICD-10, RxNorm) and highlights discrepancies.
* **Outputs:** Digitized data appended to the Intake summary.

#### 3.1.3 Feature: Asynchronous Messaging & Feedback
* **Description:** A two-way secure messaging system mimicking an asynchronous loop before the actual appointment.
* **Inputs:** Doctor queries or requests for clarification; Patient responses.
* **Process:** 
    * If triage output indicates missing info, doctor clicks "Request Info".
    * Patient receives push/email/SMS notification.
* **Outputs:** Updated intake profile.

#### 3.1.4 Feature: Post-Visit Dashboard & Care Plan
* **Description:** Provides layperson summaries of the clinical visit and treatment.
* **Inputs:** Finalized SOAP note and treatment plan from the provider.
* **Process:** 
    * AI translates complex medical jargon into an 8th-grade reading level summary.
    * Generates smart push reminders for medications or follow-up appointments.
* **Outputs:** Patient-viewable summary UI.

### 3.2 Provider-Facing Portal (Synchronous Module)

#### 3.2.1 Feature: AI Triage Dashboard
* **Description:** A queue management interface prioritizing patients based on clinical risk.
* **Inputs:** Combined async data (Intake + OCR Docs).
* **Process:** 
    * Aggregates and scores severity based on triage logic.
    * Flags missing or critical "care gaps" (e.g., overdue screenings).
* **Outputs:** Sorted lists (High, Medium, Low risk) with expandable patient synopses.

#### 3.2.2 Feature: In-Visit Ambient AI (Live Speech-to-Text)
* **Description:** An invisible UI capability recording and transcribing the consultation in real time.
* **Inputs:** Audio stream from provider's device microphone.
* **Process:** 
    * Filters background noise and identifies dual-speaker dialogue (diarization).
    * Connects live audio context to the pre-loaded triage profile.
* **Outputs:** Temporarily buffered text transcription of the visit.
* **Validation:** Processing latency must remain < 500ms to preserve context.

#### 3.2.3 Feature: SOAP Note Auto-Generation & XAI (Explainable AI)
* **Description:** Automatically synthesizes recording + intake into a structured medical note.
* **Inputs:** Triage summary JSON + Audio transcript.
* **Process:** 
    * Generates fields for Subjective (patient complaints), Objective (measurable data), Assessment (diagnoses), and Plan (treatment).
    * **XAI Markers:** System visually highlights AI-suggested assessments and links them back to specific audio citations or intake responses via tooltips/anchors.
* **Outputs:** Editable SOAP note interface.

#### 3.2.4 Feature: Clinical Decision Support System (CDSS)
* **Description:** Proactive safety netting before final sign-off.
* **Inputs:** Proposed Plan (prescriptions, referrals) vs. Patient History.
* **Process:** 
    * Cross-references databases for drug-drug interactions, allergies, and contraindications.
* **Outputs:** Intrusive (red) or passive (yellow) UI alerts requiring physician acknowledgment/override.

### 3.3 Backend Data Processing & Governance

#### 3.3.1 Feature: Persist All Data Protocol
* **Description:** The core logging mechanism supporting compliance and ML retraining.
* **Inputs:** The four stages of the visit.
* **Process:** 
    * System triggers an atomic transaction upon "Sign-Off" that saves 4 distinct blobs to the Data Lake:
        1. Raw Inputs (Self-report + transcript).
        2. AI Intermediate Output (Raw generated SOAP).
        3. Final Doctor Diagnosis (Edited SOAP).
        4. Delta/Decision Log (Diff between step 2 and step 3).
* **Outputs:** Encrypted immutable audit logs in the DB.

#### 3.3.2 Feature: EHR Interoperability (HL7/FHIR)
* **Description:** System capability to push/pull from external hospital systems.
* **Inputs/Outputs:** Standardized payload formatting mapping the Final Doctor Record into the central hospital EHR.

---

## 4. Error Handling & Exception Scenarios

| Scenario | System Behavior | Fallback Mechanism |
| :--- | :--- | :--- |
| Audio quality is poor / too noisy | Alerts doctor via UI: "Low Audio Quality" | Doctor switches to manual keyword dictation or manual typing. |
| Patient uploads unreadable PDF | System flags document as "Manual Review Needed" | Doctor or administrative staff manually reviews doc. |
| AI hallucination in SOAP note | XAI marker shows low confidence | Doctor manually edits the SOAP note; Delta log records the heavy correction for model retraining. |
| CDSS detects severe drug interaction | Hard stop error modal displayed | Doctor must provide a written override reason to proceed. |

---

## 5. UI/UX Considerations
* **Provider Portal (Invisible UI):** Minimal clicks. High contrast for readability. Must not require scrolling while ambient listening is active so the doctor maintains eye contact with the patient.
* **Patient App:** Mobile-first approach. Large interactive tap targets. Multi-language support (English/Vietnamese based on `BRD_vi.md` context) and WCAG 2.1 AA accessibility out of the box.

---
**End of Functional Specifications Document**
