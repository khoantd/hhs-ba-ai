# Epics and User Stories Overview

This document breaks down the Hybrid AI-Assisted Patient Journey Web App Functional Specification Document (FSD) into Epics and User Stories suitable for agile team delivery.

---

## Epic 1: Asynchronous Patient Module (Patient Facing App)
**Objective:** Enable patients to autonomously perform intelligent intake, upload medical documents, and receive post-visit follow-ups efficiently.

### 1.1 Secure Access & Identity Verification
*   **As a** patient,
*   **I want** to securely log in using my email and verify my identity via multi-factor authentication (OTP and DOB),
*   **So that** my sensitive health data remains protected and HIPAA compliant.
*   **Acceptance Criteria:**
    *   Email-based login flow with 6-digit OTP verification.
    *   Secondary identity confirmation via Date of Birth (DOB).
    *   Trust indicators (HIPAA badges, inclusion certifications) visible on the landing page.
    *   Mobile-optimized input fields for numeric codes.

### 1.2 Dashboard & Global Navigation
*   **As a** patient,
*   **I want** a centralized dashboard with a grid-based layout and a global hamburger menu,
*   **So that** I can quickly access different health modules like Labs, Rx, and Appointments.
*   **Acceptance Criteria:**
    *   6-item grid layout: Account, Appointments, Assessments, Labs, Rx, Messages.
    *   "Task List" view on the home screen showing current status (e.g., "All caught up").
    *   Global hamburger menu providing access to Profile, Insurance, Health History, Vitals, and Settings.
    *   Visible language toggle and user avatar on the home screen.

### 1.3 Adaptive Intelligent Intake (Clinical Layer 1)
*   **As a** patient,
*   **I want** to fill out an adaptive intelligent intake form,
*   **So that** I only answer relevant follow-up questions tailored to my initial symptoms, reducing my administrative burden.
*   **Acceptance Criteria:**
    *   System dynamically shows follow-up questions depending on selected baseline symptoms using decision tree logic.
    *   Form UI transitions load in under 1 second.
    *   Mandatory fields must be completed before submission.
    *   Outputs a structured JSON payload on completion.

### 1.4 Smart Document Upload & Identity Evidence
*   **As a** patient,
*   **I want** to securely upload photos of my government-issued ID and prior lab results,
*   **So that** my identity is verified and my clinical records are appended to my profile.
*   **Acceptance Criteria:**
    *   Allows mobile camera capture or file upload for ID cards.
    *   Supports PDF, JPEG, and PNG for lab result uploads.
    *   System scans using AI OCR and extracts key clinical entities using an NLP pipeline.
    *   Documents failing OCR extraction flag a "Manual Review Needed" alert for staff.

### 1.5 Asynchronous Messaging Triage
*   **As a** patient,
*   **I want** to direct my messages to specific teams (Support, Medical Assistant, or Provider),
*   **So that** my non-clinical questions aren't blocking my doctor's time and vice versa.
*   **Acceptance Criteria:**
    *   Messaging interface categorizes recipients: Customer Support (Admin), Medical Assistant (Labs/Refills), My Provider (Clinical Decisions).
    *   Each category displays specific availability and SLA (e.g., "1-2 days during business hours").
    *   Urgent issue warnings redirect to Emergency Room/911.

### 1.6 Medical & Lifestyle Self-Management
*   **As a** patient,
*   **I want** to manage my medications, lab kits, and health history independently,
*   **So that** I can track my treatment progress in real-time.
*   **Acceptance Criteria:**
    *   **Rx Module:** Displays medication count, refills remaining, and linked pharmacy.
    *   **Labs Module:** Displays status of mail-in kits (Ordered, Processing, Ready) with USPS tracking.
    *   **Health History:** Sections for Allergies, Medications, Conditions, and Surgeries with explicit "Confirmation" checkmarks for empty states.
    *   **Sexual Health:** Discrete behavioral surveys (behaviors, partners, risk factors) with dropdown inputs.

