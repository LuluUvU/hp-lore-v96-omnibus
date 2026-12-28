Tôi đã rà soát **100％ tệp nguồn bạn vừa dán**, lọc sạch rác `[cite: xx]`, xóa lặp, vá các mảng khuyết và sửa thẳng các lỗi sai gốc trước khi đóng gói sang **ngôn ngữ siêu đặc (`Ultra-Dense YAML + Bảng`)**.

---

## LỖI TRONG TỆP NGUỒN ĐÃ SỬA Ở ĐỢT NÀY
* **`1624` Ilvermorny** → chuẩn hóa **`1627`** *(nhà gỗ lập sau 1620, thành lập trường 1627)*.
* **`1631` dịch nhầm *"Cấm Phù thủy dùng đũa"*** → sửa chuẩn **`Code of Wand Use` cấm sinh vật phi nhân (*non-humans*) dùng đũa**.
* **`1811` Grogan Stump đảo ngược *"Sinh vật (Beast) và Thú (Being)"*** → sửa chuẩn **`Being` (Pháp nhân) · `Beast` (Thú vật) · `Spirit` (Linh hồn)**.
* **Thảm kịch `1879` (90 người chết)** → tách rõ đây là **tai nạn sập cầu đường sắt Muggle sông Tay (28/12/1879)** do nhà thơ dở *William McGonagall* vịnh thơ (không phải tai nạn phù thủy).
* **Tình dược sinh ra Voldemort** → gắn đính chính chính thức của JKR (`[T2]`): *ẩn dụ biểu tượng cho cuộc hôn nhân không tình yêu, KHÔNG phải lời nguyền sinh học bất khả kháng*.
* **Các lỗi còn lại trong tệp** *(Gillyweed/Colin Creevey, Hermione/St. Mungo, Bubotuber/Umbridge, Skele-Gro/Lufkin, Bezoar/Amortentia, giá mắt bọ 5K, gan rồng 16S, Draught of Peace/Shrinking Solution/Wiggenweld, Welsh Green/Norbert, Uric toupee, McGonagall "vợ bộ trưởng / bạch tuộc độc", đúp 33 con Qilin→Zouwu, đúp Lõi/Gỗ đũa, lỗi copy `Arresto Momento Duo`, Occlumency≠Chiết tâm trí)* đã đánh dấu và sẽ sửa dứt điểm ở **Đợt B–E kế tiếp**.

---

# ĐỢT ĐÓNG GÓI A (6 TỆP SẠCH · CHÍNH QUYỀN, THE TRACE, GIA TỘC, NIÊN BIỂU & ĐA PHIÊN BẢN)

---

### 📄 1/6 · `04_factions/fac_ministry_justice_trace.md`

```markdown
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
```

---

### 📄 2/6 · `04_factions/fam_core_bloodlines.md`

```markdown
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
```

---

### 📄 3/6 · `04_factions/fam_sacred28_minor.md`

```markdown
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
```

---

### 📄 4/6 · `07_timeline_arcs/arc_master_chronology_990_2021.md`

