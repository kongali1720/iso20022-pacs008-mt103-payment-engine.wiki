# Validation Rules

Validation checks canonical transaction data.

## Source Format
Recognized values include PACS008, MT103, and UNKNOWN.

## Amount
Must be present where required, Decimal-compatible, finite, and greater than zero.

## Currency
Must follow the three-uppercase-letter format.

## Status
Recognized values: RECEIVED, PARSED, VALIDATED, REJECTED.

Passing validation is not financial verification.
