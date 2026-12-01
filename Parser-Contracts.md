# Parser Contracts

Parsers are expected to return a CanonicalTransaction.

## Responsibilities
- Interpret supported input.
- Extract available information.
- Populate the canonical model.
- Return the expected type.

The processing pipeline checks parser output type. Unsupported formats are rejected.
