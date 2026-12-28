---
shard_id: "fac_ministry_justice_trace"
scope: "ON_DEMAND"
era_lock: "1689-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Bộ Pháp thuật", "Ministry", "MACUSA", "ICW", "Wizengamot", "án oan", "The Trace", "Dấu Vết", "đạo luật", "Rappaport", "1875", "1692", "Dawdle Draught", "Educational Decrees"]
timeline_locks:
  - "1631: Code of Wand Use (cấm phi nhân dùng đũa) | 1689/1692: Đạo luật Bảo mật Quốc tế"
  - "1693: MACUSA (Mỹ) | 1707: Bộ Anh (Ulick Gamp) | 1717: 3 Lời nguyền Cấm | 1790: Bộ Pháp & Luật Rappaport (bỏ 1965)"
  - "1875: Đạo luật Vị thành niên Đoạn C (The Trace) | 1965: Lệnh cấm Phối giống Thực nghiệm (Newt)"
  - "1993: Đạo luật chống Người sói (Umbridge) | 1995-1996: Sắc lệnh Giáo dục #22-#29 | 1997-1998: Ủy ban Gốc Muggle"
cross_refs: ["02_zones/z05_ministry_stmungo_prisons.md", "05_cast/directories_db/db_ministers_and_officials.yaml"]
---

# CHÍNH PHỦ TOÀN CẦU, TƯ PHÁP `WIZENGAMOT`, LUẬT PHÁP & MẠNG LƯỚI `THE TRACE`

## I. THỂ CHẾ CHÍNH PHỦ PHÁP THUẬT TOÀN CẦU
```yaml
global_governments:
  ICW: # International Confederation of Wizards
    role:    "Tổ chức liên chính phủ giám sát Đạo luật Bảo mật 1692; cơ quan con: International Magical Office of Law, ICW Quidditch Committee, ICW Educational Office (11 trường lớn)."
    leader:  "Supreme Mugwump (Albus Dumbledore -> Babajide Akingbade; 1932: Anton Vogel [Đức], ứng viên Liu Tao [TQ] & Vicência Santos [Brazil] qua nghi lễ Walk of the Qilin)."
  UK_Ministry:
    founded: "1707 (thay Hội đồng Pháp sư cũ; Bộ trưởng đầu tiên Ulick Gamp). Quyền tài phán: Anh, Scotland, Wales & toàn đảo Ireland (riêng Quidditch tách 4 hiệp hội)."
    flaws:   "0 tam quyền phân lập (gộp Lập-Hành-Tư pháp); nhiệm kỳ không cố định (dài nhất: Faris Spavin 1865-1903 = 38 năm; ngắn nhất: Basil Flack 1752 = 2 tháng). Tuyển dụng lớn nhất nước dù không rõ hệ thuế. Không chịu quyền Chính phủ Muggle nhưng bắt buộc báo Thủ tướng Anh khi có hiểm họa lộ diện."
  Wizengamot_and_Justice:
    process: "Hội đồng ~50 thẩm phán (áo mận chín thêu 'W' bạc) + Council of Magical Law. Phiên xử ngắn, 0 luật sư, 0 hòa giải, 0 phúc thẩm; án nặng gửi thẳng Azkaban."
    miscarriages_of_justice:
      - "Phòng ngừa không bằng chứng: Rubeus Hagrid (1993)."
      - "Không xét xử + nhân chứng giả: Sirius Black (1981-1993)."
      - "Bị cấy ký ức giả (False Memory), không tự bào chữa: Morfin Gaunt (1943) & gia tinh Hokey."
      - "Hành động dưới Lời nguyền Độc đoán (Imperius): Sturgis Podmore (1995)."
      - "Thái độ Bộ: gần như không xin lỗi chính thức sau khi lộ án oan."
  MACUSA_USA:      "Lập 1693 sau vụ xử phù thủy Salem (sớm hơn Quốc hội No-Maj ~100 năm); đơn viện (unicameral); trụ sở Woolworth Building, NY; đứng đầu: President (1926: Seraphina Picquery). Tiền: Dragot (1, 1/2, 1/4) & Sprink."
  France_Ministry: "Ministère des Affaires Magiques de la France (lập 1790); cổng đài phun nước Wallace tại Place de Furstemberg (Q.6 Paris); có bùa chống Độn thổ thoát ra; các Cục: Justice Magique, Magicommunications, Aurors. Tiền: Bezant."
  Germany_China:   "Đức: trụ sở Berlin, ngục ngầm Erkstag (1932: Anton Vogel) | Trung Quốc: 1932 Liu Tao, theo dõi Walk of the Qilin từ xa qua hình chiếu ma thuật."
```

