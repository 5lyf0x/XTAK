# XTAK

XTAK is an ATAK 5.5-based Android tactical mapping implementation focused on decentralized, distributed, and resilient field operations.

This repository contains public XTAK Core source packages, compiled APKs, and companion plugin downloads. Core and plugin versions are tracked separately.

<!-- XTAK-REPOSITORY-BUILD-BEGIN -->
## Current Repository Build

**XTAK 5.5.1.8-c1 - MeshHost r2c6** (versionCode 1)

- [Signed APK](./XTAK-C1-r2c6-civ-release.apk) ([SHA-256](./XTAK-C1-r2c6-civ-release.apk.sha256))
- [Public source ZIP](./XTAK-5.5.1.8-c1-r2c6-public-source.zip) ([SHA-256](./XTAK-5.5.1.8-c1-r2c6-public-source.zip.sha256))

These files are distributed directly through the main branch, not as a new GitHub Release. The APK retains the established signing identity and has a recorded passing plugin ABI gate. Device and cross-app validation remain separate. The previous tagged release below is retained for historical reference; later plugin development candidates are not automatically bundled in Core.
<!-- XTAK-REPOSITORY-BUILD-END -->
## Previous Tagged Public Release

**XTAK 5.5.1.8**

- Release APK: [XTAK-5.5.1.8-c1-civ-release.apk](https://github.com/5lyf0x/XTAK/releases/tag/v5.5.1.8)
- Public source package: [XTAK-5.5-public-release-source.zip](./XTAK-5.5-public-release-source.zip)
- Release tag: [v5.5.1.8](https://github.com/5lyf0x/XTAK/releases/tag/v5.5.1.8)

> **Development update (December 2026):** The repository build above is the newer Core snapshot. Companion plugin candidates described below have separate compatibility and validation requirements.

## About XTAK

XTAK builds on the ATAK CIV 5.5 codebase while exploring capabilities intended for environments where connectivity may be intermittent, infrastructure may be unavailable, and peer-to-peer operation is important.

The project direction includes:

- decentralized and distributed TAK workflows
- resilient peer-to-peer communications
- local and mesh-oriented data exchange
- reduced dependence on centralized infrastructure
- tactical mapping and situational-awareness workflows
- support for extensible field integrations and plugins

XTAK is intended for experimentation, development, interoperability testing, and legitimate operational use by authorized users.

## Recent Development

The following work has been developed since the original public XTAK 5.5.1.8 release. Source-level implementations and proposed compatibility targets should not be confused with verified functionality in the current public binary.

### XTAK Core — Native Token Mesh Integration

The C1 MeshHost patch series extends the existing native XTAK interface and provides a controlled host bridge for compatible, same-signer Mesh plugins.

- Scoped native chat routes, durable outgoing-message identity, and outgoing status projection.
- Native messaging states for Pending, Sent, Delivered, Read, and Failed where supported by the provider.
- Android Keystore-backed recovery of submitted drafts, bound to the original conversation route.
- An additive host broker API for compatible Mesh Sync and Mesh Chat providers, including attachment request routing and controlled legacy draft recovery.
- Explicit provider capability negotiation and strict validation of supported attachment requests.
- Reduced duplicate success notifications when messages are queued; failure and uncertain-outcome warnings retained.

The published repository build is **C1 MeshHost r2c6**, retaining application version 5.5.1.8-c1. The workstation build record, signing identity, APK hash and recorded plugin ABI gate were checked during publishing. Device compatibility remains subject to field validation. Core does not itself implement the separate Mesh network transport or the complete attachment-transfer engine.

### Location Input Manager and GNSS

Separate Core development patches introduce a Location Input Manager for supported location sources.

- Explicit source selection and effective-location visibility.
- Internal GNSS, supported external or wearable GNSS sources, network-derived location (NETD), and manual location.
- Default single-source arbitration with hysteresis; an optional experimental All-Source Fusion mode.
- Accuracy, freshness, reliability weighting and outlier rejection in the experimental fusion mode; manual location remains a separate override.
- Optional Android Full GNSS Tracking on supported API levels.
- Satellite use/visibility counts, per-constellation telemetry and available raw carrier-frequency diagnostics.

Android and receiver capabilities determine available measurements. The platform GNSS provider remains responsible for its position solution; these changes do not introduce a new raw-GNSS position solver. These patches require verification in the matching Core build before being described as included in a public APK.

### XTAK Mesh Sync — Token Mesh v6

The companion Mesh Sync plugin is the shared provider for decentralized synchronization with compatible XTAK, TAK Map, TAK Rig and XTAK VEIL peers, subject to each application's supported object types.

Recent development includes:

- Paginated object inventories, scoped synchronization and progress-aware connection handling.
- Supported ordinary FILE payloads up to 512 MiB.
- Position Location Information (PLI), supported geographic objects and independent Mesh memberships.
- Read-only Weather Mesh recognition and publication restrictions.
- Chat eligibility policy: signed text for up to 30 days and supported Chat attachments for up to 14 days, subject to membership boundaries.
- Separation of network synchronization eligibility from local history and completed local files.

Latest documented source candidate: **D5.24**. Full physical relay cleanup, sender-side join filtering, live Android verification and cross-app conformance remain outstanding. Older clients may require new Mesh enrollment.

### XTAK Mesh Chat

The companion Mesh Chat plugin uses the shared Mesh Sync provider rather than running an independent Mesh transport engine.

- Group and private conversations with signed records, contact verification and read receipts.
- Durable outgoing messages, local conversation history and provider reconnect handling.
- Separate, negotiated Chat attachment profile supporting files up to 2 GiB with streaming, verification and transfer progress.
- Read-only Weather Meshes excluded from conversation and publication selection.
- Distinct group and private conversation icons.

Latest documented source candidate: **v0.2.19**, with compatible Mesh Sync provider and Core host API required. The 2 GiB Chat attachment profile is distinct from ordinary v6 FILE support and requires compatible peers. Full SDK compilation, deployed-network transfer limits and runtime interoperability are not certified by the source checks.

### Companion Applications

The wider XTAK ecosystem includes [TAK Map](https://github.com/5lyf0x/tak-map), [TAK Rig](https://github.com/5lyf0x/TAK-Rig), and the [XTAK Offline Map Downloader](https://github.com/5lyf0x/XTAK-Map-Downloader). Each has its own release and compatibility requirements. Features in those applications are not automatically XTAK Core features.

## Downloads

Download the current repository build from the links above. Older tagged builds remain available from the GitHub **Releases** page:

[Download XTAK releases](https://github.com/5lyf0x/XTAK/releases)

The previous tagged Core release APK is:

`XTAK-5.5.1.8-c1-civ-release.apk`

For integrity verification, the SHA-256 digest of that previous tagged APK is:

```text
c99cce516da0e847314647332b89f639752b32102a90649b67bc6d7530c1feca
```

## Source Code

The previous tagged release source package is also retained in this repository:

`XTAK-5.5-public-release-source.zip`

This archive contains the source associated with the public XTAK 5.5 release.

## Plugins

XTAK includes several companion plugins that extend the base application with additional field capabilities.

> **Development status:** All of the plugins below are still under active development. Each is at least partially functional, but features, compatibility, user interface, and behavior may change between builds.

### XTAK VISION

[XTAK VISION R2-i16-release.apk](./XTAK%20VISION%20R2-i16-release.apk)

XTAK VISION is a camera and augmented-reality plugin for displaying nearby TAK objects in the live camera view. It is designed to provide a tactical heads-up view with projected object positions, bearing/distance information, native item details, observation and media capture features, and source-aware highlighting for supported sensor tracks.

### XTAK ADS-B

[XTAK-ADSB-0.1.0-i03-civRelease.apk](./XTAK-ADSB-0.1.0-i03-civRelease.apk)

XTAK ADS-B brings aircraft tracking data into XTAK. It is intended to receive and display ADS-B-derived aircraft positions as live situational-awareness objects on the map for local air-traffic awareness and sensor integration.

### XTAK Voice

[XTAK-Voice-0.1.0-r1-r6-r3-r7-civRelease.apk](./XTAK-Voice-0.1.0-r1-r6-r3-r7-civRelease.apk)

XTAK Voice adds voice-communications capability to XTAK. It is primarily geared toward Token Mesh transport for decentralized and resilient field voice communications, while also supporting—and continuing to expand—compatibility with TAK Voice workflows. Development is ongoing around transport, audio handling, controls, and interoperability. Compatibility depends on matching host and peer versions.

### XTAK WRAITH

[XTAK-WRAITH-0.2.0-r3-civRelease.apk](./XTAK-WRAITH-0.2.0-r3-civRelease.apk)

XTAK WRAITH is a wireless Remote ID detection and tracking plugin for unmanned aircraft. It scans supported Bluetooth and Wi-Fi Remote ID broadcasts, extracts available aircraft information, and plots detected UAVs in XTAK for local situational awareness.

### XTAK VEIL

[**Download XTAK VEIL Android Plugin — 0.3.0-r6**](./XTAK-VEIL-Plugin-0.3.0-r6-release.apk)

[**Download the XTAK VEIL node software and view its GitHub repository**](https://github.com/5lyf0x/XTAK-VEIL)

XTAK VEIL is a standalone, Raspberry Pi-based software-defined radio (SDR) sensor and radio-monitoring platform. It combines aviation and maritime awareness, radio reception, environmental information, spectrum analysis, offline mapping, and networked sensor services in one independently operated node.

VEIL can operate entirely through its own browser-based WebUI or integrate with XTAK, TAK Map, TAK Rig, and compatible XTAK Voice clients. A centralized TAK Server is not required for direct node connectivity. The Android plugin is the XTAK interface to a VEIL node; it is not the node software itself.

#### VEIL receiver and decoder services

The following catalog covers the VEIL node's public beta capabilities and subsequent development through v0.4.0-r94. Not every service is included in the older public beta or exposed by the R3-r6 Android plugin.

| Service | Function |
| --- | --- |
| ADS-B / ADS-R / TIS-B | Receive and display aircraft position, identity, altitude, speed, and available aviation metadata, including supported rebroadcast and traffic-information source classifications. |
| AIS | Receive maritime vessel position, identification, movement, and supported search-and-rescue observations. |
| APRS | Decode supported amateur-radio position reports, messages, station telemetry and weather observations, with station and device metadata enrichment. |
| ACARS | Receive and decode supported VHF aircraft communications and message records. |
| VDL2 | Receive and decode supported VHF Digital Link Mode 2 aviation data. |
| Remote ID | Receive supported Bluetooth and Wi-Fi drone identification broadcasts using a compatible receiver path. |
| Analog RX | Receive AM, FM, NFM and supported mono WFM audio through configurable listening presets, with gain, bandwidth and squelch controls. |
| Analog Scan | Scan configured frequency lists or compatible channel groups, with activity detection, hold/skip controls, and audio monitoring. |
| P25 / OP25 | Monitor supported unencrypted conventional and trunked P25 digital voice services, including sequential group scanning where supported. |
| Weather Satellite | Experimental direct reception and decoding of Meteor-M LRPT weather-satellite imagery using SatDump, with offline orbital predictions and scheduled or manual reception. |
| FIS-B | Receive supported 978 MHz UAT Flight Information Service-B products through the compatible dump978/FIS-B decoder chain, cache decoded weather information, and display available reports and geographic overlays. |

Managed receive-only channel catalogs include FRS (22 channels), GMRS (30), CB (40), MURS (5), and NOAA Weather (7), plus curated aviation, marine, rail, and national interoperability listening presets. Users can create their own presets, groups, favorites and scan lists.

#### VEIL node features

**Radio and antenna management**

- Interactive spectrum analyzer with FFT, waterfall, detected peaks, frequency identification, signal selection and listening.
- Single-antenna operation or supported four-port HMC7992 SP4T antenna switching, automatic service-to-band routing, and manual port selection.
- Managed receiver activation and handoff, service health and live reception statistics, tuner diagnostics, automatic recovery safeguards and bounded diagnostic WAV/IQ captures.
- Native and legacy analog/APRS receiver options, configurable gain, frequency correction and supported activity detection.
- SDR ownership is coordinated by the node; multiple primary receiver workloads are not automatically simultaneous on a single SDR. Independent Remote ID reception depends on the configured hardware.

**Audio and communications**

- Live audio monitoring from supported analog, scan and clear P25 services through compatible browser and Bluetooth audio paths.
- RF-to-Mesh receive-audio forwarding for compatible XTAK Voice clients, with node-managed audio encoding and distribution.
- Direct listening and receive-audio forwarding are separate controls.
- Receive-only operation: VEIL is not a general-purpose RF transmitter and does not decrypt encrypted voice.

**Live situational awareness and offline mapping**

- Standalone geographic map with supported aircraft, vessel, APRS and Remote ID observations, source filters, object details, search, measurement and available receiver coverage overlays.
- Live/stale/expiry management, structured observation metadata, local reference databases and supported aircraft, APRS and maritime identity enrichment.
- Cursor-on-Target (CoT) output to compatible TAK clients over configured network interfaces, including supported LAN and ZeroTier paths.
- Online basemaps, authorized custom XML map sources and node-hosted raster MBTiles with local download/import, persistent download checkpoints and retry support.
- Direct read-only USB offline map access using compatible packages prepared with the [XTAK Offline Map Downloader](https://github.com/5lyf0x/XTAK-Map-Downloader).
- USB GNSS location in newer builds, with Automatic (GPS preferred, manual fallback), GPS Only and Manual Only modes.

**Weather and environmental information**

- APRS weather station observations and managed NOAA Weather radio listening presets.
- Meteor-M satellite pass predictions from cached TLEs, scheduled capture, reception statistics, local imagery retention and offline orbital data workflows.
- FIS-B national and regional NEXRAD radar, lightning, METAR, winds and temperatures aloft, cloud tops, and supported severe-weather advisory and NOTAM/TFR products.
- Local weather-product caching, reception/expiration tracking, independently configurable map overlays, station reference data, transmitter reference information and raw/readable report inspection.
- Dedicated managed FIS-B Weather Token Mesh in newer builds, publishing supported weather POINT/AREA objects to compatible peers with configurable overlays, pause and transmission-rate controls.

FIS-B and satellite products depend on actual RF reception, compatible decoder setup and available station/geometry data. Missing radar data does not imply clear weather. These experimental weather tools are not certified for aviation navigation or safety decisions.

**Token Mesh and distributed operation**

- Independent node discovery, direct authenticated API access, normalized WebSocket event streams and reconnect/resynchronization support.
- PLI reception through compatible Token Mesh memberships.
- A managed read-only FIS-B Weather Mesh using the newer v6 transport: VEIL publishes its weather objects, does not ingest or transmit PLI on that weather Mesh, and does not accept peer Chat, general geographic objects or FILE payloads there.
- No claim of full bidirectional Token Mesh v6 conformance for VEIL. The weather publisher is intentionally distinct from a general Mesh Sync peer.

**Messages, network and field administration**

- Browser-based service and configuration workspace with message filtering, conversation history, protected messages, retention settings and backup/restore.
- Receiver service groups, favorites, presets and import/export workflows.
- Network and Wi-Fi management, provisioning mode, interface-specific management and sensor-output policies, and supported ZeroTier connectivity.
- Authenticated node sessions, persistent node identity, health and service monitoring, CPU temperature, throttling, memory/storage status and receiver diagnostics.
- Configuration snapshots, recovery actions, authenticated maintenance terminal, and online/offline dependency installation workflows for supported Raspberry Pi OS aarch64 systems.
- Internet/local NTP, newer USB GNSS UTC fallback and supported RF RDS time synchronization; ordinary GPS clock synchronization is not precision RF timing.

#### XTAK Android plugin features

The published Android plugin provides a native interface to compatible VEIL node capabilities:

- Node discovery, manual connections, saved Node IDs, LAN/ZeroTier endpoint selection and connection fallback.
- Supported live ADS-B, AIS, APRS and Remote ID objects displayed as native XTAK map items, with deterministic identity and node-controlled freshness.
- Authenticated node health, antenna band assignment, receiver service controls, listening presets, groups and favorites.
- Received-message browsing, threaded history, weather and activity views, APRS weather details and Go to Map where supported.
- Full-screen spectrum FFT/waterfall, analyzer settings, detected peaks, signal selection and supported audio monitoring.
- Direct monitoring of supported analog and P25 presets and control of the node's advertised RF-to-Mesh receive-audio bridge.

**Current Android plugin:** 0.3.0-r6 (versionCode 26), targeting XTAK / ATAK-CIV 5.5.1.8 and compatible VEIL API 1.x / Event Schema 1. Its original primary node target is VEIL v0.4.0-r46. R3-r6 improves LAN/ZeroTier route selection and preserves node-controlled Live SA freshness. Newer node features may require the standalone WebUI or other compatible clients; the plugin does not automatically expose every newer VEIL service or setting.

#### Hardware, availability and development status

VEIL targets Raspberry Pi OS aarch64 with supported SDR hardware, antennas and optional accessories. Development has used RTL-SDR-class receivers including the Nooelec NESDR Nano 3. Some services require separately installed third-party decoders or dedicated hardware. Actual reception and performance depend on the antenna, receiver, RF environment and available computing resources.

The [XTAK VEIL GitHub repository](https://github.com/5lyf0x/XTAK-VEIL) provides the separately distributed node software. At the time of this update its README identifies v0.4.0-r32 as the public beta target; newer development through r94 may not yet be published there. The service catalog above intentionally distinguishes the wider VEIL development platform from the currently downloadable Android plugin and older public node beta. Field testing and cross-version compatibility remain ongoing.


## Building

XTAK is based on the ATAK CIV 5.5.1.8 Android codebase and uses the Android/Gradle build system.

A typical development environment requires:

- Android SDK
- a compatible JDK
- Gradle dependencies required by the ATAK/XTAK source tree
- appropriate local Android SDK configuration
- signing configuration for release builds

Release signing material is intentionally **not** included in the public source package. Developers building their own APK should configure their own signing credentials locally. Public source exports should preserve applicable licenses, notices, required build inputs and source modifications, while excluding private signing credentials, workstation-specific configuration, private patch backups, logs and generated caches.

## Installation

Install the release APK on a compatible Android device using your preferred Android deployment method.

For ADB installation:

```powershell
adb install XTAK-C1-r2c6-civ-release.apk
```

For an upgrade over an already installed compatible build:

```powershell
adb install -r XTAK-C1-r2c6-civ-release.apk
```

Android signing compatibility still applies. In-place upgrades require a compatible signing identity; preserve the existing signing lineage and back up important application data. A signing mismatch is not a reason to uninstall an existing installation without first considering data loss and plugin compatibility.

## Project Status

XTAK is actively developed and may contain experimental or evolving functionality.

Public releases represent specific tested snapshots. Development builds and unreleased features may differ from the public release available here.

## Licensing

XTAK incorporates and modifies software from the ATAK ecosystem and may also include third-party components with their own license requirements.

Users and redistributors are responsible for complying with all applicable licenses included with the source and its dependencies. Refer to the license and notice files contained in the source package for the authoritative terms that apply to individual components.

## Disclaimer

XTAK is an independent project and is not an official TAK Product Center release.

ATAK, TAK, and related names may be trademarks of their respective owners. References to upstream projects are provided for technical identification and compatibility context.

Use this software only in accordance with applicable laws, regulations, licenses, organizational policies, and authorization requirements.
