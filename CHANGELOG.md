# CHANGELOG

All notable changes to FireMoat are documented here.

---

## [2.4.1] - 2026-05-09

- Fixed an edge case where parcels with non-contiguous lot boundaries were getting incorrect Zone 1/Zone 2 setback calculations — was producing wildly wrong clearance scores for about 3% of rural properties (#1337)
- Patched the Cal Fire 2024 table ingestion after they quietly reformatted their CSV exports again
- Performance improvements

---

## [2.4.0] - 2026-03-22

- Added support for NFPA 1144 Section 5.6 slope-adjusted ember cast zones; risk deltas now account for upslope acceleration properly instead of using the flat-terrain approximation we'd been living with since launch (#892)
- LIDAR terrain preprocessing pipeline is now parallelized — median report generation time dropped from ~90s to under 60s on typical parcels
- Underwriter export now includes a per-band multispectral confidence score so adjusters can see how much cloud cover or sensor noise affected the vegetation classification
- Minor fixes

---

## [2.3.2] - 2026-01-08

- Hotfix for a regression introduced in 2.3.1 that was causing the defensible space scoring engine to misclassify certain ornamental shrubs as grass-type fuel load — was artificially deflating risk scores in the medium-density suburban parcel set (#441)
- Tightened the FRAP hazard severity zone cross-reference logic for Oregon and Washington state setback tables, which had been defaulting to California rules when state wasn't explicitly set in the parcel metadata

---

## [2.3.0] - 2025-09-14

- Rewrote the report rendering layer from scratch — underwriter-grade PDF output now matches the layout insurance carriers actually asked for six months ago and I kept putting off
- Integrated the updated CAL FIRE clearance inspection standards (effective Aug 2025); old standard is still available as a flag for carriers who haven't migrated their pricing models yet
- Added a bulk ingestion mode for processing county-level parcel batches overnight; first run against Sonoma County completed in just under 4 hours for ~180k parcels
- Performance improvements