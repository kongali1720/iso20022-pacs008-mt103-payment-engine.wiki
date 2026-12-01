
# Processing Pipeline

## Overview

The Processing Pipeline defines the sequence of operations performed by the ISO 20022 PACS.008 / MT103 Payment Engine.

The pipeline separates message ingestion, parsing, normalization, validation, transformation, and output generation into distinct processing stages.

---

## Pipeline Stages

| Stage | Component | Purpose |
|---|---|---|
| 01 | Input | Receive source message or data |
| 02 | Detection | Identify message format |
| 03 | Parsing | Extract structured fields |
| 04 | Normalization | Convert into canonical representation |
| 05 | Validation | Evaluate structural and logical rules |
| 06 | Transformation | Prepare target representation |
| 07 | Output | Generate processed result |
| 08 | Reporting | Record errors and processing status |

---

## Stage 1 — Input

The engine receives source data from an input interface.

Possible input types:

- Structured message data
- XML-based messages
- Text-based financial message formats
- Test fixtures
- Simulation inputs

The input stage is responsible for preparing the data for downstream processing.

---

## Stage 2 — Format Detection

The engine determines which parser or processing contract should be applied.

Format detection may consider:

- Input structure
- Message identifiers
- Header information
- Format-specific patterns

Format detection must not be confused with authentication or verification of the source institution.

---

## Stage 3 — Parsing

The selected parser extracts message data and converts it into structured fields.

Parser responsibilities:

- Read source structure
- Extract relevant data
- Identify missing fields
- Detect malformed input
- Return structured parsing results

Parser implementations are isolated from the core validation engine.

---

## Stage 4 — Normalization

Extracted fields are mapped into the Canonical Transaction Model.

Normalization provides a common representation for downstream processing.

This stage may include:

- Field mapping
- Data type normalization
- Identifier normalization
- Date representation normalization
- Structured value conversion

---

## Stage 5 — Validation

The Validation Engine evaluates normalized data.

Validation categories:

- Required-field validation
- Type validation
- Format validation
- Structural validation
- Cross-field validation
- Business-rule validation

The validation result is explicitly classified.

Possible outcomes:

| Status | Meaning |
|---|---|
| VALID | Input passed configured validation |
| INVALID | One or more validation rules failed |
| ERROR | Processing encountered an unexpected failure |

A VALID result only represents the outcome of configured software validation.

---

## Stage 6 — Transformation

Validated canonical data may be transformed into a target representation.

Transformation responsibilities:

- Mapping between data structures
- Format conversion
- Output preparation
- Adapter-specific processing

Transformation is separated from parsing to avoid coupling source-format logic with output-format logic.

---

## Stage 7 — Output Generation

The output formatter generates the result of the processing pipeline.

Depending on the implementation, outputs may include:

- Structured message
- XML representation
- Text representation
- Validation report
- Diagnostic result

Generated output does not automatically represent a transmitted or settled financial payment.

---

## Stage 8 — Reporting

The pipeline produces a processing result and diagnostics.

Reporting may include:

- Processing status
- Validation result
- Error details
- Field-level diagnostics
- Processing stage information

---

## Pipeline Flow

```mermaid
flowchart TD
    A[Input] --> B[Format Detection]
    B --> C[Parser Selection]
    C --> D[Parsing]
    D --> E[Canonical Model]
    E --> F[Validation]
    F --> G{Result}
    G -->|Valid| H[Transformation]
    H --> I[Output Generation]
    I --> J[Processing Report]
    G -->|Invalid| K[Validation Report]
    D -->|Parsing Failure| L[Parser Error]
```

---

## Failure Handling

Failures may occur at different stages.

| Stage | Failure Example | Handling |
|---|---|---|
| Input | Empty input | Input diagnostic |
| Detection | Unknown format | Format error |
| Parsing | Malformed message | Parser error |
| Normalization | Invalid mapping | Normalization error |
| Validation | Rule violation | Validation report |
| Transformation | Mapping failure | Transformation error |
| Output | Serialization failure | Output error |

Each failure should be reported with enough context to support debugging without exposing unnecessary sensitive information.

---

## Processing Boundaries

The Processing Pipeline does not independently perform:

- Bank authentication
- Financial authorization
- SWIFT network transmission
- Interbank settlement
- Beneficiary account credit verification

These functions require external authorized systems and processes.

---

## Related Pages

- [Home](Home)
- [Architecture](Architecture)
- [Canonical Transaction Model](Canonical-Transaction-Model)
- [Parsers](Parsers)
- [Validation Rules](Validation-Rules)
- [Error Handling](Error-Handling)
- [Testing Strategy](Testing-Strategy)

---

**ISO20022 Payment Engine — Processing Pipeline**
```
