# GTA VI Vietnamese translation (PS5)

[🇻🇳 Tiếng Việt](README.md) · 🇬🇧 **English**

A **complete** Vietnamese translation of Grand Theft Auto VI on PS5: menus, HUD, missions, subtitles, story
dialogue, phone, shops and ambient lines — **579,541 strings**. Fonts include every Vietnamese letter and
upper-case text renders correctly ("BẢN ĐỒ", "TẠM DỪNG").

![The patch tool](docs/images/gui.png)

**Download:** [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest) →
`GTA6_VIETHOA_01.025.000.exe`.

> ⚠️ **Only for GTA VI PS5 `PPSA38500`, EU (`EP1004`), version `01.002.001`.** For any other version or region the
> tool reports "not recognised" and stops without writing anything.
>
> The patch contains **no game files**. The tool reads your own copy of the game and writes the translated files.
> You must own the game.

The translation was made with AI models (with automatic checks for game tags, character-pair pronouns and style)
and has not been fully proofread. Please report wrong lines in [Issues](https://github.com/wisky3107/gta-vi-viethoa/issues)
with a screenshot.

## ⚡ Quick start — 5 steps

You need a jailbroken PS5 that installs fPKGs, the original game **EP1004 01.002.001** (`.pkg` or dump folder) on a
Windows PC, and **~245 GB** free (plus ~540 GB if you only have the `.pkg`, see [section 1](#1-what-you-need)).

1. **Install the packager**: `…-Windows-x64-Setup.exe` from
   [PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder/releases/latest), default folder.
2. **Get the tool**: download `GTA6_VIETHOA_01.025.000.exe` from
   [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest) and run it (*More info → Run anyway* if
   SmartScreen appears; see [section 6](#6-problems) if it is blocked).
3. **Build the package**, following the numbers:

   ![Steps in the tool](docs/images/gui_steps.png)

   | # | What to do |
   | --- | --- |
   | ① | **File .pkg…** → the original game `.pkg`, *or* **Thư mục dump…** → the game folder with `eboot.bin`. |
   | ② | **Chọn…** an output folder on a drive with ≥ 245 GB free. Reuse it for future versions. |
   | ③ | Dump folder in ① only: pick the original game `.pkg`. (With a `.pkg` in ① this is greyed out; if the output drive lacks another ~540 GB, set **Thư mục giải nén** to another drive.) |
   | ④ | Check that `fpkg-cli.exe` has a path (filled in automatically after step 1). |
   | ⑤ | **Kiểm tra game gốc** (check) → all 4 lines must say **bản gốc 01.002.001** (original). |
   | ⑥ | **Xuất gói Update** (export) → **OK**, wait 15–40 min until the progress bar finishes. |
4. **Install**: copy `<output>\pkg_01.025.000\UPDATE_EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.pkg` (~1 GB)
   to the PS5 and install it like any fPKG, on top of the original 01.002.001.
5. **Restart the PS5**, start the game, **Settings → Language → English**.

Keep the output folder (especially the `.remastered.pkg`) so future versions only need a small update.

> **Why is there no ready-made `.pkg` to download?** The package contains Rockstar's game files (the `eboot.bin`
> executable and game data), which may not be redistributed. This project ships only the *difference*; the tool
> applies it to your own copy on your own PC.

## 1. What you need

| Need | Notes |
| --- | --- |
| **Jailbroken PS5 that installs fPKGs** | e.g. kstuff + PKG Manager. Tested on firmware 7.40. |
| **Original GTA VI `PPSA38500` EP `01.002.001`** | either a **dump folder** (decrypted game folder with `eboot.bin`, `data_concat.rpf`, `pack/`…) **or** the game **`.pkg`**. A dump folder is much faster and needs far less disk. |
| **The game installed on the PS5** | The translation is an *update* package installed on top of 01.002.001. |
| **Windows 10/11 64-bit PC** | No Python needed for the `.exe`. |
| **[PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder)** | Builds PS5 packages. Get `…-Windows-x64-Setup.exe` from its [Releases](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder/releases/latest); found automatically when installed in its default folder. Not included here (it bundles Sony SDK tools). |
| **Free disk space** | ~**245 GB** in the output folder (update ~1 GB + companion full package ~207 GB + patched files ~30 GB). From a `.pkg`: another **~540 GB** temporarily to extract the game (can be another drive, deleted afterwards). |

## 2. Build the translation package

1. Download `GTA6_VIETHOA_01.025.000.exe` and put it in any folder.
2. Run it. If Windows shows *"Windows protected your PC"* (the file is not code-signed): **More info** → **Run anyway**.
3. **Game gốc** (original game): **Thư mục dump…** for a dump folder, or **File .pkg…** for the game `.pkg`.
4. **Thư mục xuất** (output folder): where results go (defaults to `GTA6_VIETHOA` next to the game). Use the
   **same folder** for future versions.
5. Dump folder, first time only: **Gói gốc .pkg** → the original game `.pkg` (reference for the update).
6. `.pkg` source only: **Thư mục giải nén** → a drive with ~540 GB free (empty = inside the output folder).
   Tick **Giữ lại** to keep the extracted game as a dump for next time.
7. **fpkg-cli.exe**: usually filled in; otherwise browse to `fpkg-cli\fpkg-cli.exe` in the PSVIETHOA FPKG Builder folder.
8. **Kiểm tra game gốc** (check): all 4 files must say *bản gốc 01.002.001* (original 01.002.001).
9. **Xuất gói Update** (export) → OK. Takes ~15–40 minutes (longer from a `.pkg`). **Huỷ** cancels.

Result in `<output>\pkg_01.025.000\`:

| File | Purpose |
| --- | --- |
| `UPDATE_EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.pkg` (~1 GB) | **install this on the PS5** |
| `EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.remastered.pkg` (~207 GB) | **reference** for the next update — keep it |
| `….gp5`, `….playgo-scenario.json` | belong with the reference, keep them together |

## 3. Install on the PS5

1. Copy `UPDATE_…-A0125-V0125.pkg` to the console the way you usually install fPKGs (USB, PKG Manager Direct Install…).
2. Install it on top of the original 01.002.001.
3. **Restart the PS5** before launching the game (otherwise stale state can crash it).
4. In the game: **Settings → Language → English**. Vietnamese replaces English.

## 4. New translation versions

Download the new `.exe`, select the **original** game again, the **same output folder**, export. The tool finds
the previous export and builds an update that installs **on top of** it. Keep the installed version's
`.remastered.pkg`.

## 5. Running from a dump folder

Select the dump folder and an output folder, press **Chỉ vá file (không tạo pkg)** (patch files only). Copy the 4
files from `<output>\game\` over the game folder (`eboot.bin`, `data_concat.rpf`,
`pack\story000\story000_concat.rpf`, `pack\shared_minigame000\shared_minigame000_concat.rpf`), restart, set English.

## 6. Problems

- **"không nhận ra" / not recognised, or wrong game version**: press **Kiểm tra game gốc**; the `param.json` line
  must read `EP1004-PPSA38500_00-…` and `version 01.002.001`. US (`UP…`), Asia (`HP…`) or other versions (e.g. a
  dump merged with update 01.003) are not supported. Lines saying **ĐÃ Việt hoá** mean you picked already-patched
  files (e.g. the `game\` folder inside the output folder) instead of the original. The **Gói gốc .pkg** box needs
  the 01.002.001 *game* package, not an update package.
- **Not enough space**: nothing has been written yet. Use an output folder on a bigger drive; with only a `.pkg`, put
  **Thư mục giải nén** (extraction folder, ~540 GB, deleted afterwards) on another drive, or use a dump folder
  instead. After installing you may delete `<output>\game\` (~30 GB). Deleting the `.remastered.pkg` (~207 GB)
  means the next version is built like the first one, and you must remove the old Vietnamese update on the PS5
  before installing the new one.
- **Export interrupted** (cancel, power cut, disk full): run it again with the same choices; partial files are
  removed and redone.
- **Windows blocks or deletes the `.exe`** (it is unsigned and built with PyInstaller, which antivirus tools
  sometimes misdetect):
  1. SmartScreen: **More info → Run anyway**.
  2. Defender quarantined it: first verify it with `certutil -hashfile GTA6_VIETHOA_01.025.000.exe SHA256` and
     compare with `SHA256SUMS.txt` on the [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest)
     page. If it matches: **Windows Security → Virus & threat protection → Protection history → Actions →
     Restore / Allow**. If not, do not run it; download it again.
  3. Or use the command-line version (section 7) with the Python source in [`src/`](src).
- **The PS5 refuses the update package**: the original 01.002.001 must be installed. Remove any other update of the
  game (official, or a translation package made elsewhere) first.
- **Crash on start**: restart the PS5, check that the update was installed on 01.002.001, then open an Issue with a
  screenshot.
- **Text still in English**: set the in-game language to English and restart the game.

To uninstall: delete the game's update on the PS5 and reinstall the original (or restore the 4 original files).

## 7. Command line

Download `GTA6_VIETHOA_01.025.000_CLI.zip` (Python 3.8+):

```bat
VIETHOA.bat status --patch GTA6_VIETHOA_01.025.000.vipatch --game "D:\PPSA38500"
VIETHOA.bat export --patch GTA6_VIETHOA_01.025.000.vipatch --game "D:\PPSA38500" --out "E:\GTA6_VIETHOA" ^
  --fpkg-cli "C:\Program Files\PSVIETHOA FPKG Builder\fpkg-cli\fpkg-cli.exe" --base-pkg "D:\GTA_VI_01.002.001.pkg"
```

From a `.pkg`: `--pkg "D:\GTA_VI.pkg"` instead of `--game`/`--base-pkg` (`--work`, `--keep-src` optional).
`VIETHOA.bat --help` lists everything.

## 8. Credits and licences

- How it was made, and tools to translate GTA VI into your own language:
  [awesome-gta-vi-localize](https://github.com/wisky3107/awesome-gta-vi-localize).
- **Be Vietnam Pro** font, SIL Open Font License 1.1 ([licence](LICENSE_FONT_BeVietnamPro_OFL.txt)). The game's other
  fonts keep their original outlines with Vietnamese marks added.
- Packages built with [PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder) (PSVIETHOA team, engine by Drakmor).
- RPF9 reading/writing based on [ViceViewerVI](https://github.com/rpfexplorer/ViceViewerVI) and
  [forge9](https://github.com/nineforge0/forge9) (MIT).
- Tool source code: [MIT](LICENSE).

Grand Theft Auto VI © Rockstar Games / Take-Two Interactive. Unofficial fan translation, not affiliated with
Rockstar Games. The patch contains no game files; use it only with a game you own.
