# Design Document: UMI Rx Prescription Safety Engine

## Overview

UMI Rx is a Clinical Decision Support System (CDSS) that provides real-time drug safety analysis for Indian healthcare providers. The system performs multi-layered safety checks at the ingredient level across a database of 43 million+ branded Indian medicines. The architecture follows a client-server model with a React frontend, FastAPI backend, and dual database system (SQLite for reference data, PostgreSQL for operational data).

### Key Design Principles

1. **Safety First**: Critical interactions are checked first with hard-coded rules to ensure zero misses
2. **Multi-Layered Defense**: Three-tier checking (critical → database → web agent) provides comprehensive coverage
3. **Real-Time Feedback**: Safety checks execute automatically on every prescription change
4. **Ingredient-Level Analysis**: All checks operate on active pharmaceutical ingredients, not branded medicines
5. **Data Denormalization**: Prescriptions store complete medicine data to remain accurate over time
6. **Multi-Tenant Isolation**: Complete data separation between healthcare provider organizations

### System Context

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────────┐
│   Doctor    │────────▶│  React Frontend  │────────▶│  FastAPI Backend│
│  (Browser)  │◀────────│  (TypeScript)    │◀────────│    (Python)     │
└─────────────┘         └──────────────────┘         └─────────────────┘
                                                              │
                                                              ▼
                                    ┌─────────────────────────────────────┐
                                    │      Dual Database System           │
                                    │  ┌──────────────┐  ┌──────────────┐│
                                    │  │   SQLite     │  │  PostgreSQL  ││
                                    │  │  (Medicine   │  │ (Operational ││
                                    │  │  Reference)  │  │    Data)     ││
                                    │  └──────────────┘  └──────────────┘│
                                    └─────────────────────────────────────┘
```

## Architecture

### High-Level Architecture

The system follows a three-tier architecture:

1. **Presentation Layer** (React + TypeScript)
   - Authentication screens
   - Patient management interface
   - Prescription workspace (Rx Pad)
   - Safety alert visualization
   - PDF viewer and sharing

2. **Application Layer** (FastAPI + Python)
   - RESTful API endpoints
   - JWT authentication middleware
   - Multi-tenant request scoping
   - Safety engine orchestration
   - PDF generation service

3. **Data Layer** (Dual Database)
   - SQLite: Read-only medicine reference data (43M+ medicines, ingredients, interactions)
   - PostgreSQL: Operational data (HCPs, doctors, patients, prescriptions)


### Safety Engine Architecture

The Safety Engine implements a multi-layered checking strategy:

```
Medicine Added to Prescription
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Safety Engine Pipeline                    │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Critical Interactions (Hard-coded, <50ms)         │
│           ├─ PDE5 inhibitors + Nitrates                     │
│           ├─ MAOIs + Serotonergics                          │
│           └─ Other absolute contraindications               │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Database Lookups (100-200ms)                      │
│           ├─ Interaction table (ingredient pairs)           │
│           ├─ Contraindication table (ingredient-condition)  │
│           ├─ Patient allergy checking                       │
│           ├─ Duplicate therapy detection                    │
│           ├─ Cumulative dose calculation                    │
│           ├─ Age-specific checks                            │
│           └─ Drug-specific timing validation                │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: Web Agent Fallback (2-5 seconds, optional)        │
│           └─ External medical source search                 │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
   Safety Report Generated
   (Alerts grouped by severity)