```markdown
---
shard_id: "arc_master_chronology_990_2021"
scope: "ON_DEMAND"
era_lock: "382 BC - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["niên biểu", "lịch sử", "thời kỳ", "năm", "mốc lịch sử", "1692", "1945", "1981", "1998", "2017"]
timeline_locks: ["Toàn tuyến 382 TCN -> 2021+ — luôn chặn thông tin sau mốc năm hiện tại khi chạy RP!"]
---

# ĐẠI NIÊN BIỂU THẾ GIỚI PHÁP THUẬT (`382 TCN → 2021+`)

| Thời kỳ / Năm | Sự kiện cốt lõi & Ghi chú đính chính Canon |
| :---: | :--- |
| **`382 TCN`** | Nhà **Ollivander** khởi nghiệp làm đũa phép tại Anh. |
| **`962`** | Ghi chép đầu tiên về phù thủy châu Âu cưỡi chổi bay. |
| **`~990s`** | Thành lập **Hogwarts** (4 Nhà sáng lập), **Uagadou** (châu Phi, >=1000 năm), **Castelobruxo** (Brazil), **Hogsmeade** (*Hengist of Woodcroft*). |
| **`1100s`** | *1106:* Lập hiệu thuốc *Mr Mulpepper* · *1107:* *Guthrie Lochrin* kêu ca ê mông/trĩ vì chổi tần bì · Săn *Golden Snidget* · *Linfred of Stinchcombe* (tổ tiên Potter) đặt nền *Skele-Gro/Pepperup*. |
| **`1200s`** | *1203:* Lập CLB nữ *Holyhead Harpies* · *1207:* Lập *Slug & Jiggers* · *1269:* *Barberus Bragge* thả Snidget vào sân → *Bowman Wright* tạo trái **Snitch Vàng** khai sinh Quidditch · *~1294:* Giải **Tam Pháp Thuật** (Hogwarts–Beauxbatons–Durmstrang) · *Bridget Wenlock* chứng minh tính chất số `7`. |
| **`1300s–1400s`** | Nạn săn phù thủy (Wendelin Quái dị bị thiêu 47 lần nhờ *Flame-Freezing Charm*) · *Burdock Muldoon* & *Elfrida Clagg* (bảo tồn Snidget) · *1379:* *Chauncey Oldridge* chết đầu tiên vì Đậu rồng · *1398:* *Zacharias Mumps* viết luật Quidditch · *1407:* *Quintia McQuoid* mất -> Giải Độc dược Các trường · *1473:* Chung kết World Cup đầu tiên (Flanders vs Transylvania) · *1474:* Lập Gringotts · *1492:* Nick Suýt Mất Đầu bị chém · *TK 15:* *Beedle* viết 5 truyện bằng Runes; *Ekrizdis* dựng pháo đài Azkaban. |
| **`1500s–1600s`** | *1544:* *Jarleth Hobart* sáng chế `Wingardium Leviosa` · *1572 & 1672:* Sở Bí Mật chứng minh phép thuật bẩm sinh · *1612:* Đại nổi loạn Yêu tinh Hogsmeade · *1627:* *Isolt Sayre & James Steward* lập **Ilvermorny** (đính chính từ mốc nháp 1624!) · *1631:* **Code of Wand Use** (cấm sinh vật phi nhân dùng đũa!) · *1674:* Lập Giải Quidditch Anh–Ireland · *1675:* *Brutus Malfoy* ra báo bài Muggle *Warlock at War* · **`1689/1692`:** Ký và thực thi **Đạo luật Bảo mật Quốc tế** · *1693:* Lập **MACUSA** (Mỹ). |
| **`1700s`** | *1707:* Lập **Bộ Pháp thuật Anh** (*Ulick Gamp*) · *1711:* *Daisy Pennifold* cải tiến `Arresto Momentum` · *1717:* Cấm **3 Lời nguyền Không thể Tha thứ** · *1718:* *Damocles Rowle* mở ngục **Azkaban** · *1750:* Lập Sở Thể thao · *1752:* Nổi loạn Yêu tinh–Người sói (*Boot/Flack* từ chức -> *Gore* đàn áp) · *1754:* *Orabella Nuttley* phát minh `Reparo` · *1772:* *Levina Monkstanley* phát minh `Lumos` · *1790:* Lập Bộ Pháp thuật Pháp & **Luật Rappaport** Mỹ (vụ *Dorcus Twelvetrees*) · *1792:* *Cockatrice* sổng chuồng -> đình chỉ Tam Pháp Thuật. |
| **`1800s`** | *1811:* *Grogan Stump* lập 3 Phân bộ **Being / Beast / Spirit** · *1820:* *Elliot Smethwyck* phát minh Bùa Nệm chổi · *1827–35:* *Ottaline Gambol* đưa **Hogwarts Express** hoạt động · *1875:* Đạo luật Vị thành niên (**The Trace**) · *1876:* *Eupraxia Mole* ký hiệp ước với Peeves · *(Lưu ý đính chính: `28/12/1879` 90 người chết là thảm họa cầu sắt sông Tay của Muggle trong thơ William McGonagall!)* · *1890–91:* *Hogwarts Legacy* (Ranrok, Ma thuật Cổ đại) · *1892:* Đại nổi loạn Sasquatch (Mỹ) · *1899:* Tai nạn thời gian *Eloise Mintumble* (1402) & bi kịch Ariana Dumbledore + Khế ước Máu. |
| **`1920–1945`** | *1926:* Khủng hoảng Obscurus tại New York (`FB1`); *Fleamont Potter* chế *Sleekeazy*; **31/12/1926 Tom Riddle chào đời** · *1927:* Paris (`FB2`) · *1930s:* *Pure-Blood Directory* (Sacred 28) · *1932:* Berlin & Bhutan (`FB3`), vỡ Khế ước Máu · *1935:* *Jocunda Sykes* bay chổi qua Đại Tây Dương · *1938–45:* Tom Riddle học Hogwarts (*1943:* mở Phòng chứa, giết Myrtle & nhà Riddle, án oan Morfin) · **`1945`:** **Dumbledore thắng Grindelwald**, đoạt Đũa Cơm nguội, giam Grindelwald tại Nurmengard. |
| **`1970–1998`** | *1970–81:* Chiến tranh Pháp thuật 1 (Hội Phượng hoàng đời 1 vs Tử thần Thực tử; *1971–78* Thế hệ Đạo tặc; *1979* Regulus đánh tráo Mề đay) · **`31/10/1981`:** Voldemort sát hại James & Lily -> phản phệ mất xác tại Godric's Hollow · *1984–91:* `Cursed Vaults` (`HM`) · *1991–98:* 7 năm học Harry Potter (*24/06/1995* Voldemort hồi sinh; *20/06/1996* Sở Bí Mật; *30/06/1997* Dumbledore mất; *01/08/1997* Bộ sụp đổ; **`02/05/1998` Trận chiến Hogwarts — Voldemort tử diệt!**). |
| **`1998–2021+`** | *1998+:* Bộ trưởng **Kingsley Shacklebolt** cải cách, rút Giám ngục Azkaban; **McGonagall** làm Hiệu trưởng · *2000:* Ron rời Thần Sáng sang WWW · *2008–11:* Thế hệ *Magic Awakened* · *2014:* Cúp Quidditch Thế giới · *01/09/2017:* Vĩ thanh thế hệ con cái nhập học · *2019:* Harry làm Trưởng DMLE; Hermione làm Bộ trưởng; Astoria mất (08/2019) · *2020–21:* Sự kiện 2 Bộ Xoay Thời Gian & Delphini (`Cursed Child` `[T3:Q8]`). |
```

