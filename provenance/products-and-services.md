# Products and services — provenance

The research record behind `algonova-erp/docs/design/modules/products-and-services.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/materials.md`: `InvProducts` (104 columns: template and parent product, type, classification, group, category; primary and secondary unit with factor and barcode; serial and batch control separately at purchase and sale; location, rack, shelf and bin validation; lead times; size, colour, style, brand; barcode and template; tax group and tax code; costing method; cost, purchase, sales and promoted prices on the product; last and average cost; `ShowInCompany`), `InvProductGroups` and `InvProductCategories` (defaults repeated at each level: unit, tax group, control flags, costing, ledger account, sites, users), `InvProductClassifications`, `InvProductTemplates`, `InvUOM` (per company, allowed decimals), `InvUOMConversion` (company-wide factor), `InvBarcodeTemplates`, `InvBrands`, `InvSizes`, `InvColors`, `InvProductPrices` (product, template, site, store, customer group, customer, period type, package, start and end date, minimum quantity, sales price, promoted price, discount, offer flag). `sales.md`: `SalesDiscounts` (by customer, group, payment term, product type, group, category, product), `CustPriceMethodTypes`. Module-specific price tables (`LogServicesPrices`, `SchoolRegistrationPrices`, `FleetPricingRates`, and so on).
- **SAP S/4HANA:** `reference/sap/master-data.md`, Manage Product Master Data (`C_Product`, `C_ProductBasicInfo`: product type, group, base unit, GTIN, hierarchy, brand, generic material; plant, valuation, MRP and warehouse views); `docs/sap-process-models.md` (time-sliced conditions with validity, validity periods instead of overwriting).
- **ERP4:** nothing specific to the catalogue is recorded beyond exact decimals. No ERP4 code was read.
- **Algonova repos:** Tracker `20261017000001_init.sql` (`services`: code, default fee, validity months or days; `service_documents`; `client_prices` with fee and valid from / to; `brands`, `products`, `models`), `20261111000001_workstream_engine.sql` (`ws_services`: billing type One-time / Monthly / Annual, unit text, standard price and cost, currency, SKU, category, supplier text, `is_product`), `20261102000001_text_agreements.sql` (activating an agreement writes dated client prices). Executive Intelligence `20261128000100_ajlan_foundation.sql` (`kb_product`: SKU, family, brand, model, bilingual names and descriptions, list price and currency, warranty months, install required, serialised, bilingual search fold; `svc_price_list` by visit fee or issue type).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (PS-01 to PS-15).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| One catalogue for goods and services | Products table; services priced per module | Product with type | — | Services catalogue with `is_product` (Tracker); catalogue (EI) | **Adapt** | One product record with kind: stock item, non-stock item, service, recurring service |
| Classification | Type, classification, group, category with repeated defaults | Product type, group, hierarchy | — | Category text; product family | **Improve** | One category tree of any depth; defaults inherited down the tree, shown with their origin |
| Units of measure | Units per company; company-wide conversions; primary and secondary unit | Base unit, alternative units, ISO units | — | Unit as free text | **Improve** | Global unit catalogue with dimension and decimals; base unit plus alternative units per product with exact factors |
| Barcodes | Barcode, secondary unit barcode, templates | GTIN per unit | — | — | **Adapt** | Several barcodes per product and unit; GTIN check digit |
| Variants | Templates with size, colour, style | Generic material and variants | — | — | **Adapt (later)** | Template and attributes in phase 06 |
| Serial and batch control | Separate at purchase and sale; bin-level checks | Serial profile, batch management | — | Serialised flag (EI) | **Adapt** | One tracking setting (none, batch, serial) used from phase 06 |
| Services with billing and validity | — | Service products | — | Billing type, validity, required documents (Tracker) | **Adopt (Tracker)** | Billing pattern and validity on the service; documents become the collaboration checklist |
| Price lists | Prices by product, customer, group, site, period, quantity, dates | Condition records with validity | — | Dated client prices (Tracker); price list (EI) | **Improve** | Price list with currency, tax-inclusive flag and validity; dated lines; one determination order |
| Customer prices from agreements | — | Customer-specific conditions | — | Agreement activation writes client prices (Tracker) | **Adopt (Tracker)** | Agreements write dated customer price lines through the price command |
| Simple discounts | Discounts by customer, group, product | Discount conditions | — | — | **Adapt** | Line discount on price lines; promotions in the sales module later |
| Standard cost | Cost, last and average cost on the product | Valuation views | — | Standard cost on services (Tracker) | **Adapt** | Dated standard cost for services; stock valuation belongs to inventory |
| Tax category | Tax group and tax code on the product | Tax classification per country | — | VAT rate on the organisation (EI) | **Improve** | Product carries a tax category; the code comes from tax determination |
| Company visibility | `ShowInCompany` text list | Plant and sales organisation views | — | Legal entity on the service (Tracker) | **Adapt** | Owned by one company, shared through record sharing, settings per company |
| Supplier items | Approved vendor flag | Purchasing info records | — | Supplier as text | **Adapt (later)** | Supplier item with code, unit, lead time and last price in phase 06 |
| Prices on the product record | Sales, purchase, promoted price fields | — | — | — | **Leave** | Prices live only in dated price lists |

*15 capabilities: adopted 2, adapted 8, improved 4, left out 1 (prices on the product record).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `services` and `ws_services` (`is_product = false`) | Service product; billing type → billing pattern; validity months / days → validity |
| Tracker `ws_services` with `is_product = true` | Non-stock item until inventory exists (phase 06) |
| Tracker `ws_services.standard_price` per legal entity and currency | Line in the company's standard price list in that currency |
| Tracker `client_prices` | Customer price list lines with the same valid from / to |
| Tracker `service_documents` | Checklist definition lines on the service |
| Tracker `unit` text | Mapped to a catalogue unit; unknown values listed in the import error report |
