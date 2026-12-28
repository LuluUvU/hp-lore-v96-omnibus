---
shard_id: "sys_runes_arithmancy_dialects"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["Rune", "Elder Futhark", "Ehwaz", "Eihwaz", "Số học", "Arithmancy", "số 7", "Gobbledegook", "Bladvak", "Mermish", "Troll", "Giant", "ngôn ngữ"]
timeline_locks:
  - "1200s: Bridget Wenlock chứng minh tính chất ma thuật của số 7"
  - "1400s: Beedle viết bản gốc 5 truyện bằng Cổ ngữ Runes"
  - "1996-06-14: Kỳ thi O.W.L. Cổ ngữ Runes (Hermione nhầm Ehwaz <-> Eihwaz)"
---

# 24 CỔ NGỮ `ELDER FUTHARK`, 10 CHỮ SỐ RUNES (`0–9`) & NGÔN NGỮ CHỦNG TỘC

## I. BẢNG 24 CỔ NGỮ `ELDER FUTHARK` (3 `ÆTTIR` × 8)
| # | Ætt | Rune | Tên | Âm | Nghĩa gốc | Ứng dụng HP | # | Ætt | Rune | Tên | Âm | Nghĩa gốc | Ứng dụng HP |
| :-: | :-: | :-: | :--- | :-: | :--- | :--- | :-: | :-: | :-: | :--- | :-: | :--- | :--- |
| 1 | I | `ᚠ` | Fehu | `f` | Gia súc/Tài sản | Của cải, trao đổi | 13 | II | `ᛇ` | **Eihwaz** | `ï` | **Thủy tùng** | **⚠️ O.W.L. 96: `"defense"` (phòng vệ)** |
| 2 | I | `ᚢ` | Uruz | `u` | Bò rừng | Sức mạnh thô | 14 | II | `ᛈ` | Pertho | `p` | Ẩn định | Vận may, bí ẩn |
| 3 | I | `ᚦ` | Thurisaz | `th` | Khổng lồ/Gai | Hiểm họa, xung đột | 15 | II | `ᛉ` | Algiz | `z` | Nai/Che chở | Phòng hộ |
| 4 | I | `ᚨ` | Ansuz | `a` | Thần Æsir | Lời nói, tri thức | 16 | II | `ᛊ` | Sowilo | `s` | Mặt trời | Ánh sáng, thắng |
| 5 | I | `ᚱ` | Raido | `r` | Cưỡi/Hành trình | Chuyển động | 17 | III | `ᛏ` | Tiwaz | `t` | Thần Týr | Chính nghĩa, đấu |
| 6 | I | `ᚲ` | Kenaz | `k` | Ngọn đuốc | Ánh sáng, chế tác | 18 | III | `ᛒ` | Berkanan | `b` | Bạch dương | Tái sinh, mọc |
| 7 | I | `ᚷ` | Gebo | `g` | Món quà | Khế ước, trao đổi | 19 | III | `ᛖ` | **Ehwaz** | `e` | **Con ngựa** | **⚠️ O.W.L. 96: `"partnership"` (liên minh)** |
| 8 | I | `ᚹ` | Wunjo | `w` | Niềm vui | Hòa hợp | 20 | III | `ᛗ` | Mannaz | `m` | Con người | Nhân tính |
| 9 | II | `ᚺ` | Hagalaz | `h` | Mưa đá | Bão, phá vỡ | 21 | III | `ᛚ` | Laguz | `l` | Nước/Tỏi tây | Dòng chảy |
| 10 | II | `ᚾ` | Naudiz | `n` | Nhu cầu/Khổ | Ràng buộc | 22 | III | `ᛜ` | Ingwaz | `ng` | Hạt giống | Tiềm lực ẩn |
| 11 | II | `ᛁ` | Isaz | `i` | Băng giá | Đông cứng | 23 | III | `ᛞ` | Dagaz | `d` | Bình minh | Bước ngoặt |
| 12 | II | `ᛃ` | Jera | `j` | Năm/Mùa gặt | Chu kỳ, thành quả | 24 | III | `ᛟ` | Othala | `o` | Di sản | Huyết thống, đất |