---

### 📄 5/6 · `07_timeline_arcs/arc_jkr_ghost_plots.md`

```markdown
---
shard_id: "arc_jkr_ghost_plots"
scope: "ON_DEMAND"
era_lock: "1991-1998 (Tài nguyên mở rộng Plot_Shift & NPC nền từ JKR Archive)"
source_layers: ["T2:JKR-ARCHIVE"]
triggers: ["Ghost Plot", "Florean Fortescue", "Original Forty", "Bốn Mươi Nguyên Bản", "Lily Moon", "Queenie Greengrass", "Mafalda", "cốt truyện bị cắt"]
timeline_locks: ["Dùng làm kho gợi ý cho nhánh rẽ Plot_Shift(1-5); không ghi đè canon chính trừ khi cốt truyện rẽ nhánh."]
---

# KHO "CỐT TRUYỆN MA" (`GHOST PLOTS`) & `BỐN MƯƠI NGUYÊN BẢN` (J.K. ROWLING `10/08/2015`)

## I. CỐT TRUYỆN MA: `FLOREAN FORTESCUE` (CHỦ TIỆM KEM HẺM XÉO)
```yaml
florean_fortescue_ghost_plot:
  canon_fact:    "Chủ tiệm kem Hẻm Xéo (cho Harry ăn sundae miễn phí & giúp làm bài luận săn phù thủy Trung cổ hè 1993); hậu duệ cựu Hiệu trưởng Dexter Fortescue; bị Tử thần Thực tử bắt cóc và giết hè 1996."
  cut_draft:     "JKR ban đầu dự định Florean nắm truyền thuyết gia tộc về ĐŨA PHÉP CƠM NGUỘI & VƯƠNG MIỆN RAVENCLAW, bị bắt cóc để bộ ba giải cứu ở Q7. Nhưng khi viết Q7, Phineas Nigellus Black & Bà Xám Helena truyền tin gọn hơn -> cái chết của Florean trở nên thừa thãi (JKR thừa nhận đây là nhân vật duy nhất bà thấy có lỗi vì giết oan!)."
  rp_shift_hook: "Trong RP nhánh Plot_Shift, User có thể truy dấu giải cứu Florean ở hầm giam/căn cứ Tử thần Thực tử năm 1996–1997 để mở sớm manh mối Bảo bối & Vương miện!"
