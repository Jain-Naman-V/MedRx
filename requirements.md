# Requirements Document: UMI Rx Prescription Safety Engine

## Introduction

UMI Rx is a Clinical Decision Support System (CDSS) designed for Indian healthcare providers to perform real-time drug-drug interaction (DDI) analysis at the ingredient level. The system analyzes prescriptions against a database of 43 million+ branded Indian medicines, providing comprehensive safety checks before prescriptions are finalized. The system supports multi-tenant healthcare provider organizations with role-based access control and patient management.

## Glossary

- **CDSS**: Clinical Decision Support System - software that assists healthcare providers in making clinical decisions
- **DDI**: Drug-Drug Interaction - when two or more drugs interact in a way that affects their efficacy or safety
- **Ingredient**: The active pharmaceutical ingredient (API) in a medicine
- **HCP**: Healthcare Provider - an organization (clinic, hospital) with multiple doctors
- **Safety_Engine**: The core component that performs drug interaction analysis and safety checks
- **Prescription_Item**: A single medicine entry within a prescription, including dosage and instructions
- **Interaction_Severity**: Classification of interaction risk (CONTRAINDICATED, High, Moderate, Low)
- **Critical_Interaction**: Absolute contraindications and high-risk drug combinations that must never be missed
- **Web_Agent**: Fallback system that searches external sources when interaction data is not in the database
- **Patient_UID**: Unique identifier for patients within the system
- **Rx_Number**: Unique prescription identifier
- **Multi_Tenant**: Architecture supporting multiple independent healthcare provider organizations

## Requirements

### Requirement 1: Medicine Search and Selection

**User Story:** As a doctor, I want to search for medicines from a database of 43M+ Indian branded medicines, so that I can quickly find and add the correct medicine to a prescription.

#### Acceptance Criteria

1. WHEN a doctor types a medicine name, THE Medicine_Search_System SHALL return matching results using fuzzy matching within 500ms
2. WHEN a doctor searches by ingredient name, THE Medicine_Search_System SHALL return all medicines containing that ingredient
3. WHEN search results are displayed, THE System SHALL show medicine name, manufacturer, price, pack size, and ingredients for each result
4. WHEN a doctor selects a medicine from search results, THE System SHALL add it to the current prescription with default dosage fields
5. THE Medicine_Search_System SHALL support keyboard navigation through search results
6. WHEN no exact match is found, THE Medicine_Search_System SHALL provide fuzzy-matched alternatives ranked by relevance

### Requirement 2: Critical Drug Interaction Detection

**User Story:** As a doctor, I want the system to immediately alert me about critical drug interactions, so that I never prescribe dangerous drug combinations.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL check for critical interactions with all other medicines in the prescription within 200ms
2. THE Safety_Engine SHALL maintain a hard-coded list of absolute contraindications including PDE5 inhibitors with nitrates, MAOIs with serotonergics, and other life-threatening combinations
3. WHEN a critical interaction is detected, THE System SHALL display a CONTRAINDICATED severity alert with mechanism and clinical significance
4. THE Critical_Interaction_Check SHALL execute before any database or web agent lookups
5. FOR ALL critical interaction pairs in the system, THE Safety_Engine SHALL detect them regardless of which branded medicine contains the ingredients

### Requirement 3: Database-Driven Interaction Analysis

**User Story:** As a doctor, I want the system to check prescriptions against a comprehensive interaction database, so that I can identify known drug interactions beyond critical ones.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL query the interaction database for all ingredient pairs
2. THE Interaction_Database SHALL store ingredient pairs with severity levels (High, Moderate, Low), descriptions, and mechanisms
3. WHEN multiple interactions are found, THE System SHALL display them ordered by severity (CONTRAINDICATED, High, Moderate, Low)
4. THE Database_Lookup SHALL execute after critical checks but before web agent fallback
5. WHEN an interaction is found in the database, THE System SHALL display the stored description and mechanism without invoking the web agent

### Requirement 4: Web Agent Fallback for Missing Interactions

**User Story:** As a doctor, I want the system to search external sources for interaction data when it's not in the database, so that I have comprehensive safety coverage even for rare drug combinations.

#### Acceptance Criteria

1. WHEN an ingredient pair is not found in the critical list or interaction database, THE Safety_Engine SHALL invoke the Web_Agent
2. THE Web_Agent SHALL search external medical sources for interaction information
3. WHEN the Web_Agent finds interaction data, THE System SHALL display it with appropriate severity classification
4. THE Web_Agent_Fallback SHALL only execute after critical checks and database lookups have completed
5. WHEN the Web_Agent search exceeds 5 seconds, THE System SHALL timeout and report no additional interactions found

### Requirement 5: Patient Allergy Checking

