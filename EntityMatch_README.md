# EntityMatch – Intelligent Entity Resolution & Deduplication System

**A Python-based entity resolution engine for identifying, matching, and deduplicating inconsistent records using text normalization, fuzzy matching, semantic similarity, and confidence-based ranking.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Focus-Entity%20Resolution-green)]()
[![Status](https://img.shields.io/badge/Status-Planned-yellow)]()

> **Project status: Planned / Under development.** This repository currently describes the proposed design and development plan. Features, implementation details, and performance results will be updated as the project progresses.

---

## Overview

Real-world datasets frequently contain multiple representations of the same entity. For example, a university may appear in different records as:

- `IIT Jodhpur`
- `Indian Institute of Technology Jodhpur`
- `IITJ`
- `I.I.T. Jodhpur`

Although these strings refer to the same institution, a conventional exact-match system may treat them as separate entities. Such inconsistencies can lead to duplicate records, fragmented analytics, inaccurate reporting, and poor data quality.

EntityMatch aims to address this problem through a modular entity resolution pipeline built in Python. It will normalize text, generate candidate matches, calculate lexical and semantic similarity, rank candidates, and assign confidence scores to potential matches.

The system is intended to support both automated matching and human review for ambiguous cases. It will provide reusable Python components and an API that can be integrated into data-cleaning and entity-management workflows.

## Project objectives

- Build a reusable entity resolution engine using Python.
- Normalize inconsistent names and text representations.
- Identify exact and near-duplicate records.
- Implement fuzzy string matching and semantic similarity.
- Generate candidate matches efficiently instead of comparing every record unnecessarily.
- Rank candidate entities using configurable matching signals.
- Produce interpretable confidence scores.
- Support configurable thresholds and human review.
- Evaluate matching quality using precision, recall, and F1-score.
- Provide an API and a simple interface for testing the matching pipeline.

---

## Planned features

### 1. Text normalization and preprocessing

Normalize input records before matching to reduce superficial differences.

Planned operations:

- Convert text to a consistent case.
- Remove or standardize punctuation.
- Normalize whitespace.
- Handle common abbreviations and aliases.
- Apply Unicode normalization.
- Optionally remove or normalize selected suffixes and prefixes.
- Preserve the original value for display and auditing.

Normalization rules will be configurable so that domain-specific information is not removed accidentally.

### 2. Exact matching

Implement a fast first-pass matching stage.

Planned functionality:

- Exact string matching after normalization.
- Lookup against canonical entity names and known aliases.
- Identification of records that can be resolved without fuzzy or semantic comparison.
- Separation of unmatched records for subsequent stages.

### 3. Fuzzy string matching

Use character- and token-based similarity to identify records that are close in spelling.

Potential techniques:

- Levenshtein distance.
- Normalized edit similarity.
- Token-sort similarity.
- Token-set similarity.
- Partial string similarity.

The implementation will use RapidFuzz for efficient fuzzy matching, with the ability to compare different scoring strategies.

### 4. Candidate generation

Avoid exhaustive comparison of every input record against every entity when working with larger datasets.

Planned candidate-generation strategies include:

- Exact normalized-key lookup.
- Token-based filtering.
- Character n-gram matching.
- Blocking using selected fields or prefixes.
- Top-N candidate retrieval.

Candidate generation will aim to reduce the number of comparisons while retaining likely matches.

### 5. Semantic matching

Use sentence embeddings to identify records that refer to the same entity despite substantial differences in wording.

Planned functionality:

- Generate embeddings for canonical names and aliases.
- Encode incoming records.
- Calculate cosine similarity.
- Retrieve semantically similar candidate entities.
- Compare embedding-based results with fuzzy matching results.

Semantic similarity will be treated as one matching signal rather than definitive proof that two records represent the same entity.

### 6. Metadata-aware matching

Where structured attributes are available, use them to improve matching decisions.

Potential metadata fields include:

- Country.
- City or location.
- Entity type.
- Website domain.
- Organization category.
- Other domain-specific identifiers.

Metadata will be optional and configurable. The system should be able to operate on names alone when additional attributes are unavailable.

### 7. Candidate ranking and confidence scoring

Combine multiple matching signals to rank candidate entities.

Potential signals:

- Exact normalized-name match.
- Fuzzy similarity score.
- Semantic similarity score.
- Token overlap.
- Metadata agreement.
- Alias match.

A configurable ranking strategy will produce a final score and order candidate matches.

The confidence score will be calibrated and evaluated against labelled examples before being interpreted as a probability. The system will support configurable decision bands, such as:

- **High confidence:** eligible for automatic matching, subject to configured policy.
- **Review required:** send the candidate to human verification.
- **Low confidence:** leave the record unmatched.

### 8. Entity clustering and deduplication

Group records that have been resolved to the same canonical entity.

Planned functionality:

- Assign a canonical entity identifier.
- Group matching aliases and duplicate records.
- Preserve original input records.
- Generate a consolidated entity view.
- Export deduplicated results.
- Track the matching evidence used for each assignment.

Clustering will include safeguards against transitive matching errors, where two records are grouped together only because each separately resembles a third record.

### 9. Human-in-the-loop review

Provide a review workflow for uncertain matches.

Users will be able to:

- View an input record and its top candidate entities.
- Inspect similarity scores and matching signals.
- Approve a match.
- Reject a candidate.
- Mark a record as unmatched.
- Save verified aliases for future matching.

Human decisions can be used to improve alias dictionaries and future evaluation datasets.

### 10. Batch processing and data export

- Accept CSV and Excel files.
- Process records in batches.
- Report matched, unmatched, and review-required records.
- Export results with canonical IDs and confidence scores.
- Provide a summary of matching outcomes.

---

## System architecture

EntityMatch is planned as a staged matching pipeline. Each stage can be tested and improved independently.

### High-level architecture

```mermaid
flowchart TD
    A[Input Records] --> B[Data Validation]
    B --> C[Text Normalization]
    C --> D{Exact Match?}
    D -->|Yes| E[Canonical Entity Assignment]
    D -->|No| F[Candidate Generation]
    F --> G[Fuzzy Matching]
    F --> H[Semantic Matching]
    F --> I[Metadata Matching]
    G --> J[Score Aggregation]
    H --> J
    I --> J
    J --> K[Candidate Ranking]
    K --> L{Confidence Threshold}
    L -->|High| E
    L -->|Review| M[Human Review]
    L -->|Low| N[Unmatched Records]
    M --> E
    E --> O[Entity Clustering]
    O --> P[Deduplicated Output]
```

### Architecture components

| Component | Responsibility |
|---|---|
| Input handler | Read records from supported sources |
| Validator | Check required fields and input formats |
| Normalizer | Standardize text representations |
| Exact matcher | Resolve direct normalized-name matches |
| Candidate generator | Retrieve a manageable set of possible matches |
| Fuzzy matcher | Calculate lexical similarity |
| Semantic matcher | Compare embedding representations |
| Metadata matcher | Compare available structured attributes |
| Ranker | Combine signals and order candidates |
| Decision engine | Apply configurable matching thresholds |
| Review module | Support manual verification |
| Entity manager | Assign canonical IDs and group duplicates |
| Evaluator | Measure matching quality |
| API | Expose matching functionality to other applications |

---

## Technology stack

| Category | Planned technology |
|---|---|
| Programming language | Python |
| Data processing | Pandas, NumPy |
| Fuzzy matching | RapidFuzz |
| Machine learning | Scikit-learn |
| Text embeddings | Sentence Transformers |
| Similarity search | Cosine similarity, FAISS (optional) |
| API | FastAPI |
| Database | SQLite / PostgreSQL |
| Interface | Streamlit |
| Testing | Pytest |
| Data validation | Pydantic |
| Version control | Git and GitHub |

Specific libraries and components may change based on implementation and benchmarking.

---

## Proposed project structure

```text
EntityMatch/
├── app/
│   └── streamlit_app.py
│
├── src/
│   ├── ingestion/
│   │   ├── file_loader.py
│   │   └── validator.py
│   │
│   ├── preprocessing/
│   │   ├── normalizer.py
│   │   └── alias_handler.py
│   │
│   ├── matching/
│   │   ├── exact_matcher.py
│   │   ├── fuzzy_matcher.py
│   │   ├── semantic_matcher.py
│   │   ├── metadata_matcher.py
│   │   └── candidate_generator.py
│   │
│   ├── ranking/
│   │   ├── score_aggregator.py
│   │   └── decision_engine.py
│   │
│   ├── clustering/
│   │   └── entity_clusterer.py
│   │
│   ├── evaluation/
│   │   ├── metrics.py
│   │   └── benchmark.py
│   │
│   ├── api/
│   │   └── routes.py
│   │
│   └── utils/
│       ├── config.py
│       ├── logger.py
│       └── exceptions.py
│
├── tests/
│   ├── test_normalizer.py
│   ├── test_exact_matcher.py
│   ├── test_fuzzy_matcher.py
│   ├── test_semantic_matcher.py
│   └── test_entity_resolution.py
│
├── data/
│   ├── sample/
│   └── processed/
│
├── configs/
│   └── config.yaml
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## Core matching workflow

### Step 1: Input ingestion

Load entity records from a CSV, Excel file, database, or API request.

Validate required fields and retain the original record for traceability.

### Step 2: Text normalization

Normalize each entity name using consistent text-processing rules.

For example:

```text
Original:   "I.I.T. Jodhpur"
Normalized: "iit jodhpur"
```

The normalized value is used for matching, while the original value is preserved.

### Step 3: Exact matching

Check whether the normalized name exists in the canonical entity index or alias dictionary.

If an exact match is found, return the corresponding canonical entity.

### Step 4: Candidate generation

For unmatched records, retrieve a limited set of possible candidates using token-based or n-gram-based filtering.

This stage is intended to reduce unnecessary pairwise comparisons.

### Step 5: Fuzzy matching

Calculate lexical similarity between the input record and candidate names.

The system will test different similarity functions and retain their scores as matching evidence.

### Step 6: Semantic matching

Generate or retrieve embeddings for the input and candidate names.

Calculate cosine similarity to identify candidates with similar semantic representations.

### Step 7: Score aggregation and ranking

Combine available matching signals using a configurable scoring strategy.

Rank candidates from most to least likely and retain the evidence behind each score.

### Step 8: Decision and review

Apply configurable thresholds to decide whether to accept a match, request manual review, or leave the record unresolved.

### Step 9: Entity assignment and export

Assign the resolved record to a canonical entity, preserve its alias, and export the deduplicated dataset with matching details.

---

## Example use case

Consider the following input records:

| Input record | Illustrative canonical entity |
|---|---|
| IIT Jodhpur | Indian Institute of Technology Jodhpur |
| IITJ | Indian Institute of Technology Jodhpur |
| I.I.T. Jodhpur | Indian Institute of Technology Jodhpur |
| University of Delhi | University of Delhi |
| DU | University of Delhi |

The intended output will map verified aliases to a shared canonical entity ID.

Example output schema:

| Original name | Canonical ID | Match method | Status |
|---|---|---|---|
| IIT Jodhpur | ENTITY_001 | Exact / alias | Matched |
| IITJ | ENTITY_001 | Fuzzy / alias | Matched |
| I.I.T. Jodhpur | ENTITY_001 | Normalized exact | Matched |
| DU | ENTITY_002 | Alias / semantic | Review or matched |

The methods and statuses above are illustrative. Actual assignments will depend on the implemented matching logic and evaluation results.

---

## Evaluation strategy

Entity resolution must be evaluated against labelled examples in which the correct entity mapping is known.

### Matching metrics

| Metric | Purpose |
|---|---|
| Precision | Proportion of predicted matches that are correct |
| Recall | Proportion of true matches successfully identified |
| F1-score | Harmonic mean of precision and recall |
| False match rate | Frequency of incorrect entity merges |
| False non-match rate | Frequency of missed duplicate relationships |

### System-level evaluation

The project will also evaluate:

- Candidate-generation recall.
- Number of candidate comparisons per input record.
- Matching latency.
- Throughput on larger datasets.
- Performance across different similarity thresholds.
- Accuracy across records with abbreviations, spelling variations, and missing metadata.

A labelled benchmark dataset will be used to compare exact matching, fuzzy matching, semantic matching, and combined approaches. Performance claims will only be added after running reproducible experiments.

---

## Development roadmap

- [ ] **Phase 1 – Project foundation**
  - [ ] Set up modular Python package.
  - [ ] Configure dependencies and environment.
  - [ ] Define input and output schemas.
  - [ ] Create a small labelled sample dataset.

- [ ] **Phase 2 – Normalization and exact matching**
  - [ ] Implement Unicode and text normalization.
  - [ ] Implement configurable alias handling.
  - [ ] Build canonical entity lookup.
  - [ ] Add unit tests for normalization and exact matching.

- [ ] **Phase 3 – Fuzzy matching and candidate generation**
  - [ ] Integrate RapidFuzz.
  - [ ] Implement multiple fuzzy similarity strategies.
  - [ ] Develop candidate-generation methods.
  - [ ] Benchmark candidate recall and comparison count.

- [ ] **Phase 4 – Semantic matching**
  - [ ] Integrate a sentence embedding model.
  - [ ] Generate and cache entity embeddings.
  - [ ] Implement cosine similarity retrieval.
  - [ ] Compare semantic and lexical matching results.

- [ ] **Phase 5 – Ranking and decision engine**
  - [ ] Implement configurable score aggregation.
  - [ ] Rank candidate entities.
  - [ ] Add confidence thresholds.
  - [ ] Implement matched, review, and unmatched decisions.

- [ ] **Phase 6 – Deduplication and review**
  - [ ] Implement canonical ID assignment.
  - [ ] Develop entity grouping.
  - [ ] Add human review workflow.
  - [ ] Support CSV and Excel result export.

- [ ] **Phase 7 – Evaluation and optimization**
  - [ ] Implement precision, recall, and F1-score.
  - [ ] Evaluate false matches and missed matches.
  - [ ] Benchmark runtime and throughput.
  - [ ] Optimize candidate generation and similarity calculations.

- [ ] **Phase 8 – API and interface**
  - [ ] Develop FastAPI endpoints.
  - [ ] Build a Streamlit demonstration interface.
  - [ ] Add logging and error handling.
  - [ ] Expand automated test coverage.
  - [ ] Prepare deployment documentation.

---

## Engineering considerations

- **Modularity:** Keep normalization, candidate generation, matching, ranking, and evaluation independently testable.
- **Efficiency:** Use blocking and candidate generation to avoid unnecessary all-pairs comparisons.
- **Traceability:** Preserve original records and record the evidence behind each match.
- **Configurability:** Make normalization rules, similarity methods, and decision thresholds configurable.
- **Reliability:** Validate inputs and handle missing or malformed records.
- **Conservative matching:** Avoid automatically merging entities when evidence is ambiguous.
- **Reproducibility:** Maintain fixed evaluation datasets and documented experiment configurations.
- **Scalability:** Design the pipeline to support larger datasets and optional vector indexing.

---

## Expected outcome

The completed project is intended to demonstrate practical experience with:

- Python software engineering and modular design.
- Object-oriented programming and reusable components.
- Text preprocessing and regular expressions.
- Data structures and efficient data processing.
- Fuzzy string matching and similarity algorithms.
- NLP embeddings and semantic similarity.
- Candidate generation and ranking.
- Machine learning evaluation.
- API development, testing, and data engineering.

---

## Author

**Vishal Raghav**

- GitHub: [@vishalraghavvv](https://github.com/vishalraghavvv)
- LinkedIn: [Vishal Raghav](https://www.linkedin.com/)

---

⭐ If you find this project interesting, consider starring the repository.
