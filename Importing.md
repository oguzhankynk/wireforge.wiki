# Importing

WireForge can start from an existing description instead of YAML:

- **CSV/Excel ICD tables**: `wireforge import-icd`
- **C headers**: structs become messages
- **CAN databases**: `wireforge import-dbc` (signals, factors and offsets, value tables as enums)

Install the extra with `pip install "wireforge[import]"`. Formats, options and limits: [docs/IMPORT.md](https://github.com/oguzhankynk/wireforge/blob/master/docs/IMPORT.md).
