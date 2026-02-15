# Design Document: AI Healthcare Platform

## Overview

The AI Healthcare Platform is a cloud-native, microservices-based healthcare management system built on AWS infrastructure. The platform provides separate web portals for patients and hospital administrators, leveraging AI services for intelligent document processing, barcode/QR code scanning, and automated content generation. The system is designed for high availability, automatic scaling, and compliance with healthcare data security requirements.

The architecture follows a modern cloud-native approach with:
- Frontend applications served via S3 and CloudFront for global distribution
- Containerized microservices running on Amazon EKS with auto-scaling
- AI services (Rekognition, Comprehend, Bedrock) for intelligent processing
- Real-time analytics dashboard for operational insights
- Comprehensive security with IAM, encryption, and audit logging

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        PatientPortal[Patient Portal<br/>S3 + CloudFront]
        AdminPortal[Admin Portal<br/>S3 + CloudFront]
    end
    
    subgraph "API Gateway Layer"
        APIGateway[API Gateway<br/>Rate Limiting & Auth]
    end
    
    subgraph "EKS Cluster - Microservices"
        PatientSvc[Patient Service<br/>HPA Enabled]
        PharmacySvc[Pharmacy Service<br/>HPA Enabled]
        ScanningSvc[Scanning Service<br/>HPA Enabled]
        AISvc[AI Service<br/>HPA Enabled]
        AnalyticsSvc[Analytics Service<br/>HPA Enabled]
    end
    
    subgraph "AI Services"
        Rekognition[Amazon Rekognition<br/>Barcode/QR Scanning]
        Comprehend[Amazon Comprehend<br/>Medical Entity Extraction]
        Bedrock[Amazon Bedrock<br/>Content Generation]
    end
    
    subgraph "Data Layer"
        RDS[(RDS PostgreSQL<br/>Patient & Pharmacy Data)]
        S3Data[S3 Buckets<br/>Documents & Analytics]
        ElastiCache[ElastiCache Redis<br/>Session & Cache]
    end
    
    subgraph "Monitoring & Security"
        CloudWatch[CloudWatch<br/>Logs & Metrics]
        IAM[IAM<br/>Access Control]
        KMS[KMS<br/>Encryption Keys]
    end
    
    PatientPortal --> APIGateway
    AdminPortal --> APIGateway
    APIGateway --> PatientSvc
    APIGateway --> PharmacySvc
    APIGateway --> ScanningSvc
    APIGateway --> AISvc
    APIGateway --> AnalyticsSvc
    
    ScanningSvc --> Rekognition
    AISvc --> Comprehend
    AISvc --> Bedrock
    
    PatientSvc --> RDS
    PharmacySvc --> RDS
    AnalyticsSvc --> S3Data
    
    PatientSvc --> ElastiCache
    PharmacySvc --> ElastiCache
    
    PatientSvc --> CloudWatch
    PharmacySvc --> CloudWatch
    ScanningSvc --> CloudWatch
    AISvc --> CloudWatch
    AnalyticsSvc --> CloudWatch
```

### Deployment Architecture

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "CloudFront Distribution"
            CF[CloudFront CDN]
        end
        
        subgraph "S3 Buckets"
            S3Frontend[Frontend Assets]
            S3Docs[Medical Documents]
            S3Analytics[Analytics Data]
        end
        
        subgraph "VPC"
            subgraph "Public Subnets"
                ALB[Application Load Balancer]
            end
            
            subgraph "Private Subnets - EKS"
                EKS[EKS Control Plane]
                NodeGroup1[Node Group 1<br/>Karpenter Managed]
                NodeGroup2[Node Group 2<br/>Karpenter Managed]
            end
            
            subgraph "Private Subnets - Data"
                RDS[(RDS Multi-AZ)]
                Redis[ElastiCache Redis]
            end
        end
    end
    
    CF --> S3Frontend
    CF --> ALB
    ALB --> EKS
    EKS --> NodeGroup1
    EKS --> NodeGroup2
    NodeGroup1 --> RDS
    NodeGroup1 --> Redis
    NodeGroup2 --> RDS
    NodeGroup2 --> Redis
```

## Components and Interfaces

### 1. Frontend Applications

#### Patient Portal
- **Technology**: React/TypeScript SPA
- **Hosting**: S3 + CloudFront
- **Key Features**:
  - Authentication and session management
  - Medical records viewer
  - Prescription history
  - QR/Barcode scanner integration (using device camera)
  - AI-generated instruction viewer

