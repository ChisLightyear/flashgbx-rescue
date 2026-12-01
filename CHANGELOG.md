# Changelog

## 2026-12-01

- Added four ChisFlash cartridge profiles in [config/](config/) for GB/GBC MBC5 8 MiB, GB/GBC MBC5 MAX 32 MiB, GBA 32 MiB, and GBA 01G 128 MiB (Bank Type 1).
- The profiles define 12 NOR ID matching rules across the four cartridge types. The GB/GBC and GBA 32 MiB profiles each group chips with shared IDs.
- To install a profile, copy its TXT file into the active FlashGBX configuration directory and restart FlashGBX.