```

### Multi-Tenant Architecture

```
┌────────────────────────────────────────────────────────────┐
│                      HCP Organization 1                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Doctor (Owner)│  │Doctor (Admin)│  │Doctor (Doctor)│    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│         │                  │                  │            │
│         └──────────────────┴──────────────────┘            │
│                            │                                │
│                            ▼                                │
│              ┌──────────────────────────┐                  │
│              │   HCP-Wide Patient Pool  │                  │
│              │  (Shared or Restricted)  │                  │
│              └──────────────────────────┘                  │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                      HCP Organization 2                     │
│                    (Completely Isolated)                    │
└────────────────────────────────────────────────────────────┘
```

## Components and Interfaces

### Backend Components

#### 1. Authentication Service

**Responsibilities:**
- User registration and login
- Password hashing with bcrypt
- JWT token generation and validation
- Token refresh logic

**Key Functions:**
```python
def register_doctor(email: str, password: str, name: str, registration_number: str) -> Doctor
def login(email: str, password: str) -> TokenResponse
def verify_token(token: str) -> Doctor
def hash_password(password: str) -> str
def verify_password(plain: str, hashed: str) -> bool
```

#### 2. Medicine Search Service

**Responsibilities:**
- Fuzzy matching across 43M+ medicines
- Ingredient-based search
- Result ranking and pagination
- Performance optimization with indexing

**Key Functions:**
```python
def search_medicines(query: str, limit: int = 20) -> List[Medicine]
def search_by_ingredient(ingredient_name: str) -> List[Medicine]
def get_medicine_by_id(medicine_id: int) -> Medicine
def get_ingredients_for_medicine(medicine_id: int) -> List[Ingredient]
```

#### 3. Safety Engine Core

**Responsibilities:**
- Orchestrate all safety checks
- Aggregate results by severity
- Generate safety reports
- Cache interaction results

**Key Functions:**
```python
def analyze_prescription(prescription_items: List[PrescriptionItem], patient: Patient) -> SafetyReport
def check_critical_interactions(ingredients: List[Ingredient]) -> List[Alert]
def check_database_interactions(ingredients: List[Ingredient]) -> List[Alert]
def check_web_agent_interactions(ingredients: List[Ingredient]) -> List[Alert]
def check_patient_allergies(ingredients: List[Ingredient], allergies: List[str]) -> List[Alert]
def check_duplicate_therapy(prescription_items: List[PrescriptionItem]) -> List[Alert]
def check_disease_contraindications(ingredients: List[Ingredient], conditions: List[str]) -> List[Alert]
def check_age_specific_safety(ingredients: List[Ingredient], patient_age: int) -> List[Alert]
def check_cumulative_toxicity(prescription_items: List[PrescriptionItem]) -> List[Alert]
def check_dosage_frequency(prescription_item: PrescriptionItem) -> List[Alert]
def check_drug_timing(prescription_item: PrescriptionItem) -> List[Alert]
```


#### 4. Critical Interaction Checker

**Responsibilities:**
- Maintain hard-coded critical interaction rules
- Execute fastest possible checks (<50ms)
- Never miss life-threatening combinations

**Critical Interaction Rules:**
```python
CRITICAL_INTERACTIONS = {
    ("sildenafil", "nitroglycerin"): "CONTRAINDICATED: Severe hypotension risk",
    ("tadalafil", "isosorbide"): "CONTRAINDICATED: Severe hypotension risk",
    ("phenelzine", "sertraline"): "CONTRAINDICATED: Serotonin syndrome risk",
    ("tranylcypromine", "fluoxetine"): "CONTRAINDICATED: Serotonin syndrome risk",
    ("warfarin", "aspirin"): "HIGH: Increased bleeding risk",
    ("methotrexate", "nsaids"): "HIGH: Methotrexate toxicity risk",
    # ... additional critical pairs
}
```

**Key Functions:**
```python
def is_critical_interaction(ingredient_a: str, ingredient_b: str) -> Optional[CriticalInteraction]
def get_all_critical_pairs(ingredients: List[str]) -> List[Tuple[str, str, str]]
```

#### 5. Database Interaction Lookup

**Responsibilities:**
- Query interaction database for ingredient pairs
- Return severity, mechanism, and clinical significance
- Handle bidirectional lookups (A-B and B-A)

**Key Functions:**
```python
def lookup_interaction(ingredient_a_id: int, ingredient_b_id: int) -> Optional[Interaction]
def get_interactions_for_ingredients(ingredient_ids: List[int]) -> List[Interaction]
```

#### 6. Web Agent Service

**Responsibilities:**
- Search external medical sources
- Parse and classify interaction data
- Timeout handling (5 second limit)
- Rate limiting and caching

**Key Functions:**
```python
def search_interaction(ingredient_a: str, ingredient_b: str, timeout: int = 5) -> Optional[InteractionData]
def classify_severity(interaction_text: str) -> InteractionSeverity
def parse_mechanism(interaction_text: str) -> str
```

#### 7. Patient Management Service

**Responsibilities:**
- CRUD operations for patients
- Patient search and filtering
- Access control enforcement (doctor vs HCP-wide)
- Patient UID generation

**Key Functions:**
```python
def create_patient(doctor_id: int, patient_data: PatientCreate) -> Patient
def get_patients_for_doctor(doctor_id: int, hcp_id: int, has_hcp_access: bool) -> List[Patient]
def update_patient(patient_id: int, patient_data: PatientUpdate) -> Patient
def search_patients(doctor_id: int, query: str) -> List[Patient]
def generate_patient_uid() -> str
```

#### 8. Prescription Management Service

**Responsibilities:**
- CRUD operations for prescriptions
- Prescription item management
- Denormalized data storage
- Rx number generation

**Key Functions:**
```python
def create_prescription(doctor_id: int, patient_id: int, prescription_data: PrescriptionCreate) -> Prescription
def add_prescription_item(prescription_id: int, medicine_id: int, dosage_data: DosageData) -> PrescriptionItem
def update_prescription_item(item_id: int, dosage_data: DosageData) -> PrescriptionItem
def remove_prescription_item(item_id: int) -> None
def get_prescription_history(patient_id: int) -> List[Prescription]
def generate_rx_number() -> str
```

#### 9. PDF Generation Service

**Responsibilities:**
- Generate formatted prescription PDFs
- Include HCP letterhead and branding
- Format medicine list for pharmacy readability
- Embed safety report summary

**Key Functions:**
```python
def generate_prescription_pdf(prescription_id: int) -> bytes
def format_medicine_list(items: List[PrescriptionItem]) -> str
def add_letterhead(pdf: Canvas, hcp: HCP) -> None
def add_safety_summary(pdf: Canvas, safety_report: SafetyReport) -> None
```

#### 10. HCP Management Service

**Responsibilities:**
- HCP organization CRUD
- Doctor role management
- Join request workflow
- Permission checking

**Key Functions:**
```python
def create_hcp(owner_id: int, hcp_data: HCPCreate) -> HCP
def add_doctor_to_hcp(hcp_id: int, doctor_id: int, role: DoctorRole) -> HCPMembership
def approve_join_request(request_id: int, approver_id: int) -> HCPMembership
def check_permission(doctor_id: int, hcp_id: int, permission: Permission) -> bool
def get_hcp_doctors(hcp_id: int) -> List[Doctor]
```

### Frontend Components

#### 1. Authentication Components

- **LoginForm**: Email/password input with validation
- **RegisterForm**: Doctor registration with medical license number
- **AuthProvider**: Context provider for authentication state

#### 2. Patient Management Components

- **PatientList**: Searchable list of patients with filters
- **PatientForm**: Create/edit patient with autocomplete for conditions and allergies
- **PatientCard**: Display patient demographics and medical history

#### 3. Prescription Workspace Components

- **RxPad**: Main prescription workspace container
- **MedicineSearch**: Autocomplete search with keyboard navigation
- **PrescriptionItemList**: Editable list of prescribed medicines
- **SafetyAlertsPanel**: Color-coded alerts grouped by severity
- **PatientFactorsSidebar**: Display patient age, allergies, conditions
- **DosageEditor**: Inline editor for dosage, frequency, duration, instructions

#### 4. Prescription History Components

- **PrescriptionHistory**: List of past prescriptions for a patient
- **PrescriptionDetail**: Full prescription view with safety report replay
- **SafetyReportViewer**: Display historical safety analysis

#### 5. PDF Components

- **PDFViewer**: Display generated prescription PDF
- **ShareButtons**: WhatsApp, Email, Download options

#### 6. Shared Components

- **Toast**: Non-intrusive notification system
- **Modal**: Reusable modal dialog
- **Autocomplete**: Reusable autocomplete input
- **Severity Badge**: Color-coded severity indicator


## Data Models

### Core Entities

#### Medicine (SQLite - Reference Data)

```python
class Medicine:
    id: int                    # Primary key
    name: str                  # Brand name (e.g., "Crocin 500mg")
    manufacturer: str          # Company name
    price: float              # MRP in INR
    pack_size: str            # e.g., "10 tablets"
    ingredients: List[MedicineIngredient]  # Relationship to ingredients
