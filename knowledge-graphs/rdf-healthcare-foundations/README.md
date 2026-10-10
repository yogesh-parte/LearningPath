---
course_id: HC-KG-001
title: "Practical RDF, OWL, SHACL and FHIR Knowledge Graphs"
domain: healthcare
category: knowledge-graphs
level: beginner-to-intermediate
duration_hours: 30
duration_weeks: 3
daily_hours: 2
days: 15
format: hands-on
prerequisites: [basic-python, json, healthcare-data-familiarity]
technologies: [python, rdflib, pyshacl, sparql, graphdb, turtle, owl, rdfs]
healthcare_standards: [FHIR-R4, SNOMED-CT, ICD-10-CM, CPT, LOINC]
tags: [healthcare, knowledge-graph, rdf, rdfs, turtle, owl, shacl, sparql, rdflib, graphdb, graphwise, fhir, snomed-ct, icd-10-cm, cpt, loinc, semantic-interoperability, ontology, python]
status: ready
---

# HC-KG-001 — Practical RDF, OWL, SHACL and FHIR Knowledge Graphs

**Theme:** Healthcare knowledge representation and semantic interoperability  
**Duration:** 3 weeks × 5 days/week × 2 hours/day = **30 hours**  
**Level:** Beginner to intermediate | **Format:** 15 guided hands-on sessions  
**Target audience:** Healthcare data engineers, AI/ML engineers, interoperability engineers, architects and technical analysts.

## Learning outcomes

By completion, participants can (1) explain RDF triples and IRIs; (2) author and debug Turtle; (3) distinguish RDF, RDFS, OWL, SPARQL and SHACL; (4) construct, parse, serialize and query graphs using Python RDFLib; (5) model links to SNOMED CT, ICD-10-CM, CPT and LOINC without conflating their semantics; (6) validate graphs with SHACL; (7) create and query a Graphwise GraphDB repository; and (8) build and document a synthetic FHIR-to-RDF pipeline.

## Prerequisites and setup

