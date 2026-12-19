# Changelog

## [2.13.0-alpha.1] - Unofficial Fabric port (unverified)

- Target Minecraft 26.4 and Fabric; update build dependencies.
- Migrate command permission checks and block pickup/placement sounds.
- Keep Forge and NeoForge source for reference; exclude them from this build.
- Compilation and gameplay testing are pending.

## [2.12.2] - 2026-11-09

- Actually fixed compatibility with Neoforge >= 26.3.0.37-beta (Thanks to [lunan0va](https://github.com/lunan0va) for the PR!)

## [2.12.1] - 2026-11-03

- Fixed compatibility with Neoforge >= 26.3.0.37-beta (Thanks to Flat for the PR!)

## [2.12.0] - 2026-09-27

- Updated to Minecraft 26.3
- Cushions are blacklisted for carrying by default
- Fixed carried entities' head and body jittering (#996, thanks to #997)
- Fixed the Mod Menu config button erroring when Cloth Config is not installed (#976, #985, #993)
- Inventory screens are now closed after they initialize on Forge and NeoForge, fixing crashes with some screens (#983)

## [2.11.1] - 2026-08-04

- Reimplemented Forge support for Minecraft 26.2
- Switched various usages to ItemStackTemplate
