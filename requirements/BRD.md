# Business Requirements Document (BRD)
**Project Name:** Hybrid AI-Assisted Patient Journey Web App
**Date:** 2026-04-07

---

## 1. Executive Summary
The Hybrid AI-Assisted Patient Journey Web App is an innovative healthcare platform aimed at revolutionizing the clinical encounter. By bridging asynchronous patient intake with synchronous, AI-assisted in-visit support, the project solves the pressing issue of administrative bloat. The system allows doctors to dedicate 100% of their attention to patient care by automating data entry, synthesizing patient histories, and utilizing ambient listening to draft medical notes automatically.

## 2. Project Objectives & Problem Statement
* **Problem Statement:** Physicians currently spend an excessive amount of time documenting cases, looking at screens, and managing EHR data rather than interacting directly with patients. Meanwhile, patients often face disjointed intake processes and generic, hard-to-understand post-visit instructions.
* **Business Objectives:**
    * **Reduce Administrative Burden:** Enable a "no-typing" consultation experience for doctors using ambient AI transcription and automated SOAP note generation.
    * **Improve Patient Triage:** Digitize patient intake through dynamic symptom checkers and AI OCR to collect comprehensive data *before* the consultation begins.
    * **Ensure Data Traceability:** Implement a strict "Persist All Data" framework to establish a continuous feedback loop and maintain compliance.

## 3. Stakeholder Summary
* **Primary Stakeholders:**
    * **Patients & Caregivers:** Main users of the intake flow, document uploads, and layperson-friendly post-visit care plans.
    * **Physicians/Doctors:** Users of the provider triage dashboard, ambient AI assistant, and Clinical Decision Support System (CDSS).
* **Secondary Stakeholders:**
    * **Clinical Support Staff (Nurses/Admins):** Operators monitoring the triage queues and managing scheduling.
    * **AI Engineering & Data Science Team:** Consumers of the persisted data logs tracking the AI output vs. Doctor final diagnosis logic.
* **Executive & Regulatory:**
    * C-Suite Management (ROI tracking), Legal and Compliance Officers (Data Auditing, HIPAA/GDPR adherence), and Enterprise Architects (System scalabililty).

## 4. Functional Requirements Scope
The functional scope is divided into three major capability domains:

### 4.1. Patient-Facing App (Asynchronous Loop)
* **Intelligent Intake:** Patients fill out a dynamic symptom checker that adapts based on their inputs.
* **Smart Uploads:** Patients can upload medical records with the system utilizing AI OCR to automatically extract and map clinical data.
* **Asynchronous Feedback:** Providers can "ping" the patient via the app to clarify symptoms or request further documents before finalizing an appointment.
* **Post-Visit:** Delivery of simplified treatment plans, smart medication reminders, and chatbot-based follow-ups.

### 4.2. Provider-Facing Portal (Synchronous Loop)
* **Triage Dashboard:** An AI-ranked queue of patients including synthesized pre-visit reports and flagged EHR "care gaps".
* **In-Visit Ambient AI:** Real-time speech-to-text recording during the consultation. The AI synthesizes the earlier triage data with the live conversation to instantly draft a structured SOAP note.
* **Clinical Decision Support System (CDSS):** Alerts for drug interactions, condition correlations, and smart referral routing to assist the physician prior to final sign-off.
* **Explainable AI (XAI):** Visual markers highlighting exactly why the AI suggested specific diagnoses within the SOAP note body.

### 4.3. Backend Data Persistence & Governance
* **Persist All Data Protocol:** The system forcibly logs a 4-step sequence entirely: 
    1. Raw Patient Input 
    2. Intermediate AI Output 
    3. Final Doctor Diagnosis 
    4. Decision Logs (deltas between AI and final doctor notes).
* **AI Governance Loop:** System logs will compute "Correction Rates" for AI models continuously providing aggregated bundles for LLM fine-tuning.

## 5. Non-Functional Requirements Scope
To support the critical clinical functionality, the system must adhere to strict operational standards:
* **Performance:** Real-time audio processing latency must remain under 500ms; logic transitions in intake forms must be under 1 second to feel instant.
* **Usability & UX:** The provider application must follow an "Invisible UI" approach allowing providers to maximize patient eye contact. The patient application must be WCAG 2.1 AA compliant and utilize an 8th-grade reading level.
* **Scalability:** The architecture must withstand 300% utilization bursts (flu season peaks) and maintain a 99.9% uptime SLA.
* **Security & Compliance:** AES-256 for symmetric encryption at rest and TLS 1.3 in transit. Full alignment with standard healthcare regulations (HIPAA, GDPR equivalent). Enforced Role-Based Access Controls (RBAC).
* **Interoperability:** Universal systems compatibility via HL7 v2 / FHIR APIs, ensuring the standalone product can plug smoothly into any enterprise hospital ecosystem.

