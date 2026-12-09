# THE THIRD EYE — Project architecture, data, ML, and file analysis

Analysis date: 30 October 2026. This report describes the implementation present in this workspace, including runtime checks, rather than treating documentation claims as implemented features.

## 1. Overall assessment

THE THIRD EYE is a substantial educational investigation prototype: a React workstation, a FastAPI service, CSV ingestion, entity resolution, heterogeneous graph analytics, role-based workflows, citizen reporting, and a separate reproducible ML experiment.

It is suitable for demonstrating these concepts after correcting several correctness problems. It is not production-ready: application state is in memory; identities are over-merged; demo evidence and urgency appear as operational results; and anomaly metadata is lost in several graph readers. The main README's production-ready, immutable-audit, Claude-integration, 0–100-risk, and comprehensive-dataset claims exceed the implementation.

The clearest technically defensible ML work is the isolated transaction benchmark. Its preprocessing, normal-only model fitting, validation threshold selection, and held-out metrics are clearly separated.

## 2. Scope and verification

The review mapped the first-party backend, frontend components, configuration, documentation, all 13 source datasets, the evaluation dataset, the frontend backup, and generated outputs. Code inspection focused on execution paths, data transformations, endpoint contracts, and ML methodology. Dependency internals and compiled assets were treated as generated/vendor material, not reviewed line by line. This was not a browser accessibility or visual audit.

The workspace has no Git repository metadata accessible at its root. No application source fixes were made during this analysis. The build regenerated frontend distribution output; diagnostic application mutations happened only in separate Python processes and were not persisted to the source CSVs.

## 3. Actual architecture

```mermaid
flowchart TD
  CSV[13 fictional CSV datasets] --> Loader[DataLoader: read and enrich]
  Loader --> Demo[Replace first 20 identities; add showcase cases and events]
  Demo --> Resolver[Entity resolution: exact identifiers and fuzzy names]
  Demo --> Detector[Live transaction Isolation Forest and communication rules]
  Resolver --> Graph[NetworkX MultiDiGraph]
  Detector --> Graph
  Graph --> Metrics[Centrality, PageRank, communities, priority scores]
  Metrics --> API[FastAPI and Pydantic contracts]
  API --> React[React workstation and Cytoscape]
  Public[Citizen portal and demo OTP] --> Quarantine[In-memory public report store]
  Quarantine --> Review[Constable verification]
  Review --> FIR[FIR conversion and new person]
  FIR --> Loader
  Evidence[Investigator field evidence] --> Graph
  EvalCSV[Separate synthetic evaluation CSV] --> Experiment[Train / validation / test experiment]
  Experiment --> Cache[Process-local cached evaluation API]
  Cache --> React
```

The backend is a modular monolith. It initializes its loader, resolver, detector, graph, and assistant at module import. All routes share those mutable singleton objects. There is no implemented SQL database, graph database, queue, worker service, model registry, or external LLM service.

The frontend uses React state, direct `fetch` calls, and the browser History API. Development requests under `/api` are proxied by Vite to port 8000. Production hosting must separately provide an API reverse proxy and SPA route fallback; the development proxy does not configure production hosting.

### Main user flows

1. Police login validates a seeded or administrator-created user, returns a signed JWT, and stores the session in browser local storage. Protected APIs authenticate the token and look up the current user/role in the backend registry.
2. Investigator case selection fetches the case graph and dossier. Other panels fetch timelines, urgency, entity profiles, and ML results. Evidence injection adds a graph relationship and recalculates metrics.
3. Constable intake submits a rich FIR or one CSV dataset at a time. The loader is modified in memory and the entire master graph is rebuilt.
4. A citizen obtains and verifies a demo OTP, then submits a report to a quarantined in-memory store. A constable must verify it before FIR conversion. Public status responses omit the full confidential report.
5. The assistant dispatches keywords to local Python tools and response templates. It does not call Claude or another language model.

## 4. Dataset inventory and relationships

[README.txt](./README.txt) explicitly states that the records are fictional and educational. Each of the 13 root CSVs has exactly 200 data rows: 2,600 source records in total. Profiling found no empty cells or duplicate primary IDs in those files. The person, vehicle, and FIR foreign-key columns checked all referenced existing source IDs. These checks establish basic structural consistency, not semantic realism or correctness of downstream joins.

