# ChoVa BlackBox Offline Korea Road Address Packs

This repository hosts **data files only** (no application source code) for offline Korean road-name and building-number address lookup used by **ChoVa BlackBox** (Android & iOS).

## Release Packs (`v1`)

| Source Option | Asset File | Status | Attribution |
| --- | --- | --- | --- |
| OpenStreetMap (`OSM`) | `kr_road_osm_v1.bin.gz` | Available | © OpenStreetMap contributors (ODbL), via Geofabrik |
| MOIS Korea (`MOIS`) | `kr_road_mois_v1.bin.gz` | Pending official TXT upload | Ministry of the Interior and Safety (`business.juso.go.kr`) |

## Format (`CVAD` v1)
Compact Big-Endian binary grid index (`0.02° x 0.02°` cells) designed for low-memory random-access lookup (`< 300 KB` RAM, `< 1 ms` query latency) on mobile dashcam devices.

Check `manifest.json` in the `v1` release for exact URLs, SHA-256 checksums, sizes, and availability flags.
