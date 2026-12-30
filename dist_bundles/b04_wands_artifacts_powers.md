# BUNDLE: B04 (`b04_wands_artifacts_powers.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B04-4A67B1
# BUNDLE_TRIGGERS: đũa phép, Wandlore, Ollivander, gỗ đũa, lõi đũa, đổi chủ, Bảo bối Tử thần, Horcrux, Pensieve, Bản đồ Đạo tặc, Dark Arts, Dark Detectors, 29 quyền năng, du hành thời gian, Time-Turner
# INCLUDED_SHARDS: 7/7 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `03_systems/sys_wand_character_registry.yaml` | đũa của, thông số đũa, inch, Ollivander, đũa song sinh, tước đũa | BẢNG TRA CỨU THÔNG SỐ ĐŨA PHÉP CỦA 36+ NHÂN VẬT CHUẨN CANON · keys: character_wands · 33 mục | `~2,851` |
| [`02`](#s02) | `03_systems/sys_wand_tiers_and_oc_forging.yaml` | tạo đũa, rèn đũa, độ hiếm gỗ, độ hiếm lõi, OC, Ollivander, /lulu | BẢNG PHÂN HẠNG 5 BẬC ĐỘ HIẾM GẮN XUẤT XỨ XƯỞNG (MAKER ORIGIN) & LUẬT CHỐNG MARY-SUE CHO OC · keys: maker_origin_fence, rarity_tiers_5, oc_wand_forging_guidelines | `~994` |
| [`03`](#s03) | `03_systems/sys_wandlore_allegiance_makers.md` | đũa phép, Wandlore, Ollivander, Gregorovitch, lõi đũa, gỗ đũa, đổi chủ, độ dẻo, gãy đũa, Spellotape, Đũa Cơm nguội | I. 3 LÕI TỐI CAO OLLIVANDER (SUPREME CORES) & LÕI QUỐC TẾ \| II. ĐẶC TÍNH 34 LOẠI GỖ ĐŨA PHÉP (Nhận biết cây đạt chuẩn: có Bowtruckle làm tổ!) \| III. CHIỀU DÀI · ĐỘ DẺO · LUẬT ĐỔI CHỦ · HƯ HỎNG & NGHỆ NHÂN QUỐC TẾ | `~3,508` |
| [`04`](#s04) | `03_systems/sys_artifacts_hallows_horcruxes.md` | Bảo bối Tử thần, Deathly Hallows, Đũa Cơm nguội, Đá Phục sinh, Áo khoác Tàng hình, Horcrux, Trường sinh linh giá, Pensieve, Bản đồ Đạo tặc, Marauder's Map, Gương Erised, Gương hai chiều, Cốc Lửa… | I. 3 BẢO BỐI TỬ THẦN (THE DEATHLY HALLOWS — KÝ HIỆU Δ · \| · ○) \| II. BẢNG ĐẦY ĐỦ 7 TRƯỜNG SINH LINH GIÁ CỦA VOLDEMORT (HORCRUXES) \| III. 16 CỔ VẬT & THIẾT BỊ HUYỀN THOẠI CHỦ CHỐT | `~4,310` |
| [`05`](#s05) | `03_systems/sys_dark_arts_and_detectors.md` | Dark Arts, Nghệ thuật Hắc ám, Dark Detectors, Sneakoscope, Secrecy Sensor, Probity Probe, Foe-Glass, Opal Necklace, Hand of Glory, Poisonous Candle, Peruvian Instant Darkness, Herpo the Foul… | I. PHÂN TẦNG DARK ARTS & LỊCH SỬ CÁC PHÙ THỦY HẮC ÁM CỔ – CẬN ĐẠI \| II. BỘ THIẾT BỊ DÒ HẮC ÁM & AN NINH (DARK DETECTORS — CHUẨN HP LEXICON) \| III. DANH MỤC CỔ VẬT HẮC ÁM & CHỢ ĐEN (BORGIN & BURKES / KNOCKTURN ALLEY) | `~3,462` |
| [`06`](#s06) | `03_systems/sys_powers_tech_admissions.md` | *(dùng triggers của bundle)* | III. XUNG ĐỘT CÔNG NGHỆ ĐIỆN & CƠ CHẾ TUYỂN SINH HOGWARTS \| YAML: magic_vs_muggle_tech, hogwarts_admissions_and_hatstall | `~2,542` |
| [`07`](#s07) | `03_systems/sys_time_travel_dual_rules.md` | Time-Turner, Bộ Xoay Thời Gian, du hành thời gian, Eloise Mintumble, Saul Croaker, Hour-Reversal, Theodore Nott, dòng thời gian rẽ nhánh, Tiên tri, Prophecy | QUY LUẬT KÉP DU HÀNH THỜI GIAN (DUAL CANON) & HỆ THỐNG TIÊN TRI \| YAML: framework_A_core_and_pottermore, framework_B_cursed_child_2020, divination_and_prophecy_mechanics | `~1,208` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 03_systems/sys_wand_character_registry.yaml ==================== -->
---
shard_id: "sys_wand_character_registry"
scope: "ON_DEMAND"
era_lock: "1000s-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS"]
triggers: ["đũa của", "thông số đũa", "inch", "Ollivander", "đũa song sinh", "tước đũa"]
---
# BẢNG TRA CỨU THÔNG SỐ ĐŨA PHÉP CỦA 36+ NHÂN VẬT CHUẨN CANON
# (Tách rõ thông số từ Sách [T1] vs Pottermore [T2] vs Đạo cụ Phim [T4])

character_wands:
  - { owner: "Harry Potter", wood: "Holly (Nhựa ruồi)", core: "Phoenix feather (Fawkes)", len: "11\"", flex: "Nice and supple", maker: "Ollivander", note: "Song sinh đũa Voldemort; gãy tại Godric's Hollow (12/1997); sửa lại bằng Elder Wand (05/1998)." }
  - { owner: "Lord Voldemort", wood: "Yew (Thanh tùng)", core: "Phoenix feather (Fawkes)", len: "13½\"", flex: "Chưa rõ", maker: "Ollivander", note: "Song sinh đũa Harry; tạo Priori Incantatem (24/06/1995)." }
  - { owner: "Hermione Granger", wood: "Vine (Nho)", core: "Dragon heartstring", len: "10¾\" [T2/T4]", flex: "Chưa rõ", maker: "Ollivander", note: "Sách gốc không nêu chiều dài; bị tịch thu tại Phủ Malfoy (03/1998) -> dùng miễn cưỡng đũa Bellatrix." }
  - { owner: "Ron Weasley (#1)", wood: "Ash (Tần bì) [T2]", core: "Unicorn hair", len: "12\" [T2]", flex: "Chưa rõ", maker: "Ollivander", note: "Đũa cũ của Charlie -> gãy nát vào Cây Liễu Roi (01/09/1992), dán Spellotape phản phệ cả Năm 2." }
  - { owner: "Ron Weasley (#2)", wood: "Willow (Liễu)", core: "Unicorn hair", len: "14\"", flex: "Chưa rõ", maker: "Ollivander", note: "Mua bằng giải 700G hè 1993; bị bọn Snatchers tịch thu (03/1998)." }
  - { owner: "Ron Weasley (#3) / Peter Pettigrew (#2)", wood: "Chestnut (Hạt dẻ)", core: "Dragon heartstring", len: "9¼\"", flex: "Brittle (giòn)", maker: "Ollivander (bị ép 1996)", note: "Ron tước đoạt từ Pettigrew tại Phủ Malfoy (03/1998) & dùng suốt trận cuối." }
  - { owner: "Draco Malfoy", wood: "Hawthorn (Táo gai)", core: "Unicorn hair", len: "10\"", flex: "Reasonably springy", maker: "Ollivander", note: "Harry giật tay không tại Phủ Malfoy (03/1998) -> đổi lòng trung thành sang Harry (kèm quyền Đũa Cơm nguội!)." }
  - { owner: "Albus Dumbledore (Elder Wand)", wood: "Elder (Cơm nguội)", core: "Thestral tail hair", len: "15\" [T2]", flex: "Unyielding", maker: "Antioch Peverell / Thần Chết", note: "Đoạt từ Grindelwald 1945 -> Draco 30/06/1997 -> Harry 03/1998 -> trả về mộ Dumbledore [T1]." }
  - { owner: "Minerva McGonagall", wood: "Fir (Linh sam)", core: "Dragon heartstring", len: "9½\" [T2]", flex: "Stiff", maker: "Ollivander (~1947)", note: "Xuất sắc cho Biến hình." }
  - { owner: "Rubeus Hagrid", wood: "Oak (Sồi)", core: "Chưa công bố", len: "16\"", flex: "Rather bendy", maker: "Ollivander", note: "Bị bẻ đôi khi đuổi học 1943 -> giấu các mảnh trong chiếc ô hồng." }
  - { owner: "James Potter", wood: "Mahogany (Dái ngựa)", core: "Chưa công bố", len: "11\"", flex: "Pliable", maker: "Ollivander", note: "Xuất sắc cho Biến hình." }
  - { owner: "Lily Potter (Evans)", wood: "Willow (Liễu)", core: "Chưa công bố", len: "10¼\"", flex: "Swishy", maker: "Ollivander", note: "Tuyệt vời cho môn Bùa chú." }
  - { owner: "Bellatrix Lestrange", wood: "Walnut (Óc chó)", core: "Dragon heartstring", len: "12¾\"", flex: "Unyielding", maker: "Ollivander", note: "Bị cướp tại Phủ Malfoy 1998; Hermione dùng bị kháng cự nặng." }
  - { owner: "Lucius Malfoy", wood: "Elm (Cây Du)", core: "Dragon heartstring", len: "18\" [T4]", flex: "Unyielding [T4]", maker: "Ollivander", note: "Giấu trong gậy đầu rắn; Voldemort mượn -> bị đũa Harry tự phóng lửa vàng phá nát (27/07/1997)." }
  - { owner: "Neville Longbottom (#1 & #2)", wood: "#1: Đũa cha Frank | #2: Cherry (Anh đào)", core: "#2: Unicorn hair", len: "#2: 13\" [T2/T4]", flex: "Chưa rõ", maker: "Ollivander", note: "#1 gãy tại Sở Bí Mật (20/06/1996); #2 là 1 trong những cây cuối Ollivander bán trước khi bị bắt cóc." }
  - { owner: "Cedric Diggory", wood: "Ash (Tần bì)", core: "Unicorn hair", len: "12¼\"", flex: "Pleasantly springy", maker: "Ollivander", note: "Kiểm tra tại lễ Cân Đũa phép 11/1994." }
  - { owner: "Fleur Delacour", wood: "Rosewood (Cẩm lai)", core: "Veela hair (bà ngoại)", len: "9½\"", flex: "Inflexible / Rigid", maker: "Nghệ nhân Pháp", note: "Kiểm tra phun bó rượu vang tại lễ Cân Đũa 11/1994." }
  - { owner: "Viktor Krum", wood: "Hornbeam (Gỗ Trăn)", core: "Dragon heartstring", len: "10¼\"", flex: "Quite rigid (dày hơn thường)", maker: "Mykew Gregorovitch", note: "Phun bầy chim tại lễ Cân Đũa 11/1994." }
  - { owner: "Remus Lupin", wood: "Cypress (Trắc bách diệp)", core: "Unicorn hair", len: "10¼\" [T2]", flex: "Pliable [T2]", maker: "Ollivander", note: "Gỗ Bách gắn định mệnh hy sinh anh dũng." }
  - { owner: "Horace Slughorn", wood: "Cedar (Tuyết tùng)", core: "Dragon heartstring", len: "10¼\" [T2]", flex: "Fairly flexible [T2]", maker: "Ollivander", note: "Tinh tường & khó bị lừa." }
  - { owner: "Quirinus Quirrell", wood: "Alder (Sơn dương)", core: "Unicorn hair", len: "9\" [T2]", flex: "Bendy [T2]", maker: "Ollivander", note: "Gỗ Sơn dương thích người hiền lành (trước khi gặp Voldemort)." }
  - { owner: "Gilderoy Lockhart", wood: "Cherry (Anh đào)", core: "Dragon heartstring", len: "9\" [T2]", flex: "Slightly bendy [T2]", maker: "Ollivander", note: "Lỡ cướp đũa gãy của Ron bắn Obliviate -> tự xóa sạch trí nhớ 1993." }
  - { owner: "Dolores Umbridge", wood: "Birch (Bạch dương)", core: "Dragon heartstring", len: "8\" (cực ngắn)", flex: "Chưa rõ", maker: "Ollivander", note: "Biểu thị khuyết thiếu chiều sâu đạo đức; bị móng Nhân mã giẫm gãy 1996." }
  - { owner: "Mary Cattermole", wood: "Cherry (Anh đào)", core: "Unicorn hair", len: "8¾\"", flex: "Chưa rõ", maker: "Ollivander", note: "Bị Ủy ban Đăng ký Gốc Muggle tịch thu 09/1997." }
  - { owner: "Ginny Weasley", wood: "Yew (Thanh tùng) [T2]", core: "Chưa công bố", len: "Chưa công bố", flex: "Chưa rõ", maker: "Ollivander", note: "Nổi tiếng mạnh với Bat-Bogey Hex & Reducto." }
  - { owner: "Garrick Ollivander", wood: "Hornbeam (Gỗ Trăn) [T2]", core: "Dragon heartstring [T2]", len: "12¾\" [T2]", flex: "Slightly bendy [T2]", maker: "Tự chế", note: "Gỗ của người mang 1 đam mê duy nhất (Wandlore)." }
  - { owner: "Silvanus Kettleburn", wood: "Chestnut (Hạt dẻ)", core: "Phoenix feather", len: "11½\" [T2]", flex: "Whippy [T2]", maker: "Ollivander", note: "Cựu GS Chăm sóc Sinh vật Huyền bí." }
  - { owner: "Celestina Warbeck", wood: "Larch (Thông rụng lá)", core: "Phoenix feather", len: "10½\" [T2]", flex: "Flexible [T2]", maker: "Ollivander", note: "Nữ danh ca Giọng Ca Vàng." }
  - { owner: "Sir Cadogan", wood: "Blackthorn (Sơn tra) [T2]", core: "Troll whisker [T2]", len: "9\" [T2]", flex: "Combustible", maker: "Cổ", note: "Hiệp sĩ Bàn tròn; lõi cổ râu Troll." }
  - { owner: "Salazar Slytherin", wood: "Snakewood (Gỗ Rắn)", core: "Basilisk horn", len: "Chưa công bố", flex: "Chưa rõ", maker: "Tự chế", note: "Truyền sang Isolt Sayre -> bị Gormlaith lệnh ngủ đông 1635 -> chôn tại Ilvermorny mọc thành cây dược liệu." }
  - { owner: "Merlin", wood: "English Oak (tương truyền)", core: "Chưa công bố", len: "Chưa công bố", flex: "Chưa rõ", maker: "Cổ", note: "Chưa từng tìm thấy mộ để kiểm chứng." }
  - { owner: "Severus Snape · Sirius Black · Luna Lovegood (#2)", wood: "Chưa công bố trong sách gốc", core: "Chưa công bố", len: "Chưa công bố", flex: "Chưa rõ", maker: "Ollivander", note: "Ollivander chế đũa #2 tặng Luna tại Shell Cottage (1998); Snape/Sirius chỉ có thiết kế ngoại hình bản phim [T4]." }
  - { owner: "Blackthorn Wand (Harry dùng tạm 1998)", wood: "Blackthorn (Sơn tra)", core: "Chưa rõ", len: "10\"", flex: "Chưa rõ", maker: "Chưa rõ", note: "Ron cướp từ tên Snatcher đưa Harry -> kháng cự yếu vì không phục chủ." }

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 03_systems/sys_wand_tiers_and_oc_forging.yaml ==================== -->
---
shard_id: "sys_wand_tiers_and_oc_forging"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["tạo đũa", "rèn đũa", "độ hiếm gỗ", "độ hiếm lõi", "OC", "Ollivander", "/lulu"]
---
# BẢNG PHÂN HẠNG 5 BẬC ĐỘ HIẾM GẮN XUẤT XỨ XƯỞNG (`MAKER ORIGIN`) & LUẬT CHỐNG MARY-SUE CHO OC

maker_origin_fence:
  rule: "Giữ chuẩn canon khi tạo OC: Nếu mua tại tiệm Ollivander (Hẻm Xéo, Anh) -> BẮT BUỘC dùng 1 trong 3 Lõi Tối Cao (Phượng hoàng / Sợi tim Rồng / Lông Kỳ lân). Các lõi bản địa khác CHỈ hợp lệ nếu OC có gốc gác, du học hoặc đặt xưởng nước ngoài tương ứng!"

rarity_tiers_5:
  Tier_1_Unique_Rarest:
    cores: "Basilisk Horn [Độc bản - Slytherin, CẤM cho OC thường] | Phoenix Feather [Ollivander - cực hiếm, tự chủ cao]."
    woods: "Elder [Cơm nguội - hiếm nhất, dễ mất lòng trung thành nếu thua] | Snakewood [Độc bản Slytherin]."
  Tier_2_Ultra_Rare:
    cores: "Thestral Tail Hair [Chỉ cho nhân vật từng đối diện & thấu hiểu cái chết] | Horned Serpent Horn [Xưởng Bắc Mỹ] | African Mermaid Hair [Xưởng Châu Phi]."
    woods: "Poplar | Yew | Holly | Cherry [Chuộng tại Nhật/Mahoutokoro] | Apple."
  Tier_3_Rare:
    cores: "Dragon Heartstring [Ollivander/Gregorovitch] | Thunderbird Tail [Shikoba Wolfe, Mỹ] | Wampus Hair [Jonker, Mỹ] | White River Spine [Quintana, Mỹ - thất truyền] | Rougarou Hair [Beauvais, Mỹ] | Veela Hair [Châu Âu - đỏng đảnh] | Curupira Hair [Nam Mỹ] | Snallygaster Heartstring / Jackalope Antler [Mỹ TK 17]."
    woods: "Acacia | Blackthorn | Black Walnut | Silver Lime | Redwood | Rosewood | Sugar Maple | Tamarack."
  Tier_4_Uncommon:
    cores: "Unicorn Hair [Ollivander - phổ biến nhất 3 lõi tối cao] | Râu Kneazle / Râu Troll / Tóc Kelpie / Cánh tiên / Vỏ sò / San hô [Lõi cổ/phụ kém ổn định]."
    woods: "Willow | Cedar | Aspen | Hornbeam | Hawthorn | Walnut | Birch | Fir | Reed | Dogwood | Mahogany | Spruce | Cypress | Pine | Pear | Beech | Larch."
  Tier_5_Common:
    cores: "Dittany Stalk [Rất thô sơ/lỗi thời]."
    woods: "Sycamore (#1) | Laurel (#2) | Alder (#3) | Hazel (#4) | Vine (#5) | Maple (#8) | Rowan (#9) | Ash | Elm | English Oak | Chestnut | Red Oak."

oc_wand_forging_guidelines:
  price_baseline: "7 Galleon tại Ollivander (Hẻm Xéo); đũa đặt xưởng ngoại hoặc cổ vật gia truyền đắt hơn hoặc mang rủi ro không hợp chủ (như Ron dùng đũa Tần bì cũ của Charlie bị giảm sức mạnh)."
  anti_mary_sue:  "Đũa hiếm (Yew/Holly/Elder/Phoenix/Thestral) LUÔN đi kèm nhược điểm cơ học thực tế: Phoenix chậm lộ tiềm năng & tự ý hành động; Black Walnut mất phép khi tự dối lòng; Hawthorn dễ phản phệ nếu vụng; Sycamore cháy nếu làm việc nhàm; Ash mất lực khi mượn/truyền tay."

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 03_systems/sys_wandlore_allegiance_makers.md ==================== -->
---
shard_id: "sys_wandlore_allegiance_makers"
scope: "ON_DEMAND"
era_lock: "382 BC - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["đũa phép", "Wandlore", "Ollivander", "Gregorovitch", "lõi đũa", "gỗ đũa", "đổi chủ", "độ dẻo", "gãy đũa", "Spellotape", "Đũa Cơm nguội"]
timeline_locks:
  - "382 TCN: Nhà Ollivander khởi nghiệp làm đũa phép tại Anh"
  - "1614: Lập tiệm đũa Cosme Acajor tại Place Cachée, Paris"
  - "1627: Isolt Sayre & James Steward tự chế đũa tại Ilvermorny (sừng Rắn Sừng, lông Wampus)"
  - "1996: Garrick Ollivander bị bắt cóc về Phủ Malfoy (chế đũa mới cho Pettigrew & sau giải cứu làm đũa mới cho Luna 1998)"
---

# ĐŨA PHÉP HỌC (`WANDLORE`): LÕI · GỖ · CHIỀU DÀI · ĐỘ DẺO · LUẬT ĐỔI CHỦ & NGHỆ NHÂN

## I. 3 LÕI TỐI CAO OLLIVANDER (`SUPREME CORES`) & LÕI QUỐC TẾ
```yaml
supreme_cores_ollivander: # Ollivander loại bỏ lõi thứ cấp (tóc Veela, râu Troll, tóc Kelpie, cỏ Dittany, râu Kneazle)
  Phoenix_Feather:    "Hiếm nhất | Phạm vi phép rộng & đa dạng nhất nhưng chậm lộ hết tiềm năng; tính tự chủ cực cao (đôi khi tự phóng phép); kén chọn & khó chinh phục lòng trung thành nhất."
  Dragon_Heartstring: "Hiếm/Đắt | Công phá mạnh nhất, bùa rực rỡ nhất, học phép mới nhanh nhất; dễ bị lung lạc sang Hắc ám nhất & tính khí thất thường dễ gây tai nạn."
  Unicorn_Hair:       "Phổ biến nhất trong 3 lõi tối cao | Ma lực ổn định nhất quán nhất, trung thành nhất với chủ đầu tiên, khó ngã sang Hắc ám nhất; không mạnh bộc phá bằng Rồng; bỏ bê/xử lý tệ dễ 'u sầu' héo chết lõi."

regional_and_special_cores:
  Thestral_Tail_Hair:     "Cực hiếm/Nguy hiểm | Bất định, chỉ phục người thấu hiểu & chấp nhận cái chết (lõi Đũa Cơm nguội)."
  Basilisk_Horn:          "Độc bản | Chỉ 1 cây lịch sử của Salazar Slytherin (gỗ Snakewood); có thể bị ra lệnh 'ngủ đông' bằng Xà ngữ."
  Horned_Serpent_Horn:    "Hiếm (Bắc Mỹ - Isolt Sayre) | Cực mạnh, rung & ngân tông trầm khi nghe Xà ngữ hoặc cảnh báo hiểm họa; 2 đũa cùng lõi hợp lực x10 ma lực."
  Thunderbird_Tail:       "Hiếm (Bắc Mỹ - Shikoba Wolfe) | Cực uy lực, tự phóng bùa phòng vệ trước hiểm họa tâm linh; xuất sắc cho Biến hình."
  Wampus_Cat_Hair:        "Hiếm (Bắc Mỹ - Johannes Jonker, Isolt Sayre) | Lõi Mỹ mạnh mẽ."
  White_River_Spine:      "Hiếm (Bắc Mỹ - Thiago Quintana) | Bùa công phá mạnh & tao nhã; thất truyền bí quyết săn sau khi Quintana mất."
  Rougarou_Hair:          "Hiếm (Bắc Mỹ - Violetta Beauvais) | Ái lực cực mạnh với Nghệ thuật Hắc ám."
  Veela_Hair:             "Hiếm (Châu Âu) | Đỏng đảnh thất thường (Ollivander từ chối; Fleur dùng tóc bà ngoại)."
  Curupira_Hair:          "Hiếm (Nam Mỹ) | Kém ổn định, chỉ chọn phù thủy tài năng khó lường."
  African_Mermaid_Hair:   "Siêu hiếm (Châu Phi) | Tự phóng điện giật kẻ ngoài chủ nhân thật chạm vào."
  Legacy_Substandard:     "Snallygaster heartstring, Jackalope antler (Mỹ TK 17) | Râu Troll (Sir Cadogan), Râu Kneazle, Tóc Kelpie, Cánh tiên, Vỏ sò, San hô, Cọng Dittany (lỗi thời)."
```

## II. ĐẶC TÍNH `34` LOẠI GỖ ĐŨA PHÉP (Nhận biết cây đạt chuẩn: có `Bowtruckle` làm tổ!)
| Gỗ (`EN / VN`) | Độ hiếm | Đặc tính cốt lõi & Chủ nhân tương thích |
| :--- | :---: | :--- |
| **Elder** *(Cơm nguội)* | Hiếm nhất | Ma lực khổng lồ, cực kiêu kỳ, chỉ theo chủ vượt trội tuyệt đối; mang tiếng xui xẻo (*"Wand of elder, never prosper"*). |
| **Snakewood** *(Gỗ Rắn)* | Độc bản | Gỗ của Slytherin; chôn xuống đất Ilvermorny mọc thành cây có lá chữa bệnh. |
| **Yew** *(Thanh tùng)* | Siêu hiếm | Tuổi thọ nghìn năm, độc kể cả khi cây chết; quyền lực sinh-tử & đấu tay đôi; không chọn kẻ tầm thường/nhút nhát. |
| **Holly** *(Nhựa ruồi)* | Siêu hiếm | Bảo vệ, đẩy lùi cái ác, hợp người cần kiềm nóng nảy; cực xung khắc khi ghép lông Phượng hoàng nhưng ghép được thì vô địch. |
| **Cherry** *(Anh đào)* | Siêu hiếm (Âu) | Tôn sùng tối cao tại *Mahoutokoro* (Nhật); sức hủy diệt lớn (*lethal power*), ghép gân Rồng đòi hỏi tự chủ thép. |
| **Apple** *(Táo)* | Siêu hiếm | Kỵ Hắc ám; chọn người lý tưởng cao đẹp, thường giao tiếp được với sinh vật bằng ngôn ngữ bản địa. |
| **Poplar** *(Bạch dương)* | Siêu hiếm | Chính trực, nhất quán, đạo đức sáng suốt (hiếm nhất trên thống kê Wizarding World). |
| **Acacia** *(Keo)* | Hiếm | Cực bướng, từ chối phóng phép cho người ngoài chủ; giấu sức mạnh trừ chủ tài hoa; không hợp *"bangs-and-smells magic"*. |
| **Blackthorn** *(Sơn tra)* | Hiếm | Gai nhọn, cho quả ngọt sau tuyết rét; hợp chiến binh (Auror/Tử thần Thực tử); chỉ gắn kết thật sau khi cùng trải sinh tử. |
| **Black Walnut** *(Hồ đào đen)* | Hiếm | Nhạy xung đột nội tâm; **mất sạch phép nếu chủ nhân tự lừa dối bản thân**. |
| **Silver Lime** *(Bách đoạn)* | Hiếm | Rất chuộng TK 19; tối ưu cho Tiên tri (*Seer*) và *Legilimency*. |
| **Redwood** *(Hồng mộc)* | Hiếm | Cung < cầu vì tiếng mang may mắn (thực chất thu hút người vốn giỏi *"ngã đâu đứng dậy đó"*). |
| **Rosewood** *(Cẩm lai)* | Hiếm | Quý hiếm châu Âu (Fleur Delacour). |
| **Sugar Maple / Tamarack** | Hiếm (Mỹ) | Gỗ quý Bắc Mỹ. |
| **Willow** *(Liễu)* | Khá hiếm | Chữa lành mạnh, đỉnh cao phép Không lời; chọn người tiềm năng lớn nhưng tự ti thầm kín. |
| **Cedar** *(Tuyết tùng)* | Khá hiếm | Kiên định, tinh tường, trung thành hiếm có (*Gervaise Ollivander: "chẳng ai lừa nổi kẻ cầm gỗ tuyết tùng"*). |
| **Aspen** *(Sồi trắng)* | Khá hiếm | Trắng như ngà; hợp đấu sĩ & nhà cách mạng. |
| **Hornbeam** *(Gỗ Trăn)* | Khá hiếm | Hợp người có 1 đam mê/tầm nhìn ám ảnh sâu sắc (Viktor Krum, Garrick Ollivander). |
| **Hawthorn** *(Táo gai)* | Khá hiếm | Nghịch lý (hoa chữa bệnh, cành mùi cái chết); hợp nội tâm giằng xé/biến động; vụng về dễ phản phệ. |
| **Walnut** *(Óc chó)* | Khá hiếm | Hợp nhà sáng chế/trí tuệ kiệt xuất; nhưng rơi vào tay kẻ vô lương tâm sẽ hấp thụ tuyệt đối mọi bùa giết chóc. |
| **Birch** *(Bạch dương trắng)* | Khá hiếm | Gỗ đũa ngắn 8" của Umbridge (cũng dùng làm đuôi chổi Firebolt). |
| **Fir** *(Linh sam)* | Khá hiếm | *"Đũa của kẻ sống sót"*, hợp người kiên cường tập trung, xuất sắc Biến hình (McGonagall). |
| **Reed / Dogwood / Mahogany** | Khá hiếm | *Sậy:* dũng cảm, hùng biện · *Thù du:* tinh nghịch, **từ chối phép Không lời** · *Dái ngựa:* dẻo, đỉnh Biến hình. |
| **Spruce / Cypress / Pine / Pear / Beech / Larch** | Khá hiếm | *Vân sam:* cần tay vững & hài hước · *Bách:* cao quý, hy sinh anh dũng (Geraint Ollivander) · *Thông:* độc lập, thọ, phép không lời · *Lê:* tốt bụng, 0％ Hắc ám · *Giẻ gai:* yếu trong tay kẻ hẹp hòi · *Thông rụng lá:* khơi tài năng ẩn. |
| **Sycamore / Laurel / Alder / Hazel / Vine / Maple / Rowan / Ash / Elm / English Oak / Chestnut / Red Oak** | Phổ biến | *Sung dâu (#1):* mê phiêu lưu, **tự bốc cháy nếu bắt làm việc nhàm chán** · *Nguyệt quế (#2):* ghét lười, **phóng sét chống trộm** · *Sơn dương (#3):* thích chủ hiền chu đáo, đỉnh Không lời · *Phỉ (#4):* nhạy cảm xúc, dò nước ngầm, **chết lõi theo chủ** · *Nho (#5):* tầm nhìn xa, tự phát phép chào chủ · *Phong (#8):* thích dịch chuyển · *Tần bì núi (#9):* phòng vệ mạnh nhất, 0％ Hắc ám · *Tần bì:* **mất phép nếu truyền cho người khác** · *Du:* tao nhã, ít lỗi phép nhất · *Sồi Anh:* dũng cảm trung thành · *Hạt dẻ:* đổi tính theo lõi & chủ · *Sồi đỏ:* tăng tốc phản xạ đấu tay đôi. |

## III. CHIỀU DÀI · ĐỘ DẺO · LUẬT ĐỔI CHỦ · HƯ HỎNG & NGHỆ NHÂN QUỐC TẾ
```yaml
length_flexibility_allegiance:
  length_rules:    "Phổ biến 9–14 inch. >=15\" cực hiếm (thể chất ngoại cỡ như Hagrid 16\" HOẶC phong cách phép phóng khoáng kịch tính như Elder Wand 15\"). <=8\" KHÔNG phải cho người lùn, mà chọn kẻ THIẾU HỤT 1 chiều sâu đạo đức/nhân cách (Umbridge 8\")."
  flexibility:     "Phản ánh độ thích nghi/sẵn sàng thay đổi của cặp đũa-chủ: Unyielding/Rigid/Inflexible (cứng rắn) -> Stiff/Solid -> Reasonably Springy/Supple -> Pliable/Bendy/Swishy/Brittle."
  muggle_handling: "Muggle vung đũa phép thật -> đũa phản kháng hất văng & dễ làm héo chết lõi."
  repair_rule:     "Sứt mẻ nhẹ thợ đũa sửa được; gãy nát lõi (Ron 1992, Harry 1997) KHÔNG sửa được bằng Reparo thường hay băng dính Spellotape (gây nổ phản phệ liên tục). Ngoại lệ duy nhất: Đũa phép Cơm nguội sửa nguyên vẹn đũa gỗ nhựa ruồi của Harry (05/1998)."
  allegiance_law:
    normal_wands:  "KHÔNG tự đổi chủ khi rơi trong tập luyện hay bị trộm lén; có thể chuyển lòng trung thành nếu bị đánh bại/tước vũ khí trong xung đột sinh tử (Harry giật đũa Draco tại Phủ Malfoy -> phục vụ Harry cực mượt), nhưng đa số vẫn giữ chút quyến luyến chủ cũ. Dùng đũa mượn/cướp không khuất phục -> nặng tay, phép yếu."
    elder_wand:    "Vô tình cảm, chỉ thờ sức mạnh tuyệt đối: hễ chủ nhân bị đánh bại/giải giới (kể cả không cầm nó trên tay như Draco giải giới Dumbledore, rồi Harry giật đũa Draco!) lập tức cắt 100％ theo chủ mới."

international_wandmakers:
  Britain:   "Nhà Ollivander (từ 382 TCN — nguồn gốc Địa Trung Hải thời La Mã; các đời: Geraint, Gerbold, Gervaise, Garrick Ollivander; chi nhánh Hẻm Xéo & Hogsmeade [HL]; đũa chuẩn = 7G) | Salazar Slytherin | Antioch Peverell | Rosamund Rossignol (TK 17) | Các Druid cổ."
  Europe:    "Mykew Gregorovitch (Đông/Trung Âu — đối thủ lớn nhất của Ollivander, làm đũa Viktor Krum, từng giữ Đũa Cơm nguội -> bị Voldemort giết 1997) | Cosme Acajor (Place Cachée #36, Paris, từ 1614) | Arturo Cephalopos."
  Americas:  "Isolt Sayre & James Steward (TK 17) | Tứ đại nghệ nhân Mỹ (1920s): Shikoba Wolfe (lông Chim Sấm, đũa giữ nguyên uy lực hàng thế kỷ!), Johannes Jonker (lông Wampus), Thiago Quintana (gai Quái vật Sông Trắng), Violetta Beauvais (lông Rougarou)."
```

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 03_systems/sys_artifacts_hallows_horcruxes.md ==================== -->
---
shard_id: "sys_artifacts_hallows_horcruxes"
scope: "ON_DEMAND"
era_lock: "ANCIENT - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Bảo bối Tử thần", "Deathly Hallows", "Đũa Cơm nguội", "Đá Phục sinh", "Áo khoác Tàng hình", "Horcrux", "Trường sinh linh giá", "Pensieve", "Bản đồ Đạo tặc", "Marauder's Map", "Gương Erised", "Gương hai chiều", "Cốc Lửa", "Nón Phân loại", "Gươm Gryffindor", "Deluminator", "Put-Outer", "Remembrall", "Mắt Moody", "Omnioculars", "Moke-skin pouch"]
timeline_locks:
  - "TK 10: Ragnuk I rèn Gươm Gryffindor | Nón Phân loại | Gương Erised cổ không rõ năm"
  - "TK 13: Ba anh em Peverell -> 3 Bảo bối Tử thần"
  - "1926-12: Merope bán Mề đay Slytherin giá 10G | 1943 -> 1994: Voldemort tạo 6 Horcrux (+ mảnh vỡ Harry 31/10/1981)"
  - "1993-05-29: Harry giết Basilisk -> Gươm Gryffindor thấm nọc | 1993-12-18: Fred & George tặng Harry Bản đồ Đạo tặc"
  - "1997-09-03: Harry chôn Mắt ma thuật Moody | 1997-12-26: Ron chém Mề đay Slytherin | 1998-05-02: Hủy sạch Horcrux cuối"
---

# `3` BẢO BỐI TỬ THẦN · `7` TRƯỜNG SINH LINH GIÁ & `16` CỔ VẬT HUYỀN THOẠI

## I. `3` BẢO BỐI TỬ THẦN (`THE DEATHLY HALLOWS` — KÝ HIỆU `Δ` · `|` · `○`)
```yaml
deathly_hallows:
  legend_vs_truth: "Truyền thuyết Beedle: Thần Chết ban thưởng 3 anh em Peverell. Dumbledore nhận định thực chất 3 anh em Antioch, Cadmus, Ignotus Peverell là 3 phù thủy thiên tài tự chế tác (chủ nhân chân chính của Cái Chết = người chấp nhận cái chết tự nhiên, không phải kẻ sợ hãi trốn tránh!)."
  1_Elder_Wand:
    aliases:  "Deathstick | Wand of Destiny | Đũa phép Cơm nguội"
    specs:    "Gỗ Cơm nguội (Elder), 15 inch [T2], lõi lông đuôi Vong mã (Thestral tail hair), Unyielding."
    law:      "Vô tình cảm, CHỈ theo chủ vừa đánh bại/giải giới chủ cũ (kể cả không cầm đũa trên tay!). Khả năng sửa được đũa gãy lõi (Harry sửa đũa nhựa ruồi 05/1998)."
    chain:    "Antioch Peverell -> Emeric the Evil -> Egbert the Egregious -> Godelot -> Hereward -> Barnabas Deverill -> Loxias -> Arcus/Livius -> Gregorovitch -> Grindelwald (trộm) -> Dumbledore (1945) -> Draco (30/06/1997) -> Harry (03/1998) -> [T1] trả về mộ Dumbledore | [T4:Phim] bẻ gãy ném vực."
  2_Resurrection_Stone:
    form:     "Viên đá đen khắc ký hiệu Bảo bối (nạm trên Nhẫn gia huy Marvolo Gaunt)."
    mech:     "Xoay 3 lần trong tay -> gọi bóng người đã khuất qua bức màn vô hình (thật hơn ma, nhạt hơn người sống). Không thể chạm sống lại; luôn lạnh lẽo & đau buồn vì không thuộc dương gian (Cadmus phát điên tự sát!)."
    fate:     "Dumbledore giấu trong trái Snitch Vàng đầu tiên của Harry ('I open at the close') -> Harry thả rơi trong Rừng Cấm đêm 02/05/1998."
  3_Invisibility_Cloak:
    form:     "Vải bạc ánh nước, trượt mượt, siêu nhẹ, không rách."
    superior: "Khác áo thường (lông Demiguise/Bedazzling Hex sẽ phai & rách): VĨNH CỬU không phai phép, kháng Accio (Tử thần Thực tử Hogsmeade 1998 thất bại!). Vẫn bị dò bởi Homenum Revelio, Mắt Moody & Bản đồ Đạo tặc."
    chain:    "Ignotus Peverell -> Iolanthe Peverell x Hardwin Potter -> ... -> James Potter -> Dumbledore mượn 1981 -> trả Harry Giáng sinh 1991."
```

## II. BẢNG ĐẦY ĐỦ `7` TRƯỜNG SINH LINH GIÁ CỦA VOLDEMORT (`HORCRUXES`)
*(Lưu ý pháp y nguồn: **HP Lexicon** & **HP Wiki** chênh nhau mốc năm tạo *Nhẫn / Cúp / Mề đay / Vương miện* — ghi rõ cả hai! Đồng thời Harry Potter **không phải** Horcrux nghi thức chính thống mà mang **mảnh hồn vỡ gắn vô tình**.)*

| # | Vật chứa | Nạn nhân & Mốc tạo (`[Lexicon]` vs `[Wiki]`) | Nơi giấu & Bùa bảo vệ / Tác hại lên người đeo | Phá hủy (`Ngày · Người · Công cụ`) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Nhật ký Tom Riddle** *(sổ bìa đen cũ từ Vauxhall Road)* | **Myrtle Warren** (`05/1943` · tạo `09–12/1943`, tuổi 16) | Giao **Lucius Malfoy** (mục đích mở lại Phòng chứa -> Lucius nhét vào vạc Ginny 08/1992). Hút sinh khí, thao túng ký ức & chiếm xác qua chữ viết mực đen. | **`29/05/1993`** · **Harry Potter** · **Nanh Tử xà Basilisk** *(CS17 — sửa lỗi cũ ghi nhầm Ron!)* |
| **2** | **Nhẫn Marvolo Gaunt** *(nạm Đá Phục sinh)* | **Tom Riddle Sr.** (`07/1942` `[Lex.]` / `08/1943` `[Wiki]`) | Dưới sàn gỗ **Chòi nhà Gaunt** (*Little Hangleton*). **Lời nguyền héo rữa cực độc** (cháy đen tay phải Dumbledore khi đeo thử; Snape cô lập tạm bằng *Thick Golden Potion*). | **`07/1996`** · **Albus Dumbledore** · **Gươm Gryffindor** *(đã thấm nọc Basilisk)* |
| **3** | **Mề đay Salazar Slytherin** *(vàng khắc chữ `S` rắn ngọc)* | **Gã lang thang Muggle** (`~1945–46` `[Wiki]` / `~1957` `[Lex.]`; Merope bán `12/1926` giá `10G`!) | **Hang động biển:** *Weakness Payment* (máu) + hồ *Inferi* + thuyền chỉ chở 1 phù thủy lớn + *Drink of Despair*. Regulus tráo bản giả `1979` -> Mundungus trộm từ Kreacher -> hối lộ **Umbridge**. *Đeo vào gây u ám, ghen tị, nóng giận điên cuồng!* Mở bằng Xà ngữ! | **`26/12/1997`** (`DH19`, Rừng Dean) · **Ron Weasley** · **Gươm Gryffindor** *(sau khi thấy ảo giác Harry–Hermione)* |
| **4** | **Cúp Helga Hufflepuff** *(cúp vàng 2 quai khắc con Lửng)* | **Hepzibah Smith** (`~1945–46` `[Wiki]` / `~1956` `[Lex.]`; đổ tội gia tinh *Hokey*) | **Hầm Lestrange (Gringotts):** Rồng Bụng Sắt canh + *Thác Nước Kẻ Trộm* + cặp lời nguyền **`Gemino` + `Flagrante`**. | **`02/05/1998`** (`DH31`, Phòng chứa Bí mật) · **Hermione Granger** · **Nanh Basilisk** |
| **5** | **Vương miện Rowena Ravenclaw** *(Lost Diadem)* | **Nông dân Albania** (`~1956` `[Wiki]` / `~1967` `[Lex.]`) | **Room of Hidden Things** (*Phòng Yêu Cầu* Tầng 7, cạnh tượng bán thân phù thủy đội tóc giả — kháng `Accio`). Vốn ban trí tuệ cho người đội. | **`02/05/1998`** (`DH31`, Phòng Yêu Cầu) · **Vincent Crabbe** *(vô tình!)* · **Lửa Quỷ (`Fiendfyre`)** |
| **6** | **Harry Potter** *(mảnh hồn vỡ vô tình!)* | **Tai nạn phản phệ `Avada Kedavra`** (`31/10/1981`, Godric's Hollow) | Sống trong vết sẹo tia chớp: truyền **Xà ngữ**, liên kết tâm trí/nỗi đau với Voldemort (phân tách khi đóng tâm trí). | **`02/05/1998`** (`DH34`, Rừng Cấm) · **Lord Voldemort** · **`Avada Kedavra`** *(Harry sống sót nhờ máu mình trong thân Voldemort!)* |
| **7** | **Rắn Nagini** *(Maledictus `[T3:FB2]`)* | **Bertha Jorkins** (rừng Albania, hè `1994`) | Luôn giữ sát bên mình (khi Horcrux cạn thì nhốt trong lồng ma thuật chống bùa!). | **`02/05/1998`** (`DH36`) · **Neville Longbottom** · **Gươm Gryffindor** *(rút từ Nón Phân loại!)* |

## III. `16` CỔ VẬT & THIẾT BỊ HUYỀN THOẠI CHỦ CHỐT
```yaml
legendary_artifacts_16:
  1_Pensieve:
    etym_look: "Chơi chữ pensive + sieve. Chậu đá cạn viền cổ ngữ Saxon cổ, chứa chất bạc 'không phải khí cũng chẳng phải lỏng'."
    lore:      "Thường chôn cùng chủ sở hữu vì tính riêng tư; riêng Chậu Hogwarts thuộc về NHÀ TRƯỜNG (lưu ký ức nhiều đời HT!). Xem 3D khách quan 100％ (gồm cả chi tiết ngoài góc nhìn người nhớ). 14 ký ức canon từ Trials 1981, Snape's Worst Memory, Bob Ogden, Burke, Morfin, Slughorn (giả & thật), Hokey tới Snape DH33."

  2_Marauders_Map:
    makers:    "4 Đạo tặc (Moony, Wormtail, Padfoot, Prongs — ~1975). Lõi: Homonculous Charm + phép chửi riêng Snape."
    commands:  "Mở: 'I solemnly swear that I am up to no good' | Đóng: 'Mischief managed!' (18/12/1993: Fred & George tặng Harry)."
    features:  "Hiện chính xác tên thật từng người (bất chấp Áo Tàng hình Bảo bối, Polyjuice, Animagus!) + 7 lối mật ra khỏi trường. Không hiện Phòng Yêu Cầu & Phòng chứa. Khi Snape ép soi (PA14) -> 4 câu chửi riêng: Moony ('mũi to bất thường'), Prongs ('gã xấu xí'), Padfoot ('ngạc nhiên gã đần thành GS'), Wormtail ('khuyên đi gội đầu đi đồ nhầy nhụa!')."

  3_Two_Way_Mirrors:
    lore:      "Cặp gương vuông cũ James & Sirius dùng khi bị cấm túc riêng (1970s). Noel 1995 (OP24) Sirius tặng Harry 1 chiếc -> Harry quên dưới rương, tức giận ném vỡ sau khi Sirius chết (OP38). Mundungus trộm chiếc của Sirius ở Grimmauld bán cho ABERFORTH DUMBLEDORE (Albus dặn em canh chừng Harry!) -> Aberforth thấy Harry cầu cứu ở Phủ Malfoy (03/1998) gửi Dobby giải cứu (DH23)."

  4_Mirror_of_Erised:
    look:      "Cao chạm trần, khung vàng chạm trổ, 2 chân vuốt. Dòng khắc đảo chữ: 'Erised stra ehru oyt ube cafru oyt on wohsi' -> 'I show not your face but your heart's desire'."
    lore:      "Cổ vật không rõ tác giả; nằm Phòng Yêu Cầu ~100 năm (1927 [FB2]: Dumbledore soi thấy mình & Grindelwald thời trẻ). Harry thấy gia đình; Ron thấy Thủ lĩnh & Đội trưởng Quidditch; Dumbledore nói đùa thấy đôi vớ len dày. Dùng làm ải #7 Đá Phù thủy (1991-92 — chỉ kẻ muốn TÌM chứ không DÙNG mới rút được Đá!)."

  5_Goblet_of_Fire:
    mech:      "Cốc gỗ lớn chạm thô chứa lửa xanh trắng. Tự chọn 1 quán quân/trường mỗi 5 năm -> tạo KHẾ ƯỚC PHÉP THUẬT BẤT KHẢ PHÁ (ngay cả Dumbledore không hủy được!). Crouch Jr. ếm Confundus mạnh làm Cốc tưởng có 4 trường -> nhả tên Harry (10/1994)."

  6_Sorting_Hat:
    mech:      "Chiếc mũ nhọn của Godric Gryffindor được cả 4 Nhà sáng lập ếm trí tuệ & Legilimency; hát bài ca mới mỗi lễ Khai giảng (cảnh báo đoàn kết Q5!). Giải quyết ca Hatstall (>5p). Thả Gươm Gryffindor cho học sinh Gryffindor dũng cảm lâm nguy (Harry 1993, Neville 1998)."

  7_Sword_of_Gryffindor:
    specs:     "Bạc nguyên chất Yêu tinh rèn bởi Vua RAGNUK ĐỆ NHẤT (TK 10), chuôi nạm hồng ngọc to bằng quả trứng, khắc tên Godric Gryffindor."
    lore:      "Ragnuk ham muốn thanh kiếm nên tung tin đồn giả Godric ăn trộm (Godric ếm bùa trả lính yêu tinh về răn đe!). Đẩy bụi bẩn, chỉ thấm chất làm mạnh hơn -> thấm NỌC BASILISK (29/05/1993, CS17) nên phá được Horcrux (Nhẫn, Mề đay, Nagini). Thanh treo VP HT (DH15) là bản giả!"

  8_Deluminator_PutOuter:
    lore:      "Tên cũ Put-Outer (PS1, OP3) -> đổi Deluminator (DH7). Albus Dumbledore sáng chế (Scrimgeour: có thể độc bản!). Hút & trả ánh đèn đường/phòng; NĂNG LỰC ẨN: đưa người cầm tới bên bạn bè hễ họ gọi tên mình (sáng Noel 1997 Hermione gọi 'Ron' -> cầu sáng xanh nóng bay vào ngực dẫn đường Độn thổ về Rừng Dean DH19!)."

  9_Moodys_Magical_Eye:
    lore:      "Mắt xanh điện ma thuật gắn hốc mắt trái Moody, xoay 360° nhìn xuyên tường, gỗ, Áo Tàng hình Bảo bối & Polyjuice! (09/1997: bị gắn lên cửa VP Umbridge tại Bộ -> Harry gỡ lại ngày 02/09 & chôn dưới gốc cây tưởng niệm ngày 03/09/1997 DH15!)."

  10_Remembrall:
    mech:      "Quả cầu thủy tinh cỡ hòn bi lớn chứa khói trắng chuyển ĐỎ nếu người cầm quên điều gì (không nói quên cái gì! Neville nhận 1991; CẤM mang vào phòng thi O.W.L./N.E.W.T.!)."

  11_Omnioculars:
    price:     "10 Galleon tại Cúp Thế giới 1994 (GoF7). Ống nhòm đồng thau có chức năng tua lại, quay chậm & hiện chú thích từng tuyệt kỹ Quidditch (Wronski Feint...)."

  12_Moke_Skin_Pouch:
    mech:      "Túi rút da thằn lằn Moke (Hagrid tặng Harry sinh nhật 17t, 31/07/1997): tự co đóng chặt, CHỈ chủ nhân mới rút được đồ bên trong (Harry cất Snitch, mảnh gương Sirius, Bản đồ, thư Lily, đũa nhựa ruồi gãy)."

  13_Hermiones_Beaded_Bag:
    mech:      "Túi hạt cườm nhỏ ếm Capacious Extremis (+ có thể Feather-Light): chứa vừa lều Perkins, sách Horcrux, quần áo, độc dược, chân dung Phineas suốt năm 1997-98."

  14_Quill_and_Book_Admissions:
    mech:      "Đặt trong tháp khóa kín Hogwarts từ 990s: Bút Lông ngỗng Chấp nhận (nhạy) & Sổ Ghi danh (khắt khe, đóng sập chờ bằng chứng rõ) tự động ghi tên mọi trẻ phép thuật Anh & Ireland."

  15_Vanishing_Cabinet_Pair:
    mech:      "Tủ đen lớn nối Phòng Yêu Cầu <-> Borgin & Burkes (bị Peeves đập hỏng 1992; Draco sửa suốt 1996-97 -> đưa Tử thần Thực tử vào Hogwarts 30/06/1997)."

  16_Time_Turners_Dual_Ref:
    note:      "Bản Bộ Pháp thuật (~5h, hủy sạch 20/06/1996) vs 2 Bản bất hợp pháp của Theodore Nott năm 2020 [T3:Q8] -> xem chi tiết tại 03_systems/sys_time_travel_dual_rules.md."
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 03_systems/sys_dark_arts_and_detectors.md ==================== -->
---
shard_id: "sys_dark_arts_and_detectors"
scope: "ON_DEMAND"
era_lock: "ANCIENT - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Dark Arts", "Nghệ thuật Hắc ám", "Dark Detectors", "Sneakoscope", "Secrecy Sensor", "Probity Probe", "Foe-Glass", "Opal Necklace", "Hand of Glory", "Poisonous Candle", "Peruvian Instant Darkness", "Herpo the Foul", "Ekrizdis", "Necromancy", "Inferi", "Borgin & Burkes", "Khu Vực Cấm"]
timeline_locks:
  - "Trước 100 SCN: Herpo the Foul ấp Basilisk & tạo Horcrux đầu tiên"
  - "TK 15: Ekrizdis xây pháo đài Azkaban | 1703-1798: Edgar Stroulger phát minh Sneakoscope"
  - "1717: Cấm 3 Lời nguyền Không thể Tha thứ (chung thân Azkaban)"
  - "1992-08: Harry lạc vào Borgin & Burkes thấy Opal Necklace, Hand of Glory & Vanishing Cabinet"
  - "1996-10: Katie Bell chạm Opal Necklace bị thương nặng | 1997-06-30: Draco dùng Darkness Powder + Hand of Glory"
  - "1997-1998: Voldemort nắm quyền -> Dark Arts dạy bắt buộc tại Hogwarts (Amycus Carrow)"
---

# BÁCH KHOA `DARK ARTS` (HẮC THUẬT), `DARK DETECTORS` & VẬT PHẨM CẤM CHỢ ĐEN

## I. PHÂN TẦNG `DARK ARTS` & LỊCH SỬ CÁC PHÙ THỦY HẮC ÁM CỔ – CẬN ĐẠI
```yaml
dark_arts_taxonomy:
  definition:     "Nhóm phép thuật, độc dược, sinh vật & cổ vật chủ đích GÂY HẠI, ĐAU ĐỚN, THAO TÚNG TÂM TRÍ, ĐOẠT MẠNG hoặc XÂM PHẠM TỰ NHIÊN (luôn đòi hỏi ý đồ hắc ám / intent). Không có ranh giới tuyệt đối giữa Jinx/Hex/Curse nhưng tăng dần độ tàn bạo."
  4_pillars:
    1_Dark_Spells:    "3 Unforgivables (Avada Kedavra, Crucio, Imperio — án Azkaban từ 1717) | Sectumsempra | Fiendfyre | Morsmordre | Dolohov's Curse | Entrail-Expelling Curse | Flagrante & Gemino Curse | Horcrux-Making | Oscausi | Protego Diabolica | Taboo."
    2_Dark_Potions:   "Drink of Despair (Emerald Potion) | Regeneration Potion | Rudimentary Body Potion | Death Potion (MACUSA) | Poisonous potions (No. 07, No. 86, Baneberry, Bloodroot, Moonseed, Noxious, Undetectable Poisons) | Dai Ryusaki's Mind-Enhancing [HM]."
    3_Dark_Creatures: "Không tính sinh vật chỉ nguy hiểm như Rồng; nhóm Hắc ám gồm: Dementor, Lethifold, Boggart, Basilisk, Red Cap, Grindylow, Kappa, Hinkypunk, Vampire, Werewolf (trăng tròn), Hag, Inferi, Mummy, Zombie, Obscurus."
    4_Dark_Objects:   "Horcruxes, Opal Necklace, Hand of Glory, Poisonous Candles, Biting Teacups, Bloodstained Cards, Shrunken Heads, Cursed Books (Magick Moste Evile, Secrets of the Darkest Art, Eye-burning book), Bút lông Đen rạch tay của Umbridge."
  necromancy_and_obscurus:
    Necromancy:       "Chiêu hồn/điều khiển xác chết tạo Inferi (KHÔNG hồi sinh linh hồn thật — trái luật Bertrand de Pensées-Profondes!); sách 'The Nightshade Guide to Necromancy'."
    Obscurus:         "Ký sinh hắc ám do trẻ <11t bị bạo hành & tự đè nén phép (đa số chết <10t; Credence Barebone, Ariana Dumbledore?)."
    Dementors_Kiss:   "Án tối cao hút sạch linh hồn để lại vỏ xác rỗng vẫn thở nhưng không ý thức."

notable_dark_wizards_timeline:
  - { name: "Herpo the Foul", era: "Hy Lạp cổ (<100 SCN)", note: "Xà khẩu; ấp Tử xà Basilisk đầu tiên & tạo Horcrux đầu tiên (duy nhất 1 cái)." }
  - { name: "Morgan le Fay (Morgana)", era: "Trung cổ", note: "Kình địch Merlin, Animagus hóa chim, trị thương giỏi nhưng chuyên Hắc thuật." }
  - { name: "Emeric the Evil", era: "Trung cổ", note: "Khét tiếng Nam Anh; chủ nhân Đũa Cơm nguội (bị Egbert the Egregious giết)." }
  - { name: "Godelot & Hereward", era: "Trung cổ", note: "Godelot viết 'Magick Moste Evile' (Khu Vực Cấm) -> bị con trai Hereward bỏ đói chết trong hầm cướp Đũa Cơm nguội." }
  - { name: "Merwyn the Malicious", era: "Trung cổ", note: "Phát minh hàng loạt lời nguyền & bùa ác." }
  - { name: "Ekrizdis", era: "TK 15", note: "Phù thủy điên xây pháo đài Azkaban ngoài Biển Bắc để tra tấn thủy thủ Muggle -> nguồn ổ Giám ngục." }
  - { name: "Raczidian", era: "Cổ (Book of Spells)", note: "Xua Giám ngục đánh làng Eliana -> thua Patronus chuột bạc của Illyius; cố niệm Patronus bị giòi trắng ăn thịt sống." }
  - { name: "Barnabas Deverill & Loxias", era: "TK 18", note: "Hai chủ nhân hung tàn nối tiếp nhau của Đũa Cơm nguội." }
  - { name: "Gormlaith Gaunt", era: "TK 17 (1635)", note: "Dì cuồng tín của Isolt Sayre; lời nguyền ngủ định danh & khóa ngủ đũa Slytherin." }
  - { name: "Gellert Grindelwald", era: "1883-1998", note: "Đuổi khỏi Durmstrang 16t; Chiến tranh Toàn cầu 1920s-1945; 'For the Greater Good'; thua Dumbledore 1945 -> giam Nurmengard." }
  - { name: "Lord Voldemort", era: "1926-1998", note: "Tom Marvolo Riddle; người ĐẦU TIÊN xé linh hồn 7 phần (6 Horcrux + mảnh vỡ Harry); tự bay không chổi." }
  - { name: "Delphini Riddle ('The Augurey')", era: "1998-2021+ [T3:Q8]", note: "Con gái Voldemort & Bellatrix; Xà khẩu, bay không chổi, Avada/Crucio/Confundus/Fulgari; giam chung thân Azkaban." }
```

## II. BỘ THIẾT BỊ DÒ HẮC ÁM & AN NINH (`DARK DETECTORS` — CHUẨN `HP LEXICON`)
*(Lưu ý kiểm chứng: **KHÔNG** có thiết bị tên `"Honesty Detector"` trong chính sử — danh sách chuẩn gồm 7 thiết bị/hệ bùa dưới đây!)*

| Thiết bị / Bùa | Ngoại hình & Người chế tạo | Cơ chế Hoạt động, Giới hạn & Ghi chú Chính sử |
| :--- | :--- | :--- |
| **`Sneakoscope`** *(+ `Pocket`)* | Con quay thủy tinh phát sáng · **Edgar Stroulger (`1703–1798`)** | **Sáng rực, xoay tít & hú rít** khi có kẻ thiếu đáng tin/dối trá quanh đó. *Lưu ý:* Bản bỏ túi rẻ tiền Ron mua ở Ai Cập (hè 1993) hú liên tục bị tưởng hỏng — thực chất do **chuột Scabbers = Pettigrew** nằm ngay trong toa tàu! Loại lớn cực nhạy ở VP Moody (1994); Hermione tặng Harry dịp 17t (`DH7`). |
| **`Secrecy Sensor`** | Anten tivi vàng ngoằn ngoèo | **Rung & ngân vo ve** khi dò thấy sự che giấu hoặc nói dối. Vô dụng ở Hogwarts (kêu suốt vì HS nói dối đã làm bài tập!). Filch chọc rà HS đầu năm 6 (`HBP11–12`) → tịch thu **đầu người teo nhỏ của Crabbe**. |
| **`Probity Probe`** *(`Security wand`)* | Thanh kim loại vàng dài, mảnh, dẻo | Quét dọc trước/sau cơ thể (như máy dò kim loại Muggle) để phát hiện **bùa che giấu & vật ma thuật giấu kín** (*Eric Munch* dùng tại Atrium `OP7`; rà cửa Gringotts `DH26`). *Cảnh báo:* Từng bị dùng kiểu "nội soi" thô bạo lên *Arkie Philpott* (`HBP6`)! |
| **`Foe-Glass`** *(Gương Soi Thù)* | Tấm gương lớn *(chơi chữ *foe/faux*)* | Không phản chiếu phòng mà hiện **bóng kẻ thù của chủ nhân** — xa thì mờ, lại gần thì rõ nét (*Crouch Jr./Moody 1994: "Thấy lòng trắng mắt chúng là lúc mở rương!"*). **Hạn chế:** Mọi Dark Detector **đều có thể bị đánh lừa** (lời Harry tại D.A. `OP18`). |
| **`Stealth Sensoring Spells`** | Hệ bùa không lời | Báo động khi có người tàng hình/cải trang vượt ranh giới cửa/hành lang (Umbridge ếm VP sau vụ 2 Niffler `OP32`). |
| **`Thief's Downfall`** | Thác nước ngầm Gringotts | Rửa sạch tức thì mọi bùa ngụy trang, *Polyjuice* & bùa ẩn giấu rồi lật nghiêng xe goòng (`DH26`). |
| **`Wand Analyzer`** | Dụng cụ kiểm tra đũa | Dùng kiểm định lõi/độ toàn vẹn đũa phép (Lễ Cân Đũa Tam Pháp Thuật `13/11/1994`, `GF18`). |

## III. DANH MỤC CỔ VẬT HẮC ÁM & CHỢ ĐEN (`BORGIN & BURKES` / `KNOCKTURN ALLEY`)
```yaml
dark_and_black_market_items:
  Opal_Necklace:
    price:   "1.500 Galleon (Borgin & Burkes, HBP — xác nhận Wizarding World!)."
    label:   "'Caution: Do Not Touch. Cursed – Has Claimed the Lives of Nineteen Muggle Owners to Date.'"
    effect:  "Chạm da trần qua lỗ rách găng tay -> nâng nạn nhân lơ lửng cao 6ft (~1.8m), mắt vô hồn rồi gào thét đau đớn tột cùng quằn quại; không chữa kịp = tử vong; chữa kịp mất ~6 tháng hồi phục tại St. Mungo (Katie Bell 10/1996!). Chạm cả bàn tay/đeo cổ = chết gần như tức thì."
    plot:    "Draco Malfoy mua hè 1996 -> Imperius Madam Rosmerta -> Katie Bell chuyển nhầm."

  Hand_of_Glory:
    look:    "Bàn tay người khô quắt đặt trên gối nhung (gốc truyền thuyết Anh: tay tử tù treo cổ)."
    effect:  "Cắm nến -> CHỈ người cầm nhìn thấy ánh sáng. ĐẶC BIỆT: chiếu xuyên qua được MÀN ĐEN của Peruvian Instant Darkness Powder (khi hầu hết bùa tạo sáng thường đều thất bại!)."
    plot:    "Draco đòi mua hè 1992 (CS4) -> dùng dẫn đường cho Tử thần Thực tử đêm 30/06/1997 (HBP6/27)."

  Peruvian_Instant_Darkness_Powder:
    origin:  "Nhập khẩu từ Peru bởi Fred & George Weasley (bán tại #93 Hẻm Xéo — WWW)."
    effect:  "Ném ra tạo màn bóng tối đặc kịt tức thời kháng hầu hết bùa sáng (trừ Hand of Glory!); cực tiện tẩu thoát."

  Blood_Quill_Umbridge:
    type:    "Dụng cụ tra tấn bất hợp pháp"
    effect:  "Bút lông ngỗng đen dài nhọn, viết không cần mực — RÚT CHÍNH MÁU người viết & KHẮC SẸO TRỰC TIẾP dòng chữ lên mu bàn tay ('I must not tell lies' — Harry & Lee Jordan 1995-96; để sẹo vĩnh viễn!)."

  Borgin_Burkes_Shelf:
    items:   "Tủ Biến Mất (Vanishing Cabinet nối Phòng Yêu Cầu) | Poisonous Candles (nến độc) | Bộ bài dính máu (Bloodstained playing cards) | Dây thừng treo cổ (Hangman's rope) | Đầu người teo nhỏ (Shrunken head) | Mặt nạ ác quỷ | Mắt thủy tinh nhìn chằm chằm | Borgin's Bottled Curio [MA] | Hộp bột Wartcap (bẫy nhà Black làm phồng rộp tay Sirius)."

  Other_Cursed_Texts_and_Items:
    items:   "Secrets of the Darkest Art (Owle Bullock — cách tạo & hủy Horcrux) | Magick Moste Evile (Godelot) | Eye-burning book (đốt mù mắt) | Sonnets of a Sorcerer (nói vần suốt đời) | Bewitched book ở Bath (không ngừng đọc) | Shrieking book | Cursed Hat | Biting Teakettle | Nose-Biting Teacup | Crown of Mneme [HM - Dai Ryusaki]."
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 03_systems/sys_powers_tech_admissions.md ==================== -->
```markdown
---
shard_id: "sys_powers_tech_admissions"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["29 quyền năng", "Xà ngữ", "Metamorphmagus", "Animagus", "Obscurial", "Maledictus", "Seer", "công nghệ", "điện", "Mordicus Egg", "BWBC", "xe bay", "Book of Admittance", "Hatstall"]
timeline_locks:
  - "0990s: Lập Bút Lông ngỗng Chấp nhận & Sổ Ghi danh tại Hogwarts"
  - "1692: Đạo luật Bảo mật chia cắt công nghệ phù thủy khỏi công nghiệp Muggle"
  - "1935: Jocunda Sykes bay chổi Oakshaft 79 vượt Đại Tây Dương (thay tàu thủy)"
  - "1980s: Bộ Anh bác bỏ đài truyền hình BWBC (luận thuyết Mordicus Egg)"
---

# 29 QUYỀN NĂNG MA THUẬT, XUNG ĐỘT CÔNG NGHỆ ĐIỆN & CƠ CHẾ TUYỂN SINH HOGWARTS

## I. 7 NĂNG LỰC HIẾM & GIỚI HẠN CỨNG
| Năng lực | Nguồn | Giới hạn cứng & Cái giá | Nhân vật & Ngoại lệ Canon |
| :--- | :---: | :--- | :--- |
| **1. `Parseltongue`** *(Xà ngữ)* | Bẩm sinh / Mảnh hồn | Cộng đồng kỳ thị (coi là Hắc ám). Không tự học được (*Ron chỉ bắt chước âm `"Open"`*; *Isolt Sayre hiểu nhưng không nói được*). | Slytherin, Gaunts, Voldemort, Harry *(mất sau 1998)*, Delphini `[Q8]`, Rionach Steward. **Dumbledore hiểu nhưng không nói**; **Nagini niệm được chú bằng Xà ngữ**. |
| **2. `Metamorphmagus`** | Bẩm sinh | Bộc lộ vài giờ sau sinh; đổi diện mạo/tuổi/giới dạng người (*chưa rõ hóa thú*). **Sốc/trầm cảm nặng làm tắt tạm thời** (*Tonks 1996*). | Nymphadora Tonks & Teddy Lupin (`11/04/1998`). |
| **3. `Animagus`** | Học + Nghi lễ | 1 loài cố định khớp bản chất (không tự chọn); giữ 100％ trí người; không đăng ký = **án Azkaban**. Phổ biến ở Uagadou (châu Phi). | McGonagall, James, Sirius, Peter, Rita Skeeter, Mudiwa Onai `[HL]` (`7` người đăng ký TK 20). |
| **4. `Obscurial / Obscurus`** | Chấn thương + Tự đè nén phép | Năng lượng ký sinh tàn phá; **đa số chết <10t**. Tách khỏi vật chủ -> vật chủ chết (*bé Sudan 1926*). Harry không bị vì Dursley giấu tiệt sự tồn tại phép thuật. | Credence Barebone *(sống lâu nhờ ma lực khổng lồ)*, bé gái Sudan, Ariana Dumbledore *(sống tới 14t, mô tả trùng khít `[T1]`)*. |
| **5. `Maledictus`** `[FB2]` | Huyết nguyền mẹ→con gái | Khác *Animagus*: ban đầu biến qua lại, dần **kẹt vĩnh viễn thành thú không thể hoàn nguyên**. | Nagini *(1920s còn dạng người ở Circus Arcanus)*. |
| **6. `Legilimency / Occlumency`** | Học *(hiếm: bẩm sinh)* | Giao tiếp mắt là chìa khóa; thâm nhập thô bạo phá hủy vĩnh viễn não nạn nhân (*Bertha Jorkins*). | Thiên phú: Queenie Goldstein `[FB]`. Bậc thầy: Snape, Dumbledore, Voldemort, Bellatrix, Draco. |
| **7. `Seer`** *(Tiên tri)* | Bẩm sinh (*Inner Eye*) | Tiên tri thật chỉ bật khi mất ý thức nhập thần, xong quên sạch; **vẫn có thể hiểu sai** (*Grindelwald hiểu nhầm thị kiến Obscurial*). | Cassandra & Sybill Trelawney, Grindelwald, Mudiwa Onai. |

## II. 22 QUYỀN NĂNG & HIỆN TƯỢNG CÒN LẠI (ĐỦ 29/29)
```yaml
powers_8_to_29:
  08_Amortality:          "Phi sinh phi tử (Dementor, Boggart, Poltergeist) — không chịu cái chết sinh học."
  09_Immortality:         "Thuốc Trường sinh (Flamel 665t / Perenelle 658t -> mất dần khi hủy đá) | Máu Bạch kỳ mã (kéo dài nửa mạng bị nguyền)."
  10_Possession:          "Ký sinh hồn vào vật sống (Voldemort sau gáy Quirrell gây mùi thối -> át bằng tỏi; Nhật ký Riddle hút sinh khí Ginny gây mất trí từng chặng)."
  11_Apparition:          "Dịch chuyển nổ 'crack'; rủi ro Splinching; kém ổn định xuyên đại dương (trước 1935 đi tàu thủy). Gia tinh dùng tần số riêng xuyên kết giới Hogwarts."
  12_Unsupported_Flight:  "Bay tự do dạng người không vật nâng đỡ: Voldemort, Severus Snape, Delphini [Q8]."
  13_Gliding:             "Lướt không trọng lực sát đất (Dementor, Lethifold, Ghost)."
  14_Choranaptyxis:       "Phình to/thu nhỏ lấp kín không gian (Occamy; họ hàng: thằn lằn Moke co nhỏ như hạt cát -> da may túi chống trộm)."
  15_Invisibility_3Tier:  "(1) Áo Bảo bối Peverell-Potter: vĩnh cửu, kháng Accio | (2) Áo thường (lông Demiguise / Bedazzling Hex): phai & rách | (3) Disillusionment (bậc thầy như Dumbledore = tàng hình tuyệt đối) & Độc dược Tàng hình."
  16_Creature_MindRead:   "Queenie Goldstein & mắt vàng Mèo Wampus (thôi miên + Legilimency trực tiếp)."
  17_Hypnosis_Entrance:   "Điệu múa Veela (mất tự chủ nam giới), tiếng cười dụ trẻ của Erkling, khúc hát Manticore & Người cá Sirens."
  18_Precognitive_Sight:  "Demiguise thấy xác suất tương lai gần (chỉ bắt bằng hành vi phi logic); Qilin soi tâm thuần khiết & tương lai; Thunderbird cảm hiểm họa."
  19_Spell_Resistance:    "Da Rồng (điểm yếu mắt), da Graphorn (dày hơn da rồng!), Manticore, vỏ Skrewt, da dội phép Swooping Evil, lông Yeti, máu Khổng lồ."
  20_Superhuman_Strength: "Người Khổng lồ, Lai Khổng lồ (Hagrid bẻ cong nòng súng tay không), Troll, Ma cà rồng, Máu bò vàng Re'em."
  21_Petrification:       "Mắt Basilisk (trực diện=chết, gián tiếp qua gương/nước/máy ảnh/ma=hóa đá); mắt Gorgon; hơi thở/mắt Catoblepas."
  22_Animal_Comm:         "Chủ đũa Gỗ Táo giỏi giao tiếp loài vật; Kneazle (Crookshanks) nhận kẻ giả dạng & phối hợp Animagus; Cú định vị không cần địa chỉ."
  23_29_NonHuman_Resid:   "Ma thuật không đũa của Gia tinh, Yêu tinh, Pukwudgie, Genie; năng lượng tồn dư trong đũa thật tự nổ bất kiểm soát khi Muggle vung lên."
```

## III. XUNG ĐỘT CÔNG NGHỆ ĐIỆN & CƠ CHẾ TUYỂN SINH HOGWARTS
```yaml
magic_vs_muggle_tech:
  interference:    "Mật độ phép cao (Hogwarts) làm hỏng điện, vi tính, radar; bọ Chizpurfle gặm nguồn điện/phép. Tích đồ điện gia dụng trong nhà bị coi là tự thú pháp lực yếu."
  adopted_hybrids: "Ống nước & bồn cầu (TK 18 Corvinus Gaunt tận dụng che cửa Phòng chứa) | Đầu máy hơi nước Hogwarts Express (1827-35) | Radio Wireless & loa phóng thanh chạy bằng phép | Máy ảnh cơ rửa thuốc động | Ô tô & mô-tô độ bay (đội xe Bộ, Ford Anglia, mô-tô Sirius, thuần chủng lén giấu Rolls-Royce bay trong gara)."
  bwbc_1980s_ban:  "Đầu thập niên 1980 Bộ bác bỏ đài truyền hình British Wizarding Broadcasting Corporation (BWBC). GS Mordicus Egg ('The Philosophy of the Mundane'): Muggle bắt nhầm radio nghe cách tỉa Venomous Tentacula/đuổi Gnome sẽ tự cho là nghe nhầm, nhưng hình ảnh TV quá khó phủ nhận -> vỡ Đạo luật Bảo mật."

hogwarts_admissions_and_hatstall:
  quill_and_book:  "Bút Lông ngỗng Chấp nhận (nhạy bén) & Sổ Ghi danh (khắt khe, hay đóng sập cho tới khi bằng chứng phép rõ ràng — VD Neville tới lúc ông cậu Algie đánh rơi từ cửa sổ nảy tưng trên lối đi; McGonagall gọi đồ/khiển mèo/kèn túi từ vài giờ tuổi). Tự ghi mọi trẻ phép thuật Anh & Ireland; 11t gửi thư cú (gốc Muggle cử giáo sư đến nhà giải thích)."
  hatstall_5min:   "Nón Phân loại đắn đo >5 phút (~50 năm/1 ca): Minerva McGonagall (5.5p Rav/Gryf -> Gryf) & Peter Pettigrew (Gryf/Sly -> Gryf). Cận Hatstall: Filius Flitwick (Gryf/Rav -> Rav), Hermione Granger (~4p Rav/Gryf), Neville Longbottom (xin Hufflepuff -> vẫn vào Gryf)."
```

---

<a id="s07"></a>
<!-- ==================== [07] SOURCE: 03_systems/sys_time_travel_dual_rules.md ==================== -->
---
shard_id: "sys_time_travel_dual_rules"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (Tách cứng Framework A [1890-2016] vs Framework B [2020-2021 Q8])"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["Time-Turner", "Bộ Xoay Thời Gian", "du hành thời gian", "Eloise Mintumble", "Saul Croaker", "Hour-Reversal", "Theodore Nott", "dòng thời gian rẽ nhánh", "Tiên tri", "Prophecy"]
timeline_locks:
  - "1899: Tai nạn Eloise Mintumble (1402) -> Bộ đóng băng thí nghiệm du hành thời gian dài"
  - "1993-1994: Hermione dùng Time-Turner (giới hạn giờ) theo cấp phép Bộ; cứu Sirius & Buckbeak"
  - "1996-06-20: Toàn bộ Time-Turner dự trữ của Bộ bị đập vỡ tại Sở Bí Mật"
  - "2020-2021 [T3:Q8]: Kích hoạt 2 True Time-Turners bất hợp pháp tạo nhánh TL1 & TL2"
---

# QUY LUẬT KÉP DU HÀNH THỜI GIAN (`DUAL CANON`) & HỆ THỐNG TIÊN TRI

```yaml
framework_A_core_and_pottermore: # [T1:PoA + T2:Saul Croaker] — MẶC ĐỊNH 1890–2016
  mechanism:     "Bùa Hour-Reversal Charm (cực bất ổn) phong ấn trong đồng hồ cát Time-Turner: 1 vòng xoay = lùi 1 giờ."
  safe_cap:      "~5 GIỜ tối đa. Vượt quá gây nghịch lý & tổn thương thời-không nghiêm trọng."
  causal_model:  "Vòng lặp khép kín (Closed Loop) — mọi việc đã xảy ra vốn luôn nằm trong dòng chính. CẤM để bản thể quá khứ nhìn thấy mình (dễ hóa điên/tự tấn công)."
  mintumble_1899:
    actor:       "Eloise Mintumble (Bất khả ngôn Sở Bí Mật, mất 1899)."
    incident:    "Kẹt 5 ngày ở năm 1402 -> kéo về 1899, cơ thể LÃO HÓA 5 THẾ KỶ -> chết tại St. Mungo."
    fallout:     "Ít nhất 25 hậu duệ người bà gặp năm 1402 biến mất ('un-born' — chưa từng sinh ra). Thứ Ba sau đó kéo dài 60 giờ (2.5 ngày), Thứ Năm chỉ trôi trong 4 giờ -> đình chỉ vĩnh viễn nghiên cứu thời gian xa."
  destruction:   "20/06/1996: Tủ Time-Turner Sở Bí Mật vỡ sạch."

framework_B_cursed_child_2020: # [T3:Q8] — CHỈ KÍCH HOẠT Ở ERA_2020+ HOẶC KHI BẬT Q8
  maker:         "Theodore Nott chế tạo bí mật theo đơn đặt hàng của Lucius Malfoy."
  prototype:     "Bị Bộ tịch thu, cất tại văn phòng Bộ trưởng Hermione (Thư viện Vũ khí hóa): nhảy lùi hàng chục năm (1994/1995/1981) NHƯNG GIỚI HẠN CỨNG 5 PHÚT rồi tự giật văng về hiện tại."
  true_version:  "Draco Malfoy giữ làm di vật bí mật tại Phủ Malfoy: KHÔNG giới hạn 5 phút, chủ động quay về hiện tại bất cứ lúc nào."
  causal_model:  "ĐA DÒNG THỜI GIAN RẼ NHÁNH (Alternate Timelines) — đổi biến cố lớn ghi đè hiện tại: TL0_PRIME | TL1_ALT_RON_PADMA (sửa Vòng 1 1994) | TL2_ALT_VOLDEMORT_WINS (sửa Vòng 2 1995 -> Cedric hóa Tử thần giết Neville, Harry tử trận, Umbridge Hiệu trưởng, Snape còn sống) | 1981_INCURSION."

divination_and_prophecy_mechanics:
  true_prophecy: "Bật ra vô thức ở Seer thật (Trelawney chỉ có 2 lần thật: 1980 về Voldemort-Harry/Neville & 06/1994 về Đuôi Trùn); xong quên sạch. Quả cầu tại Sảnh Tiên tri chỉ cho phép người được nhắc trực tiếp chạm vào (kẻ khác hóa điên)."
  branches_all:  "Tessomancy (lá trà), Palmistry (chỉ tay), Crystal-gazing (cầu pha lê), Astrology (chiêm tinh), Dream Interpretation (giải mộng), Cartomancy (bài), Fire-omens (lửa), Centaur Mallowsweet smoke (nhân mã), + 6 nhánh phụ: Ichthyomancy (cá) | Lithomancy (đá) | Myomancy (chuột) | Numerology (con số) | Ornithomancy (chim — Gulliver Pokeby) | Xylomancy (cành khô)."
```
