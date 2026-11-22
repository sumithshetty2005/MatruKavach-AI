# MatruKavach AI

**MatruKavach AI is an executive-grade maternal health-tech platform and multi-agent clinical decision-support system designed to reduce preventable maternal mortality across underserved rural populations. By uniting multilingual Indic voice intake, deterministic clinical risk stratification, real-time planetary meteorological compounding, and combinatorial emergency referral routing, the platform enables frontline health workers and clinicians to intervene before high-risk complications become fatal.**

[![Live Platform](https://img.shields.io/badge/Live_Platform-matru--kavach--ai.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://matru-kavach-ai.vercel.app)
[![Core Technology Stack](https://img.shields.io/badge/Tech_Stack-Next.js_14_%7C_FastAPI_%7C_LangGraph_%7C_Sarvam_AI_%7C_OR--Tools-0052CC?style=for-the-badge)](https://github.com/sumithshetty2005/MatruKavach-AI)
[![Observability Tracing](https://img.shields.io/badge/Observability-Arize_Phoenix_OTel-FF6B6B?style=for-the-badge)](http://localhost:6006)

> [!IMPORTANT]
> **Clinical Decision-Support Scope & Diagnostic Disclaimer:** MatruKavach AI is engineered strictly as an auxiliary clinical decision-support system (CDSS) and emergency referral routing platform for Accredited Social Health Activist (ASHA) workers, auxiliary nurse midwives (ANMs), and medical officers. It performs deterministic risk stratification, longitudinal vital trend tracking, environmental exposure modeling, and visit schedule optimization. It does not issue autonomous medical diagnoses or prescribe therapeutic regimens without licensed clinician review and confirmation.

---

## Problem Statement & Clinical Context

Maternal mortality remains one of the most preventable yet persistent public health crises across rural India. Despite nationwide institutional delivery initiatives such as Janani Suraksha Yojana (JSY), thousands of mothers succumb annually to acute obstetric complications. Clinical mortality reviews indicate that preventable deaths stem primarily from **three systemic bottlenecks**:

1. **Delayed Detection of Longitudinal Deterioration**: Preeclampsia, severe gestational anemia, and gestational diabetes develop progressively. Rural check-ups are spaced weeks apart, and subtle physiological warning signs (e.g., incremental diastolic blood pressure rises or hemoglobin drops) go unobserved until they precipitate into catastrophic eclamptic seizures or hemorrhage.
2. **Linguistic & Communication Disconnect**: Rural and peri-urban expectant mothers frequently speak regional Indic languages (Hindi, Marathi, Kannada, Telugu, Tamil, Bengali) and lack literacy or digital fluency. Traditional health portals require smartphone apps and manual text entry, creating an insurmountable communication barrier between mothers and frontline health networks.
3. **Overburdened Frontline Health Infrastructure**: An individual ASHA worker oversees 1,000 to 1,500 community members with manual paper registries and unprioritized daily home-visit schedules. Without automated, risk-weighted spatial dispatching, frontline workers cannot dynamically prioritize an emergent preeclamptic patient over a stable routine visit.

> **Clinical Thesis:** The breakdown is not an absence of medical protocols — it is the absence of real-time, language-accessible, and context-aware information routing between the patient, the frontline health worker, and the supervising medical officer.

---

## Product Interface Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/landing-hero.png" alt="Public Maternal Health Gateway" />
      <br />
      <em><b>Public Maternal Health Gateway</b><br />Localized multi-language landing portal connecting expectant mothers, ASHA frontline workers, and medical officers.</em>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/asha-maternal-dashboard.jpg" alt="ASHA Clinical Triage & Profile" />
      <br />
      <em><b>ASHA Frontline Clinical Triage & Profile</b><br />Active maternal health tracking with historical risk assessments, EHR baseline parameters, and frontline consultation notes.</em>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/doctor-consultation-qr.png" alt="Doctor Consultation & QR Referral Hub" />
      <br />
      <em><b>Doctor Consultation Hub & Secure QR Share</b><br />Clinical vitals inspection, flagged pathologies, and time-limited 24-hr cryptographic JWT QR code generation for inter-facility transfers.</em>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/admin-orchestrator.jpg" alt="Admin Multi-Agent Orchestrator" />
      <br />
      <em><b>Admin Multi-Agent Orchestration Hub</b><br />Centralized system telemetry, ASHA shift visit monitoring, and dynamic population-level risk distribution analytics.</em>
    </td>
  </tr>
</table>

---

## Full-Stack System Architecture

The MatruKavach AI platform is architected as an asynchronous, event-driven ecosystem comprising five interconnected tiers: Frontline Ingestion, Real-Time Orchestration, Multi-Agent Clinical Intelligence, Combinatorial Logistics Optimization, and Enterprise Persistence & Tracing.

```mermaid
flowchart TD
    subgraph INGESTION["1. Frontline Ingestion & Multilingual Channels"]
        direction TB
        TG["Multilingual Telegram Bot<br/><i>(telegram_bot.py / telegram_poller.py)</i><br/>• 7 Indic Languages<br/>• Voice Notes (.oga) & Text Intake"]
        WEB["Next.js 14 Role Portals<br/><i>(ASHA, Doctor & Admin Dashboards)</i><br/>• PWA / Service Worker (sw.js)<br/>• Guided Voice Assistant (Web Audio)"]
        SARVAM["Sarvam AI Indic Speech & NLP Layer<br/>• saaras:v3 Speech-to-Text<br/>• sarvam-30b Clinical JSON Extractor<br/>• ffmpeg Transcoder (.oga → .wav)"]
    end

    subgraph GATEWAY["2. Orchestration & Real-Time Transport Layer"]
        direction TB
        FASTAPI["FastAPI Orchestration Backend<br/><i>(main.py)</i><br/>• REST Endpoints (/assess, /dispatch, /ehr)<br/>• JWT HS256 & PBKDF2 RBAC"]
        KEYWORD["Deterministic Emergency Rule Engine<br/>• Sub-2s Keyword Interceptor<br/>• Critical Alert Bypass"]
        SOCKETIO["Socket.IO ASGI Event Engine<br/><i>(socket_instance.py)</i><br/>• Real-Time RED Alert Broadcast<br/>• Bi-directional Chat & Live Vitals Sync"]
    end

    subgraph MULTIAGENT["3. LangGraph Clinical Multi-Agent Intelligence Engine"]
        direction TB
        CLIN_AGENT["Clinical Agent Node<br/><i>(assess_clinical_risk)</i><br/>• Scored Physiological Vitals<br/>• Threshold Flags (Preeclampsia, Anemia)"]
        GEO_AGENT["Geospatial Agent Node<br/><i>(get_environmental_data)</i><br/>• Open-Meteo Weather & AQI APIs<br/>• Rothfusz Heat Index Regression"]
        EVAL_NODE["Risk Evaluation & Synthesis Node<br/>• Longitudinal FHIR Baseline Drift Analysis<br/>• Multi-Tier LLM Gateway<br/>  <i>(Groq 120b → Qwen 27b → Gemini 2.5)</i><br/>• Deterministic Local Rule Fallback"]
        COND_ROUTE{"Risk Score & Flag Router<br/><i>(route_risk_level)</i>"}
        EMERG_AGENT["Emergency Agent Node<br/>• Critical Escalation Flagging<br/>• High-Priority Hospital Handoff"]
        NUTRI_AGENT["Nutrition & Safety Agent Node<br/><i>(generate_nutrition_advice)</i><br/>• Clinical Dietary & Heatwave Protocols"]
        HITL_NODE["HITL Checkpoint & Guidance Node<br/>• MemorySaver State Checkpointer<br/>• Clinician Review & Override Pause<br/>• Final Structured Guidance Synthesis"]
    end

    subgraph ROUTING["4. Combinatorial Optimization & Referral Dispatch"]
        direction TB
        ORTOOLS["Google OR-Tools VRP Solver<br/><i>(dispatch.py)</i><br/>• Haversine Distance (× 1.3 Curvature Factor)<br/>• Soft-Priority Clinical Urgency Penalties<br/>• Travel Mode Selection (Walking vs. Scooter)<br/>• Turn-by-Turn Google Maps Deep Links"]
    end

    subgraph DATA_OBS["5. Persistence, Interoperability & Observability"]
        direction TB
        DB[("Neon Cloud PostgreSQL<br/><i>(AWS EBS AES-256 + SSL/TLS)</i><br/>Local Dev Fallback: SQLite + SQLCipher")]
        EHR["HL7 FHIR Interoperability Client<br/>• MockFHIRProvider (LOINC 85354-9, 718-7)<br/>• Longitudinal Trend Baseline Store"]
        PHOENIX["Arize Phoenix Observability<br/>• OpenInference OpenTelemetry Instrumentation<br/>• Multi-Agent Span, Latency & Token Tracing<br/><i>(http://localhost:6006)</i>"]
        QUEUE["Resilient Event Queue<br/>• EmbeddedQueueRegistry / Redis<br/>• Exponential Backoff Offline Sync"]
    end

    TG -->|Voice Audio Stream| SARVAM
    SARVAM -->|Transcribed Text| TG
    TG -->|Inbound Webhook / Polled Update| FASTAPI
    WEB -->|REST Requests & Socket Listeners| FASTAPI
    FASTAPI --> KEYWORD
    KEYWORD -->|Critical Emergency Detected| SOCKETIO
    KEYWORD -->|Routine Triage Pipeline| CLIN_AGENT

    CLIN_AGENT --> GEO_AGENT
    GEO_AGENT --> EVAL_NODE
    EVAL_NODE --> COND_ROUTE
    COND_ROUTE -->|Score ≥ 7.0 or Severe Preeclampsia| EMERG_AGENT
    COND_ROUTE -->|Score < 7.0| NUTRI_AGENT
    EMERG_AGENT --> NUTRI_AGENT
    NUTRI_AGENT --> HITL_NODE

    HITL_NODE --> FASTAPI
    FASTAPI --> SOCKETIO
    SOCKETIO -->|Live WebSocket Events| WEB
    FASTAPI -->|Prescriptions & Advisory Messages| TG
    FASTAPI --> ORTOOLS
    ORTOOLS -->|Optimized Shift Schedule| WEB

    FASTAPI --> DB
    FASTAPI --> EHR
    FASTAPI --> QUEUE
    MULTIAGENT -.->|OTel Spans & Evals| PHOENIX
```

<details>
<summary><b>View Detailed Clinical Triage & Referral Execution Flow</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor Mother as Pregnant Mother (Telegram)
    actor ASHA as ASHA Worker (PWA / Mobile)
    participant Channel as Ingestion Gateway (Telegram / Next.js)
    participant Sarvam as Sarvam AI (saaras:v3 / sarvam-30b)
    participant FastAPI as FastAPI Backend (main.py)
    participant KeywordEngine as Deterministic Keyword Interceptor
    participant LangGraph as LangGraph Multi-Agent Engine
    participant Meteo as Open-Meteo & Nominatim APIs
    actor Doctor as Medical Officer (Doctor Portal)
    participant ORTools as Google OR-Tools VRP Solver
    participant Database as Neon PostgreSQL / SQLite
    participant Phoenix as Arize Phoenix Tracing

    alt Patient Initiates Contact via Telegram Voice Note
        Mother->>Channel: Sends Voice Note (.oga format in regional language)
        Channel->>Sarvam: Stream audio for conversion (.oga → .wav) and saaras:v3 STT
        Sarvam-->>Channel: Return raw Indian language transcript
        Channel->>FastAPI: Ingest transcript with linked Maternity ID
    else Frontline Worker Submits Physical Vitals
        ASHA->>FastAPI: Submit maternal vitals (BP, Hb, Glucose, Weight, Gestational Age)
    end

    FastAPI->>KeywordEngine: Audit inbound payload against critical obstetric keywords
    alt Emergency Keyword Detected ("bleeding", "water broke", "severe pain", "chakkar")
        KeywordEngine-->>FastAPI: Trigger Immediate Emergency Event (< 2s)
        FastAPI-->>ASHA: Broadcast Socket.IO RED Alert & Audible Alarm
        FastAPI-->>Doctor: Broadcast Socket.IO RED Alert on Clinical Portal
    else Routine / Progressive Clinical Triage
        FastAPI->>LangGraph: Initialize GraphState & ReAct Execution Thread
        LangGraph->>Phoenix: Register OpenTelemetry trace spans
        
        LangGraph->>LangGraph: clinical_agent: Score 6 vitals against clinical thresholds
        LangGraph->>Meteo: geospatial_agent: Fetch live Temperature, Relative Humidity, PM2.5 AQI
        Meteo-->>LangGraph: Return readings & Rothfusz Heat Index calculation
        
        LangGraph->>LangGraph: evaluate_risk: Multi-tier LLM evaluation (Groq 120b → Qwen → Gemini)
        
        opt High Risk or Preeclampsia Detected (Score ≥ 7.0)
            LangGraph->>LangGraph: emergency_agent: Flag high-priority emergency handoff
        end
        
        LangGraph->>LangGraph: nutrition_agent: Compile clinical dietary & heatwave guidance
        
        Note over LangGraph,Doctor: HITL Checkpoint: LangGraph interrupts before generate_guidance
        LangGraph-->>FastAPI: Save intermediate state with [PENDING CLINICIAN CONFIRMATION]
        FastAPI-->>Doctor: Display pending assessment on Doctor Consultation Hub
        Doctor->>FastAPI: Approve assessment or input clinical override notes & Rx
        FastAPI->>LangGraph: Resume execution with clinician override payload
        
        LangGraph->>LangGraph: generate_guidance: Synthesize finalized structured care plan
        LangGraph-->>FastAPI: Emit finalized RiskAssessment (Score 1–10, Level, Action Protocols)
    end

    FastAPI->>Database: Persist AssessmentData, RiskAssessment & Consultation records
    FastAPI-->>Mother: Transmit localized reassurance / doctor Rx in native tongue via Telegram
    FastAPI-->>ASHA: Push updated risk card via Socket.IO WebSocket

    opt Daily Shift Dispatch Optimization Requested
        ASHA->>FastAPI: Request Optimized Visit Schedule (/dispatch/optimize-schedule)
        FastAPI->>ORTools: Formulate VRP: Distance Matrix + Clinical Urgency Soft Constraints
        ORTools-->>FastAPI: Compute optimal visit sequence, travel modes (walk/scooter) & durations
        FastAPI->>Database: Persist ShiftSchedule records
        FastAPI-->>ASHA: Render interactive route timeline with Google Maps navigation links
    end
```

</details>

---

## Multi-Agent & Deterministic Triage Capabilities

MatruKavach AI decomposes maternal healthcare management into dedicated autonomous modules, pairing deterministic rule engines for life-safety with multi-agent LLM reasoning for nuanced clinical guidance:

| System Module / Agent | Core Responsibility | Structured Output & Clinical Artifacts |
| :--- | :--- | :--- |
| **Deterministic Emergency Interceptor** | Audits all inbound Telegram text and transcripts against acute obstetric emergency keywords (`bleeding`, `khoon`, `water broke`, `contractions`, `severe pain`, `chakkar`). Bypasses AI reasoning entirely. | Sub-2-second priority `RED` alert broadcast via Socket.IO to ASHA and Doctor portals, activating browser audio alarms and popup modals. |
| **Clinical Risk Stratification Agent** (`assess_clinical_risk`) | Evaluates 6 primary physiological parameters (systolic/diastolic blood pressure, hemoglobin, random blood glucose, weight, gestational age) against clinical guidelines. | Normalized baseline score (1.0–10.0), flag tags (`Hypertension Level 1`, `Severe Hypertension / Preeclampsia Risk`, `Severe Anemia`, `Gestational Diabetes`). |
| **Geospatial & Planetary Agent** (`get_environmental_data`) | Reverse-geocodes patient GPS coordinates via OpenStreetMap Nominatim and queries Open-Meteo APIs for real-time ambient temperature, humidity, and $\text{PM}_{2.5}$ / $\text{PM}_{10}$ air quality. | Rothfusz Heat Index ($^\circ\text{C}$), particulate exposure metrics, environmental flags (`Elevated Heat Index`, `High Ambient AQI/PM2.5`), and environmental impact narrative. |
| **Longitudinal EHR Drift Analyzer** (`BaseEHRProvider`) | Synchronizes historical patient observations via HL7 FHIR JSON bundles (LOINC `85354-9` for Blood Pressure, LOINC `718-7` for Hemoglobin) to detect physiological deterioration. | Trend deterioration warnings (flagging $\Delta\text{Hb} \le -1.5\text{ g/dL}$ drops or $\Delta\text{BP} \ge +20\text{ mmHg}$ surges), injecting trend risk penalties into the clinical score. |
| **Multi-Tier LLM Risk Evaluator** (`evaluate_risk_node`) | Synthesizes physiological anomalies, planetary compounding factors, and EHR trends using a resilient multi-tier LLM gateway with structured Pydantic schema validation. | `GuidanceOutput` containing `clinical_risk_score` (1.0–10.0), `risk_level` (`LOW`, `MODERATE`, `HIGH`, `CRITICAL`), and `clinical_justification`. |
| **Emergency Escalation Agent** (`emergency_agent_node`) | Activates when risk score exceeds 7.0 or severe hypertension/preeclampsia flags appear. Prepares referral handoffs for Primary Health Centres (PHCs) or District Hospitals. | `escalation_status: "EMERGENCY_ALERT_DISPATCHED"`, institutional referral flag, and high-priority WebSocket dispatch. |
| **Nutrition & Contextual Safety Agent** (`generate_nutrition_guidance`) | Cross-references clinical pathologies with environmental stressors to produce culturally accessible, context-aware dietary and safety recommendations. | Categorized guidance: `Clinical Dietary Plan` (iron/potassium/low-GI protocols), `Environmental Safety Protocols` (heat hydration, indoor air protection), and `Medication & Monitoring`. |
| **HITL Checkpointer & Synthesizer** (`generate_guidance_node`) | Enforces clinician oversight using LangGraph `MemorySaver`. Pauses execution prior to guidance emission until a medical officer confirms or overrides recommendations. | Final approved clinical care plan incorporating doctor prescription notes, verified risk classifications, and patient-ready advisories. |
| **Indic Voice & Translation Gateway** (`voice.py` / `telegram_bot.py`) | Ingests spoken audio from Telegram voice notes and browser microphones. Transcribes Indic audio via Sarvam AI `saaras:v3`, parses structured JSON via `sarvam-30b`, and handles bidirectional translation across 7 Indic languages. | Minified JSON clinical intake structures from speech; bidirectional translation between regional tongues and English clinical notes. |
| **Emergency Referral Routing Engine** (`dispatch.py`) | Solves the Vehicle Routing Problem (VRP) across assigned patients using Google OR-Tools, balancing physical road distances against clinical urgency scores. | Ordered visit sequence, assigned transit mode (`walking` $\le 1.5\text{ km}$ vs. `two-wheeler` $> 1.5\text{ km}$), estimated service durations (15m routine vs. 90m critical), and Google Maps deep links. |
| **Observability & Trace Evaluation** (`main.py`) | Instruments all LangChain and LangGraph agent invocations via OpenInference and OpenTelemetry, exporting execution traces to Arize Phoenix. | Live distributed tracing dashboard at `http://localhost:6006` monitoring step-by-step agent execution, LLM latency, token consumption, and retrieval payloads. |

---

## Clinical Decision-Support & Mathematical Formulations

To ensure objective triage and logistics efficiency, MatruKavach AI implements four deterministic mathematical models across its pipeline:

### 1. Road-Curvature Adjusted Haversine Distance ($D_{\text{adj}}$)
Physical distances between the frontline worker's base depot $(\phi_1, \lambda_1)$ and maternal residences $(\phi_2, \lambda_2)$ are calculated using the Haversine formula, scaled by an empirical terrain winding coefficient ($1.3$) to reflect rural road geometry:

$$D = 2R \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right)}\right)$$

$$D_{\text{adj}} = D \times 1.3$$

where $R = 6371\text{ km}$, $\Delta\phi = \phi_2 - \phi_1$, and $\Delta\lambda = \lambda_2 - \lambda_1$.

### 2. Google OR-Tools VRP Soft-Priority Transit Cost ($C(i, j)$)
The Vehicle Routing Problem (VRP) solver optimizes visit ordering by minimizing total route expenditure. The cost function balances physical transit meters against clinical urgency using soft-priority penalties:

$$C(i, j) = D_{\text{meters}}(i, j) + \left(10.0 - S_{\text{risk}}(j)\right) \times P_{\text{detour}}$$

where:
- $D_{\text{meters}}(i, j) = \lfloor D_{\text{adj}}(i, j) \times 1000 \rfloor$ represents physical road distance in meters.
- $S_{\text{risk}}(j) \in [1.0, 10.0]$ is patient $j$'s composite clinical risk score.
- $P_{\text{detour}} = 2000$ represents a $2\text{ km}$ equivalent penalty factor per point of unaddressed clinical risk, ensuring critical cases ($\text{Risk} \to 10$) are scheduled earliest without inducing illogical geographic zig-zags.

### 3. Rothfusz Heat Index Formulation ($\text{HI}_C$)
Maternal thermoregulation is vulnerable to heat stress. Ambient temperature ($T_C$) and relative humidity ($\text{RH}$) from Open-Meteo are converted to apparent heat index via the National Weather Service (NWS) Rothfusz regression approximation:

$$T_F = 1.8 \, T_C + 32$$

$$\text{HI}_F = 0.5 \left(T_F + 61.0 + 1.2(T_F - 68.0) + 0.094\,\text{RH}\right)$$

$$\text{HI}_C = \frac{\text{HI}_F - 32}{1.8}$$

When $\text{HI}_C > 35.0^\circ\text{C}$ or ambient $\text{PM}_{2.5} > 100\,\mu\text{g/m}^3$, environmental compounding multipliers are applied to the clinical risk evaluation.

### 4. Multi-Factor Clinical Risk Scoring & Longitudinal Trend Compounding
The system synthesizes baseline vitals, historical EHR shifts, and environmental stressors into a bounded composite score:

$$S_{\text{composite}} = \min\left(10.0, \, \left(S_{\text{base}} + \Delta S_{\text{EHR}}\right) \times \prod_{k} M_{\text{env}, k}\right)$$

where:
- $S_{\text{base}} = 1.0$ (baseline) $+ 3.0$ (Stage 1 Hypertension) $+ 5.0$ (Severe Hypertension / Preeclampsia) $+ 2.0$ (Anemia) $+ 4.0$ (Severe Anemia) $+ 2.0$ (Elevated Glucose) $+ 4.0$ (Gestational Diabetes) $+ 1.5$ (Symptom Complaints).
- $\Delta S_{\text{EHR}} = +2.0$ if $\Delta\text{Hb} \le -1.5\text{ g/dL}$ (longitudinal hemoglobin drop) $+ 2.0$ if $\Delta\text{SBP} \ge +20\text{ mmHg}$ or $\Delta\text{DBP} \ge +15\text{ mmHg}$ (blood pressure surge).
- $M_{\text{env}, k}$ applies compounding multipliers: Extreme Heat ($\text{HI}_C > 35^\circ\text{C} \implies \times 1.3$) and High Particulates ($\text{PM}_{2.5} > 100\,\mu\text{g/m}^3 \implies \times 1.2$).
- **Stratification Thresholds:** `LOW` ($[1.0, 4.0)$), `MODERATE` ($[4.0, 7.0)$), `HIGH` ($[7.0, 9.0)$), and `CRITICAL` ($[9.0, 10.0]$).

---

## Unified Technology Stack

| Domain | Subsystem | Technologies | Functional Specification |
| :--- | :--- | :--- | :--- |
| **Frontend & Digital Channels** | Web Portals & Dashboards | Next.js 14 (App Router), React, TypeScript | Role-based clinical portals (`/asha`, `/doctor`, `/admin`) with responsive UI, dynamic search, and patient directory management |
| | Design, Layout & Motion | Tailwind CSS, Framer Motion, Lucide React | High-contrast clinical visual hierarchy, fluid micro-interactions, modal overlays, and accessible status indicators |
| | Real-Time Client Transport | Socket.IO Client | Sub-second listener binding for `new_risk_assessment`, `emergency_alert`, and live chat message streaming |
| | Progressive Web App (PWA) | Web Manifest (`manifest.json`), Service Worker (`sw.js`) | Standalone home-screen installation on mobile viewports; network-first caching strategy for offline operational resilience |
| | Mobile Patient Channel | Telegram Bot API, `telegram_poller.py` | Universal patient access requiring no app download; handles 7 Indic languages, voice note receipt, and prescription delivery |
| **Orchestration & Clinical Engine** | API Gateway & Web Server | FastAPI (Python 3.10+), Uvicorn, ASGI | High-performance asynchronous REST backend orchestrating intake endpoints, auth handshakes, and event routing |
| | Real-Time Event Engine | Python-SocketIO (`python-socketio[asgi]`) | Bidirectional WebSocket server broadcasting priority RED emergency alerts and multi-user chat threads |
| | Multi-Agent Orchestration | LangGraph (`StateGraph`), LangChain Core | State-driven multi-agent execution pipeline with conditional routing, tool binding, and `MemorySaver` HITL checkpointing |
| | Primary LLM Provider | Groq API (`openai/gpt-oss-120b`) | Primary high-throughput inference engine producing structured Pydantic `GuidanceOutput` representations |
| | Fallback LLM Providers | Groq (`qwen/qwen3.6-27b`) → Google Gemini (`gemini-2.5-flash`) | Automatic multi-tier failover mechanism activated on rate limits, quota exhaustion, or API connectivity faults |
| **Indic AI & Environmental APIs** | Indic Speech-to-Text (STT) | Sarvam AI (`saaras:v3`) | High-accuracy speech transcription for Indian languages from `.oga` / `.wav` voice recordings |
| | Clinical Entity Extraction | Sarvam AI (`sarvam-30b`) | Zero-shot structured JSON extraction parsing free-form ASHA vocal observations into validated clinical fields |
| | Audio Conversion Pipeline | `ffmpeg` | In-memory / tempfile conversion of Telegram `.oga` Opus audio streams to linear 16-bit PCM `.wav` format |
| | Multilingual Translation | Google Gemini 2.5 Flash + Groq Fallback | Dynamic multi-key rotational translation across Hindi, Marathi, Kannada, Telugu, Tamil, Bengali, and English |
| | Meteorological & Air Quality | Open-Meteo Weather API & Air Quality API | Real-time coordinate-based extraction of temperature, apparent temperature, relative humidity, and $\text{PM}_{2.5}$ / $\text{PM}_{10}$ |
| | Geolocation Services | OpenStreetMap Nominatim API | Reverse-geocoding GPS coordinates into human-readable rural administrative blocks, districts, and villages |
| **Optimization & Operations** | Route & Shift Optimization | Google OR-Tools (`pywrapcp`, `RoutingModel`) | Solves Vehicle Routing Problem (VRP) with custom cost callbacks balancing Haversine distances against clinical risk scores |
| | Navigation Integration | Google Maps Universal URLs | Generates deep-linked turn-by-turn navigation URLs with auto-selected travel modes (`walking` vs. `two-wheeler`) |
| **Database, Security & Tracing** | Cloud Database (Production) | Serverless PostgreSQL via Neon Cloud, SQLModel | Scalable cloud PostgreSQL with connection pooling, automated migrations, and AWS EBS AES-256 storage encryption |
| | Local Database (Edge / Dev) | SQLite, SQLCipher (`pysqlcipher`) | Lightweight zero-config development database with full-file AES-256 encryption when `SQLCIPHER_KEY` is provided |
| | Interoperability Standards | HL7 FHIR (`BaseEHRProvider`, `MockFHIRProvider`) | Clinical observation payloads utilizing LOINC codes (`85354-9` for Blood Pressure, `718-7` for Hemoglobin) |
| | Cryptographic Authentication | PyJWT (HS256), Passlib (PBKDF2-HMAC-SHA256) | Stateless 24-hour bearer tokens, NIST-compliant password hashing (100,000 iterations), and role-based access control |
| | Patient Referral Sharing | `qrcode` (Python), Time-Limited JWTs | Generates secure, encrypted 24-hour QR codes allowing inter-facility clinicians to inspect patient records |
| | Observability & Tracing | Arize Phoenix, OpenInference, OpenTelemetry | Distributed tracing collector (`http://localhost:6006`) tracking multi-agent graph traversal, latency, and LLM evaluations |
| | Offline Queue Engine | Redis (`RPUSH`/`BLPOP`) / `EmbeddedQueueRegistry` | Dual-mode resilient event queue with exponential backoff retry to buffer outbound notifications during network loss |

---

## Security, Interoperability & Clinical Privacy

- **Personally Identifiable Information (PII) Isolation**: Raw phone numbers, patient names, and Telegram chat IDs are stripped at the API boundary. The multi-agent LangGraph orchestrator processes only pseudonymized identifiers (`mother_id`), masking names as `[PATIENT_ANONYMOUS]` within LLM context prompts.
- **Role-Based Access Control (RBAC)**: Enforced bi-directionally at both the FastAPI API layer via `HTTPBearer` dependencies and at the Next.js middleware boundary (`middleware.ts`). Restricts clinical actions across three distinct roles: `admin`, `doctor`, and `asha`.
- **NIST-Standard Password Hashing**: Utilizes PBKDF2 with HMAC-SHA256, a 16-byte cryptographically secure salt, and 100,000 iterations to withstand brute-force precomputation attacks.
- **Dual-Tier Encryption Architecture**:
  - *Cloud Production*: Neon Serverless PostgreSQL enforces SSL/TLS in transit and hardware-level AES-256 encryption at rest across AWS EBS volumes.
  - *Edge / Offline Fallback*: SQLite database files can be encrypted end-to-end with 256-bit AES via SQLCipher integration (`SQLCIPHER_KEY`).
- **Cryptographic Referral QR Tokens**: Inter-facility patient records are shared via time-delimited (24-hour) JWT tokens encoded as QR codes. Unauthorized scans automatically redirect to authenticated clinical login screens before decrypted vitals are returned.
- **HL7 FHIR & Open Health Interoperability**: Built with a modular `BaseEHRProvider` interface emitting standardized FHIR JSON observation bundles with recognized LOINC identifiers, providing an architectural blueprint for integration into India's Ayushman Bharat Digital Mission (ABDM) and hospital EHR systems.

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
│   │   ├── asha-maternal-dashboard.jpg
│   │   ├── doctor-consultation-qr.png
│   │   └── admin-orchestrator.jpg
│   ├── architecture.png         # Legacy system architecture diagram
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
*Phoenix UI will be accessible at: `http://localhost:6006`*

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

## Impact Metrics & Target Outcomes

| Outcome Metric | Baseline Operational Target | Clinical Significance |
| :--- | :--- | :--- |
| **Emergency RED Alert Latency** | **< 2.0 Seconds** (via Socket.IO WebSockets) | Guarantees immediate notification across frontline workers and physicians upon detection of critical hemorrhage or eclampsia symptoms. |
| **Early Complication Detection Window** | **24 to 72 Hours** prior to acute manifestation | Longitudinal vital drift tracking alerts clinicians before high-risk preeclampsia or severe anemia causes irreversible organ damage. |
| **Frontline Travel Efficiency** | **20% to 35% Reduction** in transit overhead | Google OR-Tools VRP route scheduling minimizes unnecessary transit distance while ensuring high-risk mothers receive prioritized morning visits. |
| **Linguistic Inclusivity** | **7 Major Indic Languages** (900M+ native speakers) | Eliminates literacy and technological barriers by enabling voice-first symptom reporting over basic Telegram without specialized app installs. |
| **Clinical Decision Auditability** | **100% Human-in-the-Loop** verification | Prevents hallucinated or unauthorized therapeutic plans by requiring clinician confirmation before final care-plan emission. |

---

*MatruKavach AI — Built to protect every mother. Powered by Multi-Agent AI. Delivered to the frontline.*
