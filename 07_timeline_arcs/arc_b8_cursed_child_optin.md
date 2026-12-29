---
shard_id: "arc_b8_cursed_child_optin"
scope: "ON_DEMAND"
era_lock: "2017-09-01 -> 2021 mùa hè (+ các bước nhảy 1981-10-30/31, 1994-11-24, 1995-02-24, 1995-06-24 — CHỈ KÍCH HOẠT KHI OPT-IN!)"
source_layers: ["T3:PREQUEL-STAGE", "T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES", "T6:GAMES-PARKS"]
translator_vn: "Như Mai (NXB Trẻ, 2017)"
triggers: ["Q8", "B8", "Cursed Child", "Đứa trẻ bị nguyền rủa", "Albus Severus", "Scorpius Malfoy", "Delphini", "Delphi Diggory", "Prototype Time-Turner", "True Time-Turner", "TL0", "TL1", "TL2", "1981_INCURSION", "Augurey", "Trolley Witch", "Craig Bowker", "Astoria Malfoy", "opt-in", "b8_cc"]
timeline_locks:
  - "OPT-IN & CÁCH LY NHÁNH TUYỆT ĐỐI: Toàn bộ nội dung Q8 thuộc Tầng nguồn T3:PREQUEL-STAGE — bị KHÓA CỨNG khi chơi giai đoạn 1991–1998 (T1) hoặc tiền truyện 1926–1945 (FB/HL)!"
  - "2019-08: Astoria Greengrass Malfoy qua đời vì lời nguyền huyết thống (Blood Malediction)."
  - "2020-09 -> 2020-10: Hai vụ rẽ nhánh TL1_ALT_RON_PADMA và TL2_ALT_VOLDEMORT_WINS bị hoàn tác hoàn toàn; Craig Bowker Jr. tử vong thật ở TL0 (DEAD_LOCK); Delphini Riddle bị bắt đêm 31/10/1981 và tống giam Azkaban."
  - "BẢO TOÀN LỊCH SỬ T1: Đêm 31/10/1981 (1981_INCURSION) kết thúc KHÔNG làm thay đổi diễn biến PS1 hay DH17."
cross_refs:
  - "07_timeline_arcs/b8_cc/00_b8_cc_index.yaml"
  - "07_timeline_arcs/b8_cc/act1_a_scenes_01_06.md"
  - "07_timeline_arcs/b8_cc/act1_b_scenes_07_13.md"
  - "07_timeline_arcs/b8_cc/act1_c_scenes_14_19.md"
  - "07_timeline_arcs/b8_cc/act2_a_scenes_01_07.md"
  - "07_timeline_arcs/b8_cc/act2_b_scenes_08_14.md"
  - "07_timeline_arcs/b8_cc/act2_c_scenes_15_20.md"
  - "07_timeline_arcs/b8_cc/act3_a_scenes_01_07.md"
  - "07_timeline_arcs/b8_cc/act3_b_scenes_08_14.md"
  - "07_timeline_arcs/b8_cc/act3_c_scenes_15_21.md"
  - "07_timeline_arcs/b8_cc/act4_a_scenes_01_08.md"
  - "07_timeline_arcs/b8_cc/act4_b_scenes_09_15.md"
  - "07_timeline_arcs/b7_dh/epilogue.md"
  - "02_canon_gates/gate_knowledge_secrets_other_eras.yaml"
  - "02_canon_gates/gate_death_and_availability_locks.yaml"
---

# SHARD: arc_b8_cursed_child_optin — CỔNG ĐIỀU PHỐI TRUNG TÂM `Q8` (*ĐỨA TRẺ BỊ NGUYỀN RỦẢ*)