| Dataset | Fields | Current use |
|---|---|---|
| [people.csv](./people.csv) | person_id, name, age, gender | Identity source; enriched and resolved into Person nodes |
| [organizations.csv](./organizations.csv) | organization_id, organization_name, type, city | Organization nodes, with no implemented relationship edges |
| [addresses.csv](./addresses.csv) | address_id, person_id, street, city, state, pincode | Loaded; not joined into graph residence/address edges |
| [criminal_records.csv](./criminal_records.csv) | record_id, person_id, offence, case_status, record_date | Criminal-history component of priority scoring |
| [fir_crime_reports.csv](./fir_crime_reports.csv) | fir_id, crime_type, incident_datetime, location, victim_id, suspect_id, status | First 15 become selectable cases; not full graph FIR relationships |
| [cctv_anpr_information.csv](./cctv_anpr_information.csv) | observation_id, camera_id, timestamp, location, vehicle_id, person_id, event_type | Person/vehicle sighting edges and timeline events |
| [previous_cases.csv](./previous_cases.csv) | previous_case_id, person_id, case_type, case_year, case_status, related_fir_id | History counts and dossier counts |
| [court_records.csv](./court_records.csv) | court_record_id, case_id, fir_id, person_id, hearing_date, case_stage, outcome | Loaded; not incorporated into current graph/timeline construction |
| [phone_call_metadata.csv](./phone_call_metadata.csv) | call_id, caller_id, receiver_id, timestamp, duration_seconds, tower_location, call_type | Directed CALLS edges, rule scores, timelines |
| [email_communication_metadata.csv](./email_communication_metadata.csv) | communication_id, sender_id, receiver_id, timestamp, communication_type, subject_or_topic, attachment_flag | Loaded; no email graph/timeline edges implemented |
| [social_media_relationships.csv](./social_media_relationships.csv) | relationship_id, person_id, connected_person_id, platform, relationship_type, first_seen | ASSOCIATED_WITH edges |
| [bank_transactions.csv](./bank_transactions.csv) | transaction_id, from_person_id, to_person_id, transaction_datetime, amount_inr, transaction_type, status | Live anomaly model, TRANSFERRED_MONEY edges, timelines |
| [vehicle_registrations.csv](./vehicle_registrations.csv) | vehicle_id, registration_no, owner_id, vehicle_type, registration_date, status | Vehicle nodes and ownership edges |

The actual source person schema contains no phone, Aadhaar/national ID, alias, city, or address reference. The loader manufactures several of these attributes. The address table contains no latitude/longitude. Transaction records identify people rather than real bank accounts or account ownership. No BankAccount nodes were created from the supplied dataset in the measured startup graph.

### Loader transformations

[data_loader.py](./backend/data_loader.py) replaces the first 20 person names/aliases/genders with predefined personas. It generates missing phone numbers and national IDs, assigns a cyclic address ID, adds three showcase cases, inserts two transfers of INR 2,850,000 and INR 2,700,000, and inserts one 38-second nocturnal call.

The resulting in-memory startup totals are 202 transactions, 201 calls, and 18 selectable cases: three showcase cases plus the first 15 FIRs. The remaining source FIRs are loaded but not independently selectable through the initial case index. Most source metadata is retained only where explicitly copied; person enrichment does not preserve arbitrary input fields such as city.

The original bank data ranges from INR 2,944 to INR 499,905, averaging INR 238,069.70. Thus the multi-million showcase transfers strongly influence the anomaly demonstration. The original call durations range from 16 to 3,597 seconds, averaging 1,783.51 seconds. These are small, synthetic datasets, without verified outcome labels for live crime/anomaly detection.

## 5. Entity resolution

[entity_resolution.py](./backend/entity_resolution.py) standardizes names, strips honorifics, normalizes phone numbers, and resolves identities using:

- Exact national ID match, assigned confidence 99%.
- Exact normalized phone match, assigned confidence 98%.
- Name/alias token-sort similarity of at least 0.88, without mandatory corroborating context.
- Similarity of at least 0.82 when city also matches.

The confidence values are heuristic badges, not calibrated probabilities. Fuzzy matching accepts the first qualifying entity rather than selecting a globally best candidate or clustering with conflict constraints. The docstring's shared-address/context description is stricter than the implemented high-similarity branch.

**Measured problem:** 200 source people resolve to only 34 Person nodes, producing 166 merge records on a fresh startup. Generic names such as `Person_0021` and `Person_0022` merge even without shared identifiers. This distorts ownership, communications, prior-history attribution, community structure, and risk. Distinct exact identifiers do not prevent a fuzzy-name merge. When a merge adds a new phone or national ID, the lookup indexes are not updated to retain that alternative identifier for later rows.

