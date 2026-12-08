# Algonova ERP — research (private)

The research layer behind Algonova ERP (decision 0004 in `algonova-erp`). It holds the material that was studied and the record of what Algonova ERP took, adapted and improved. It is never shipped and never quoted in the product documentation.

| Path | Holds |
| --- | --- |
| `reference/triosuite/` | Earlier ERP: 33 module data models, procedure source, 202 workflows (personal emails redacted) |
| `reference/sap/` | SAP S/4HANA structural review: every assigned app and the data models behind 1,040 Fiori apps, by area |
| `docs/` | The SAP review (full review, process models, Fiori findings, comparison), the Triosuite reference map |
| `harvest-matrix.csv` | One row per capability: what each source has, our decision, what we improved, and a link to the specification |
| `provenance/<spec>.md` | One note per design-book specification: where each part came from |

Read-only use: grep it, never import or run anything from it. Never copy names, texts or code from studied systems into Algonova ERP.