### 1.7 Post-Visit Dashboard & Care Plan
*   **As a** patient,
*   **I want** to view an easy-to-understand post-visit summary,
*   **So that** I know exactly how to follow my treatment plan comfortably.
*   **Acceptance Criteria:**
    *   System provides an automated clinical summary translated to an 8th-grade reading level.
    *   System issues smart push reminders for medications or upcoming appointments.

---

## Epic 2: Synchronous Provider Module (Provider Portal)
**Objective:** Leverage ambient AI and data triaging to help providers minimize charting time, improve patient eye contact, and assure proactive safety netting.

### 2.1 AI Triage Dashboard
*   **As a** provider,
*   **I want** to view an AI-ranked queue of patients based on clinical risk,
*   **So that** I can prioritize my workload and immediately identify critical care gaps.
*   **Acceptance Criteria:**
    *   Aggregates patient intake JSON and uploaded OCR docs.
    *   Lists are filtered/sorted accurately into High, Medium, Low risk.
    *   Automatically flags missing or overdue care items (e.g., screenings) via UI highlights.

### 2.2 In-Visit Ambient AI (Live Speech-to-Text)
*   **As a** provider,
*   **I want** the system to record and transcribe my consultation securely in real-time,
*   **So that** I do not have to break eye contact or manually type notes during the exam.
*   **Acceptance Criteria:**
    *   Live speech-to-text correctly diarizes the speaker (patient vs provider) and filters background noise.
    *   Processing latency remains < 500ms to preserve audio context.
    *   System displays a "Low Audio Quality" alert gracefully upon detection.

### 2.3 SOAP Note Auto-Generation
*   **As a** provider,
*   **I want** the platform to synthesize the exam transcript and intake into a structured SOAP note,
*   **So that** my post-visit documentation effort is almost eliminated.
*   **Acceptance Criteria:**
    *   Generates discrete fields: Subjective, Objective, Assessment, Plan.
    *   The generated UI view allows text modifications before final sign-off.

### 2.4 Explainable AI (XAI) Verification
*   **As a** provider,
*   **I want** visual XAI markers linking AI-suggested assessments directly to audio citations,
*   **So that** I can quickly verify the source and trust the AI-generated medical note.
*   **Acceptance Criteria:**
    *   System places interactive anchors/tooltips next to AI assessments referencing the exact transcript segment or intake response.
    *   AI hallucinations/low-confidence predictions display low-confidence XAI warning markings.

### 2.5 Clinical Decision Support System (CDSS) Alerting
*   **As a** provider,
*   **I want** to be alerted to potential drug-drug interactions and allergies proactively,
*   **So that** patient safety is maximized before I finalize the treatment plan.
*   **Acceptance Criteria:**
    *   System cross-references proposed prescriptions/referrals sequentially with patient history.
    *   Displays passive (yellow) UI alerts or hard-stop (red) error modals depending on interaction severity.
    *   Hard-top errors require a written override justification to proceed.

---

## Epic 3: Governance, Data Persistence & Integration
**Objective:** Assure interoperable data transfer, immutable audit logging, and data accumulation for downstream AI machine learning cycles.

### 3.1 Persist All Data Protocol for Model Fine-Tuning
*   **As a** data engineer,
*   **I want** the system to atomically save four distinct interaction data blobs upon provider sign-off,
*   **So that** we can calculate AI correction rates and retrain models effectively to reduce future hallucinations.
*   **Acceptance Criteria:**
    *   Transaction fires immediately on provider "Sign-Off".
    *   System logs 4 distinct objects: 1) Raw input (Self-report/transcript) 2) AI Intermediate generation 3) Final Doctor output 4) Delta calculation (decision log).
    *   Logs are fully encrypted and immutable.

### 3.2 EHR Interoperability (HL7/FHIR)
*   **As a** health system integrator,
*   **I want** the platform to export and ingest data utilizing industry-standard HL7 and FHIR formats,
*   **So that** our hybrid AI processes communicate flawlessly with the overarching central hospital EHR system.
*   **Acceptance Criteria:**
    *   Final Doctor Record generates a compliant FHIR payload.
    *   Allows bidirectional API communication mapping to standard EHR fields.
