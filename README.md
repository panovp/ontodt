# OntoDT — Generic Ontology of Datatypes

[![Paper](https://img.shields.io/badge/Information%20Sciences-10.1016%2Fj.ins.2015.08.006-blue)](https://doi.org/10.1016/j.ins.2015.08.006)
[![BioPortal](https://img.shields.io/badge/BioPortal-ONTODT-green)](https://bioportal.bioontology.org/ontologies/ONTODT)
[![OWL](https://img.shields.io/badge/OWL%202-DL-orange)](https://www.w3.org/TR/owl2-overview/)
[![PURL](https://img.shields.io/badge/PURL-purl.org%2Fontodt-lightgrey)](https://purl.org/ontodt)

**OntoDT** is an open, generic ontology for representing knowledge about **datatypes** — from
primitive types such as *boolean*, *integer* and *real*, to arbitrarily complex generated types such as
*sets of records*, *sequences of choices* or *trees with named nodes*. It is grounded in the
international standard **ISO/IEC 11404 (General-Purpose Datatypes)** and aligned with the
**Information Artifact Ontology (IAO)** / **Basic Formal Ontology (BFO)** stack, following OBO Foundry
design principles.

OntoDT can be reused by any domain ontology that needs to represent and reason about the structure of
data. It is the datatype layer of the data mining ontology [OntoDM-core](https://github.com/panovp/ontodm-core).

---

## Table of contents

- [Why OntoDT?](#why-ontodt)
- [Repository contents](#repository-contents)
- [Quick start](#quick-start)
- [Ontology at a glance](#ontology-at-a-glance)
- [Design and foundations](#design-and-foundations)
- [Structure of the ontology](#structure-of-the-ontology)
- [How a datatype is modelled](#how-a-datatype-is-modelled)
- [Data mining datatypes (OntoDT-DMtypes)](#data-mining-datatypes-ontodt-dmtypes)
- [Use cases](#use-cases)
- [Querying OntoDT](#querying-ontodt)
- [Evaluation](#evaluation)
- [Known limitations](#known-limitations)
- [Related resources](#related-resources)
- [How to cite](#how-to-cite)
- [Authors](#authors)
- [License](#license)

---

## Why OntoDT?

Datatypes are everywhere in scientific data, software and data analysis — yet most ontologies treat
them as flat XSD literals (`xsd:integer`, `xsd:string`). That is not enough when you need to describe,
compare or reason about **structured** data: multi-target datasets, hierarchical labels, time series,
graphs, or the inputs and outputs of algorithms.

OntoDT addresses this by providing:

- **A complete, standard-based taxonomy of datatypes** — primitive, generated (aggregate and
  non-aggregate), subtype (extended) and defined datatypes, following ISO/IEC 11404.
- **Datatype generators** — the mechanism that builds new datatypes from existing ones
  (e.g. *set generator*, *record generator*, *sequence generator*), so that arbitrarily complex types
  can be composed and classified.
- **Datatype qualities** — formal properties such as order, numericalness, exactness, cardinality,
  boundedness and equality, plus aggregate-specific properties (homogeneity, ordering, size,
  uniqueness, access type, …).
- **Characterizing operations** — the operations that define each datatype's behaviour
  (e.g. *Union:set*, *Head:sequence*, *FieldSelect:record*), classified by arity.
- **Reasoning support** — datatypes are defined with OWL restrictions, so a DL reasoner can classify
  user-defined types and answer queries such as *"which datasets have a record datatype on the
  target side?"*.

---

## Repository contents

| File | Description |
|------|-------------|
| [`OntoDT.owl`](OntoDT.owl) | The core generic ontology of datatypes (OWL 2, RDF/XML). Ontology IRI: `http://www.ontodm.com/OntoDT`, version **2.0** (20.06.2018). |
| [`OntoDT_DMtypes.owl`](OntoDT_DMtypes.owl) | **Data mining datatypes** — an extension that imports OntoDT and defines datatypes specific to data mining (feature-based labelled/unlabelled data, data streams, information networks, structured outputs). Used by [OntoDM-core](https://github.com/panovp/ontodm-core). Ontology IRI: `http://www.ontodm.com/OntoDT/DMtypes`. |
| `README.md` | This file. |

The **development version** of OntoDT is always resolvable at **<https://purl.org/ontodt>**.

---

## Quick start

**Open in Protégé**

1. Download [Protégé](https://protege.stanford.edu/) (5.x).
2. *File → Open from URL…* → `https://purl.org/ontodt`
   (or open `OntoDT.owl` from a local clone).
3. Run a reasoner (*Reasoner → HermiT* or *Pellet*) to see the inferred hierarchy.

**Browse online**

- BioPortal: <https://bioportal.bioontology.org/ontologies/ONTODT>

**Load programmatically (Python / rdflib)**

```python
import rdflib

g = rdflib.Graph()
g.parse("OntoDT.owl", format="xml")          # or "https://purl.org/ontodt"
print(len(g), "triples")
```

**Import into your own ontology**

```xml
<owl:imports rdf:resource="https://purl.org/ontodt"/>
```

Then specialise OntoDT classes for your domain, e.g. define *gene expression profile* as a subclass of
`record (tuple) datatype` whose field components are *real* datatypes.

---

## Ontology at a glance

| | `OntoDT.owl` (v2.0) | `OntoDT_DMtypes.owl` |
|---|---:|---:|
| Classes | 377 | 577 (490 data-mining-specific) |
| Object properties | 22 | — (reuses OntoDT) |
| Annotation properties | 17 | — |
| `owl:equivalentClass` axioms | 24 | — |
| `owl:disjointWith` + `owl:AllDisjointClasses` axioms | 109 + 27 | — |
| Logical consistency | consistent, 0 unsatisfiable classes | consistent (also together with OntoDM-core) |
| Imports | IAO ontology-metadata | OntoDT (`https://purl.org/ontodt`) |

*Counts computed from the OWL files in this repository. The 2016 paper reports metrics for the
published release (417 classes, 3,086 axioms, DL expressivity ALCHOIQ(D)), which also include
imported/MIREOT-ed terms.*

---

## Design and foundations

### ISO/IEC 11404 as the knowledge source

OntoDT is built on **ISO/IEC 11404:2007 — General-Purpose Datatypes (GPD)**, a
language-independent specification of datatypes and the operations on them. Around 62 standard terms
were extracted and organised into an `is-a` hierarchy; their textual definitions (where present) are
taken from the standard and recorded with `IAO_0000115` (definition) and `IAO_0000119` (definition
source).

ISO/IEC 11404 distinguishes four ways to specify datatypes, all of which are represented in OntoDT:

1. **Primitive datatypes** — explicitly specified, independent of any other datatype.
2. **Generated datatypes** — implicitly specified via **datatype generators** applied to other
   (parametric) datatypes.
3. **Defined datatypes** — introduced by a *type declaration* that names and refines existing types.
4. **Subtypes (extended datatypes)** — restrictions of a base datatype created by **subtype
   generators** (range, selection, exclusion, size, extension, explicit).

### Upper-level alignment

OntoDT models *information content entities* (specifications, representations, operations) rather
than physical objects. It is therefore aligned with:

- **IAO** — Information Artifact Ontology (`IAO_0000030` *information content entity*,
  `IAO_0000033` *directive information entity*), which is
- **BFO**-compliant (`BFO_0000019` *quality* is used for datatype properties), and uses relations
  from the **OBO Relation Ontology** and **SIO**.
- **OBI** — the class *data representational model* is reused as the parent of *datatype*.

External terms are imported following the **MIREOT** principle. The ontology follows **OBO
Foundry** principles and was developed in OWL-DL using Protégé.

---

## Structure of the ontology

Top-level organisation of `OntoDT.owl` (abridged; numbers in brackets show further subclasses):

```
information content entity (IAO)
├── directive information entity (IAO)
│   ├── data representational model (OBI)
│   │   ├── datatype
│   │   │   ├── primitive datatype
│   │   │   │   ├── numeric primitive datatype
│   │   │   │   │   ├── complex datatype
│   │   │   │   │   └── numeric ordered primitive datatype: integer, rational, real, scaled
│   │   │   │   ├── non-numeric primitive datatype
│   │   │   │   │   ├── ordered: date and time, enumerated, ordinal
│   │   │   │   │   └── unordered: boolean, character, discrete
│   │   │   │   └── void datatype
│   │   │   ├── generated datatype
│   │   │   │   ├── aggregate datatype
│   │   │   │   │   ├── heterogeneous: record (tuple), class, table
│   │   │   │   │   └── homogeneous: array (vector), set, bag, sequence
│   │   │   │   └── non-aggregate datatype: choice, pointer, procedure
│   │   │   ├── defined datatype: bit, bit string, character string, natural number,
│   │   │   │                      modulo, octet, octet string, object identifier,
│   │   │   │                      time interval, labeled graph (tree, DAG), …
│   │   │   └── extended datatype: e.g. positive integer
│   │   ├── datatype role
│   │   │   └── base type, field component, alternative component, attribute component,
│   │   │       index-type, parameter, pointer-element-type, …
│   ├── datatype generator
│   │   ├── generated datatype generator
│   │   │   ├── aggregate generator
│   │   │   │   ├── heterogeneous: record, class, table generator
│   │   │   │   └── homogeneous: array, set, bag, sequence generator
│   │   │   └── non-aggregate generator: choice, pointer, procedure generator
│   │   ├── subtype generator: range, selection, excluding, size, extending, explicit
│   │   └── defined generator: tree, DAG, stack, optional, vector, …
│   └── characterizing operation
│       ├── niladic operation      (e.g. Empty:set, Empty:sequence)
│       ├── monadic operation      (e.g. Not:boolean, Head:sequence, Successor:ordinal)
│       ├── dyadic operation       (e.g. Add, Equal, InOrder, Union:set, FieldReplace:record)
│       └── n-adic operation       (e.g. Replace:array)
├── specification     → value space, list specifications, parameter declarations, …
├── value expression  → bounds, size, range, radix, factor
└── identifier        → field, attribute, alternative-type, enumerated-value identifiers, …

quality (BFO)
├── datatype property
│   ├── order          (ordered / non-ordered)
│   ├── numericalness  (numeric / non-numeric)
│   ├── exactness      (exact / approximate)
│   ├── cardinality    (finite / countable / uncountable)
│   ├── boundedness    (bounded above/below, unbounded above/below)
│   └── equality
└── aggregate generator property
    ├── homogeneity, dimensionality, aggregate size (fixed / variable)
    ├── aggregate-imposed ordering, uniqueness, identifier uniqueness
    ├── access type (index, key, position, by value, …)
    ├── component mandatoriness, recursiveness
    └── structuredness (structured / semi-structured / unstructured)
```

### Main object properties

| Property | Use |
|---|---|
| `has_quality` (OBI_0000298) | links a datatype or generator to its datatype properties |
| `has_operation` / `is_operation_of` | links a datatype to its characterizing operations |
| `has_attribute` (SIO_000008) | links a datatype to its value space |
| `has_member` (SIO_000059) | links a generated datatype to the generator (and parameters) that produced it |
| `has_base_datatype` | links a homogeneous aggregate / subtype to its element (base) datatype |
| `has_field_component` | links a record datatype to its field components |
| `has_alternative_component` | links a choice datatype to its alternatives |
| `has_node_component` / `has_edge_component` | components of graph datatypes |
| `has_datatype_role` / `is_datatype_role_of` | roles a datatype plays inside a generated datatype |
| `has_identifier` / `is_identifier_for` (SIO) | field, attribute and value identifiers |
| `is-about` (IAO_0000136), `denotes` (IAO_0000219) | IAO relations |

---

## How a datatype is modelled

Every datatype is a `data representational model` that has a value space, datatype qualities and
characterizing operations:

```
Class: datatype
    SubClassOf: data representational model
                has_attribute some value space
                has_quality   some datatype property
                has_operation some characterizing operation
```

**A primitive datatype** — `boolean datatype`:

```
Class: boolean datatype
    SubClassOf: non-numeric unordered primitive datatype
                has_quality some exact, has_quality some non-numeric, has_quality some non-ordered
                has_operation some Equal:boolean, has_operation some And:boolean,
                has_operation some Or:boolean,    has_operation some Not:boolean
```

**A generated (aggregate) datatype** — `set datatype`, produced by the *set generator* from an
element datatype:

```
Class: set datatype
    SubClassOf: homogenous unordered aggregate datatype with variable size
                has_member some set generator
                has_base_datatype some datatype
                has_quality some exact, has_quality some non-ordered
                has_operation some Union:set, has_operation some Intersection:set,
                has_operation some Difference:set, has_operation some Subset:set, …

Class: set generator
    SubClassOf: homogenous unordered aggregate generator with variable size
                has_quality some access by value
                has_quality some unique values
```

Because generators and parametric datatypes are explicit, a user-defined type such as
*set of discrete* or *record of (real, real, boolean)* is a subclass of the corresponding generated
datatype with a restriction on its base type / field components — and a reasoner places it
automatically in the taxonomy.

---

## Data mining datatypes (OntoDT-DMtypes)

[`OntoDT_DMtypes.owl`](OntoDT_DMtypes.owl) imports OntoDT and defines the datatypes needed to describe
**datasets and data mining tasks** in [OntoDM-core](https://github.com/panovp/ontodm-core). Dataset
types are derived from the datatype taxonomy, typically as **records with a descriptive and a target
(output) component**:

- **Descriptive (input) side** — records of primitives (booleans, discrete, reals), sets of discrete
  or integer values, each **with or without missing values** (modelled as `choice(X, void)`).
- **Target (output) side** — single boolean / discrete / real, records of primitives
  (multi-target), sets of discrete (multi-label), sequences of reals (time series), and
  hierarchical outputs: **trees** and **DAGs**, with or without named nodes (hierarchical
  multi-label classification).
- **Labelling regimes** — unlabelled, completely labelled, semi-labelled and partially labelled data.
- **Data streams** — sequences of records for each of the regimes above.
- **Graph / network data** — directed and undirected **information networks** with
  homogeneous/heterogeneous, labelled/unlabelled nodes and edges.

Examples of classes: *feature-based completely labeled data without missing values and with set of
discrete output* (multi-label classification data), *feature-based semi-labeled stream data with
missing values and with tree output*, *directed information network with labeled heterogenous nodes
and labeled homogenous edges*.

---

## Use cases

The paper demonstrates OntoDT in three settings:

1. **Mid-level ontology for data mining (OntoDM-core).** OntoDT supplies the datatype layer used to
   describe datasets, data mining tasks, generalisations and algorithms; dataset classes (e.g.
   feature-based, multi-target) are derived from the datatype taxonomy.
2. **Annotating and querying dataset repositories.** 193 labelled datasets from predictive modelling
   studies were annotated with OntoDT/OntoDM-core types; a SPARQL-DL query over the reasoned
   ontology retrieved the 18 dataset classes with record datatypes on the target side.
3. **Improving datatype representation in bioinformatics (BioXSD).** Bio-sequence and bio-sequence
   record types of the BioXSD exchange format were modelled as subclasses of *character sequence* and
   *record* datatypes and linked to NCI Thesaurus, ChEBI and EDAM terms.

Further suggested applications: annotation of data mining workflows and software, and semantic
annotation of scientific articles.

---

## Querying OntoDT

List all aggregate datatypes with their characterizing operations (SPARQL 1.1, runs on the asserted
`OntoDT.owl`, e.g. with rdflib, Apache Jena or GraphDB):

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX odt:  <http://www.ontodm.com/OntoDT#>

SELECT ?datatype (GROUP_CONCAT(?opLabel; separator=", ") AS ?operations)
WHERE {
  ?agg rdfs:label ?aggLabel . FILTER(STR(?aggLabel) = "aggregate datatype")
  ?dt  rdfs:subClassOf+ ?agg ;
       rdfs:label ?datatype ;
       rdfs:subClassOf ?r .
  ?r   owl:onProperty odt:OntoDT_0000400 ;      # has_operation
       owl:someValuesFrom ?op .
  ?op  rdfs:label ?opLabel .
}
GROUP BY ?datatype
ORDER BY ?datatype
```

Sample output:

| datatype | operations |
|---|---|
| bag datatype | Delete:bag, Equal:bag, Insert:bag, IsEmpty:bag, Select:bag, Serialize:bag |
| record (tuple) datatype | Equal:record, FieldReplace:record, FieldSelect:record |
| sequence datatype | Equal:sequence, Append:sequence, IsEmpty:sequence, Head:sequence, Tail:sequence |
| … | … |

---

## Evaluation

As reported in the paper:

- **Metrics** — 417 classes, 3,086 axioms, 115 disjointness and 27 equivalence axioms, 14 object
  properties; DL expressivity **ALCHOIQ(D)** (computed with Protégé and BioPortal).
- **Design principles** — assessed against OBO Foundry and general ontology-engineering criteria
  (scope, structure, naming and vocabulary).
- **Competency questions** — 14 competency questions, defined with the Grüninger & Fox methodology
  (e.g. *"Which characterizing operations does datatype X have?"*), were formalised as DL /
  SPARQL-DL entailment queries and answered correctly, showing the ontology is adequate for its
  intended use.

---

## Known limitations

- **Mixed namespaces.** Class IRIs use both `http://ontodm.com/OntoDT#…` and
  `http://www.ontodm.com/OntoDT#…`, plus a few `…/OntoDT/OntoDT_…` forms; IRIs are opaque, so use
  `rdfs:label` for lookup.
- **Definition coverage.** Not every class yet carries a textual definition (`IAO_0000115`).
- **Version.** The files here are version 2.0 (2018). Work on aligning the ontology with the current
  edition of ISO/IEC 11404 and with contemporary machine-learning data types is ongoing.

Issues and pull requests are welcome.

---

## Related resources

- **OntoDM-core** — ontology of core data mining entities: <https://github.com/panovp/ontodm-core>
- **OntoDT on BioPortal**: <https://bioportal.bioontology.org/ontologies/ONTODT>
- **ISO/IEC 11404:2007** — *Information technology — General-Purpose Datatypes (GPD)*:
  <https://www.iso.org/standard/39479.html>
- **Information Artifact Ontology (IAO)**: <https://github.com/information-artifact-ontology/IAO>
- **OBO Foundry principles**: <https://obofoundry.org/principles/fp-000-summary.html>

---

## How to cite

If you use OntoDT, please cite:

> Panov, P., Soldatova, L. N., & Džeroski, S. (2016). **Generic ontology of datatypes.**
> *Information Sciences*, 329, 900–920. <https://doi.org/10.1016/j.ins.2015.08.006>
> (open access, CC BY 4.0)

```bibtex
@article{Panov2016OntoDT,
  title   = {Generic ontology of datatypes},
  author  = {Panov, Pan{\v{c}}e and Soldatova, Larisa N. and D{\v{z}}eroski, Sa{\v{s}}o},
  journal = {Information Sciences},
  volume  = {329},
  pages   = {900--920},
  year    = {2016},
  doi     = {10.1016/j.ins.2015.08.006}
}
```

If you use the data mining datatypes or OntoDM-core, please also cite:

> Panov, P., Soldatova, L., & Džeroski, S. (2014). **Ontology of core data mining entities.**
> *Data Mining and Knowledge Discovery*, 28(5–6), 1222–1265.
> <https://doi.org/10.1007/s10618-014-0363-0>

---

## Authors

- **Panče Panov** — Jožef Stefan Institute, Department of Knowledge Technologies, Ljubljana, Slovenia
  (creator, maintainer)
- **Larisa N. Soldatova** — Goldsmiths, University of London, UK
- **Sašo Džeroski** — Jožef Stefan Institute, Department of Knowledge Technologies, Ljubljana, Slovenia

---

## License

<!-- TODO: confirm the license of the ontology files (e.g. CC BY 4.0) and add a LICENSE file. -->
The paper describing OntoDT is published open access under CC BY 4.0. See the `LICENSE` file for the
terms that apply to the ontology files.