Use corroborating independent attributes, reject conflicting strong identifiers, preserve every source identity and merge provenance, and require review for ambiguous fuzzy matches. Synthetic sequence names should not drive person matching.

## 6. Graph construction and analytics

[graph_engine.py](./backend/graph_engine.py) stores events in a directed multigraph, so several calls/transfers can connect the same pair. Metadata is held in parallel dictionaries. It projects events into a simple directed weighted graph for analytics, then into an undirected graph for Louvain communities.

### Measured startup graph

| Item | Count |
|---|---:|
| Total nodes | 439 |
| Person nodes | 34 |
| Organization nodes | 200 |
| Vehicle nodes | 200 |
| Location nodes | 5 |
| BankAccount nodes | 0 |
| Total event edges | 1,203 |
| OWNS_VEHICLE | 200 |
| TRANSFERRED_MONEY | 202 |
| CALLS | 201 |
| SIGHTED_AT | 400 |
| ASSOCIATED_WITH | 200 |
| Anomalous event edges | 28 |
| Nodes marked anomalous | 0 |

Organization nodes are isolated because no affiliation/ownership table or inferred organization edges are used. The analytics projection is built from edges and therefore omits isolated nodes. The measured showcase subgraph contained 33 nodes and 334 aggregated edges, with seven bridge nodes.

Implemented analytics include degree centrality, weighted directed betweenness, weighted PageRank, Louvain communities at resolution 2.0, and a top-percentile betweenness bridge indicator.

Case extraction includes assigned suspects and up to 30 prioritized first-hop neighbors. Although its signature accepts `max_hops=2`, it does not execute a general two-hop traversal. If a case context is small, it inserts global high-degree nodes, which can introduce unrelated entities. Case priority itself is more carefully scoped to assigned subjects.

Parallel events are aggregated by source, target, and relationship for display. Amounts and call durations are summed, but only a representative timestamp/explanation survives. Displayed aggregate transfers must therefore be distinguished from individual evidence events.

### Risk scoring implementation

The raw node formula is:

`100 × [0.30 × min(1, degree × 8) + 0.25 × anomaly + 0.25 × min(1, betweenness × 12) + 0.20 × min(1, history_count / 4)]`

The final stored score is `60 + 0.20 × raw_score`, bounded to 60–80. This differs from the README's ordinary 0–100 interpretation. Measured startup scores ranged from 60.8 to 72.4. A case combines 60% average subject score with 40% highest subject score. With nonempty subjects constrained to 60–80, the current `HIGH >= 55` rule makes ordinary cases at least HIGH regardless of supporting evidence strength.

The dossier's displayed contribution breakdown does not reproduce this formula: it uses different scaling, a constant history average of 20, and omits the final compression. It should not be presented as a mathematical explanation of the final score.

NetworkX treats betweenness edge weights as path distances, while the code increases transaction weight with amount and repeated interactions. If these weights are intended to represent relationship strength, they need a separately defined distance transformation. Shortest-path tools instead use an unweighted undirected traversal.

## 7. Live ML and heuristic detection

[anomaly_detector.py](./backend/anomaly_detector.py) fits a 120-tree Isolation Forest with contamination 0.08 and seed 42 on the current transaction batch. Its inputs are log amount, nighttime indicator (23:00–05:59), sine hour, and cosine hour, standardized on that same batch.

It min-max normalizes the batch's decision scores into relative anomaly values. An event is flagged when the normalized score is at least 0.75, or when an amount spike occurs at night. A spike means amount at least INR 1,000,000 or z-score at least 3. A spike also imposes a minimum returned score of 0.85 even when the Boolean flag is false, so the returned score and flag can disagree.

The live detector is exploratory batch scoring; it has no held-out live-data validation, persisted model artifact, calibrated probability, drift monitoring, or stable cross-batch score scale. Contamination 0.08 does not mean the custom final flag logic will flag exactly 8% of transactions.

Communication anomalies are rules: baseline 0.2, add 0.4 at night, add 0.3 for nighttime calls under 45 seconds, add 0.25 for calls over 30 minutes, then flag at 0.65. A second Isolation Forest is constructed as `call_model` but never trained or used. Despite the method's wording, it does not measure tower hops or actual multi-call bursts. Entity mean scores are returned from both detectors but are not integrated into graph node scoring.