**User Story:** As a doctor, I want the system to check prescribed medicines against patient allergies, so that I avoid prescribing medicines the patient is allergic to.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL check all ingredients against the patient's recorded allergies
2. WHEN an ingredient matches a patient allergy, THE System SHALL display a CONTRAINDICATED alert indicating the allergy conflict
3. THE Allergy_Check SHALL include both exact ingredient matches and known cross-sensitivities
4. WHEN a patient has no recorded allergies, THE Allergy_Check SHALL complete without alerts
5. THE System SHALL display the specific ingredient causing the allergy alert

### Requirement 6: Duplicate Therapy Detection

**User Story:** As a doctor, I want the system to detect when I'm prescribing the same ingredient in multiple medicines, so that I avoid unintentional duplicate therapy and overdosing.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL check if any ingredient in the new medicine already exists in other prescribed medicines
2. WHEN duplicate ingredients are detected, THE System SHALL display a Moderate severity alert indicating duplicate therapy
3. THE Duplicate_Therapy_Alert SHALL list all medicines containing the duplicate ingredient
4. THE Duplicate_Therapy_Check SHALL account for combination medicines containing multiple ingredients
5. WHEN the same branded medicine is added twice, THE System SHALL treat it as duplicate therapy

### Requirement 7: Disease Contraindication Checking

**User Story:** As a doctor, I want the system to check prescribed medicines against patient conditions, so that I avoid prescribing medicines contraindicated for the patient's diseases.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL check all ingredients against the patient's recorded medical conditions
2. THE Contraindication_Database SHALL store ingredient-condition pairs with severity and clinical rationale
3. WHEN a contraindication is found, THE System SHALL display an alert with severity and explanation
4. THE Disease_Contraindication_Check SHALL execute for all patient conditions simultaneously
5. WHEN a patient has no recorded conditions, THE Disease_Contraindication_Check SHALL complete without alerts

### Requirement 8: Age-Specific Safety Checks

**User Story:** As a doctor, I want the system to flag medicines that are unsafe for pediatric or geriatric patients, so that I can make age-appropriate prescribing decisions.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription for a patient under 18 years, THE Safety_Engine SHALL check for pediatric contraindications
2. WHEN a medicine is added to a prescription for a patient over 65 years, THE Safety_Engine SHALL check for geriatric contraindications
3. THE Age_Specific_Check SHALL flag medicines requiring dose adjustments for age groups
4. WHEN an age-inappropriate medicine is detected, THE System SHALL display the specific age-related concern
5. THE System SHALL calculate patient age from date of birth at the time of prescription creation

### Requirement 9: Cumulative Toxicity and Maximum Dose Checking

**User Story:** As a doctor, I want the system to calculate cumulative daily doses and check against maximum limits, so that I avoid prescribing toxic doses.

#### Acceptance Criteria

1. WHEN multiple medicines containing the same ingredient are prescribed, THE Safety_Engine SHALL calculate the total daily dose
2. THE Ingredient_Database SHALL store maximum daily dose limits in milligrams for each ingredient
3. WHEN the cumulative daily dose exceeds the maximum limit, THE System SHALL display a High severity alert
4. THE Cumulative_Dose_Calculation SHALL account for dosage frequency and strength per unit
5. WHEN an ingredient has no defined maximum daily dose, THE Cumulative_Toxicity_Check SHALL skip that ingredient

### Requirement 10: Dosage Frequency Validation

**User Story:** As a doctor, I want the system to validate dosage frequencies, so that I prescribe medicines at safe and effective intervals.

#### Acceptance Criteria

1. WHEN a doctor specifies dosage frequency, THE System SHALL validate it against standard dosing intervals for that medicine
2. THE System SHALL support common frequency patterns (once daily, twice daily, three times daily, four times daily, as needed)
3. WHEN an unusual frequency is entered, THE System SHALL flag it for doctor review
4. THE Dosage_Frequency_Validation SHALL account for medicine-specific dosing requirements
5. WHEN frequency is not specified, THE System SHALL require the doctor to provide it before saving

### Requirement 11: Drug-Specific Timing Validation

**User Story:** As a doctor, I want the system to enforce drug-specific timing requirements, so that medicines are taken at the correct time for maximum efficacy and safety.

#### Acceptance Criteria

1. WHEN methotrexate is prescribed, THE System SHALL validate that it is prescribed for weekly dosing only
2. WHEN levothyroxine is prescribed, THE System SHALL recommend morning dosing on an empty stomach
3. WHEN bisphosphonates are prescribed, THE System SHALL recommend specific timing and posture requirements
4. THE Drug_Specific_Timing_Check SHALL maintain a database of medicines with special timing requirements
5. WHEN timing requirements are violated, THE System SHALL display an alert with the correct timing instructions

