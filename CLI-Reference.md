# CLI Reference

## Arguments
- --format: required source format
- --input: required input file

## Formats
PACS008 and MT103.

The CLI checks the input file, reads UTF-8 content, processes the message, and outputs JSON.

## Exit Codes
- 0: success
- 2: processing failure

Example:

```bash
python -m payment_engine.cli --format MT103 --input sample.txt
```

This is a local analysis CLI, not a banking connection.
