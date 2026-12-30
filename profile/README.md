# Team Awareness Kit for New Zealand (TAK.NZ)

## Background

The [Team Awareness Kit (TAK)](https://tak.gov/solutions/emergency) provides Fire, Emergency Management, and First Responders an operationally agnostic tool for improved situational awareness and a common operational picture. 

TAK.NZ provides multiple repos to deploy TAK infrastructure on AWS. These repos are based on the work of the [Colorado Centre of Excellence for Advanced Technology Aerial Firefighting](https://github.com/dfpc-coe), the driving force behind [COTAK](https://cotak.gov/) - Colorado’s free real-time location service for emergency responders. 

## Architecture Layers

The TAK infrastructure is provided through multiple layers, each in a distinct GitHib repo. Layers can be deployed in multiple independent environments. As an example:

```
        PRODUCTION ENVIRONMENT       .         DEMO ENVIRONMENT              .        DEVELOPMENT ENVIRONMENT
        Domain: tak.nz               .         Domain: try.tak.nz            .        Domain: dev.tak.nz
        Deployed via CI/CD           .         Deployed via CI/CD            .        Deployed manually
                                     .                                       .                
┌──────────────┐   ┌──────────────┐  .  ┌──────────────┐   ┌──────────────┐  .  ┌──────────────┐   ┌──────────────┐
│ UtilsInfra   │   │   AI Infra   │  .  │ UtilsInfra   │   │   AI Infra   │  .  │ UtilsInfra   │   │   AI Infra   │
│              │   │              │  .  │              │   │              │  .  │              │   │              │
└──────────────┘   └──────────────┘  .  └──────────────┘   └──────────────┘  .  └──────────────┘   └──────────────┘
       │   │         │               .         │   │         │               .         │   │         │
       │   │         │               .         │   │         │               .         │   │         │
┌──────────────┐     │               .  ┌──────────────┐     │               .  ┌──────────────┐     │
│ MediaInfra   │     │               .  │ MediaInfra   │     │               .  │ MediaInfra   │     │
│              │     │               .  │              │     │               .  │              │     │
└──────────────┘     │               .  └──────────────┘     │               .  └──────────────┘     │
   │   │   │         │               .     │   │   │         │               .     │   │   │         │
   ▼   ▼   │         │               .     ▼   ▼   │         │               .     ▼   ▼   │         │
┌──────────────┐   ┌──────────────┐  .  ┌──────────────┐   ┌──────────────┐  .  ┌──────────────┐   ┌──────────────┐
│ CloudTAK     │   │ Team Manager │  .  │ CloudTAK     │   │ Team Manager │  .  │ CloudTAK     │   │ Team Manager │
│              │   │              │  .  │              │   │              │  .  │              │   │              │
└──────────────┘   └──────────────┘  .  └──────────────┘   └──────────────┘  .  └──────────────┘   └──────────────┘
       │   │         │   │   │       .         │   │         │   │   │       .         │   │         │   │   │
       ▼   ▼         ▼   ▼   │       .         ▼   ▼         ▼   ▼   │       .         ▼   ▼         ▼   ▼   │
┌─────────────────────────┐  │       .  ┌─────────────────────────┐  │       .  ┌─────────────────────────┐  │
│         TakInfra        │  │       .  │         TakInfra        │  │       .  │         TakInfra        │  │
│                         │  │       .  │                         │  │       .  │                         │  │
└─────────────────────────┘  │       .  └─────────────────────────┘  │       .  └─────────────────────────┘  │
                │            │       .                  │            │       .                  │            │
                ▼            ▼       .                  ▼            ▼       .                  ▼            ▼
┌─────────────────────────────────┐  .  ┌─────────────────────────────────┐  .  ┌─────────────────────────────────┐
│        AuthInfra                │  .  │        AuthInfra                │  .  │        AuthInfra                │
│                                 │  .  │                                 │  .  │                                 │
└─────────────────────────────────┘  .  └─────────────────────────────────┘  .  └─────────────────────────────────┘
                │                    .                    │                  .                   │
                ▼                    .                    ▼                  .                   ▼
┌─────────────────────────────────┐  .  ┌─────────────────────────────────┐  .  ┌─────────────────────────────────┐
│        BaseInfra                │  .  │        BaseInfra                │  .  │        BaseInfra                │
│                                 │  .  │                                 │  .  │                                 │
└─────────────────────────────────┘  .  └─────────────────────────────────┘  .  └─────────────────────────────────┘
```

| Layer | Description | Status | CI/CD pipeline |
|-------|-------------|--------------|----------------|
| [**BaseInfra**](https://github.com/TAK-NZ/base-infra)  | Foundation: VPC, ECS, S3, KMS, ACM | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/base-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/base-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/base-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/base-infra/actions/workflows/production-deploy.yml) |
| [**AuthInfra**](https://github.com/TAK-NZ/auth-infra) | SSO via Authentik, LDAP | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/auth-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/auth-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/auth-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/auth-infra/actions/workflows/production-deploy.yml) |
| [**TAKInfra**](https://github.com/TAK-NZ/tak-infra) | TAK Server | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/tak-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/tak-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/tak-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/tak-infra/actions/workflows/production-deploy.yml) |
| [**Team Manager**](https://github.com/TAK-NZ/TAKTeamManager) | Manage TAK orgs & teams, users, devices, and channels | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/TAKTeamManager/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/TAKTeamManager/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/TAKTeamManager/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/TAKTeamManager/actions/workflows/production-deploy.yml) |
| [**CloudTAK**](https://github.com/TAK-NZ/CloudTAK) | CloudTAK web interface, ETL | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/CloudTAK/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/CloudTAK/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/CloudTAK/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/CloudTAK/actions/workflows/production-deploy.yml) |
| [**MediaInfra**](https://github.com/TAK-NZ/media-infra) | Media Streaming | ✅ Available | [![Demo Testing](https://github.com/TAK-NZ/media-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/media-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/media-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/media-infra/actions/workflows/production-deploy.yml) |
| [**UtilsInfra**](https://github.com/TAK-NZ/utils-infra)  | Various utility functions | ✅ Available | [![Demo Testing Pipeline](https://github.com/TAK-NZ/utils-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/utils-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/utils-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/utils-infra/actions/workflows/production-deploy.yml) |
| [**AIInfra**](https://github.com/TAK-NZ/ai-infra)  | AI features: chat bot, agents, knowledge bases and tools | ✅ Available | [![Demo Testing Pipeline](https://github.com/TAK-NZ/ai-infra/actions/workflows/demo-deploy.yml/badge.svg)](https://github.com/TAK-NZ/ai-infra/actions/workflows/demo-deploy.yml) [![Production](https://github.com/TAK-NZ/ai-infra/actions/workflows/production-deploy.yml/badge.svg)](https://github.com/TAK-NZ/ai-infra/actions/workflows/production-deploy.yml) |

**Deployment Order**: BaseInfra must be deployed first, followed by AuthInfra, TakInfra, Team Manager, CloudTAK, and finally MediaInfra. Each layer imports outputs from layers below via CloudFormation exports.

Each stacks is provided in a `Prod` type with full resiliency built-in and a `Dev-Test` type with reduced resiliency for optimized cost. 

## Extract, Transform, Load (ETL)

TAK.NZ uses CloudTAK's ETL capabilities to extract, transform and load 3rd party data into the TAK ecosystem. The following ETL are currently in use:

| ETL | Description | Data Source | Availability | CI/CD pipeline |
|-----|-------------|-------------|--------------|----------------|
| [**ETL-ADSBX**](https://github.com/TAK-NZ/etl-adsbx)  | Aircraft location data via Automatic Dependent Surveillance-Broadcast (ADS-B) | [ADSBExchange.com](https://www.adsbexchange.com/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-adsbx/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-adsbx/actions/workflows/etl-deploy.yml) |
| [**ETL-AISHub**](https://github.com/TAK-NZ/etl-aishub) | Vessel locations based on automatic identification system (AIS) data | [Open Waters](https://openwaters.io/ais/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-aishub/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-aishub/actions/workflows/etl-deploy.yml) |
| [**ETL-APRS**](https://github.com/TAK-NZ/etl-aprs)  | Listed APRS (Automatic Packet Reporting System) stations |  | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-aprs/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-aprs/actions/workflows/etl-deploy.yml) |
| [**ETL-ArcGIS**](https://github.com/TAK-NZ/etl-arcgis)  | Any ArcGIS data from ESRI Feature and MapServer | [Department of Conservation](https://doc-deptconservation.opendata.arcgis.com/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-arcgis/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-arcgis/actions/workflows/etl-deploy.yml) |
| [**ETL-Avalanche**](https://github.com/TAK-NZ/etl-avalanche) | NZ Avalanche Advisory (NZAA) risk data | [New Zealand Avalanche Centre](https://www.avalanche.net.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-avalanche/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-avalanche/actions/workflows/etl-deploy.yml) |
| [**ETL-CAPNZ**](https://github.com/TAK-NZ/etl-capnz) | Alerts via [Common Alerting Protocol (CAP-NZ)](https://www.civildefence.govt.nz/cdem-sector/guidelines/common-alerting-protocol) | [MetService Weather Warnings](https://alerts.metservice.com/warnings/home), Civil Defense Emergency Mobile Alert | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-capnz/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-capnz/actions/workflows/etl-deploy.yml) |
| [**ETL-FIRMS**](https://github.com/TAK-NZ/etl-firms)  | Satellite based fire detection with land cover masking and fire season awareness | [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/), [Manaaki Whenua / Landcare Research](https://lris.scinfo.org.nz/), [Fire and Emergency NZ (FENZ)](https://www.checkitsalright.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-firms/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-firms/actions/workflows/etl-deploy.yml) |
| [**ETL-FloodHub**](https://github.com/TAK-NZ/etl-floodhub)  | Riverine and flash flood predictions | [Google Flood Hub](https://sites.research.google/floods/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-floodhub/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-firms/actions/workflows/etl-floodhub.yml) |
| [**ETL-GeoNet-Quakes**](https://github.com/TAK-NZ/etl-geonet-quakes)  | Earthquake epicenter locations | [GeoNet New Zealand](https://www.geonet.org.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-geonet-quakes/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-geonet-quakes/actions/workflows/etl-deploy.yml) |
| [**ETL-GeoNet-VolcanoCams**](https://github.com/TAK-NZ/etl-geonet-volcanocams)  | Volcano cameras | [GeoNet New Zealand](https://www.geonet.org.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-geonet-volcanocams/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-geonet-volcanocams/actions/workflows/etl-deploy.yml) |
| [**ETL-GeoJSON**](https://github.com/TAK-NZ/etl-geojson)  | Any GeoJSON data from an HTTP(S) endpoint | [NZ Transport Agency Waka Kotahi](https://nzta.govt.nz/), [GeoNet New Zealand](https://www.geonet.org.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-geojson/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-geojson/actions/workflows/etl-deploy.yml) |
| [**ETL-InReach**](https://github.com/TAK-NZ/etl-inreach)  | Garmin InReach satellite messenger tracking | [Garmin InReach](https://www.garmin.com/en-NZ/c/outdoor-recreation/satellite-communicators/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-inreach/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-inreach/actions/workflows/etl-deploy.yml) |
| [**ETL-SafeSwim**](https://github.com/TAK-NZ/etl-safeswim)  | Beach water quality and lifeguard patrol status | [Safeswim](https://safeswim.org.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-safeswim/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-safeswim/actions/workflows/etl-deploy.yml) |
| [**ETL-WLG-Metlink**](https://github.com/TAK-NZ/etl-wlg-metlink)  | [Wellington Metlink](https://www.metlink.org.nz/) vehicle locations | [Metlink Open Data](https://opendata.metlink.org.nz/) | ✅ Available | [![Build and Deploy ETL](https://github.com/TAK-NZ/etl-wlg-metlink/actions/workflows/etl-deploy.yml/badge.svg)](https://github.com/TAK-NZ/etl-wlg-metlink/actions/workflows/etl-deploy.yml) |

## CloudTAK plugins

TAK.NZ uses the following plugins to extend the functionality of CloudTAK:

| Plugin | Description | Availability |
|---------|-------------|----------|
| [**Live Weather**](https://github.com/TAK-NZ/cloudtak-plugin-weather) | Overlay current precipitation, clouds or rain radar onto your digital map. | ✅ |
| [**Rubbersheets**](https://github.com/TAK-NZ/cloudtak-plugin-rubbersheet) | Use a photo or PDF, georectify it, and overlay it directly onto your digital map. | ✅ |
| [**SAR travel time**](https://github.com/TAK-NZ/cloudtak-plugin-sar) | Terrain-aware search and rescue range rings and travel-time isochrones for New Zealand. | ✅ |
| [**WASP (Wide Area Search)**](https://github.com/TAK-NZ/cloudtak-plugin-wasp) | Reports, victims and hazards, shared with ATAK through a Data Sync. | ✅ |

## Symbology

TAK.NZ provides custom iconsets based on New Zealand standards:

| Iconset | Description | Standard | Availability |
|---------|-------------|----------|--------------|
| [**GEMA NZEM Symbology Set**](https://github.com/TAK-NZ/iconset-nzem-symbology) | Emergency management symbols for TAK | [GEMA New Zealand Emergency Management](https://hub.gema.nz/) | ✅ |
| [**Public Safety Vessels Symbology Set**](https://github.com/TAK-NZ/iconset-pubsafety-vessels) | Custom TAK iconset for public safety vessels used in New Zealand emergency management operations |  | ✅ |
| [**Safeswim**](https://github.com/TAK-NZ/etl-safeswim/tree/main/iconset) | A custom TAK iconset for Safeswim beach water quality and lifeguard patrol status |  | ✅ |

## Mobile Apps

| Platform | Availability |
|----------|--------------|
| [Android](https://github.com/TAK-NZ/CloudTAK/releases/tag/android-latest) | ✅ |
| iOS | ⏳ |

## Examples

TAK.NZ CloudTAK web based TAK client interface. Various real-time data imported with CloudTAK Extract/Transform/Load (ETL) functions are displayed. 

![TAK.NZ CloudTAK Screenshot](images/TAK-NZ-CloudTAK-Example.png)

## Project Management

- [TAK.NZ Roadmap](https://github.com/orgs/TAK-NZ/projects/2)

## License

TAK.NZ is distributed under [AGPL-3.0-only](../LICENSE)\
Copyright (C) 2025-2026 - Christian Elsen, Team Awareness Kit New Zealand (TAK.NZ)
