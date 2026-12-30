# BUNDLE: B08 (`b08_factions_laws_families.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B08-ACAF13
# BUNDLE_TRIGGERS: Bộ Pháp thuật, Wizengamot, ICW, The Trace, Dấu Vết, đạo luật, Sắc lệnh Umbridge, Hội Phượng hoàng, Tử thần Thực tử, Đoàn quân Dumbledore, gia tộc, Sacred Twenty-Eight, Potter, Black, Malfoy, Gaunt, Dumbledore, Lestrange, Greengrass
# INCLUDED_SHARDS: 4/4 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `04_factions/fac_ministry_justice_trace.md` | Bộ Pháp thuật, Ministry, MACUSA, ICW, Wizengamot, án oan, The Trace, Dấu Vết, đạo luật, Rappaport, 1875, 1692, Dawdle Draught, Educational Decrees | I. THỂ CHẾ CHÍNH PHỦ PHÁP THUẬT TOÀN CẦU \| II. CHUYÊN KHẢO MẠNG LƯỚI BÙA DẤU VẾT (THE TRACE) \| III. BỘ KHUNG LUẬT PHÁP CỐT LÕI (WIZARDING LAWS) | `~2,809` |
| [`02`](#s02) | `04_factions/fac_order_deatheaters_orgs.md` | Hội Phượng hoàng, Order of the Phoenix, Tử thần Thực tử, Death Eaters, Knights of Walpurgis, Đoàn quân Dumbledore, D.A., Inquisitorial Squad, Đội Thanh tra, Snatchers, Slug Club, S.P.E.W.… | I. PHE KHÁNG CHIẾN & HỌC ĐƯỜNG (1970s – 1998) \| II. PHE HẮC ÁM & CHỢ ĐEN (1600s – 1998) \| III. TỔ CHỨC MỞ RỘNG GAME ([T6]), XÃ HỘI & THỂ THAO | `~3,733` |
| [`03`](#s03) | `04_factions/fam_core_bloodlines.md` | Potter, Peverell, Gaunt, Black, Malfoy, Weasley, Longbottom, Crouch, Dumbledore, Lestrange, Greengrass, Riddle, Scamander, Fortescue, Sayre, Bones (+1) | PHẢ HỆ, TÀI SẢN, BÍ MẬT & LỜI NGUYỀN CÁC GIA TỘC CHỦ CHỐT (15+ DÒNG HỌ) \| YAML: core_bloodlines | `~2,844` |
| [`04`](#s04) | `04_factions/fam_sacred28_minor.md` | Sacred Twenty-Eight, Nhị Thập Bát Đại Gia Tộc, Pure-Blood Directory, Cantankerus Nott, Abbott, Avery, Bulstrode, Burke, Carrow, Fawley, Flint, Macmillan, Nott, Ollivander, Parkinson, Prewett (+8) | DANH BẠ SACRED TWENTY-EIGHT (28 GIA TỘC THUẦN CHỦNG & 21 DÒNG HỌ CÒN LẠI) \| YAML: propaganda_context | `~2,194` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 04_factions/fac_ministry_justice_trace.md ==================== -->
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

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 04_factions/fac_order_deatheaters_orgs.md ==================== -->
---
shard_id: "fac_order_deatheaters_orgs"
scope: "ON_DEMAND"
era_lock: "1600s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Hội Phượng hoàng", "Order of the Phoenix", "Tử thần Thực tử", "Death Eaters", "Knights of Walpurgis", "Đoàn quân Dumbledore", "D.A.", "Inquisitorial Squad", "Đội Thanh tra", "Snatchers", "Slug Club", "S.P.E.W.", "Grindelwald", "Second Salemers", "Scourers", "Ranrok", "Rookwood", "Tổ chức R", "STV"]
timeline_locks:
  - "1600s: Scourers Bắc Mỹ hoạt động -> MACUSA (1693) truy diệt đầu tiên"
  - "1890-1891 [T6:HL]: Khởi nghĩa Yêu tinh Ranrok & băng đảng phù thủy Hắc ám Victor Rookwood"
  - "1920s-1945: Liên minh Grindelwald ('For the Greater Good') & Hội Salem Đệ Nhị (1926)"
  - "1946-1965 -> 1998: Voldemort lập Knights of Walpurgis -> Tử thần Thực tử | 1970s: Hội Phượng hoàng Đời 1"
  - "1995-10-05 / 10-09: Lập D.A. (Đầu Heo -> Phòng Yêu Cầu) | 1996 đầu năm: Đội Thanh tra Umbridge"
  - "1997-1998: Nhóm Snatchers săn tiền thưởng & kháng chiến D.A. của Neville tại Hogwarts"
---

# HỒ SƠ `16` TỔ CHỨC & PHE PHÁI (`4L_COMPETENT_DEFENSE` · ĐỦ MỌI THỜI ĐẠI)

## I. PHE KHÁNG CHIẾN & HỌC ĐƯỜNG (`1970s – 1998`)
```yaml
F01_Order_of_the_Phoenix:
  founded:     "Đời 1: thập niên 1970 (Chiến tranh Pháp thuật 1) | Đời 2: đêm 24/06/1995 (tái lập ngay sau Voldemort hồi sinh)."
  leader_hq:   "Albus Dumbledore (1970-1997) -> Alastor Moody / Kingsley Shacklebolt. HQ: Số 12 Grimmauld Place (1995-97, Fidelius) -> Hang Sóc (1996-97) -> Shell Cottage (1998)."
  comms:       "Thần Hộ mệnh biết nói (Dumbledore sáng chế — không chặn/không giả giọng) + Mạng chân dung + Đài lậu Potterwatch (1997-98, Lee Jordan/Kingsley/Lupin/Fred)."
  roster_44:   # Danh sách đầy đủ HP Lexicon (gồm cả 2 đời + cộng tác sát)
    fallen_1st: "James & Lily Potter, Gideon & Fabian Prewett (5 Tử thần Thực tử mới hạ nổi!), Marlene McKinnon (cả gia đình), Benjy Fenwick, Caradoc Dearborn, Dorcas Meadowes, Edgar Bones (cả gia đình), Frank & Alice Longbottom (mất trí vĩnh viễn)."
    fallen_2nd: "Sirius Black (20/06/1996), Emmeline Vance (07/1996), Albus Dumbledore (30/06/1997), Alastor 'Mad-Eye' Moody (27/07/1997), Ted Tonks (chạy trốn 1998), Fred Weasley, Remus Lupin, Nymphadora Tonks (02/05/1998), Severus Snape (gián điệp 2 mang, 02/05/1998)."
    survivors:  "Aberforth Dumbledore, Andromeda Tonks, Arthur & Molly Weasley, Bill, Charlie, George, Ron, Ginny, Harry, Hermione, Fleur Delacour, Kingsley Shacklebolt, Minerva McGonagall, Rubeus Hagrid, Olympe Maxime, Elphias Doge, Dedalus Diggle, Hestia Jones, Sturgis Podmore (bị Imperius 1995), Mundungus Fletcher, Arabella Figg (Squib), Lee Jordan, dì Muriel (+ kẻ phản bội đời 1: Peter Pettigrew)."
  4L_defense_and_flaw:
    L1_Secrecy: "Fidelius Charm + Imperturbable Charm cửa bếp." | L2_Intel: "Nội gián Bộ (Kingsley, Tonks, Arthur) & Snape trong Tử thần." | L3_Comms: "Patronus bất khả giả mạo." | L4_Combat: "Hầu hết là Auror/Bậc thầy."
    Real_Flaw:  "Thiếu nhân lực & tài chính; cái chết của Dumbledore làm loãng Fidelius (~20 Secret-Keeper); lỗ hổng tình báo từ tính ích kỷ của Mundungus & sự khinh miệt Kreacher (Sirius)."

F02_Dumbledores_Army:
  aliases:    "The D.A. / Defence Association (tên do Ginny & Cho chốt)"
  timeline:   "Họp thành lập: 05/10/1995 (Quán Đầu Heo, Hogsmeade) -> buổi tập 1: 09/10/1995 (Phòng Yêu Cầu) -> tái lập kháng chiến 1997-98 (Neville, Ginny, Luna)."
  comms_sec:  "Đồng Galleon giả ếm Protean Charm (đổi số ngày giờ & nóng lên báo hiệu) + Tờ giấy ký tên ếm lời nguyền 'SNEAK' (Hermione)."
  members_28: "Harry, Hermione, Ron, Ginny, Fred, George, Neville, Luna, Cho Chang, Marietta Edgecombe (phản bội!), Lee Jordan, Katie Bell, Alicia Spinnet, Angelina Johnson, Lavender Brown, Parvati & Padma Patil, Dean Thomas, Seamus Finnigan, Colin & Dennis Creevey, Hannah Abbott, Susan Bones, Ernie Macmillan, Justin Finch-Fletchley, Zacharias Smith, Terry Boot, Michael Corner, Anthony Goldstein."
  4L_flaw:    "Phòng Yêu Cầu chống dò tìm & chặn Độn thổ; LỖ HỔNG THẬT: (1) Willy Widdershins nghe lén tại quán Đầu Heo đổi án bồn cầu nổ; (2) Marietta sợ ảnh hưởng công việc mẹ ở Bộ -> chỉ điểm phòng họp -> giải cứu bằng Dumbledore tự nhận tội & Kingsley sửa ký ức Marietta!"

F03_Inquisitorial_Squad:
  timeline:   "Đầu năm 1996 (OP28-29) — lập bởi Dolores Umbridge; giải tán khi Dumbledore phục chức 06/1996."
  powers:     "Đeo huy hiệu chữ 'I' bạc nhỏ; kiểm tra bưu kiện, theo dõi & QUYỀN TRỪ ĐIỂM CẢ HUYNH TRƯỞNG NHÀ KHÁC!"
  members_8:  "Draco Malfoy, Vincent Crabbe, Gregory Goyle, Pansy Parkinson, Millicent Bulstrode, Warrington, Montague & 1 nữ sinh Slytherin Năm 6."
  flaw:       "Bị HS cả trường thù ghét & đánh úp lén sau khi song sinh Weasley rời trường (Warrington nổi da cốm ngô; Pansy mọc gạc hươu!)."

F04_Slug_Club_and_SPEW:
  Slug_Club:  "Horace Slughorn (1930s-1981 & 1996-97+) — câu lạc bộ kết nối học sinh có tài năng hoặc gia thế khủng (Tom Riddle, Abraxas Malfoy, Lily Evans, Snape, Gwenog Jones, Barnabas Cuffe, Harry, Hermione, Ginny, Blaise, Cormac McLaggen, Marcus Belby). Lỗ hổng: hay thiên vị/bị thao túng bởi học sinh khéo nịnh (Riddle!)."
  SPEW:       "Society for the Promotion of Elfish Welfare (Hermione lập 1994, huy hiệu giá 2 Sickles, thủ quỹ Ron, thư ký Harry). Bị cả phù thủy lẫn đa số gia tinh bếp Hogwarts xa lánh (giận vì đan mũ giải phóng giấu dưới rác!) — nhưng khơi gợi ý thức đối đãi tử tế Kreacher/Dobby."
```

## II. PHE HẮC ÁM & CHỢ ĐEN (`1600s – 1998`)
```yaml
F05_Death_Eaters:
  origin:      "Lập khoảng 1946-1965 (tên sơ khai thời học sinh Slytherin thập niên 1940s: 'Knights of Walpurgis'). Phục tùng Lord Voldemort; xăm Dấu hiệu Hắc ám (Protean Charm) ở cẳng tay trái."
  inner_circle: "Bellatrix, Rodolphus & Rabastan Lestrange | Lucius & (liên đới) Narcissa Malfoy | Barty Crouch Jr. | Antonin Dolohov | Augustus Rookwood (nội gián Sở Bí Mật) | Severus Snape (điệp viên 2 mang!) | Yaxley | Thorfinn Rowle | Travers | Avery | Mulciber | Walden Macnair | Nott Sr. | Crabbe Sr. | Goyle Sr. | Jugson | Gibbon | Selwyn | Amycus & Alecto Carrow | Evan Rosier | Regulus Black (đào ngũ 1979) | Igor Karkaroff (phản bội khai tên 1981 -> bị giết 1996) | Peter Pettigrew | Fenrir Greyback (đồng minh không được xăm Dấu hiệu!)."
  4L_defense_and_flaw:
    L1_Fear:    "Khủng bố tâm lý, Imperius bộ máy (Thicknesse 1997), kiểm duyệt Daily Prophet, bùa Taboo toàn quốc (01/08/1997)."
    L2_Cells:   "Tách vòng trong/ngoài; ẩn tại Phủ Malfoy & Grimmauld bị bao vây."
    Real_Flaw:  "Phục tùng dựa trên SỢ HÃI chứ không trung thành -> phản bội/chạy trốn khi mất chỗ dựa (1981: Lucius khai gian Imperius; Karkaroff bán đồng bọn); khinh thường Gia tinh, trẻ con & tình mẫu tử (Regulus, Kreacher, Narcissa nói dối ở Rừng Cấm!)."

F06_Snatchers:
  timeline:   "1997-1998 (thời Voldemort chiếm Bộ Pháp thuật)."
  role:       "Đội săn tiền thưởng ô hợp (lùng bắt phù thủy gốc Muggle, HS bỏ trốn, Kẻ bị truy nã để nhận vàng Bộ). Nhóm nổi bật: Fenrir Greyback, Scabior (làm lộ mặt Harry do sẹo mờ 03/1998!). Điểm yếu: tham lam, thiếu kỷ luật, tranh công."

F07_Grindelwald_Alliance_1920s_1945:
  ideology:   "'For the Greater Good' (Vì lợi ích tối thượng) — lật đổ Đạo luật Bảo mật 1692 để phù thủy cai trị Muggle."
  hq_members: "Căn cứ/nhà ngục Nurmengard (Áo). Cốt cán: Vinda Rosier, Abernathy (lưỡi rắn), Krall (bị lửa xanh thiêu vì nghi ngờ 1927!), Carrow, Nagel, Krafft, Gunnar Grimmson (thợ săn đánh thuê), Queenie Goldstein (tạm thời 1927-32), Credence Barebone (1927-32)."
  4L_flaw:    "Thao túng diễn thuyết đại chúng bậc thầy & mạng lưới chính trị trong Bộ Đức (Anton Vogel); gãy đổ khi vỡ Khế ước Máu & thua trận tay đôi lịch sử năm 1945 trước Dumbledore."

F08_Second_Salemers_and_Scourers:
  Scourers_1600s:  "[T2:JKR/FB] Băng lính đánh thuê phù thủy vô luật pháp Bắc Mỹ TK 17: săn tiền thưởng, tra tấn, buôn phù thủy & giao nộp cả No-Maj vô tội cho kẻ săn phù thủy lấy vàng. Mục tiêu ĐẦU TIÊN bị MACUSA (1693) xét xử/tử hình -> tàn quân trốn vào xã hội No-Maj, diệt con có phép & truyền nỗi thù hận phép thuật đời sau."
  Second_Salemers: "[T3:FB1] New Salem Philanthropic Society (NY 1926) — tổ chức bài phù thủy của Mary Lou Barebone (cùng con nuôi Credence, Chastity, Modesty), biểu tình rải truyền đơn tại Steen National Bank & đòi Thượng nghị sĩ Shaw hỗ trợ."
```

## III. TỔ CHỨC MỞ RỘNG GAME (`[T6]`), XÃ HỘI & THỂ THAO
```yaml
extended_and_civic_orgs:
  F09_Ranrok_Loyalists_1890: "[T6:HL] Quân nổi dậy Yêu tinh cực đoan do Ranrok dẫn dắt (đào mỏ Goblin silver & giếng Ma thuật Cổ đại quanh Cao nguyên 1890-91). Liên minh tạm với băng Victor Rookwood."
  F10_Rookwood_Gang_1890:    "[T6:HL] Băng đảng phù thủy Hắc ám & kẻ săn trộm sinh vật (Ashwinders & Poachers) do Victor Rookwood + Theophilus Harlow chỉ huy; đóng tại Hogsmeade/Highlands."
  F11_Cabal_R_1980s:         "[T6:HM] Hội kín phù thủy Hắc ám săn tìm Ổ khóa Bị nguyền rủa (Cursed Vaults) tại Hogwarts thập niên 1980-90; thành viên: Peregrine, Patricia Rakepick (phản bội), Eustace Burke (nội gián St. Mungo), và các con cờ bị ép."
  F12_Statute_Task_Force:    "[T6:WU] Đội Đặc nhiệm Bảo mật Quốc tế thành lập thời khủng hoảng The Calamity (gồm Harry Potter, Hermione, Grim Fawley, Constance Pickering, Gethsemane Prickle)."
  F13_Dark_Force_Defence_League: "Tổ chức dân sự cổ vũ phòng chống Hắc thuật (từng trao giải cho Gilderoy Lockhart 5 lần liên tiếp 'Nụ cười quyến rũ nhất' của Witch Weekly? Không — đó là Witch Weekly; DFDL từng nhận Lockhart làm thành viên danh dự!)."
  F14_STV_and_Goblin_Groups: "Society for Tolerance of Vampires (STV — trụ sở Hẻm Xéo) | Brotherhood of Goblins (B.O.G.) | Society for Distressed Witches (Dorcas Wellbeloved) | Society for Reformation of Hags (Honoria Nutcombe)."
  F15_Headless_Hunt:         "Hội Kỵ sĩ Không đầu của ma (Sir Patrick Delaney-Podmore; từ chối Nick Suýt Mất Đầu vì còn dính nửa phân gân cổ!)."
  F16_Sports_and_Clubs:      "Q.U.A.B.B.L.E. (Dunbar Oglethorpe) | National Gobstone Association | International Symposium of Animagi | British Wizard Duelling Association | Frog Choir & CLB Cờ/Gobstones/Thẻ Phù thủy Hogwarts."
```

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 04_factions/fam_core_bloodlines.md ==================== -->
---
shard_id: "fam_core_bloodlines"
scope: "ON_DEMAND"
era_lock: "1100s-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Potter", "Peverell", "Gaunt", "Black", "Malfoy", "Weasley", "Longbottom", "Crouch", "Dumbledore", "Lestrange", "Greengrass", "Riddle", "Scamander", "Fortescue", "Sayre", "Bones", "Delphini"]
timeline_locks:
  - "1100s: Linfred of Stinchcombe (Potter) | Hardwin Potter cưới Iolanthe Peverell (nhận Áo Tàng hình)"
  - "1899: Bi kịch Ariana Dumbledore tại Godric's Hollow | 1926: Fleamont Potter chế Sleekeazy; Tom Riddle ra đời"
  - "1979-1981: Euphemia/Fleamont mất vì Đậu rồng; James/Lily mất 31/10/1981; vợ chồng Longbottom bị tra tấn"
  - "1996-1998: Tuyệt tự dòng nam Black (Sirius 1996) & Crouch (1995); Delphini chào đời tại Phủ Malfoy (~03/1998 [Q8])"
  - "2019-08 [T3:Q8]: Astoria Greengrass Malfoy qua đời vì Blood Malediction"
---

# PHẢ HỆ, TÀI SẢN, BÍ MẬT & LỜI NGUYỀN CÁC GIA TỘC CHỦ CHỐT (`15+ DÒNG HỌ`)

```yaml
core_bloodlines:
  1_Potter:
    status:   "Máu lai hiện đại (xưa Thuần chủng nhưng BỊ LOẠI khỏi Sacred 28 vì họ phổ biến kiểu Muggle & lập trường thân Muggle)."
    origin:   "TK 12: Linfred of Stinchcombe ('The Potterer') phát minh nền móng Skele-Gro & Pepperup -> giàu lớn chia 7 con. Con cả Hardwin Potter cưới Iolanthe Peverell (cháu nội Ignotus Peverell) tại Thung lũng Godric -> kế thừa bí mật Áo khoác Tàng hình gia truyền."
    lineage:  "Nhánh Mỹ (trước 1693): Abraham Potter (1/12 Thần Sáng đầu tiên MACUSA) | Henry Potter (Wizengamot 1913-1921, lên án Bộ trưởng Archer Evermonde cấm giúp Muggle trong Thế chiến I) | Fleamont Potter (1926 chế Sleekeazy's Hair Potion nhân 4 gia sản Hầm 687 Gringotts) & vợ Euphemia (mất vì Đậu rồng 1979) | James Potter x Lily Evans (mất 31/10/1981) | Harry Potter x Ginny Weasley -> James Sirius, Albus Severus, Lily Luna Potter."

  2_Peverell:
    status:   "Cổ tộc gốc của 3 Bảo bối Tử thần (huyết mạch nam đã tuyệt tự, truyền qua nhánh nữ sang Potter & Gaunt)."
    brothers: "Antioch (Đũa Cơm nguội) | Cadmus (Đá Phục sinh -> truyền xuống nhà Gaunt qua chiếc Nhẫn) | Ignotus (Áo Tàng hình -> mộ tại Thung lũng Godric -> truyền qua Iolanthe sang nhà Potter)."

  3_Gaunt:
    status:   "Thuần chủng Sacred 28 — Hậu duệ trực hệ cuối cùng của Salazar Slytherin & Cadmus Peverell."
    decline:  "Cận huyết nhiều đời để giữ Xà ngữ -> bất ổn thần kinh & bạo lực; phung phí sạch gia sản trước đời Marvolo. TK 17: Gormlaith Gaunt (dì cuồng tín của Isolt Sayre) | TK 18: Corvinus Gaunt giấu lối vào Phòng chứa khi lắp ống nước | TK 19 [HL]: Ominis Gaunt (mù bẩm sinh) & dì Noctua Gaunt (mất tích khi tìm Phòng chứa)."
    end:      "TK 20 tại chòi mục nát Little Hangleton: Marvolo, Morfin (chết oan tại Azkaban sau vụ 1943 -> tuyệt dòng nam), Merope (dùng Tình dược lấy Tom Riddle Sr., chết sau khi sinh Tom Marvolo Riddle ngày 31/12/1926). Voldemort chết 02/05/1998; con gái ngoài giá thú với Bellatrix là Delphini Riddle (~03/1998 [T3:Q8]) bị giam chung thân Azkaban sau 2021."

  4_Black:
    status:   "Thuần chủng Sacred 28 ('Toujours Pur' — Tuyệt đối thuần chủng); sở hữu Số 12 Grimmauld Place & Hầm 711."
    blood:    "Đốt lỗ đen trên thảm gia phả kẻ 'phản bội': Sirius Black (bỏ nhà năm 16t sang nhà Potter; chết 20/06/1996 -> tuyệt tự dòng nam, truyền nhà & Kreacher cho Harry), Andromeda Black (cưới gốc Muggle Ted Tonks -> sinh Nymphadora Tonks -> Teddy Lupin). Nhánh ngoan đạo: Regulus Arcturus Black (Tử thần Thực tử quay đầu đánh tráo Mề đay 1979), Bellatrix (cưới Rodolphus Lestrange), Narcissa (cưới Lucius Malfoy). Cụ tổ: Hiệu trưởng Phineas Nigellus Black (1847-1925)."

  5_Malfoy:
    status:   "Thuần chủng Sacred 28 — Thực dụng chính trị & siêu giàu (Thái ấp Malfoy ở Wiltshire, gốc quý tộc Norman Pháp 1066)."
    traits:   "KHÔNG cận huyết cực đoan (chấp nhận cưới máu lai để giữ gen khỏe, miễn không có Muggle/Muggle-born trực hệ). Trước 1692 thân cận địa chủ Muggle; sau 1692 quay xe cắt sạch quan hệ để giữ đất & ảnh hưởng (Brutus Malfoy TK 17 viết báo bài Muggle 'Warlock at War'). Hiện đại: Abraxas (mất vì Đậu rồng) -> Lucius x Narcissa -> Draco x Astoria Greengrass -> Scorpius Hyperion Malfoy (Draco & Astoria từ chối dạy con kỳ thị Muggle)."

  6_Weasley:
    status:   "Thuần chủng Sacred 28 nhưng bị khinh miệt là 'Kẻ phản bội dòng máu' (tự công khai có tổ tiên Muggle), nghèo nhất trong 28 họ."
    members:  "Arthur Weasley x Molly Prewett (em gái cặp anh hùng Gideon & Fabian Prewett) -> 7 con: Bill (Gringotts x Fleur Delacour), Charlie (rồng Romania, độc thân), Percy (Cục trưởng Giao thông hậu chiến), Fred (hy sinh 02/05/1998), George (WWW x Angelina Johnson), Ron (WWW x Hermione Granger -> Rose & Hugo), Ginny (Holyhead Harpies/nhà báo x Harry Potter). Họ hàng: Bà dì Muriel."

  7_Longbottom:
    status:   "Thuần chủng Sacred 28 — Gia tộc Thần Sáng kiên cường, còn rất ít thành viên năm 1991."
    lineage:  "Bà Augusta Longbottom, chú Algie -> Frank & Alice Longbottom (bị nhóm Bellatrix/Lestrange/Crouch Jr. tra tấn Cruciatus mất trí vĩnh viễn tại St. Mungo) -> Neville Longbottom (cựu Thần Sáng -> GS Thảo dược & Chủ nhiệm Gryffindor, cưới Hannah Abbott chủ quán Cái Vạc Lủng)."

  8_Crouch:
    status:   "Thuần chủng Sacred 28 — Tuyệt diệt hoàn toàn năm 1995 do sự cứng nhắc."
    collapse: "Barty Crouch Sr. (cựu Trưởng DMLE -> Hợp tác Quốc tế) giấu con trai Barty Crouch Jr. thoát Azkaban bằng Đa Quả Dịch tráo vợ (bà Crouch chết tại Azkaban ~1982) -> bị con trai khống chế Imperius & sát hại 1995 -> Crouch Jr. chịu Nụ hôn Giám ngục 24/06/1995."

  9_Dumbledore: # Bổ sung từ nền lore
    status:   "Máu lai (mẹ Kendra gốc Muggle!). Quê cũ Mould-on-the-Wold -> dời sang Godric's Hollow."
    tragedy:  "Ariana (6t) bị 3 đứa trẻ Muggle tấn công làm mất kiểm soát phép (kiểu Obscurial) -> cha Percival trả thù vào Azkaban chết -> Kendra bị phép Ariana nổ chết hè 1899 -> Albus & Grindelwald cãi nhau với Aberforth -> Ariana trúng bùa lạc tử vong (cô dì Honoria từng hủy hôn với nhân viên Bộ có 'trái tim lông xù'). [T3:FB3] Credence Barebone (Aurelius) được xác nhận là con trai Aberforth."

  10_Lestrange: # Bổ sung 2 nhánh Pháp-Anh
    status:   "Thuần chủng Sacred 28, gốc Pháp cực cổ (có Hầm mộ tại Père-Lachaise, Paris & Hầm sâu rồng canh tại Gringotts London)."
    branches: "Nhánh Pháp [T3:FB2]: Corvus Lestrange IV (ép mẹ Yusuf Kama -> sinh Leta Lestrange; Corvus V chết đuối trên tàu sang Mỹ). Nhánh Anh: Bộ trưởng phản động Rodolphus Lestrange (1835-1841); thế hệ 1990s: Rodolphus (cưới Bellatrix Black) & Rabastan Lestrange (cả hai vào Azkaban -> vượt ngục 1996; Rodolphus hậu chiến tiết lộ thân thế & lời tiên tri cho Delphini [Q8])."

  11_Greengrass:
    status:   "Thuần chủng Sacred 28 — Mang lời nguyền huyết thống di truyền Blood Malediction [T3:Q8]."
    members:  "Daphne Greengrass (Slytherin cùng khóa Harry; tên nháp Original Forty: 'Queenie') & em gái Astoria Greengrass (cưới Draco Malfoy; suy kiệt sau sinh Scorpius, mất 08/2019)."

  12_Other_Major_Lines:
    Riddle:    "Muggle giàu có Little Hangleton (Thomas, Mary & Tom Riddle Sr. bị Tom Riddle Jr. sát hại 08/1943)."
    Scamander: "Newton Artemis Fido 'Newt' Scamander (x Porpentina Goldstein -> cháu nội Rolf Scamander cưới Luna Lovegood!) & anh trai Thần Sáng Theseus Scamander."
    Sayre_Boot: "Isolt Sayre (gốc Ireland/Gaunt) x No-Maj James Steward -> lập Ilvermorny (1627); con nuôi Chadwick & Webster Boot; con ruột Martha (Squib) & Rionach Steward (nói được Xà ngữ)."
    Bones_Fortescue: "Nhà Bones: Edgar (bị giết cùng gia đình), Amelia (Trưởng DMLE bị Voldemort giết hè 1996), Susan (Hufflepuff) | Nhà Fortescue: Cựu HT Dexter Fortescue -> Florean Fortescue (bị giết hè 1996)."
```

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 04_factions/fam_sacred28_minor.md ==================== -->
---
shard_id: "fam_sacred28_minor"
scope: "ON_DEMAND"
era_lock: "1930s-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["Sacred Twenty-Eight", "Nhị Thập Bát Đại Gia Tộc", "Pure-Blood Directory", "Cantankerus Nott", "Abbott", "Avery", "Bulstrode", "Burke", "Carrow", "Fawley", "Flint", "Macmillan", "Nott", "Ollivander", "Parkinson", "Prewett", "Rosier", "Rowle", "Selwyn", "Shacklebolt", "Shafiq", "Slughorn", "Travers", "Yaxley"]
timeline_locks:
  - "1930s: Xuất bản ẩn danh 'Pure-Blood Directory' (nghi do Cantankerus Nott viết) giữa làn sóng Grindelwald"
---

# DANH BẠ `SACRED TWENTY-EIGHT` (28 GIA TỘC THUẦN CHỦNG & 21 DÒNG HỌ CÒN LẠI)

```yaml
propaganda_context:
  origin:       "Tài liệu tuyên truyền ẩn danh thập niên 1930 ('Pure-Blood Directory', nghi do pháp sư cuồng tín Cantankerus Nott viết) nhằm bịa huyền thoại thuần khiết tuyệt đối."
  hidden_roots: "Tác giả cố tình lờ gốc gác ngoại bang: Malfoy, Lestrange, Rosier gốc Pháp Norman; Shafiq gốc Trung Đông; Shacklebolt gốc Châu Phi. Hậu quả cận huyết cưỡng ép: suy tàn sinh học, điên loạn & tuyệt tự."
  excluded_notables: "Potter (họ kiểu Muggle & thân Muggle), Prince, Moody, Bones, Dumbledore (có máu Muggle), Lovegood, Diggory."
```

| # | Gia tộc | Tình trạng / Phe chính | Thành viên tiêu biểu & Chi tiết chính sử |
| :-: | :--- | :--- | :--- |
| 1 | **Abbott** | Trung lập / Hội & D.A. | **Hannah Abbott** (Hufflepuff, D.A., cưới Neville Longbottom, làm chủ quán *Cái Vạc Lủng*); mẹ bị Tử thần Thực tử giết (1996). |
| 2 | **Avery** | Tử thần Thực tử | Nhiều thế hệ theo Voldemort; *Avery* là 1 trong những Tử thần Thực tử đầu tiên quỳ xin tha năm 1995 (từng khai bị Imperius 1981). |
| 3 | **Black** | *(Xem `fam_core_bloodlines.md`)* | Sirius, Regulus, Bellatrix, Narcissa, Andromeda, Phineas Nigellus. |
| 4 | **Bulstrode** | Thuần chủng / Slytherin | **Millicent Bulstrode** (Slytherin, Đội Thanh tra Umbridge; lông mèo của cô làm hỏng Đa Quả Dịch của Hermione 1992). |
| 5 | **Burke** | Chợ đen Hắc ám | **Caractacus Burke** (đồng sáng lập tiệm *Borgin & Burkes* Hẻm Xoay; mua rẻ Mề đay Slytherin từ Merope Gaunt chỉ 10 Galleon!); cựu Hiệu trưởng *Elizabeth Burke*. |
| 6 | **Carrow** | Tử thần Thực tử | Cặp anh em **Amycus & Alecto Carrow** (Phó HT & Giáo sư *Dark Arts / Muggle Studies* Hogwarts 1997–1998; vào Azkaban hậu chiến). |
| 7 | **Crouch** | *(Xem `fam_core_bloodlines.md`)* | Barty Crouch Sr. & Jr. (tuyệt tự 1995). |
| 8 | **Fawley** | Bộ Pháp thuật / Cổ tộc | Ít xuất hiện; Bộ trưởng **Hector Fawley** (1925–1939 — bị ép từ chức vì không cứng rắn với Grindelwald; tệp gốc ghi nhầm là Thần Sáng). |
| 9 | **Flint** | Thuần chủng / Quidditch | **Marcus Flint** (Thủ quân Slytherin 1991–1994); Nữ Bộ trưởng bảo thủ **Josephina Flint** (1819–1827, bài công nghệ Muggle). |
| 10 | **Gaunt** | *(Xem `fam_core_bloodlines.md`)* | Marvolo, Morfin, Merope, Voldemort, Delphini `[Q8]`. |
| 11 | **Greengrass** | *(Xem `fam_core_bloodlines.md`)* | Daphne & Astoria (*Blood Malediction*). |
| 12 | **Lestrange** | *(Xem `fam_core_bloodlines.md`)* | Nhánh Pháp (Corvus, Leta) & Nhánh Anh (Rodolphus, Rabastan, Bellatrix). |
| 13 | **Longbottom** | *(Xem `fam_core_bloodlines.md`)* | Augusta, Frank, Alice, Neville. |
| 14 | **Macmillan** | Chính nghĩa / D.A. | **Ernest "Ernie" Macmillan** (Huynh trưởng Hufflepuff, thành viên D.A., kiên cường chiến đấu tại Hogwarts 1998). |
| 15 | **Malfoy** | *(Xem `fam_core_bloodlines.md`)* | Brutus, Abraxas, Lucius, Narcissa, Draco, Scorpius. |
| 16 | **Nott** | Tử thần Thực tử / Thời gian | **Cantankerus Nott** (tác giả *Pure-Blood Directory* 1930s) · *Nott Sr.* (Tử thần Thực tử đời đầu) · **Theodore Nott** (Slytherin trầm lặng; `[T3:Q8]` chế tạo 2 *True Time-Turners* cho Lucius Malfoy). |
| 17 | **Ollivander** | Nghệ nhân Đũa phép | Nghề làm đũa từ **382 TCN** (*Gerbold → Garrick Ollivander*; dù có tên trong Sacred 28, mẹ Garrick thực tế là gốc Muggle nên ông là máu lai!). |
| 18 | **Parkinson** | Thuần chủng / Slytherin | Bộ trưởng bảo thủ **Perseus Parkinson** (1726–1733, cố cấm cưới Muggle) · **Pansy Parkinson** (Huynh trưởng Slytherin, đòi giao nộp Harry đêm 02/05/1998). |
| 19 | **Prewett** | Hội Phượng hoàng | **Molly Prewett (Weasley)**; 2 anh trai anh hùng **Gideon & Fabian Prewett** (đấu 5 Tử thần Thực tử, bị Antonin Dolohov sát hại); *Leander Prewett* (1890s `[HL]`). |
| 20 | **Rosier** | Tử thần Thực tử / Grindelwald | Gốc Pháp Norman; **Vinda Rosier** (cánh tay phải Grindelwald 1927 `[FB2]`); **Evan Rosier** (bị Moody giết khi chống bắt, chém mất mũi Moody); **Druella Rosier** (mẹ Bellatrix/Andromeda/Narcissa!). |
| 21 | **Rowle** | Tử thần Thực tử / Cực đoan | Bộ trưởng **Damocles Rowle** (1718–1726, mở ngục Azkaban); **Thorfinn Rowle** (Tử thần Thực tử tóc vàng cao lớn đốt chòi Hagrid 1997); **Euphemia Rowle** (nuôi Delphini `[Q8]`); *Concordia Rowle* (`[MA]`). |
| 22 | **Selwyn** | Tử thần Thực tử | *Selwyn* (Tử thần Thực tử truy sát *Bảy Harry* & nhà Lovegood); Umbridge từng mạo nhận họ hàng nhà Selwyn vì chiếc Mề đay chữ `S`. |
| 23 | **Shacklebolt** | Hội Phượng hoàng / Bộ | Gốc Châu Phi; **Kingsley Shacklebolt** (Thần Sáng xuất sắc -> Bộ trưởng cải cách hậu chiến 1998–2019). |
| 24 | **Shafiq** | Thuần chủng gốc Trung Đông | Định cư tại Anh, ít xuất hiện chính sử (bằng chứng gốc đa văn hóa trong Sacred 28). |
| 25 | **Slughorn** | Học thuật / Thực dụng | **Horace Slughorn** (Bậc thầy Độc dược, Chủ nhiệm Slytherin, lập *Slug Club*). |
| 26 | **Travers** | Tử thần Thực tử | Tham gia thảm sát nhà McKinnon (Chiến tranh 1); vượt ngục 1996; dùng `Homenum Revelio` ở nhà Lovegood (12/1997); bị Harry *Imperio* tại Gringotts (01/05/1998). |
| 27 | **Weasley** | *(Xem `fam_core_bloodlines.md`)* | Arthur, Molly & 7 con. |
| 28 | **Yaxley** | Tử thần Thực tử / Bộ | **Corban Yaxley** (ếm *Imperius* lên Pius Thicknesse 1997 -> nắm Trưởng DMLE thời Voldemort; bám áo Hermione làm lộ Grimmauld Place 02/09/1997). |
