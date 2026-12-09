# Officer360 — provenance (people modules #92, #168, #169)

The research record behind the catalogue changes of ADR-0008 (`algonova-erp/docs/module-catalogue.csv` #92, #168, #169). No specification exists yet: the people modules are specified when phase 07 and phase 09 are designed.

## Sources read

- **Officer360** (another Algonova repository, local checkout `OneDrive\Documents\GitHub\Officer360`, commit `d7fd488`): `docs/DECISIONS.md` ("Government customer: chain-of-command visibility"; "Chain of command as a materialized path": units with `path` and `depth`, a subtree is one prefix query; "KPIs cascade down the chain of command"); `docs/reference/tactical-scan-system.md` (QR, RFID, NFC and barcode carriers hold only a signed opaque token, resolved server-side; every scan, signal and redaction stored; response redacted by the scanner's authority); `docs/reference/digital-twin-profile-system.md` (readiness score with weighted, explained factors; one factor is wearable health at weight 0.22; authority-based visibility).
- **Triosuite:** `reference/triosuite/modules/hr.md` (`HrAppraisals`, `HrAppraisalTypes`), `bsc.md` (`ScoreCardGoals`, `ScoreCardMembers`, `ScoreCardDimensions`, simulation tables).
- **Executive Intelligence:** KPI engine (catalogue #139).

## What we took

| Officer360 idea | Algonova decision |
| --- | --- |
| Unit tree with path and depth | The department tree already exists (`organisation.md`); goals cascade down it. Nobody sets goals for superiors or sibling units |
| KPIs cascade down the hierarchy, scores explained and versioned | Adopted for #92, linked to the KPI engine #139 |
| Signed opaque badge token, resolved server-side | Adopted for #168; every scan logged; lost or revoked badge |
| Scan views redacted by the scanner's authority | Adopted with Algonova roles: a client sees identity and site authorisation, a manager adds position and certifications, HR sees all |
| Readiness score using wearable health | **Left out.** Ratings affect pay and careers, so a person reviews every rating and no rating is built from health data (ADR-0008). A health or wearable signal never feeds a rating |
| Command-and-control, mission and tactical content | Left out: not an ERP concern |

Harvest rows PF-01 to PF-06 in `../harvest-matrix.csv`.