## 1. Hồ sơ xuất bản, sân khấu & thực trạng kiểm chứng (`29/12/2026`)
- Tác giả & ekip gốc: Kịch bản do Jack Thorne chắp bút từ cốt truyện gốc của J.K. Rowling, Jack Thorne & đạo diễn John Tiffany; âm nhạc Imogen Heap; hiệu ứng Jamie Harrison; đạo diễn chuyển động Steven Hoggett.
- Bản in tiếng Việt: *Harry Potter và Đứa trẻ bị nguyền rủa*, dịch giả Như Mai (NXB Trẻ phát hành 2017); dựa trên bản kịch bản diễn tập đặc biệt 2 phần (~49.074 từ, 4 Hồi / 75 cảnh).
- Lịch sử sân khấu cập nhật thực tế đến `29/12/2026`:
  - West End (Palace Theatre, London): Công diễn 30/07/2016 (9 giải Olivier); năm 2026 đã chuyển sang phiên bản rút gọn 1 phần (2 giờ 55 phút).
  - Broadway (Lyric Theatre, NYC): Công diễn 22/04/2018 (6 giải Tony gồm Vở kịch Xuất sắc nhất); rút gọn 1 phần từ 12/2021 và chỉnh sửa ngắn thêm 11/2024. Tháng 11/2025 -> đầu 01/2027, Tom Felton quay lại thủ vai Draco Malfoy (kèm thông tin Rupert Grint tái xuất vai Ron Weasley trên Broadway); Daniel Radcliffe xác nhận ngày 22/12/2026 KHÔNG có ý định quay lại sân khấu hay đi xem.
  - Phim điện ảnh: Chưa hề có dự án phim điện ảnh chính thức nào được Warner Bros. xác nhận tính tới ngày 29/12/2026 (mọi tin trên fan-wiki về phim 2027 đều là tin giả).
  - Bản sửa 1 phần (2021+) so với bản gốc 2 phần (2016): Cắt giảm nhiều cảnh chuyển tiếp và nhấn đậm hơn mối gắn kết tình cảm sâu sắc giữa Albus Severus Potter và Scorpius Malfoy (cắt nhẹ tuyến Scorpius theo đuổi Rose ở mức giảm bớt sự nhấn mạnh cũ).

## 2. Giao thức Opt-in & Cách ly 4 nhánh thời gian (Branch Isolation Engine)

Khi GM hoặc User muốn kích hoạt tuyến Q8, bắt buộc khóa cứng đúng 1 trong 4 nhãn nhánh bên dưới — cấm trộn dữ kiện chéo giữa các nhánh!

| Nhãn nhánh | Mốc thời gian & điểm rẽ | Trạng thái sống / chết & vị trí then chốt | Trạng thái thế giới & quy tắc cấm rò rỉ |
| :--- | :--- | :--- | :--- |
| TL0_PRIME | 01/09/2017 -> hè 2021 (nhánh chính) | Harry (Trưởng DMLE), Hermione (Bộ trưởng), Ginny (PV thể thao), Ron (quản lý WWW), Draco (góa Astoria 08/2019), Neville (GS Thảo dược), McGonagall (Hiệu trưởng). Tử vong thật: Astoria (08/2019), Craig Bowker Jr. (2020, Cảnh 3.19). | CẤM nhắc Delphini, "Augurey", hay vụ Craig chết trước Cảnh 3.16–3.19! CẤM đưa ký ức TL1/TL2 cho bất kỳ ai ngoài Albus/Scorpius (vì chỉ hai cậu còn nhớ sau khi hoàn tác!). |
| TL1_ALT_RON_PADMA | Hồi 2 (Cảnh 2.8 -> 2.19) — rẽ do phá Vòng 1 (24/11/1994) | Albus vào nhà Gryffindor; Rose KHÔNG TỒN TẠI; Ron cưới Padma Patil (có con Panju!); Hermione độc thân làm "Giáo sư Granger" dạy DADA cay nghiệt. | Chỉ tồn tại từ sau cú Expelliarmus lên Cedric (1994) tới khi rẽ tiếp sang Hồ Đen (1995). Cấm trộn vào TL0 hoặc 1994 gốc! |
| TL2_ALT_VOLDEMORT_WINS | Hồi 3 (Cảnh 3.1 -> 3.9) — rẽ do làm nhục Cedric ở Vòng 2 (24/02/1995) | Harry Potter tử trận tại Trận chiến Hogwarts 1998 (Albus không tồn tại!); Cedric theo Voldemort -> giết Neville -> Nagini không bị chém!; Severus Snape, Ron & Hermione CÒN SỐNG cầm đầu kháng chiến (rồi bị Giám ngục Hôn ở 3.9!); Umbridge làm Hiệu trưởng; Draco làm Trưởng DMLE; Scorpius là "Scorpion King". | Nhánh ác mộng hoàn toàn bị xóa sổ khi Cảnh 3.8 chặn phá hoại. Chỉ Scorpius mang ký ức TL2 sang TL0 (tuyệt đối CẤM để Snape "sống lại" ở TL0!). |
| 1981_INCURSION | Hồi 4 (Cảnh 4.2 -> 4.13) — 30/10 -> 31/10/1981 | Albus, Scorpius, Delphini + 5 người lớn (Harry, Ginny, Ron, Hermione, Draco) ẩn tại Godric's Hollow 1981. Không ai trong James/Lily/Voldemort/Hagrid 1981 phát hiện sự can thiệp! | Mật thư tàng hình lên chăn năm 1981 chỉ hiện hình ở năm 2020 khi dính Tình dược Ron (Cảnh 1.7 -> 4.6). Mọi nhân vật 1981 giữ nguyên hành vi PS1/DH17! |

## 3. Cơ chế Bộ Xoay Thời Gian (Q8 vs. Q3 — Khóa chống xung đột luật!)

