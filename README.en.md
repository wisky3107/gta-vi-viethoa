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

- **"không nhận ra" / not recognised**: different version/region, or the files were already modified.
- **Not enough space**: pick folders on drives with enough space; nothing has been written yet.
- **Antivirus flags the `.exe`**: PyInstaller executables are sometimes misdetected; use the command-line version
  (section 7) with the Python source in [`src/`](src).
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
