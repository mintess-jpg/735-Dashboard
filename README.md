<p align="center"><img src="logo.png" width="108" alt="735 Dashboard logo"></p>

# 735 Dashboard

An experimental, read-only vehicle telemetry dashboard for Changan Qiyuan A05 Android 9 head units.

[Prereleases](https://github.com/mintess-jpg/735-Dashboard/releases) · [735 Connect](https://github.com/mintess-jpg/735-Connect) · [735 Soundpad and Share](https://github.com/mintess-jpg/735-Sounpad)

## v0.6.2 · Preview

- Original 735 pixel speedometer icon and original vehicle diagrams.
- AZ, EN, RU, TR, UZ and KK languages.
- Read-only SOC diagnostic through the head unit's existing service. No extracted OEM SDK bytecode or factory artwork is bundled.
- Settings → Updates checks GitHub prereleases and verifies the APK SHA-256, package, version and installed signer before Android installation.

**Experimental:** Car API access is restricted on the tested firmware. Actual SOC delivery, energy-flow direction and temperature channels are unverified. Missing or unverified readings remain unavailable. The diagram is neutral pending verification. Install and test while parked.

Use the same signing certificate as the installed app. If the installed APK was re-signed locally, apply that same authorized signer again using 735 Connect. This independent community project is not affiliated with Changan.

No factory APK, vehicle dump or signing key is included in this repository or release. Geist fonts include their OFL license.
