# LA 311 Fieldnotes: Los Angeles 311 Knowledge Graph & Semantic Web Explorer

This repository contains the end-to-end Knowledge Graph engineering project and Semantic Web exploration application (**LA 311 Fieldnotes**) developed by **Group 06** for the **Open Data & Knowledge Graphs (ODKG)** course at **Universidad Politécnica de Madrid (UPM)** (A.Y. 2026/2027).

Built from the City of Los Angeles open dataset (*MyLA311 Service Request Data 2025*), the project transforms raw municipal complaint records into a **5-star Linked Open Data** Knowledge Graph linked to **Wikidata**, validated with **W3C SHACL**, published in **Ontotext GraphDB**, and explored interactively through a **TypeScript + Leaflet** web application powered by live **SPARQL 1.1** and federated Wikidata queries.

Further visual summaries and architectural slides are available in the [Project Presentation](presentation/LA311Fieldnotes_presentation.pdf) and the [Dataset Analysis Report](analysis.html).

---

## Overview

The source dataset provides municipal 311 service requests across Los Angeles (Jan–Oct 2025) under a **CC0 1.0 Universal** public domain dedication, covering 9 reporting channels and 6 responsible city departments (~92% closed tickets).

To keep the repository lightweight and within GitHub file limits while preserving rich real-world coverage, the pipeline processes a representative **20,000-ticket extract**:

1. **Requirements & Domain Analysis**: License verification, resource naming strategy (Hash vs. Slash URIs), and functional/UI specification ([`requirements/`](requirements/)).
2. **Data Cleaning & Reconciliation**: 31 cleaning operations and 14 Wikidata linking operations automated in **OpenRefine** ([`openrefine/`](openrefine/)).
3. **Ontology Modeling**: Domain OWL ontology modeled via **Chowlk**, reusing **GeoSPARQL** and **Schema.org** ([`ontology/`](ontology/)).
4. **RML Mapping & Materialization**: Declarative **YARRRML / RML** mappings executed with **Morph-KGC** to produce **547,870 RDF triples** ([`mappings/`](mappings/), [`rdf/`](rdf/)).
5. **SHACL Validation**: Structural and datatype conformance verification via **PySHACL** ([`shacl/`](shacl/)).
6. **Linked Data Publishing & Web Explorer**: Deployment on **Ontotext GraphDB** ([`graphdb/`](graphdb/)) and live exploration via the **LA 311 Fieldnotes** web app ([`application/la311-App/`](application/la311-App/)).

---

## Key Challenges

- **Dataset Scale vs. GitHub Limits**: Materializing the full raw 2025 CSV generates roughly 5 million triples (~700 MB), exceeding GitHub limits. The repository tracks the 20,000-row cleaned CSV extracts (`~7–8 MB`) and their materialized Turtle graphs (`~29 MB` each) so every pipeline and application step runs out of the box.
- **OWL Multiple-Domain Semantics**: Initially declaring multiple `rdfs:domain` classes on `la311:name` caused an unintended OWL class intersection ($\text{Organization} \sqcap \text{Service}$). The property was cleanly split into `la311:organizationName` and `la311:serviceName` across the ontology, RML mappings, SPARQL queries, and RDF data.
- **URI Percent-Encoding Hygiene**: Raw department and service labels containing spaces and apostrophes (e.g., `LSD Review Group`, `Council's Office`) originally produced percent-encoded IRIs (`%20`, `%27`). In-place OpenRefine GREL transforms normalized identifiers (`LSD_Review_Group`, `Councils_Office`) without altering the CSV schema.
- **Civic Geography Over-Constraints**: First-run SHACL validation flagged 190 `sh:MaxCountConstraintComponent` violations where street intersections legitimately carried multiple address labels and `{NC}_{CD}` administrative regions crossed multiple Area Planning Commissions and LAPD precincts.

---

## Ontology & Data Model

The ontology (`la311:` at `http://linkeddata.la311.com/ontology#`) uses a **Hash URI** strategy for TBox schema terms and a **Slash URI** strategy (`res:` at `http://linkeddata.la311.com/resource/`) for ABox individuals. It defines **7 classes** (6 domain classes plus `schema:AdministrativeArea`) and **32 properties** (**25** datatype properties, **7** object properties), reusing **GeoSPARQL** (`geo:asWKT`, `geo:wktLiteral`) and **Schema.org** (`schema:AdministrativeArea`, `schema:containedInPlace`, `schema:name`).

