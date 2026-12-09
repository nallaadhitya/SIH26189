# THE THIRD EYE
### AI-Powered Criminal Network Analysis & Investigation Platform
**Smart India Hackathon (Problem Statement 189) — Law Enforcement Intelligence Workstation**

[![Platform Status](https://img.shields.io/badge/Status-Operational-emerald)](#)
[![Python](https://img.shields.io/badge/Python-3.13-blue)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-2.0.0-teal)](#)
[![React](https://img.shields.io/badge/React-18-cyan)](#)
[![TailwindCSS](https://img.shields.io/badge/Tailwind-CSS%20Pure%20DIV%20Grids-purple)](#)
[![Graph](https://img.shields.io/badge/Graph-NetworkX%20%2B%20Cytoscape.js-amber)](#)

---

## 1. Executive Summary

**THE THIRD EYE** is an end-to-end, production-ready law enforcement intelligence workstation built for **Smart India Hackathon (Problem Statement 189)**. The platform ingests 13 relational datasets spanning call detail records (CDR), Hawala banking transactions, ANPR traffic cameras, court records, and social media ties, transforming fragmented police data into an interactive, multi-dimensional criminal syndicate graph.

The system incorporates **Explainable AI (XAI)**, machine learning anomaly detection (**Isolation Forest** and **3-Sigma statistical thresholds**), **RapidFuzz** entity resolution with Indian phone and name normalization, dynamic field evidence injection, an isolated **Citizen Crime Reporting Portal** with mock OTP verification, and a read-only **Claude AI Investigation Assistant**.

---

## 2. Pre-Seeded Law Enforcement Credentials

| Role | Username | Password | Station & Badge | Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **Administrator** | `admin_demo` | `Admin@ThirdEye2026` | CID Central Command (`ADM-001`) | Full system management, user provisioning, immutable audit trail, dataset verification |
| **Senior Investigator** | `investigator_demo` | `Investigate@ThirdEye2026` | Cyber & Organized Crime (`IPS-TG-4491`) | 3-pane intelligence suite, Cytoscape graph canvas, timeline, Claude AI Assistant, dynamic evidence injection |
| **Station Constable** | `constable_demo` | `Constable@ThirdEye2026` | Station Intake Desk (`HC-CYB-1082`) | Manual FIR registration, 13-dataset CSV batch ingestion, citizen report quarantine verification queue |
| **Citizen (Public)** | *(No login needed)* | *(Mock OTP via SMS)* | Public Portal | File crime reports, verify phone via OTP, track report status via `TRD-2026-XXXXXX` |

---

## 3. Core Architectural Modules

### 3.1 Citizen Crime Reporting Portal (`/report-crime`)
- **Quarantine Security Isolation**: Public citizen submissions are stored in an isolated store (`PUBLIC_REPORTS_STORE`). They **NEVER** directly modify official police FIR registries or the active investigation network graph until reviewed by an officer.
- **Contact Ownership Verification**: 6-digit mock OTP verification ensuring the citizen owns the provided mobile number.
- **Reference Tracking**: Unique reference ID generator (`TRD-2026-XXXXXX`) allowing citizens to track progress without exposing confidential police case notes.
- **Duplicate & Anomaly Screening**: Automatic heuristic screening for duplicate entries, nocturnal timings, and high-loss financial claims.

### 3.2 Constable Intake & Verification Queue
- **Quarantined Report Queue**: Review citizen reports categorized by priority (`CRITICAL`, `HIGH`, `STANDARD`) with urgency reason chips.
- **Officer Workflows**:
  - `VERIFY`: Mark report details as verified by intake personnel.
  - `REQUEST_INFO`: Request clarification or supplementary documents from the citizen.
  - `REJECT`: Reject non-cognizable or spam reports with formal written justification.
  - `CONVERT_TO_FIR`: Automatically registers an official Case FIR (`CASE-YYYY-XXXX`), updates the database, and **rebuilds the master NetworkX graph in real-time**.
- **13-Dataset Batch Ingest**: Upload and normalize all 13 official police tables with real-time RapidFuzz entity merge statistics.

### 3.3 Investigator 3-Pane Workstation
- **Left Pane (Entity Directory)**: Real-time filterable directory of persons, vehicles, bank accounts, and locations with degree and betweenness metrics.
- **Center Pane (Dual Mode)**:
  - **Interactive Cytoscape Canvas**: Force-directed network graph visualizing syndicate clusters (Louvain community detection), high-betweenness Hawala bridges, and anomalous edges.
  - **Chronological Timeline**: Multi-stream cross-dataset chronology tracking movements, calls, transactions, and court outcomes.
- **Right Pane (Explainable AI Dossier)**:
  - **Composite Risk Score (0-100)**: Weighted formula: Degree Hub (30%) + ML Anomaly (25%) + Betweenness Bridge (25%) + Prior Criminal History (20%).
  - **Golden-Hour Prioritization**: 72-hour operational urgency counter with factor reasoning and actionable police checklists.
  - **Evidence vs AI Lead Distinctions**: Clear visual badges (`RECORDED FACT`, `VERIFIED POLICE RECORD`, `AI-GENERATED LEAD`, `UNVERIFIED PUBLIC REPORT`).

### 3.4 Claude AI Investigation Assistant
- **Secure Read-Only Tool Execution**: Executes controlled backend tools (`find_shortest_path`, `search_transactions`, `get_anomalies`, `get_case_timeline`, `get_golden_hour_assessment`).
- **Structured Response Format**:
  - Synthesized Executive Summary
  - Recorded Police Facts
  - Discovered Syndicate Connections
  - AI-Generated Leads
  - Recommended Police Next Actions
  - Consulted Data Sources
  - Mandatory Legal Disclaimer: *"CONFIDENTIAL AI INVESTIGATIVE LEAD - REQUIRES INDEPENDENT POLICE VERIFICATION"*

### 3.5 Administrator Console & Audit Trail
- System-wide operational metrics (active nodes, edges, quarantined submissions, users).
- User provisioning and role assignment matrix (`admin`, `investigator`, `constable`, `public`).
- Immutable append-only audit trail logging all logins, report actions, evidence injections, and AI queries.
- Dataset integrity dashboard monitoring all 13 relational tables.

---

## 4. Technology Stack & Architectural Constraints

- **Backend**: Python 3.13, FastAPI, NetworkX, Scikit-Learn, Pandas, NumPy, RapidFuzz, PyJWT.
- **Frontend**: React 18, Vite, Tailwind CSS, Lucide React, Cytoscape.js.
- **Strict UI Architecture**: Strictly **0 HTML `<table>`, `<tr>`, or `<td>` tags** throughout the frontend. 100% responsive `div`-based CSS grids and flexbox structures.
- **Security & RBAC**: PBKDF2 password hashing, cryptographically signed HS256 JWT bearer tokens, role checks enforced exclusively on backend routes.

---

## 5. Local Setup & Execution Guide

### Prerequisites
- Python 3.11+ (Python 3.13 recommended)
- Node.js 18+ and npm

### Backend Installation & Startup
```bash
# 1. Clone or navigate to the repository
cd SIH189

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Launch FastAPI backend on port 8000
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```
Backend API will be live at `http://127.0.0.1:8000` (API Docs at `http://127.0.0.1:8000/docs`).

### Frontend Installation & Startup
```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install dependencies
npm install

# 3. Start Vite development server
npm run dev -- --host 127.0.0.1 --port 5173
```
Frontend Web Application will be live at `http://127.0.0.1:5173`.

### Automated Verification Test Suite
Run the comprehensive test suite validating all 8 functional phases:
```bash
python -m backend.test_pipeline
```

---

## 6. Supported Relational Datasets (13 Tables)

1. `people.csv` — Primary subjects, code names, aliases, and Aadhaar links.
2. `organizations.csv` — Front companies, shell corporations, and Hawala routing hubs.
3. `addresses.csv` — Geo-coordinates, stash houses, and registered operational hubs.
4. `criminal_records.csv` — CCTNS prior conviction histories and active warrants.
5. `fir_crime_reports.csv` — Registered police First Information Reports.
6. `cctv_anpr_information.csv` — Highway ANPR cameras, toll plaza sightings, and timestamps.
7. `previous_cases.csv` — Historical syndicate case files and cross-jurisdiction linkages.
8. `court_records.csv` — Bail statuses, judicial orders, and trial outcomes.
9. `phone_call_metadata.csv` — Telecom CDR logs, cell tower identifiers, and call durations.
10. `email_communication_metadata.csv` — PGP email exchanges and encrypted chat logs.
11. `social_media_relationships.csv` — OSINT network ties and digital communication handles.
12. `bank_transactions.csv` — Mule account ledgers, RTGS/IMPS logs, and Hawala spikes.
13. `vehicle_registrations.csv` — Vahan national registry and ownership transfers.

---

## 7. Legal & Ethical Compliance Disclaimer

> **IMPORTANT NOTICE FOR LAW ENFORCEMENT PERSONNEL:**  
> All algorithmic outputs, anomaly flags, network centrality rankings, and synthesized AI leads generated by **THE THIRD EYE** constitute intelligence leads only. Under the Indian Evidence Act and Code of Criminal Procedure (CrPC), AI leads **DO NOT** substitute for judicial evidence and require independent police verification before executive action, search, seizure, or arrest.