## 8. Independent ML experiment

[ml_experiment.py](./backend/ml_experiment.py) reads [transaction_anomaly_evaluation.csv](./evaluation_data/transaction_anomaly_evaluation.csv), independent of the live datasets and demo injections. It contains 680 deterministic synthetic rows generated with seed 2026.

| Split | Normal | Anomalous | Purpose |
|---|---:|---:|---|
| Train | 300 | 0 | Fit scaler and models |
| Validation | 120 | 40 | Select an alert threshold for each model |
| Test | 160 | 60 | Report final model quality |

All three models use the same four amount/time features. The scaler is fitted only on train data; IDs, scenario names, labels, and split metadata are excluded. A threshold maximizes validation F1, breaking ties toward fewer alerts. Higher scores consistently mean more unusual activity. Validation labels make operating-point selection supervised even though model fitting is one-class.

| Model | Configuration | Precision | Recall | F1 | Balanced accuracy | ROC-AUC | Average precision | TN / FP / FN / TP |
|---|---|---:|---:|---:|---:|---:|---:|---|
| Isolation Forest | 120 trees, contamination 0.08, seed 2026 | 0.6604 | 0.5833 | 0.6195 | 0.7354 | 0.7823 | 0.6759 | 142 / 18 / 25 / 35 |
| Local Outlier Factor | novelty=True, 20 neighbors, contamination 0.08 | 0.5312 | 0.5667 | 0.5484 | 0.6896 | 0.7693 | 0.6534 | 130 / 30 / 26 / 34 |
| One-Class SVM | RBF kernel, nu 0.08, gamma=scale | 0.6154 | 0.5333 | 0.5714 | 0.7042 | 0.7235 | 0.6297 | 140 / 20 / 28 / 32 |

These quality values were reproduced during this analysis and match the existing ML report. Isolation Forest has the highest reported F1 and ROC-AUC on this synthetic test set; this is descriptive, not a test-set model-selection procedure or real-world accuracy claim. It misses 25 of 60 synthetic anomalies and generates 18 false positives among 160 normal test rows.

The benchmark is a useful baseline, but its small sample, scenario-generated labels, overlapping amount/time distributions, lack of external validation, and nonchronological split design limit generalization. Nighttime is a repeated concept across three of the four features. Contextual laundering, structuring, account ownership, transaction sequences, and network roles cannot reliably be established from these inputs alone. Average Precision is correctly reported separately from trapezoidal PR-AUC.

Historical transaction, call, and time-bounded graph feature extractors exist and have targeted tests. They are future capabilities, not features used by the current experiment or the deployed live Isolation Forest. Their boundary behavior also needs strengthening for malformed windows and nonfinite historical numeric values before operational use.

The evaluation API caches its first computed result with `lru_cache`; it does train on the first request per process, then reuses the result. It has no persisted experiment artifact or cache invalidation when the CSV changes.

## 9. Prioritized defects and architectural gaps

### Critical correctness and trust problems

1. **Entity over-merging:** 200 people become 34 identities. This contaminates most graph outputs. See [entity_resolution.py](./backend/entity_resolution.py) and the measurements above.
2. **Node anomaly propagation is broken:** NetworkX multigraph edge keys are not present inside edge attribute dictionaries. Metric recalculation reads `data.get("key")` without requesting keys. All 439 nodes consequently have anomaly score 0.15 and none is anomalous despite 28 flagged edges. The same lookup defect makes all nine measured P0001 profile connections display `LINKED_TO`, and shortest-path property retrieval loses evidence metadata. Case edge aggregation already contains a correct mapping-key fallback; other readers need equivalent handling. See [graph_engine.py](./backend/graph_engine.py) and [main.py](./backend/main.py).
3. **Public reporter identity is reused as suspect identity:** FIR conversion passes the citizen's contact number as the new suspect's phone. Exact phone matching can merge reports or associate a reporter's identity with suspects. Keep complainant/reporter and suspect fields separate. See [main.py](./backend/main.py).
4. **Unsupported certainty and evidence:** The loader invents identities and events; dossiers supply fallback CCTV/CDR evidence and fixed confidence percentages; the assistant makes templated coordination claims. These outputs do not establish the stated events or confidence. Demo fixtures need explicit provenance and visibly separate operating modes. See [data_loader.py](./backend/data_loader.py), [main.py](./backend/main.py), and [ai_assistant.py](./backend/ai_assistant.py).
5. **Golden-hour assessment is hardcoded:** Every known case receives CRITICAL, 4.5 elapsed hours, and an active flag, even for old incidents. Case-list flags use a different hardcoded two-case list. The citizen prioritizer separately computes time but mixes naive/aware timestamps and does not reject future incidents. See [graph_engine.py](./backend/graph_engine.py) and [public_portal.py](./backend/public_portal.py).

