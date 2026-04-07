# Project Milestones and Timelines

This document outlines the delivery timeline for the Hybrid AI-Assisted Patient Journey Web App. The timeline is based on Agile methodologies, leveraging 2-week Sprint cycles to iteratively build, test, and release value.

## High-Level Delivery Phases

| Phase | Description | Sprints | Estimated Duration |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Foundation & Patient Intake | Sprints 0-2 | 6 Weeks |
| **Phase 2** | Core Provider Portal & AI Triage | Sprints 3-4 | 4 Weeks |
| **Phase 3** | Ambient AI & Automated Charting | Sprints 5-6 | 4 Weeks |
| **Phase 4** | Safety, Explainability & Post-Visit | Sprints 7-8 | 4 Weeks |
| **Phase 5** | Enterprise Integration & Go-Live | Sprints 9-10 | 4 Weeks |

**Total Estimated Timeline**: ~22 weeks (5.5 months)

---

## Detailed Milestone Breakdown

### Milestone 1: System Foundation & Architecture (Sprint 0)
**Focus:** Technical setup, environment configuration, database schema, and DevSecOps pipeline.
*   **Key Deliverables:**
    *   Development, Staging, and Production environments provisioned.
    *   Database schemas designed and implemented.
    *   CI/CD pipelines set up.
    *   Authentication and Role-Based Access Control (RBAC) foundation built.

### Milestone 2: Asynchronous Patient Module - Core (Sprints 1-2)
**Focus:** Building the foundational patient-facing features for intake and pre-visit communication.
*   **Relevant Stories:** 
    *   [1.1] Adaptive Intelligent Intake
    *   [1.3] Asynchronous Messaging & Feedback
*   **Key Deliverables:**
    *   Patient dynamic symptom-checking UI.
    *   JSON payload generation engine.
    *   Secure pre-visit notifications module.

### Milestone 3: Provider Triage & Smart Upload *[Alpha Release]* (Sprints 3-4)
**Focus:** Introducing the provider dashboard and enabling patients to upload documents with initial AI processing.
*   **Relevant Stories:**
    *   [2.1] AI Triage Dashboard
    *   [1.2] Smart Document Upload & OCR
*   **Key Deliverables:**
    *   Risk-stratified priority queue for providers.
    *   Working OCR pipeline mapping extracted entities to standard codes (ICD-10, RxNorm).
    *   Alpha release to a closed group of internal stakeholders for technical validation.

### Milestone 4: In-Visit Ambient AI & Note Generation (Sprints 5-6)
**Focus:** The synchronous core of the provider experience handling live consultations.
*   **Relevant Stories:**
    *   [2.2] In-Visit Ambient AI (Live Speech-to-Text)
    *   [2.3] SOAP Note Auto-Generation
*   **Key Deliverables:**
    *   Real-time, low latency (<500ms) continuous speech diarization.
    *   AI ingestion of transcripts into structured SOAP notes.
    *   UI components for provider text modification and final sign-off.

### Milestone 5: Trust, Safety & Care Plans *[Beta Release]* (Sprints 7-8)
**Focus:** Adding critical safety systems, explanations for AI behavior, and patient post-visit engagement.
*   **Relevant Stories:**
    *   [2.4] Explainable AI (XAI) Verification
    *   [2.5] Clinical Decision Support System (CDSS) Alerting
    *   [1.4] Post-Visit Dashboard & Care Plan
    *   [3.1] Persist All Data Protocol for Model Fine-Tuning
*   **Key Deliverables:**
    *   Interactive UI anchors linking AI notes to audio citations.
    *   Drug-drug interaction checking and alerting mechanisms.
    *   Patient-friendly post-visit summary dashboards.
    *   Implementation of the 4-blob data persistence layer (Raw, Intermediate, Final, Delta) for future ML fine-tuning.
    *   End-to-End Beta deployed for pilot clinical users.

### Milestone 6: Enterprise Integration & Go-Live (Sprints 9-10)
**Focus:** Ensuring the app integrates smoothly with existing hospital networks and preparing for public launch.
*   **Relevant Stories:**
    *   [3.2] EHR Interoperability (HL7/FHIR)
*   **Key Deliverables:**
    *   Bidirectional API mapping using HL7 and FHIR to the central EHR.
    *   Compliance audits & penetration testing completion (HIPAA/GDPR compliance).
    *   User Acceptance Testing (UAT) with a wider group of providers and patients.
    *   **Production V1.0 Release.**

---

## Proposed Resource Allocation (Agile Scrum Squad)

| Role | Headcount | Allocation Focus | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Product Manager / Product Owner** | 1 | 100% | Backlog grooming, stakeholder alignment, user story sign-off. |
| **Scrum Master / Delivery Lead** | 1 | 50% | Unblocking the team, managing sprint cadences, prioritizing ceremonies. |
| **Frontend Engineers** | 2 | 100% | Patient UI, Provider UI dashboard, XAI interactions, responsive design. |
| **Backend & Data Engineers** | 2 | 100% | System APIs, database architecture, 4-blob tracking layer implementation. |
| **Applied AI/ML Engineer** | 1 | 100% | Speech-to-text NLP pipeline, prompt handling for SOAP, XAI mappings. |
| **HL7/FHIR Integration Specialist** | 1 | 50% (100% Phase 5) | External EHR interoperability (Epic/Cerner/etc.) and standards mapping. |
| **QA / Automation Engineer** | 1 | 100% | E2E testing, boundary edge-cases, validation of CDSS alerts. |
| **UX/UI Designer** | 1 | 50% | Wireframing, accessibility optimizations, clinical usability testing. |

---

## Assumptions and Risks
*   **Assumption:** Availability of specialized LLM APIs/models capable of accurate medical domain transcription and extraction at the start of Phase 2.
*   **Risk:** Healthcare NLP models might require unexpected fine-tuning for specialized institutional vocabulary, potentially extending Sprints 3 and 4.
*   **Risk:** EHR integration timelines are heavily dependent on third-party vendor documentation and responsiveness (e.g., Epic, Cerner). This makes Phase 5 (Sprints 9-10) highly susceptible to external delays. Mitigation involves beginning API architecture discussions in Sprint 0.
