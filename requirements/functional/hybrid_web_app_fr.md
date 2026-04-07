# Functional Requirements (FR)

## FR1: Patient-Facing Application (Asynchronous & Post-Consultation)
**FR1.1: Registration and Profile Management**
* **FR1.1.1:** The system shall allow patients to register and manage their clinical profiles securely via standard authentication protocols.
* **FR1.1.2:** The system shall present an automated, conversational onboarding flow for initial health profile setup.

**FR1.2: Intelligent Intake and Triage**
* **FR1.2.1:** The system shall capture structured Demographics and Social Determinants of Health (e.g., housing, financial stress).
* **FR1.2.2:** The system shall capture Medical History, Medications, Preventative Care, and Behavioral Health via standard screening tools (PHQ-9, GAD-7, AUDIT-C).
* **FR1.2.3:** The system shall present a dynamic, context-aware symptom checker that adapts follow-up questions based on the patient's initial input.
* **FR1.2.4:** The system shall allow patients to upload medical documents (ID/CCCD, Insurance/BHYT, test results).
* **FR1.2.5:** The system shall automatically pre-process uploaded documents using AI OCR to map clinical keywords in Vietnamese.

**FR1.3: Asynchronous Feedback Loop**
* **FR1.3.1:** The system shall deliver push notifications and in-app alerts to patients when a provider requests additional triage information.
* **FR1.3.2:** The system shall provide an asynchronous UI for patients to answer follow-up questions or attach additional medical documents without requiring a live consultation.

**FR1.4: Post-Consultation & Follow-Up**
* **FR1.4.1:** The system shall display personalized treatment plans, prescriptions, and lifestyle interventions in a patient-friendly language.
* **FR1.4.2:** The system shall provide an integrated AI chatbot to send medication reminders, collect Patient-Reported Outcomes (PROs), and field post-visit questions.

## FR2: Provider-Facing Portal (Synchronous & Clinical View)
**FR2.1: Asynchronous Triage Dashboard**
* **FR2.1.1:** The system shall display a queue of incoming patients, ranked by an AI-generated risk score.
* **FR2.1.2:** The system shall provide an AI-generated summary report for each patient before the visit.
* **FR2.1.3:** The system shall automatically cross-reference EHR data to flag "care gaps" (e.g., missing lab data, overdue screenings) natively in the triage view.
* **FR2.1.4:** The system shall allow the provider to push an Information Request to the patient via the asynchronous feedback loop (pausing the triage step).
* **FR2.1.5:** The system shall allow providers to schedule patients into appropriate care tracks (Telehealth or In-Person).

**FR2.2: In-Visit Support (Ambient AI)**
* **FR2.2.1:** The system shall support live audio recording during consultations using specialized ambient listening tailored for Vietnamese medical terminology.
* **FR2.2.2:** The system shall automatically synthesize pre-visit triage data and live audio transcription into a structured SOAP note.
* **FR2.2.3:** The system shall provide a text editor for providers to review, amend, and finalize AI-generated SOAP notes.
* **FR2.2.4:** The system shall provide Explainable AI (XAI) markers indicating the rationale behind any AI-suggested diagnosis in the SOAP note.

**FR2.3: Clinical Decision Support System (CDSS) & Prescriptions**
* **FR2.3.1:** The system shall provide clinical alerts for adverse drug interactions and flag chronic disease risk stratifications.
* **FR2.3.2:** The system shall provide smart referral recommendations based on patient findings.
* **FR2.3.3:** The system shall support final prescription generation and treatment plan sign-offs.

## FR3: System and Backend Capabilities
**FR3.1: Data Persistence and Audit (Persist All Data Protocol)**
* **FR3.1.1:** The system shall log the *Raw Patient Input* (forms, voice logs, documents) into a data lake for every encounter.
* **FR3.1.2:** The system shall store the *AI Intermediate Output* (JSON reports, OCR extractions, initial SOAP drafts).
* **FR3.1.3:** The system shall persist the *Final Doctor Diagnosis* (the formalized EHR entry).
* **FR3.1.4:** The system shall write detailed *Decision Logs* specifically tracking the deltas between the AI Output and the Final Doctor Diagnosis for auditing.

**FR3.2: AI Governance and Retraining Loop**
* **FR3.2.1:** The system shall automatically calculate the "correction rate" metric (discrepancy between AI output and finalized notes).
* **FR3.2.2:** The system shall export anonymized, finalized case bundles (Input -> AI Prediction -> Final Record) to facilitate future LLM retraining.