### Reproduced functional failures

6. **Notes creation returns HTTP 500:** It calls `secrets.token_hex` without importing `secrets` in [main.py](./backend/main.py). Reproduced with an authenticated investigator.
7. **Graph rebuild drops injected evidence:** Injection adds links only to the current graph and a separate ledger. `build_master_graph()` clears nodes/edges without replaying the ledger. A diagnostic edge existed before rebuilding and disappeared afterward while its ledger entry remained. Timelines/dossiers can therefore disagree with the graph. See [graph_engine.py](./backend/graph_engine.py).
8. **Case scoping inserts arbitrary subjects:** Raw FIRs get P0002/P0003 added, and manual FIRs include P0001 plus a fixed P0005 victim. Small subgraphs can also include global high-degree entities. These choices create apparent investigative associations without source records. See [data_loader.py](./backend/data_loader.py) and [graph_engine.py](./backend/graph_engine.py).
9. **Ingestion lacks transactional validation:** Only the primary-ID column is required; malformed amounts can be appended before graph rebuilding fails. Duplicate IDs inside a single uploaded non-person batch are not removed because the existing-ID set is not updated during filtering. People uploads are resolved within the incoming batch, appended, then resolved again against the full loader; `people_by_id` and case indexes are not generally rebuilt. Uploaded FIRs do not automatically enter the case index. Fixed 94.5%/96% intake confidence badges are not measured. See [main.py](./backend/main.py).
10. **Unknown-case timeline returns HTTP 200:** The timeline route uses graph fallback behavior rather than rejecting an unknown case; this can expose unrelated fallback context. Notes also lack case-existence checks. Graph, dossier, and golden-hour APIs have stronger case validation. See [main.py](./backend/main.py).

### Security, persistence, and scaling

11. Users, reports, OTP sessions, FIR mutations, notes, audit logs, evidence, and graph state are process-local. Restarts lose changes; multiple workers maintain inconsistent copies. Audit logs are mutable Python dictionaries/lists with seeded demo events, not an immutable durable audit trail.
12. The JWT secret has a known development fallback, seeded credentials are exposed in the UI, logout only logs the event, and password changes do not revoke existing JWTs. OTPs are returned in API responses and prefilled in the UI; this demonstrates the flow but does not prove phone ownership. Add deployment-mode enforcement and real verification before exposure.
13. Login/OTP request rate limiting, upload size bounds, strong typed date/phone/email validation, and case-level access policies are absent. Most role checks are implemented, but investigators/constables can read broad datasets permitted to their role without station/case assignment filtering. Public tracking references are predictable and require no proof of ownership.
14. CORS permits all origins/methods/headers while enabling credentials. Restrict deployment origins. JWTs are stored in local storage and multiple legacy session keys, increasing session-state complexity and exposure to any future script injection.
15. Entity resolution is pairwise fuzzy matching in the worst case; exact weighted betweenness runs over the graph on rebuild; each mutation can retrain/recompute synchronously. Upload is an async route that then performs CPU-heavy work synchronously. Concurrent requests can observe partially rebuilt shared state.
16. Backend requirements use broad ranges without a lockfile; root/backend manifests are duplicated. The environment example advertises a database path that is never used. Copying it to `.env` alone does not load variables: no dotenv loader is configured in the app.

### Frontend and maintenance

17. Large UI modules combine forms, state, rendering, and reports: constable intake is 2,821 lines and the dossier panel is 1,221 lines. API/session logic is duplicated. Extract coherent form sections, service calls, and query hooks.
18. Frontend route guards do not explicitly exclude constables from the investigator route, although protected dossier/AI APIs still reject them. Some fetch paths log errors without clear user feedback; entity inspection does not first check HTTP status. A token/user verification response is not used to refresh stored role details.
19. Case fetches in the app lack cancellation/stale-response protection. Rapid selection can allow an older request to replace the new case display. The entity-inspector evidence callback discards its selected source ID, so it does not prefill the evidence form.
20. The production JS bundle is approximately 880 kB minified and 249 kB gzipped; the build warns about chunks over 500 kB. Lazy-load heavy role views/Cytoscape and separate chunks. Browser/mobile/accessibility behavior remains unverified; the fixed-width side panes merit narrow-screen checks.