```

#### Ingredient (SQLite - Reference Data)

```python
class Ingredient:
    id: int                    # Primary key
    name: str                  # Generic name (e.g., "paracetamol")
    max_daily_dose_mg: Optional[float]  # Maximum safe daily dose
```

#### MedicineIngredient (SQLite - Reference Data)

```python
class MedicineIngredient:
    medicine_id: int           # Foreign key to Medicine
    ingredient_id: int         # Foreign key to Ingredient
    strength_mg: float         # Amount per unit (e.g., 500mg per tablet)
```

#### Interaction (SQLite - Reference Data)

```python
class Interaction:
    id: int                    # Primary key
    ingredient_a_id: int       # Foreign key to Ingredient
    ingredient_b_id: int       # Foreign key to Ingredient
    severity: InteractionSeverity  # CONTRAINDICATED, High, Moderate, Low
    description: str           # Clinical description
    mechanism: str             # Pharmacological mechanism
```

#### Contraindication (SQLite - Reference Data)

```python
class Contraindication:
    id: int                    # Primary key
    ingredient_id: int         # Foreign key to Ingredient
    condition: str             # Medical condition (e.g., "renal failure")
    severity: InteractionSeverity
    rationale: str             # Clinical explanation
```

#### HCP (PostgreSQL - Operational Data)

```python
class HCP:
    id: int                    # Primary key
    name: str                  # Organization name
    address: str               # Physical address
    phone: str                 # Contact number
    email: str                 # Contact email
    logo_url: Optional[str]    # Letterhead logo
    created_at: datetime
    updated_at: datetime
```

#### Doctor (PostgreSQL - Operational Data)

```python
class Doctor:
    id: int                    # Primary key
    email: str                 # Unique, used for login
    password_hash: str         # Bcrypt hashed password
    name: str                  # Full name
    registration_number: str   # Medical license number
    specialization: Optional[str]
    phone: Optional[str]
    created_at: datetime
    updated_at: datetime
```

#### HCPMembership (PostgreSQL - Operational Data)

```python
class HCPMembership:
    id: int                    # Primary key
    hcp_id: int                # Foreign key to HCP
    doctor_id: int             # Foreign key to Doctor
    role: DoctorRole           # Owner, Admin, Doctor
    can_view_hcp_patients: bool  # Permission flag
    status: MembershipStatus   # Active, Pending, Rejected
    created_at: datetime
    approved_at: Optional[datetime]
    approved_by: Optional[int]  # Foreign key to Doctor
```

#### Patient (PostgreSQL - Operational Data)

```python
class Patient:
    id: int                    # Primary key
    patient_uid: str           # Unique identifier (generated)
    hcp_id: int                # Foreign key to HCP
    created_by_doctor_id: int  # Foreign key to Doctor
    name: str
    age: Optional[int]
    date_of_birth: Optional[date]
    gender: str                # Male, Female, Other
    phone: Optional[str]
    email: Optional[str]
    address: Optional[str]
    allergies: List[str]       # JSON array of allergy strings
    conditions: List[str]      # JSON array of condition strings
    created_at: datetime
    updated_at: datetime
```

#### Prescription (PostgreSQL - Operational Data)

```python
class Prescription:
    id: int                    # Primary key
    rx_number: str             # Unique prescription identifier
    patient_id: int            # Foreign key to Patient
    doctor_id: int             # Foreign key to Doctor
    hcp_id: int                # Foreign key to HCP
    prescription_date: date
    diagnosis: Optional[str]
    notes: Optional[str]       # Doctor's notes
    items: List[PrescriptionItem]  # Relationship to items
    safety_report: dict        # JSON of safety analysis at creation time
    created_at: datetime
    updated_at: datetime
```

#### PrescriptionItem (PostgreSQL - Operational Data)

```python
class PrescriptionItem:
    id: int                    # Primary key
    prescription_id: int       # Foreign key to Prescription
    
    # Denormalized medicine data (preserved from time of prescription)
    medicine_id: int           # Reference to original medicine
    medicine_name: str         # Brand name at time of prescription
    manufacturer: str          # Manufacturer at time of prescription
    ingredients: List[dict]    # JSON: [{"name": "paracetamol", "strength_mg": 500}]
    
    # Dosage instructions
    dosage: str                # e.g., "1 tablet"
    frequency: str             # e.g., "twice daily"
    duration: str              # e.g., "5 days"
    route: str                 # e.g., "oral"
    before_food: bool          # True if before meals
    instructions: Optional[str]  # Additional instructions
    
    created_at: datetime
```

### Enumerations

```python
class InteractionSeverity(Enum):
    CONTRAINDICATED = "CONTRAINDICATED"
    HIGH = "High"
    MODERATE = "Moderate"
    LOW = "Low"

class DoctorRole(Enum):
    OWNER = "Owner"
    ADMIN = "Admin"
    DOCTOR = "Doctor"

class MembershipStatus(Enum):
    ACTIVE = "Active"
    PENDING = "Pending"
    REJECTED = "Rejected"

class Permission(Enum):
    VIEW_HCP_PATIENTS = "view_hcp_patients"
    MANAGE_DOCTORS = "manage_doctors"
    APPROVE_JOIN_REQUESTS = "approve_join_requests"
```

### API Request/Response Schemas

#### Authentication

```python
class RegisterRequest:
    email: str
    password: str
    name: str
    registration_number: str

class LoginRequest:
    email: str
    password: str

class TokenResponse:
    access_token: str
    token_type: str = "bearer"
    doctor: DoctorResponse

class DoctorResponse:
    id: int
    email: str
    name: str
    registration_number: str
    specialization: Optional[str]
```

#### Medicine Search

```python
class MedicineSearchResponse:
    id: int
    name: str
    manufacturer: str
    price: float
    pack_size: str
    ingredients: List[IngredientInfo]

class IngredientInfo:
    name: str
    strength_mg: float
