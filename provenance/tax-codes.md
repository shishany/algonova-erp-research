# Tax codes — provenance

The research record behind `algonova-erp/docs/design/modules/tax-codes.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/accounting.md`: `LedgerTaxAuthorities` (account type and account, default flag), `LedgerTaxCodes` (authority, code, from and to date, percentage, debit / credit / offset / intermediate accounts, reverse charge, paid by company), `LedgerTaxGroups` and `LedgerTaxGroupCodes` (a group of codes typed on customers, vendors, product groups, categories and products), `LedgerTaxReferenceTypes` (59 document types, included in settlement or not), `LedgerTaxPeriodYears` and details, `LedgerTaxSettlement*`, `LedgerTaxTransactions*`; `TaxExemptionNumber` on customer, vendor and product. Reference map §5 (tax posting called 47 times from final-approval procedures).
- **SAP S/4HANA:** `reference/sap/master-data.md` (customer tax classification per country and condition type; withholding tax type, code, exemption number, rate and dates on customers and suppliers; product purchase tax indicator per plant); `docs/sap-process-models.md` (tax lines with code, rate and base on accounting items; withholding tax).
- **ERP4:** exact decimals only. No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `organization.vat_rate numeric(6,4) default 0.15` (a constant on the organisation, the pattern to avoid) and the Saudi VAT number pattern on `crm_customer`; Tracker finance settings (`markup_pct`) and the ZATCA tariff tables (customs, not VAT). `algonova-erp` ADR-0002 (ZATCA Phase 2 deferred; fields kept).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (TX-01 to TX-12).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Tax authorities | Authorities with account | Jurisdictions | — | — | **Adopt** | Authority per country, linked to its party for payments |
| Tax codes with dated rates | Code with from / to dates, percentage and accounts | Codes per country with validity | — | Constant VAT rate on organisation (EI) | **Improve** | Stable code plus dated rate rows with source and approval; accounts in posting profiles |
| Tax groups on parties and products | Groups typed on every party and product | Tax classification and determination | — | — | **Improve** | Determination matrix: party tax status × product tax category × place of supply → code |
| E-invoice category per code | — | Tax classification | — | — | **New** | Each code maps to its e-invoice category and exemption reason (dated) so ZATCA can be added later |
| Exemption certificates | Exemption number on party and product | Exemptions with dates and rates | — | — | **Improve** | Certificate with validity and attachment; expiry warns |
| Reverse charge | Reverse-charge flag | Reverse-charge codes | — | — | **Adopt** | Flag on the code; both sides computed |
| Withholding tax | — | Withholding types and codes with exemptions | — | — | **Adapt** | Codes and dated rates now; applied on payments in phase 05 |
| Settlement and tax return | Settlement, reference types | Tax return | — | — | **Leave (to phase 05)** | The tax register and return are specified with finance |
| Filing periods | Tax period years | — | — | — | **Adapt** | Filing frequency per company as dated configuration |
| Tax-inclusive prices | — | — | — | — | **New** | Price lists say inclusive or exclusive; tax is backed out exactly |
| Rounding | Six decimals | Rounding rules | Exact decimals | Money formatter | **Improve** | Per-line calculation rounded to the currency's decimals; the document keeps code, rate, base and amount |
| Several countries | — | Country-specific | — | — | **New** | Saudi VAT active; Jordan and Oman seeded inactive with sources |

*12 capabilities: adopted 2, adapted 2, improved 4, new 3, left to phase 05 1.*

## Government sources to cite in the seeds (to confirm with the tax adviser)

- Saudi Arabia: VAT Law and Implementing Regulations (15% standard rate since 1 July 2020); ZATCA e-invoicing data dictionary (category codes S, Z, E, O and exemption reason codes); withholding tax rates under the Income Tax Law.
- Jordan: General Sales Tax Law (16% general rate).
- Oman: VAT Law (5% standard rate since 16 April 2021).
