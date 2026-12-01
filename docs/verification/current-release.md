# Current release

- Status — Local package verified.
- Package — DailyCaravan 0.1.7
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — DailyCaravan-0.1.7.zip
- ZIP SHA-256 — d02036e959d99733cec0d626cdd9f54c0090f7c3a786a6ab5278173a7e004a66
- DLL SHA-256 — c007e0d97e503782791f6dce27d46b105c72169da2c36ecf4bdbbf323fe178da
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../DailyCaravan.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 7407491f105534ee5e43f7ec94cbb2a3a7c18f66. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
