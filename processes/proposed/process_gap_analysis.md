# Gap Analysis: Proposed Asynchronous AI Process vs. Existing Patient Journey

This document outlines the gaps and differences between the proposed `AI Assisted Diagnosis Process` (from the flowchart attachment) and the existing process documented in `ai_assisted_patient_journey.md`.

## 1. Core Workflow Paradigm: Synchronous vs. Asynchronous
*   **Existing Process**: Focuses on a **Synchronous / Live Consultation**. It assumes the patient and doctor meet (Phase 2: "Gặp Bác sĩ"), with the AI acting as an invisible ambient scribe ("Speech-to-text lâm sàng").
*   **Proposed Process**: Represents an **Asynchronous / Remote Triage Workflow**. The system collects data, the AI analyzes it to generate a report, and the doctor reviews it *without necessarily interacting directly with the patient*. 

## 2. The Doctor-Patient Information Loop
*   **Existing Process**: Validation happens upfront (AI flags missing EHR data or overdue screenings), but any missing symptom detail is assumed to be conversational during the live visit.
*   **Proposed Process**: Introduces a vital **Asynchronous Loop**: 
    1. Doctor receives AI report.
    2. If insufficient, Doctor selects "Request Additional Information from Patient".
    3. Patient receives the request, provides info, and the AI *re-analyzes* the symptoms before the Doctor finalizes the diagnosis. 
    *Gap Solution*: This loop needs to be integrated into the existing pre-visit/triage phase.

## 3. Scope of Data Ingestion & AI Modalities
*   **Existing Process**: Extremely detailed regarding input modalities. Explicitly covers OCR for ID/insurance cards and paper prescriptions, NLP multi-modal analysis, and comprehensive population health questions (Social Determinants, Mental Health, Lifestyle).
*   **Proposed Process**: Highly simplified patient intake ("Enter Symptoms and Basic Information"). It lacks the advanced input modalities (OCR, Voice) highlighted in the existing process.

## 4. Post-Diagnosis Flow & Follow-Up
*   **Existing Process**: Post-diagnosis is heavy on clinical workflows: Risk stratification, smart referrals, and continuous follow-ups ("Closed loop" monitoring).
*   **Proposed Process**: The clinical side ends simply at "Create Treatment Plan". It does not cover referrals or chronic disease stratification.

## 5. System Logging and Model Governance
*   **Existing Process**: Mentions "Audit trail" and "Model Improvement" at a high level in Phase 4.
*   **Proposed Process**: Explicitly defines the **data persistence requirements** in a dedicated "SYSTEM" swimlane. It mandates saving four specific data points for compliance and model retraining:
    *   *Raw patient input*
    *   *AI intermediate output*
    *   *Final doctor diagnosis*
    *   *Decision logs*
    *Gap Solution*: This specific logging structure is an excellent addition and should be merged into the existing architecture's data layer.

---

### Conclusion & Recommendation
The attached flowchart describes a highly efficient **Asynchronous Telehealth/Triage** model, whereas the existing `ai_assisted_patient_journey.md` describes an **In-Clinic Ambient AI** model. 

**Recommendation to merge:** We should update `ai_assisted_patient_journey.md` to support a **hybrid model**:
1. Add the *Asynchronous Feedback Loop* to Phase 1 (Sàng Lọc / Triage), allowing doctors to request more info and AI to regenerate reports before confirming an in-person appointment.
2. Incorporate the explicit "SYSTEM" data persistence requirements (Raw Input + AI Output + Doctor Decision) into Phase 3/4 for robust audit trails and ML training.