**Interface**:
```typescript
interface PatientPortalAPI {
  // Authentication
  login(credentials: Credentials): Promise<AuthToken>
  logout(token: AuthToken): Promise<void>
  
  // Patient data
  getPatientRecords(patientId: string): Promise<MedicalRecord[]>
  getPrescriptions(patientId: string): Promise<Prescription[]>
  
  // Scanning
  scanPatientID(imageData: Blob): Promise<PatientInfo>
  scanMedicineID(imageData: Blob): Promise<MedicineInfo>
}
```

#### Admin Portal
- **Technology**: React/TypeScript SPA
- **Hosting**: S3 + CloudFront
- **Key Features**:
  - Administrative dashboard
  - Real-time analytics visualization
  - Report generation and export
  - Medicine inventory management
  - Patient activity monitoring

**Interface**:
```typescript
interface AdminPortalAPI {
  // Authentication
  login(credentials: AdminCredentials): Promise<AuthToken>
  
  // Analytics
  getDashboardMetrics(timeRange: TimeRange): Promise<DashboardMetrics>
  getPatientVisits(filters: VisitFilters): Promise<VisitData[]>
  getMedicineUsage(filters: UsageFilters): Promise<UsageData[]>
  
  // Reports
  exportReport(reportType: ReportType, format: 'CSV' | 'PDF'): Promise<Blob>
  
  // Inventory
  getMedicineInventory(): Promise<InventoryItem[]>
  updateInventory(medicineId: string, quantity: number): Promise<void>
}
```

### 2. API Gateway

- **Service**: AWS API Gateway (REST API)
- **Responsibilities**:
  - Request routing to microservices
  - Authentication and authorization
  - Rate limiting (1000 req/min per user)
  - Request/response transformation
  - CORS handling

**Configuration**:
```yaml
RateLimiting:
  BurstLimit: 2000
  RateLimit: 1000  # requests per minute per user
  
Authentication:
  Type: JWT
  Issuer: Cognito User Pool
  
Endpoints:
  - /api/v1/patients/*
  - /api/v1/pharmacy/*
  - /api/v1/scanning/*
  - /api/v1/ai/*
  - /api/v1/analytics/*
```

### 3. Microservices

#### Patient Service
- **Technology**: Node.js/TypeScript with Express
- **Database**: PostgreSQL (RDS)
- **Cache**: Redis (ElastiCache)
- **Responsibilities**:
  - Patient registration and profile management
  - Medical records CRUD operations
  - Access control and audit logging
  - Data encryption/decryption

**API Interface**:
```typescript
interface PatientService {
  // Patient management
  createPatient(data: PatientData): Promise<Patient>
  getPatient(patientId: string): Promise<Patient>
  updatePatient(patientId: string, data: Partial<PatientData>): Promise<Patient>
  
  // Medical records
  getMedicalRecords(patientId: string): Promise<MedicalRecord[]>
  addMedicalRecord(patientId: string, record: MedicalRecord): Promise<void>
  
  // Audit
  logAccess(patientId: string, userId: string, action: string): Promise<void>
}
```

**Data Model**:
```typescript
interface Patient {
  patientId: string
  firstName: string
  lastName: string
  dateOfBirth: Date
  contactInfo: ContactInfo
  insuranceInfo: InsuranceInfo
  encryptedSSN: string
  createdAt: Date
  updatedAt: Date
}

interface MedicalRecord {
  recordId: string
  patientId: string
  recordType: 'diagnosis' | 'prescription' | 'lab_result' | 'visit_note'
  content: Record<string, any>
  providerId: string
  createdAt: Date
  documentUrl?: string
}
```

#### Pharmacy Service
- **Technology**: Node.js/TypeScript with Express
- **Database**: PostgreSQL (RDS)
- **Cache**: Redis (ElastiCache)
- **Responsibilities**:
  - Medicine inventory management
  - Prescription management
  - Stock level monitoring and alerts
  - Transaction history

**API Interface**:
```typescript
interface PharmacyService {
  // Inventory management
  getMedicine(medicineId: string): Promise<Medicine>
  updateInventory(medicineId: string, quantity: number, reason: string): Promise<void>
  getInventoryLevels(): Promise<InventoryLevel[]>
  
  // Prescriptions
  createPrescription(prescription: Prescription): Promise<Prescription>
  fillPrescription(prescriptionId: string): Promise<void>
  getPrescriptionHistory(patientId: string): Promise<Prescription[]>
  
  // Alerts
  checkLowStock(): Promise<LowStockAlert[]>
}
```