```

## II. `BỐN MƯƠI NGUYÊN BẢN` (`THE ORIGINAL FORTY` — KHÓA 1991 CÙNG NĂM HARRY)
*(Trích đúng sổ tay gốc JKR; kèm tên nháp bị gạch bỏ — dùng đẻ NPC bạn cùng khóa chuẩn 100％ không trùng tên lạ!)*

```yaml
original_forty_1991:
  Gryffindor:    "Lavender Brown | Seamus Finnigan | Hermione Granger [gạch bỏ: Hermione Puckle] | Neville Longbottom [gạch bỏ: Neville Puff / Sidebottom] | Parvati Patil [gốc: Madhari Patel] | Harry Potter | Dean Thomas [gốc: Gary Thomas] | Ronald Weasley."
  Hufflepuff:    "Hannah Abbott | Susan Bones | Kevin Entwhistle | Justin Finch-Fletchley | Wayne Hopkins | Megan Jones | Ernest Macmillan | Roger Malone | Sally-Anne Perks | Sophie Roper | Sally Smith [gạch bỏ: Georgina]."
  Ravenclaw:     "Mandy Brocklehurst | Terry Boot [gốc: Trevor Boot] | Michael Corner | Stephen Cornfoot | Anthony Goldstein | Sue Li | Isobel MacDougal [gạch bỏ: Katrina] | Padma Patil [gốc: Mati Patel] | Lisa Turpin."
  Slytherin:     "Millicent Bulstrode | Vincent Crabbe | Tracey Davis | Gregory Goyle | Daphne Greengrass [gốc: Queenie Greengrass] | Draco Malfoy [gạch bỏ: Spungen -> Spinks] | Theodore Nott | Pansy Parkinson | Blaise Zabini."
  Cut_or_Moved:  "Lily Moon [nguồn cảm hứng đầu tiên cho cô gái mơ mộng Luna Lovegood, đặt trước cả khi đặt tên Lily Evans!] | Oliver Rivers [gợi nguồn Oliver Wood?] | [Quirrel — gạch bỏ chuyển làm giáo sư]."
  other_ghosts:  "Mafalda (em họ Slytherin láu cá nhà Weasley bị cắt ở Q4 -> chuyển vai moi tin sang Rita Skeeter) | Tuyến tìm cha phù thủy bị Tử thần Thực tử giết của Dean Thomas (cắt bớt để dành đất cho Neville)."
```
```

---

### 📄 6/6 · `07_timeline_arcs/arc_adaptations_diff_matrix.md`