- Python 3.10+ (prefer a currently supported version), Git, VS Code or Jupyter; basic Python dictionaries, functions and JSON.
- Install Python packages in a virtual environment:

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install rdflib pyshacl requests jupyter
python -c "import rdflib, pyshacl; print('RDF tools ready')"
```

- Install **Graphwise GraphDB** (Free edition where available) and create a local repository. Consult current licensing, distribution and version-specific installation instructions; a Docker deployment is optional.
- Use only **synthetic patient data**. Do not upload PHI to public playgrounds or shared repositories.
- SNOMED CT and CPT content may require licenses and access permissions. Use authorized extracts or *code references only*; do not redistribute proprietary terminology content. ICD-10-CM and LOINC have their own release and attribution requirements.
- Pin dependency versions after initial validation and record GraphDB edition, repository ruleset and FHIR version.

## Daily session format

Each 2-hour day: **25 min concepts + 70 min guided coding/lab + 15 min verification + 10 min reflection/commit**. Day 15 is primarily demonstration and assessment. Expected output: one committed exercise or artifact per day.

## Week 1 — RDF foundations, Turtle, RDFS/OWL and RDFLib (10 hours)

| Day | Concepts (25 min) | Hands-on lab (70 min) | Evidence / checkpoint |
|---|---|---|---|
| **1** | Graph thinking, RDF triples, resources, literals, IRIs, blank nodes and linked data | Model a synthetic patient, clinician and hospital as triples; inspect in an RDF playground | 15 meaningful triples and an explanation of subject/predicate/object |
| **2** | Turtle syntax: prefixes, typed literals, language tags, `;`, `,`, `a` and named IRIs | Author `hospital.ttl`; deliberately introduce and correct syntax errors; serialize to N-Triples/RDF/XML | Valid Turtle and serialization comparison |
| **3** | RDF Schema vs OWL: classes, properties, subclass, domain/range, equivalence, inference and open-world semantics | Define `Patient`, `Encounter`, `Condition` and `hasEncounter` in Turtle; use OWL vocabulary; inspect asserted vs inferred triples | `healthcare-ontology.ttl` and 3 inference examples |
| **4** | RDFLib Graph, Namespace, URIRef, Literal, BNode, parse/serialize | Create the hospital graph programmatically, load Turtle, add and remove triples, serialize and round-trip | `build_graph.py`, `hospital.ttl`, round-trip test |
| **5** | SPARQL: SELECT, ASK, FILTER, OPTIONAL, JOIN, CONSTRUCT; graph patterns | Query patients, conditions and observations; construct a smaller clinical subgraph | 5 saved SPARQL queries and Week 1 mini-project |

**Week 1 mini-project:** Synthetic hospital/doctor/patient ontology and instance graph; document the distinction between a class, an instance, and a code-system concept.

## Week 2 — Healthcare terminologies, SHACL and GraphDB (10 hours)

| Day | Concepts (25 min) | Hands-on lab (70 min) | Evidence / checkpoint |
|---|---|---|---|
| **6** | Terminology systems and identifiers: SNOMED CT, ICD-10-CM, CPT, LOINC; coding vs ontology and mapping semantics | Create synthetic Condition, Observation and Procedure records with canonical coding system URIs; identify concept/code/display/version | Terminology mapping table and `coded-clinical-data.ttl` |
| **7** | RDF terminology linking, SKOS labels, hierarchy, mapping predicates; licensing and version provenance | Use a small **authorized** terminology subset or illustrative concepts; link clinical records to codes; query across links | RDFLib loader and terminology queries |
| **8** | SHACL node/property shapes, targetClass, minCount, datatype, pattern, in, severity and reports | Write `clinical-shapes.ttl`; validate good/bad graphs using SHACL Playground or Apache Jena | Shapes file and 3 deliberate validation failures |
| **9** | pySHACL integration; SHACL vs OWL inference; CI-oriented validation | Validate in Python, print the report, and fail a test for nonconforming input | `validate.py`, passing/failing test cases |
| **10** | Graphwise GraphDB: repository, RDF import, SPARQL editor, visualization, named graphs, rulesets and reasoning | Install/start GraphDB; create repository; import graphs; run saved queries; compare explicit/inferred statements | Repository screenshots, export and Week 2 mini-project |

**Week 2 mini-project:** GraphDB-backed clinical terminology graph with SHACL constraints and reproducible SPARQL queries. A `Condition` need not have an ICD-10-CM code in real FHIR; any stricter lab rule must be documented as a *local business rule*, not a universal FHIR requirement.

## Week 3 — FHIR RDF representation and integrated capstone (10 hours)

| Day | Concepts (25 min) | Hands-on lab (70 min) | Evidence / checkpoint |
|---|---|---|---|
| **11** | FHIR Patient, Encounter, Condition, Observation, Procedure; references, CodeableConcept, Coding; FHIR RDF specification | Inspect synthetic FHIR JSON and corresponding version-matched FHIR RDF/Turtle examples | JSON-to-RDF field mapping worksheet |
| **12** | RDFLib transformation, identifiers, nested resources, datatype handling, canonical references | Implement a Python transformation for synthetic Patient + Condition + Observation; compare structure against official FHIR RDF examples | `fhir_to_rdf.py`, `fhir-data.ttl`, unit tests |
| **13** | Terminology bindings and provenance: SNOMED CT, ICD-10-CM, CPT, LOINC; graph joins and traceability | Add CodeableConcept/Coding mappings and source metadata; query patient–condition–observation associations | Terminology-aware graph and SPARQL queries |
| **14** | GraphDB integration, SHACL validation, query performance, inference and limitations | Load FHIR RDF into GraphDB, validate, run cross-resource queries, inspect inferred vs asserted facts | End-to-end execution log, query outputs, validation report |
| **15** | Capstone demo, technical review, assessment and next steps | Rebuild from a clean checkout, demonstrate pipeline, execute tests, explain modeling decisions | Final repo, 5-minute demo, rubric and retrospective |

### FHIR implementation guardrails

- **Target a specific FHIR release**, preferably R4 for the course, and use its matching RDF specification/examples. A hand-written RDF graph that uses FHIR-like predicates is **not automatically conformant FHIR RDF**.
- Preserve canonical FHIR resource identity, element structure, datatype semantics and references; compare transformations with the normative/version-specific examples. Treat a simplified teaching graph as a *projection* unless conformance is demonstrated.
- FHIR resources relate through references and coded elements; do **not** assume that every Condition is directly connected to every Observation or Procedure.
- Distinguish SNOMED CT clinical concepts, ICD-10-CM classifications, CPT procedure/billing codes and LOINC observations; do not claim they are interchangeable. Record terminology version and mapping provenance.
- Use SHACL for locally defined data-quality constraints; SHACL conformance does not by itself prove FHIR profile conformance. Explain open-world OWL inference versus closed-world validation.

## Capstone — Synthetic patient clinical knowledge graph

**Scenario:** Build a reproducible semantic representation for a synthetic patient encounter with a diagnosis, laboratory measurement and procedure.

**Pipeline:** `Synthetic FHIR JSON → Python transformation → FHIR RDF/Turtle → SHACL validation → GraphDB → SPARQL results`.

**Minimum deliverables:**
1. `README.md` with environment setup, run instructions and design decisions.
2. Synthetic FHIR JSON: Patient, Encounter, Condition, Observation, Procedure.
3. `fhir_to_rdf.py`, generated `.ttl`, and unit tests.
4. `clinical-shapes.ttl` and validation report (including one failing example).
5. GraphDB repository setup instructions, import/export procedure and five SPARQL queries.
6. Terminology code-system URI table and explicit notes on licensing, versions and mapping semantics.
7. Short architecture diagram and 5-minute walkthrough.

**Suggested repository exercise layout** (can be added when lab templates are developed):

```text
rdf-healthcare-foundations/
  README.md
  labs/
    week-01/
    week-02/
    week-03/
  examples/
    synthetic-fhir/
    turtle/
    shacl/
    sparql/
  capstone/
    README.md
  requirements.txt
