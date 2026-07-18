# OBIS Jellyfish Data Coverage

Summary of what the [Ocean Biodiversity Information System (OBIS)](https://obis.org) API (`api.obis.org/v3`) holds for jellyfish, pulled directly from the live API on 2026-07-18.

## Taxonomic groups covered

"Jellyfish" spans four classes under phylum Cnidaria, subphylum Medusozoa:

| Class | Common name | OBIS taxonID | Occurrence records | Year range |
|---|---|---|---|---|
| Scyphozoa | True jellyfish | 135220 | 103,619 | 1758–2026 |
| Cubozoa | Box jellyfish | 135219 | 2,507 | 1830–2025 |
| Staurozoa | Stalked jellyfish | 265044 | 3,805 | 1880–2025 |
| Hydrozoa | Hydromedusae (incl. siphonophores, Portuguese man o' war) | 1337 | 866,012 | 1758–2026 |

Note: Hydrozoa is the largest bucket but also includes many non-jellyfish colonial polyp forms, so its count overstates strict "jellyfish" coverage.

## What each record contains

Example fields from a real occurrence record (*Aurelia aurita*, Scyphozoa):

- **Taxonomy**: full rank chain (kingdom → phylum → subphylum → class → subclass → order → family → subfamily → genus → species) with WoRMS `aphiaID` / `scientificNameID` per rank
- **Location**: `decimalLatitude`/`decimalLongitude`, country, county, locality, continent, `shoredistance`, `bathymetry`
- **Depth & environment**: `depth`, `minimumDepthInMeters`, `maximumDepthInMeters`, `sst` (sea surface temperature), `sss` (sea surface salinity)
- **Time**: `eventDate`, year/month/day, `date_start`/`date_mid`/`date_end` (epoch ms)
- **Collection metadata**: `basisOfRecord` (e.g. HumanObservation), `institutionCode`, `collectionCode`, `samplingProtocol`, `samplingEffort`, `datasetID`, `catalogNumber`, `occurrenceID`
- **Status flags**: `occurrenceStatus` (present/absent), `marine` (bool), `dropped`/`absence` flags, QC `flags` array

The separate taxon lookup (`/v3/taxon/{name}`) adds vernacular names, taxonomic status, and habitat booleans (`is_marine`/`is_brackish`/`is_freshwater`/`is_terrestrial`).

## What's NOT included

This is occurrence/presence data, not population or biological metrics:

- No population density or abundance trends
- No toxicity/sting-severity data
- No life-cycle stage (polyp vs. medusa) as a structured field — may appear inconsistently in free-text `dynamicProperties`
- Environmental fields (sst, sss, bathymetry) are not populated on every record

## Useful API endpoints

- `GET /v3/occurrence?taxonid={id}&size=N` — occurrence records for a taxon (response `.total` gives full count)
- `GET /v3/taxon/{name}` — taxonomy + vernacular names + habitat flags
- `GET /v3/statistics/years?taxonid={id}` — record counts by year