* **Nhà Cổ ngữ học (`Runologists`):** *Bathsheda Babbling, Albus Dumbledore, Hermione Granger (dịch Beedle), Barty Crouch Jr., Bill & Percy Weasley, Xenophilius & Luna Lovegood, Eduaphora Mergus, Merlin.*

## II. 10 CHỮ SỐ CỔ NGỮ (`0–9`) & ĐỊNH LÝ SỐ `7` (`ARITHMANCY`)
```yaml
runic_numerals_0_to_9: # Ancient Runes Made Easy / Spellman's Syllabary
  0: "Demiguise (tàng hình = 0)"
  1: "Unicorn (1 sừng)"
  2: "Graphorn (2 sừng)"
  3: "Runespoor (3 đầu)"
  4: "Fwooper (4 màu lông)"
  5: "Quintaped (5 chân)"
  6: "Salamander (tối đa 6 giờ ngoài lửa)"
  7: "UNKNOWN (Ẩn số thiêng — Bridget Wenlock TK 13 chứng minh số 7 quyền năng nhất: 7 năm học, 7 cầu thủ Quidditch, 7 mảnh hồn, 7 con Weasley, 7 ổ khóa Moody)"
  8: "Acromantula (8 mắt)"
  9: "Hydra (9 đầu)"
```

## III. HỆ NGÔN NGỮ CHỦNG TỘC & PHÁP THUẬT (`Category:Languages`)
| Ngôn ngữ | Đặc tính & Từ vựng xác nhận | Phù thủy biết dùng / Ghi chú |
| :--- | :--- | :--- |
| **`Gobbledegook`** *(Yêu tinh)* | Thô ráp, khục khặc cuống họng; có bảng chữ riêng (ký hiệu tiền Gringotts). Từ xác nhận: **`Bladvak`** = *cái cuốc chim (pickaxe)*. | Dumbledore, Barty Crouch Sr., Dirk Cresswell. Có bản dịch *Book of Spells*. |
| **`Mermish`** *(Người cá)* | **Trên cạn:** tiếng rít chát chúa; **Dưới nước:** tiếng hát du dương. | Dumbledore (tin đồn: Crouch Sr.). |
| **`Parseltongue`** *(Xà ngữ)* | Tiếng rít lạnh; không tự học được (Ron chỉ nhại âm `"Open"`). | Xem giới hạn cứng tại `sys_powers_tech_admissions.md`. |
| **`Troll`** *(Quỷ khổng lồ)* | Chỉ gồm tiếng gầm gừ và chỉ tay. | Barty Crouch Sr. (nói được 200+ thứ tiếng). |
| **`Giant`** *(Khổng lồ)* | Ngôn ngữ bộ lạc riêng (chưa công bố từ vựng). | Hagrid & Olympe Maxime giao tiếp hạn chế. |
| **Ngôn ngữ Hoa** *(Victoria)* | *Asphodel* (tiếc thương tới mộ) + *Wormwood* (vắng bóng cay đắng); *Monkshood* (nghĩa hiệp) vs *Wolfsbane* (ghét người); *Petunia* (oán hận). | Lớp nghĩa văn học *(JKR chưa xác nhận Snape cố ý mã hóa câu hỏi 1991)*. |
| **Ngôn ngữ Cổ Hang động 1997** | Ngôn ngữ bí ẩn Dumbledore đọc mở cửa đá hang Horcrux (Harry không nhận ra). | Chưa xác định nguồn gốc. |
| **Khác** | `Fairy talk` (rít cao), `Phoenix song` (truyền dũng khí/giải sợ), `Pig Latin` (lỗi `Beautification Potion`), `Latin, Gaelic, Greek, Hebrew, Hieroglyphs, Braille, French, German, Bulgarian, Japanese, Chinese, Spanish, English`. | Tuân thủ `global_multilingual_speech` (`↳ [...]` cho ngoại ngữ thật). |
