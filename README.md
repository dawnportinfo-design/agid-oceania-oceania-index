# AGID Oceania Index

AGID Oceania index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-oceania-index`
- Stage: `wave-0-index`
- Data readiness: `index-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, or private-key material.

## Scope

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, and conformance status for
Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, private keys, large GIS extracts, map tiles, or
search indexes.

## Related Repositories

- `agid-country-au` - Australia (AU)
- `agid-country-nz` - New Zealand (NZ)
- `agid-country-pg` - Papua New Guinea (PG)
- `agid-country-fj` - Fiji (FJ)
- `agid-country-vu` - Vanuatu (VU)
- `agid-country-sb` - Solomon Islands (SB)
- `agid-country-nc` - New Caledonia (NC)
- `agid-country-ws` - Samoa (WS)
- `agid-country-ki` - Kiribati (KI)
- `agid-country-to` - Tonga (TO)
- `agid-country-fm` - Micronesia (FM)
- `agid-country-pw` - Palau (PW)
- `agid-country-mh` - Marshall Islands (MH)
- `agid-country-tv` - Tuvalu (TV)
- `agid-country-nr` - Nauru (NR)
- `agid-country-gu` - Guam (GU)
- `agid-country-mp` - Northern Mariana Islands (MP)
- `agid-country-as` - American Samoa (AS)
- `agid-country-ck` - Cook Islands (CK)
- `agid-country-pf` - French Polynesia (PF)
- `agid-country-um` - United States Minor Outlying Islands (UM)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, and
quality gate metadata. Large geography, hydrographic datasets, building
polygons, OSM/Overture extracts, and generated caches must stay in external
content-addressed packs.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
