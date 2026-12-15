# Oni PC Preservation (2001)

Working preservation and playability restoration for **Oni** (2001, Windows, Bungie West), tested on the ROG Ally X.

- Portfolio guide: https://www.anthonylzq.dev/preservation/oni/
- Archive.org item: https://archive.org/details/oni-pc-preservation-pack

## Contents

- `preservation-guides/oni.md` - the working configuration: verified sources with SHA-256, install, the Anniversary Edition mod chain (.NET 3.5, AEInstaller2 quirks), the fixed 640x480 render buffer, Steam Input and the full problem/fix table.
- `preservation-guides/steam-layouts/` - the final Steam Input layout (.vdf) for the ROG Ally X. The community base stays out of the public layer; its credit lives in the guide.
- `configs/oni/` - key config, Daodan ini and per-file destinations in its own README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Verified primary source

`Oni_Win_EN_ISO-Version.zip` (MyAbandonware), SHA-256 `ba5af263d2bd7eafa7bd07685cd85fd0d2fa7397ebcf17f8227fb1498034875a`; the Spanish/English/Italian keeper is `Oni_Win_EN-ES-IT_ISO-Version.zip`, SHA-256 `5a9eb03c371f7c10ac80ee71efff6dbd91faa575d5066cc53c582b89d47ae0e0`.

## Mod note

The Anniversary Edition mod is community work from ModDB: it is linked upstream in the guide and never bundled in this repo.