## II. CHUYÊN KHẢO MẠNG LƯỚI BÙA DẤU VẾT (`THE TRACE`)
```yaml
the_trace_system:
  legal_basis:   "Đạo luật Giới hạn Hợp lý cho Phù thủy Vị thành niên 1875 — Đoạn C (Decree for the Reasonable Restriction of Underage Wizardry). Vận hành bởi Văn phòng Dùng sai Pháp thuật (Tầng 2 DMLE; Mafalda Hopkirk). Lần 1: thư da tím cảnh cáo qua cú | Lần 2: nguy cơ đuổi học & bẻ đũa tại chỗ. Ngoại lệ miễn tội (Khoản 7): tự vệ khi đe dọa trực tiếp tính mạng hoặc được giáo sư/giám hộ ủy quyền tạm. [W.O.M.B.A.T.]: tuổi dùng phép hợp pháp có thể khác nhau tùy quốc gia."
  metaphysics:   "Gắn trực tiếp vào bản thể sinh học trẻ <17t (KHÔNG gắn vào đũa như Appare Vestigium). Tự tan biến đúng sinh nhật 17t, KHÔNG thể tái ếm lên người trưởng thành. Cơ chế thu phát: báo tức thì tọa độ, giờ chính xác & loại bùa (VD: 21:12 Hover Charm tại Số 4 Privet Drive 1992)."
  fatal_flaw_who_vs_where:
    mechanism:   "Chỉ dò ĐỊA ĐIỂM & LOẠI BÙA, KHÔNG phân biệt AI là người thi triển -> Bộ suy đoán hành chính."
    bias_muggle: "Trẻ gốc Muggle là nguồn phép duy nhất trong khu dân cư -> lãnh đủ tội dù sinh vật/người khác làm phép (Dobby làm đổ bánh 1992 -> Harry nhận thư cảnh cáo)."
    bias_pure:   "Nhà có phù thủy trưởng thành -> Bộ bất lực, 'dựa vào cha mẹ tự dạy con' (Dumbledore) -> trẻ thuần chủng lén dùng phép không bị phát hiện."
    morfin_1943: "Tom Riddle (16t) dùng đũa cậu Morfin Gaunt giết 3 người nhà Riddle rồi cấy ký ức giả -> The Trace nổ tại nhà phù thủy -> Bộ quy thẳng tội cho Morfin, đẩy ông chết oan trong Azkaban."
  political_weapon_1995: "02/08/1995 Harry niệm Patronus cứu mình & Dudley khỏi 2 Giám ngục (do Umbridge phái đi!) -> Fudge gửi thư đuổi học, 22 phút sau Dumbledore ép chuyển sang phiên xử Wizengamot toàn thể hòng bẻ đũa Harry, cố tình lờ Khoản 7 tự vệ -> trắng án nhờ Dumbledore & nhân chứng Squib Arabella Figg."
  3_countermeasures:
    1_NonMagical_Transit: "Chổi bay, Vong mã (Thestral), mô-tô bay (không ếm bùa dịch chuyển Độn thổ/Khóa cảng) — kế hoạch Chiến dịch Bảy Harry (27/07/1997) của Moody."
    2_Under_11_Immunity:  "Ma thuật tự phát không đũa của trẻ <11t luôn được tự động miễn phạt."
    3_Dawdle_Draught:     "Si-rô Chần Chừ màu vàng bơ sữa (kẹo bơ cứng + vỏ ốc mượn hồn) gây nhiễu & làm chậm tín hiệu Trace tạm thời."
```

## III. BỘ KHUNG LUẬT PHÁP CỐT LÕI (`WIZARDING LAWS`)
| Năm | Đạo luật / Quy chế | Nội dung, Chế tài & Kẽ hở |
| :---: | :--- | :--- |
| `1631` | **Code of Wand Use** | Cấm sinh vật phi nhân (Yêu tinh, Gia tinh...) sở hữu/dùng đũa phép; nguồn cơn hận thù *"wand bearers"*. |
| `1689/92` | **International Statute of Secrecy** | Cấm lộ phép trước Muggle; cấm ếm đồ Muggle hàng loạt; quy định ăn mặc chuẩn Muggle (mật mã ngầm không bắt buộc: tím + xanh lá). |
| `1717` | **Unforgivable Curses Ban** | `Avada Kedavra, Crucio, Imperio` dùng lên người = chung thân Azkaban không ân xá. |
| `1790–1965` | **Rappaport's Law (Mỹ)** | Do vụ lộ bí mật của *Dorcus Twelvetrees*: cấm kết bạn/kết hôn với No-Maj; cấm trẻ <11t có đũa & phải nộp đũa lại Ilvermorny mỗi hè tới 17t. |
| `1875` | **Underage Sorcery Decree (Sec. C)** | Nền tảng pháp lý của *The Trace* + Khoản 7 miễn trừ tự vệ sinh tử. |
| `1965` | **Ban on Experimental Breeding** | Do *Newt Scamander* soạn thảo: cấm lai tạo sinh vật huyền bí mới (Hagrid tạo *Skrewt* là vi phạm). |
| `1992–93` | **Muggle Protection Act & Luật Người sói** | *Arthur Weasley* soạn đạo luật chống đồ Hắc ám bẫy Muggle (bị Lucius chống phá); *Dolores Umbridge* (1993) soạn luật triệt đường việc làm của Người sói. |
| `1995–96` | **Educational Decrees `#22–#29` (Hogwarts)** | Bộ can thiệp trường: bổ nhiệm Umbridge (`#22`), Thanh tra Tối cao (`#23`), cấm hội nhóm học sinh >=3 người (`#24`), quyền sa thải/kiểm duyệt (`#25–#26`), cấm *The Quibbler* (`#27`), Umbridge làm Hiệu trưởng (`#28`), phạt roi/tịch thu (`#29`). |
| `1997–98` | **Muggle-Born Registration & Taboo** | Ép phù thủy gốc Muggle chứng minh thân nhân phép thuật (không có = vu tội "ăn cắp phép", tước đũa tống Azkaban); yểm *Taboo* lên tên *"Voldemort"*. |
| *Thường trực* | **Hàng Cấm Loại A / B / C & Đồ cấm yểm** | *Class A (Cấm tuyệt đối):* trứng Acromantula/Chimaera/Rồng, sừng Erumpent, Máu Kỳ lân · *Class B:* sừng Rồng Romania, vật phẩm kiểm soát · *Class C:* hạt *Venomous Tentacula* · *Registry of Proscribed Charmable Objects:* cấm phù phép đồ Muggle (thảm bay cấm nhập vào Anh!). |