## 10. Backend file map

| File | Responsibility and assessment |
|---|---|
| [main.py](./backend/main.py) | 1,256-line API composition, authentication endpoints, admin workflows, reports, ingestion, dossiers, entities, and ML endpoint. Too much business/report logic lives here; missing notes import and metadata lookups are concrete defects. |
| [data_loader.py](./backend/data_loader.py) | Reads all datasets, creates lookup indexes, injects showcase cases/events, and creates manual FIR/person records. Source enrichment and demonstration fixtures need separation. |
| [entity_resolution.py](./backend/entity_resolution.py) | Standardization, exact/fuzzy merging, canonical ID map, merge audit list. Matching thresholds currently over-collapse generic identities. |
| [graph_engine.py](./backend/graph_engine.py) | Time-window graph helper, multigraph building, metrics, subgraphs, evidence, paths, timelines, urgency. Core domain engine; metadata and evidence lifecycle need repair. |
| [anomaly_detector.py](./backend/anomaly_detector.py) | Live transaction Isolation Forest plus statistical/rule thresholds; communication rules. Call model is unused. |
| [ml_experiment.py](./backend/ml_experiment.py) | Synthetic generator, split validation, shared features, historical feature utilities, three-model evaluation, cached report, CLI. Independent from live scoring. |
| [ai_assistant.py](./backend/ai_assistant.py) | Read-only search/path/timeline tools and keyword dispatcher. Path questions default to P0001/P0002; finance searches are global, not case-scoped. No external AI integration. |
| [auth.py](./backend/auth.py) | PBKDF2 password hashing, demo registry, JWT encoding/decoding, current-user and role dependencies. A useful prototype boundary with deployment/security gaps. |
| [public_portal.py](./backend/public_portal.py) | Demo OTP expiry/attempt counters, one-use verification, quarantine store, report-priority and duplicate heuristics, two seeded reports. Duplicate screening mainly checks repeat contact, not semantic duplication. |
| [audit_logger.py](./backend/audit_logger.py) | In-memory newest-first audit list, seeded entries, simple filters. No durable append-only storage or tamper detection. |
| [schemas.py](./backend/schemas.py) | Pydantic request/response models. Many enums, dates, numeric bounds, and nested objects remain loose strings/dictionaries. |
| [test_pipeline.py](./backend/test_pipeline.py) | Executable eight-phase smoke test. Establishes representative component cooperation, not exhaustive correctness. |
| [test_api_security.py](./backend/test_api_security.py) | FastAPI TestClient role/workflow checks. Includes a separate case-risk test that is not called by its script entry point; test discovery is required to execute it. |
| [test_ml_experiment.py](./backend/test_ml_experiment.py) | Seven unittest tests covering determinism, split/feature isolation, metrics, repeated results, historical aggregates, and graph time windows. |
| [requirements.txt](./backend/requirements.txt) | Duplicate of the root dependency manifest. |

## 11. Frontend file map

All component links below point into the active frontend, not the backup.