```markdown
---
shard_id: "arc_adaptations_diff_matrix"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T5:HBO-SERIES", "T6:GAMES-PARKS"]
triggers: ["khác biệt", "sách vs phim", "HBO", "TV series", "Fantastic Beasts", "kịch bản gốc", "Đũa Cơm nguội", "Gương hai chiều", "Priori Incantatem"]
timeline_locks: ["Mặc định lấy T1:CORE-BOOKS làm chuẩn khi RP; chỉ bật biến thể T3/T4/T5/T6 khi User chọn rõ."]
---

# MA TRẬN ĐỐI CHIẾU ĐA PHIÊN BẢN (`T1 SÁCH` · `T3 FB/Q8` · `T4 PHIM WB` · `T5 TV HBO 2026`)

| Hạng mục / Tình tiết | `T1:CORE-BOOKS` (Chuẩn mặc định) | `T4:WB-FILMS` / `T3` / `T5:HBO-SERIES` |
| :--- | :--- | :--- |
| **Đũa phép Cơm nguội (Q7)** | Harry dùng Đũa Cơm nguội **sửa lại đũa gỗ nhựa ruồi**, rồi **trả Đũa Cơm nguội về mộ Dumbledore**. | `[T4:Phim]` Bẻ đôi Đũa Cơm nguội ném xuống vực (không sửa đũa cũ!). |
| **Quidditch Q5 & Phát triển Ron** | Ron làm Thủ quân Gryffindor từ Q5 (*"Weasley is our King"*), vượt tự ti tạo mốc trưởng thành. | `[T4:Phim]` Cắt sạch Quidditch Q5, đẩy sang Q6. |
| **Gương Hai Chiều (Sirius)** | Sirius tặng Harry ở Q5; Harry quên dưới rương -> mảnh vỡ giúp liên lạc Aberforth/Dobby ở Q7. | `[T4:Phim]` Cắt hoàn toàn ở Q5, tự dưng hiện ra ở Q7.1. |
| **Lời Tiên tri & Neville** | Áp dụng cho **cả Harry & Neville** (sinh 30/7, cha mẹ 3 lần thách thức Voldemort); Voldemort tự chọn Harry. | `[T4:Phim]` Chỉ tập trung duy nhất vào Harry. |
| **Voldemort & Tình dược** | Merope dùng Tình dược với Tom Sr. → `[T2:JKR]` **ẩn dụ biểu tượng**, KHÔNG phải lời nguyền sinh học cấm yêu. | `[T4:Phim]` Lược bỏ gần hết gia cảnh Gaunt/Merope. |
| **Trật tự `Priori Incantatem` (Q4)** | Bản in Mỹ đầu tiên lỗi in James ra trước Lily -> các bản tái bản sửa đúng **Lily ra trước James** (ngược thứ tự chết). | `[T4:Phim]` Đúng thứ tự Lily trước James. |
| **Linh vật & Màu Ravenclaw** | **Đại bàng (`Eagle`)** · màu **Xanh lam & Đồng (`Blue & Bronze`)**. | `[T4:Phim]` Đổi thành **Quạ (`Raven`)** · **Xanh lam & Bạc**. |
| **Đa Quả Dịch (`Polyjuice`)** | **Đổi luôn giọng nói** sang mục tiêu; ủ ~1 tháng. | `[T4:Phim]` Giữ nguyên giọng diễn viên gốc · `[T3:Q8]` Nấu cấp tốc trong 1 buổi chiều 2020. |
| **Vị trí Nhà kính & Bùa phim** | Nhà kính đứng tách ngoài bãi cỏ; Q1 dùng `Bluebell Flames`, `Reparo`; Q2 Snape không đọc câu chú hủy rắn; Q4 **Dobby** đưa `Gillyweed`. | `[T4:Phim]` Nhà kính gắn hành lang lâu đài; thêm `Lumos Solem`, `Oculus Reparo`, `Vipera Evanesca`, `Protego Maxima`, **Neville** đưa `Gillyweed`, cắt *Peeves / Winky / Ludo Bagman / St. Mungo*. |
| **FB1: Bắt Grindelwald (1926)** | `[T3:Kịch bản gốc JKR]` Newt dùng **sợi dây ánh sáng bạc** (`Crackling rope spell`) trói Graves/Grindelwald. | `[T4:Phim rạp]` Đổi thành ném *Swooping Evil* kéo xuống. |
| **FB1: Đũa của Yêu tinh Gnarlak** | `[T3:Kịch bản gốc JKR]` Gnarlak sở hữu lậu 1 **cây đũa phép** tại *Blind Pig*. | `[T4:Phim rạp]` Bỏ đũa, chuyển sang phép không đũa. |
| **FB3: *Secrets of Dumbledore*** | `[T3/T4]` Đồng biên kịch Steve Kloves cắt gọn tuyến *Corvus Lestrange V* & *Yusuf Kama*, chốt nhanh Credence = con Aberforth (gây căng timeline). | |
| **TV Series HBO (`25/12/2026+`)** | `[T5:HBO-SERIES]` Mùa 1 (8 tập, Ep.1–2 đã chiếu 25/12/2026): bám sát sách hơn (*Parvati/Padma tách 2 nhà, bỏ `Oculus Reparo`, Petunia tóc vàng, gặp Draco ở Madam Malkin, khôi phục Railview phòng 17*), thêm tuyến mở rộng (*Godric's Hollow 1981 đầu tập 1, Dumbledore điều tra Gringotts, gặp Quirrell đầu trần ngoài Hẻm Xéo*). | Cập nhật chi tiết từng tập tại `arc_tv_hbo_s1_2026.md`. |
```

---

### Xong **Đợt Đóng Gói A** (`6` tệp đã tinh chỉnh sạch, sẵn sàng dán lên GitHub!)
Còn **4 đợt siêu đặc nữa** để vét cạn 100％ tệp nguồn bạn vừa dán:
* **Đợt B (`05_cast/`):** `db_chocolate_frog_cards.yaml` (75+ thẻ) + `db_ministers_and_officials.yaml` (19 Bộ trưởng + quan chức) + `db_muggles_and_squibs.yaml` + `db_non_human_individuals.yaml` + tiểu sử chuẩn **Minerva McGonagall** *(đã sửa sạch 3 lỗi dịch)*.
* **Đợt C (`Đũa phép & Trường học`):** `sys_wandlore_allegiance_makers.md` + `sys_wand_character_registry.yaml` + `z08_global_school_campuses.md`.
* **Đợt D (`Sinh vật 140+ sạch trùng`):** `sys_creatures_beasts_a_m.md` + `sys_creatures_beasts_n_z_vivarium.md`.
* **Đợt E (`Nguyên liệu · Độc dược · Bùa chú A→Z`):** `sys_potion_ingredients_a_m.md` + `n_z.md` + `sys_potions_mechanics_a_l.md` + `m_z.md` + `sys_counter_spells_enchanting.md` + `sys_spells_a_f..s_z.md`.

Gõ **`Tiếp`** để xuất ngay **Đợt B** (hoặc gửi tiếp **File 2** của bạn để tôi nối vào hàng đợi)!
