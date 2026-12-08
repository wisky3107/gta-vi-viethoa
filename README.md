# GTA VI Việt hoá (PS5)

🇻🇳 **Tiếng Việt** · [🇬🇧 English](README.en.md)

Bản Việt hoá **toàn bộ** Grand Theft Auto VI trên PS5: menu, HUD, nhiệm vụ, phụ đề, hội thoại cốt truyện,
điện thoại, cửa hàng, lời thoại người qua đường — **579.541 câu**. Font có đủ dấu tiếng Việt, chữ in hoa hiển thị
đúng ("BẢN ĐỒ", "TẠM DỪNG").

![Công cụ Việt hoá](docs/images/gui.png)

**Tải về:** [trang Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest) → tải
`GTA6_VIETHOA_01.025.000.exe`.

> ⚠️ **Chỉ dùng được cho GTA VI PS5 mã `PPSA38500`, bản EU (`EP1004`), version `01.002.001`.**
> Bản khác (version khác, bản US/Asia…) công cụ sẽ báo "không nhận ra" và dừng, không ghi gì.
>
> Bộ Việt hoá **không chứa file game**. Công cụ đọc game của chính bạn rồi tạo ra bản đã Việt hoá. Bạn phải tự
> sở hữu game.

Bản dịch làm bằng AI (có kiểm tra tự động thẻ game, xưng hô theo từng cặp nhân vật, văn phong), chưa được hiệu
đính hết từng câu. Gặp câu dịch sai/khó hiểu, hãy báo ở mục [Issues](https://github.com/wisky3107/gta-vi-viethoa/issues)
kèm ảnh chụp.

---

## ⚡ Cách nhanh — 5 bước

Dành cho người chỉ muốn chơi bản Việt. Cần: PS5 đã jailbreak cài được fPKG, game gốc **EP1004 01.002.001**
(file `.pkg` hoặc thư mục dump) trên máy tính Windows, và ổ cứng trống **~245 GB** (thêm ~540 GB nếu chỉ có file
`.pkg`, xem [mục 1](#1-bạn-cần-chuẩn-bị-gì)).

**Bước 1 — Cài công cụ đóng gói.** Tải `…-Windows-x64-Setup.exe` của
[PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder/releases/latest), cài vào thư mục
mặc định (bấm Next đến hết).

**Bước 2 — Tải công cụ Việt hoá.** Tải `GTA6_VIETHOA_01.025.000.exe` ở
[Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest) rồi mở lên. Windows hiện *"Windows
protected your PC"* thì bấm **More info → Run anyway** (xem [mục 6](#6-câu-hỏi-thường-gặp-và-lỗi) nếu bị chặn hẳn).

**Bước 3 — Tạo gói Việt hoá.** Làm theo số trên hình:

![Các bước trong công cụ](docs/images/gui_steps.png)

| Số | Làm gì |
| --- | --- |
| ① | **File .pkg…** → chọn file `.pkg` game gốc, *hoặc* **Thư mục dump…** → chọn thư mục game có `eboot.bin`. |
| ② | **Chọn…** thư mục xuất, đặt ở ổ còn trống ≥ 245 GB. Lần cập nhật sau chọn lại đúng thư mục này. |
| ③ | Chỉ khi chọn *thư mục dump* ở ①: chọn file `.pkg` game gốc. (Chọn file `.pkg` ở ① thì ô này bị mờ, bỏ qua; nếu ổ của thư mục xuất không còn thêm ~540 GB, chọn **Thư mục giải nén** ở ổ khác.) |
| ④ | Kiểm tra ô `fpkg-cli.exe` đã có đường dẫn (thường tự điền sau Bước 1). |
| ⑤ | **Kiểm tra game gốc** → đợi vài giây, cả 4 dòng phải ghi **bản gốc 01.002.001**. |
| ⑥ | **Xuất gói Update** → **OK**, chờ 15–40 phút cho tới khi thanh tiến độ chạy hết và công cụ báo hoàn tất. |

**Bước 4 — Cài lên PS5.** Trong `<thư mục xuất>\pkg_01.025.000\` lấy file
`UPDATE_EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.pkg` (~1 GB), chép sang PS5 và cài như mọi fPKG
(USB / PKG Manager…). Game gốc 01.002.001 phải đang có trên máy.

**Bước 5 — Khởi động lại PS5**, vào game → **Settings → Language → English**. Xong, chữ hiện tiếng Việt.

Giữ nguyên thư mục xuất (nhất là file `.remastered.pkg`) để lần có bản Việt hoá mới chỉ cần xuất gói cập nhật
nhỏ. Gặp lỗi? Xem [mục 6](#6-câu-hỏi-thường-gặp-và-lỗi). Các mục bên dưới giải thích chi tiết từng bước.

> **Vì sao không có sẵn file `.pkg` để tải?** Gói `.pkg` chứa file game của Rockstar (file chạy `eboot.bin` và dữ
> liệu game), không được phép phát tán. Bộ Việt hoá ở đây chỉ chứa *phần khác biệt*; công cụ ghép phần đó vào game
> gốc của chính bạn ngay trên máy bạn.

---

## Mục lục

1. [Bạn cần chuẩn bị gì](#1-bạn-cần-chuẩn-bị-gì)
2. [Tạo gói Việt hoá bằng công cụ](#2-tạo-gói-việt-hoá-bằng-công-cụ)
3. [Cài lên PS5](#3-cài-lên-ps5)
4. [Khi có bản Việt hoá mới](#4-khi-có-bản-việt-hoá-mới)
5. [Chạy game từ thư mục dump](#5-chạy-game-từ-thư-mục-dump-không-cài-pkg)
6. [Câu hỏi thường gặp và lỗi](#6-câu-hỏi-thường-gặp-và-lỗi)
7. [Gỡ Việt hoá](#7-gỡ-việt-hoá)
8. [Dùng bằng dòng lệnh](#8-dùng-bằng-dòng-lệnh)
9. [Ghi công, giấy phép](#9-ghi-công-giấy-phép)

---

## 1. Bạn cần chuẩn bị gì

| Cần | Giải thích |
| --- | --- |
| **PS5 đã jailbreak, cài được fPKG** | Máy đã chạy được payload cho phép cài gói `.pkg` tự build (fPKG), ví dụ kstuff + PKG Manager. Bản này được thử trên PS5 firmware 7.40. |
| **Game gốc GTA VI `PPSA38500` EP `01.002.001`** | Một trong hai dạng: **thư mục dump** (thư mục game đã giải mã, có `eboot.bin`, `data_concat.rpf`, thư mục `pack`…) **hoặc** file **`.pkg`** của game. Có thư mục dump thì nhanh và tốn ít ổ đĩa hơn nhiều. |
| **Game đã cài trên PS5** | Gói Việt hoá là bản *Update*, cài đè lên game gốc 01.002.001 đang có trên máy. |
| **Máy tính Windows 10/11 (64-bit)** | Không cần cài Python khi dùng file `.exe`. |
| **[PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder)** | Công cụ đóng gói `.pkg` cho PS5 của nhóm PSVIETHOA. Tải file `…-Windows-x64-Setup.exe` ở [trang Releases](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder/releases/latest) và cài ở thư mục mặc định, công cụ Việt hoá sẽ tự tìm thấy. Không đi kèm ở đây (có bộ công cụ SDK của Sony bên trong). |
| **Ổ cứng trống** | Thư mục xuất cần **~245 GB** (gói Update ~1 GB + gói đầy đủ đi kèm ~207 GB + file đã vá ~30 GB). Nếu nguồn là file `.pkg`: cần thêm **~540 GB** tạm để giải nén game (có thể chọn ổ khác, xong tự xoá). |

### Kiểm tra game của bạn có đúng bản không

Cách chắc chắn nhất: mở công cụ, chọn game, bấm **Kiểm tra game gốc** (bước 2 bên dưới). Mất vài giây, công cụ
đọc `param.json` và các file cần vá rồi báo:

```
data_concat.rpf                          bản gốc 01.002.001 (đúng kích thước)
pack/story000/story000_concat.rpf        bản gốc 01.002.001 (đúng kích thước)
pack/shared_minigame000/...concat.rpf    bản gốc 01.002.001 (đúng kích thước)
eboot.bin                                bản gốc 01.002.001
param.json: EP1004-PPSA38500_00-GRANDTHEFTAUTO00 version 01.002.001
```

Cả 4 dòng đều phải là **bản gốc 01.002.001**.

---

## 2. Tạo gói Việt hoá bằng công cụ

1. Tải `GTA6_VIETHOA_01.025.000.exe` ở [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest),
   để vào một thư mục bất kỳ.
2. Mở file `.exe`. Windows có thể hiện *"Windows protected your PC"* vì file chưa được ký số: bấm
   **More info** → **Run anyway**.
3. **Game gốc**:
   - có thư mục dump: bấm **Thư mục dump…** và chọn thư mục game (thư mục có `eboot.bin`);
   - chỉ có file `.pkg`: bấm **File .pkg…** và chọn file `.pkg` của game.
4. **Thư mục xuất**: nơi chứa kết quả. Công cụ tự đề xuất thư mục `GTA6_VIETHOA` cạnh game gốc, bấm
   **Chọn…** để đổi. ⚠️ Lần cập nhật Việt hoá sau hãy chọn lại **đúng thư mục này**.
5. Chỉ khi chọn **thư mục dump** và là **lần đầu**: ô **Gói gốc .pkg** → chọn file `.pkg` game gốc
   (dùng làm mốc cho gói Update).
6. Chỉ khi chọn **file .pkg**: ô **Thư mục giải nén** → chọn một ổ còn trống ~540 GB (để trống = giải nén vào
   thư mục xuất). Tick **Giữ lại** nếu muốn giữ bản giải nén làm thư mục dump cho lần sau.
7. **fpkg-cli.exe**: thường đã tự điền. Nếu trống, bấm **Chọn…** và tìm `fpkg-cli\fpkg-cli.exe` trong thư mục cài
   PSVIETHOA FPKG Builder.
8. Bấm **Kiểm tra game gốc** → phải báo đúng bản.
9. Bấm **Xuất gói Update** → **OK**. Chờ khoảng **15–40 phút** (nguồn `.pkg` lâu hơn vì phải giải nén). Thanh
   tiến độ và nhật ký hiện bên dưới; bấm **Huỷ** để dừng bất cứ lúc nào.

Xong, trong `<thư mục xuất>\pkg_01.025.000\` có:

| File | Dùng để |
| --- | --- |
| `UPDATE_EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.pkg` (~1 GB) | **Cài lên PS5** |
| `EP1004-PPSA38500_00-GRANDTHEFTAUTO00-A0125-V0125.remastered.pkg` (~207 GB) | **Mốc** cho lần cập nhật sau — **đừng xoá** nếu muốn cập nhật nối tiếp |
| `….gp5`, `….playgo-scenario.json` | file đi kèm mốc, giữ cùng chỗ |

---

## 3. Cài lên PS5

1. Chép file `UPDATE_…-A0125-V0125.pkg` sang PS5 theo cách bạn vẫn cài fPKG (USB, PKG Manager → Direct Install
   qua mạng…).
2. Cài gói. Game gốc 01.002.001 phải đang có trên máy.
3. **Khởi động lại PS5** (Restart) trước khi vào game. Không restart dễ bị văng do trạng thái cũ còn trong máy.
4. Vào game → **Settings → Language** → chọn **English**. Bản Việt thay vào chỗ tiếng Anh.

---

## 4. Khi có bản Việt hoá mới

1. Tải `.exe` mới ở [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases).
2. Chọn **game gốc** như lần đầu (bản dump/pkg 01.002.001, **không** chọn bản đã Việt hoá).
3. Chọn **cùng thư mục xuất** như lần trước. Công cụ sẽ ghi: *"Có bản đã xuất trước: Việt hoá 01.025.000 → gói mới
   sẽ cài NỐI TIẾP lên bản đó"*.
4. **Xuất gói Update**, cài gói mới lên PS5, restart, vào game.

Gói mới phải cài lên đúng bản đang có trên máy, nên đừng xoá `.remastered.pkg` của bản đang cài.

---

## 5. Chạy game từ thư mục dump (không cài pkg)

Nếu bạn chạy game trực tiếp từ thư mục dump: chọn **Thư mục dump…**, chọn thư mục xuất, bấm
**Chỉ vá file (không tạo pkg)**. Bốn file đã Việt hoá nằm ở `<thư mục xuất>\game\`:

```
eboot.bin
data_concat.rpf
pack\story000\story000_concat.rpf
pack\shared_minigame000\shared_minigame000_concat.rpf
```

Chép đè chúng vào thư mục game trên PS5 (giữ đúng đường dẫn), restart PS5, đặt ngôn ngữ English. Nhớ giữ bản gốc
của 4 file này nếu muốn gỡ.

---

## 6. Câu hỏi thường gặp và lỗi

**Công cụ báo "không nhận ra" / "không phải bản gốc 01.002.001".**
Game của bạn khác version hoặc khu vực, hoặc file đã bị sửa (ví dụ đã vá Việt hoá rồi). Bản vá này chỉ dành cho
EP1004 01.002.001.

**Làm sao biết mình có đúng bản game? / Chọn nhầm bản.**
Bấm **Kiểm tra game gốc**: dòng `param.json` cho biết bản bạn đang có. Phải là `EP1004-PPSA38500_00-…` (bản EU) và
`version 01.002.001`. Những trường hợp hay nhầm:
- bản US (`UP…`) hoặc Asia (`HP…`), hoặc version khác (ví dụ đã gộp bản cập nhật 01.003 vào dump) → bản vá này
  không dùng được, phải chờ bản vá cho đúng bản đó;
- chọn nhầm thư mục `game\` trong thư mục xuất, hoặc dump đã vá thẳng → các dòng báo **ĐÃ Việt hoá** thay vì
  bản gốc; hãy chọn game gốc;
- ô **Gói gốc .pkg** phải là gói **game** 01.002.001, không phải gói Update hay gói Việt hoá đã xuất.

**"Không đủ chỗ trống ở ổ …".**
Công cụ kiểm tra trước khi chạy nên chưa ghi gì. Cách xử lý:
- Chọn thư mục xuất ở ổ khác còn trống ≥ 245 GB.
- Chỉ có file `.pkg`: công cụ phải giải nén cả game (~540 GB) vì gói đi kèm `.remastered.pkg` là gói đầy đủ.
  Chọn **Thư mục giải nén** ở một ổ khác (thư mục xuất và thư mục giải nén có thể ở 2 ổ khác nhau). Bản giải nén
  tự xoá khi xong, trừ khi tick **Giữ lại**.
- Có thư mục dump thì dùng dump: không cần ~540 GB giải nén.
- Sau khi đã cài gói Update lên PS5, có thể xoá `<thư mục xuất>\game\` (~30 GB). Lần sau công cụ tự tạo lại.
- `….remastered.pkg` (~207 GB) chỉ dùng làm mốc cho lần cập nhật sau. Xoá nó thì lần sau phải xuất lại như lần đầu
  (chọn lại Gói gốc .pkg) và **gỡ bản Update Việt hoá cũ trên PS5** trước khi cài gói mới.

**Xuất bị dừng giữa chừng (bấm Huỷ, mất điện, đầy ổ).**
Mở lại công cụ, chọn đúng như cũ và bấm **Xuất gói Update** lần nữa. File làm dở bị xoá và làm lại.

**"Chưa có fpkg-cli.exe".**
Cài [PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder/releases/latest) (file `…-Windows-x64-Setup.exe`) rồi mở lại công cụ, hoặc bấm **Chọn…** ở dòng *fpkg-cli.exe*.

**Windows chặn hoặc xoá file `.exe`.**
File chưa được ký số và đóng gói bằng PyInstaller nên đôi khi bị nhận nhầm là virus.
1. *"Windows protected your PC"* (SmartScreen): bấm **More info → Run anyway**.
2. Defender xoá hoặc cách ly file: trước hết kiểm tra file đúng là bản trên trang này. Mở Command Prompt ở thư mục
   chứa file và chạy
   ```bat
   certutil -hashfile GTA6_VIETHOA_01.025.000.exe SHA256
   ```
   So kết quả với dòng tương ứng trong `SHA256SUMS.txt` ở [Releases](https://github.com/wisky3107/gta-vi-viethoa/releases/latest).
   Khớp thì vào **Windows Security → Virus & threat protection → Protection history**, chọn mục đã chặn →
   **Actions → Restore / Allow**. Không khớp thì **đừng chạy**, tải lại từ trang Releases.
3. Không muốn dùng `.exe`: dùng bản dòng lệnh (mục 8) với mã nguồn Python trong thư mục [`src/`](src).

**PS5 không cài được gói Update.**
Game gốc 01.002.001 phải đang được cài. Nếu máy đã có một bản Update khác của game (bản cập nhật chính thức, hoặc
gói Việt hoá tạo từ nơi khác), hãy xoá bản Update đó trước rồi cài lại.

**Vào game bị văng / "Something went wrong".**
Restart PS5 rồi thử lại. Kiểm tra đã cài đúng gói `UPDATE_…` lên game gốc 01.002.001. Vẫn lỗi thì mở Issue kèm
ảnh màn hình lỗi.

**Chữ vẫn tiếng Anh.**
Vào Settings → Language chọn **English** (không phải ngôn ngữ khác), restart game.

**Có dùng được cho game đã cài trên PS5 mà không có dump/pkg không?**
Không. Game đã cài nằm trong ảnh đĩa của PS5, công cụ cần file game trên máy tính để tạo bản vá.

---

## 7. Gỡ Việt hoá

- Cài bằng gói Update: xoá bản Update của game trên PS5, rồi cài lại game gốc / bản Update gốc của bạn.
- Chạy từ thư mục dump: chép lại 4 file gốc.

---

## 8. Dùng bằng dòng lệnh

Tải `GTA6_VIETHOA_01.025.000_CLI.zip` ở Releases (cần Python 3.8+), giải nén, rồi:

```bat
VIETHOA.bat status --patch GTA6_VIETHOA_01.025.000.vipatch --game "D:\PPSA38500"

VIETHOA.bat export --patch GTA6_VIETHOA_01.025.000.vipatch --game "D:\PPSA38500" --out "E:\GTA6_VIETHOA" ^
  --fpkg-cli "C:\Program Files\PSVIETHOA FPKG Builder\fpkg-cli\fpkg-cli.exe" ^
  --base-pkg "D:\GTA_VI_PPSA38500_01.002.001.pkg"
```

- Từ file `.pkg`: thay `--game … --base-pkg …` bằng `--pkg "D:\GTA_VI.pkg"`, thêm `--work "F:\"` để giải nén ở ổ
  khác, `--keep-src` để giữ bản giải nén.
- Vá thẳng vào thư mục dump: `VIETHOA.bat apply --patch … --game "D:\PPSA38500" --in-place --keep-backup`.
- `VIETHOA.bat --help` để xem đủ tham số.

Mã nguồn công cụ ở [`src/`](src). Tự build file `.exe`: `python build_exe.py --kit <thư mục có .vipatch>` (cần
PyInstaller).

---

## 9. Ghi công, giấy phép

- Muốn tự Việt hoá/dịch sang ngôn ngữ khác? Toàn bộ kỹ thuật và công cụ:
  [awesome-gta-vi-localize](https://github.com/wisky3107/awesome-gta-vi-localize).
- Font **Be Vietnam Pro** © 2021 The Be Vietnam Pro Project Authors, SIL Open Font License 1.1
  ([LICENSE_FONT_BeVietnamPro_OFL.txt](LICENSE_FONT_BeVietnamPro_OFL.txt)). Các font khác của game giữ nguyên nét
  gốc, chỉ ghép thêm dấu tiếng Việt.
- Đóng gói pkg: [PSVIETHOA FPKG Builder](https://github.com/thanhsondev/PSVIETHOA-FPKG-Builder) (nhóm PSVIETHOA, engine của Drakmor).
- Đọc/ghi RPF9: dựa trên [ViceViewerVI](https://github.com/rpfexplorer/ViceViewerVI) và
  [forge9](https://github.com/nineforge0/forge9) (MIT).
- Mã nguồn công cụ: [MIT](LICENSE).

Grand Theft Auto VI © Rockstar Games / Take-Two Interactive. Đây là bản Việt hoá không chính thức của người hâm
mộ, không liên quan tới Rockstar Games. Bộ Việt hoá không chứa file game; chỉ dùng với game bạn sở hữu.