| File | Responsibility and assessment |
|---|---|
| [main.jsx](./frontend/src/main.jsx) | Mounts React StrictMode, imports the active Tailwind stylesheet, and renders App. |
| [App.jsx](./frontend/src/App.jsx) | Manual routing, session/local-storage compatibility, guards, case fetches, selection state, modal wiring, role views. Central coordination is concentrated here. |
| [HomePage.jsx](./frontend/src/components/HomePage.jsx) | Landing screen, login entry, citizen-portal entry, workstation access. |
| [LoginModal.jsx](./frontend/src/components/LoginModal.jsx) | Login API, session persistence, prefilled demo account buttons. |
| [TopNav.jsx](./frontend/src/components/TopNav.jsx) | Navigation, case selection, search, refresh, identity badge, graph/timeline/assistant controls. |
| [PublicReportPortal.jsx](./frontend/src/components/PublicReportPortal.jsx) | OTP/report/tracking tabs. Demo OTP is displayed/prefilled; evidence is metadata, not binary file storage. |
| [ConstableIntake.jsx](./frontend/src/components/ConstableIntake.jsx) | Rich FIR editor, suspects/witnesses/property/evidence metadata, print view, CSV upload, report review/conversion. Large single component with many demo defaults. |
| [AdminDashboard.jsx](./frontend/src/components/AdminDashboard.jsx) | Overview, users and role/status updates, logs, dataset status, embedded ML evaluation. Dataset VERIFIED labels come from static backend declarations. |
| [EntityList.jsx](./frontend/src/components/EntityList.jsx) | Filters and selects entities from the supplied case subgraph; opens evidence entry. |
| [GraphCanvas.jsx](./frontend/src/components/GraphCanvas.jsx) | Cytoscape rendering, CoSE/concentric/circle/breadthfirst layouts, zoom/fit, neighbor highlighting, selection, tooltips. Recreates the graph instance on data/layout changes. |
| [NodeInspectorModal.jsx](./frontend/src/components/NodeInspectorModal.jsx) | Fetches entity profile and shows outgoing/incoming connections. Backend key lookup currently loses relationship details. |
| [EvidenceModal.jsx](./frontend/src/components/EvidenceModal.jsx) | Form for adding supported relationship types and optional amount/duration to the current case. |
| [InvestigationTimeline.jsx](./frontend/src/components/InvestigationTimeline.jsx) | Protected timeline request, event filters, loading/error/empty states. |
| [IntelligenceReport.jsx](./frontend/src/components/IntelligenceReport.jsx) | Dossier sections, suspects, finances, evidence, urgency, ML tab, full-report modal, printing. Printed output inherits backend provenance/score limitations. |
| [AIAssistantDrawer.jsx](./frontend/src/components/AIAssistantDrawer.jsx) | Chat-style structured request/response UI over the template-based assistant API. |
| [MLEvaluation.jsx](./frontend/src/components/MLEvaluation.jsx) | Authorized offline-model metrics, confusion counts, train count, threshold method, and synthetic disclaimer. It does not display every returned field: numeric model threshold, fit timing, and detailed validation/test sizes are absent. |
| [index.css](./frontend/src/index.css) | Active Tailwind layers, global colors/fonts, scrollbar/glow utilities, print behavior. |
| [styles.css](./frontend/src/styles.css) | Old compact dashboard styles; not imported by the active source entry point. |
| [test_api_contract.mjs](./frontend/test_api_contract.mjs) | Static source-regex assertions for route/API/ML/timeline wiring; not browser rendering or real API integration tests. |
| [index.html](./frontend/index.html) | Vite entry page, inline icon, remote Google Fonts. Font access depends on network availability. |
| [vite.config.js](./frontend/vite.config.js) | React plugin, dev port 5173, API proxy to localhost:8000. |
| [tailwind.config.js](./frontend/tailwind.config.js) | Source scanning, palette, fonts, animations. |
| [postcss.config.js](./frontend/postcss.config.js) | Tailwind and Autoprefixer integration. |
| [package.json](./frontend/package.json) | React 18, Cytoscape, Lucide, Vite/Tailwind tooling; dev/build/preview scripts. No lint/browser-test scripts. |
| [package-lock.json](./frontend/package-lock.json) | Locked npm dependency tree. Actual build used Vite 6.4.3, compatible with the package range. |

## 12. Root documents, configuration, backup, and generated files

| File or directory | Meaning |
|---|---|
| [README.md](./README.md) | Overview, setup, demo credentials, architecture claims. Needs reconciliation with actual in-memory persistence, assistant implementation, risk range, partial dataset use, and fixture content. The FastAPI 2.0.0 badge confuses the app version with the framework version. |
| [README.txt](./README.txt) | Concise and useful dataset provenance: all records fictional; 200 rows per table; communication metadata only. |
| [ML_PROJECT_REPORT.md](./ML_PROJECT_REPORT.md) | Detailed synthetic benchmark method/results. Core model-quality values reproduced; some dashboard-display claims exceed the current panel fields. |
| [ML_VIVA_PREPARATION.md](./ML_VIVA_PREPARATION.md) | Presentation narrative, concepts, questions, results, demonstration sequence. Preserve its clear prototype/synthetic framing. |
| [MANUAL_TEST_CHECKLIST.md](./MANUAL_TEST_CHECKLIST.md) | Browser demonstration checklist; items remain manual checks, not evidence of completed browser tests. |
| [evaluation_data/README.md](./evaluation_data/README.md) | Benchmark provenance, split contract, feature exclusions, future-history caveat. |
| [requirements.txt](./requirements.txt) | Root Python dependency ranges, identical to backend manifest. |
| [.env.example](./.env.example) | JWT secret and unused database-path example. Requires explicit environment loading/export. |
| [.gitignore](./.gitignore) | Excludes environments, caches, database files, node_modules, and dist. It is present even though this workspace root is not currently a Git repository. |
| [frontend-backup-before-ui-restore-20261013-2310/](./frontend-backup-before-ui-restore-20261013-2310/) | Nine-file previous UI snapshot. HTML, manifests, build configuration, Tailwind configuration, and styles match active equivalents. Its monolithic source entry and contract test differ. Active HTML resolves the active frontend entry; the backup is not the running app. |
| [frontend/dist/](./frontend/dist/) | Generated HTML and bundled CSS/JS, refreshed by validation. Not independent source modules. |
| [backend/__pycache__/](./backend/__pycache__/) | Generated bytecode for Python versions used previously; does not establish which Python version is required or running now. |
| [frontend/node_modules/](./frontend/node_modules/) | Installed third-party dependencies. Not first-party application source. |