```

#### Patient Management

```python
class PatientCreate:
    name: str
    age: Optional[int]
    date_of_birth: Optional[date]
    gender: str
    phone: Optional[str]
    email: Optional[str]
    allergies: List[str]
    conditions: List[str]

class PatientResponse:
    id: int
    patient_uid: str
    name: str
    age: int  # Calculated from DOB if available
    gender: str
    allergies: List[str]
    conditions: List[str]
    created_by_doctor_id: int
```


#### Prescription Management

```python
class PrescriptionCreate:
    patient_id: int
    diagnosis: Optional[str]
    notes: Optional[str]

class PrescriptionItemCreate:
    medicine_id: int
    dosage: str
    frequency: str
    duration: str
    route: str = "oral"
    before_food: bool = False
    instructions: Optional[str]

class PrescriptionResponse:
    id: int
    rx_number: str
    patient: PatientResponse
    doctor: DoctorResponse
    prescription_date: date
    diagnosis: Optional[str]
    notes: Optional[str]
    items: List[PrescriptionItemResponse]
    safety_report: SafetyReport

class PrescriptionItemResponse:
    id: int
    medicine_name: str
    manufacturer: str
    ingredients: List[IngredientInfo]
    dosage: str
    frequency: str
    duration: str
    route: str
    before_food: bool
    instructions: Optional[str]
```

#### Safety Analysis

```python
class SafetyReport:
    alerts: List[SafetyAlert]
    summary: SafetySummary
    generated_at: datetime

class SafetyAlert:
    severity: InteractionSeverity
    alert_type: str  # "interaction", "allergy", "contraindication", "duplicate", "dose", "timing"
    title: str
    description: str
    mechanism: Optional[str]
    affected_medicines: List[str]
    affected_ingredients: List[str]
    recommendation: Optional[str]

class SafetySummary:
    total_alerts: int
    contraindicated_count: int
    high_severity_count: int
    moderate_severity_count: int
    low_severity_count: int
    critical_interactions_checked: bool
    database_interactions_checked: bool
    web_agent_invoked: bool
```

## API Endpoints

### Authentication Endpoints

```
POST /api/auth/register
Request: RegisterRequest
Response: TokenResponse
Description: Register a new doctor account

POST /api/auth/login
Request: LoginRequest
Response: TokenResponse
Description: Authenticate and receive JWT token

GET /api/auth/me
Headers: Authorization: Bearer <token>
Response: DoctorResponse
Description: Get current authenticated doctor details
```

### Medicine Search Endpoints

```
GET /api/medicines/search?q={query}&limit={limit}
Headers: Authorization: Bearer <token>
Response: List[MedicineSearchResponse]
Description: Search medicines by name or ingredient

GET /api/medicines/{medicine_id}
Headers: Authorization: Bearer <token>
Response: MedicineSearchResponse
Description: Get detailed medicine information
```

### Patient Management Endpoints

```
GET /api/patients
Headers: Authorization: Bearer <token>
Response: List[PatientResponse]
Description: Get all patients accessible to the doctor

POST /api/patients
Headers: Authorization: Bearer <token>
Request: PatientCreate
Response: PatientResponse
Description: Create a new patient

GET /api/patients/{patient_id}
Headers: Authorization: Bearer <token>
Response: PatientResponse
Description: Get patient details

PUT /api/patients/{patient_id}
Headers: Authorization: Bearer <token>
Request: PatientCreate
Response: PatientResponse
Description: Update patient information

DELETE /api/patients/{patient_id}
Headers: Authorization: Bearer <token>
Response: 204 No Content
Description: Soft delete a patient
```

### Prescription Management Endpoints

```
GET /api/prescriptions?patient_id={patient_id}
Headers: Authorization: Bearer <token>
Response: List[PrescriptionResponse]
Description: Get prescription history for a patient

POST /api/prescriptions
Headers: Authorization: Bearer <token>
Request: PrescriptionCreate
Response: PrescriptionResponse
Description: Create a new prescription

GET /api/prescriptions/{prescription_id}
Headers: Authorization: Bearer <token>
Response: PrescriptionResponse
Description: Get prescription details with safety report

POST /api/prescriptions/{prescription_id}/items
Headers: Authorization: Bearer <token>
Request: PrescriptionItemCreate
Response: PrescriptionItemResponse
Description: Add a medicine to prescription (triggers safety check)

PUT /api/prescriptions/{prescription_id}/items/{item_id}
Headers: Authorization: Bearer <token>
Request: PrescriptionItemCreate
Response: PrescriptionItemResponse
Description: Update prescription item (triggers safety re-check)

DELETE /api/prescriptions/{prescription_id}/items/{item_id}
Headers: Authorization: Bearer <token>
Response: 204 No Content
Description: Remove medicine from prescription (triggers safety re-check)

GET /api/prescriptions/{prescription_id}/safety
Headers: Authorization: Bearer <token>
Response: SafetyReport
Description: Get current safety analysis for prescription

GET /api/prescriptions/{prescription_id}/pdf
Headers: Authorization: Bearer <token>
Response: application/pdf
Description: Generate and download prescription PDF
```

### HCP Management Endpoints

```
POST /api/hcp
Headers: Authorization: Bearer <token>
Request: HCPCreate
Response: HCPResponse
Description: Create a new healthcare provider organization

GET /api/hcp/{hcp_id}
Headers: Authorization: Bearer <token>
Response: HCPResponse
Description: Get HCP details

POST /api/hcp/{hcp_id}/join-request
Headers: Authorization: Bearer <token>
Response: JoinRequestResponse
Description: Request to join an HCP

POST /api/hcp/{hcp_id}/join-requests/{request_id}/approve
Headers: Authorization: Bearer <token>
Response: HCPMembershipResponse
Description: Approve a join request (Owner/Admin only)

GET /api/hcp/{hcp_id}/doctors
Headers: Authorization: Bearer <token>
Response: List[DoctorResponse]
Description: Get all doctors in the HCP
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection and Consolidation

After analyzing all acceptance criteria, several properties can be consolidated to eliminate redundancy:

**Execution Order Properties**: Requirements 2.4, 3.4, and 4.4 all specify the same execution order (critical → database → web agent). These can be combined into a single comprehensive property.

**Data Structure Properties**: Requirements 3.2, 7.2, 9.2 all verify database schema structure. These are better validated through schema tests rather than separate properties.

**Alert Structure Properties**: Requirements 2.3, 5.5, 7.3, 8.4, 25.1 all verify that alerts contain required fields. These can be combined into a single property about alert completeness.

**Ingredient Extraction Properties**: Requirements 24.1, 24.3, 24.4 all relate to ingredient extraction and checking. These can be combined into a single property about ingredient-level analysis.

**Denormalization Properties**: Requirements 23.1, 23.2, 23.4 all relate to data denormalization. These can be combined into a single property about prescription item completeness.

**Access Control Properties**: Requirements 14.1, 14.2, 14.5 all relate to role-based access control. These can be combined into properties about access enforcement.

### Core Safety Properties


Property 1: Critical Interaction Detection Completeness
*For any* prescription containing two or more medicines, if any ingredient pair forms a critical interaction, the Safety_Engine should detect and report it with CONTRAINDICATED severity regardless of which branded medicines contain those ingredients.
**Validates: Requirements 2.1, 2.5, 24.5**

Property 2: Ingredient-Based Interaction Search
*For any* ingredient name search query, all returned medicines must contain that ingredient in their composition.
**Validates: Requirements 1.2**

Property 3: Search Result Completeness
*For any* medicine search result, the result must include medicine name, manufacturer, price, pack size, and all ingredients with their strengths.
**Validates: Requirements 1.3**

Property 4: Prescription Growth on Medicine Addition
*For any* prescription and any selected medicine, adding the medicine to the prescription should increase the prescription item count by exactly one.
**Validates: Requirements 1.4**

Property 5: Fuzzy Match Relevance Ranking
*For any* search query without exact matches, returned results should be ordered by decreasing relevance score based on string similarity.
**Validates: Requirements 1.6**

Property 6: Safety Check Execution Order
*For any* prescription safety analysis, critical interaction checks must complete before database lookups, and database lookups must complete before web agent invocation.
**Validates: Requirements 2.4, 3.4, 4.4**

Property 7: Alert Structure Completeness
*For any* safety alert generated by the system, the alert must include severity level, affected medicines/ingredients, and clinical description (mechanism or rationale).
**Validates: Requirements 2.3, 5.5, 7.3, 8.4, 25.1**

Property 8: Database Interaction Ordering
*For any* set of safety alerts, when displayed they must be ordered by severity in the sequence: CONTRAINDICATED, High, Moderate, Low.
**Validates: Requirements 3.3, 25.2**

Property 9: Web Agent Conditional Invocation
*For any* ingredient pair, if the pair exists in either the critical interactions list or the interaction database, the web agent should not be invoked for that pair.
**Validates: Requirements 3.5, 4.1**

Property 10: Allergy Detection Completeness
*For any* prescription item and patient with recorded allergies, if any ingredient in the medicine matches any patient allergy (including cross-sensitivities), a CONTRAINDICATED alert must be generated.
**Validates: Requirements 5.1, 5.2, 5.3**

Property 11: Duplicate Therapy Detection
*For any* prescription, if the same ingredient appears in two or more prescription items, a Moderate severity alert indicating duplicate therapy must be generated listing all medicines containing that ingredient.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

Property 12: Disease Contraindication Detection
*For any* prescription item and patient with recorded medical conditions, if any ingredient has a contraindication for any patient condition, an alert with appropriate severity must be generated.
**Validates: Requirements 7.1, 7.4**

Property 13: Pediatric Safety Checking
*For any* prescription for a patient under 18 years of age, the Safety_Engine must check all prescribed ingredients for pediatric contraindications and flag any age-inappropriate medicines.
**Validates: Requirements 8.1, 8.3**

Property 14: Geriatric Safety Checking
*For any* prescription for a patient over 65 years of age, the Safety_Engine must check all prescribed ingredients for geriatric contraindications and flag any age-inappropriate medicines.
**Validates: Requirements 8.2, 8.3**

Property 15: Age Calculation Accuracy
*For any* patient with a recorded date of birth, the calculated age at prescription creation time must equal the number of complete years between the date of birth and the prescription date.
**Validates: Requirements 8.5**

Property 16: Cumulative Dose Calculation
*For any* prescription containing multiple items with the same ingredient, the cumulative daily dose must equal the sum of (strength_mg × daily_frequency) across all items containing that ingredient.
**Validates: Requirements 9.1, 9.4**

Property 17: Maximum Dose Threshold Detection
*For any* ingredient with a defined maximum daily dose, if the cumulative daily dose across all prescription items exceeds the maximum, a High severity alert must be generated.
**Validates: Requirements 9.3**

Property 18: Dosage Frequency Validation
*For any* prescription item with a specified frequency, the frequency must be validated against standard dosing intervals for that medicine, and unusual frequencies must be flagged.
**Validates: Requirements 10.1, 10.3, 10.4**

Property 19: Drug-Specific Timing Enforcement
*For any* medicine with special timing requirements in the timing database, if the prescription violates those requirements, an alert with correct timing instructions must be displayed.
**Validates: Requirements 11.4, 11.5**

Property 20: Automatic Safety Re-evaluation on Removal
*For any* prescription, removing a medicine must trigger re-evaluation of all remaining prescription items, and the resulting safety report must reflect only interactions among remaining medicines.
**Validates: Requirements 12.3**

Property 21: Automatic Safety Re-evaluation on Modification
*For any* prescription item, modifying dosage or frequency must trigger re-evaluation of relevant safety checks (cumulative dose, frequency validation), and the safety report must reflect the updated values.
**Validates: Requirements 12.4**

Property 22: Multi-Tenant Data Isolation
*For any* two distinct HCP organizations, a query executed in the context of one HCP must never return data (patients, prescriptions, doctors) belonging to the other HCP.
**Validates: Requirements 13.1, 13.5**

Property 23: HCP Creator Role Assignment
*For any* newly created HCP organization, the doctor who created it must be assigned the Owner role with full permissions.
**Validates: Requirements 13.2**