### Requirement 12: Real-Time Safety Monitoring

**User Story:** As a doctor, I want safety checks to run automatically as I build a prescription, so that I receive immediate feedback without manual intervention.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE Safety_Engine SHALL execute all safety checks automatically within 1 second
2. THE System SHALL NOT require a manual "check safety" button to trigger analysis
3. WHEN a medicine is removed from a prescription, THE Safety_Engine SHALL re-evaluate all remaining medicines
4. WHEN prescription items are modified (dosage, frequency), THE Safety_Engine SHALL re-run relevant safety checks
5. THE Real_Time_Monitoring SHALL display safety alerts in a dedicated section of the prescription workspace

### Requirement 13: Multi-Tenant Healthcare Provider Management

**User Story:** As a healthcare provider owner, I want to manage multiple doctors within my organization, so that we can share patient data and maintain organizational structure.

#### Acceptance Criteria

1. THE System SHALL support multiple HCP organizations with independent data isolation
2. WHEN an HCP is created, THE System SHALL assign the creator as the Owner role
3. THE HCP SHALL support three roles: Owner, Admin, and Doctor with different permission levels
4. WHEN a doctor joins an HCP, THE System SHALL support a join request workflow requiring approval
5. THE System SHALL prevent data leakage between different HCP organizations

### Requirement 14: Role-Based Access Control

**User Story:** As an HCP owner, I want to control what doctors can see and do, so that I can maintain appropriate access levels within my organization.

#### Acceptance Criteria

1. WHEN a doctor has Owner or Admin role, THE System SHALL allow them to view all HCP patients
2. WHEN a doctor has Doctor role without HCP-wide permissions, THE System SHALL restrict them to viewing only their own patients
3. THE System SHALL allow Owners and Admins to approve or reject join requests
4. WHEN a doctor creates a patient, THE System SHALL associate that patient with the doctor by default
5. THE Permission_System SHALL enforce access controls at the API level, not just the UI level

### Requirement 15: Patient Management and Onboarding

**User Story:** As a doctor, I want to create and manage patient records with demographics and medical history, so that I can provide personalized care and safety checking.

#### Acceptance Criteria

1. WHEN a doctor creates a patient, THE System SHALL require name, age or date of birth, and gender
2. THE System SHALL support recording patient allergies with autocomplete from a standard allergy list
3. THE System SHALL support recording patient medical conditions with autocomplete from a standard condition list
4. WHEN a patient is created, THE System SHALL generate a unique Patient_UID
5. THE System SHALL allow doctors to search and filter their patient list by name or Patient_UID

### Requirement 16: Prescription Creation and Management

**User Story:** As a doctor, I want to create, edit, and manage prescriptions for patients, so that I can document treatment plans and generate prescription documents.

#### Acceptance Criteria

1. WHEN a doctor creates a prescription, THE System SHALL generate a unique Rx_Number
2. THE Prescription SHALL include patient reference, date, diagnosis, doctor notes, and a list of Prescription_Items
3. WHEN a doctor adds a medicine to a prescription, THE System SHALL create a Prescription_Item with medicine details, dosage, duration, frequency, route, and before_food flag
4. THE System SHALL support inline editing of dosage, duration, and instructions for each Prescription_Item
5. WHEN a prescription is saved, THE System SHALL store denormalized medicine data to preserve prescription accuracy even if medicine database changes

### Requirement 17: Prescription History and Retrieval

**User Story:** As a doctor, I want to view a patient's prescription history, so that I can review past treatments and make informed prescribing decisions.

#### Acceptance Criteria

1. WHEN a doctor views a patient, THE System SHALL display all prescriptions for that patient ordered by date descending
2. WHEN a doctor opens a prescription from history, THE System SHALL display all prescription details including medicines and safety alerts
3. THE System SHALL support replaying the safety report that was generated at the time of prescription creation
4. THE Prescription_History SHALL be filterable by date range
5. WHEN a prescription is deleted, THE System SHALL soft-delete it and maintain audit trail

### Requirement 18: PDF Generation and Sharing

**User Story:** As a doctor, I want to generate and share prescription PDFs, so that patients can take printed prescriptions to pharmacies.

#### Acceptance Criteria

1. WHEN a doctor requests a prescription PDF, THE System SHALL generate a formatted PDF within 3 seconds
2. THE PDF SHALL include HCP letterhead, doctor details, patient details, prescription date, Rx_Number, diagnosis, all medicines with dosage instructions, and doctor signature
3. THE System SHALL support downloading the PDF to the doctor's device
4. THE System SHALL support sharing the PDF via WhatsApp and Email
5. THE PDF_Generator SHALL format medicines in a clear, pharmacy-readable layout

### Requirement 19: Authentication and Authorization

