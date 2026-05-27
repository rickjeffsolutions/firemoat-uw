# FireMoat
> Satellite-verified defensible space scoring so underwriters stop guessing and start knowing.

FireMoat ingests multispectral satellite imagery and LIDAR terrain data to automatically score defensible space compliance for residential properties in wildfire hazard zones, producing underwriter-grade inspection reports in under 90 seconds. It cross-references Cal Fire clearance standards, NFPA 1144, and state-specific setback tables to generate per-parcel risk deltas that feed directly into insurance pricing models. Every week this isn't deployed, underwriters are flying blind on properties that are one dry August away from a total loss.

## Features
- Automated defensible space scoring from multispectral and LIDAR composite imagery
- Per-parcel risk delta engine calibrated against 14,000+ historical claims across six western states
- Native integration with ISO FireLine and Verisk Respond for seamless underwriting workflow handoff
- Cal Fire Zone 1/Zone 2 setback compliance checked against 38 state and county regulatory tables
- Sub-90-second report generation. No field inspector required.

## Supported Integrations
Verisk Respond, ISO FireLine, Cal Fire GIS API, USGS 3DEP LIDAR, Planet Labs, Nearmap, Salesforce Financial Services Cloud, Applied Epic, Guidewire PolicyCenter, SpectralEdge, ClearanceIQ, TerraScope

## Architecture
FireMoat runs as a set of loosely coupled microservices — an imagery ingestion pipeline, a compliance rules engine, a report renderer, and a scoring API — all orchestrated behind a single REST gateway. Parcel geometries and scored reports are persisted in MongoDB, which handles the high-write inspection queue with zero drama. The rules engine pulls live regulatory table updates via a Redis-backed long-term cache so setback standards never go stale between deployments. Everything is containerized, everything is stateless where it counts, and the whole stack fits on three nodes.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.