| Class | IRI Pattern | Instances | Role in the Graph |
| :--- | :--- | ---: | :--- |
| **`la311:ServiceRequest`** | `res:ServiceRequest/{SRNumber}` | 20,000 | Central municipal ticket entity (type, status, timestamps, action taken) |
| **`la311:Location`** | `res:Location/{Latitude},{Longitude}` | 18,170 | Unique coordinate point with street address and `geo:wktLiteral` geometry |
| **`la311:AnonymousPerson`** | `res:AnonymousPerson/{AnonymousReporter}` | 9,819 | Citizen reporter subclassing `la311:Agent` |
| **`la311:AdministrativeRegion`** | `res:AdministrativeRegion/{NC}_{CD}` | 162 | Composite Neighborhood Council × Council District (`rdfs:subClassOf schema:AdministrativeArea`) |
| **`la311:Service`** | `res:Service/{AssignTo}` | 32 | Operational division assigned to handle the request |
| **`la311:Organization`** | `res:Organization/{Owner}` | 9 | Municipal department (`rdfs:subClassOf la311:Agent`) |

<p align="center">
  <img src="graphdb/visualizations/class_hierarchy.png" alt="GraphDB Class Hierarchy Circle Packing View" width="560" />
</p>

---

## Knowledge Graph Pipeline & Wikidata Linking

