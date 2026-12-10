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

[**XTAK-VEIL-Plugin-0.3.0-r6-release.apk**](./XTAK-VEIL-Plugin-0.3.0-r6-release.apk)

The XTAK VEIL plugin connects XTAK directly to compatible XTAK VEIL radio and sensor nodes, bringing live receiver observations, node monitoring, and authorized receiver controls into the Android mapping environment.

- **Node discovery and connectivity:** Discover and save nodes by persistent Node ID, connect manually, and retain LAN and ZeroTier management endpoints. The most recently successful route is preferred, with other known routes available as fallbacks.
- **Live situational awareness:** Display supported ADS-B aircraft, AIS vessels, APRS stations, and Remote ID observations as native XTAK map items. Deterministic identifiers help avoid duplicate plugin and raw-CoT tracks. Civil CoT symbols, structured sensor metadata, and node-authoritative live/stale/expiry states are supported.
- **Node management:** Authenticated node health, antenna band assignment, receiver services, listening presets, service groups, and favorites.
- **Received messages:** Threaded message browsing, structured text, weather and activity views, APRS weather information, and Go to Map for supported observations.
- **Spectrum analyzer:** A full-screen FFT and waterfall workspace with configurable analyzer controls, detected peaks, signal selection and supported audio monitoring. Spectrum data and SDR operation remain node-owned.
- **Direct audio monitoring:** Listen to supported running analog or P25 presets exposed by the node, with local playback independent of preset start/stop controls.
- **RF-to-Mesh audio bridge:** Control and monitor the node's advertised receive-audio forwarding capability for compatible voice clients. Direct monitoring and bridging are independent; the node owns audio encoding and transport.

**Current plugin:** 0.3.0-r6 (versionCode 26). Targets XTAK / ATAK-CIV 5.5.1.8 with compatible VEIL API 1.x and Event Schema 1; the package's primary node target is VEIL v0.4.0-r46. Features depend on the connected node's advertised capabilities, configured receivers, and compatible voice clients.

R3-r6 improves LAN/ZeroTier route selection and preserves node-controlled Live SA freshness. The plugin does not require a centralized TAK Server for direct node connectivity. It is receive-only for radio observations and messages; it provides no radio message compose, reply, or transmit path. This Android APK is separate from the VEIL node/server software. Compatibility with newer node firmware and all device-side functions remains subject to testing.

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
