# The Structable Format

A fusion of CSV and Markdown: typed tables with rowdocs for every row, saved views and metrics in the file, a native Mac app, and MCP for agents.

CSV for the structure. Markdown for the substance. One file.

Structable Documents are saved in an open document format, the Structable Format. This repository holds its versioned specifications. The current specification is 2.3.0. Format support must be checked against the exact application or tool build before use.

## Inside a Structable Document

A Structable Document is a folder with the extension `.structable`, which Finder shows as one file:

```text
Project Tracker.structable/
├── manifest.json        the format version and the document's identity
├── schema.json          the columns and their types
├── data.csv             the rows, each with a stable ID in the last column
├── README.md            optional: the document's description
├── views.json           optional: saved views
├── metrics.json         optional: the metrics, keyed by metric ID
├── Rowdocs/             optional: Markdown rowdocs, one folder per rowdoc column
│   └── <column>/
│       └── <row-id>.md
└── AGENTS.md            optional: a guide for agents
```

## The specification

- [Format 2.3.0](spec/2.3/structable-specification.md): metrics stored in one `metrics.json` keyed by a stable metric ID, with results computed when read.
- [Format 2.2.0](spec/2.2/structable-specification.md): preserved historical specification covering cross-document Link and explicitly configured Backlink columns with document-identity binding, Link identity filters and table grouping, plus view visibility metadata.
- [Format 2.1.0](spec/2.1/structable-specification.md): preserved historical specification covering document time context and date semantics.
- [Format 2.0.0](spec/2.0/structable-specification.md): preserved historical specification.

Every document saved in format 2.3 is stamped `2.3.0`, whatever it contains. Older versions of the Structable app and tools cannot open a 2.3 document and refuse it. Older builds may report a 2.3 document as damaged or incomplete rather than as a newer format; the document itself is fine, and updating the app or tool fixes it. Update every intended reader and writer before sharing documents saved in format 2.3; there is no automatic downgrade.

Metrics saved by earlier formats in the `Metrics/` folder are not carried over automatically. A 2.3 reader ignores those files, and the next save that changes the document removes them. To keep earlier metrics, recreate them in a 2.3 version of the app or tool before that save.

A document containing Link or Backlink columns needs format 2.2 or later. Readers that only support 2.1 must refuse it. See each specification's compatibility section for the complete read/write policy.

The 2.2 implementation also revises runtime copy handling: ordinary byte copies preserve their logical document identity, relative paths locate related documents, and expected document IDs verify them. The historical 2.0/2.1 descriptions of automatic identity repair on open do not describe the 2.2 runtime behavior. Missing expected IDs in earlier 2.2 drafts remain readable but unbound until explicitly configured. No automatic document search or multi-document template remapping is implied.

## License

The specification and this README are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0).

Copyright 2026 Cynapse Technologies Inc.

Structable is a Cynapse invention