1. **OpenRefine Preprocessing**: Standardizes ISO-8601 `xsd:dateTime` timestamps (`CreatedDate`, `UpdatedDate`, `ServiceDate`, `ClosedDate`), trims strings, validates coordinate decimals, formats WKT point literals, and sanitizes URI tokens.
2. **Wikidata Reconciliation**: Reconciles Los Angeles administrative divisions against Wikidata, minting external links directly via [`mappings/MyLA311_2025-with-links.rml`](mappings/MyLA311_2025-with-links.rml):
   - **38 Neighborhood Councils** linked via `la311:ncName` and `owl:sameAs`.
   - **13 Council District Members (`Q5`)** linked via `la311:cdMember`.
   - **City of Los Angeles** linked via `schema:containedInPlace` $\rightarrow$ [`wd:Q65`](https://www.wikidata.org/wiki/Q65).
3. **Morph-KGC Materialization**: Executes 7 RML TriplesMaps across the cleaned CSV to generate [`rdf/MyLA311_2025-with-links.ttl`](rdf/MyLA311_2025-with-links.ttl) (**547,870 triples**).

![GraphDB Visual Graph Linked Data Exploration](graphdb/visualizations/visual_graph_tree.png)

*Visual graph exploration of `ServiceRequest/1-5144525541` traversing through `Location` and `West Hills (CD 3)` out to Wikidata entities (`wd:Q7985390`, `wd:Q4931858`, and `wd:Q65`).*

---

## SHACL Validation & Quality Assurance

All **547,870 triples** were validated against W3C SHACL shapes defined in [`shacl/shapes.ttl`](shacl/shapes.ttl) using `pyshacl` with RDFS inference (`shacl/validate_shacl.py`). Detailed findings are documented in [`shacl/shacl_validation_findings.txt`](shacl/shacl_validation_findings.txt).

| Validation Stage | Status (`sh:conforms`) | Violations | Root Cause / Resolution |
| :--- | :---: | ---: | :--- |
| **Initial Run** | `false` | 190 | Strict `sh:maxCount 1` on `address` (59), `streetName` (49), `policePrecinct` (44), `apc` (27), `approximateAddress` (10), `houseNumber` (1) |
| **Refined Run** | **`true`** | **0** | Relaxed `sh:maxCount 1` on multi-valued intersection & jurisdictional properties while preserving `sh:minCount 1`, datatype checks, and IRI `sh:nodeKind` rules |

---

## Linked Data Publishing & Web Application

### GraphDB Triplestore & SPARQL Validation
The linked Knowledge Graph is deployed in **Ontotext GraphDB** (`rdfsplus-optimized` ruleset). Three representative workbench queries ([`graphdb/queries/`](graphdb/queries/)) and a full 12-query test suite ([`rdf/queries-with-links.sparql`](rdf/queries-with-links.sparql)) verify class distribution, multi-hop joins, and Wikidata IRI resolution.

<p align="center">
  <img src="graphdb/visualizations/class_relationships.png" alt="GraphDB Class Relationships Chord Diagram" width="680" />
</p>

### LA 311 Fieldnotes Web Explorer
The web interface in [`application/la311-App/`](application/la311-App/) queries the local GraphDB SPARQL endpoint alongside live federated `SERVICE <https://query.wikidata.org/sparql>` calls:

- **Explore Map**: Clustered markers and density heatmap (`Leaflet` + `MarkerCluster` + `Leaflet.heat`) with real-time filtering by request type, date range, status, and administrative area, plus full-text search by address or SR number.
- **Request Record Drawer**: Inspects every linked property, timestamp, department, and geolocation of a selected ticket.
- **Districts View**: Joins GraphDB ticket counts per Council District with live Wikidata profiles (representative portrait, political party, Wikipedia link).
- **Graph & Follow-Your-Nose Resource Browser**: Interactive SVG schema overview with live instance/predicate counts and click-through exploration across local and Wikidata IRIs, plus a built-in **SPARQL Query Inspector** (`s` shortcut).

---

## Tech Stack

- **Data Preparation & Reconciliation**: **OpenRefine** (GREL transformations, Wikidata Reconciliation API)
- **Ontology & Modeling**: **Chowlk**, **OWL / RDFS**, **GeoSPARQL**, **Schema.org**
- **Mapping & Materialization**: **YARRRML**, **RML**, **Morph-KGC** (Python)
- **Validation**: **W3C SHACL**, **PySHACL**, **RDFLib**
- **Triplestore & Querying**: **Ontotext GraphDB 11**, **SPARQL 1.1** (with Wikidata Federation)
- **Web Application**: **TypeScript**, **Vite**, **Leaflet**, `leaflet.markercluster`, `leaflet.heat`

---

## Getting Started

### Prerequisites
- **Python 3.10+** (for SHACL validation and optional RDF regeneration)
- **Node.js 18+ & npm** (for the web application)
- **Ontotext GraphDB Free Edition** (or compatible SPARQL 1.1 endpoint)

### 1. Run SHACL Validation
Verify conformance of the generated Knowledge Graph against [`shacl/shapes.ttl`](shacl/shapes.ttl):

```bash
pip install pyshacl rdflib
python3 shacl/validate_shacl.py
```

### 2. Start & Seed GraphDB
Place your unpacked GraphDB distribution under `application/la311-App/tools/graphdb-<version>/`, then start the server and load [`rdf/MyLA311_2025-with-links.ttl`](rdf/MyLA311_2025-with-links.ttl) into the `la311` repository:

```bash
# Terminal 1: start GraphDB with CORS enabled and a compliant Wikidata User-Agent
bash application/la311-App/graphdb/start.sh

# Terminal 2: create the 'la311' repository and load the 547,870 triples
bash application/la311-App/graphdb/setup.sh
```

### 3. Launch the LA 311 Fieldnotes Web App
Start the Vite development server (automatically proxies `/sparql` to `http://localhost:7200/repositories/la311`):

```bash
cd application/la311-App/app
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Repository Structure

```text
.
├── application/
│   └── la311-App/                       # Interactive Semantic Web explorer & GraphDB tooling
│       ├── app/                         # Vite + TypeScript + Leaflet frontend source
│       │   ├── src/
│       │   │   ├── map/                 # Map rendering, clustering, and custom icons
│       │   │   ├── sparql/              # SPARQL 1.1 client, queries, and Wikidata federation
│       │   │   ├── ui/                  # Views (Districts, Graph, Resource Browser, Inspector)
│       │   │   ├── config.ts            # Endpoint & CC0 dataset metadata configuration
│       │   │   ├── main.ts              # Application entry point & routing
│       │   │   └── state.ts             # Reactive filter and route store
│       │   ├── index.html               # App shell and view containers
│       │   └── vite.config.ts           # Dev server & /sparql GraphDB proxy config
│       ├── graphdb/                     # GraphDB repository config & setup/start scripts
│       └── queries/                     # Functional & Linked Data .rq query collection
├── assessments/                         # Course self-assessments and instructor feedback notes
├── csv/                                 # Cleaned 20,000-row CSV extracts (with & without links)
├── graphdb/                             # Triplestore screenshots & SPARQL query evidence
│   ├── queries/                         # Workbench queries Q1–Q3 (.sparql + result PNGs)
│   └── visualizations/                  # Class hierarchy, chord diagram, and LOD graph views
├── mappings/                            # YARRRML (.yml) and compiled RML (.rml) rules
├── ontology/                            # Domain OWL ontology (MyLA311_2025.ttl) & sample instances
├── openrefine/                          # Reproducible OpenRefine JSON transformation recipes
├── presentation/
│   └── LA311Fieldnotes_presentation.pdf # Final project presentation slides
├── rdf/                                 # Materialized Turtle KGs (547,870 triples) & SPARQL suites
├── requirements/                        # Dataset and application requirements specs (HTML)
├── shacl/                               # W3C SHACL shapes, pyshacl script, report & findings
├── analysis.html                        # Dataset & URI naming strategy analysis
├── .gitignore                           # Ignores OS files, node_modules, GraphDB binaries & raw CSVs
└── README.md                            # Project documentation
```

---

## Team

- **Michele Dussin** — [@Duss02](https://github.com/Duss02) *(Leader)*
- **Pietro Ghersetich** — [@PietroGhersetich](https://github.com/PietroGhersetich)
- **Alessio Pizzini** — [@AlessioPi](https://github.com/AlessioPi)
- **Filippo Morelli** — [@FilippoMorellii](https://github.com/FilippoMorellii)
- **Nicolás Arozarena García** — [@NicoGAroz](https://github.com/NicoGAroz)

*Universidad Politécnica de Madrid — Open Data & Knowledge Graphs, A.Y. 2026/2027*
