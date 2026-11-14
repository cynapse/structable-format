# The Structable Format

A fusion of CSV and Markdown: typed tables with rowdocs for every row, saved views and metrics in the file, a native Mac app, and MCP for agents.

CSV for the structure. Markdown for the substance. One file.

Structable Documents are saved in an open document format, the Structable Format. This repository holds its versioned specifications. The current specification is 2.1.0; the 2.2 extension is a draft under review. Draft format support must be checked against the exact application or tool build before use.

## Inside a Structable Document

A Structable Document is a folder with the extension `.structable`, which Finder shows as one file:

```text
Project Tracker.structable/
├── manifest.json        the format version and the document's identity
├── schema.json          the columns and their types
├── data.csv             the rows, each with a stable ID in the last column
├── README.md            optional: the document's description
├── views.json           optional: saved views
├── Rowdocs/             optional: Markdown rowdocs, one folder per rowdoc column
│   └── <column>/
│       └── <row-id>.md
├── Metrics/             optional: metrics, one folder each
│   └── <metric-id>/
│       ├── config.json
│       └── data.json    optional: the last computed result
└── AGENTS.md            optional: a guide for agents
```

## The specification

- [Format 2.1.0](spec/2.1/structable-specification.md): document time context, date semantics and the current 2.1 storage contract.
- [Format 2.2 draft](spec/2.2/structable-specification.md): cross-document Link and explicitly configured Backlink columns with document-identity binding, Link identity filters and table grouping, plus view visibility metadata under review. This is not an announcement that released builds support these features.
- [Format 2.0.0](spec/2.0/structable-specification.md): preserved historical specification.

A document containing Link or Backlink columns needs format 2.2. Readers that only support 2.1 must refuse it. Update every intended reader and writer before sharing upgraded documents; there is no automatic downgrade. See each specification's compatibility section for the complete read/write policy.

The draft also revises runtime copy handling: ordinary byte copies preserve their logical document identity, relative paths locate related documents, and expected document IDs verify them. The historical 2.0/2.1 descriptions of automatic identity repair on open do not describe this draft runtime behavior. Missing expected IDs in earlier 2.2 drafts remain readable but unbound until explicitly configured. No automatic document search or multi-document template remapping is implied.

## License

The specification and this README are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0).

Copyright 2026 Cynapse Technologies Inc.

Structable is a Cynapse invention