## 13. Validation results and limits

The analysis environment reported Python 3.10.7 and Node.js 22.20.0. Documentation recommends Python 3.11+ and often references 3.13; the executed paths nevertheless worked on this installed interpreter. No dependency installation was necessary.

| Check | Result | Practical scope |
|---|---|---|
| `python -u -m backend.test_pipeline` | Passed all eight phases | Component smoke checks |
| `python -u -m backend.test_api_security` | Passed | Selected RBAC and report/ingest workflows |
| Explicit call to `test_case_priority_risk_is_scoped_to_case_subjects` | Passed | Additional regression function omitted by the API script entry point |
| `python -u -m backend.test_ml_experiment` | Passed seven tests | ML and historical-feature unit checks |
| `node frontend/test_api_contract.mjs` | Passed | Static frontend source contracts |
| `npm run build` from active frontend | Passed after required sandbox access | 1,603 modules; bundle-size warning |
| Independent experiment execution | Reproduced documented quality metrics | Synthetic held-out comparison |
| CSV structural/key profiling | Passed checks described above | Current supplied source files only |
| Targeted runtime diagnostics | Reproduced failures listed in section 9 | Notes 500; node anomalies missing; profile labels missing; evidence lost on rebuild; unknown-case timeline 200 |

The initial frontend build was blocked because esbuild could not read a parent directory under the sandbox; the approved rerun succeeded. The JS build warning is a performance concern, not a compilation failure. Browser interaction, responsive layouts, print appearance, accessibility, concurrent traffic, restart recovery, external integrations, and deployment behavior were not validated.

The existing green tests do not refute the reproduced defects: most smoke assertions check nonempty outputs/status codes rather than source provenance, identity fidelity, numerical score attribution, or rebuild persistence. The test script also does not automatically execute every test function defined in its module.

## 14. Recommended implementation order

1. Repair identity resolution and add tests that distinct source people remain distinct without corroboration; preserve source records and explicit merge decisions.
2. Fix all multigraph-key readers, verify anomalous edges affect the intended nodes, and align score breakdowns with the actual score formula and meaningful risk thresholds.
3. Separate reporter, victim, suspect, and associated-person roles. Remove arbitrary case subjects and automatic unrelated-hub insertion.
4. Separate demo fixtures from ingested records, remove unsupported evidence/coordination claims, calculate urgency from validated timezone-aware timestamps, and label heuristic confidence honestly.
5. Fix notes creation, enforce consistent case existence/access checks, and validate whole uploads before committing data changes.
6. Introduce durable transactional storage for records, users, notes, report workflows, evidence provenance, and audit events; derive/rebuild graph snapshots from persisted facts and leads.
7. Enforce deployment configuration, real contact verification, bounded/rate-limited endpoints, session revocation policy, restricted origins, and case/station authorization.
8. Add targeted regression coverage for the reproduced bugs, then browser checks for role journeys, case switching, evidence persistence, report printing, and narrow screens.
9. Split frontend role/report modules, centralize API/session handling, lazy-load heavy views, lock Python dependencies, and document production hosting.
10. Extend ML only after data fidelity is reliable: build point-in-time history/network features, use temporal evaluation and authorized outcome data, quantify uncertainty/false-alert cost, and keep benchmark results separate from operational risk scores.