Property 24: Join Request Approval Workflow
*For any* doctor attempting to join an HCP, the membership status must remain Pending until approved by an Owner or Admin, and only then transition to Active.
**Validates: Requirements 13.4**

Property 25: Role-Based Patient Access - Privileged
*For any* doctor with Owner or Admin role in an HCP, querying patients must return all patients belonging to that HCP regardless of which doctor created them.
**Validates: Requirements 14.1**

Property 26: Role-Based Patient Access - Restricted
*For any* doctor with Doctor role and without HCP-wide patient viewing permission, querying patients must return only patients created by that specific doctor.
**Validates: Requirements 14.2**

Property 27: Patient Creator Association
*For any* newly created patient, the patient record must be associated with the doctor who created it, establishing the default access relationship.
**Validates: Requirements 14.4**

Property 28: API-Level Access Control Enforcement
*For any* protected API endpoint, requests without a valid JWT token or with a token lacking required permissions must be rejected with 401 or 403 status, regardless of UI state.
**Validates: Requirements 14.5, 19.4**

Property 29: Patient UID Uniqueness
*For any* two distinct patients in the system, their Patient_UID values must be different, ensuring global uniqueness.
**Validates: Requirements 15.4**

Property 30: Patient Search Matching
*For any* patient search query, returned results must include all patients whose name or Patient_UID contains the query string (case-insensitive).
**Validates: Requirements 15.5**

Property 31: Prescription Rx Number Uniqueness
*For any* two distinct prescriptions in the system, their Rx_Number values must be different, ensuring global uniqueness.
**Validates: Requirements 16.1**

Property 32: Prescription Data Completeness
*For any* prescription, it must include patient reference, prescription date, doctor reference, and a list of prescription items (which may be empty for a new prescription).
**Validates: Requirements 16.2**

Property 33: Prescription Item Structure Completeness
*For any* prescription item, it must include medicine details (name, manufacturer, ingredients), dosage, frequency, duration, route, and before_food flag.
**Validates: Requirements 16.3**

Property 34: Medicine Data Denormalization
*For any* prescription item, the medicine name, manufacturer, ingredients, and strengths must be copied from the medicine reference database at creation time and stored as denormalized data, making the item independent of future medicine database changes.
**Validates: Requirements 16.5, 23.1, 23.2, 23.4**

Property 35: Denormalized Data Immutability
*For any* prescription item, if the corresponding medicine in the reference database is updated or deleted, the prescription item's denormalized medicine data must remain unchanged.
**Validates: Requirements 23.3**

Property 36: Prescription History Ordering
*For any* patient, when retrieving prescription history, prescriptions must be ordered by prescription date in descending order (most recent first).
**Validates: Requirements 17.1**

Property 37: Historical Safety Report Preservation
*For any* prescription, the safety report generated at creation time must be stored with the prescription and retrievable for historical review, reflecting the safety analysis as it was performed originally.
**Validates: Requirements 17.2, 17.3, 23.5**

Property 38: Prescription Date Range Filtering
*For any* date range filter applied to prescription history, only prescriptions with prescription_date within the specified range (inclusive) should be returned.
**Validates: Requirements 17.4**

Property 39: Soft Deletion Preservation
*For any* prescription marked as deleted, the prescription record must remain in the database with a deleted flag set to true, preserving the audit trail.
**Validates: Requirements 17.5**

Property 40: PDF Content Completeness
*For any* generated prescription PDF, it must include HCP letterhead, doctor details, patient details, prescription date, Rx_Number, diagnosis (if present), all prescription items with dosage instructions, and doctor signature area.
**Validates: Requirements 18.1, 18.2**

Property 41: Password Hashing Security
*For any* doctor account, the stored password must be a bcrypt hash, and the plain text password must never be stored or retrievable.
**Validates: Requirements 19.2**

Property 42: JWT Token Expiry
*For any* JWT token issued by the system, the token must have an expiration time of 24 hours from issuance, and requests with expired tokens must be rejected.
**Validates: Requirements 19.3, 19.5**

Property 43: Ingredient Pair Exhaustive Checking
*For any* prescription with N medicines containing a total of M unique ingredients, the Safety_Engine must check all M × (M-1) / 2 unique ingredient pairs for interactions.
**Validates: Requirements 24.2**

Property 44: Ingredient-Level Analysis Consistency
*For any* medicine (whether single-ingredient or combination), the Safety_Engine must extract all ingredients and check each independently, producing identical checking behavior regardless of medicine type.
**Validates: Requirements 24.1, 24.3, 24.4**

Property 45: Bidirectional Interaction Detection
*For any* ingredient pair (A, B), if an interaction exists between A and B, the Safety_Engine must detect it regardless of whether the interaction is stored as (A, B) or (B, A) in the database.
**Validates: Requirements 24.5**


## Error Handling

### Error Categories

#### 1. Authentication Errors

**Invalid Credentials**
- Status: 401 Unauthorized
- Response: `{"detail": "Invalid email or password"}`
- Handling: Display error toast, keep user on login screen

**Expired Token**
- Status: 401 Unauthorized
- Response: `{"detail": "Token has expired"}`
- Handling: Clear local storage, redirect to login

**Missing Token**
- Status: 401 Unauthorized
- Response: `{"detail": "Not authenticated"}`
- Handling: Redirect to login

#### 2. Authorization Errors

**Insufficient Permissions**
- Status: 403 Forbidden
- Response: `{"detail": "Insufficient permissions to access this resource"}`
- Handling: Display error toast, prevent action

**HCP Access Denied**
- Status: 403 Forbidden
- Response: `{"detail": "You do not have access to this HCP's data"}`
- Handling: Display error toast, redirect to home

#### 3. Validation Errors

**Missing Required Fields**
- Status: 422 Unprocessable Entity
- Response: `{"detail": [{"loc": ["body", "field_name"], "msg": "field required", "type": "value_error.missing"}]}`
- Handling: Display field-level error messages

**Invalid Data Format**
- Status: 422 Unprocessable Entity
- Response: `{"detail": [{"loc": ["body", "email"], "msg": "invalid email format", "type": "value_error.email"}]}`
- Handling: Display field-level error messages

