# Architecture

The system is organized into modular components.

- CLI: accepts input and format arguments.
- Integration: coordinates processing.
- Discovery: selects the parser adapter.
- Adapter: connects the selected parser.
- Parser: interprets source messages.
- Canonical Model: normalized transaction data.
- Validation: checks transaction data.
- Pipeline: coordinates processing and result generation.

Flow: CLI → Integration → Discovery → Parser → Canonical Model → Validation → Result.
