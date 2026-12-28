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
