# Data Products Catalogue

> **The OpenDEA catalogue of governed, discoverable, domain-owned data products.** It records the data products an enterprise makes available for use, the evidence that supports their recognition, their lifecycle and governance, and their typed relationships to the wider enterprise architecture.

[![OpenDEA](https://img.shields.io/badge/OpenDEA-catalogue-263746?style=flat-square)](https://github.com/technehub-labs)
[![Metamodel](https://img.shields.io/badge/metamodel-1.0.0-blue?style=flat-square)](https://github.com/technehub-labs/dea-metamodel)
[![OpenDEAM allocation](https://img.shields.io/badge/OpenDEAM%20allocation-v0.8.0-2DD4BF?style=flat-square)](https://github.com/technehub-labs/dea-architecture-framework)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)](./LICENSE)

**Entity:** `dea:DataProduct` · **Alias:** `DP` · **Layer:** L4 — Digital & Intelligence · **Building block:** `L4-data-products`

[Explore Data Product in the Metamodel Explorer](https://technehub-labs.github.io/metamodel/?entity=DP) · [Open the catalogue index](./CATALOG.yaml) · [Read the foundations](./docs/FOUNDATIONS.md) · [Read the record standard](./docs/RECORD-STANDARD.md)

---

## 1. Purpose and value

An enterprise creates, acquires, transforms and uses data across many parts of its operation. The resulting datasets and data services are not automatically useful enterprise products: consumers need to know what is available, what it means, who is accountable for it, whether it is trustworthy, how it can be accessed, and what conditions apply to its use.

This repository provides the **canonical catalogue of Data Product records within OpenDEA**. It gives the enterprise a governed way to identify and describe data products as reusable, discoverable and accountable assets, and to connect them to the other entities that make up the enterprise architecture.

The catalogue has two complementary purposes:

- **Enterprise and business purpose:** make data offerings visible as managed products with an identifiable purpose, accountable ownership, stewardship, evidence, lifecycle and approval posture. This supports reuse, informed investment, accountability and more deliberate data consumption.
- **Architecture and engineering purpose:** provide stable identifiers and machine-readable records that can be validated, related to other architectural entities, indexed and used by downstream architecture, governance, integration and implementation work.

The catalogue is not a data lake, warehouse, storage platform, API gateway, data pipeline or runtime data marketplace. It describes and governs the *enterprise data product as an architectural entity*. The actual data, service endpoint, platform implementation and operational controls remain in their respective systems and repositories; records can reference those sources and connect to their architectural representations.

### The value proposition

| Enterprise concern | What a governed Data Product record contributes |
|---|---|
| Discovery and reuse | A stable identity, meaningful name, description, tags and catalogue index entry. |
| Accountability | Named functional ownership and stewardship, with an explicit approval posture. |
| Trust and admission | Verifiable evidence and a recorded progression from candidate through corroboration and review to canonical status. |
| Interoperability | Typed, directed relationship instances that connect the product to canonical entities elsewhere in OpenDEA. |
| Lifecycle control | A declared lifecycle state and version, rather than an ungoverned dataset reference. |
| Architecture traceability | A common semantic identity that downstream models and tools can reference without redefining the entity. |

A Data Product is therefore more than a dataset name in an inventory. It is the governed architectural representation of a data offering that is intended to be understood, managed and consumed as a product.

## 2. What is a Data Product?

The OpenDEA catalogue definition is:

> A curated, discoverable, governed dataset or data service with clear ownership and SLAs (data-mesh pattern).

This definition brings together several essential characteristics:

- **Curated:** the offering has been intentionally assembled, selected or prepared for a defined purpose; it is not merely an incidental data extract.
- **Discoverable:** intended consumers can identify and understand the offering through a description and catalogue presence.
- **Governed:** the product has an accountable management and approval posture, with evidence and provenance for its catalogue admission.
- **Dataset or data service:** the product may be exposed as a data collection, a service, or a combination of delivery forms.
- **Owned:** a functional owner and steward are identifiable.
- **Service-level expectations:** the product is understood in terms of the commitments and expectations that apply to its use.

The product perspective shifts attention from the existence of data to the managed offering made available to consumers. It asks not only *what data exists?*, but also *what is being offered, for what purpose, under whose accountability, with what evidence and on what terms?*

**Important implementation distinction:** the current catalogue-instance schema captures identity, description, version, lifecycle, relationships, evidence, provenance and governance. It does not currently define a dedicated structured set of SLA, quality-metric, interface or access-policy fields. Those operational contract details must therefore be evidenced or referenced through appropriate source artefacts and relationships; they must not be assumed to be fully represented by the current schema.

### Data Product versus related concepts

| Concept | Distinction |
|---|---|
| Dataset | A collection of data. A dataset may be an input or component of a Data Product, but its existence alone does not establish product ownership, governance or a consumer proposition. |
| Data service | A means of providing data through a service interface. A Data Product may be delivered through a data service, but the product is the governed offering, not merely its endpoint. |
| Data platform | Technology that stores, processes, manages or distributes data. It may enable one or many Data Products; it is not itself the product record. |
| Data pipeline | Processing and movement that creates, transforms or delivers data. It may implement or support a product, but it is not equivalent to the product. |
| Data Product catalogue record | The governed architectural description and identity of the offering. It references evidence and related entities; it does not contain or replace the operational data itself. |

Not every dataset, table, file, report, database or API should automatically become a Data Product. Admission requires evidence that the item meets the Data Product definition and has a verifiable source.

## 3. Position in the OpenDEA architecture

OpenDEA frames the enterprise through five architecture layers. Data Products are allocated to **L4 — Digital & Intelligence**, within the **Data Products** building block. This is the architectural placement of the construct, not a claim that every product is implemented on one particular technology platform.

At L4, Data Products represent governed data offerings through which enterprise information can be made available for operational, analytical, decision-support and other legitimate uses. They connect the digital information concerns of the enterprise to the business activities and technology that depend on data.

```mermaid
flowchart TB
  L1["L1 · Ecosystem & Value Network"]
  L2["L2 · Strategic & Governance"]
  L3["L3 · Business Operating Model"]
  subgraph L4["L4 · Digital & Intelligence"]
    direction LR
    IF["Information & Knowledge"]
    DF["Data Foundation"]
    DP["Data Products\nTHIS CATALOGUE"]
    IN["Intelligence"]
    EV["Events & Streams"]
  end
  L5["L5 · Technology & Execution"]
  L1 --> L2 --> L3 --> L4 --> L5
  style DP fill:#e8f1fb,stroke:#245b8f,stroke-width:2px
```

The diagram shows the architectural placement and neighbouring L4 concerns at a building-block level. It is an orientation view, not a substitute for the normative model's relationship definitions or cardinalities.

### 3.1 The construct's cardinal role

The cardinal role of the Data Product construct is to establish a **governed, identifiable unit of data provision and consumption** in the enterprise architecture.

It creates a point of accountability and traceability between:

1. the data offering that is made available;
2. the business purpose and consumers it serves;
3. the people or organisational entities accountable for it;
4. the evidence and governance that justify its recognition;
5. the services, systems, information assets and other architectural entities with which it interacts.

Without this construct, enterprise data inventories can remain disconnected lists of datasets, files, tables and endpoints. The Data Product provides a common architectural identity around which product ownership, discovery, relationships, lifecycle and governance can be organised.

### 3.2 How it connects to the wider enterprise

A Data Product does not exist in isolation. Depending on the actual enterprise design and the evidence available, a product may be connected to:

- **L3 business concerns:** the processes, services, capabilities, actors, roles or organisational owners that create, govern or consume the product.
- **L4 digital concerns:** information and knowledge entities, data foundations, intelligence, events and other data products.
- **L5 execution concerns:** the information systems, applications, interfaces, platforms and infrastructure that implement, expose or operate the product.
- **Cross-cutting governance concerns:** ownership, stewardship, evidence, provenance, risk, measurement and policy.

The following is a conceptual relationship view. It illustrates the kinds of architectural context that a Data Product can participate in; it does not assert that every product has every relationship, nor does it replace the canonical relationship types and cardinalities in the OpenDEA Metamodel.

```mermaid
flowchart LR
  B["Business purpose\nL3"]
  O["Owner / steward\nActor, Role or Organisation"]
  DP["Data Product\nL4 · DP"]
  I["Information / Knowledge\nL4"]
  S["Data service / interface"]
  T["Information system / platform\nL5"]
  C["Consumer\nBusiness process, service\nor analytical capability"]
  E["Evidence, provenance\nand governance"]

  B -->|"context and demand"| DP
  O -->|"accountability"| DP
  DP -->|"describes or provides"| I
  DP -->|"may be exposed through"| S
  S -->|"implemented or hosted by"| T
  DP -->|"consumed by"| C
  E -->|"supports admission and trust"| DP
```

In actual catalogue records, relationships are represented as typed, directed relationship instances using canonical target identifiers. A conceptual connection must not be recorded as a formal relationship until the relevant entities, relationship type and supporting evidence are established.

## 4. Semantic authority and the OpenDEA repository ecosystem

This repository is a **catalogue**, not the authority that defines what a Data Product means in the metamodel. OpenDEA separates the normative definition of an entity from the catalogue records that instantiate it.

| OpenDEA component | Responsibility | Relationship to this repository |
|---|---|---|
| [OpenDEAM — Architecture Framework](https://github.com/technehub-labs/dea-architecture-framework) | Defines the root architecture, layers and building-block allocation. | Allocates Data Product to L4 / L4-data-products. This catalogue's allocation pointer is pinned to OpenDEAM `v0.8.0`. |
| [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel) | Defines canonical entity semantics, attributes, relationships, schemas and constraints. | Normative authority for `dea:DataProduct`; this catalogue projects the metamodel schema for catalogue-instance use. |
| [This repository](https://github.com/technehub-labs/dea-catalog-data-products) | Holds governed Data Product instances and their catalogue evidence, provenance and governance. | Owns Data Product catalogue records and the generated index. |
| [OpenDEA Metaframework](https://github.com/technehub-labs/dea-metaframework) | Provides shared enterprise concepts, catalogue-generation conventions and reusable tooling. | Supplies the shared catalogue toolchain at the version pinned in `dependencies.yaml`. |
| [OpenDEA Metamodel Explorer](https://technehub-labs.github.io/metamodel/?entity=DP) | Presents the metamodel for exploration. | A navigation and visualisation aid; it does not define or replace the authoritative model or catalogue records. |

The current dependency manifest pins **metamodel 1.0.0**, **OpenDEAM v0.8.0** for this catalogue's allocation validation, and **metaframework v2.8.0** for its shared toolchain. These are repository dependency pins, not claims that they are the latest releases of those upstream projects. Review `dependencies.yaml` for the authoritative current pins.

The authority chain is:

```mermaid
flowchart TB
  ROOT["OpenDEAM\nRoot architecture and L4 allocation"]
  META["OpenDEA Metamodel\nNormative DataProduct definition\nand relationship semantics"]
  CAT["dea-catalog-data-products\nCatalogue instances and evidence"]
  INDEX["CATALOG.yaml\nGenerated catalogue index"]
  USERS["Architecture models · governance\nengineering · discovery tools"]
  ROOT --> CAT
  META --> CAT
  CAT --> INDEX --> USERS
```

**Authority rule:** the metamodel defines the entity; this repository instantiates it. A catalogue schema or README must not redefine or widen normative metamodel semantics. Changes to the entity definition or its architectural allocation belong in the relevant upstream model and are then reflected here through governed dependency and projection updates.

## 5. Anatomy of a catalogue record

Each Data Product record is a machine-readable instance of `DataProduct`, validated against the catalogue's JSON Schema projection. The schema preserves the metamodel-defined entity fields and adds catalogue-instance concerns for evidence, provenance and governance.

### 5.1 Record elements

| Record element | Meaning and use |
|---|---|
| `id` | Stable catalogue identity in the `dea:data-product-<slug>` namespace. |
| `type` | Must be `DataProduct`. |
| `name` | The name by which the product is known to consumers. |
| `description` | What the product is and the purpose it serves; it should add meaning beyond the name. |
| `version` | Version of the catalogue record/product representation. |
| `lifecycle_status` | Product lifecycle state: `proposed`, `planned`, `active`, `deprecated` or `retired`. |
| `external_references` | Identifiers in external systems or source catalogues. |
| `tags` | Search and classification terms. |
| `relationships` | Typed relationship instances to other canonical entities. |
| `metadata` | Record metadata such as creation/update dates and creator. |
| `evidence` | Verifiable source references and the rationale for admitting the record. |
| `provenance` | Authorship-bearing progression through the catalogue admission ladder. |
| `governance` | Functional owner, steward, approval status and review information. |

The schema's required core fields are `id`, `type`, `name`, `version` and `lifecycle_status`. The catalogue admission and documentation gates impose further requirements, including evidence, provenance and governance. See [`schemas/entity.schema.json`](./schemas/entity.schema.json) and [the record documentation standard](./docs/RECORD-STANDARD.md) for the precise machine-enforced and steward-reviewed obligations.

### 5.2 Evidence and admission

A record must not become canonical merely because a name or plausible description has been supplied. Admission requires at least one verifiable source, drawn from the accepted evidence kinds:

- `repository-path`
- `system-of-record`
- `published-document`

The evidence rationale explains why the source supports recognition of the item as a Data Product. Relationship instances are asserted only against canonical target identifiers that exist; unsupported or unavailable relationships are deferred rather than represented through invented identifiers.

The catalogue's admission ladder is:

```mermaid
flowchart LR
  A["Candidate"] --> B["Corroborated"]
  B --> C["Reviewed"]
  C --> D["Canonical"]
  A -.->|"evidence and source verification"| B
  B -.->|"corroboration"| C
  C -.->|"steward review and approval"| D
```

Each passage records a date and an authorship-bearing actor. The ladder describes the evidence and governance status of the catalogue record; it is distinct from the product's operational lifecycle state. For example, `lifecycle_status: active` describes the product lifecycle, while `canonical` describes its admission standing in this catalogue.

### 5.3 Example record shape

The following abbreviated example illustrates the record structure. It is a teaching example, not a real catalogue entry or a substitute for the schema.

```yaml
id: dea:data-product-example-customer-profile
type: DataProduct
name: Customer Profile
description: Governed customer profile data made available for
  approved customer-service and analytical use cases.
version: 1.0.0
lifecycle_status: active
external_references:
  - system: enterprise-data-catalogue
    identifier: customer-profile
tags:
  - customer
  - profile
relationships: []
evidence:
  sources:
    - kind: system-of-record
      reference: "https://example.invalid/catalogue/customer-profile"
  rationale: "Illustrative source reference for the example only."
provenance:
  ladder_passage:
    - stage: candidate
      date: "2026-01-10"
      actor: "Example Data Steward"
governance:
  functional_owner: "Customer Operations"
  steward: "Customer Data Steward"
  approval_status: approved
```

For a real record, use a verifiable source and real accountable actors; follow the full schema and record standard. Do not copy the placeholder URI, example identity or example dates into production records.

## 6. Catalogue organisation and navigation

The repository separates semantic allocation, upstream dependencies, canonical records, candidate intake, supporting documentation, schemas, validation tooling and generated outputs.

```text
dea-catalog-data-products/
├── metamodel-pointer.yaml        # DataProduct identity and L4 allocation
├── dependencies.yaml             # Pinned upstream model and toolchain versions
├── CATALOG.yaml                  # Generated catalogue index; never hand-edit
├── catalog-index-schema/         # Schema for the generated index
├── entities/
│   └── v1-alpha/                  # Canonical Data Product records
├── candidates/                    # Evidence-gated candidate intake
├── classifications/              # Catalogue classification assets
├── change-requests/              # CRs and change-request register
├── contributions/                # Contribution/intake queue
├── ingestion/                     # Candidate ingestion support
├── reconciliation/               # Authorship and reconciliation registries
├── schemas/
│   ├── entity.schema.json         # Catalogue-instance projection
│   ├── relationship-instance.schema.json
│   └── fixtures/                  # Valid and invalid schema fixtures
├── docs/
│   ├── FOUNDATIONS.md             # Scope, admission policy and decisions
│   └── RECORD-STANDARD.md         # Per-record documentation requirements
├── scripts/                       # Parsers, generators and conformance gates
└── .github/workflows/             # Automated catalogue, allocation and authorship checks
```

### Key repository artefacts

- **`metamodel-pointer.yaml`** identifies the catalogue and its entity allocation. The identity keys support index generation; the `metamodel:` block is validated against the pinned root model. Allocation changes are made through the root model's change process, not by casually editing the pointer.
- **`dependencies.yaml`** records the upstream versions used for validation and shared tooling.
- **`entities/v1-alpha/`** contains canonical record subtrees. Each canonical record has a YAML instance and a per-record README that follows the documentation standard.
- **`candidates/` and `contributions/`** support evidence-gated intake before canonical admission.
- **`schemas/`** contains the catalogue-instance schema projection, relationship-instance schema and test fixtures.
- **`CATALOG.yaml`** is generated from the repository records and is the machine-readable discovery index. Regenerate it with the provided tool; never edit it manually.
- **`change-requests/`** is the record of controlled catalogue evolution. The change-request index documents the population and admission history.

### Current catalogue population

At the time of this README revision, the committed generated index reports **2,557 canonical Data Product records**, with **zero candidates**, **zero retired records** and **zero open change requests**. The generated `CATALOG.yaml` is the authoritative source for current counts and entries; these figures are a snapshot and will change as the catalogue evolves.

## 7. How to use the catalogue

### Business, product and data-governance users

1. Start with the product's name and description to understand what is offered and the intended use.
2. Review the functional owner, steward and approval status to identify accountability.
3. Inspect evidence and provenance to understand why the record is present and how it achieved canonical standing.
4. Review lifecycle status and version before relying on the record.
5. Follow external references and typed relationships to the underlying source, implementation and related enterprise entities.
6. Raise a governed change request when the product description, ownership, evidence, lifecycle or relationships need correction.

A canonical record establishes that the catalogue admission requirements have been met; it is not, by itself, a guarantee that a product is suitable for every use, that its runtime endpoint is available, or that every service-level commitment has been technically verified. Consumers must assess the product's actual contract and operating context.

### Enterprise architects and technical users

1. Use `dea:DataProduct` / `DP` as the canonical semantic type; do not invent a parallel local entity type.
2. Use the stable `id` when referencing a product from another model or catalogue.
3. Use typed relationship instances for architectural connections. Follow the normative relationship definitions, direction and constraints in the metamodel.
4. Treat `schemas/entity.schema.json` as the catalogue-instance projection, not as an independent semantic authority.
5. Use `CATALOG.yaml` for programmatic discovery and index consumption.
6. Preserve evidence, provenance and governance fields when transforming or projecting records.
7. Check the dependency pins and validation workflows when changing schemas, pointers, records or shared tooling.

### Catalogue contributors

1. Read [FOUNDATIONS.md](./docs/FOUNDATIONS.md) for scope, exclusions, evidence requirements and cross-catalogue policy.
2. Read [RECORD-STANDARD.md](./docs/RECORD-STANDARD.md) before creating or changing a record.
3. Raise and register a change request under [`change-requests/`](./change-requests/).
4. Submit the change through a pull request against `main`.
5. Regenerate `CATALOG.yaml` whenever canonical entity content changes.
6. Run the local validation gates and resolve findings before requesting review.

## 8. Validation and conformance

The repository uses automated gates to protect catalogue integrity. The GitHub Actions workflows validate the catalogue on pull requests and updates to `main`, including parsing, pointer consistency, contribution intake, record-directory posture, generated-index freshness, schema projection, record documentation, allocation and authorship.

Run the principal local checks from the repository root:

```bash
# Parse YAML and JSON assets
python3 scripts/check_parse.py

# Validate catalogue identity and metamodel pointer
python3 scripts/check_pointer.py

# Validate candidate contribution intake and record-directory posture
python3 scripts/check_contributions.py
python3 scripts/check_record_posture.py

# Regenerate and validate the machine-readable index
python3 scripts/regenerate_catalog.py --schema catalog-index-schema/catalog-index-schema.json
python3 scripts/check_catalog_index.py --strict --schema catalog-index-schema/catalog-index-schema.json

# Validate the schema projection and all catalogue records
python3 scripts/check_schema.py

# Validate per-record documentation
python3 scripts/check_record_documentation.py

# Validate authorship-bearing fields
python3 scripts/check_authorship.py --strict
```

A successful local run is not a substitute for the repository's CI checks. The pull request workflows also validate the allocation against the pinned root model and enforce repository-level controls. A change is ready to merge only when the required checks pass and the change request's acceptance criteria are satisfied.

## 9. Governance and change control

This catalogue is governed through explicit change requests (CRs), pull requests and automated conformance checks. The governance model protects the distinction between:

- **Semantic change:** changes to what a Data Product is, its attributes, relationships or constraints. These belong in the normative OpenDEA Metamodel and require the metamodel's change process.
- **Architectural allocation change:** changes to the layer or building-block allocation. These belong in OpenDEAM and require the root model's change process.
- **Catalogue change:** changes to catalogue records, evidence, provenance, governance, classifications, intake or local implementation. These are governed in this repository through its CR process.

The catalogue's authorship controls require authorship-bearing fields to identify the responsible human or organisation according to the repository's authorship policy. Agents and tools must not be substituted for accountable authors.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the contribution workflow, [FOUNDATIONS.md](./docs/FOUNDATIONS.md) for adopted scope and admission decisions, and [`change-requests/README.md`](./change-requests/README.md) for the catalogue's change history.

## 10. Further reading

| Resource | Use it for |
|---|---|
| [OpenDEAM — Architecture Framework](https://github.com/technehub-labs/dea-architecture-framework) | Understanding the five-layer architecture and L4 allocation. |
| [OpenDEA Metamodel](https://github.com/technehub-labs/dea-metamodel) | Normative DataProduct entity, relationship semantics and schemas. |
| [Metamodel Explorer — DP](https://technehub-labs.github.io/metamodel/?entity=DP) | Exploring the Data Product entity in the metamodel viewer. |
| [Catalogue Foundations](./docs/FOUNDATIONS.md) | Cardinal scope, exclusions, evidence ladder, cross-catalogue policy and decisions. |
| [Record Documentation Standard](./docs/RECORD-STANDARD.md) | Required content and structure for each canonical record. |
| [Catalogue Index](./CATALOG.yaml) | Machine-generated list of catalogue records and current counts. |
| [Contributing Guide](./CONTRIBUTING.md) | Change requests, validation and authorship requirements. |

---

*The catalogue is an authoritative source for Data Product instances in the OpenDEA federation. The OpenDEA Metamodel remains the normative authority for the meaning and structure of the Data Product entity.*
