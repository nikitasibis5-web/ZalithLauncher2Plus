# Pigeon Launcher

Pigeon Launcher is an Android-first Minecraft: Java Edition launcher project based on the open-source Zalith Launcher 2+ codebase.

> This is an unofficial community project and is not affiliated with Mojang Studios, Microsoft, Zalith Launcher, CurseForge, or Modrinth.

## Project direction

- Keep the proven Android Java runtime and game-launch pipeline from the upstream codebase.
- Build a distinctive Pigeon identity and a polished, configurable mobile interface.
- Preserve version management, Forge/Fabric/NeoForge/Quilt support, controls, resource packs, shaders, and modpacks already present in the base.
- Make the in-app content browser easy to use, with clear source labels and filters.
- Add a safe update flow: check for a release, show what's new, let the user download it, then hand the APK to Android's package installer. Android still requires the user to confirm installation.

## Mod and modpack sources

The base project already contains integrations for:
- **Modrinth** — mod, resource-pack, shader and modpack discovery through its public API.
- **CurseForge** — project and file discovery through the CurseForge API. Some requests require a configured API key; never commit private keys.
- **Local files** — import compatible mod JARs and modpack archives from device storage.

The UI should expose these as clearly separated source choices, not scrape their websites. Each result should show its source, Minecraft version, loader compatibility, file version and project page. Respect each provider's terms, attribution and distribution restrictions; CurseForge projects may restrict direct third-party downloads.

## Build

The Android app is in `ZalithLauncher/`. A manual GitHub Actions workflow named **Pigeon Android APK** builds a debug APK and publishes it as a workflow artifact.

## Licensing and attribution

This project is derived from Zalith Launcher 2+ and the Zalith Launcher 2 project, both under GPL-3.0. Keep upstream copyright notices and the GPL-3.0 license with distributed builds. Publish corresponding source for distributed modified binaries as required by the license. See [LICENSE](LICENSE) and [UPSTREAM_NOTICES.md](UPSTREAM_NOTICES.md).

## Current status

The `pigeon-launcher` branch is the start of the Pigeon rebrand. Branding and build automation are being established before deeper UI redesign and update-client integration. A successful CI build is required before calling any APK install-ready.