**Data Model**:
```typescript
interface Medicine {
  medicineId: string
  name: string
  genericName: string
  manufacturer: string
  dosageForm: string
  strength: string
  currentStock: number
  minStockThreshold: number
  unitPrice: number
}

interface Prescription {
  prescriptionId: string
  patientId: string
  medicineId: string
  dosage: string
  frequency: string
  duration: string
  instructions: string
  aiGeneratedInstructions?: string
  prescribedBy: string
  prescribedAt: Date
  filledAt?: Date
  status: 'pending' | 'filled' | 'cancelled'
}
```

#### Scanning Service
- **Technology**: Python with FastAPI
- **AI Integration**: Amazon Rekognition
- **Responsibilities**:
  - QR code and barcode detection and decoding
  - Image preprocessing
  - Integration with Rekognition API
  - Result validation and formatting

**API Interface**:
```python
from typing import Union
from pydantic import BaseModel

class ScanRequest(BaseModel):
    image_data: bytes
    scan_type: str  # 'patient_id' or 'medicine_id'

class ScanResult(BaseModel):
    success: bool
    decoded_value: str
    confidence: float
    scan_type: str
    error_message: Optional[str]

class ScanningService:
    async def scan_code(self, request: ScanRequest) -> ScanResult:
        """Scan and decode QR/barcode from image"""
        pass
    
    async def validate_patient_id(self, patient_id: str) -> bool:
        """Validate decoded patient ID format"""
        pass
    
    async def validate_medicine_id(self, medicine_id: str) -> bool:
        """Validate decoded medicine ID format"""
        pass
```

#### AI Service
- **Technology**: Python with FastAPI
- **AI Integration**: Amazon Comprehend Medical, Amazon Bedrock
- **Responsibilities**:
  - Medical document processing
  - Entity extraction from medical text
  - AI-generated summaries and instructions
  - Content validation and formatting

**API Interface**:
```python
from typing import List, Dict
from pydantic import BaseModel

class DocumentExtractionRequest(BaseModel):
    document_url: str
    document_type: str

class ExtractedEntities(BaseModel):
    medications: List[Dict[str, any]]
    conditions: List[Dict[str, any]]
    dosages: List[Dict[str, any]]
    dates: List[Dict[str, any]]
    confidence_scores: Dict[str, float]

class SummaryRequest(BaseModel):
    prescription_id: str
    medicine_name: str
    dosage: str
    frequency: str
    duration: str

class GeneratedContent(BaseModel):
    summary: str
    instructions: List[str]
    precautions: List[str]
    reading_level: str

class AIService:
    async def extract_medical_info(
        self, request: DocumentExtractionRequest
    ) -> ExtractedEntities:
        """Extract medical entities using Comprehend Medical"""
        pass
    
    async def generate_patient_instructions(
        self, request: SummaryRequest
    ) -> GeneratedContent:
        """Generate patient-friendly instructions using Bedrock"""
        pass
```

#### Analytics Service
- **Technology**: Python with FastAPI
- **Storage**: S3 for raw data, aggregated metrics in PostgreSQL
- **Responsibilities**:
  - Real-time metrics aggregation
  - Historical data analysis
  - Dashboard data preparation
  - Report generation

**API Interface**:
```python
from datetime import datetime
from typing import List
from pydantic import BaseModel

class TimeRange(BaseModel):
    start_date: datetime
    end_date: datetime

class DashboardMetrics(BaseModel):
    current_patient_visits: int
    total_prescriptions_today: int
    medicine_usage_top_10: List[Dict[str, any]]
    low_stock_alerts: int
    average_wait_time: float

class AnalyticsService:
    async def get_dashboard_metrics(
        self, time_range: TimeRange
    ) -> DashboardMetrics:
        """Get real-time dashboard metrics"""
        pass
    
    async def get_patient_visit_trends(
        self, time_range: TimeRange
    ) -> List[Dict[str, any]]:
        """Get patient visit trends over time"""
        pass
    
    async def generate_report(
        self, report_type: str, time_range: TimeRange, format: str
    ) -> bytes:
        """Generate and return report file"""
        pass
```

### 4. Data Layer

#### PostgreSQL Database (RDS)

**Schema Design**:

