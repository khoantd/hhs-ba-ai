# Qcare UI Design Analysis

This document provides a breakdown and analysis of the **Giao dien Qcare.pdf** visually reviewed from the provided design documentation. The analyzed designs exhibit a mobile-first philosophy focused heavily on patient accessibility and ease of use, heavily themed around healthcare, LGBTQ+ inclusion, and HIPAA compliance.

## Overall Aesthetics
*   **Platform:** Mobile-first layout (Android Chrome browser wrapper visible).
*   **Color Palette:**
    *   **Primary Action Color:** Magenta / Deep Pink (used for primary CTAs like 'Next' and accents).
    *   **Backgrounds:** Clean white or subtle light gradients.
    *   **Text colors:** Deep black/dark grey for high contrast and readability.
    *   **Icons:** Soft pastel varied colors (Blue, Purple, Light Blue, Pink, Yellow) distinguishing different functional modules on the dashboard.
*   **Styling:** Circular icons, rounded corners on buttons and input fields (Input forms use light blue solid borders when unfocused/focused), clean and large typography (sans-serif) for high readability.

## Screen Analysis (Flow & Components)

### 1. Authentication Navigation (Pages 1-3)
*   **Email Login (Screen 1):** 
    *   **Title/Context:** "Q Care Plus makes accessing PrEP easy. Log in and get started today!"
    *   **Inputs:** Single `Email Address` input.
    *   **Actions:** Magenta `Next` button.
    *   **Trust Indicators:** Emphasizes Support contact, "HIPAA Compliant" badge, and "Equality 100 - Leader in LGBTQ+ Workplace Inclusion" badge.
*   **OTP Verification (Screen 2):**
    *   **Flow:** Sends a 6-digit verification code to the registered phone number.
    *   **Inputs:** 6 individual digit input boxes.
    *   **Actions:** Progress bar timer indicating when a new code can be requested. "Back to Login" text CTA.
*   **Identity Confirmation (Screen 3):**
    *   **Flow:** "Welcome back [Name]".
    *   **Inputs:** Date of Birth field with calendar picker icon.
    *   **Actions:** Black `Continue` button.

### 2. Main Application Navigation (Pages 4-5)
*   **Hamburger / Profile Menu (Screen 4):**
    *   Full-screen menu grouped functionally with icons over a white background.
    *   **Profile/Details:** Address (Home/Shipping), Insurance, Health Assistance (Funding eligibility), Health History (Medical records), Vitals, Sexual Health, About Me.
    *   **Settings:** Language, Notifications, Contact Preference.
*   **Dashboard / Home Screen (Screen 5):**
    *   **Greeting:** "Good morning, Timmy!" with a user avatar placeholder (initials 'TL').
    *   **Global Navigation:** Top right hamburger menu, language toggle (Globe icon with pink background).
    *   **Core Modules (Grid Layout):**
        *   **Account:** Dark Blue ID badge icon.
        *   **Appointments:** Purple Calendar icon.
        *   **Assessments:** Grey Form/Checklist icon.
        *   **Labs:** Light Blue Erlenmeyer flask icon.
        *   **Rx:** Magenta Pill icon.
        *   **Messages:** Yellow chat bubble icon.
    *   **Task List / Status:** Central visual indicator showing current task status (e.g., "All caught up! You don't have any tasks at the moment" with a stylized black heart).
    
### 3. Patient Medical & Demographic Records (Pages 6-15)
*   **Account & Profile (Screens 6-7):**
    *   Detailed list menu showing access points for Profile, Photo of Government Issued ID, Address, Insurance, etc.
*   **Insurance Details (Screen 8):**
    *   Shows active insurance (e.g., Priority Health) with ID Number. Options to Update, Remove, or `+ Add new insurance`.
*   **Health Assistance / Funding (Screen 9):**
    *   Collects sensitive info: Last 4 of SSN, Household Income, Number of household members, Medicaid status, Veteran status, Gilead AA#.
