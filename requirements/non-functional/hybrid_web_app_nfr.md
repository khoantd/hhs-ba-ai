# Non-Functional Requirements (NFR)

## NFR1: Performance and Responsiveness
* **NFR1.1:** Real-time speech-to-text processing during In-Visit support must not exceed a latency of 500ms to ensure the provider sees transcriptions seamlessly.
* **NFR1.2:** Page load times for the Provider Triage Dashboard should be under 2 seconds, even when processing large patient queues.
* **NFR1.3:** The dynamic intake form must respond to contextual logic transitions within 1 second for a smooth patient experience.

## NFR2: Usability & User Experience (UX)
* **NFR2.1:** The Provider portal shall adopt an "invisible UI" approach during synchronous phases, ensuring doctors can maintain 100% eye contact with the patient during the visit without needing to click or type.
* **NFR2.2:** The Patient-facing portal must be WCAG 2.1 AA compliant, providing accessibility options (high-contrast, larger text) to accommodate elderly or disabled patients.
* **NFR2.3:** AI explanations and treatment plans generated for the patient must utilize an 8th-grade reading level to ensure strong health literacy outcomes.

## NFR3: Scalability & Reliability
* **NFR3.1:** The system architecture must be designed to handle dynamic scaling, supporting at least a 300% spike in concurrency during peak triage hours (e.g., flu season, morning rushes).
* **NFR3.2:** The application shall maintain 99.9% uptime, with automated failover for critical components like the AI processing engine.
* **NFR3.3:** File upload microservices must support concurrent large payload ingestion (e.g., high-resolution medical imaging or PDFs up to 50MB).

## NFR4: Security & Compliance
* **NFR4.1:** The system must comply with localized/international healthcare data security frameworks (e.g., HIPAA, GDPR, or equivalent Ministry of Health mandates).
* **NFR4.2:** All patient Personally Identifiable Information (PII) and Protected Health Information (PHI) must be encrypted at rest (AES-256) and in transit (TLS 1.3).
* **NFR4.3:** Granular Role-Based Access Control (RBAC) must be rigidly enforced, ensuring patients, medical staff, doctors, and system admins only access authorized resources.

## NFR5: Interoperability & Integration
* **NFR5.1:** The system shall be universally interoperable with existing enterprise Electronic Health Records (EHR) through standardized healthcare APIs (e.g., HL7 v2 / FHIR).
* **NFR5.2:** The backend must be designed using an API-first approach (REST/GraphQL) to ensure seamless integration with future third-party telemedicine or lab software.