**User Story:** As a doctor, I want to securely log in to the system, so that patient data remains confidential and access is controlled.

#### Acceptance Criteria

1. WHEN a doctor registers, THE System SHALL require email, password, name, and medical registration number
2. THE System SHALL hash passwords using bcrypt before storage
3. WHEN a doctor logs in with valid credentials, THE System SHALL issue a JWT token valid for 24 hours
4. THE System SHALL require the JWT token for all authenticated API endpoints
5. WHEN a JWT token expires, THE System SHALL require the doctor to log in again

### Requirement 20: Dual Database Architecture

**User Story:** As a system administrator, I want medicine reference data in a read-only SQLite database and operational data in PostgreSQL, so that we can optimize performance and data management.

#### Acceptance Criteria

1. THE System SHALL store medicine, ingredient, interaction, and contraindication data in a SQLite database
2. THE System SHALL store HCP, doctor, patient, and prescription data in a PostgreSQL database
3. THE Medicine_Search_System SHALL query the SQLite database for medicine lookups
4. THE Safety_Engine SHALL query the SQLite database for interaction and contraindication data
5. THE System SHALL support falling back to SQLite for operational data in development environments

### Requirement 21: Frontend Prescription Workspace

**User Story:** As a doctor, I want an intuitive prescription workspace with real-time safety monitoring, so that I can efficiently create safe prescriptions.

#### Acceptance Criteria

1. WHEN a doctor opens the prescription workspace, THE System SHALL display medicine search, prescription items list, safety alerts panel, and patient factors sidebar
2. THE Medicine_Search SHALL support keyboard navigation with arrow keys and Enter to select
3. WHEN safety alerts are present, THE System SHALL display them color-coded by severity (red for CONTRAINDICATED, orange for High, yellow for Moderate, blue for Low)
4. THE Prescription_Workspace SHALL support inline editing of dosage fields without modal dialogs
5. THE System SHALL display patient age, allergies, and conditions in the sidebar for quick reference

### Requirement 22: Toast Notification System

**User Story:** As a doctor, I want to receive non-intrusive notifications for system actions, so that I get feedback without disrupting my workflow.

#### Acceptance Criteria

1. WHEN a prescription is saved successfully, THE System SHALL display a success toast notification
2. WHEN an API error occurs, THE System SHALL display an error toast notification with a user-friendly message
3. THE Toast_Notification SHALL auto-dismiss after 5 seconds
4. THE System SHALL support multiple toast notifications stacked vertically
5. WHEN a toast is dismissed manually, THE System SHALL remove it immediately

### Requirement 23: Medicine Data Denormalization

**User Story:** As a system architect, I want prescription items to store denormalized medicine data, so that prescriptions remain accurate even if the medicine database is updated.

#### Acceptance Criteria

1. WHEN a medicine is added to a prescription, THE System SHALL copy medicine name, manufacturer, ingredients, and price into the Prescription_Item
2. THE Prescription_Item SHALL store ingredient names and strengths as denormalized data
3. WHEN a medicine is updated in the reference database, THE System SHALL NOT modify existing prescription items
4. THE Denormalized_Data SHALL include all information needed to display and analyze the prescription without joining to the medicine database
5. WHEN displaying prescription history, THE System SHALL use the denormalized data from Prescription_Items

### Requirement 24: Ingredient-Level Analysis

**User Story:** As a doctor, I want the safety engine to analyze interactions at the ingredient level, so that I get accurate safety checks regardless of which branded medicine I prescribe.

#### Acceptance Criteria

1. WHEN analyzing drug interactions, THE Safety_Engine SHALL extract all ingredients from each medicine
2. THE Safety_Engine SHALL check all ingredient pairs across all medicines in the prescription
3. WHEN a medicine contains multiple ingredients, THE Safety_Engine SHALL check each ingredient independently
4. THE Ingredient_Level_Analysis SHALL work identically for single-ingredient and combination medicines
5. FOR ALL ingredient pairs (A, B) and (B, A), THE Safety_Engine SHALL detect the interaction regardless of order

### Requirement 25: Safety Alert Presentation

**User Story:** As a doctor, I want safety alerts presented clearly with severity, mechanism, and clinical significance, so that I can make informed decisions about prescription modifications.

#### Acceptance Criteria

1. WHEN a safety alert is displayed, THE System SHALL show severity level, interacting medicines/ingredients, mechanism of interaction, and clinical significance
2. THE System SHALL group alerts by severity with CONTRAINDICATED alerts displayed first
3. WHEN multiple alerts exist for the same medicine, THE System SHALL display them together under that medicine
4. THE Alert_Presentation SHALL use clear, non-technical language understandable to all doctors
5. THE System SHALL allow doctors to acknowledge alerts and proceed with prescribing if clinically justified

