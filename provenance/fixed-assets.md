# Fixed assets — provenance

The research record behind `algonova-erp/docs/design/modules/fixed-assets.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/fa.md`: `FATable`, `FACategories`, `FAGroups`, `FAClassifications`, `FALocations`, `FAPostingProfiles`, `FAOpening`, `FADepreciations`, `FADepreciationSchedule`, `FADepreciationTypes`, `FAReEvaluations`, `FATransfers`, `FADisposalsSales`, `FADisposalsScraps`, `FACounting`, `FACountingCommittee`, `FAMaterialToFA`, `FAYears`.
- **SAP S/4HANA:** `reference/sap/finance.md`: Asset Accounting Overview, Asset Transactions, Asset Transfer Intercompany.
- **ERP4:** nothing recorded.
- **Algonova repos:** none (business-process.md M3 lists fixed assets as missing).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (FA-01 to FA-10).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Asset register with category and posting profile | FATable, FACategories, FAPostingProfiles | Asset master | — | **Adopt** | The category sets method, life and accounts; the asset carries dimensions and custody |
| Acquisition from a bill or opening | FAOpening, FAMaterialToFA | Asset acquisition | — | **Adopt + improve** | Capitalise a bill line above a dated threshold; opening assets by upload |
| Depreciation methods and schedule | FADepreciationTypes, schedule | Depreciation areas | — | **Adopt** | Straight line and reducing balance; schedule shown before posting |
| Monthly depreciation run | FADepreciations | Depreciation run | — | **Adopt** | Job per company and period; idempotent; closed periods go to a worklist |
| Revaluation | FAReEvaluations | Revaluation | — | **Adopt** | Through approval; reserve account |
| Transfer between locations, cost centres, companies | FATransfers | Asset transfer, intercompany | — | **Adopt + improve** | A cross-company transfer uses the intercompany mirror |
| Disposal by sale or scrap | FADisposalsSales, Scraps | Retirement | — | **Adopt** | Gain or loss posted; a sale creates an invoice |
| Physical count | FACounting, committee | Asset inventory | — | **Adapt** | Count session by location with mobile scan; differences go to a worklist |
| Custody to an employee | Custody link | — | — | **Adopt** | Employee custody with a handover record |
| Leases (IFRS 16) | — | Lease accounting | — | **Leave (phase 09)** | Catalogue #41 |

*10 capabilities.*
