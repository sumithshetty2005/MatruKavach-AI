<div align="center">

# MatruKavach AI

### Clinical-Grade Maternal Health Intelligence & Multi-Agent Operations Research Ecosystem

**An autonomous clinical decision-support and emergency referral routing platform engineered to eliminate preventable maternal mortality across rural and underserved populations.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-matru--kavach--ai.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://matru-kavach-ai.vercel.app)
[![Core Stack](https://img.shields.io/badge/Core_Stack-Next.js_14_%7C_FastAPI_%7C_LangGraph_%7C_OR--Tools-0052CC?style=flat-square)](https://github.com/sumithshetty2005/MatruKavach-AI)
[![Observability](https://img.shields.io/badge/Observability-Arize_Phoenix_OTel-FF6B6B?style=flat-square&logo=opentelemetry&logoColor=white)](https://phoenix.arize.com/)
[![HL7 FHIR | LOINC](https://img.shields.io/badge/HL7_FHIR-LOINC_Standards-0D9488?style=flat-square)](https://loinc.org)

<br/>

[![01 Clinical Thesis](https://img.shields.io/badge/01-Clinical_Thesis-1E293B?style=flat-square)](#problem-statement--clinical-context)
[![02 UI Showcase](https://img.shields.io/badge/02-UI_Showcase-1E293B?style=flat-square)](#product-interface-showcase)
[![03 System HLD](https://img.shields.io/badge/03-System_HLD-1E293B?style=flat-square)](#high-level-design-hld)
[![04 System LLD](https://img.shields.io/badge/04-System_LLD-1E293B?style=flat-square)](#low-level-design-lld)
[![05 Math Models](https://img.shields.io/badge/05-Math_Models-1E293B?style=flat-square)](#clinical-decision-support--mathematical-formulations)
[![06 Security](https://img.shields.io/badge/06-Security-1E293B?style=flat-square)](#security-interoperability--clinical-privacy)
[![07 Quick Start](https://img.shields.io/badge/07-Quick_Start-1E293B?style=flat-square)](#local-environment-setup--deployment-guide)

</div>

> [!IMPORTANT]
> **Clinical Decision-Support Scope & Diagnostic Disclaimer:** MatruKavach AI is engineered strictly as an auxiliary clinical decision-support system (CDSS) and emergency referral routing platform for Accredited Social Health Activist (ASHA) workers, auxiliary nurse midwives (ANMs), and medical officers. It performs deterministic risk stratification, longitudinal vital trend tracking, environmental exposure modeling, and visit schedule optimization. It does not issue autonomous medical diagnoses or prescribe therapeutic regimens without licensed clinician review and confirmation.

---

## Problem Statement & Clinical Context

Preventable maternal mortality remains an intractable public health challenge across rural and peri-urban India. Despite national institutional delivery initiatives such as Janani Suraksha Yojana (JSY), thousands of expectant mothers succumb annually to acute obstetric complications. Forensic public health audits isolate **three structural bottlenecks** across the continuum of care:

1. **Undetected Longitudinal Deterioration**: Preeclampsia, severe gestational anemia, and gestational diabetes develop progressively. In rural sub-centers, routine clinical visits occur weeks apart. Subtle physiological warning signs—such as incremental diastolic blood pressure drift or gradual hemoglobin depletion—go unobserved until they trigger eclamptic seizures, premature labor, or severe postpartum hemorrhage.
2. **Linguistic, Literacy & Digital Exclusion**: Expectant mothers across Indian health blocks communicate in regional Indic languages (Hindi, Marathi, Kannada, Telugu, Tamil, Bengali). The majority cannot navigate complex smartphone portals or type written symptom descriptions. Frontline communication requires a zero-friction, voice-first medium accessible over basic mobile connectivity without mandatory app installations.
3. **Cognitive Overload & Unprioritized Frontline Dispatch**: An individual ASHA worker manages 1,000 to 1,500 citizens with manual paper registers and unweighted visitation patterns. Without spatial operations research and algorithmic triage, health workers cannot dynamically route daily visits toward emergent, high-risk mothers over geographically adjacent stable routine checkups.

> **Clinical Systems Thesis:** Reducing maternal mortality requires transforming passive health records into an active, event-driven loop—uniting voice-first Indic symptom intake, deterministic physiological safety guards, real-time planetary meteorological compounding, and combinatorial logistics optimization to guarantee that the highest-risk mother receives care first.

---

## Product Interface Showcase

<p align="center">
  <img src="docs/screenshots/landing-hero.png" alt="Public Maternal Health Gateway" width="100%" />
  <br />
  <em><b>Public Maternal Health Gateway:</b> High-accessibility public health landing portal featuring 7-language Indic localization, patient onboarding, and authenticated role access across ASHA, Doctor, and Administrative workspaces.</em>
</p>

<br />

<p>
  <img align="left" width="54%" src="docs/screenshots/asha-maternal-dashboard.png" alt="ASHA Frontline Clinical Triage & Profile" />
  <h3>ASHA Frontline Clinical Triage & Surveillance</h3>
  <ul>
    <li><b>Maternal Case Monitoring:</b> Active patient surveillance records (<a href="file:///c:/Users/user/OneDrive/Desktop/MatruKavach AI/frontend/app/asha/mother/[id]/page.tsx"><code>/asha/mother/[id]</code></a>) with gestational age tracking, location tagging, and status indicators.</li>
    <li><b>Historical Risk Timeline:</b> Chronological assessment logs displaying AI composite risk scores (1–10) with level categorization (<code>LOW</code>, <code>MODERATE</code>, <code>HIGH</code>, <code>CRITICAL</code>).</li>
    <li><b>Longitudinal Baseline Integration:</b> Direct synchronization with HL7 FHIR baseline hemoglobin and blood pressure observations to monitor physiological drift.</li>
    <li><b>Frontline Consultation Journal:</b> Real-time logging of field observations, dietary guidance, and instant emergency escalation notifications.</li>
  </ul>
</p>

<br clear="both"/>

---

<p>
  <img align="right" width="54%" src="docs/screenshots/doctor-consultation-qr.png" alt="Doctor Consultation Hub & Secure QR Share" />
  <h3>Doctor Clinical Consultation & Inter-Facility Transfer</h3>
  <ul>
    <li><b>Clinical Anomaly Auditing:</b> Deep inspection of vital metrics, flagged pathologies (<code>Hypertension Level 1</code>, <code>Preeclampsia Risk</code>, <code>Severe Anemia</code>), and environmental compounding stressors.</li>
    <li><b>Prescription & Care Plan Authoring:</b> Clinical workspace for diagnostic observations, therapeutic medication regimens (Rx), and contextual nutrition protocols automatically dispatched to patient channels.</li>
    <li><b>Time-Delimited Cryptographic QR Sharing:</b> Generates 24-hour cryptographically signed HS256 JWT tokens encoded into vector QR codes (<a href="file:///c:/Users/user/OneDrive/Desktop/MatruKavach AI/backend/routers/share.py"><code>share.py</code></a>) for PII-free inter-facility referral handoffs.</li>
    <li><b>Zero-PII Referral Decryption:</b> Inter-hospital scanning workflow dynamically authenticating authorized medical officers before presenting decrypted vital histories.</li>
  </ul>
</p>

<br clear="both"/>

---

<p>
  <img align="left" width="54%" src="docs/screenshots/admin-orchestrator.png" alt="Admin Multi-Agent Orchestrator" />
  <h3>Admin Multi-Agent Command & Operations Research</h3>
  <ul>
    <li><b>Population Health Telemetry:</b> Executive command center monitoring total registered mothers, active medical officers, frontline ASHA workers, and critical emergency caseloads.</li>
    <li><b>Dynamic Care-Team Reallocation:</b> Instant, zero-latency assignment matrix pairing frontline health workers and supervising physicians with high-risk expectant mothers.</li>
    <li><b>ASHA Shift Progress Tracking:</b> Operational oversight tracking completed, in-progress, and pending home visits synthesized via the Google OR-Tools VRP routing solver.</li>
    <li><b>Epidemiological Caseload Curves:</b> Real-time population risk stratification tracking across Low, Moderate, High, and Critical cohorts to allocate emergency clinical resources proactively.</li>
  </ul>
</p>

<br clear="both"/>

---

## High-Level Design (HLD)

The MatruKavach AI ecosystem operates across five distributed architectural tiers: Frontline Ingestion Channels, Frontend Edge Tier, Application & Orchestration Tier, External AI & Standards Gateways, and Persistence & Observability Plane.

```mermaid
flowchart LR
    %% High-Level Distributed Architecture
    subgraph CHANNELS["1. Frontline Ingestion Channels"]
        direction TB
        TG["Multilingual Telegram Bot<br/><i>(telegram_bot.py / telegram_poller.py)</i><br/>Voice Notes (.oga) & 7 Indic Languages"]
        PWA["ASHA Mobile PWA<br/><i>(/asha)</i><br/>Vitals Intake & Shift Routing"]
        DOC["Doctor Consultation Hub<br/><i>(/doctor)</i><br/>EHR Review, Rx & QR Referral"]
        ADM["Admin Orchestration Portal<br/><i>(/admin)</i><br/>Caseload Allocation & Telemetry"]
    end

    subgraph FRONTEND["2. Frontend Edge Tier (Next.js 14 on Vercel)"]
        direction TB
        NEXT["Next.js App Router<br/>React 18 & TypeScript"]
        EDGE_AUTH["Edge Middleware<br/><i>(middleware.ts)</i><br/>JWT RBAC Verification"]
        LANG_CTX["LanguageContext<br/>Client-Side Indic Localization"]
        SW["Service Worker<br/><i>(sw.js)</i><br/>Network-First Asset Cache"]
    end

    subgraph BACKEND["3. Application & AI Orchestration Tier (FastAPI)"]
        direction TB
        FASTAPI["FastAPI ASGI Core<br/><i>(main.py)</i><br/>REST Endpoints & Validation"]
        SIO["Socket.IO ASGI Server<br/><i>(socket_instance.py)</i><br/>Sub-Second RED Alerts & Chat"]
        FAST_PATH["Deterministic Fast-Path<br/>Keyword Interceptor<br/><i>Sub-2s Direct Alert Bypass</i>"]
        QUEUE["Resilient Queue Engine<br/><i>(queue_engine.py)</i><br/>Redis / EmbeddedQueueRegistry"]
        LANGGRAPH["LangGraph Multi-Agent Engine<br/><i>(agents/graph.py)</i><br/>StateGraph ReAct Loop & MemorySaver"]
        ORTOOLS["Google OR-Tools VRP Solver<br/><i>(routers/dispatch.py)</i><br/>Urgency-Weighted Dispatching"]
    end

    subgraph EXTERNAL["4. External AI & Standards Gateways"]
        direction TB
        SARVAM["Sarvam AI Platform<br/>• saaras:v3 Speech-to-Text<br/>• sarvam-30b Entity Extraction"]
        LLM_GW["Multi-Tier LLM Gateway<br/>1. Groq GPT-OSS-120b<br/>2. Groq Qwen3.6-27b<br/>3. Google Gemini 2.5 Flash"]
        METEO["Open-Meteo & Nominatim<br/>Coordinate Weather, AQI & Geocoding"]
        FHIR_API["HL7 FHIR Interoperability<br/>MockFHIRProvider (LOINC)"]
    end

    subgraph PERSISTENCE["5. Persistence & Observability Plane"]
        direction TB
        NEON[("Neon Cloud PostgreSQL<br/>Serverless SQLModel<br/>AWS EBS AES-256 + SSL/TLS")]
        SQLCIPHER[("SQLite Edge Fallback<br/>SQLCipher AES-256")]
        PHOENIX["Arize Phoenix OTel<br/>OpenInference LangChain Collector<br/>Multi-Agent Distributed Tracing"]
    end

    TG -->|Audio & Webhook| FASTAPI
    PWA & DOC & ADM --> NEXT
    NEXT --> EDGE_AUTH
    EDGE_AUTH --> FASTAPI
    FASTAPI --> SIO
    FASTAPI --> FAST_PATH
    FAST_PATH -->|Emergency Detected| SIO
    FAST_PATH -->|Standard Ingestion| LANGGRAPH
    FASTAPI --> QUEUE
    FASTAPI --> ORTOOLS

    TG -.->|Audio Transcode| SARVAM
    FASTAPI -.->|Voice Form Parsing| SARVAM
    LANGGRAPH -.->|Environmental Query| METEO
    LANGGRAPH -.->|Structured Reasoning| LLM_GW
    FASTAPI -.->|Longitudinal Sync| FHIR_API

    LANGGRAPH -.->|OpenTelemetry Spans| PHOENIX
    FASTAPI --> NEON
    FASTAPI -.->|Local Edge Fallback| SQLCIPHER
    SIO -->|Real-Time Push| PWA & DOC
```

### Core Architectural Decisions (ADRs)

1. **Dual-Path Architecture (Fast-Path Deterministic Guard vs. Slow-Path Agentic ReAct Loop)**: Acute obstetric crises (e.g., active hemorrhage, rupture of membranes, severe preeclamptic headache) cannot tolerate LLM inference latencies or stochastic non-determinism. Inbound payloads are audited by a sub-2-second deterministic keyword interceptor. If positive, the system bypasses AI computation entirely and broadcasts immediate `RED` priority alerts with audible alarms across all connected dashboards via Socket.IO. Progressive, non-acute vitals route into the multi-agent LangGraph pipeline for comprehensive clinical reasoning.
2. **Three-Tier Dynamic LLM Fallback Gateway**: Real-world rural healthcare cannot depend on single-vendor uptime. The inference gateway executes structured Pydantic schema generation (`GuidanceOutput`) targeting Groq `openai/gpt-oss-120b` for high-throughput reasoning, automatically failing over to Groq `qwen/qwen3.6-27b`, and subsequently to Google `gemini-2.5-flash`. If all cloud providers fail, an in-process deterministic clinical rule engine scores the vitals, applies environmental multipliers, and outputs structured flags without interruption.
3. **Human-in-the-Loop (HITL) Checkpoint Safety Boundary**: Artificial intelligence must never dispense unreviewed therapeutic prescriptions in clinical healthcare. The LangGraph multi-agent graph compiles with `MemorySaver` checkpointing, explicitly pausing execution via `interrupt_before=["generate_guidance"]`. The system persists intermediate findings labeled `[PENDING CLINICIAN CONFIRMATION]`. Only when a licensed medical officer reviews the case and submits consultation notes does the thread resume to produce the final patient care plan.
4. **Zero-PII LLM Context Isolation**: Patient privacy is enforced by isolating identity at the API perimeter. Patient phone numbers, full names, and Telegram identifiers never enter the LLM context window. Prompts substitute identity with pseudonymized database IDs and mask clinical references as `[PATIENT_ANONYMOUS]`.

---

## Low-Level Design (LLD)

### 1. LangGraph Multi-Agent State Machine

The multi-agent clinical risk engine is modeled as a cyclic state machine in `backend/agents/graph.py`, managing shared state (`GraphState`) through specialized nodes and conditional edges:

```mermaid
stateDiagram-v2
    [*] --> clinical_agent: VitalsInput Ingestion
    
    state "Clinical Agent (clinical_agent_node)" as clinical_agent {
        direction TB
        Eval_BP: Evaluate Systolic & Diastolic BP
        Eval_Hb: Evaluate Hemoglobin (Anemia)
        Eval_Glucose: Evaluate Random Blood Glucose
        Eval_BP --> Eval_Hb
        Eval_Hb --> Eval_Glucose
    }
    
    clinical_agent --> geospatial_agent: clinical_score & clinical_flags
    
    state "Geospatial Agent (geospatial_agent_node)" as geospatial_agent {
        direction TB
        Fetch_Meteo: Fetch Temperature & Humidity
        Compute_HI: Calculate Rothfusz Heat Index
        Fetch_AQI: Fetch Ambient PM2.5 & PM10
        Fetch_Meteo --> Compute_HI
        Compute_HI --> Fetch_AQI
    }
    
    geospatial_agent --> evaluate_risk: planetary_intelligence & flags
    
    state "Risk Evaluation Node (evaluate_risk_node)" as evaluate_risk {
        direction TB
        EHR_Drift: Cross-Reference Longitudinal FHIR Baselines
        LLM_Synthesis: Multi-Tier Structured Inference
        Rule_Fallback: Local Deterministic Rule Fallback
        EHR_Drift --> LLM_Synthesis
        LLM_Synthesis --> Rule_Fallback: On Rate Limit / Connectivity Fault
    }
    
    state route_risk_level <<choice>>
    evaluate_risk --> route_risk_level: Evaluate final_risk_score & flags
    
    route_risk_level --> emergency_agent: Score >= 7.0 OR Severe Preeclampsia
    route_risk_level --> nutrition_agent: Score < 7.0 (Non-Critical Triage)
    
    state "Emergency Agent (emergency_agent_node)" as emergency_agent {
        Set_Status: escalation_status = EMERGENCY_ALERT_DISPATCHED
        Set_Critical: risk_level = CRITICAL
        Set_Status --> Set_Critical
    }
    
    emergency_agent --> nutrition_agent
    
    state "Nutrition Agent (nutrition_agent_node)" as nutrition_agent {
        Dietary_Plan: Generate Maternal Dietary Recommendations
        Heat_Safety: Generate Extreme Heatwave Hydration Protocols
        Dietary_Plan --> Heat_Safety
    }
    
    nutrition_agent --> HITL_Interrupt: MemorySaver State Checkpoint
    
    state "Human-in-the-Loop Safety Boundary" as HITL_Interrupt {
        direction TB
        Hold_Execution: LangGraph Pauses (interrupt_before)
        Clinician_Review: Doctor Submits Approval / Override Notes
        Hold_Execution --> Clinician_Review
    }
    
    HITL_Interrupt --> generate_guidance: handle_doctor_action() Resumes Thread
    
    state "Guidance Synthesis Node (generate_guidance_node)" as generate_guidance {
        Synthesize: Merge Clinical Findings & Doctor Rx
        Mask_PII: Enforce [PATIENT_ANONYMOUS] Privacy
        Synthesize --> Mask_PII
    }
    
    generate_guidance --> [*]: Emit Final RiskAssessment Record
```

---

### 2. Database Entity-Relationship Diagram (ERD)

The data model is implemented via `SQLModel` (combining SQLAlchemy 2.0 and Pydantic) in `backend/models.py`, mapping maternal health records, shift logistics, consultations, and audit trails:

```mermaid
erDiagram
    DOCTOR ||--o{ MOTHER_PROFILE : "assigned_doctor"
    ASHA_WORKER ||--o{ MOTHER_PROFILE : "assigned_asha"
    ASHA_WORKER ||--o{ SHIFT_SCHEDULE : "undertakes"
    MOTHER_PROFILE ||--o{ SHIFT_SCHEDULE : "receives"
    MOTHER_PROFILE ||--o{ ASSESSMENT_DATA : "records"
    MOTHER_PROFILE ||--o{ RISK_ASSESSMENT : "evaluates"
    MOTHER_PROFILE ||--o{ CHAT_MESSAGE : "sends_receives"
    MOTHER_PROFILE ||--o{ CONSULTATION : "participates_in"
    MOTHER_PROFILE ||--o{ DOCUMENT : "owns"
    ASSESSMENT_DATA ||--|| RISK_ASSESSMENT : "generates"

    DOCTOR {
        string id PK
        string name
        string phone
        string specialization
    }

    ASHA_WORKER {
        string id PK
        string name
        string phone
        string location
        float latitude
        float longitude
    }

    MOTHER_PROFILE {
        string id PK
        string telegram_id
        string name
        string location
        string preferred_lang
        int age
        int gestational_age_weeks
        string phone
        float latitude
        float longitude
        float historical_hb
        string historical_bp
        string assigned_doctor_id FK
        string assigned_asha_id FK
    }

    ASSESSMENT_DATA {
        int id PK
        string mother_id FK
        int systolic_bp
        int diastolic_bp
        float weight_kg
        float hemoglobin
        int glucose
        int heart_rate
        datetime timestamp
    }

    RISK_ASSESSMENT {
        int id PK
        int assessment_data_id FK
        string mother_id FK
        float overall_risk_score
        string risk_level
        string clinical_flags
        string environmental_flags
        string nutrition_advice
        string medication_reminders
        string environmental_impact
        string clinical_justification
        string asha_consultation_note
        datetime timestamp
    }

    CHAT_MESSAGE {
        int id PK
        string mother_id FK
        string sender
        string raw_text
        string translated_text
        boolean is_voice
        string priority
        datetime timestamp
    }

    CONSULTATION {
        int id PK
        string mother_id FK
        int systolic_bp
        int diastolic_bp
        float weight_kg
        int heart_rate
        string health_status
        string observations
        string nutrition_plan
        string medication_plan
        datetime next_consultation_date
        datetime created_at
    }

    DOCUMENT {
        int id PK
        string mother_id FK
        string file_name
        string file_path
        string document_type
        datetime uploaded_at
    }

    SHIFT_SCHEDULE {
        int id PK
        string asha_worker_id FK
        string mother_id FK
        int visit_sequence
        datetime scheduled_date
        string status
        string google_maps_link
        string travel_mode
        float distance_km
        int estimated_service_time_mins
    }

    USER {
        int id PK
        string username UK
        string password_hash
        string role
        string associated_id
    }
```

---

### 3. Component & API Contract Matrix

| Repository File | Primary Class / Function | Method & Route | Responsibility & Behavioral Contract |
| :--- | :--- | :--- | :--- |
| `backend/main.py` | `assess_risk()` | `POST /assess` | Ingests `VitalsInput`, coordinates LangGraph evaluation via `orchestrator.assess_mother()`, persists `AssessmentData` and `RiskAssessment` records. |
| `backend/main.py` | `create_consultation()` | `POST /mother/{id}/consultations` | Clinician prescription authoring; auto-approves pending risk assessments with consultation data. |
| `backend/main.py` | `get_admin_stats()` | `GET /analytics/admin-stats` | Aggregates database counts, ASHA visit progress (`COMPLETED`, `IN_PROGRESS`, `PENDING`), risk distributions, and worker caseloads. |
| `backend/agents/graph.py` | `matrukavach_graph` | Compiled `StateGraph` | Multi-agent execution loop with `MemorySaver` checkpointer interrupted before `generate_guidance`. |
| `backend/agents/graph.py` | `get_llm_model()` | Internal Function | Manages 3-tier LLM gateway (`Groq 120b` $\to$ `Qwen 27b` $\to$ `Gemini 2.5`) with structured Pydantic output validation. |
| `backend/agents/orchestrator.py` | `MatruKavachOrchestrator` | `assess_mother()` | Clears checkpointer thread state, initiates fresh graph traversal, returns intermediate pending risk payload. |
| `backend/agents/orchestrator.py` | `handle_doctor_action()` | Internal Async Function | Injects doctor override notes into thread state and resumes graph execution to compile final guidance. |
| `backend/agents/clinical.py` | `assess_clinical_risk()` | LangChain Tool | Scored evaluation of blood pressure, hemoglobin, glucose, and weight against clinical thresholds. |
| `backend/agents/geospatial.py` | `get_environmental_data()` | LangChain Tool | Interrogates Open-Meteo APIs for real-time temperature, humidity, and $\text{PM}_{2.5}$; computes Rothfusz Heat Index. |
| `backend/agents/nutrition.py` | `generate_nutrition_advice()` | LangChain Tool | Context-aware nutrition synthesis (iron, potassium, low-GI) and extreme heatwave hydration protocols. |
| `backend/routers/dispatch.py` | `optimize_schedule()` | `POST /dispatch/optimize-schedule` | Solves Vehicle Routing Problem (VRP) via Google OR-Tools using distance matrix and soft-priority clinical penalties. |
| `backend/routers/dispatch.py` | `sync_offline_routes()` | `POST /dispatch/sync` | Batched reconciliation of offline visit status edits gathered in low-connectivity rural zones. |
| `backend/routers/voice.py` | `process_voice_form()` | `POST /voice/process` | Two-stage voice intake: converts audio via Sarvam `saaras:v3` STT, extracts schema JSON via `sarvam-30b` LLM. |
| `backend/routers/share.py` | `generate_share_token()` | `GET /share/mother/{id}/token` | Generates 24-hour cryptographically signed HS256 JWT tokens for inter-facility QR clinical record sharing. |
| `backend/routers/auth.py` | `login()` | `POST /auth/token` | Authenticates users against PBKDF2-HMAC-SHA256 password hashes; issues 24-hour role-encoded JWTs. |
| `backend/routers/ehr_sync.py` | `sync_ehr_data()` | `POST /api/ehr/sync/{id}` | Queries `MockFHIRProvider` for HL7 FHIR bundles (LOINC `85354-9`, `718-7`) and updates baseline parameters. |
| `backend/services/ehr_client.py` | `MockFHIRProvider` | `get_patient_data()` | Emits authentic HL7 FHIR Observation JSON bundles containing systolic/diastolic BP and hemoglobin. |
| `backend/routers/queue_engine.py` | `queue_assess_vitals()` | `POST /api/v1/network-gateway/assess` | Asynchronous vitals buffer writing via Redis `RPUSH` or in-memory `EmbeddedQueueRegistry`. |
| `backend/routers/telegram_bot.py` | `telegram_webhook()` | `POST /telegram/webhook` | Webhook intake managing 7-language localization, `.oga` $\to$ `.wav` audio conversion, and keyword audits. |
| `frontend/middleware.ts` | `middleware()` | Next.js Edge Middleware | Decodes JWT cookie payload at the edge to enforce role boundaries for `/admin`, `/doctor`, and `/asha`. |

---

### 4. End-to-End Triage & Referral Sequence Diagram

<details>
<summary><b>View Detailed Clinical Triage & Referral Execution Flow</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Mother as Expectant Mother (Telegram)
    actor ASHA as ASHA Worker (Mobile PWA)
    participant Channel as Ingestion Gateway (Telegram / Next.js)
    participant Sarvam as Sarvam AI (saaras:v3 / sarvam-30b)
    participant FastAPI as FastAPI Backend (main.py)
    participant KeywordGuard as Deterministic Keyword Interceptor
    participant LangGraph as LangGraph Multi-Agent Engine
    participant Meteo as Open-Meteo & Nominatim APIs
    actor Doctor as Medical Officer (Doctor Portal)
    participant ORTools as Google OR-Tools VRP Solver
    participant Database as Neon PostgreSQL / SQLCipher
    participant Phoenix as Arize Phoenix Tracing

    alt Mother Reports Symptoms via Telegram Voice Note
        Mother->>Channel: Submits regional voice note (.oga format)
        Channel->>Sarvam: Transcode (.oga → .wav) & transcribe via saaras:v3
        Sarvam-->>Channel: Return raw Indic language transcript
        Channel->>FastAPI: Ingest transcript with linked Maternity ID
    else Frontline Worker Enters Clinical Vitals
        ASHA->>FastAPI: Submit vitals (BP, Hb, Glucose, Weight, Gestational Age)
    end

    FastAPI->>KeywordGuard: Audit inbound payload against acute obstetric terms
    alt Emergency Keyword Detected ("bleeding", "water broke", "severe pain", "chakkar")
        KeywordGuard-->>FastAPI: Immediate Emergency Bypass (< 2s)
        FastAPI-->>ASHA: Broadcast Socket.IO RED Alert & Audible Siren
        FastAPI-->>Doctor: Broadcast Socket.IO RED Alert to Clinical Hub
    else Routine / Progressive Clinical Triage
        FastAPI->>LangGraph: Initialize GraphState on Thread ID (mother_id)
        LangGraph->>Phoenix: Emit OpenTelemetry execution spans
        
        LangGraph->>LangGraph: clinical_agent: Score vitals against clinical thresholds
        LangGraph->>Meteo: geospatial_agent: Fetch live Temperature, Humidity, PM2.5
        Meteo-->>LangGraph: Return readings & Rothfusz Heat Index calculation
        
        LangGraph->>LangGraph: evaluate_risk: Multi-tier structured LLM inference
        
        opt Severe Complication Detected (Score ≥ 7.0 or Preeclampsia)
            LangGraph->>LangGraph: emergency_agent: Flag high-priority hospital handoff
        end
        
        LangGraph->>LangGraph: nutrition_agent: Compile dietary & heatwave guidance
        
        Note over LangGraph,Doctor: HITL Boundary: LangGraph interrupts before generate_guidance
        LangGraph-->>FastAPI: Persist intermediate state [PENDING CLINICIAN CONFIRMATION]
        FastAPI-->>Doctor: Present pending assessment on Doctor Consultation Hub
        Doctor->>FastAPI: Confirm assessment or enter clinical override notes & Rx
        FastAPI->>LangGraph: Resume execution with clinician override payload
        
        LangGraph->>LangGraph: generate_guidance: Synthesize finalized structured care plan
        LangGraph-->>FastAPI: Emit finalized RiskAssessment (Score 1–10, Level, Action Protocols)
    end

    FastAPI->>Database: Persist AssessmentData, RiskAssessment & Consultation records
    FastAPI-->>Mother: Push localized reassurance & doctor advice in native tongue via Telegram
    FastAPI-->>ASHA: Push updated risk card via Socket.IO WebSocket

    opt Daily Shift Schedule Optimization
        ASHA->>FastAPI: Request Optimized Visit Schedule (/dispatch/optimize-schedule)
        FastAPI->>ORTools: Formulate VRP: Distance Matrix + Clinical Urgency Penalties
        ORTools-->>FastAPI: Compute optimal visit sequence, transit modes & service times
        FastAPI->>Database: Persist ShiftSchedule records
        FastAPI-->>ASHA: Render interactive route timeline with Google Maps navigation links
    end
```

</details>

---

## Clinical Decision-Support & Mathematical Formulations

MatruKavach AI enforces objective risk stratification and logistics routing using four deterministic mathematical formulations:

### 1. Road-Curvature Adjusted Haversine Distance ($D_{\text{adj}}$)
Physical distance between the frontline worker's base depot $(\phi_1, \lambda_1)$ and maternal residences $(\phi_2, \lambda_2)$ is computed using the Great-Circle Haversine formula, scaled by an empirical terrain winding coefficient ($1.3$) to reflect rural road geometry:

$$D = 2R \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right)}\right)$$

$$D_{\text{adj}} = D \times 1.3$$

where $R = 6371\text{ km}$, $\Delta\phi = \phi_2 - \phi_1$, and $\Delta\lambda = \lambda_2 - \lambda_1$.

### 2. Google OR-Tools VRP Urgency-Weighted Arc Cost ($C(i, j)$)
The Vehicle Routing Problem (VRP) solver minimizes total route traversal cost while enforcing soft-priority clinical constraints. The transit cost callback balances travel meters against patient urgency:

$$C(i, j) = D_{\text{meters}}(i, j) + \left(10.0 - S_{\text{risk}}(j)\right) \times P_{\text{detour}}$$

where:
- $D_{\text{meters}}(i, j) = \lfloor D_{\text{adj}}(i, j) \times 1000 \rfloor$ represents physical road distance in meters.
- $S_{\text{risk}}(j) \in [1.0, 10.0]$ is patient $j$'s composite clinical risk score.
- $P_{\text{detour}} = 2000$ represents a $2\text{ km}$ equivalent distance penalty per point of unaddressed clinical risk, compelling the solver to visit critical mothers ($\text{Risk} \to 10$) earliest in the shift without inducing extreme geometric detours.

### 3. Rothfusz Apparent Heat Index ($\text{HI}_C$)
Maternal physiological thermoregulation is vulnerable to ambient heat stress. Ambient temperature ($T_C$) and relative humidity ($\text{RH}$) from Open-Meteo are converted to apparent heat index via the National Weather Service (NWS) Rothfusz regression approximation:

$$T_F = 1.8 \, T_C + 32$$

$$\text{HI}_F = 0.5 \left(T_F + 61.0 + 1.2(T_F - 68.0) + 0.094\,\text{RH}\right)$$

$$\text{HI}_C = \frac{\text{HI}_F - 32}{1.8}$$

When $\text{HI}_C > 35.0^\circ\text{C}$ or ambient $\text{PM}_{2.5} > 100\,\mu\text{g/m}^3$, environmental compounding multipliers are applied to physiological risk evaluations.

### 4. Composite Clinical Risk & Longitudinal Drift Score
The engine calculates an overall bounded clinical score by synthesizing baseline vitals, historical EHR shifts, and planetary stressors:

$$S_{\text{composite}} = \min\left(10.0, \, \left(S_{\text{base}} + \Delta S_{\text{EHR}}\right) \times \prod_{k} M_{\text{env}, k}\right)$$

where:
- $S_{\text{base}} = 1.0$ (baseline) $+ 3.0$ (Stage 1 Hypertension: $\text{SBP} \ge 140 \lor \text{DBP} \ge 90$) $+ 5.0$ (Severe Hypertension / Preeclampsia: $\text{SBP} \ge 160 \lor \text{DBP} \ge 110$) $+ 2.0$ (Anemia: $\text{Hb} < 11.0\text{ g/dL}$) $+ 4.0$ (Severe Anemia: $\text{Hb} < 7.0\text{ g/dL}$) $+ 2.0$ (Elevated Glucose: $> 140\text{ mg/dL}$) $+ 4.0$ (Gestational Diabetes: $> 200\text{ mg/dL}$) $+ 1.5$ (Symptom Complaints).
- $\Delta S_{\text{EHR}} = +2.0$ if $\Delta\text{Hb} \le -1.5\text{ g/dL}$ (longitudinal hemoglobin drop) $+ 2.0$ if $\Delta\text{SBP} \ge +20\text{ mmHg} \lor \Delta\text{DBP} \ge +15\text{ mmHg}$ (blood pressure surge).
- $M_{\text{env}, k}$ applies compounding multipliers: Extreme Heat ($\text{HI}_C > 35^\circ\text{C} \implies \times 1.3$) and High Particulates ($\text{PM}_{2.5} > 100\,\mu\text{g/m}^3 \implies \times 1.2$).
- **Stratification Thresholds:** `LOW` ($[1.0, 4.0)$), `MODERATE` ($[4.0, 7.0)$), `HIGH` ($[7.0, 9.0)$), and `CRITICAL` ($[9.0, 10.0]$).

---

## Security, Interoperability & Clinical Privacy

- **Personally Identifiable Information (PII) Isolation**: Raw phone numbers, patient names, and Telegram identifiers are stripped at the API boundary. The multi-agent LangGraph orchestrator processes only pseudonymized identifiers (`mother_id`), masking names as `[PATIENT_ANONYMOUS]` within LLM context prompts.
- **Dual-Layer Role-Based Access Control (RBAC)**: Enforced bidirectionally at the FastAPI layer via `HTTPBearer` dependencies and at the Next.js edge boundary (`middleware.ts`). Restricts system actions across three distinct roles: `admin`, `doctor`, and `asha`.
- **NIST-Standard Password Hashing**: Utilizes PBKDF2 with HMAC-SHA256, a 16-byte cryptographically secure salt, and 100,000 iterations to withstand brute-force precomputation attacks.
- **Dual-Tier Encryption Architecture**:
  - *Cloud Production*: Neon Serverless PostgreSQL enforces SSL/TLS in transit and hardware-level AES-256 encryption at rest across AWS EBS volumes.
  - *Edge / Offline Fallback*: SQLite database files can be encrypted end-to-end with 256-bit AES via SQLCipher integration (`SQLCIPHER_KEY`).
- **Cryptographic Referral QR Tokens**: Inter-facility patient records are shared via time-delimited (24-hour) JWT tokens encoded as QR codes. Unauthorized scans automatically redirect to authenticated clinical login screens before decrypted vitals are returned.
- **HL7 FHIR & Open Health Interoperability**: Built with a modular `BaseEHRProvider` interface emitting standardized FHIR JSON observation bundles with recognized LOINC identifiers (`85354-9` for Blood Pressure panels, `718-7` for Hemoglobin), providing an architectural blueprint for integration into India's Ayushman Bharat Digital Mission (ABDM).

---

<details>
<summary><b>Repository Directory Structure</b></summary>

```
MatruKavach AI/
├── backend/
│   ├── agents/
│   │   ├── clinical.py          # Clinical vital evaluation tool & anomaly flags
│   │   ├── geospatial.py        # Open-Meteo environmental retrieval & Heat Index
│   │   ├── graph.py             # LangGraph StateGraph, multi-tier LLM & HITL checkpointer
│   │   ├── nutrition.py         # Nutrition guidance & environmental safety tool
│   │   └── orchestrator.py      # Multi-agent graph orchestrator & doctor review handler
│   ├── data/                    # Local persistent storage & uploaded medical records
│   ├── routers/
│   │   ├── auth.py              # JWT authentication, user registration & login
│   │   ├── dispatch.py          # Google OR-Tools VRP routing & shift schedule APIs
│   │   ├── ehr_sync.py          # HL7 FHIR synchronization & trend endpoints
│   │   ├── queue_engine.py      # Resilient offline event queue management
│   │   ├── share.py             # Cryptographic QR token generation & record access
│   │   ├── telegram_bot.py      # Telegram webhook, keyword scanner & voice translation
│   │   └── voice.py             # Sarvam AI saaras:v3 STT & sarvam-30b extraction
│   ├── services/
│   │   └── ehr_client.py        # BaseEHRProvider & MockFHIRProvider (LOINC codes)
│   ├── database.py              # Neon PostgreSQL & SQLCipher database engine setup
│   ├── Dockerfile               # Production container definition for backend API
│   ├── main.py                  # FastAPI application, Socket.IO ASGI mounting & Phoenix OTel
│   ├── models.py                # SQLModel schemas (MotherProfile, RiskAssessment, etc.)
│   ├── requirements.txt         # Pinned Python package dependencies
│   ├── seed_admin.py            # Administrative user bootstrapping script
│   ├── seed_all.py              # Comprehensive synthetic clinical dataset seeder
│   ├── seed_db.py               # Initial patient profile & vitals seeder
│   ├── socket_instance.py       # Shared Socket.IO server instance
│   └── telegram_poller.py       # Asynchronous Telegram long-polling service
├── docs/
│   ├── screenshots/             # Production UI interface captures
│   │   ├── landing-hero.png
│   │   ├── asha-maternal-dashboard.png
│   │   ├── doctor-consultation-qr.png
│   │   └── admin-orchestrator.png
│   ├── architecture.png         # Legacy architecture diagram
│   ├── features_inventory.md    # Exhaustive technical feature tracking manifest
│   ├── instructions.txt         # Operational notes
│   └── user_flow_v2.png         # Legacy user flow diagram
├── frontend/
│   ├── app/
│   │   ├── admin/               # Administrator dashboard & care-team allocator
│   │   ├── asha/                # ASHA worker portal, vital submission & route timeline
│   │   ├── doctor/              # Doctor consultation hub, prescription & summary panel
│   │   ├── login/               # Portal authentication page
│   │   ├── share/               # Decrypted QR record referral review landing page
│   │   ├── layout.tsx           # Root Next.js layout with LanguageContext provider
│   │   └── page.tsx             # Public landing page & platform introduction
│   ├── components/
│   │   ├── AshaRouteTimeline.tsx # Chronological OR-Tools visit schedule timeline
│   │   ├── ChatWindow.tsx       # Bidirectional Socket.IO chat with patient/care-team
│   │   ├── LanguageContext.tsx  # 7-language client-side localization context
│   │   ├── LiveAlerts.tsx       # Real-time RED alert toast notifications
│   │   ├── PatientQRCode.tsx    # Dynamic vector QR code generator for record sharing
│   │   └── VoiceAssistant.tsx   # Interactive vocal questionnaire powered by Sarvam AI
│   ├── public/
│   │   ├── manifest.json        # Progressive Web App manifest definition
│   │   └── sw.js                # Service Worker for offline asset pre-caching
│   ├── Dockerfile               # Production container definition for frontend
│   ├── middleware.ts            # Next.js route protection & JWT role verification
│   ├── package.json             # Frontend Node.js dependencies & scripts
│   └── tailwind.config.ts       # Tailwind CSS theme & typography configuration
├── docker-compose.yml           # Multi-container orchestration (FastAPI + Next.js + Poller)
├── .env                         # Root environment configuration
└── README.md                    # Core project engineering specification
```

</details>

---

<details>
<summary><b>Local Environment Setup & Deployment Guide</b></summary>

### Prerequisites
- **Python 3.10+**
- **Node.js 18.x+** and **npm**
- **ffmpeg** installed on system PATH (required for `.oga` to `.wav` audio conversion)
- *(Optional)* **Docker** and **Docker Compose**

### 1. Environment Configuration

Create a `.env` file in the `backend/` directory:

```env
# Primary LLM API Keys
GOOGLE_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here

# Sarvam AI (Indic Speech-to-Text & Entity Extraction)
SARVAM_API_KEY=your_sarvam_api_key_here

# Telegram Bot (Obtained via @BotFather)
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here

# Database Configuration (Leave blank to use local SQLite)
DATABASE_URL=postgresql://user:password@ep-xyz.neon.tech/matrukavach?sslmode=require

# Optional: SQLite AES-256 Full-File Encryption
SQLCIPHER_KEY=your_secret_encryption_key_here

# CORS Allowed Origins (Comma-separated)
ALLOWED_ORIGINS=http://localhost:3000
```

Create a `.env.local` file in the `frontend/` directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

### 2. Manual Local Execution (Without Docker)

#### Step A: Initialize the Python Backend
```bash
cd backend
python -m venv venv

# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt

# Seed database with sample patients and administrative accounts
python seed_db.py
python seed_admin.py

# Launch FastAPI ASGI server with Socket.IO support
uvicorn main:socket_app --host 0.0.0.0 --port 8000 --reload
```
*Backend Swagger API documentation will be accessible at: `http://localhost:8000/docs`*

#### Step B: Launch the Telegram Long-Polling Service
In a separate terminal instance (with Python virtual environment activated):
```bash
cd backend
python telegram_poller.py
```

#### Step C: Launch the Arize Phoenix Observability Collector
In a separate terminal instance (to visualize multi-agent LangGraph traces):
```bash
phoenix run
```
*Phoenix UI will be accessible locally at: `http://localhost:6006`*

#### Step D: Initialize the Next.js Frontend
In a separate terminal instance:
```bash
cd frontend
npm install
npm run dev
```
*Application interface will be accessible at: `http://localhost:3000`*

---

### 3. Containerized Deployment via Docker Compose

To spin up the entire full-stack ecosystem (FastAPI, Socket.IO, Next.js, and background services) with a single command:

```bash
# Build and launch all containerized services
docker-compose up --build

# Tear down all running containers
docker-compose down
```

</details>

---

## Impact Metrics & Operational Benchmarks

| Outcome Metric | Baseline Operational Target | Clinical & Systems Significance |
| :--- | :--- | :--- |
| **Emergency RED Alert Latency** | **< 2.0 Seconds** (via Socket.IO WebSockets) | Guarantees immediate notification across frontline workers and physicians upon detection of critical hemorrhage or eclampsia symptoms. |
| **Early Complication Detection Window** | **24 to 72 Hours** prior to acute manifestation | Longitudinal vital drift tracking alerts clinicians before high-risk preeclampsia or severe anemia causes irreversible organ damage. |
| **Frontline Travel Efficiency** | **20% to 35% Reduction** in transit overhead | Google OR-Tools VRP route scheduling minimizes unnecessary transit distance while ensuring high-risk mothers receive prioritized morning visits. |
| **Linguistic Inclusivity** | **7 Major Indic Languages** (900M+ native speakers) | Eliminates literacy and technological barriers by enabling voice-first symptom reporting over basic Telegram without specialized app installs. |
| **Clinical Decision Auditability** | **100% Human-in-the-Loop** verification | Prevents hallucinated or unauthorized therapeutic plans by requiring clinician confirmation before final care-plan emission. |

---

<div align="center">

*MatruKavach AI — Built to protect every mother. Powered by Multi-Agent AI. Delivered to the frontline.*

</div>
