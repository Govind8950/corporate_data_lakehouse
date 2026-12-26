# Corporate Data Lakehouse | Design Case Study

A data engineering portfolio design for integrating corporate and financial information into a lakehouse, using public Companies House and Yahoo Finance data sources.

**Repository status:** design documentation only. The current `dev` branch does not contain executable pipeline source code. The diagram below describes the proposed data flow, not a deployed or validated system.

## Business problem

Company information and financial observations come from separate sources with different formats and update frequencies. A consolidated analytical layer would make company-level reporting easier while keeping the origin and quality of each record traceable.

## Proposed architecture

```mermaid
flowchart LR
  A[Companies House] --> C[Ingestion]
  B[Yahoo Finance] --> C
  C --> D[Bronze raw data]
  D --> E[Silver standardisation]
  E --> F[Gold analytical datasets]
```

## Design considerations

- Preserve source records and ingestion timestamps for traceability.
- Define a reliable company identifier and validate joins across sources before creating consolidated datasets.
- Separate raw, standardised and curated data so quality and schema changes can be managed independently.
- Assess source-specific update schedules, missing values and coverage before using the data for analysis.

## Implementation evidence

For a separate, implemented and validated public-data ingestion case study, see [Companies House Counter-Fraud Ingestion](https://github.com/Govind8950/companies-house-counter-fraud-ingestion/tree/dev). That repository contains the actual source and documented run results; its figures are not attributed to this corporate lakehouse design.

[Return to my engineering portfolio](https://github.com/Govind8950)
