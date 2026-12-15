# configs/oni — Oni (PC/Windows, 2001) on the ROG Ally X

Per-file destinations for the Spanish keeper install at `C:\Games\Oni\` (GitHub accountid 183995317, Ally X user `steva`).

| File | Destination on the Ally X | Notes |
| --- | --- | --- |
| `key_config.txt` | `C:\Games\Oni\AE\key_config.txt` | Keyboard/mouse bindings used by the Anniversary Edition exe. Default ES bindings: WASD move, Space jump, F punch, C kick, Ctrl action, Shift crouch, Tab hypo, R reload, Q swap, E drop, V look mode. The Steam Input layout maps the gamepad onto these keys. |
| `daodan.ini` | `C:\Games\Oni\AE\daodan.ini` | FPS Daodan fork settings (the fork ships as `binkw32.dll` + libs in `AE\`). `[oni] switch = true` = fullscreen. The `[windows]`/`[graphics]` options fix widescreen sprites/portraits and other bugs; they do not change the render resolution (engine limitation, see the guide). |

Related artifacts:

- Steam Input layout master: `preservation-guides/steam-layouts/oni - xbox rog ally x_0.vdf` (active copy on the Ally: `steamapps\common\Steam Controller Configs\183995317\config\oni (2001)\b05-1b4c-af78bb5.vdf`).
- Steam grid art lives under `Steam\userdata\183995317\config\grid\` (`<appid>.png`, `<appid>p.png`, `<appid>_hero.png`; Oni appid `3576293411`).
- Practical play config: 640x480 in-game (the only 1:1 fullscreen mode); restore the panel with the `Restaurar resolucion.bat` desktop helper.