| Loại thiết bị | Giới hạn quay ngược | Thời gian lưu lại quá khứ | Nguồn gốc & số phận cuối Q8 | Quy tắc áp dụng cho RP |
| :--- | :--- | :--- | :--- | :--- |
| Standard Time-Turner (`T1:Q3`) | Tối đa ~5 giờ an toàn (Eloise Mintumble 1899 cảnh báo!) | Giữ cố định trong vòng lặp khép kín (closed loop) | Phá hủy toàn bộ ở OP34 (20/06/1996) | Chuẩn cứng cho mọi game 1991–1998! |
| Prototype Time-Turner (`T3:Q8`) | Quay hàng thập kỷ | Tự giật ngược về hiện tại sau đúng 5 phút | Theodore Nott chế lậu -> Harry tịch thu (1.5) -> Delphi đập vỡ ở 30/10/1981 (3.20) | CHỈ mở khi Opt-in Q8! |
| True Time-Turner (`T3:Q8`) | Quay hàng thập kỷ | KHÔNG giới hạn 5 phút | Lucius Malfoy giấu riêng -> Draco giao nộp (4.6) -> thu hồi sau khi bắt Delphi (4.11) | CHỈ mở khi Opt-in Q8! |

## 4. Chỉ mục dẫn đường trọn bộ 4 Hồi / 75 Cảnh (11 tệp tách lẻ trong `b8_cc/`)

| Tệp shard chi tiết | Hồi & cụm cảnh | Nhánh & mốc thời gian | Nút thắt & đạo cụ cốt lõi |
| :--- | :--- | :--- | :--- |
| b8_cc/act1_a_scenes_01_06.md | Hồi 1A (`1.1 -> 1.6`, 6 cảnh) | TL0 (01/09/2017 -> 08/2020) | King's Cross, kẹo bốc khói tai, phân loại Slytherin, Astoria mất (2019), VP Harry/Nott, Amos & Delphi |
| b8_cc/act1_b_scenes_07_13.md | Hồi 1B (`1.7 -> 1.13`, 7 cảnh) | TL0 (31/08 -> 01/09/2020) | Tình dược Ron đổ chăn 1981, sẹo đau sau 22 năm, Trolley Witch/Molliare, St. Oswald's tango |
| b8_cc/act1_c_scenes_14_19.md | Hồi 1C (`1.14 -> 1.19`, 6 cảnh) | TL0 (01/09 -> 02/09/2020) | Draco trách Harry, hầm Whitehall Polyjuice, Thư viện Vũ khí hóa (3 câu đố sách nói!) |
| b8_cc/act2_a_scenes_01_07.md | Hồi 2A (`2.1 -> 2.7`, 7 cảnh) | TL0 -> Vòng 1 (`24/11/1994`) | Giấc mơ tủ chén, Nhân mã Bane ("black cloud"), Ludo Bagman, Expelliarmus Cedric |
| b8_cc/act2_b_scenes_08_14.md | Hồi 2B (`2.8 -> 2.14`, 7 cảnh) | TL1 (`09/2020`) | Chân dung Dumbledore, ép McGonagall dùng Bản đồ, "GS Granger", Panju, đấu Harry–Draco |
| b8_cc/act2_c_scenes_15_20.md | Hồi 2C (`2.15 -> 2.20`, 6 cảnh) | TL1 -> Vòng 2 (`24/02/1995`) -> TL2 | Draco trải lòng Astoria, Myrtle/xà phòng, Engorgio Cedric -> kết màn Phần 1 |
| b8_cc/act3_a_scenes_01_07.md | Hồi 3A (`3.1 -> 3.7`, 7 cảnh) | TL2 (`09/2020`) | Umbridge Hiệu trưởng, Scorpion King, Draco Trưởng DMLE, Snape còn sống, Campaign Room |
| b8_cc/act3_b_scenes_08_14.md | Hồi 3B (`3.8 -> 3.14`, 7 cảnh) | TL2 -> TL0 (`1994/95 -> 09/2020`) | Chặn phá hoại, Ron–Hermione–Snape hy sinh, Con nai bạc, giấc mơ Godric's Hollow, Psst! |
| b8_cc/act3_c_scenes_15_21.md | Hồi 3C (`3.15 -> 3.21`, 7 cảnh) | TL0 -> `24/06/1995` -> `30/10/1981` | Lật mặt Delphini (Tháp Cú), Ron ăn cháo, giết Craig Bowker Jr., đập vỡ Time-Turner ở 1981 |
| b8_cc/act4_a_scenes_01_08.md | Hồi 4A (`4.1 -> 4.8`, 8 cảnh) | TL0 + `30–31/10/1981` | McG mắng Hermione, ga Aviemore, chân dung Dumbledore, mật thư chăn 1981, True Time-Turner |
| b8_cc/act4_b_scenes_09_15.md | Hồi 4B (`4.9 -> 4.15`, 7 cảnh) | `31/10/1981` -> Hè `2021` | Nhà thờ St. Jerome, Harry giả Voldemort, bắt Delphi (Euphemia/Rodolphus), mộ Cedric 2021 |