```sql
-- Patients table
CREATE TABLE patients (
    patient_id VARCHAR(50) PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    date_of_birth DATE NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(20),
    encrypted_ssn TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Medical records table
CREATE TABLE medical_records (
    record_id VARCHAR(50) PRIMARY KEY,
    patient_id VARCHAR(50) REFERENCES patients(patient_id),
    record_type VARCHAR(50) NOT NULL,
    content JSONB NOT NULL,
    provider_id VARCHAR(50),
    document_url TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_patient_records (patient_id, created_at)
);

-- Medicines table
CREATE TABLE medicines (
    medicine_id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    generic_name VARCHAR(255),
    manufacturer VARCHAR(255),
    dosage_form VARCHAR(100),
    strength VARCHAR(100),
    current_stock INTEGER NOT NULL DEFAULT 0,
    min_stock_threshold INTEGER NOT NULL DEFAULT 10,
    unit_price DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Prescriptions table
CREATE TABLE prescriptions (
    prescription_id VARCHAR(50) PRIMARY KEY,
    patient_id VARCHAR(50) REFERENCES patients(patient_id),
    medicine_id VARCHAR(50) REFERENCES medicines(medicine_id),
    dosage VARCHAR(100) NOT NULL,
    frequency VARCHAR(100) NOT NULL,
    duration VARCHAR(100) NOT NULL,
    instructions TEXT,
    ai_generated_instructions TEXT,
    prescribed_by VARCHAR(50) NOT NULL,
    prescribed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    filled_at TIMESTAMP,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    INDEX idx_patient_prescriptions (patient_id, prescribed_at),
    INDEX idx_medicine_prescriptions (medicine_id, prescribed_at)
);

-- Inventory transactions table
CREATE TABLE inventory_transactions (
    transaction_id VARCHAR(50) PRIMARY KEY,
    medicine_id VARCHAR(50) REFERENCES medicines(medicine_id),
    quantity_change INTEGER NOT NULL,
    reason VARCHAR(255) NOT NULL,
    performed_by VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_medicine_transactions (medicine_id, created_at)
);

-- Audit logs table
CREATE TABLE audit_logs (
    log_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id VARCHAR(50) NOT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_logs (user_id, created_at),
    INDEX idx_resource_logs (resource_type, resource_id, created_at)
);
```

#### Redis Cache (ElastiCache)

**Caching Strategy**:
- Session data: TTL 30 minutes
- Patient records: TTL 5 minutes
- Medicine inventory: TTL 1 minute
- Dashboard metrics: TTL 10 seconds

```typescript
interface CacheStrategy {
  sessions: {
    key: `session:${userId}`
    ttl: 1800  // 30 minutes
  }
  patientRecords: {
    key: `patient:${patientId}:records`
    ttl: 300  // 5 minutes
  }
  inventory: {
    key: `medicine:${medicineId}:stock`
    ttl: 60  // 1 minute
  }
  dashboardMetrics: {
    key: `dashboard:metrics:${timestamp}`
    ttl: 10  // 10 seconds
  }
}
```

#### S3 Buckets

**Bucket Structure**:
```
healthcare-platform-frontend/
  ├── patient-portal/
  │   ├── index.html
  │   ├── static/
  │   └── assets/
  └── admin-portal/
      ├── index.html
      ├── static/
      └── assets/

healthcare-platform-documents/
  ├── medical-records/
  │   └── {patient_id}/
  │       └── {record_id}.pdf
  └── prescriptions/
      └── {prescription_id}.pdf

healthcare-platform-analytics/
  ├── raw-events/
  │   └── year={yyyy}/month={mm}/day={dd}/
  └── aggregated-metrics/
      └── year={yyyy}/month={mm}/
```

**Lifecycle Policies**:
- Medical documents: Standard → IA (90 days) → Glacier (1 year)
- Analytics raw events: Standard → IA (30 days) → Glacier (90 days)
- Audit logs: Standard → Glacier (90 days), retain 7 years

## Data Models

### Core Domain Models