#### 4. Resource Not Found Errors

**Patient Not Found**
- Status: 404 Not Found
- Response: `{"detail": "Patient not found"}`
- Handling: Display error toast, redirect to patient list

**Prescription Not Found**
- Status: 404 Not Found
- Response: `{"detail": "Prescription not found"}`
- Handling: Display error toast, redirect to prescription history

**Medicine Not Found**
- Status: 404 Not Found
- Response: `{"detail": "Medicine not found"}`
- Handling: Display error toast, clear search

#### 5. Business Logic Errors

**Duplicate Patient UID**
- Status: 409 Conflict
- Response: `{"detail": "Patient UID already exists"}`
- Handling: Regenerate UID and retry

**Duplicate Rx Number**
- Status: 409 Conflict
- Response: `{"detail": "Prescription number already exists"}`
- Handling: Regenerate Rx_Number and retry

**Join Request Already Exists**
- Status: 409 Conflict
- Response: `{"detail": "You already have a pending join request for this HCP"}`
- Handling: Display error toast

#### 6. Safety Engine Errors

**Safety Check Timeout**
- Status: 200 OK (partial success)
- Response: Safety report with `"web_agent_timeout": true` flag
- Handling: Display safety report with note that web agent timed out

**Critical Interaction Database Unavailable**
- Status: 503 Service Unavailable
- Response: `{"detail": "Safety check service temporarily unavailable"}`
- Handling: Display error toast, prevent prescription save

**Ingredient Extraction Failed**
- Status: 500 Internal Server Error
- Response: `{"detail": "Failed to extract ingredients from medicine"}`
- Handling: Display error toast, remove medicine from prescription

#### 7. Database Errors

**Connection Failed**
- Status: 503 Service Unavailable
- Response: `{"detail": "Database connection failed"}`
- Handling: Display error toast, retry with exponential backoff

**Query Timeout**
- Status: 504 Gateway Timeout
- Response: `{"detail": "Database query timed out"}`
- Handling: Display error toast, suggest simplifying search

#### 8. PDF Generation Errors

**PDF Generation Failed**
- Status: 500 Internal Server Error
- Response: `{"detail": "Failed to generate PDF"}`
- Handling: Display error toast, allow retry

**Missing Prescription Data**
- Status: 400 Bad Request
- Response: `{"detail": "Cannot generate PDF for prescription without items"}`
- Handling: Display error toast

### Error Handling Strategies

#### Frontend Error Handling

```typescript
// Global error interceptor
axios.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      // Clear auth state and redirect to login
      localStorage.removeItem('token');
      window.location.href = '/login';
    } else if (error.response?.status === 403) {
      toast.error('You do not have permission to perform this action');
    } else if (error.response?.status === 404) {
      toast.error('Resource not found');
    } else if (error.response?.status >= 500) {
      toast.error('Server error. Please try again later.');
    }
    return Promise.reject(error);
  }
);
```

#### Backend Error Handling

```python
# Custom exception handlers
@app.exception_handler(HTTPException)
async def http_exception_handler(request: Request, exc: HTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.detail}
    )

@app.exception_handler(ValidationError)
async def validation_exception_handler(request: Request, exc: ValidationError):
    return JSONResponse(
        status_code=422,
        content={"detail": exc.errors()}
    )

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    logger.error(f"Unhandled exception: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"detail": "Internal server error"}
    )
```

### Retry Logic

**Medicine Search**
- Retry on timeout: Yes (up to 2 retries)
- Backoff: None (immediate retry)
- Fallback: Display "Search timed out" message

**Safety Engine**
- Retry on timeout: No (display partial results)
- Fallback: Skip web agent, use critical + database only

**Database Operations**
- Retry on connection failure: Yes (up to 3 retries)
- Backoff: Exponential (1s, 2s, 4s)
- Fallback: Display error message

**PDF Generation**
- Retry on failure: Yes (up to 2 retries)
- Backoff: None (immediate retry)
- Fallback: Display error message


## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific critical interaction pairs (e.g., sildenafil + nitroglycerin)
- Edge cases (empty patient allergies, single-medicine prescriptions)
- Error conditions (invalid tokens, missing required fields)
- Integration between components (API endpoints, database queries)

**Property-Based Tests**: Verify universal properties across all inputs
- Run minimum 100 iterations per property test
- Generate random prescriptions, patients, medicines
- Verify properties hold for all generated inputs
- Each property test references its design document property

### Property-Based Testing Configuration

**Testing Library Selection**:
- **Python Backend**: Use `hypothesis` library for property-based testing
- **TypeScript Frontend**: Use `fast-check` library for property-based testing

**Test Configuration**:
```python
# Python example with hypothesis
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    prescription=st.builds(Prescription),
    patient=st.builds(Patient)
)
def test_property_1_critical_interaction_detection(prescription, patient):
    """
    Feature: umi-rx-prescription-safety-engine
    Property 1: Critical Interaction Detection Completeness
    
    For any prescription containing two or more medicines, if any ingredient 
    pair forms a critical interaction, the Safety_Engine should detect and 
    report it with CONTRAINDICATED severity.
    """
    # Test implementation
    pass
```