## 5. Kiểm toán 6 mâu thuẫn / tranh cãi học thuật lớn (`T3:Q8` so với `T1:CORE-BOOKS`)

| # | Điểm va chạm với T1 | Diễn giải / xử lý chuẩn cho kho dữ liệu |
| :-: | :--- | :--- |
| 1 | Luật Thời gian (closed loop PA vs. butterfly rẽ nhánh Q8) | Tách hẳn 2 hệ thiết bị: Standard Time-Turner (OP34 vỡ hết) vs. Prototype/True của Theodore Nott/Lucius. |
| 2 | Tuổi & ngày thụ thai Delphini (Voldemort x Bellatrix) | Theo kịch bản Q8 (4.11), sinh bí mật tại Phủ Malfoy trước Trận chiến Hogwarts `02/05/1998` (được Euphemia Rowle nuôi); T1 hoàn toàn không đề cập thai kỳ Bellatrix -> ghi rõ đây là lớp dữ liệu Opt-in [T3]. |
| 3 | Harry nói lại Xà ngữ & vết sẹo đau sau 22 năm (`4.10`, `1.9`) | JKR từng nói trên FAQ Harry mất Xà ngữ sau DH36; trong Q8 lý giải là cộng hưởng tạm thời với dòng máu Voldemort (Delphini) và hồi ức Biến hình. |
| 4 | Phù thủy Xe đẩy (`1.11`) ném bánh bí ngô nổ & móng tay gai | Tông kinh dị siêu thực đậm tính sân khấu, khác xa vẻ hiền lành ở PS6/Q1–Q6 -> chỉ áp dụng riêng trong phiên chơi Q8. |
| 5 | Cedric Diggory hóa Tử thần Thực tử ở TL2 (`3.7`) | Điểm bị cộng đồng fan tranh luận gay gắt nhất vì trái bản chất hào hiệp Hufflepuff ở GF; lưu giữ như "hiệu ứng bẻ gãy cực đoan" riêng biệt của TL2 (cấm suy ngược tính cách Cedric năm 1994–95!). |
| 6 | Lời Ron tặng Tình dược đùa (`1.7`) & chân dung Dumbledore khóc (`4.4`) | Ghi nhận trung thực là chi tiết riêng của Jack Thorne/Q8 (trong T1/T2 Pottermore chân dung có giới hạn cảm xúc nghiêm ngặt hơn). |

## 6. Cung nhân vật trọng tâm & Móc cánh bướm (Sandbox 2017–2021)
- Albus Severus Potter: Từ cậu bé mang mặc cảm tên gọi và bị cô lập Slytherin -> học được cách thấu cảm cha mình (4.3, 4.12) và chấp nhận bản thân không hoàn hảo (4.15).
- Scorpius Hyperion Malfoy: Linh hồn đạo đức ấm áp nhất Q8 — kiên định đứng lên trước cả Umbridge lẫn Voldemort phiên bản TL2 để giữ trọn tình bạn.
- Delphini Riddle ("Augurey"): Phản diện bi kịch mang vết thương mồ côi đối chiếu trực tiếp với Harry; sinh ở Phủ Malfoy, bị Rodolphus Lestrange nhồi Lời tiên tri và Euphemia Rowle nuôi hờ hững -> tù chung thân Azkaban từ 2020/21.
- Draco Malfoy: Hoàn thành trọn vẹn vòng cung chuộc lỗi (từ HBP27 -> DH23/36 -> `2.15` trải lòng về Astoria -> `4.6` tự nộp trọng tội True Time-Turner -> `4.11` hợp sức bắt Delphi!).
- Móc cánh bướm gợi ý cho RP Opt-in:
  1. Tiêu hủy sớm Prototype Time-Turner ngay tại Cảnh 1.5 -> ngăn chặn trọn bộ cái chết của Craig Bowker Jr. (bù trừ: Delphini buộc phải dùng mưu khác trực tiếp đột kích Phủ Malfoy tìm True Time-Turner của Draco!).
  2. Chặn sớm Delphi tại St. Oswald's (giải bùa Confundus cho Amos ở Cảnh 1.13–1.14) -> bẻ gãy toàn bộ Hồi 2–4 trước khi hai cậu bé kịp rời tàu!
  3. Theo dõi biến đổi sức khỏe Astoria (2017–2019) -> mở tuyến ngoại truyện gia đình Malfoy sâu sắc trước khi Q8 thực sự bùng nổ năm 2020!