```

### Assessment (100 points)

| Criterion | Points |
|---|---:|
| RDF/Turtle correctness and clear RDFS/OWL modeling | 20 |
| Python RDFLib implementation, repeatability and tests | 20 |
| Terminology linking and semantic precision | 15 |
| SHACL constraints and validation evidence | 15 |
| GraphDB ingestion and SPARQL demonstration | 15 |
| FHIR RDF fidelity, documentation and provenance | 15 |

**Passing:** ≥70/100, with a successful end-to-end run and no critical patient-identity or coding-semantic errors.

## Resources — explicit full URLs

### RDF, Turtle, RDFS, OWL and SPARQL
- RDF quick introduction: https://learnxinyminutes.com/rdf/
- RDF playground discovery (provided resource): https://www.google.com/search?q=rdf+playground
- RDF 1.1 Concepts: https://www.w3.org/TR/rdf11-concepts/
- Turtle specification: https://www.w3.org/TR/turtle/
- RDF Schema: https://www.w3.org/TR/rdf-schema/
- OWL 2 Overview: https://www.w3.org/TR/owl2-overview/
- SPARQL 1.1 Query: https://www.w3.org/TR/sparql11-query/
- SKOS Reference: https://www.w3.org/TR/skos-reference/

### Python and validation
- RDFLib documentation: https://rdflib.readthedocs.io/
- RDFLib parsing: https://rdflib.readthedocs.io/en/stable/intro_to_parsing.html
- RDFLib serialization: https://rdflib.readthedocs.io/en/stable/intro_to_serialization.html
- RDFLib source: https://github.com/RDFLib/rdflib
- SHACL specification: https://www.w3.org/TR/shacl/
- SHACL Playground: https://shacl.org/playground/
- Apache Jena SHACL validator: https://jena.apache.org/documentation/shacl/
- pySHACL: https://github.com/RDFLib/pySHACL

### GraphDB
- Graphwise GraphDB product: https://www.ontotext.com/products/graphdb/
- GraphDB documentation: https://graphdb.ontotext.com/documentation/
- GraphDB developer portal: https://graphdb.ontotext.com/

### Healthcare terminology and FHIR
- FHIR specification: https://hl7.org/fhir/
- FHIR R4 specification: https://hl7.org/fhir/R4/
- FHIR RDF (release-specific starting point): https://hl7.org/fhir/R4/rdf.html
- FHIR terminology overview: https://hl7.org/fhir/R4/terminologies.html
- SNOMED International: https://www.snomed.org/
- SNOMED CT documentation: https://docs.snomed.org/
- CDC ICD-10-CM: https://www.cdc.gov/nchs/icd/icd-10-cm/
- AMA CPT: https://www.ama-assn.org/practice-management/cpt
- LOINC: https://loinc.org/
- LOINC RDF: https://loinc.org/rdf/
- UMLS: https://www.nlm.nih.gov/research/umls/
- HL7 FHIR sample data: https://hl7.org/fhir/R4/patient-examples.html

### Optional exploration
- LLMs and knowledge graphs (user-provided): https://github.com/enchatted/llms-kgs

## Trainer notes

- Use one coherent synthetic patient/encounter dataset throughout the 15 sessions; progressively enrich it rather than restarting daily.
- Validate tool/version availability and external resource URLs before teaching; vendor websites and release-specific documentation can change.
- Make students explain **why** a triple, ontology axiom, code-system identifier or SHACL constraint is appropriate, not merely produce a file.
- Extensions after the course: named-graph provenance, PROV-O, temporal RDF, RDF-star/RDF 1.2, FHIR-to-RDF pipelines, semantic APIs, OWL reasoning, terminology services and ontology-driven clinical AI.

## Completion checklist

- [ ] RDF/Turtle and OWL exercises committed
- [ ] Python RDFLib parser/serializer and SPARQL queries pass
- [ ] Healthcare terminology links reviewed
- [ ] SHACL positive and negative cases demonstrated
- [ ] GraphDB repository loads and queries the data
- [ ] FHIR mapping assumptions and release documented
- [ ] Capstone demonstrated and assessed
