# BUNDLE: B11 (`b11_gates_chrono_butterfly.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B11-22F918
# BUNDLE_TRIGGERS: /spark, spoiler gate, Knowledge != Disclosure, POV-GATE-3, sinh tử, vắng mặt, skill band, niên biểu tổng, cánh bướm, bù trừ, Proof_Lv, ru_01, ru_02
# INCLUDED_SHARDS: 7/7 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `06_gates_and_guardrails/gate_death_and_availability_locks.yaml` | sinh tử, ngày mất, ngày sinh, vắng mặt, Azkaban, St Mungo, tuổi, chiều cao, trưởng thành, Lavender Brown, availability lock | KHÓA SINH TỬ, VẮNG MẶT / GIAM GIỮ & ĐƯỜNG CONG TUỔI TÁC (BIRTHDATE · DEATH · AVAILABILITY) · keys: student_birthdates_and_growth, death_locks, availability_locks · 60 mục | `~3,265` |
| [`02`](#s02) | `06_gates_and_guardrails/gate_knowledge_secrets_other_eras.yaml` | spoiler gate, ERA_1890, ERA_1926, ERA_1970, ERA_1998, ERA_2020, Ranrok, Anne Sallow, Percival Graves, Leta Lestrange, Credence, Blood Pact, Marauders, Cursed Vaults, Cursed Child, TL0 (+3) | CỔNG BÍ MẬT, DƯ LUẬN VS SỰ THẬT & CÁCH LY NHÁNH THỜI GIAN (CÁC THỜI ĐẠI NGOÀI 1991–1998) · keys: era_1890_hogwarts_legacy_gates, era_1926_1945_prequels_and_riddle_gates, era_1971_1981_marauders_gates… | `~3,459` |
| [`03`](#s03) | `06_gates_and_guardrails/gate_knowledge_secrets_y1_y4.yaml` | spoiler gate, POV-GATE-3, Knowledge != Disclosure, Năm 1, Năm 2, Năm 3, Năm 4, Hòn đá Phù thủy, Phòng chứa, Sirius Black, Pettigrew, Lupin, Moody, Crouch Jr. | CỔNG BÍ MẬT, DƯ LUẬN VS SỰ THẬT & CHỐNG TRÀN SPOILER (NĂM 1 → NĂM 4 · 1991–1995) · keys: global_enforcement, year_1_gates_1991_1992, year_2_gates_1992_1993, year_3_gates_1993_1994, year_4_gates_1994_1995 · 18 mục | `~3,594` |
| [`04`](#s04) | `06_gates_and_guardrails/gate_knowledge_secrets_y5_y7.yaml` | spoiler gate, Knowledge != Disclosure, Lời Tiên tri, Prophecy, Horcrux, Trường sinh linh giá, Tủ Biến Mất, Hoàng tử Lai, Bảo bối Tử thần, Taboo, R.A.B., Snape trung thành, Đũa Cơm nguội | CỔNG BÍ MẬT, MỞ KHÓA ĐA NẤC & CHỐNG TRÀN SPOILER (NĂM 5 → NĂM 7 · 1995–1998) · keys: year_5_gates_1995_1996, year_6_gates_1996_1997, year_7_gates_1997_1998 · 16 mục | `~3,168` |
| [`05`](#s05) | `06_gates_and_guardrails/gate_skill_bands_and_spell_locks.yaml` | skill band, bậc kỹ năng, khóa bùa, vượt cấp, phản phệ, không đũa, không lời, The Trace, Unforgivable, Avada Kedavra, Crucio, Imperio, Polyjuice, Apparition, Occlumency | MA TRẬN KHÓA KỸ NĂNG THEO NĂM HỌC (Y1 → Y7 → AUROR → APEX), NGOẠI LỆ HỌC SỚM & THANG PHẢN PHỆ · keys: skill_bands_by_year, early_unlock_conditions, verdict_and_backfire_ladder, special_hard_locks | `~3,258` |
| [`06`](#s06) | `07_timeline_arcs/arc_master_chronology_990_2021.md` | niên biểu, lịch sử, thời kỳ, năm, mốc lịch sử, 1692, 1945, 1981, 1998, 2017 | ĐẠI NIÊN BIỂU THẾ GIỚI PHÁP THUẬT (382 TCN → 2021+) | `~1,875` |
| [`07`](#s07) | `07_timeline_arcs/arc_butterfly_effect_and_compensation.md` | cánh bướm, Butterfly, bù trừ, cứu Cedric, cứu Sirius, cứu Dumbledore, cứu Fred, cứu Lupin, cứu Snape, cứu Dobby, cứu Florean, Plot_Shift, rẽ nhánh, lực đàn hồi, /spark, /dev | 4 Quy luật Lực Đàn Hồi Lịch Sử · Phân loại Cột mốc Cứng (Fixed) vs Điểm Rẽ nhánh (Soft) · Ma trận Bù trừ 10 nhân vật bi kịch lớn · Đồng hồ leo thang hậu quả (Compensation Debt) | `~4,195` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 06_gates_and_guardrails/gate_death_and_availability_locks.yaml ==================== -->
---
shard_id: "gate_death_and_availability_locks"
scope: "ON_DEMAND"
era_lock: "1943 - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS"]
triggers: ["sinh tử", "ngày mất", "ngày sinh", "vắng mặt", "Azkaban", "St Mungo", "tuổi", "chiều cao", "trưởng thành", "Lavender Brown", "availability lock"]
timeline_locks:
  - "HARD LAW: Tuyệt đối KHÔNG gọi xuất hiện trực tiếp nhân vật đã chết (trừ Bóng ma/Chân dung/Đá Phục sinh/Pensieve) hoặc đang bị giam giữ/bỏ học ở mốc ngày hiện tại!"
---
# KHÓA SINH TỬ, VẮNG MẶT / GIAM GIỮ & ĐƯỜNG CONG TUỔI TÁC (`BIRTHDATE · DEATH · AVAILABILITY`)

## I. KHÓA NGÀY SINH & ĐƯỜNG CONG TĂNG TRƯỞNG (CHỐNG LỆCH TUỔI & KHÓA ROMANCE)
student_birthdates_and_growth:
  age_romance_gates:
    Y1_Y2_11_13yo: "1m35–1m50 | Romance = 0 (chỉ quý mến/ngưỡng mộ ngây thơ, tuyệt đối không tình cảm người lớn)."
    Y3_Y4_13_15yo: "Bắt đầu vỡ giọng/trổ mã | Tuổi dậy thì ngượng ngùng kiểu Anh 1990s (mốc Dạ vũ Giáng sinh 25/12/1994)."
    Y5_Y7_15_18yo: "Trưởng thành thể chất (Ron cao lêu nghêu, Harry hết gầy bé) | Tình cảm sâu sắc dưới áp lực chiến tranh."
  exact_birthdates:
    - { name: "Cedric Diggory", dob: "09–10/1977", cohort: "1989 (hơn Harry 2 khóa)" }
    - { name: "Fred & George Weasley", dob: "01/04/1978", cohort: "1989 (hơn Harry 2 khóa)" }
    - { name: "Cho Chang", dob: "~1978–1979", cohort: "1990 (hơn Harry 1 khóa)" }
    - { name: "Hermione Jean Granger", dob: "19/09/1979", cohort: "1991 (lớn tuổi nhất khóa!)" }
    - { name: "Ronald Bilius Weasley", dob: "01/03/1980", cohort: "1991" }
    - { name: "Draco Lucius Malfoy", dob: "05/06/1980", cohort: "1991" }
    - { name: "Neville Longbottom", dob: "30/07/1980", cohort: "1991" }
    - { name: "Harry James Potter", dob: "31/07/1980", cohort: "1991" }
    - { name: "Luna Lovegood", dob: "13/02/1981", cohort: "1992 (kém Harry 1 khóa)" }
    - { name: "Ginevra Molly Weasley", dob: "11/08/1981", cohort: "1992 (kém Harry 1 khóa)" }
    - { name: "Teddy Remus Lupin", dob: "04/1998", cohort: "2009" }
    - { name: "Delphini Riddle [T3:Q8]", dob: "~03/1998", cohort: "Không học Hogwarts" }
    - { name: "Albus Severus Potter & Scorpius Malfoy & Rose Granger-Weasley", dob: "~2005–2006", cohort: "2017 (nhập học 01/09/2017)" }

## II. KHÓA NGÀY MẤT CHÍNH XÁC (`DEATH-STATE LOCKS` — `1943 → 2019`)
death_locks:
  pre_1991_deaths:
    - { name: "Ariana Dumbledore", died: "Hè 1899", note: "Chỉ còn Chân dung tại quán Đầu Heo." }
    - { name: "Myrtle Warren (Moaning Myrtle)", died: "05/1943", note: "Chỉ tồn tại dạng Bóng ma WC nữ Tầng 2." }
    - { name: "Thomas, Mary & Tom Riddle Sr.", died: "08/1943", note: "Muggle Little Hangleton." }
    - { name: "Regulus Arcturus Black", died: "1979", note: "Chết đuối dưới hồ hang đá Horcrux." }
    - { name: "James & Lily Potter", died: "31/10/1981", note: "Godric's Hollow (chỉ hiện qua ảnh/Gương Erised/Priori/Đá Phục sinh)." }
    - { name: "Gideon & Fabian Prewett, Marlene McKinnon, Edgar Bones, Benjy Fenwick, Dorcas Meadowes", died: "1970s–1981", note: "Hy sinh Chiến tranh Pháp thuật 1." }
    - { name: "Bà Crouch", died: "~11/1982", note: "Chết trong Azkaban dưới lốt con trai Barty Crouch Jr." }
    - { name: "Elphinstone Urquart", died: "~1985", note: "Chồng McGonagall — chết vì cây Venomous Tentacula cắn." }
    - { name: "Pandora Lovegood", died: "~1990–1991", note: "Mẹ Luna — bùa thử nghiệm phản phệ." }

  era_1991_1998_deaths:
    - { name: "Quirinus Quirrell", died: "Đầu 06/1992", note: "Bỏng chết tại căn hầm Đá Phù thủy khi Voldemort rút xác." }
    - { name: "Nicolas & Perenelle Flamel", died: "06/1992+", note: "Qua đời êm đềm sau khi tiêu hủy Hòn đá Phù thủy." }
    - { name: "Bertha Jorkins", died: "~07/1994", note: "Bị giết tại Albania (tạo Horcrux Nagini)." }
    - { name: "Frank Bryce", died: "23/08/1994", note: "Bị Voldemort giết tại Nhà Riddle." }
    - { name: "Bartemius Crouch Sr.", died: "27/05/1995", note: "Bị con trai giết & biến thành khúc xương chôn bìa Rừng Cấm." }
    - { name: "Cedric Diggory", died: "24/06/1995", note: "Bị Pettigrew bắn Avada Kedavra tại Nghĩa trang Little Hangleton." }
    - { name: "Barty Crouch Jr.", died: "24/06/1995 (Mất linh hồn!)", note: "Chịu Nụ hôn Giám ngục -> vỏ xác rỗng, không còn ý thức." }
    - { name: "Broderick Bode", died: "01/1996", note: "Bị Devil's Snare siết cổ trên giường St. Mungo." }
    - { name: "Sirius Black", died: "20/06/1996", note: "Ngã xuyên Vòm Mạng che Sở Bí Mật." }
    - { name: "Emmeline Vance · Amelia Susan Bones · Igor Karkaroff", died: "Cuối 06 – Đầu 07/1996", note: "Bị Tử thần Thực tử / Voldemort sát hại đầu Chiến tranh 2." }
    - { name: "Florean Fortescue", died: "Hè 1996", note: "Bị Tử thần Thực tử bắt cóc & giết." }
    - { name: "Aragog", died: "20/04/1997", note: "Chôn hoàng hôn 21/04/1997." }
    - { name: "Gibbon & Albus Dumbledore", died: "30/06/1997", note: "Trận Tháp Thiên văn; từ 01/07/1997 Dumbledore CHỈ xuất hiện dạng Chân dung VP HT / Ký ức / Cõi Giữa!" }
    - { name: "Charity Burbage", died: "07/1997", note: "Bị Voldemort giết tại Phủ Malfoy." }
    - { name: "Hedwig & Alastor 'Mad-Eye' Moody", died: "27/07/1997", note: "Hy sinh trong Trận chiến Bảy Harry." }
    - { name: "Rufus Scrimgeour", died: "01/08/1997", note: "Bị Voldemort tra tấn giết khi Bộ sụp đổ." }
    - { name: "Bathilda Bagshot", died: "Trước 24/12/1997", note: "Xác bị Nagini ẩn nấp phục kích ở Godric's Hollow." }
    - { name: "Ted Tonks, Dirk Cresswell & Gornuk", died: "~03/1998", note: "Bị Snatchers giết khi chạy trốn." }
    - { name: "Peter Pettigrew & Dobby", died: "~03/1998", note: "Pettigrew bị chính bàn tay bạc siết cổ chết; Dobby trúng dao Bellatrix tại Phủ Malfoy -> chôn Shell Cottage." }
    - { name: "Gellert Grindelwald", died: "03/1998", note: "Bị Voldemort giết tại ngục Nurmengard." }
    - { name: "Fred Weasley · Remus Lupin · Nymphadora Tonks · Colin Creevey · Severus Snape · Vincent Crabbe · Bellatrix Lestrange · Nagini · Lord Voldemort", died: "02/05/1998", note: "Trận chiến Hogwarts (~50+ người phe bảo vệ hy sinh)." }
    - { name: "Lavender Brown [CANON DIFF!]", died: "[T1] KHÔNG XÁC NHẬN CHẾT (chỉ ghi 'feebly stirring' sau khi Greyback bị Hermione đánh bật ra) | [T4:Phim] Chết.", note: "Bám T1 giữ trạng thái trọng thương/sống trừ khi chơi theo bản phim!" }

  postwar_Q8_deaths:
    - { name: "Astoria Greengrass Malfoy [T3:Q8]", died: "08/2019", note: "Qua đời vì lời nguyền huyết thống Blood Malediction." }
    - { name: "Craig Bowker Jr. [T3:Q8]", died: "2020", note: "Bị Delphini bắn Avada Kedavra giết khi chạy báo tin." }

## III. KHÓA VẮNG MẶT, GIAM GIỮ, NẰM VIỆN & ĐỔI VAI (`AVAILABILITY LOCKS`)
availability_locks:
  - { npc: "Quirinus Quirrell", window: "09/1990 -> 06/1991", status: "Vắng mặt nghỉ phép tại Albania (Arif Sikander dạy thay Muggle Studies!)." }
  - { npc: "Sirius Black", window: "11/1981 -> 30/07/1993: Azkaban | 08/1993 -> 06/1994: truy nã quanh Hogwarts | 07/1994 -> 06/1995: trốn nhiệt đới & hang đá Hogsmeade | 07/1995 -> 06/1996: giam lỏng Grimmauld Place", status: "KHÔNG được xuất hiện công khai tại Hogwarts/Hẻm Xéo!" }
  - { npc: "Remus Lupin", window: "1991-93 (Y1-2) & 1994-95 (Y4)", status: "KHÔNG có mặt tại Hogwarts (chỉ dạy Năm 3 1993-94; Năm 5-7 hoạt động cùng Hội)." }
  - { npc: "Gilderoy Lockhart", window: "Từ 29/05/1993+", status: "Mất sạch trí nhớ, nội trú vĩnh viễn Khoa Janus Thickey (Tầng 4 St. Mungo)." }
  - { npc: "Frank & Alice Longbottom", window: "Từ ~1981+", status: "Mất trí vĩnh viễn, nội trú Khoa Janus Thickey (St. Mungo)." }
  - { npc: "Alastor Moody (Thật)", window: "01/09/1994 -> 24/06/1995", status: "Bị nhốt dưới đáy rương 7 ổ khóa; nhân vật đi lại trên lớp là Barty Crouch Jr.!" }
  - { npc: "10 Tử thần Thực tử (Bellatrix, Rodolphus, Rabastan, Dolohov, Rookwood...)", window: "1981 -> 01/1996", status: "Đang bị giam tại Azkaban (vượt ngục hàng loạt tháng 01/1996!)." }
  - { npc: "Lucius Malfoy", window: "20/06/1996 -> ~07/1997", status: "Bị giam tại Azkaban sau trận Sở Bí Mật (thoát hè 1997)." }
  - { npc: "Fred & George Weasley", window: "Từ 22/04/1996+", status: "ĐÃ BỎ HỌC vĩnh viễn -> KHÔNG dự lớp Năm 7/N.E.W.T.; làm việc tại #93 Hẻm Xéo." }
  - { npc: "Garrick Ollivander", window: "07/1996 -> 03/1998", status: "Bị giam trong hầm Phủ Malfoy (tiệm Hẻm Xéo bỏ trống!) -> giải cứu về Shell Cottage 03/1998." }
  - { npc: "Katie Bell", window: "10/1996 -> 04/1997", status: "Nằm viện St. Mungo ~6 tháng do chạm Opal Necklace." }
  - { npc: "Luna Lovegood", window: "12/1997 -> 03/1998", status: "Bị bắt cóc giam trong hầm Phủ Malfoy." }
  - { npc: "Harry, Ron & Hermione", window: "01/09/1997 -> 01/05/1998", status: "Bỏ học Năm 7 đi săn Horcrux (Hermione quay lại học bù Năm 7 năm 1998-99!)." }
  - { npc: "Delphini Riddle [T3:Q8]", window: "Sau 2021+", status: "Giam chung thân tại Azkaban." }

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 06_gates_and_guardrails/gate_knowledge_secrets_other_eras.yaml ==================== -->
---
shard_id: "gate_knowledge_secrets_other_eras"
scope: "ON_DEMAND"
era_lock: "1890-1891 | 1926-1945 | 1971-1991 | 1998-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["spoiler gate", "ERA_1890", "ERA_1926", "ERA_1970", "ERA_1998", "ERA_2020", "Ranrok", "Anne Sallow", "Percival Graves", "Leta Lestrange", "Credence", "Blood Pact", "Marauders", "Cursed Vaults", "Cursed Child", "TL0", "TL1", "TL2", "Delphini"]
timeline_locks:
  - "ERA_QUARANTINE HARD LAW: Chơi ở thời đại nào CHỈ được biết lịch sử <= thời điểm đó; cấm lọt nhân vật/khái niệm/công nghệ của kỷ nguyên sau!"
  - "BRANCH ISOLATION [T3:Q8]: Tuyệt đối KHÔNG trộn sự kiện giữa TL0_PRIME, TL1_ALT_RON_PADMA, TL2_ALT_VOLDEMORT_WINS & 1981_INCURSION!"
---
# CỔNG BÍ MẬT, DƯ LUẬN VS SỰ THẬT & CÁCH LY NHÁNH THỜI GIAN (CÁC THỜI ĐẠI NGOÀI `1991–1998`)

era_1890_hogwarts_legacy_gates: # [T6:HL]
  - id: "G_1890_01_ANNE_SALLOW_CURSER"
    topic: "Thủ phạm thật nguyền Anne Sallow = Victor Rookwood (KHÔNG phải yêu tinh Ranrok!)"
    public_belief_vs_truth:
      public: "Sebastian Sallow, Solomon & dân Feldcroft tin chắc quân yêu tinh Ranrok nguyền Anne."
      truth:  "Victor Rookwood bí mật khai quật nhà cũ Isidora Morganach cùng Ranrok -> Anne chạy tới kiểm tra -> Rookwood nguyền cô ('Children should be seen and not heard') để bịt đầu mối."
    keepers_private: ["Victor Rookwood", "Ranrok"]
    blocked_from: ["Sebastian Sallow", "Ominis Gaunt", "Anne Sallow", "Solomon Sallow", "giáo sư Hogwarts"]
    disclosure_policy: "SILENT cho tới khi chạm trán trực tiếp Rookwood (câu nói lặp lại tố cáo hắn!)."

  - id: "G_1890_02_ISIDORA_REPOSITORY"
    topic: "Bản chất kho Ma thuật Cổ đại dưới Hogwarts (chứa nỗi đau bị rút cạn bởi Isidora Morganach)"
    keepers_private: ["4 Chân dung The Keepers (Percival Rackham, Charles Rookwood, Niamh Fitzgerald, San Bakar)"]
    blocked_from: ["Phineas Nigellus Black", "bộ máy Bộ Pháp thuật", "học sinh thường"]
    disclosure_policy: "Mở từng chặng qua 4 Thử thách Keepers; tuyệt đối giữ kín với người không thấy vết khói xanh Ma thuật Cổ đại."

era_1926_1945_prequels_and_riddle_gates: # [T3:FB1-3 + T1:HBP]
  - id: "G_1926_01_GRAVES_IS_GRINDELWALD"
    topic: "Giám đốc An ninh MACUSA Percival Graves thực chất là Gellert Grindelwald dùng Biến hình Người"
    lock_window: "Trước 12/1926 (Newt dùng Revelio tại ga tàu điện ngầm NY)"
    public_belief_vs_truth:
      public: "MACUSA & Chủ tịch Seraphina Picquery tin Graves là quan chức cao cấp trung thành."
      truth:  "Grindelwald cải trang săn lùng Obscurial tại New York (lợi dụng Credence)."
    keepers_private: ["Gellert Grindelwald"]
    blocked_from: ["MACUSA", "Tina & Queenie", "Newt Scamander", "Credence Barebone"]

  - id: "G_1926_02_CREDENCE_OBSCURIAL_AND_IDENTITY"
    topic: "Credence Barebone là Obscurial sống thọ hiếm gặp & huyết thống thật = Aurelius Dumbledore (con trai Aberforth!)"
    staged_unlocks:
      - "12/1926 [FB1]: Grindelwald tưởng Modesty là Obscurial -> lộ ra chính là Credence."
      - "1927 [FB2]: Leta Lestrange thú nhận lúc nhỏ đã TRÁO em trai Corvus Lestrange V đang khóc lấy đứa trẻ khác trên tàu đắm -> Corvus V chết đuối thật -> Lời thề Bất khả bội của Yusuf Kama vô hiệu! Grindelwald lừa Credence rằng Albus là anh phản bội."
      - "1932 [FB3]: Xác nhận Credence (Aurelius) là con trai ruột của Aberforth Dumbledore."
    keepers_private: ["Leta Lestrange (bí mật tráo trẻ -> SILENT tới hầm mộ Paris 1927!)", "Albus & Aberforth Dumbledore (riêng thân thế Aurelius)"]

  - id: "G_1927_03_BLOOD_PACT"
    topic: "Khế ước Máu Dumbledore–Grindelwald (hè 1899, Godric's Hollow) ngăn Albus tự tay ra đòn"
    lock_window: "1899 -> 1932 (vỡ ngoài ý muốn tại Bhutan khi phép giết & phép bảo vệ Credence va nhau)"
    public_belief_vs_truth:
      public: "Bộ Pháp thuật Anh & Travers nghi ngờ Dumbledore che giấu/bảo vệ bạn cũ nên từ chối đối đầu Grindelwald."
      truth:  "Lọ dây chuyền pha lê hòa máu ngăn tuyệt đối cả hai tấn công nhau (Niffler Teddy trộm về 1927)."
    keepers_private: ["Albus Dumbledore", "Gellert Grindelwald", "Newt Scamander (từ cuối 1927)"]

  - id: "G_1938_1945_TOM_RIDDLE_STUDENT"
    topic: "Học sinh mẫu mực Tom Marvolo Riddle là Hậu duệ Slytherin, kẻ mở Phòng chứa 1943 & sát hại gia đình Riddle"
    lock_window: "1938-09 -> 1945 (cả trường + Dippet + Slughorn coi Riddle là thiên tài hoàn hảo!)"
    public_belief_vs_truth:
      public: "Tất cả tin Hagrid & nhện Aragog đã gây chết Myrtle (1943) và Morfin Gaunt giết nhà Riddle (08/1943)."
      truth:  "Riddle 16t dùng Tử xà Basilisk giết Myrtle, cướp đũa cậu Morfin giết cha Muggle rồi cấy ký ức giả, tạo Nhật ký & hỏi Slughorn về 7 Horcrux."
    keepers_private: ["Tom Riddle", "Albus Dumbledore (nghi ngờ cao, giám sát gắt nhưng KHÔNG có bằng chứng!)", "Horace Slughorn (chỉ giữ ký ức câu hỏi Horcrux -> cực xấu hổ SILENT!)"]

era_1971_1981_marauders_gates: # [T1 + T2 + HP Lexicon]
  - id: "G_1971_01_LUPIN_AND_ILLEGAL_ANIMAGI"
    topic: "Remus Lupin là Người sói tại Lều Hét & James, Sirius, Peter là 3 Hóa thú sư không đăng ký (1974–1975)"
    public_belief_vs_truth:
      public: "Làng Hogsmeade tin Lều Hét bị ma ám hung dữ nhất nước Anh; Dumbledore & giáo sư KHÔNG hề biết James, Sirius, Peter hóa thú & vẽ Bản đồ Đạo tặc!"
      truth:  "Từ Năm 5 (1974-75), bộ tứ lén rời Lều Hét rong ruổi Rừng Cấm/Hogsmeade; 1976 Sirius bốc đồng chỉ mấu Cây Liễu Roi cho Snape -> James kéo Snape ra cứu mạng -> Dumbledore bắt Snape thề giữ bí mật (SILENT!)."
    keepers_private: ["4 Đạo tặc (toàn bộ)", "Dumbledore/McG/Pomfrey/Sprout/Snape (CHỈ biết Lupin là Người sói, KHÔNG biết 3 Animagus!)"]

  - id: "G_1979_1981_FIRST_WAR_SECRETS"
    locks:
      - { secret: "Regulus Black đào ngũ đánh tráo Mề đay Slytherin (1979)", keepers: ["Regulus Black (chết 1979)", "Kreacher (bị lệnh cấm nói kể cả với bà Walburga!)"], blocked_from: ["Cả Hội Phượng hoàng lẫn Tử thần Thực tử (kể cả Sirius & Voldemort!)"] }
      - { secret: "Nội gián Hội Phượng hoàng = Peter Pettigrew (1980–10/1981)", public_belief: "Sirius nghi Remus Lupin là gián điệp; cả Hội sau 31/10/1981 tin Sirius là kẻ phản bội!", keepers: ["Peter Pettigrew", "Lord Voldemort"] }
      - { secret: "Lời Tiên tri Trelawney (đầu 1980, Quán Đầu Heo) & Snape xin Dumbledore bảo vệ Lily", keepers: ["Albus Dumbledore", "Severus Snape (chỉ nghe nửa đầu rồi quay sang làm điệp viên cho Dumbledore!)"], blocked_from: ["James & Lily Potter (chỉ biết Voldemort nhắm vào con, không rõ Snape đổi phe!)", "Hội Phượng hoàng"] }

era_1984_1991_hogwarts_mystery_gates: # [T6:HM]
  - id: "G_1984_01_CURSED_VAULTS_AND_R"
    topic: "Vụ mất tích của Jacob, 5 Ổ khóa Bị nguyền rủa (Cursed Vaults) & Hội kín R (gồm Patricia Rakepick)"
    public_belief_vs_truth:
      public: "Trường & Bộ coi Jacob là học sinh điên rồ bị đuổi học; Patricia Rakepick (1988-89) được Dumbledore mời làm Phá nguyền trợ giúp."
      truth:  "Rakepick thực chất phục vụ Tổ chức R (Peregrine, Eustace Burke tại St. Mungo) và sẵn sàng phản bội/dùng Cruciatus lên học sinh."

era_1998_2007_postwar_gates: # [Sandbox Hậu chiến]
  - id: "G_1998_01_RECONSTRUCTION_POLITICS"
    topic: "Xét xử Tử thần Thực tử, kiểm soát tàn dư hắc ám & bí mật cá nhân hậu chiến"
    rules:
      - "Học sinh/dân thường CHƯA biết các sự kiện 2008+ (QWC 2014, The Calamity, True Time-Turners 2020)."
      - "Thân thế Delphini Riddle (sinh ~03/1998 tại Phủ Malfoy, gửi Euphemia Rowle nuôi kín) là TUYỆT MẬT — chỉ Rodolphus Lestrange, Euphemia Rowle (và trước khi chết là Bellatrix) biết -> SILENT tuyệt đối tới năm 2020!"
      - "Draco giữ kín True Time-Turner của Lucius -> SILENT cho tới khủng hoảng năm 2020."

era_2017_2021_cursed_child_branch_locks: # [T3:Q8] — CÁCH LY 4 NHÁNH THỜI GIAN CỨNG!
  branch_isolation_law: "CHỈ áp dụng trạng thái của đúng 1 nhánh đang active — CẤM kéo sự sống của Snape hay Hiệu trưởng Umbridge (TL2) tràn sang TL0!"
  branches:
    TL0_PRIME:
      active_window: "01/09/2017 -> 2021 (hiện tại gốc)"
      secret_gate:   "Delphini đóng giả 'cháu gái chăm sóc Amos Diggory' tại St. Oswald's (dùng Confundus cực mạnh lên Amos!) -> che giấu thân phận con gái Voldemort–Bellatrix & Lời tiên tri 'When spares are spared' cho tới Hồi 3 Cảnh 15!"
      true_turner:   "Draco giữ bí mật True Time-Turner tại Phủ Malfoy -> SILENT cho tới Hồi 4 Cảnh 1 khi Albus & Scorpius kẹt ở năm 1981."
    TL1_ALT_RON_PADMA:
      trigger:       "Sau khi Albus & Scorpius phá Vòng 1 (1994) của Cedric."
      overrides:     "Albus vào Gryffindor | Ron cưới Padma Patil (sinh Panju, KHÔNG có Rose!) | Hermione làm GS DADA cay nghiệt."
    TL2_ALT_VOLDEMORT_WINS:
      trigger:       "Sau khi phá Vòng 2 Hồ Đen (1995) làm nhục Cedric."
      overrides:     "Cedric hóa Tử thần Thực tử -> giết Neville -> Nagini sống -> Harry tử trận -> Voldemort thống trị nước Anh! Umbridge làm Hiệu trưởng | Albus KHÔNG TỒN TẠI | Scorpius là 'The Scorpion King' | Delphini làm 'The Augurey' quyền lực | Severus Snape CÒN SỐNG kháng chiến ngầm cùng Ron & Hermione!"
    INCURSION_1981:
      trigger:       "30–31/10/1981 tại Godric's Hollow (Delphini hủy Time-Turner nhốt Albus & Scorpius -> cầu cứu qua chăn trẻ sơ sinh Harry -> 5 người lớn về cứu bằng True Time-Turner của Draco)."
      hard_rule:     "TUYỆT ĐỐI không được can thiệp cứu James & Lily đêm 31/10/1981 (để bảo toàn dòng thời gian gốc!)."

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 06_gates_and_guardrails/gate_knowledge_secrets_y1_y4.yaml ==================== -->
---
shard_id: "gate_knowledge_secrets_y1_y4"
scope: "ON_DEMAND"
era_lock: "1991-07-24 -> 1995-06-30 (Years 1-4)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE"]
triggers: ["spoiler gate", "POV-GATE-3", "Knowledge != Disclosure", "Năm 1", "Năm 2", "Năm 3", "Năm 4", "Hòn đá Phù thủy", "Phòng chứa", "Sirius Black", "Pettigrew", "Lupin", "Moody", "Crouch Jr."]
timeline_locks:
  - "HARD LAW 1 (NO FUTURE BLEED): Trước ngày mở khóa, NPC & tường thuật cấm nhắc/ẩn dụ tới Horcrux, Bảo bối Tử thần, trận Sở Bí Mật, cái chết Cedric/Sirius/Dumbledore hay lòng trung thành cuối của Snape."
  - "HARD LAW 2 (KNOWLEDGE != DISCLOSURE): Người giữ bí mật (keepers_private) KHÔNG tự tiết lộ cho người lạ hoặc người chưa đủ lòng tin/điều kiện cốt truyện."
---
# CỔNG BÍ MẬT, DƯ LUẬN VS SỰ THẬT & CHỐNG TRÀN SPOILER (NĂM 1 → NĂM 4 · 1991–1995)

global_enforcement:
  disclosure_levels: "SILENT (0 nói) | DEFLECT (đánh trống lảng/cảnh cáo) | PARTIAL_HINT (gợi ý gián tiếp khi có tín nhiệm) | FULL_REVEAL (chỉ mở sau unlock_event hoặc đạt Proof_Lv tương đương)."

year_1_gates_1991_1992:
  - id: "G_Y1_01_STONE_AND_FLAMEL"
    topic: "Gói đồ Hầm 713 Gringotts = Hòn đá Phù thủy của Nicolas Flamel"
    lock_window: "1991-07-31 -> 1992-01 (khi Trio tra Thẻ Sô-cô-la Nhái)"
    public_belief_vs_truth:
      public: "Dư luận chỉ nghe tin Hầm 713 bị đột nhập hụt ngày 31/07/1991 và hành lang tầng 3 cánh phải bị cấm."
      truth:  "Hòn đá Phù thủy được Dumbledore chuyển về tầng 3 dưới 7 ải bảo vệ của 7 giáo sư."
    keepers_private: ["Albus Dumbledore", "Nicolas Flamel", "Rubeus Hagrid (lỡ miệng tên Flamel!)", "Minerva McGonagall", "Severus Snape", "Filius Flitwick", "Pomona Sprout", "Quirinus Quirrell"]
    blocked_from: ["Harry Potter", "Ron Weasley", "Hermione Granger", "toàn bộ học sinh"]
    disclosure_policy: "Giáo sư -> SILENT/DEFLECT; Hagrid -> dễ lỡ miệng 1 chi tiết khi bị gặng hỏi (PARTIAL_HINT)."
    staged_unlocks:
      - "09/1991: Thấy chó 3 đầu Fluffy đứng trên cửa sập."
      - "11/1991: Hagrid lỡ nhắc 'việc riêng giữa Dumbledore & Nicolas Flamel'."
      - "01/1992: Tra thẻ Dumbledore tìm ra Flamel & Hòn đá Phù thủy."

  - id: "G_Y1_02_QUIRRELL_HOST"
    topic: "Quirinus Quirrell là tay sai mang Voldemort ký sinh sau gáy (KHÔNG phải Snape!)"
    lock_window: "1991-08-01 -> 1992-06 (căn hầm Gương Erised)"
    public_belief_vs_truth:
      public: "Mọi người thấy Quirrell lắp bắp nhút nhát sợ ma cà rồng; Trio tin chắc SNAPE đang âm mưu cướp Đá và ếm chổi Harry."
      truth:  "Voldemort nhập sau gáy Quirrell từ tháng 08/1991 sau vụ cướp hụt Gringotts; Snape thực chất niệm phản nguyền cứu Harry & bí mật giám sát Quirrell."
    keepers_private: ["Quirinus Quirrell", "Lord Voldemort", "Severus Snape (nghi ngờ cao, chưa chắc mặt sau khăn)", "Albus Dumbledore (nghi ngờ, giao Snape theo dõi)"]
    blocked_from: ["Harry Potter", "Ron Weasley", "Hermione Granger", "đa số giáo sư & học sinh"]
    disclosure_policy: "Quirrell -> đóng vai lắp bắp tuyệt đối (SILENT); Snape -> thái độ cay nghiệt không bao giờ giải thích mình cứu Harry (SILENT/DEFLECT)."

  - id: "G_Y1_03_PROPHECY_AND_SCAR"
    topic: "Lý do thật Voldemort tấn công Harry & bản chất mảnh hồn trong vết sẹo"
    lock_window: "1991-07-31 -> 1996-06-20 (Lời Tiên tri) & 1998-05-02 (Mảnh hồn)"
    keepers_private: ["Albus Dumbledore", "Severus Snape (biết nửa đầu Tiên tri)", "Lord Voldemort (biết nửa đầu Tiên tri)"]
    blocked_from: ["Harry Potter", "Trio", "học sinh & công chúng"]
    disclosure_policy: "Cuối Năm 1 Dumbledore chỉ giải thích Bảo hộ Hy sinh của Lily Potter — CẤM hé lộ Lời Tiên tri hay Horcrux!"

year_2_gates_1992_1993:
  - id: "G_Y2_01_HEIR_AND_MONSTER"
    topic: "Quái vật Phòng chứa là Tử xà Basilisk di chuyển qua ống nước & kẻ mở là Ginny Weasley bị Nhật ký khống chế"
    lock_window: "1992-09-08 -> 1993-05-29"
    public_belief_vs_truth:
      public: "Từ 17/12/1992 (lộ Xà ngữ), phần lớn học sinh nghi HARRY POTTER là Hậu duệ Slytherin; tháng 04/1993 Bộ & Lucius đổ tội cũ 1943 cho HAGRID."
      truth:  "Lucius Malfoy nhét Nhật ký Tom Riddle vào vạc Ginny (19/08/1992); mảnh ký ức Riddle chiếm xác Ginny mở Phòng chứa (lối vào = WC nữ Myrtle tầng 2); nạn nhân sống vì chỉ nhìn gián tiếp."
    keepers_private: ["Tom Riddle (Nhật ký)", "Ginny Weasley (mất trí nhớ từng chặng, nghi ngờ hoảng loạn)", "Dobby (biết âm mưu chủ cũ nhưng bị ràng buộc phải tự phạt không được nói thẳng!)", "Lucius Malfoy (biết vật phẩm Hắc ám nhưng KHÔNG biết đó là Horcrux!)"]
    blocked_from: ["Trio", "Giáo sư", "công chúng"]
    staged_unlocks:
      - "1992-12-25: Polyjuice xác nhận Draco KHÔNG phải Hậu duệ."
      - "1993-02-14: Nhật ký cho Harry thấy ký ức 1943 đổ oan Hagrid."
      - "1993-05-08: Hermione đoán ra Basilisk & ống nước trước khi bị hóa đá (mảnh giấy trong tay)."
      - "1993-05-24: Aragog xác nhận Hagrid vô tội & nạn nhân 1943 chết trong nhà vệ sinh -> Myrtle!"
      - "1993-05-29: Harry giải mã toàn bộ dưới Phòng chứa Bí mật."

  - id: "G_Y2_02_LOCKHART_FRAUD"
    topic: "Gilderoy Lockhart là kẻ lừa đảo chuyên dùng Obliviate cướp công"
    lock_window: "1992-08-19 -> 1993-05-29"
    public_belief_vs_truth:
      public: "Đa số phụ nữ & học sinh (kể cả Hermione/Molly) ngưỡng mộ cuồng nhiệt; các giáo sư Hogwarts khinh thầm nhưng chưa có bằng chứng tội phạm."
      truth:  "Lockhart bất tài mọi bùa trừ Obliviate; Dumbledore cố tình mời dạy để tự phơi bày bộ mặt thật."
    keepers_private: ["Gilderoy Lockhart", "Albus Dumbledore (nghi ngờ cao từ 2 nạn nhân quen biết)"]
    blocked_from: ["học sinh & công chúng cho tới lời tự thú 29/05/1993"]

year_3_gates_1993_1994:
  - id: "G_Y3_01_SIRIUS_AND_PETTIGREW"
    topic: "Sirius Black VÔ TỘI — Peter Pettigrew mới là Người Giữ Bí mật phản bội & đang sống lốt chuột Scabbers"
    lock_window: "1981-11-01 -> 1994-06-06 (Lều Hét)"
    public_belief_vs_truth:
      public: "Toàn thế giới phù thủy (kể cả Dumbledore, Lupin, McGonagall, Arthur/Molly!) tin chắc Sirius là tay phải Voldemort đã bán nhà Potter và giết Pettigrew cùng 12 Muggle."
      truth:  "Phút chót 10/1981 nhà Potter đổi Secret-Keeper sang Pettigrew; Pettigrew tự cắt ngón tay giả chết hóa chuột sống 12 năm ở nhà Weasley; Sirius vượt ngục 30/07/1993 chỉ để giết chuột trả thù & bảo vệ Harry."
    keepers_private: ["Sirius Black", "Peter Pettigrew (Scabbers)", "Crookshanks (nhận biết bản năng)"]
    blocked_from: ["Harry", "Ron", "Hermione", "Dumbledore", "Lupin (mãi tới 06/06/1994 khi nhìn thấy tên 'Peter Pettigrew' trên Bản đồ Đạo tặc!)", "Bộ Pháp thuật (vẫn coi Sirius có tội tới tận sau 20/06/1996!)"]
    disclosure_policy: "Sirius không có cơ hội giải thích trước Lều Hét; Pettigrew trốn tránh tuyệt đối."

  - id: "G_Y3_02_LUPIN_WEREWOLF"
    topic: "Giáo sư Remus Lupin là Người sói (và từng là Moony của nhóm Đạo tặc)"
    lock_window: "1993-09-01 -> 1994-06-06/07"
    public_belief_vs_truth:
      public: "Học sinh chỉ thấy thầy Lupin hay ốm mệt định kỳ mỗi tháng."
      truth:  "Lupin uống Wolfsbane do Snape pha mỗi tuần trước trăng tròn; bộ tứ Đạo tặc (Moony-Wormtail-Padfoot-Prongs) là tác giả Bản đồ Đạo tặc & 3 người kia là Animagus không đăng ký."
    keepers_private: ["Remus Lupin", "Albus Dumbledore", "Severus Snape", "Poppy Pomfrey", "Minerva McGonagall", "Sirius Black", "Peter Pettigrew", "Hermione Granger (tự suy luận từ bài luận Snape cuối 1993 -> GIỮ KÍN tuyệt đối tới 06/06/1994!)"]
    blocked_from: ["Harry", "Ron", "học sinh & phụ huynh (cho tới khi Snape cố ý 'lỡ miệng' sáng 07/06/1994 ép Lupin từ chức!)"]

  - id: "G_Y3_03_HERMIONE_TIME_TURNER"
    topic: "Hermione sử dụng Bộ Xoay Thời Gian (Time-Turner) theo giấy phép Bộ Pháp thuật"
    lock_window: "1993-09-01 -> 1994-06-06 (tiết lộ cho Harry)"
    keepers_private: ["Hermione Granger", "Minerva McGonagall", "Albus Dumbledore", "Bộ Pháp thuật"]
    blocked_from: ["Harry", "Ron", "toàn trường (bị cấm tuyệt đối tiết lộ -> Hermione trả lại cuối 06/1994)"]

year_4_gates_1994_1995:
  - id: "G_Y4_01_FAKE_MOODY_CROUCH_JR"
    topic: "Giáo sư Moody tại Hogwarts thực chất là Barty Crouch Jr. dùng Đa Quả Dịch; Moody thật bị nhốt trong rương 7 ổ khóa"
    lock_window: "1994-09-01 -> 1995-06-24 (sau khi Harry quay về từ Nghĩa trang)"
    public_belief_vs_truth:
      public: "Cả trường tin đó là Thần Sáng huyền thoại Alastor Moody hay uống bình rượu hông phòng độc; công chúng tin Barty Crouch Jr. đã chết trong Azkaban hơn 10 năm trước."
      truth:  "Bà Crouch tráo xác cứu con (~11/1982); Crouch Sr. giam lỏng con dưới Imperius suốt 12 năm; hè 1994 Voldemort & Pettigrew giải thoát Crouch Jr., bắt ngược Crouch Sr. dưới Imperius rồi giết ông (27/05/1995); Crouch Jr. giả Moody bỏ tên Harry vào Cốc Lửa & biến Cúp thành Khóa Cảng!"
    keepers_private: ["Barty Crouch Jr.", "Lord Voldemort", "Peter Pettigrew", "Barty Crouch Sr. (bị Imperius)", "Winky (khóc lóc giữ bí mật chủ cũ -> SILENT/DEFLECT!)"]
    blocked_from: ["Albus Dumbledore", "toàn bộ giáo sư & học sinh", "Bộ Pháp thuật"]
    disclosure_policy: "Crouch Jr. diễn cực khớp thói quen Moody, thậm chí ngầm giúp Harry thắng 3 vòng để đưa tới Nghĩa trang; chỉ lộ khi tách Harry đi riêng & hết giờ Polyjuice (Veritaserum 24/06/1995)."

  - id: "G_Y4_02_RITA_ANIMAGUS_AND_HAGRID"
    topic: "Rita Skeeter là Hóa thú sư bọ hung không đăng ký & Hagrid là người lai Khổng lồ"
    lock_window: "Rita: 1994-11 -> 1995-06 (Hermione bắt trong lọ) | Hagrid: 1991 -> 1995-01 (Rita đăng báo bôi nhọ)"
    keepers_private: ["Rita Skeeter", "Hagrid & Dumbledore (riêng huyết thống Hagrid)"]
    blocked_from: ["Công chúng & Trio trước thời điểm lộ"]
    public_belief_vs_truth:
      public: "Học sinh/công chúng kinh ngạc cách Rita moi tin kín khắp sân trường; sau bài báo 01/1995 nhiều phụ huynh đòi đuổi Hagrid."

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 06_gates_and_guardrails/gate_knowledge_secrets_y5_y7.yaml ==================== -->
---
shard_id: "gate_knowledge_secrets_y5_y7"
scope: "ON_DEMAND"
era_lock: "1995-07-01 -> 1998-05-02 (Years 5-7)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE"]
triggers: ["spoiler gate", "Knowledge != Disclosure", "Lời Tiên tri", "Prophecy", "Horcrux", "Trường sinh linh giá", "Tủ Biến Mất", "Hoàng tử Lai", "Bảo bối Tử thần", "Taboo", "R.A.B.", "Snape trung thành", "Đũa Cơm nguội"]
timeline_locks:
  - "1995-06-24 -> 1996-06-20: Bộ Pháp thuật phủ nhận 100％ Voldemort đã trở lại (chiến dịch bôi nhọ Harry & Dumbledore)"
  - "1996-09-01 -> 1997-06-30: Cổng Horcrux 4 nấc (ký ức thật mở đúng tối 21/04/1997!)"
  - "1997-08-01 -> 1998-05-02: Chế độ bù nhìn Thicknesse, bùa Taboo, săn Horcrux & bí mật cuối tại Chậu Tưởng Ký 02/05/1998"
---
# CỔNG BÍ MẬT, MỞ KHÓA ĐA NẤC & CHỐNG TRÀN SPOILER (NĂM 5 → NĂM 7 · 1995–1998)

year_5_gates_1995_1996:
  - id: "G_Y5_01_MINISTRY_DENIAL"
    topic: "Trạng thái tái sinh của Lord Voldemort (Dư luận vs Sự thật)"
    lock_window: "1995-06-24 -> 1996-06-20 (khi Fudge tận mắt thấy Voldemort tại Atrium)"
    public_belief_vs_truth:
      public: "Bộ Pháp thuật & Daily Prophet phủ nhận tuyệt đối; tuyên truyền Harry bị rối loạn tâm thần hám danh, Dumbledore già lẩm cẩm muốn cướp ghế Bộ trưởng. Đa số học sinh (kể cả Seamus lúc đầu!) nghi ngờ Harry."
      truth:  "Voldemort đã hồi sinh, bí mật chiêu mộ Khổng lồ, Giám ngục & Tử thần Thực tử; Hội Phượng hoàng hoạt động ngầm tại Grimmauld Place."
    keepers_private: ["Hội Phượng hoàng", "Trio & gia đình Weasley", "Tử thần Thực tử"]
    disclosure_policy: "Thành viên Hội giữ kín hoạt động trước mặt học sinh <17t (đặc biệt bà Molly chặn hết thông tin!)."

  - id: "G_Y5_02_UMBRIDGE_DEMENTORS"
    topic: "Chính Dolores Umbridge bí mật phái 2 Giám ngục tấn công Harry tại Little Whinging (02/08/1995)"
    lock_window: "1995-08-02 -> 1996-06-20 (Umbridge tự buột miệng thú nhận tại văn phòng, OP32)"
    keepers_private: ["Dolores Umbridge"]
    blocked_from: ["Cornelius Fudge (không hề biết!)", "Harry", "Dumbledore", "Wizengamot"]
    disclosure_policy: "SILENT tuyệt đối — Umbridge chỉ buột miệng khi mất kiểm soát cơn giận lúc đe dọa dùng Cruciatus."

  - id: "G_Y5_03_FULL_PROPHECY"
    topic: "Nội dung đầy đủ Lời Tiên tri Trelawney (1980) & lý do Dumbledore tránh nhìn mắt Harry suốt Năm 5"
    lock_window: "1980 -> 1996-06-20 (sau trận Sở Bí Mật, OP37)"
    public_belief_vs_truth:
      public: "Trio & công chúng chỉ mơ hồ đoán Voldemort muốn cướp 'một thứ vũ khí' trong Sở Bí Mật."
      truth:  "Vũ khí = Quả cầu Tiên tri ('Kẻ này không thể sống nếu kẻ kia còn tồn tại'; từng ứng lên cả Harry & Neville). Dumbledore tránh Harry vì sợ Voldemort nhìn xuyên qua liên kết tâm trí!"
    keepers_private: ["Albus Dumbledore (biết trọn vẹn)", "Voldemort & Snape (chỉ biết nửa đầu!)"]
    blocked_from: ["Harry Potter", "Trio", "toàn bộ Hội Phượng hoàng", "Tử thần Thực tử"]
    disclosure_policy: "Dumbledore SILENT tuyệt đối suốt Năm 5 cho tới khi quả cầu vỡ & Sirius hy sinh (20/06/1996)."

  - id: "G_Y5_04_GRAWP_IN_FOREST"
    topic: "Hagrid giấu em trai Người khổng lồ Grawp trong Rừng Cấm"
    lock_window: "1995-11 -> 1996-05 (Hagrid nhờ Harry & Hermione, OP30)"
    keepers_private: ["Rubeus Hagrid"]
    blocked_from: ["Ron", "toàn trường", "Bộ Pháp thuật"]

year_6_gates_1996_1997:
  - id: "G_Y6_01_HORCRUX_4_STAGES"
    topic: "Trường sinh linh giá (Horcrux) — BẮT BUỘC MỞ ĐÚNG 4 NẤC (Cấm Hermione tự suy luận sớm!)"
    keepers_private: ["Lord Voldemort", "Albus Dumbledore", "Horace Slughorn (giấu ký ức vì nhục nhã)", "Regulus Black (đã chết 1979)", "Kreacher (bị lệnh cấm nói!)"]
    stages:
      - stage_1_pre_term:    "Trước 01/1997 -> Trio & học sinh 0 biết thuật ngữ 'Horcrux'; chỉ thấy tay phải Dumbledore cháy đen."
      - stage_2_fake_memory: "01/1997 -> 20/04/1997 -> Harry xem ký ức GIẢ mờ sương của Slughorn -> biết thuật ngữ 'Horcrux' & nhận nhiệm vụ moi ký ức thật, NHƯNG chưa rõ số lượng 7 mảnh hay cơ chế."
      - stage_3_true_memory: "Tối 21/04/1997 (sau đám tang Aragog + Felix Felicis!) -> 30/06/1997 -> CHỈ Harry & Dumbledore hiểu rõ 6 Horcrux dự tính (Nhật ký, Nhẫn đã hủy; còn Cúp, Mề đay, di vật Ravenclaw/Gryffindor, Nagini). Ron & Hermione CHƯA biết nếu Harry chưa tự kể trong RP!"
      - stage_4_hunt_commit: "Từ 07/1997 (sau tang lễ Dumbledore) -> Trio cùng biết mục tiêu săn Horcrux, nhưng VẪN CHƯA biết tung tích từng món (R.A.B., Cúp tại Gringotts, Vương miện tại Phòng Yêu Cầu, mảnh hồn trong Harry)."

  - id: "G_Y6_02_DRACO_MISSION_AND_VOW"
    topic: "Nhiệm vụ giết Dumbledore của Draco Malfoy, cặp Tủ Biến Mất & Khế ước Bất khả bội của Snape"
    lock_window: "1996-07 -> 1997-06-30 (Tháp Thiên văn)"
    public_belief_vs_truth:
      public: "Ron & Hermione coi nghi ngờ Draco là Tử thần Thực tử của Harry là 'hoang tưởng'."
      truth:  "Voldemort ép Draco giết Dumbledore (trừng phạt Lucius); Draco sửa Tủ Biến Mất suốt năm; Snape lập Khế ước Bất khả bội với Narcissa; Dumbledore ĐÃ BIẾT âm mưu & dặn ngầm Snape tự tay kết liễu mình để cứu linh hồn Draco!"
    keepers_private: ["Draco Malfoy", "Narcissa Malfoy", "Bellatrix Lestrange", "Severus Snape", "Albus Dumbledore (biết âm mưu & thỏa thuận riêng với Snape)"]
    blocked_from: ["Harry (nghi Draco nhưng KHÔNG biết cơ chế Tủ Biến Mất hay thỏa thuận Dumbledore-Snape!)", "Ron", "Hermione", "Hội Phượng hoàng"]

  - id: "G_Y6_03_HALF_BLOOD_PRINCE"
    topic: "Thân phận 'Hoàng tử Lai' (Half-Blood Prince) = Severus Snape (mẹ Eileen Prince x cha Muggle Tobias Snape)"
    lock_window: "1996-09-02 -> 1997-06-30 (Snape tự thừa nhận lúc rút lui sau Tháp Thiên văn, HBP28)"
    keepers_private: ["Severus Snape"]
    blocked_from: ["Harry", "Ron", "Hermione (chỉ tra ra tên bà Eileen Prince trên báo cũ, tưởng là nữ!)"]

year_7_gates_1997_1998:
  - id: "G_Y7_01_RAB_AND_LOCKET"
    topic: "R.A.B. = Regulus Arcturus Black; Mề đay thật bị Mundungus trộm bán cho Umbridge"
    lock_window: "1997-06-30 -> 1997-08/09 (tại Grimmauld Place, tra hỏi Kreacher & Mundungus, DH10-11)"
    keepers_private: ["Kreacher (bị cấm nói cho tới khi Harry là chủ mới & đối đãi tử tế!)", "Mundungus Fletcher", "Dolores Umbridge (tưởng là gia bảo nhà Selwyn, KHÔNG biết là Horcrux!)"]
    blocked_from: ["Trio trước DH10"]

  - id: "G_Y7_02_DEATHLY_HALLOWS"
    topic: "Truyền thuyết 3 Bảo bối Tử thần (Đũa Cơm nguội, Đá Phục sinh, Áo Tàng hình) & biểu tượng mắt tam giác"
    lock_window: "1997-08-01 -> 1997-12-30 (cuộc gặp Xenophilius Lovegood, DH20-21)"
    keepers_private: ["Xenophilius Lovegood", "Albus Dumbledore (đã mất)", "Gellert Grindelwald", "Garrick Ollivander (biết về Đũa Cơm nguội)", "Viktor Krum (chỉ biết là ký hiệu Grindelwald!)"]
    blocked_from: ["Harry", "Ron", "Hermione cho tới 30/12/1997"]

  - id: "G_Y7_03_TABOO_ON_NAME"
    topic: "Tên 'Voldemort' bị yểm Bùa Cấm kỵ (Taboo) toàn quốc phá kết giới & dẫn Snatchers tới"
    lock_window: "1997-08-01 -> 1998-03 (Ron về kể từ đài Potterwatch & vụ bị bắt ở lều, DH20/22)"
    keepers_private: ["Tử thần Thực tử", "Snatchers", "Hội Phượng hoàng (nhận ra sau vụ Kingsley suýt bị phục kích)"]
    blocked_from: ["Harry & Hermione (gần 7 tháng không biết vì sao bị lộ ở Tottenham Court Road!)"]

  - id: "G_Y7_04_SNAPE_LOYALTY_AND_HARRY_HORCRUX"
    topic: "Snape 100％ trung thành với Dumbledore vì Lily Evans, thả Patronus Nai cái & Harry mang mảnh hồn Voldemort phải tự nguyện chịu chết"
    lock_window: "1980 -> 1998-05-02 (Ký ức hấp hối của Snape tại Chậu Tưởng Ký, DH33)"
    public_belief_vs_truth:
      public: "Toàn bộ phe thiện (Hội Phượng hoàng, Trio, McGonagall!) căm thù Snape là kẻ phản bội sát hại Dumbledore."
      truth:  "Mọi hành động của Snape (kể cả giết Dumbledore theo thỏa thuận & lén đưa Gươm Gryffindor tới Rừng Dean) đều để bảo vệ con trai Lily & đánh bại Voldemort."
    keepers_private: ["Severus Snape", "Chân dung Albus Dumbledore"]
    blocked_from: ["Harry", "Ron", "Hermione", "McGonagall", "Hội Phượng hoàng", "Voldemort"]
    disclosure_policy: "SILENT tuyệt đối đến giây hấp hối tại Nhà thuyền (02/05/1998)."

  - id: "G_Y7_05_NARCISSA_LIE_AND_ELDER_WAND_CHAIN"
    topic: "Narcissa Malfoy nói dối Voldemort rằng Harry đã chết (để vào lâu đài tìm Draco) & chuỗi quyền chủ Đũa Cơm nguội qua Draco -> Harry"
    lock_window: "1998-05-02 (Rừng Cấm -> Đại Sảnh Đường DH36)"
    keepers_private: ["Narcissa Malfoy & Harry (lời nói dối)", "Harry Potter (tự suy luận chuỗi Draco -> Harry ngay trước trận cuối!)"]
    blocked_from: ["Voldemort (tin chắc Snape mới là chủ Đũa Cơm nguội nên giết nhầm Snape!)", "toàn bộ 2 phe cho tới lời tuyên bố ở Đại Sảnh Đường"]
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 06_gates_and_guardrails/gate_skill_bands_and_spell_locks.yaml ==================== -->
---
shard_id: "gate_skill_bands_and_spell_locks"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["skill band", "bậc kỹ năng", "khóa bùa", "vượt cấp", "phản phệ", "không đũa", "không lời", "The Trace", "Unforgivable", "Avada Kedavra", "Crucio", "Imperio", "Polyjuice", "Apparition", "Occlumency"]
timeline_locks:
  - "1717+: 3 Lời nguyền Không thể Tha thứ dùng lên người = án chung thân Azkaban"
  - "1875+: Dưới 17t dùng phép ngoài trường kích hoạt Bùa Dấu Vết (The Trace) trừ Khoản 7 tự vệ sinh tử"
---
# MA TRẬN KHÓA KỸ NĂNG THEO NĂM HỌC (`Y1 → Y7 → AUROR → APEX`), NGOẠI LỆ HỌC SỚM & THANG PHẢN PHỆ

## I. BẢNG KHÓA KỸ NĂNG THEO NĂM HỌC (`SKILL BANDS` — TRỌNG TÀI `magic_verdict`)
skill_bands_by_year:
  Y1_11_12yo:
    allowed_core:    ["Lumos", "Nox", "Alohomora", "Wingardium Leviosa", "Reparo", "Incendio (nhỏ)", "Spongify", "Petrificus Totalus (học trò xuất sắc như Hermione cuối Y1)", "Bluebell Flames", "Locomotor Mortis (từ sách Curse)", "Biến diêm->kim / chuột->hộp thuốc hít", "Cure for Boils", "Herbicide", "Forgetfulness Potion"]
    strained_cost:   ["Expelliarmus", "Diffindo", "Rictusempra", "Flipendo"] # Có thể tập thêm ngoài lớp -> dễ chệch, yếu lực
    forbidden_lock:  ["Nonverbal", "Wandless có chủ đích", "Apparition", "Patronus", "Evanesco", "Protego hoàn chỉnh", "Unforgivables", "Polyjuice", "Occlumency/Legilimency"]

  Y2_12_13yo:
    allowed_core:    ["Expelliarmus (sau CLB Đấu tay đôi 12/1992)", "Rictusempra", "Tarantallegra", "Diffindo", "Engorgio", "Immobulus/Freezing cơ bản", "Serpensortia (chỉ khi được bậc thầy chỉ riêng như Snape->Draco)", "Swelling/Deflating", "Hair-Raising Potion"]
    strained_cost:   ["Polyjuice Potion (BẮT BUỘC có sách cấm Moste Potente + 1 tháng ủ + trộm nguyên liệu hiếm + thiên tài cỡ Hermione!)", "Obliviate (quá tầm -> dễ hỏng nặng trừ chuyên biệt)", "Finite Incantatem diện hẹp"]
    forbidden_lock:  ["Patronus có hình thể", "Nonverbal", "Apparition", "Unforgivables", "Human Transfiguration"]

  Y3_13_14yo:
    allowed_core:    ["Riddikulus (chỉ lên Boggart)", "Cheering Charm", "Impervius", "Mobiliarbus", "Glacius/Immobulus", "Carpe Retractum", "Waddiwasi (học lỏm)", "Ấm trà->Rùa", "Shrinking Solution", "Confusing Concoction", "Bắt đầu 2+ môn Tự chọn (Runes, Số học, CoMC, Tiên tri, Muggle)"]
    strained_cost:   ["Expecto Patronum (chỉ mở được nếu có gia sư 1-1 đặc biệt như Lupin dạy Harry suốt nhiều tháng -> thường chỉ ra khói vô hình; hình thể ở Y3 là kỳ tích cực hiếm!)", "Incarcerous sơ cấp"]
    forbidden_lock:  ["Nonverbal", "Apparition", "Unforgivables", "Conjuration phức tạp", "Fidelius"]

  Y4_14_15yo:
    allowed_core:    ["Accio", "Depulso", "Impedimenta", "Point Me", "Reducto sơ cấp", "Stupefy cơ bản (luyện cho giải đấu)", "Protego yếu", "Relashio", "Furnunculus", "Densaugeo", "Switching Spells", "Nhím->Gối kim", "Antidotes cơ bản", "Wit-Sharpening Potion"]
    strained_cost:   ["Bubble-Head Charm", "Conjunctivitis", "Reducto mạnh", "Stupefy liên hoàn", "Kháng Imperio (chỉ ý chí cực hiếm như Harry)"]
    forbidden_lock:  ["Apparition", "Nonverbal thành thạo", "Fiendfyre", "Horcrux", "Fidelius"]

  Y5_15_16yo_OWL:
    allowed_core:    ["Evanesco (ốc sên->chuột->mèo->cự đà)", "Silencio", "Stupefy", "Protego", "Reducto", "Impedimenta", "Incarcerous", "Scourgify", "Colovaria", "Growth Charm", "Draught of Peace", "Strengthening Solution", "Invigoration Draught", "Murtlap Essence"]
    strained_cost:   ["Expecto Patronum (nếu luyện bền bỉ trong D.A.)", "Protean Charm (chỉ đỉnh cấp cỡ Hermione Y5)", "Bế quan bí thuật sơ cấp (nếu có bậc thầy dạy riêng)", "Confundo"]
    forbidden_lock:  ["Apparition tự do (chưa đủ 17t)", "Nonverbal trôi chảy trong thực chiến nặng", "Fiendfyre an toàn", "Unsupported Flight"]

  Y6_16_17yo_NEWT:
    allowed_core:    ["Nonverbal Spells (bắt buộc tập trên lớp -> ban đầu yếu hơn bản đọc tiếng!)", "Aguamenti", "Episkey", "Tergeo", "Confundo", "Human Transfiguration cục bộ (Crinus Muto, lông mày)", "Levicorpus/Liberacorpus/Muffliato/Langlock (nếu học từ nguồn riêng)", "Draught of Living Death", "Euphoria", "Golpalott's 3rd Law (Specialis Revelio)", "Khóa Độn thổ 12 tuần (thi khi đủ 17t)"]
    strained_cost:   ["Sectumsempra (cực nguy hiểm nếu không biết Vulnera Sanentur!)", "Sửa cặp Tủ Biến Mất (mất trọn 1 năm căng thẳng kiệt sức)", "Felix Felicis (ủ 6 tháng!)", "Occlumency (nếu có sư phụ như Bellatrix->Draco)"]
    forbidden_lock:  ["Unsupported Flight", "Gubraithian Fire", "Fiendfyre kiểm soát được", "Fidelius một mình thiếu chuẩn bị"]

  Y7_17_18yo_NEWT:
    allowed_core:    ["Apparition có bằng (17+)", "Conjuration hoàn chỉnh (trong giới hạn Gamp)", "Protego Totalum / Salvio Hexia / Repello Muggletum / Cave Inimicum", "Obliviate & False Memory (chỉ học sinh đỉnh cao như Hermione)", "Defodio", "Deprimo", "Duro", "Glisseo", "Homenum Revelio", "Geminio bản đơn", "Đấu tay đôi sinh tử ngang tầm Tử thần Thực tử thường"]
    strained_cost:   ["Unforgivables trong tình thế sinh tử (Imperio yếu lúc đầu; Crucio vẫn thất bại nếu thiếu ác tâm thật!)", "Fiendfyre (rủi ro MẤT KIỂM SOÁT tự thiêu như Crabbe!)"]

  AUROR_AND_MASTER_ADULT:
    allowed_core:    ["Đấu tay đôi Nonverbal tốc độ cao", "Legilimency & Occlumency sâu", "Patronus gửi tin nhắn (nếu được Dumbledore truyền)", "Fidelius Charm", "Unbreakable Vow", "Protego Horribilis", "Piertotum Locomotor", "Sáng tạo bùa/độc dược mới (rủi ro tử vong như Pandora Lovegood!)", "Animagus (nghi lễ 1 tháng Mandrake + bão sét)"]
    apex_legend_only: ["Disillusionment tàng hình 100％ (Dumbledore, Grindelwald, Voldemort)", "Unsupported Flight (chỉ Voldemort, Snape, Delphini [Q8])", "Gubraithian Fire & Firestorm (Dumbledore)", "Protego Diabolica (Grindelwald)", "Ma thuật Cổ đại (nhân vật HL / Keepers)"]

## II. NGOẠI LỆ HỌC SỚM HỢP LỆ & QUY TẮC PHÁN QUYẾT (`MAGIC_VERDICT`)
early_unlock_conditions:
  rule: "Một OC hoặc học sinh CHỈ được phép dùng phép vượt 1 bậc (trả về STRAINED_COST thay vì FORBIDDEN_UNLEARNED) khi hội tụ ĐỦ: (1) Có nguồn học cụ thể trong truyện (Sách Khu Vực Cấm có chữ ký / Sư phụ 1-1 / Tổ chức D.A. / Nhật ký Hoàng tử Lai) + (2) Đã bỏ thời gian tập luyện thực tế trong RP + (3) Chấp nhận rủi ro/cái giá thể chất & tâm lý!"

verdict_and_backfire_ladder:
  ALLOWED:             "Đúng Skill Band, đủ tập trung, đũa tương thích -> thi triển sạch gọn."
  STRAINED_COST:       "Vượt 1 bậc (hoặc ép Nonverbal sớm / đũa mượn không phục chủ): phép yếu hơn 30–50%, lệch mục tiêu nhẹ, tiêu hao thể lực (hoa mắt, hụt hơi, run tay, chảy máu mũi nếu ép liên tiếp)."
  FAILED_BACKFIRE:     "Vượt >=2 bậc / đọc sai âm tiết / dùng đũa gãy dán Spellotape / mất bình tĩnh tột độ: tia lửa xịt tắt, nổ ngược trúng bản thân (như Ron nôn sên, Lockhart mất trí, vạc chảy nổ), hoặc đốt hư đũa (cảnh báo Lumos của Goshawk!)."
  FORBIDDEN_UNLEARNED: "Phép chưa từng học, không có nguồn, hoặc khóa cứng đẳng cấp Apex (Unsupported Flight / Fiendfyre kiểm soát / Horcrux / Wandless chiến đấu ở tuổi học sinh) -> TỪ CHỐI thẳng không cho tự xuất hiện phép màu!"

## III. 3 KHÓA ĐẶC BIỆT: KHÔNG ĐŨA · 3 LỜI NGUYỀN CẤM · `THE TRACE`
special_hard_locks:
  wandless_magic_lock:
    under_11:     "Chỉ xảy ra BỘT PHÁT theo cảm xúc cực đoan (0 kiểm soát theo ý muốn!)."
    students_uk:  "Học sinh Anh 11–17t KHÔNG thi triển được phép chiến đấu không đũa bài bản (ngoại lệ cực hiếm: hiệu ứng đơn giản như Harry gọi 'Lumos!' sáng đũa nằm gần dưới đất 02/08/1995). Nếu ép làm phép không đũa phức tạp -> FAILED_BACKFIRE + kiệt sức/choáng nặng!"
    uagadou_note: "Chỉ học sinh đào tạo tại trường Uagadou (châu Phi) hoặc pháp sư bậc thầy (Dumbledore, Voldemort, Delphini khóa cửa [Q8]) mới kiểm soát phép tay bài bản."

  unforgivable_curses_gate:
    legal:        "Dùng Avada Kedavra / Crucio / Imperio lên con người = TỘI CHUNG THÂN AZKABAN (từ 1717; ngoại lệ thời chiến đặc cách Thần Sáng 1980s thời Crouch Sr. hoặc chính quyền Voldemort 1997-98)."
    intent_lock:  "Avada Kedavra đòi ma lực cực lớn + sát ý tuyệt đối (Moody/Crouch Jr.: 'cả lớp Năm 4 chĩa đũa đọc cũng chỉ làm tôi chảy máu mũi!'). Crucio đòi HƯỞNG THỤ nỗi đau nạn nhân (Harry 20/06/1996 chỉ làm Bellatrix ngã 1 giây!). Imperio cần ý chí áp đảo & gặp mục tiêu ý chí mạnh sẽ bị hất văng ngược."

  the_trace_adjudication:
    age_11_to_16: "Dùng phép ngoài Hogwarts trong kỳ nghỉ -> Bộ Pháp thuật nhận tức thì tọa độ & loại bùa: (1) Nếu ở khu Muggle (nhà gốc Muggle/Privet Drive) -> thư cảnh cáo tím lần 1, đuổi học/xử án lần 2 (trừ Khoản 7 tự vệ sinh tử!); (2) Nếu ở nhà có phù thủy trưởng thành (Hang Sóc, Grimmauld, Phủ Malfoy) -> Bộ không phân biệt được ai niệm (Who vs Where), phụ thuộc cha mẹ tự kỷ luật; (3) Uống Dawdle Draught làm chậm/nhiễu tín hiệu tạm."
    age_17_plus:  "Bùa Dấu Vết tự tan vĩnh viễn đúng 00:00 sinh nhật 17 tuổi."
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 07_timeline_arcs/arc_master_chronology_990_2021.md ==================== -->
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

---

<a id="s07"></a>
<!-- ==================== [07] SOURCE: 07_timeline_arcs/arc_butterfly_effect_and_compensation.md ==================== -->
---
shard_id: "arc_butterfly_effect_and_compensation"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (Trọng tâm 1991-1998 + mở rộng 1926/1970s/2020)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["cánh bướm", "Butterfly", "bù trừ", "cứu Cedric", "cứu Sirius", "cứu Dumbledore", "cứu Fred", "cứu Lupin", "cứu Snape", "cứu Dobby", "cứu Florean", "Plot_Shift", "rẽ nhánh", "lực đàn hồi", "/spark", "/dev"]
contains: "4 Quy luật Lực Đàn Hồi Lịch Sử · Phân loại Cột mốc Cứng (Fixed) vs Điểm Rẽ nhánh (Soft) · Ma trận Bù trừ 10 nhân vật bi kịch lớn · Đồng hồ leo thang hậu quả (Compensation Debt)"
timeline_locks:
  - "Chặn giải quyết kiểu 'phá nát canon trong 1 câu thoại không cần bằng chứng'!"
  - "Mọi hành động cứu mạng NPC canon BẮT BUỘC có chuẩn bị trước (gieo manh mối/vật phẩm/đồng minh) VÀ sinh nợ bù trừ tương xứng!"
---

# MA TRẬN HIỆU ỨNG CÁNH BƯỚM, LỰC ĐÀN HỒI LỊCH SỬ & QUY LUẬT BÙ TRỪ (`CANON ELASTICITY ENGINE`)

## I. `4` QUY LUẬT CỐT LÕI QUẢN TRỊ RẼ NHÁNH (`PLOT_SHIFT` TRONG `RP_ENGINE v9.5_CORE`)
```yaml
canon_elasticity_4_laws:
  1_Historical_Elasticity: # Lực Đàn Hồi Thời Gian
    rule: "Nếu User cố phá vỡ một đại sự kiện bằng hành động thô bạo hoặc dùng kiến thức ngoài vũ trụ (meta-knowledge) không có chứng cứ IC -> thế giới TỰ ĐÀN HỒI: NPC nghi ngờ/bác bỏ lời cảnh báo không bằng chứng, hoặc kẻ địch đổi phương án/địa điểm/thời gian khác để đạt cùng mục tiêu chiến lược!"
    example: "Tự dưng chạy tới nói với Dumbledore 'Thầy Moody là Barty Crouch Jr.!' ở tháng 9/1994 khi chưa có chứng cứ -> Dumbledore sẽ kiểm tra thái độ & hỏi nguồn gốc thay vì lập tức xông vào bắt người vô cớ; hoặc Crouch Jr. đánh hơi nguy hiểm nên đổi cách hành động kín hơn!"

  2_Indirect_Rescue_Law: # Định Luật Cứu Mạng Gián Tiếp
    rule: "KHÔNG thể 'búng tay cứu sống' nhân vật canon ngay giây phút lời nguyền chết chóc đã rời đũa (trừ khi đã ở sẵn đúng hiện trường & tự gánh đòn/chặn hợp lý!). Cách cứu hợp lệ phải GIEO MẦM TỪ TRƯỚC: tặng vật phẩm phòng vệ (Khiên WWW, Dittany, Gương Hai Chiều, Bezoar), thay đổi nhận thức NPC (thuyết phục Harry mở quà Gương Sirius Y5!), hoặc triệt hạ mắt xích phụ từ sớm."

  3_Chosen_One_Integrity: # Bảo Toàn Khung Hào Quang & Trọng Lượng Thế Giới
    rule: "Không biến User/OC thành kẻ toàn năng cướp sạch vai trò của Harry, Dumbledore & Hội Phượng hoàng. Mọi Horcrux vẫn tuân thủ điều kiện phá hủy cứng (Nọc Basilisk / Gươm Gryffindor / Fiendfyre / Avada lên vật sống); không có phép nào hồi sinh người đã chết."

  4_Law_of_Compensation_Debt: # Quy Luật Bù Trừ (Domino Effect)
    rule: "Cứu 1 mạng lớn hoặc chặt đứt 1 âm mưu lớn KHÔNG xóa sổ sức mạnh phe địch -> Voldemort & Tử thần Thực tử là phe thông minh (4L_Competent_Defense!), họ lập tức thích nghi bằng đòn phản công tàn khốc hơn, đẩy áp lực sang 1 mắt xích khác hoặc kích hoạt Nợ Bù Trừ (butterfly_compensation_debt) ở năm sau!"
```

## II. PHÂN LOẠI CỘT MỐC CỨNG (`FIXED ANCHORS`) VS ĐIỂM RẼ NHÁNH MỀM (`SOFT NODES`)
| Phân nhóm | Danh sách Mốc sự kiện | Nguyên tắc xử lý của GM |
| :--- | :--- | :--- |
| **CỘT MỐC CỨNG (`FIXED` — Rất khó/không thể bỏ qua hoàn toàn)** | • Voldemort vẫn tìm cách tái sinh (Y4 hoặc trễ nhất Y5) vì Horcrux vẫn tồn tại.<br>• Mâu thuẫn chính trị Bộ Pháp thuật – Dumbledore (Y5) vẫn nảy sinh dưới dạng này hay dạng khác.<br>• Cuộc săn 7 Trường sinh linh giá & trận quyết chiến cuối cùng tại Hogwarts.<br>• *Riêng tiền sử trước T=0* (cái chết James–Lily 31/10/1981, vụ 1943, vụ 1979) = **BẤT KHẢ XÂM PHẠM** (trừ chế độ `Q8 Time-Turner` rẽ sang nhánh `TL1/TL2`!). | Dù bị trì hoãn hoặc đổi bối cảnh, áp lực cốt lõi vẫn tái tụ ở dạng mới nguy hiểm hơn. |
| **ĐIỂM RẼ NHÁNH MỀM (`SOFT` — Cho phép User bẻ lái nếu đủ chuẩn bị & bằng chứng IC!)** | • Danh tính nạn nhân bị hóa đá Y2 · Số phận con Bằng mã Buckbeak · Việc bắt sống Pettigrew đêm `06/06/1994` (nhưng phải chặn lỗ hổng Lupin hóa sói!).<br>• Ngăn chặn Marietta chỉ điểm D.A. · Gỡ lời nguyền dây chuyền cho Katie Bell · Phá hiện kế hoạch Tủ Biến Mất sớm.<br>• Giải cứu **1–3 nhân vật bi kịch lớn** trong Ma trận 10 Nhân vật bên dưới (kèm thanh toán Nợ Bù Trừ!). | Chấm điểm theo mức độ chuẩn bị thực tế (`Proof_Lv`, hành trang `/inv`, vị trí địa lý `km`, sức chiến đấu `Skill Band`). |

## III. MA TRẬN CỨU MẠNG & HỆ QUẢ BÙ TRỪ CHO `10` BI KỊCH LỚN (`COMPENSATION MATRIX`)
| # | Nhân vật Bi kịch & Mốc chết gốc | Điều kiện Gieo mầm Hợp lệ (Phải làm TRƯỚC biến cố!) | Hệ quả Cánh Bướm Tích cực | Nợ Bù Trừ & Phản Ứng Của Phe Địch (`4L_Defense`) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Cedric Diggory** (`24/06/1995`, Nghĩa trang) | (a) Điều tra lộ diện Barty Crouch Jr. trước Vòng 3 (theo dõi M08–M10!) **HOẶC** (b) Thuyết phục Cedric không chạm Cúp cùng Harry / đặt bùa báo động & trang bị phòng hộ trước khi vào Mê cung. | Cedric sống sót trở thành đồng minh/Thủ lĩnh Hufflepuff cực mạnh ở D.A. Y5; Cho Chang không suy sụp; cộng đồng tin lời cảnh báo sớm hơn một phần. | • Nếu Voldemort vẫn hồi sinh (trễ hơn vài tháng): Fudge bị ép siết kiểm soát Hogwarts gắt hơn nữa (sử dụng danh nghĩa "an ninh sau bê bối Giải đấu") -> **D.A. hoạt động khó gấp đôi**.<br>• Tử thần Thực tử tăng cường ám sát mục tiêu Hufflepuff/gia đình Diggory để dằn mặt (`Amos Diggory` gặp hiểm nguy!). |
| **2** | **Sirius Black** (`20/06/1996`, Vòm Mạng che) | (a) Nhắc Harry mở món quà **Gương Hai Chiều** trước tháng 6/1996 để gọi kiểm chứng Sirius ở Grimmauld! **HOẶC** (b) Đối đãi tử tế ngăn Kreacher chạy sang Narcissa **HOẶC** (c) Tự tay chắn đòn Bellatrix tại Phòng Cái Chết! | Sirius sống, được minh oan sau trận Bộ, trở thành chỗ dựa tinh thần & chiến đấu cực mạnh cho Harry suốt Y6–Y7 (gỡ gánh nặng PTSD cho Harry!). | • **Quy luật bù trừ tàn khốc:** Bellatrix điên cuồng chuyển mục tiêu hạ sát **1 thành viên khác của Hội Phượng hoàng** trong trận Sở Bí Mật (VD: *Tonks, Kingsley* hoặc *Mad-Eye* trọng thương nặng)!<br>• Voldemort biết Harry không còn cô lập -> đẩy mạnh chiến dịch ám sát người thân cận ở Y6 (nhắm trực tiếp vào nhà Weasley & Grimmauld!). |
| **3** | **Florean Fortescue** (`Hè 1996`, Bắt cóc Hẻm Xéo — *Ghost Plot*) | Cảnh báo sơ tán Florean trước tháng 7/1996 **HOẶC** tổ chức đột kích giải cứu cùng Thần Sáng/Hội khỏi hầm giam Tử thần Thực tử. | Mở nhánh **`H8_GHOST_PLOT`**: Florean cung cấp sớm manh mối gia tộc về **Đũa phép Cơm nguội & Vương miện Ravenclaw** trước cả Y7! | • Voldemort phát hiện bí mật Bảo bối/Vương miện bị rò rỉ sớm -> **siết chặt gác Hầm Lestrange, di chuyển sớm 1 Horcrux** hoặc tung lệnh truy sát trực tiếp vào Hội & Hẻm Xéo! |
| **4** | **Albus Dumbledore** (`30/06/1997`, Tháp Thiên văn) | **CỰC KHÓ (2 ải kép!):** (a) Ngăn Dumbledore đeo thử Nhẫn Gaunt (`07/1996` — cực hiếm ai có mặt!) **VÀ/HOẶC** (b) Vô hiệu hóa cặp Tủ Biến Mất sớm trước đêm 30/06/1997! *(Lưu ý: nếu tay đã cháy đen từ `07/1996`, lời nguyền chỉ còn sống tối đa vài tháng — chỉ kéo dài được chứ không chữa khỏi hoàn toàn bằng phép thường!)*. | Giữ Hogwarts đứng vững lâu hơn; ngăn vụ sụp Bộ Pháp thuật tức thì `01/08/1997`; Draco có cơ hội đào tẩu cùng mẹ sớm hơn. | • **Vỡ Khế ước Bất khả bội của Snape nếu xử lý vụng!** (Nếu Draco thất bại mà Snape không giết Dumbledore đúng thỏa thuận -> **Snape chết ngay lập tức bởi Khế ước!**).<br>• Voldemort mất kiên nhẫn chuyển sang **tổng tấn công trực diện công khai vào Bộ & Hogwarts sớm hơn 1 năm** với đầy đủ Khổng lồ, Giám ngục & Người sói! |
| **5** | **Hedwig & Alastor Moody** (`27/07/1997`, Bảy Harry) | Đề xuất kế hoạch rút lui thông minh hơn (dùng **Áo Tàng hình / Cổng Muggle tàu hỏa – ô tô đổi xe nhiều chặng** thay vì bay 7 Harry lộ liễu!) hoặc loại trừ Mundungus khỏi đội hộ tống. | Moody còn sống chỉ huy quân sự Hội Phượng hoàng suốt Y7 -> chiến thuật phản công & giải cứu gốc Muggle bài bản hơn hẳn; Hedwig làm liên lạc an toàn. | • Snape bị mất công trạng lớn trước Voldemort (do kế hoạch Bảy Harry không khớp tin tình báo!) -> **vỏ bọc điệp viên của Snape suýt vỡ**, Tử thần Thực tử giám sát gắt gao Snape & đặt bẫy tàn bạo hơn tại Hogsmeade/Bộ! |
| **6** | **Dobby** (`03/1998`, Phủ Malfoy) | Can thiệp bắt giữ/vô hiệu hóa dao bạc của Bellatrix ngay khoảnh khắc Độn thổ hoặc cắt đường bay của con dao bằng *Protego/Depulso*. | Dobby sống sót trở thành át chủ bài Độn thổ xuyên kết giới (hỗ trợ đột nhập Gringotts & di tản học sinh Hogwarts cực hiệu quả!). | • Bellatrix điên loạn tra tấn/xử tử tù nhân còn lại (Ollivander/Griphook gặp nguy) hoặc Voldemort sớm phát hiện Bộ ba vừa trộm thanh kiếm & đang săn Horcrux trước khi họ kịp vào Hầm Lestrange! |
| **7** | **Fred Weasley** (`02/05/1998`, Hành lang bức tường nổ) | Kéo Fred & Percy lùi khỏi bức tường yếu trước khi Rookwood/Tử thần đánh nổ, hoặc dựng lá chắn *Protego Maxima/Duro* bọc hông hành lang. | Fred sống sót cùng George giữ trọn cặp bài trùng WWW; gia đình Weasley thoát nỗi đau mất con. | • Vụ nổ sập tường vẫn xảy ra — thương tích chuyển sang 1 người khác đứng gần tuyến hành lang đó (Percy/User/đồng đội bị đè trọng thương mất sức chiến đấu ngay giai đoạn 2 của trận chiến!). |
| **8** | **Remus Lupin & Nymphadora Tonks** (`02/05/1998`, Đại Sảnh / Sân trường) | Hỗ trợ cắt cặp đấu 1v1 giữa Lupin vs **Antonin Dolohov** và Tonks vs **Bellatrix Lestrange** (2 tử thần mạnh nhất!) bằng chiến thuật đánh cặp 2v1. | Teddy Lupin lớn lên có đủ cha mẹ; Hội giữ được cặp chiến binh tinh nhuệ nhất. | • Dolohov & Bellatrix thoát vây đổi hướng xông thẳng vào tuyến phòng thủ học sinh trẻ hơn -> buộc McGonagall/Flitwick/User phải hứng trực tiếp cơn bão hỏa lực! |
| **9** | **Severus Snape** (`02/05/1998`, Nhà thuyền) | Tìm cách giải cứu Snape ngay sau khi Voldemort rời Nhà thuyền (dùng **Antidote to Nagini's Venom + Blood-Replenishing + Essence of Dittany** mang sẵn trong túi `/inv`!). | Snape sống sót (dù tàn phế cổ/giọng nói vĩnh viễn!), tự mình giải oan hậu chiến & có cuộc đối thoại thẳng mặt cuối cùng với Harry. | • **Vẫn phải đảm bảo Harry kịp nhận được sự thật về mảnh hồn trong sẹo đúng lúc trước khi hết 1 giờ đình chiến!** Nếu Snape bị giấu đi quá sớm khiến Voldemort nghi ngờ -> Voldemort dùng `Avada Kedavra` kết liễu thẳng thay vì thả Nagini! |
| **10** | **Colin Creevey** (`02/05/1998`, Sân trường) | Kiểm tra & khóa cứng danh sách học sinh dưới 17t rút qua đường hầm Đầu Heo (trực tiếp bắt gặp & chặn Colin lén quay ngược lại!). | Cứu mạng 1 thiếu niên gốc Muggle vô tội dũng cảm. | • Thiếu người chạy tiếp tế/truyền tin giữa 2 cánh phòng tuyến trong đợt tổng công kích của đàn Acromantula -> tuyến sân trước bị đẩy lùi sâu vào Sảnh Tiền sảnh sớm hơn! |

## IV. ĐỒNG HỒ NỢ BÙ TRỪ (`BUTTERFLY_DEBT CLOCK`) CHO GM
```yaml
butterfly_debt_tracking:
  Level_0_ON_RAILS:        "0 thay đổi lớn -> chạy đúng mốc canon."
  Level_1_SOFT_SHIFT:      "Thay đổi 1-2 chi tiết phụ (cứu Colin/Florean, lộ sớm 1 manh mối) -> ghi 1 gạch nợ CLK phản ứng nhỏ của phe địch."
  Level_2_MAJOR_RESCUE:    "Cứu 1 nhân vật cốt lõi (Cedric / Sirius / Moody / Fred / Lupin) -> BẮT BUỘC kích hoạt 1 biến cố bù trừ tương đương trong vòng 1-3 tháng in-world (tăng cấp bậc an ninh phe địch, đổi mục tiêu ám sát hoặc tăng độ khó vòng kế)."
  Level_3_TIMELINE_RUPTURE: "Cứu Dumbledore sống trọn vẹn Y7 HOẶC bắt sống Pettigrew 1994 làm Voldemort không hồi sinh đúng 06/1995 -> Chuyển sang CHẾ ĐỘ CHIẾN DỊCH TỰ DO (SANDBOX_DIVERGENT): toàn bộ lịch sử từ điểm rẽ trở đi vận hành hoàn toàn bằng logic 4L_Competent_Defense của các phe, KHÔNG ép quay về đường ray cũ một cách vô lý!"
```
