# Canonical Transaction Model

The canonical model normalizes extracted message information.

## Fields
- transaction_id
- source_format
- amount
- currency
- debtor_name
- creditor_name
- reference
- status

## Status
RECEIVED, PARSED, VALIDATED, REJECTED.

Amount uses Decimal-based handling. The model supports dictionary and JSON serialization.

Canonical data is not proof of a real payment.