```typescript
// Patient domain
interface Patient {
  patientId: string
  personalInfo: PersonalInfo
  contactInfo: ContactInfo
  insuranceInfo: InsuranceInfo
  medicalHistory: MedicalHistory
  metadata: EntityMetadata
}

interface PersonalInfo {
  firstName: string
  lastName: string
  dateOfBirth: Date
  gender: 'M' | 'F' | 'O'
  encryptedSSN: string
}

interface ContactInfo {
  email: string
  phone: string
  address: Address
}

interface Address {
  street: string
  city: string
  state: string
  zipCode: string
  country: string
}

interface InsuranceInfo {
  provider: string
  policyNumber: string
  groupNumber: string
  effectiveDate: Date
  expirationDate: Date
}

interface MedicalHistory {
  allergies: string[]
  chronicConditions: string[]
  previousSurgeries: Surgery[]
  familyHistory: string[]
}

// Pharmacy domain
interface Medicine {
  medicineId: string
  name: string
  genericName: string
  manufacturer: string
  dosageForm: DosageForm
  strength: string
  inventory: InventoryInfo
  pricing: PricingInfo
  metadata: EntityMetadata
}

type DosageForm = 'tablet' | 'capsule' | 'liquid' | 'injection' | 'topical' | 'inhaler'

interface InventoryInfo {
  currentStock: number
  minThreshold: number
  maxCapacity: number
  reorderPoint: number
  lastRestocked: Date
}

interface PricingInfo {
  unitPrice: number
  wholesalePrice: number
  currency: string
}

interface Prescription {
  prescriptionId: string
  patientId: string
  medicineId: string
  dosageInfo: DosageInfo
  instructions: InstructionSet
  prescriber: PrescriberInfo
  status: PrescriptionStatus
  metadata: EntityMetadata
}

interface DosageInfo {
  dosage: string
  frequency: string
  duration: string
  route: string
}

interface InstructionSet {
  originalInstructions: string
  aiGeneratedInstructions: string
  precautions: string[]
  sideEffects: string[]
}

interface PrescriberInfo {
  providerId: string
  name: string
  specialty: string
  licenseNumber: string
}

type PrescriptionStatus = 'pending' | 'approved' | 'filled' | 'cancelled' | 'expired'

// Analytics domain
interface DashboardMetrics {
  timestamp: Date
  patientMetrics: PatientMetrics
  pharmacyMetrics: PharmacyMetrics
  systemMetrics: SystemMetrics
}

interface PatientMetrics {
  currentVisits: number
  totalVisitsToday: number
  averageWaitTime: number
  newRegistrations: number
}

interface PharmacyMetrics {
  prescriptionsFilled: number
  lowStockItems: number
  topMedicines: MedicineUsage[]
  inventoryValue: number
}

interface MedicineUsage {
  medicineId: string
  medicineName: string
  quantityDispensed: number
  revenue: number
}

interface SystemMetrics {
  apiLatency: LatencyMetrics
  errorRate: number
  activeUsers: number
  cacheHitRate: number
}

// Common metadata
interface EntityMetadata {
  createdAt: Date
  updatedAt: Date
  createdBy: string
  updatedBy: string
  version: number
}
```

### AI Service Models

```typescript
// Medical entity extraction
interface ExtractedMedicalEntities {
  medications: MedicationEntity[]
  conditions: ConditionEntity[]
  dosages: DosageEntity[]
  dates: DateEntity[]
  procedures: ProcedureEntity[]
  testResults: TestResultEntity[]
}

interface MedicationEntity {
  text: string
  category: 'MEDICATION'
  type: 'GENERIC_NAME' | 'BRAND_NAME'
  score: number
  beginOffset: number
  endOffset: number
  attributes: MedicationAttribute[]
}

interface MedicationAttribute {
  type: 'DOSAGE' | 'FREQUENCY' | 'DURATION' | 'ROUTE_OR_MODE' | 'STRENGTH'
  score: number
  relationshipScore: number
  text: string
}

// AI-generated content
interface GeneratedInstructions {
  summary: string
  detailedInstructions: Instruction[]
  precautions: string[]
  sideEffects: string[]
  interactions: string[]
  readingLevel: number
  generatedAt: Date
  modelVersion: string
}

interface Instruction {
  step: number
  text: string
  timing: string
  importance: 'critical' | 'important' | 'optional'
}
```

### Scanning Models

```typescript
interface ScanResult {
  success: boolean
  scanType: 'patient_id' | 'medicine_id' | 'prescription_id'
  decodedValue: string
  confidence: number
  barcodeFormat: BarcodeFormat
  timestamp: Date
  errorMessage?: string
}

type BarcodeFormat = 'QR_CODE' | 'CODE_128' | 'EAN_13' | 'DATA_MATRIX' | 'PDF_417'

interface PatientIDScan {
  patientId: string
  scanResult: ScanResult
  patientInfo: Patient
}

interface MedicineIDScan {
  medicineId: string
  scanResult: ScanResult
  medicineInfo: Medicine
}
```