*   **Health History (Screens 10-13):**
    *   Sections for Allergies, Medications, Conditions, Surgeries, and Immunizations.
    *   Uses a negative confirmation pattern: e.g., "No Allergies reported", requiring the user to explicitly tick a "Confirm" checkbox to validate the absence of data, or use the "Add new..." button to populate it.
*   **Vitals (Screen 14):**
    *   Read-only summary cards and "Add" actions for Weight, Height, Blood Pressure, and Heart Rate. Displays the latest recorded value and date.
*   **Sexual Health (Screen 15):**
    *   Dropdown surveys addressing Behaviors (Prior PrEP Rx, Current partners, Frequent sex positions) and Risk Factors (Exposed to HIV in 72 hours, Unprotected sex in 6 months, Partners with HIV in last 6 months).
    *   Symptom checking for Chlamydia, Gonorrhea, Syphilis.
*   **About Me & Preferences (Screens 16-19):**
    *   **About Me:** Gender, Born As, Sexuality, Relationship Status, Race, Ethnicity.
    *   **Settings:** Localization (Language picker), Notifications (Text/Email prefs), Contact Preference (Email vs Phone).

### 4. Patient Portal Modules (Pages 20-25)
*   **Appointments (Screens 20-21):**
    *   Scrollable list of historical and upcoming appointments (e.g., "PrEP Quarterly", "STI Follow Up", "PrEP Initial"). 
    *   Displays Provider details (e.g., "April Jewell, APRN, AAHIVS"), date, time, and appointment status (e.g., "Complete").
    *   Mentions ability to "join video calls".
*   **Assessments (Screen 22):**
    *   History of completed health check-ins (e.g., "Quarterly Renewal Health Assessment", "STI Health Assessment").
    *   Presents a date and a "View" button to review past answers.
*   **Labs (Screens 23-25):**
    *   **Upload Feature:** Allows users to manually "Click to upload or drag and drop" external lab results.
    *   **Kit Tracking:** Displays list of lab orders by vendor (e.g., Quest, Ash). 
    *   **Statuses:** Shows clear badges for statuses like "Ready" (with a "View" button for results) or "Lab Processing" (with a "Track" button and USPS tracking number).
*   **Prescriptions / Rx (Screens 26-27):**
    *   List of medications (e.g., Descovy, Doxycycline hyclate) linked to a specific pharmacy (e.g., "Crown Specialty Pharmacy").
    *   Displays Quantity, Refills available, and Remaining count. 
    *   Action to "View Details" to likely trace delivery or request a new refill.
*   **Messages & Communications (Screens 28-31):**
    *   **Directory Layout (Screen 28):** Triage options immediately prominent: "Customer Support" (admin), "Medical Assistant" (clinical bridging/labs), "My Provider" (clinical decision).
    *   **Conversation List:** Below the triage shortcuts, shows a timeline of recent threaded conversations.
    *   **Messaging Modals (Screens 29-31):** Contextual modals based on the recipient (e.g., messaging Customer Support warns of 1-2 days SLA; messaging Provider specifies M-F 8am-6pm availability and emergency room directives).
*   **Global Navigation Recap (Screens 32-33):**
    *   Shows the open state of the Hamburger menu, reiterating standard global navigation (Account, Messages, Labs, Prescriptions, Appointments, Documents, Assessments, F.A.Q., Contact Support).

## Project Alignment
These designs directly map to the **Hybrid AI-Assisted Patient Journey Web App** functionality currently being planned. The modules on the dashboard (`Appointments`, `Assessments`, `Health History`, `Vitals`) validate the layers of clinical workflows discussed in the functional requirements (e.g., Layer 1: Self-report and Layer 2: Validation can naturally map into the *Assessments* and *Health History* tiles). The patient triage and interactions will likely integrate closely with the *Messages* and *Assessments* interfaces visible on the dashboard.