```typescript
// TypeScript example with fast-check
import fc from 'fast-check';

test('Property 22: Multi-Tenant Data Isolation', () => {
  fc.assert(
    fc.property(
      fc.record({ id: fc.integer(), name: fc.string() }), // HCP 1
      fc.record({ id: fc.integer(), name: fc.string() }), // HCP 2
      (hcp1, hcp2) => {
        /**
         * Feature: umi-rx-prescription-safety-engine
         * Property 22: Multi-Tenant Data Isolation
         * 
         * For any two distinct HCP organizations, a query executed in the 
         * context of one HCP must never return data belonging to the other HCP.
         */
        // Test implementation
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Organization

#### Backend Tests

**Unit Tests** (`tests/unit/`):
```
tests/unit/
├── test_auth.py                    # Authentication service tests
├── test_medicine_search.py         # Medicine search tests
├── test_critical_interactions.py   # Critical interaction checker tests
├── test_database_interactions.py   # Database interaction lookup tests
├── test_web_agent.py              # Web agent service tests
├── test_patient_service.py        # Patient management tests
├── test_prescription_service.py   # Prescription management tests
├── test_pdf_generation.py         # PDF generation tests
└── test_hcp_service.py            # HCP management tests
```

**Property-Based Tests** (`tests/properties/`):
```
tests/properties/
├── test_safety_properties.py      # Properties 1, 6-21, 43-45
├── test_search_properties.py      # Properties 2-5
├── test_access_control_properties.py  # Properties 22-28
├── test_data_properties.py        # Properties 29-42
└── test_helpers.py                # Generators for random data
```

**Integration Tests** (`tests/integration/`):
```
tests/integration/
├── test_api_endpoints.py          # End-to-end API tests
├── test_safety_pipeline.py        # Full safety engine pipeline tests
└── test_multi_tenant.py           # Multi-tenant isolation tests
```

#### Frontend Tests

**Unit Tests** (`src/__tests__/unit/`):
```
src/__tests__/unit/
├── components/
│   ├── LoginForm.test.tsx
│   ├── PatientForm.test.tsx
│   ├── MedicineSearch.test.tsx
│   ├── SafetyAlertsPanel.test.tsx
│   └── PDFViewer.test.tsx
├── hooks/
│   ├── useAuth.test.ts
│   ├── usePatients.test.ts
│   └── usePrescriptions.test.ts
└── utils/
    ├── api.test.ts
    └── validation.test.ts
```

**Property-Based Tests** (`src/__tests__/properties/`):
```
src/__tests__/properties/
├── search.properties.test.ts      # Search behavior properties
├── ui.properties.test.ts          # UI interaction properties
└── generators.ts                  # Random data generators
```

**Integration Tests** (`src/__tests__/integration/`):
```
src/__tests__/integration/
├── prescription-workflow.test.tsx  # Full prescription creation flow
├── patient-management.test.tsx     # Patient CRUD operations
└── safety-alerts.test.tsx          # Safety alert display and interaction
```

### Test Data Generators

**Python Generators** (for property-based tests):
```python
import hypothesis.strategies as st
from datetime import date, timedelta

# Generate random patients
@st.composite
def patient_strategy(draw):
    return Patient(
        name=draw(st.text(min_size=1, max_size=100)),
        age=draw(st.integers(min_value=0, max_value=120)),
        gender=draw(st.sampled_from(['Male', 'Female', 'Other'])),
        allergies=draw(st.lists(st.text(min_size=1), max_size=10)),
        conditions=draw(st.lists(st.text(min_size=1), max_size=10))
    )

# Generate random medicines
@st.composite
def medicine_strategy(draw):
    num_ingredients = draw(st.integers(min_value=1, max_value=5))
    return Medicine(
        name=draw(st.text(min_size=1, max_size=100)),
        manufacturer=draw(st.text(min_size=1, max_size=100)),
        price=draw(st.floats(min_value=1.0, max_value=10000.0)),
        ingredients=draw(st.lists(ingredient_strategy(), min_size=num_ingredients, max_size=num_ingredients))
    )

# Generate random prescriptions
@st.composite
def prescription_strategy(draw):
    num_items = draw(st.integers(min_value=0, max_value=20))
    return Prescription(
        patient=draw(patient_strategy()),
        items=draw(st.lists(prescription_item_strategy(), min_size=num_items, max_size=num_items))
    )
```

**TypeScript Generators** (for property-based tests):
```typescript
import fc from 'fast-check';

// Generate random patients
const patientArbitrary = fc.record({
  name: fc.string({ minLength: 1, maxLength: 100 }),
  age: fc.integer({ min: 0, max: 120 }),
  gender: fc.constantFrom('Male', 'Female', 'Other'),
  allergies: fc.array(fc.string({ minLength: 1 }), { maxLength: 10 }),
  conditions: fc.array(fc.string({ minLength: 1 }), { maxLength: 10 })
});

// Generate random medicines
const medicineArbitrary = fc.record({
  name: fc.string({ minLength: 1, maxLength: 100 }),
  manufacturer: fc.string({ minLength: 1, maxLength: 100 }),
  price: fc.float({ min: 1.0, max: 10000.0 }),
  ingredients: fc.array(ingredientArbitrary, { minLength: 1, maxLength: 5 })
});

// Generate random prescriptions
const prescriptionArbitrary = fc.record({
  patient: patientArbitrary,
  items: fc.array(prescriptionItemArbitrary, { maxLength: 20 })
});
```

### Coverage Goals

**Backend**:
- Unit test coverage: >80% line coverage
- Property test coverage: All 45 properties implemented
- Integration test coverage: All API endpoints tested

**Frontend**:
- Unit test coverage: >75% line coverage
- Property test coverage: UI interaction properties
- Integration test coverage: Critical user workflows

### Continuous Integration

**Test Execution**:
- Run all unit tests on every commit
- Run property-based tests on every pull request
- Run integration tests before deployment
- Generate coverage reports automatically

**Test Performance**:
- Unit tests: <30 seconds total
- Property-based tests: <5 minutes total (100 iterations each)
- Integration tests: <10 minutes total

### Critical Test Scenarios

**Must-Test Scenarios** (Unit Tests):
1. Sildenafil + Nitroglycerin → CONTRAINDICATED alert
2. MAOI + SSRI → CONTRAINDICATED alert
3. Patient allergic to penicillin prescribed amoxicillin → CONTRAINDICATED alert
4. Same ingredient in 3 different medicines → Duplicate therapy alert
5. Cumulative paracetamol dose exceeding 4000mg/day → High severity alert
6. Methotrexate prescribed daily instead of weekly → Timing alert
7. Doctor from HCP A cannot access patients from HCP B
8. Expired JWT token rejected by API
9. Prescription item denormalized data unchanged after medicine update
10. PDF generation includes all required elements

**Must-Test Properties** (Property-Based Tests):
- Property 1: Critical interaction detection (most important)
- Property 10: Allergy detection completeness
- Property 11: Duplicate therapy detection
- Property 22: Multi-tenant data isolation
- Property 34: Medicine data denormalization
- Property 43: Ingredient pair exhaustive checking

