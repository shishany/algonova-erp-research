# Currencies and rates — provenance

The research record behind `algonova-erp/docs/design/modules/currencies-and-rates.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/accounting.md`: `Currencies` (per company: symbol, names, number of decimals, profit and loss ledger accounts), `CurrencyExchanges` (currency, to-currency, rate and a single `ToDate`, so no real rate history); documents carry `CurrencyID`, `ExchangeRate`, `MainCurrencyID` and main-currency amounts (for example `ProjectTable`, `Dimensions`). Reference map §4 (currency referenced by 46 tables).
- **SAP S/4HANA:** `reference/sap/finance.md` (Currency Exchange Rates app; exchange rate type on customer sales areas and on reporting results; exchange-rate difference account determination for valuation); `docs/sap-process-models.md` (postings in several currency types).
- **ERP4:** the architecture harvest map records exact decimals and the multi-currency checklist (catalogue row 37). No ERP4 code was read.
- **Algonova repos:** `algonova-erp` `packages/i18n` (exact-decimal money for SAR, JOD, OMR with their decimals); Tracker `legal_entities.currency` check (SAR, JOD, OMR) and services priced per currency; Executive Intelligence `organization.currency char(3)`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (CR-01 to CR-11).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Currency catalogue | Per company, decimals, gain and loss accounts | ISO currencies with decimals | Exact decimals | Money formatter (i18n) | **Adopt + improve** | One global ISO catalogue with decimals and Arabic names; accounts belong to finance posting profiles |
| Base currency of a company | Currency on the company | Local currency per company code | — | Currency on legal entity | **Adopt** | Fill-once on the company |
| Dated rates | One rate with a to-date | Rates by type and valid-from date | — | — | **Improve** | Rate history by type, pair and date, with source; never overwritten |
| Rate types | — | Rate types | — | — | **Adapt** | Daily, month-end, budget and agreed rates |
| Pegged currencies | — | Fixed rates | — | — | **New** | Pegs as dated configuration with their official source |
| Rate lookup | Latest rate | Rate by date | — | — | **Improve** | Latest rate on or before the date within a maximum age; otherwise the document stops |
| Rate stored on documents | Rate and main-currency amounts on documents | Rate on the document | Immutable entries | — | **Adopt** | Rate, date, type and source stored; reprints never change |
| Cross rates | — | Reference-currency translation | — | — | **Adapt** | Cross through the base currency or a peg, recorded on the document |
| Rate import | — | Upload and feed | — | Import framework | **Adapt** | Upload template now; a connector only with an approved source |
| Revaluation and gains / losses | Accounts on the currency | Valuation runs | Checklist | — | **Leave (to finance)** | Specified with the ledger in phase 05 |
| Group rates | Per company | Client-wide rates | — | — | **Improve** | One rate table for the group, with a company override |

*11 capabilities: adopted 3, adapted 3, improved 3, new 1, left to finance 1.*
