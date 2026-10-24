# Importing

WireForge can start from an existing description instead of YAML:

- **CSV/Excel ICD tables**: `wireforge import-icd`
- **C headers**: structs become messages
- **CAN databases**: `wireforge import-dbc` (signals, factors and offsets, value tables as enums)

Install the extra with `pip install "wireforge[import]"`. Formats, options and limits: [docs/IMPORT.md](https://github.com/oguzhankynk/wireforge/blob/v0.4.0/docs/IMPORT.md).

## MAVLink dialects (XML)
`wireforge import-mavlink common.xml mavlink --name mavlink` turns a MAVLink XML dialect (and the files it includes) into a MAVLink 2 project: every message and enum, the fields in MAVLink's wire order, the CRC_EXTRA byte of every message computed from its definition. It works with `common.xml`, ArduPilot's `ardupilotmega.xml` or your own dialect, and was checked against pymavlink for every dialect pymavlink ships. Details: [docs/IMPORT.md](https://github.com/oguzhankynk/wireforge/blob/v0.4.0/docs/IMPORT.md#mavlink-dialects-xml).
