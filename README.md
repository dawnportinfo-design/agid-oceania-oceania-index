# AGID Oceania Index

AGID Oceania index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-oceania-index`
- Stage: `wave-0-index`
- Index readiness: `index-ready`
- Country data readiness: `sample-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, proof-secret, or private-key material.

## Scope

The Oceania index tracks Pacific island states, New Zealand-related packs, Papua New Guinea, maritime-adjacent regions, and staged country repositories.

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, conformance status, and
special-region display policy for Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, proof secrets, private keys, large GIS extracts,
map tiles, search indexes, routing networks, or carrier operational datasets.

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

GitHub may contain synthetic fixtures, rules, manifests, source notes, postal
status, repository placement, and quality gate metadata. Large geography,
hydrographic datasets, building polygons, OSM/Overture extracts, routing
networks, map tiles, search indexes, and generated caches must stay in external
content-addressed packs.

## Country And Territory Creation Policy

Physical country repositories are created only when they have enough content to
be useful: README, manifest, postal status, source policy, quality gates,
synthetic tests, no-raw-address guardrails, and a maintainer path. Planned child
repositories stay in this index until data volume, ownership, or pull-request
pressure justifies a split.

## Island, Maritime, And Remote Delivery Policy

Oceania packs can include island, atoll, ferry, aviation, maritime-adjacent,
remote, polar, no-postal-code, and postal-weak delivery modes. These modes must
be represented as technical address infrastructure and never as publication of
personal addresses or precise private coordinates.


## Special Region Policy

AGID repository placement is a technical address-data organization rule. It does
not imply sovereignty, recognition, or territorial ownership. Disputed, de
facto, overseas, island, desert, polar, maritime, or special regions must carry
explicit source, license, canonical region, and display policy before data
publication.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