## 6. Business Process Overview (The Hybrid Flow)

The following flowchart illustrates the end-to-end proposed business process integrating asynchronous data capture with synchronous clinical support.

```mermaid
flowchart TD
    subgraph Giai_Doan_1 [1. Đăng Ký, Sàng Lọc & Triage (Asynchronous)]
        1[1. Khai báo thông tin & Triệu chứng] --> 2[2. OCR Tài liệu y tế]
        2 --> 3[3. AI Phân tích & Validation]
        3 --> 4[4. Sinh báo cáo Triage AI]
        4 --> 5{5. Bác sĩ đánh giá sơ bộ}
        5 -- Thiếu thông tin --> 6[6. Yêu cầu bệnh nhân bổ sung]
        6 --> 1
        5 -- Đủ thông tin --> 7[7. Phân luồng & Lên lịch]
    end

    subgraph Giai_Doan_2 [2. Khám & Phân Tích (Synchronous / In-Visit)]
        7 --> 8[8. Gặp Bác sĩ trực tiếp / Telehealth]
        8 --> 9[9. Speech-to-text lâm sàng]
        9 --> 10[10. NLP & Phân tích Đa phương thức]
        10 --> 11[11. Sinh Báo cáo SOAP]
        11 --> 12[12. Bác sĩ xác nhận/chỉnh sửa]
        12 --> 13[13. Chốt chẩn đoán]
    end

    subgraph Giai_Doan_3 [3. Điều Trị & Lưu Trữ Hệ Thống (Data Persistence)]
        13 --> 14[14. Phân tầng nguy cơ & Lập kế hoạch]
        14 --> 15[15. Cập nhật Y bạ vào EHR]
        15 --> 16[16. Lưu dữ liệu Audit & Model Training]
        16 -. Bao gồm .-> 16a[Raw Patient Input]
        16 -. Bao gồm .-> 16b[AI Intermediate Output]
        16 -. Bao gồm .-> 16c[Final Doctor Diagnosis]
        16 -. Bao gồm .-> 16d[Decision Logs]
        15 --> 17[17. Trả kết quả cho bệnh nhân]
    end

    subgraph Giai_Doan_4 [4. Theo Dõi & Quản Trị Mô Hình (Governance)]
        17 --> 18[18. Theo dõi sau khám]
        16 --> 19[19. Model Monitoring & Evaluation]
        19 --> 20[20. Future Model Retraining]
        20 --> 21[21. Clinical Audit & Compliance]
    end
```

### 6.1 Giai Đoạn 1: Tiếp Nhận, Sàng Lọc & Triage Bất Chấp Thời Gian
Focuses on digitizing data collection and forming a feedback loop before the visit.
* **Initial Input:** Patients enter demographics, history, and symptoms via an adaptive form.
* **OCR & AI Analysis:** Documents are parsed, care gaps are identified, and an AI Triage Report is generated.
* **Asynchronous Loop:** Doctors can request missing data without needing a live session.

### 6.2 Giai Đoạn 2: Xử Lý Trong Buổi Khám
Focuses on bringing AI into the consultation room as an invisible secretary.
* **Visit Details:** Doctor interacts directly with the patient.
* **Ambient Listening:** High-accuracy clinical speech-to-text records the visit.
* **SOAP Generation:** The system merges Triage + Audio to auto-draft a standard SOAP note featuring Explainable AI logic.

### 6.3 Giai Đoạn 3: Ra Quyết Định Chuyên Môn & Lưu Trữ Phục Vụ Máy Học
Focuses on clinical sign-off and the core "Persist All Data" strategy.
* **CDSS & Treatment:** The CDSS assists in finalizing treatment and flagging risks.
* **Data Log Loop:** The transaction is written to the EHR and securely persisted (Input -> Output -> Diagnosis) for legal compliance and model improvement.

### 6.4 Giai Đoạn 4: Quản Trị Hệ Thống & Cải Tiến Mô Hình
Focuses on maintaining a continuous learning cycle.
* **Tracking & Monitoring:** Aftercare interactions via chatbot and continuous checking of AI Output discrepancies.
* **Retraining:** Evaluating "Correction Rates" to perform targeted model retraining and clinical audits.
