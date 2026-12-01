# Troubleshooting

## Unsupported Format
Check the requested format. CLI choices include PACS008 and MT103.

## Input File
Check that the file exists and is readable.

## Parser Error
Check dependencies and parser availability.

## Validation Error
Review transaction ID, amount, currency, format, and status.

## Tests

```bash
python -m unittest discover -s tests -v
```

Check Python environment, dependencies, working directory, and import path.
