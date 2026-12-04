# Changelog

## 1.1.2-lakuna.1 (2026-12-04)
Paper 1.21.1 / Java 21 port of LielAmar/Spleef 1.1.2 (MIT).
- Added a Maven build (the original was an Eclipse-style project with no build file); original source layout kept (src/, yml files at repo root).
- paper-api 1.21.1, WorldEdit 7.3.9 (provided, still a hard depend as in the original), api-version '1.21'.
- Fixed the bundled default config: SpleefItem was "DIAMOND_SPADE", a pre-1.13 material name that no longer resolves on modern servers (Material.valueOf fails and game start silently aborts). Changed to "DIAMOND_SHOVEL".
- No Java code changes were needed; the original already used the WorldEdit 7 API.
