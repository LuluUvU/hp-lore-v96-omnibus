# BUNDLE: B01 (`b01_core_boot.md`) | SCOPE: PRELOAD_T0
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B01-FFFB3D
# BUNDLE_TRIGGERS: BOOT, /check, /lulu, luật nền, tiền tệ, ERA_, di truyền, Squib, linh hồn, truyền tin
# INCLUDED_SHARDS: 11/11 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `00_core_world.md` | BOOT, /check, /lulu, luật nền, tiền tệ, The Trace, SOURCE_LAYER, nhân khẩu học, trang phục, công nghệ | I. PHÂN TẦNG 6 LỚP NGUỒN DỮ LIỆU (SOURCE_LAYER) \| II. CÁC QUY LUẬT NỀN TẢNG CỦA PHÉP THUẬT \| III. ĐẠO LUẬT BẢO MẬT, BÙA DẤU VẾT (THE TRACE) & QUY CHUẨN XÃ HỘI \| IV. KINH TẾ, 3 HỆ TIỀN TỆ & MÔ HÌNH NHÂN KHẨU HỌC | `~2,776` |
| [`02`](#s02) | `01_eras/era_0990_1692_founders_statute.md` | ERA_0990, Sáng lập, Founders, Trung cổ, Wizards' Council, Hội đồng Pháp sư, săn phù thủy, 1612, 1627, 1631, 1689, 1692, Đạo luật Bảo mật | KHÓA THỜI ĐẠI 8 TRỤC: ERA_0990_1692 (THỜI SÁNG LẬP → ĐẠO LUẬT BẢO MẬT) \| YAML: world_era_lock_blueprint | `~1,954` |
| [`03`](#s03) | `01_eras/era_1890_legacy.md` | ERA_1890, Hogwarts Legacy, 1890, Phineas Nigellus, Ranrok, Rookwood, Sebastian Sallow, Ominis Gaunt, Ma thuật Cổ đại, Eloise Mintumble, 1899, Ariana, Henry Potter | KHÓA THỜI ĐẠI 8 TRỤC: ERA_1890_LEGACY (1890–1925 · VICTORIA & CAO NGUYÊN SCOTLAND) \| YAML: world_era_lock_blueprint | `~1,998` |
| [`04`](#s04) | `01_eras/era_1926_1945_grindelwald.md` | ERA_1926, Fantastic Beasts, Grindelwald, Newt Scamander, MACUSA, New York 1926, Paris 1927, Berlin 1932, Bhutan, Tom Riddle, 1938, 1943, 1945, Rappaport, Armando Dippet | KHÓA THỜI ĐẠI 8 TRỤC: ERA_1926_1945 (CHIẾN TRANH GRINDELWALD & TOM RIDDLE TRẺ) \| YAML: world_era_lock_blueprint | `~1,934` |
| [`05`](#s05) | `01_eras/era_1971_1981_marauders.md` | ERA_1970, Marauders, Đạo tặc, James Potter, Lily Evans, Sirius Black, Remus Lupin, Peter Pettigrew, Snape trẻ, Regulus Black, Chiến tranh thứ nhất, 1971, 1976, 1979, 1981 | KHÓA THỜI ĐẠI 8 TRỤC: ERA_1971_1981 (THẾ HỆ ĐẠO TẶC & CHIẾN TRANH THỨ NHẤT) \| YAML: world_era_lock_blueprint | `~2,090` |
| [`06`](#s06) | `01_eras/era_1991_1998_golden.md` | ERA_1991, Golden Trio, 1991, 1992, 1993, 1994, 1995, 1996, 1997, 1998, Harry Potter, Tam Pháp Thuật, Chiến tranh thứ hai | KHÓA THỜI ĐẠI 8 TRỤC: ERA_1991_1998 (KỶ NGUYÊN VÀNG · BỘ BA HARRY–RON–HERMIONE) \| YAML: world_era_lock_blueprint | `~1,664` |
| [`07`](#s07) | `01_eras/era_1998_2007_postwar_reconstruction.md` | ERA_1998, hậu chiến, tái thiết, Kingsley Shacklebolt, Năm 8, N.E.W.T. 1999, xét xử Tử thần Thực tử, W.O.M.B.A.T., 2007, Sandbox 1998 | KHÓA THỜI ĐẠI 8 TRỤC: ERA_1998_2007 (TÁI THIẾT HẬU CHIẾN & SANDBOX 1998+) \| YAML: world_era_lock_blueprint | `~1,842` |
| [`08`](#s08) | `01_eras/era_2008_2016_postwar_awakened.md` | ERA_2008, Magic Awakened, 2008, 2014, QWC 2014, Patagonia, Teddy Lupin, Victoire Weasley, James Sirius, London Five, Ivy Warrington, Daniel Page, Cassandra Vole | KHÓA THỜI ĐẠI 8 TRỤC: ERA_2008_2016 (10 NĂM HẬU CHIẾN · MAGIC AWAKENED & QWC 2014) \| YAML: world_era_lock_blueprint | `~1,744` |
| [`09`](#s09) | `01_eras/era_2017_2021_cursed_child.md` | ERA_2020, 2017, 2019, 2020, 2021, Cursed Child, Albus Potter, Scorpius Malfoy, Rose Granger-Weasley, Delphini, Augurey, True Time-Turner, Blood Malediction, The Calamity, SOS Task Force, TL0 (+2) | KHÓA THỜI ĐẠI 8 TRỤC: ERA_2017_2021 (THẾ HỆ CON CÁI · CURSED CHILD & THE CALAMITY) \| YAML: world_era_lock_blueprint | `~1,677` |
| [`10`](#s10) | `03_systems/sys_metaphysics_soul_death.md` | di truyền, Squib, Waffling, Gamp, linh hồn, bóng ma, chân dung, Pensieve, Limbo, Aura, Ancient Magic, Blood pact, Sacrificial Protection, trái tim lông xù | SIÊU HÌNH HỌC, DI TRUYỀN, LUẬT NỀN, LINH HỒN & CỔ THUẬT MÁU \| YAML: genetics_and_squibs, fundamental_laws_and_aura, sacrificial_and_blood_magic | `~2,351` |
| [`11`](#s11) | `03_systems/sys_comms_fog_of_news_and_pulse_seeds.md` | truyền tin, Màn sương tin tức, tin đồn, World Pulse, cú đưa thư, Owl Post, Potterwatch, WWN, Daily Prophet, The Quibbler, River, Royal, Romulus, Rapier | I. MA TRẬN TỐC ĐỘ, ĐỘ BẢO MẬT & ĐỘ MÉO CỦA 9 KÊNH TRUYỀN TIN \| II. BẢN ĐỒ MẠNG TÌNH BÁO THEO PHE (WHO KNOWS FIRST?) \| III. BỘ HẠT GIỐNG WORLD-PULSE (T1–T5 / CLOCK n/N) CHO ĐỦ MỌI THỜI ĐẠI | `~3,070` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 00_core_world.md ==================== -->
---
shard_id: "00_core_world"
scope: "PRELOAD_T0"
era_lock: "ALL_ERAS (382 BC - 2026+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T5:HBO-SERIES", "T6:GAMES-PARKS"]
triggers: ["BOOT", "/check", "/lulu", "luật nền", "tiền tệ", "The Trace", "SOURCE_LAYER", "nhân khẩu học", "trang phục", "công nghệ"]
timeline_locks:
  - "1689/1692: Đạo luật Quốc tế về Bảo mật Pháp thuật -> tách hẳn khỏi xã hội Muggle vĩnh viễn"
  - "1707: Lập Bộ Pháp thuật Anh (Ulick Gamp) | 1693: Lập MACUSA (Mỹ) | 1790: Lập Bộ Pháp & Luật Rappaport"
  - "1875: Đạo luật Giới hạn Hợp lý cho Phù thủy Vị thành niên (bùa Dấu Vết / The Trace)"
  - "1998-05-02+: Cải cách bình đẳng hậu chiến dưới thời Kingsley Shacklebolt & Hermione Granger"
cross_refs: ["00_sub_indexes/idx_systems.md", "00_sub_indexes/idx_zones.md", "00_sub_indexes/idx_gates_and_sandbox.md"]
---

# HIẾN CHƯƠNG THẾ GIỚI PHÁP THUẬT (`00_CORE_WORLD`)

## I. PHÂN TẦNG 6 LỚP NGUỒN DỮ LIỆU (`SOURCE_LAYER`)
| Mã tầng | Nguồn đại diện | Quy tắc ưu tiên & xử lý xung đột |
| :--- | :--- | :--- |
| **`T1:CORE-BOOKS`** | 7 tiểu thuyết *Harry Potter* gốc + 3 sách Thư viện Hogwarts (*Beedle, Quidditch, Fantastic Beasts*). | **Xương sống mặc định.** Mọi thông số vật lý/cốt truyện lấy bản sách làm gốc (VD: Harry dùng Đũa Cơm nguội sửa đũa nhựa ruồi rồi đặt lại mộ Dumbledore; Đa Quả Dịch đổi luôn giọng nói; linh vật Ravenclaw là Đại bàng màu lam–đồng). |
| **`T2:JKR-ARCHIVE`** | Bài viết chuyên khảo của J.K. Rowling trên Pottermore / `harrypotter.com`, *W.O.M.B.A.T.* | **Mở rộng chính thống.** Bổ sung tiểu sử sâu (*McGonagall, Potter, Malfoy*), *Bốn Mươi Nguyên Bản*, 11 trường lớn, đặc tính gỗ/lõi đũa phép và tuyến *Ghost Plots*. |
| **`T3:PREQUEL-STAGE`** | Kịch bản *Fantastic Beasts 1–3* (1926–1932) & *Harry Potter and the Cursed Child* (2017–2021). | **Đã mở khóa chính thức.** Tách riêng cơ chế *Prototype/True Time-Turner* tạo dòng thời gian rẽ nhánh năm 2020–2021 khỏi luật vòng lặp 5 giờ của Quyển 3; tách riêng bản kịch bản gốc JKR vs bản chiếu rạp *FB*. |
| **`T4:WB-FILMS`** | 8 phim điện ảnh *Harry Potter* (2001–2011) & 3 phim *FB* chiếu rạp. | **Tầng biến thể thị giác.** Gắn nhãn riêng các câu chú/tình tiết chỉ có ở phim (*Oculus Reparo, Vipera Evanesca, Protego Maxima*, bẻ đôi Đũa Cơm nguội). |
| **`T5:HBO-SERIES`** | Loạt phim truyền hình *Harry Potter* của HBO (Mùa 1 khởi chiếu 25/12/2026). | **Tầng chuyển thể dài tập đương đại.** Ghi nhận cảnh mở rộng ngoài góc nhìn Harry; tách độc lập để cập nhật theo tập. |
| **`T6:GAMES-PARKS`** | *Hogwarts Legacy* (1890s), *Hogwarts Mystery* (1984–91), *Wizards Unite*, *Magic Awakened* (2008+), *Wonderbook*, *WWoHP*. | **Tầng lấp khoảng trống niên đại & thực địa.** Bổ sung 8 làng Cao nguyên 1890, *Ma thuật Cổ đại*, *Cursed Vaults*, công thức độc dược & cửa tiệm phụ. |

## II. CÁC QUY LUẬT NỀN TẢNG CỦA PHÉP THUẬT
```yaml
core_magical_physics:
  innate_genetics: "Phép thuật là bẩm sinh qua di truyền (nghiên cứu Sở Bí Mật năm 1572 & 1672); Muggle/Squib không thể học làm phép hay tự nấu độc dược (độc dược bắt buộc có thao tác đũa phép / wandwork), nhưng Muggle uống độc dược pha sẵn vẫn chịu tác dụng."
  moral_intent: "Phép thuật trung tính trên bề mặt, nhưng uy lực gắn liền ý chí (will) và ý đồ cảm xúc (intent) — VD: Lời nguyền Cruciatus chỉ gây đau tột cùng nếu người niệm thực tâm muốn hành hạ."
  waffling_first_law: "Can thiệp vào những bí ẩn sâu thẳm nhất — nguồn cội sự sống, bản chất của cái tôi — chỉ khi sẵn sàng gánh chịu hậu quả cực đoan và nguy hiểm nhất (Adalbert Waffling, Magical Theory)."
  gamps_law_transfiguration: "5 Ngoại lệ không thể tạo từ hư không — duy nhất 1/5 công bố chính thức: THỨC ĂN (có thể triệu gọi nếu biết vị trí, biến đổi, hoặc nhân đôi lượng đã có; 4 ngoại lệ còn lại chưa công bố tên chính thức)."
  death_and_love_limits: "Không một phép thuật nào hồi sinh được người chết tự nhiên (Bertrand de Pensées-Profondes); không một Tình dược nào tạo ra tình yêu đích thực (chỉ tạo si mê/ám ảnh)."
  medicine_rule: "Phù thủy chữa tức thì mọi bệnh/chấn thương tự nhiên của Muggle (cúm, gãy xương thường), nhưng tổn thương do lời nguyền Hắc ám, sinh vật huyền bí hay bùa phản phệ (Lockhart, vợ chồng Longbottom, tai George, sẹo Bill) rất dai dẳng hoặc vĩnh viễn."
  tech_interference: "Vùng tụ ma lực dày làm nhiễu thiết bị điện Muggle. Ngoại lệ được phù thủy tiếp nhận/độ phép: hệ thống ống nước & bồn cầu, tàu hơi nước Hogwarts Express, radio Wireless & loa phóng thanh chạy bằng phép, máy ảnh động, ô tô & mô-tô độ bay. Truyền hình (dự án BWBC thập niên 1980) bị Bộ cấm theo luận thuyết của Giáo sư Mordicus Egg."
```

## III. ĐẠO LUẬT BẢO MẬT, BÙA DẤU VẾT (`THE TRACE`) & QUY CHUẨN XÃ HỘI
* **Đạo luật Quốc tế về Bảo mật Pháp thuật (ký `1689`, thực thi `1692`):** Buộc toàn cầu phù thủy rút vào bí mật vĩnh viễn dưới sự giám sát của **Liên đoàn Pháp sư Quốc tế (`ICW`)** và từng Bộ Pháp thuật quốc gia *(hai thế giới không bao giờ tái hợp)*. Bộ trưởng Anh chỉ báo cáo Thủ tướng Muggle khi có nguy cơ lộ diện lớn (tội phạm vượt ngục, rồng nhập cảnh).
* **Bùa Dấu Vết (`The Trace` — Đạo luật `1875`, Đoạn C):** Tự động giám sát mọi ma thuật phát sinh xung quanh phù thủy dưới **17 tuổi** (tự tan biến đúng sinh nhật 17 tuổi; miễn phạt cho ma thuật bột phát dưới 11 tuổi và trường hợp tự vệ sinh tử theo Khoản 7). **Lỗ hổng chí mạng (`Who vs. Where`):** Chỉ báo *vị trí & loại bùa*, không phân biệt *ai niệm* → trẻ gốc Muggle bị gán tội ngay cả khi sinh vật/người khác làm phép (vụ Dobby 1992), còn trẻ gia đình phù thủy có thể lén dùng phép nếu cha mẹ làm ngơ (tạo án oan *Morfin Gaunt* 1943). Cách vượt mặt: phương tiện thuần cơ học/sinh học (chổi, Vong mã, mô-tô) hoặc uống *Dawdle Draught* gây nhiễu tín hiệu.
* **Trang phục giữa thế giới Muggle:** Phải ăn mặc chuẩn thời trang Muggle bản địa, cấm đồ tự biến đổi; tồn tại **mật mã ngầm không bắt buộc** mặc phối **tím và xanh lá** để phù thủy nhận diện nhau trên phố. Thời trang phù thủy thuần đóng băng quanh thế kỷ 17 (áo chùng, nón nhọn); phù thủy lớn tuổi rất hay gặp rắc rối khi giả trang Muggle.
* **Xã hội & Định kiến:** Không có phân biệt giới tính, ít kỳ thị xu hướng tính dục hay sắc tộc Muggle; trục phân tầng chính là **Huyết thống** (*Thuần chủng / Kẻ phản bội dòng máu / Máu lai / Gốc Muggle / Squib*) và định kiến nặng với **Người sói, Khổng lồ/Lai khổng lồ, Gia tinh, Yêu tinh**. Không có tôn giáo riêng của phù thủy (mừng Giáng sinh, Phục sinh, Halloween theo nét văn hóa).

## IV. KINH TẾ, 3 HỆ TIỀN TỆ & MÔ HÌNH NHÂN KHẨU HỌC
```yaml
currencies_and_demographics:
  uk_currency_gringotts:
    units: "1 Galleon (vàng) = 17 Sickles (bạc) = 493 Knuts (đồng) | 1 Sickle = 29 Knuts (không dùng hệ thập phân)."
    muggle_fx: "~164 Knuts ≈ £1 Bảng Anh (mốc tham chiếu 2001 -> ~£5/Galleon); Yêu tinh Gringotts đổi tiền Muggle cho gia đình gốc Muggle."
  international_currencies:
    usa_macusa: "Dragot (xu bát giác & tròn mệnh giá 1, 1/2, 1/4) và tiểu đơn vị Sprink."
    france:     "Bezant."
  demographics_model:
    uk_1990s:   "Ước lượng vận hành RP hợp lý: 12.000–15.000 phù thủy Anh & Ireland (~1 phù thủy : 3.827 Muggle; khớp với ~1.000 học sinh Hogwarts quy mô tổng thể, Bộ Pháp thuật hàng trăm nhân sự & sân World Cup 100.000 chỗ; ghi nhận JKR từng ước chừng miệng ~3.000)."
    global:     "~1,38 triệu phù thủy toàn cầu thập niên 1990 (~2,16 triệu năm 2026 theo cùng tỷ lệ)."
    class_note: "Thịnh vượng chủ yếu dựa vào thừa kế gia sản (Gringotts) hơn là lương công chức; Bộ Pháp thuật là đơn vị tuyển dụng lớn nhất Anh Quốc."
```

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 01_eras/era_0990_1692_founders_statute.md ==================== -->
---
shard_id: "era_0990_1692_founders_statute"
scope: "ON_DEMAND"
era_lock: "0990 - 1692 (Thời Sáng lập, Trung cổ & Tiền Bảo mật)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_0990", "Sáng lập", "Founders", "Trung cổ", "Wizards' Council", "Hội đồng Pháp sư", "săn phù thủy", "1612", "1627", "1631", "1689", "1692", "Đạo luật Bảo mật"]
timeline_locks:
  - "0990s: Lập Hogwarts, Uagadou, Castelobruxo, Hogsmeade | 1269: Snidget -> Snitch Vàng | 1294: Tam Pháp Thuật"
  - "1362/1368: Cấm Quidditch cách thị trấn Muggle 50 -> 100 dặm | 1473: World Cup đầu | 1474: Gringotts"
  - "1612: Nổi loạn Yêu tinh Hogsmeade | 1627: Lập Ilvermorny | 1631: Code of Wand Use | 1689/1692: Đạo luật Bảo mật"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_0990_1692` (THỜI SÁNG LẬP → ĐẠO LUẬT BẢO MẬT)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    government:  "CHƯA có Bộ Pháp thuật Anh (1707 mới lập!) -> quản lý bởi Hội đồng Pháp sư (Wizards' Council / Warlock's Council). Lãnh đạo tiêu biểu: Barberus Bragge (1269), Burdock Muldoon (TK 14 [FB] / 1448-50 [Thẻ]), Elfrida Clagg (TK 14 [FB] / TK 17 [Thẻ]), Cordelia Misericordia."
    global:      "Cuối TK 17 thành lập Liên đoàn Pháp sư Quốc tế (ICW) để ký Đạo luật Bảo mật (1689, thực thi 1692). Bắc Mỹ chưa có MACUSA (lập 1693) -> bị lũ lính đánh thuê Scourers hoành hành."
    major_shift: "Từ chung sống công khai bên cạnh Muggle (một số gia tộc như Malfoy phục vụ triều đình/quý tộc Muggle!) chuyển sang rạn nứt dữ dội vì nạn săn phù thủy TK 14–17 -> rút vào bóng tối vĩnh viễn năm 1692."

  02_Law_and_Enforcement:
    statute:     "TRƯỚC 1692: KHÔNG có Đạo luật Bảo mật, KHÔNG có Bùa Dấu Vết (1875), KHÔNG có án chung thân 3 Lời nguyền Cấm (1717), KHÔNG có Azkaban làm nhà tù Bộ (1718 — đảo chỉ là sào huyệt của Ekrizdis TK 15!)."
    active_laws: "1362/1368: Cấm Quidditch trong 50->100 dặm quanh thị trấn Muggle | TK 14: Elfrida Clagg cấm săn chim Snidget Vàng | 1538: Cấm dùng đũa trên sân Quidditch | 1631: Code of Wand Use cấm sinh vật phi nhân giữ đũa | TK 16-17: Balfour Blane lập Ủy ban Bùa chú Thử nghiệm."

  03_Magic_and_Tech_Lock:
    NOT_INVENTED_YET:
      - "CHƯA CÓ Lumos & Nox (phát minh năm 1772 -> phải dùng đuốc, nến, đèn lồng hoặc bùa lửa!)."
      - "CHƯA CÓ Reparo (phát minh <=1754) & Bùa Nệm chổi Cushioning Charm (1820 -> cưỡi chổi cực đau ê mông/trĩ!)."
      - "CHƯA CÓ Hogwarts Express (1827-35), Sân ga 9¾ (1849-55), ống nước bồn cầu hiện đại tại Hogwarts (TK 18 -> Phòng chứa vẫn là cửa sập thô!), Đài Wireless hay Độc dược Bả Sói."
    AVAILABLE: "Bột Floo (Ignatia Wildsmith, 1227-1320) | Wingardium Leviosa (từ 1544, Jarleth Hobart) | Expelliarmus (1379, Elizabeth Smudgling) | Protego (<=1484, Hannah Cockleford) | Flame-Freezing Charm (Wendelin Quái dị TK 14) | Độc dược cổ (Linfred TK 12, Zygmunt Budge TK 16, Gunhilda chữa Đậu rồng TK 16-17) | Đũa phép lõi cũ (tóc Kelpie, râu Troll, cọng Dittany vẫn còn phổ biến!) | Chổi gỗ tần bì thô sơ."

  04_Society_and_Class_Gravity:
    tensions:    "Salazar Slytherin ly khai Hogwarts vì bất đồng tuyển gốc Muggle -> để lại Phòng chứa Bí mật. Đỉnh điểm kỳ thị Yêu tinh sau luật cấm đũa 1631 (Đại nổi loạn 1612 tại Hogsmeade) và 2 hội nghị phân loại Being/Beast vỡ trận của Muldoon & Clagg."
    muggle_view: "Phù thủy bị Muggle săn đốt ở châu Âu & Salem (1692); từ miệt thị bài Muggle TK 17 (Brutus Malfoy 1675 'Warlock at War': Mud-dipper, Dung-licker, Scum-sucker)."

  05_Economy_and_Transit:
    transit:     "Đi bộ, cưỡi ngựa, xe ngựa, thuyền buồm, Mạng Floo (từ TK 13), chổi bay thô sơ (1 tốc độ, 0 đệm!), Độn thổ."
    economy:     "Trao đổi hàng hóa (barter — đổi chổi lấy thuốc TK 12) -> Ngân hàng Gringotts mở năm 1474; giá 1 Galleon cực lớn (150G năm 1269 là gia tài khổng lồ!). Tiệm cổ: Ollivander (382 TCN), Mr Mulpepper (1106), Slug & Jiggers (1207), Cái Vạc Lủng (đầu TK 16), Cosme Acajor Paris (1614)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:    "Học sinh tự tới trường bằng chổi/ngựa/xe/Floo; chưa có hệ thống ống nước hiện đại (phù thủy xưa giải quyết tại chỗ rồi niệm Evanesco! [T2:JKR]). Hiệu trưởng cổ: 4 Nhà sáng lập -> Phyllida Spore (<1408) -> Edessa Sakndenberg (<1503) -> Fytherley Undercliffe (<1531) -> Niamh Fitzgerald (Tudor)."
    global:      "Uagadou, Castelobruxo, Beauxbatons, Durmstrang, Mahoutokoro đã hoạt động; Ilvermorny lập năm 1627 (Isolt Sayre & James Steward)."

  07_Active_Cast_and_Factions:
    notables:    "4 Nhà sáng lập | 3 anh em Peverell (TK 13) | Nicolas & Perenelle Flamel (từ ~1326) | Beedle Người Hát Rong (TK 15) | Sir Nicholas (hành hình 31/10/1492) | Nhóm The Keepers (Tudor) | Zygmunt Budge (TK 16) | Isolt Sayre, James Steward, Gormlaith Gaunt & Pukwudgie William (1620s-1635) | Brutus Malfoy (1675) | Mungo Bonham & Gunhilda de Gorsemoor."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:  "CẤM 100％: Bộ Pháp thuật Anh (1707), Azkaban nhà tù Bộ (1718), Lumos (1772), Reparo (1754), Hogwarts Express (1827), The Trace (1875), Grindelwald, Voldemort, Harry Potter!"
    rp_hooks:    "1. Mâu thuẫn 4 Nhà sáng lập & bí ẩn Salazar bỏ đi | 2. Điều tra Nổi loạn Yêu tinh 1612 tại Hogsmeade | 3. Hành trình vượt Đại Tây Dương lập Ilvermorny & đối đầu Gormlaith Gaunt (1627-35) | 4. Cuộc tranh luận sống còn trước ngày ký Đạo luật Bảo mật 1689/1692!"
```

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 01_eras/era_1890_legacy.md ==================== -->
---
shard_id: "era_1890_legacy"
scope: "ON_DEMAND"
era_lock: "1890 - 1925 (Thời Đại Hogwarts Legacy · Hậu Victoria & Thế Chiến I)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_1890", "Hogwarts Legacy", "1890", "Phineas Nigellus", "Ranrok", "Rookwood", "Sebastian Sallow", "Ominis Gaunt", "Ma thuật Cổ đại", "Eloise Mintumble", "1899", "Ariana", "Henry Potter"]
timeline_locks:
  - "1865-1903: Faris 'Spout-Hole' Spavin làm Bộ trưởng (38 năm!) | 1890-91: Nổi dậy Ranrok & Victor Rookwood"
  - "1892: Đại nổi loạn Sasquatch (Mỹ) | 1899: Thảm họa thời gian Eloise Mintumble & bi kịch Ariana Dumbledore"
  - "1903-1912: Venusia Crickerly (chết vì Mandrake 1912) | 1912-1923: Archer Evermonde (Thế chiến I)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1890_LEGACY` (`1890–1925` · VICTORIA & CAO NGUYÊN SCOTLAND)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Faris 'Spout-Hole' Spavin (1865-1903, tại vị 38 năm!) -> Venusia Crickerly (1903-1912, cựu Thần Sáng, mất vì tai nạn Mandrake) -> Archer Evermonde (1912-1923, cấm phù thủy Anh giúp Muggle trong Thế chiến I — bị cụ cố Henry Potter phản đối công khai!) -> Lorcan McLaird (1923-1925)."
    hogwarts_ht:  "Phineas Nigellus Black (1847-1925 — cụ tổ nhà Black, Hiệu trưởng bị ghét nhất lịch sử; năm 1890 ra lệnh HỦY MÙA GIẢI QUIDDITCH Hogwarts sau tai nạn của 1 thuần chủng!)."
    crises:       "1890-91: Cuộc nổi dậy vũ trang của Yêu tinh cực đoan Ranrok liên minh băng Victor Rookwood | 1892: Đại nổi loạn Sasquatch tại Mỹ | 1899: Thảm họa thời gian Eloise Mintumble & mùa hè đẫm máu của nhà Dumbledore + Grindelwald tại Godric's Hollow."

  02_Law_and_Enforcement:
    active_laws:  "Đạo luật Bảo mật (1692), 3 Lời nguyền Cấm (1717), Azkaban (1718), 3 Phân bộ Grogan Stump (1811), Bùa Dấu Vết The Trace (1875), Luật Rappaport tại Mỹ (1790-1965)."
    enforcement:  "Sĩ quan Ruth Singer trực Hogsmeade (1890); năm 1894 cấm bắn tên ăn mừng Quidditch; từ 1896 không ai gian lận O.W.L. trót lọt; sau 1899 Bộ đóng băng thí nghiệm du hành thời gian xa."

  03_Magic_and_Tech_Lock:
    ACTIVE_ERA_SPECIALS: "Ma thuật Cổ đại (Ancient Magic — invoked/imbued, học sinh 'nở muộn' Năm 5 thấy vết khói xanh & kho Keepers) | Bùa cổ Levioso [HL] | Độc dược Edurus, Focus, Maxima, Thunderbrew, Wiggenweld (Yarrow), Invisibility (1 phút) | Túi Nab-sack & Vivarium | Mạng 86 ngọn Lửa Floo Cao nguyên."
    NOT_INVENTED_YET:
      - "CHƯA CÓ: Chổi Cleansweep (1926), Comet (1929), Nimbus (1967), Firebolt (1993) — thời này dùng Oakshaft 79 (1879), Moontrimmer (1901) & chổi tốc độ vừa!"
      - "CHƯA CÓ: Độc dược Sleekeazy (1926), Wolfsbane (sau 1975), Chụp tai cách âm Thảo dược (1890s GS Garlick nhét BÔNG GÒN vào tai xử lý Mandrake!), Bùa của Hoàng tử Lai (1970s), Quidditch World Cup hiện đại hay Weasleys' Wizard Wheezes."
      - "Cây Liễu Roi (Whomping Willow) CHƯA ĐƯỢC TRỒNG (~1971 mới trồng!)."

  04_Society_and_Class_Gravity:
    atmosphere:   "Hậu Victoria trang trọng nhưng rạn nứt giai cấp: quý tộc thuần chủng (Black, Gaunt) coi thường gốc Muggle & Yêu tinh; Yêu tinh căm phẫn bị tước quyền dùng đũa từ 1631 nên nhóm cực đoan Ranrok bùng nổ; săn trộm sinh vật (Poachers) hoành hành Cao nguyên."

  05_Economy_and_Transit:
    transit:      "Hogwarts Express (1827-35) & Sân ga 9¾ (1849-55) đã vận hành; xe ngựa bay Thestral, Mạng Floo, chổi đời cũ; vượt Đại Tây Dương phải đi TÀU THỦY (mãi 1935 mới bay chổi vượt biển!)."
    local_hubs:   "11 làng Cao nguyên Scotland (14 vùng Highlands: Aranshire, Bainburgh, Brocburrow, Cragcroft, Feldcroft, Irondale, Keenbridge, Lower/Upper Hogsfield, Marunweem, Pitt-Upon-Ford) + Hogsmeade 1890s (J. Pippin's 1753, Dogweed & Deathcap, Brood & Peck, Spintwitches, Ba Cây Chổi của Sirona Ryan!)."

  06_Hogwarts_and_Global_Schools:
    staff_1890:   "Phineas Nigellus Black (HT), Matilda Weasley (Phó HT/Biến), Abraham Ronen (Bùa/Sly), Aesop Sharp (Dược/cựu Auror), Dinah Hecat (DADA/cựu Bất khả ngôn), Mirabel Garlick (Thảo dược), Satyavati Shah (Thiên văn), Bai Howin (môn Beasts — chưa đổi tên thành CoMC!), Mudiwa Onai (Tiên tri/cựu GV Uagadou), Chiyo Kogawa (Bay/cựu HS Mahoutokoro), Eleazar Fig (Lý thuyết PT), Cuthbert Binns (Lịch sử), Gladwin Moon (Giám thị), Agnes Scribner (Thủ thư), Noreen Blainey (Y tá)."
    student_note: "Albus Dumbledore nhập học Hogwarts năm 1892 (tốt nghiệp 1899 với loạt giải Barnabus Finkley & Huy chương Vàng Cairo!)."

  07_Active_Cast_and_Factions:
    factions:     "Ranrok's Loyalists | Rookwood's Gang (Ashwinders & Poachers) | The Keepers (4 chân dung Tudor) | Gia tộc Sallow & Gaunt (Ominis)."
    peers_1890:   "Sebastian & Anne Sallow (Feldcroft), Ominis Gaunt (mù bẩm sinh, Xà khẩu, chán ghét Hắc thuật!), Poppy Sweeting (Hufflepuff), Natsai Onai (Gryffindor từ Uagadou), Amit Thakkar, Imelda Reyes, Leander Prewett, Garreth Weasley, Deek (gia tinh Phòng Yêu Cầu)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Voldemort (chưa sinh tới 1926!), Tử thần Thực tử, Hội Phượng hoàng, Cây Liễu Roi, Độc dược Bả Sói, Cleansweep/Nimbus/Firebolt, Bản đồ Đạo tặc, Harry/Ron/Hermione!"
    rp_hooks:     "1. Học sinh chuyển cấp Năm 5 'nở muộn' điều tra kho Ma thuật Cổ đại | 2. Giải oan/truy vết kẻ thật sự nguyền Anne Sallow (Victor Rookwood) | 3. Săn lùng băng Poachers cứu sinh vật 11 làng Cao nguyên | 4. Mùa hè định mệnh 1899 tại Godric's Hollow (Albus, Aberforth, Ariana & Grindelwald!)."
```

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 01_eras/era_1926_1945_grindelwald.md ==================== -->
---
shard_id: "era_1926_1945_grindelwald"
scope: "ON_DEMAND"
era_lock: "1926 - 1945 (Chiến Tranh Grindelwald & Thời Học Sinh Tom Riddle)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS"]
triggers: ["ERA_1926", "Fantastic Beasts", "Grindelwald", "Newt Scamander", "MACUSA", "New York 1926", "Paris 1927", "Berlin 1932", "Bhutan", "Tom Riddle", "1938", "1943", "1945", "Rappaport", "Armando Dippet"]
timeline_locks:
  - "1926-12: Khủng hoảng Obscurus NY; 31/12/1926 Tom Riddle chào đời | 1927: Paris & Place Cachée"
  - "1930s: Pure-Blood Directory (Sacred 28) | 1932: Berlin, Walk of the Qilin (Bhutan) & vỡ Khế ước Máu"
  - "1935: Jocunda Sykes bay chổi vượt Đại Tây Dương | 1938-1945: Tom Riddle học Hogwarts (1943 mở Phòng chứa & giết nhà Riddle)"
  - "1945: Trận quyết đấu lịch sử Albus Dumbledore vs Gellert Grindelwald -> kết thúc chiến tranh"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1926_1945` (CHIẾN TRANH GRINDELWALD & TOM RIDDLE TRẺ)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Hector Fawley (1925-1939 — bị mất chức vì thiếu cứng rắn với Grindelwald) -> Leonard Spencer-Moon (1939-1948 — hợp tác chặt với Thủ tướng Muggle Winston Churchill suốt Thế chiến II & đánh bại Grindelwald)."
    us_icw_de:    "Mỹ: Chủ tịch MACUSA Seraphina Picquery (1920-1928) | Đức & ICW (1932): Bộ trưởng Đức kiêm Supreme Mugwump Anton Vogel (thân Grindelwald) -> ứng viên Liu Tao (TQ) & Vicência Santos (Brazil)."
    hogwarts_ht:  "Armando Dippet (Hiệu trưởng; Dumbledore dạy DADA 1927 [FB2] -> chuyển Trưởng khoa Biến hình thập niên 1930s-40s!)."

  02_Law_and_Enforcement:
    usa_strict:   "Mỹ áp đặt LUẬT RAPPAPORT (1790-1965) cực khắc nghiệt: CẤM tuyệt đối kết bạn/kết hôn với No-Maj; CẤM trẻ <11t giữ đũa & HS Ilvermorny phải nộp đũa lại trường mỗi hè tới 17t! Buồng tử hình Death Potion dưới tòa Woolworth."
    uk_europe:    "Lệnh cấm xuất cảnh với Newt Scamander (1927); kiểm soát gắt Đạo luật Bảo mật giữa bóng đen Thế chiến II (1939-1945) & phong trào tuyên truyền thuần chủng Sacred 28 thập niên 1930s."

  03_Magic_and_Tech_Lock:
    NEW_IN_ERA:   "1926: Sleekeazy's Hair Potion (Fleamont Potter) & chổi Cleansweep 1 | 1927: Xuất bản lần đầu 'Fantastic Beasts and Where to Find Them' (Newt Scamander) | 1929: Comet 140 (Bùa phanh Horton-Keitch) | 1935: Bay chổi vượt Đại Tây Dương | 1943: Tom Riddle mở Phòng chứa Bí mật & tạo Horcrux đầu tiên (Nhật ký/Nhẫn)."
    NOT_YET:      "CHƯA CÓ: Nimbus (1967), Firebolt (1993), Độc dược Bả Sói Wolfsbane, Lệnh cấm Phối giống Thực nghiệm (1965), Cây Liễu Roi (~1971), Lời nguyền ghế DADA (Galatea Merrythought dạy yên ổn ~50 năm tới 1945!), Bản đồ Đạo tặc, Weasleys' Wizard Wheezes."

  04_Society_and_Class_Gravity:
    ideology:     "Căng thẳng cực độ giữa lý tưởng 'For the Greater Good' (Grindelwald — phù thủy cai trị Muggle để ngăn Thế chiến hạt nhân/đại chiến) vs bảo vệ Đạo luật Bảo mật. Tại Anh, tài liệu 'Pure-Blood Directory' (Cantankerus Nott) kích động chủ nghĩa thuần chủng."
    usa_hate:     "Hội Salem Đệ Nhị (Mary Lou Barebone) rải truyền đơn săn phù thủy ngay giữa New York 1926."

  05_Economy_and_Transit:
    currencies:   "3 hệ tiền hoạt động song song: Galleon/Sickle/Knut (Anh) | Dragot/Sprink (Mỹ) | Bezant (Pháp)."
    transit:      "Tàu thủy vượt Đại Tây Dương (Newt sang NY 1926), Khóa Cảng quốc tế (tới Paris/Bhutan), xe bay MACUSA, Hogwarts Express. Quán rượu lậu ngầm: The Blind Pig (NY 1926, yêu tinh Gnarlak); Phố thương mại Pháp: Place Cachée (Paris 1927)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:     "Dippet làm HT, Dumbledore (Biến hình), Horace Slughorn (Độc dược, sáng lập Slug Club thời Tom Riddle!), Galatea Merrythought (DADA), Ogg (Người giữ khóa; Hagrid làm phụ tá sau khi bị đuổi Năm 3 năm 1943!). [Lưu ý xung đột tầng nguồn: T3:FB2 có cameo Minerva McGonagall dạy năm 1927, lệch với mốc sinh 1935 ở T2:Pottermore]."
    global:       "Ilvermorny (GS Eulalie Hicks), Beauxbatons, Durmstrang (từng đuổi Grindelwald 16t)."

  07_Active_Cast_and_Factions:
    prequel_1926_32: "Newt & Theseus Scamander, Tina & Queenie Goldstein, Jacob Kowalski (No-Maj), Leta Lestrange (mất 1927), Yusuf Kama, Credence Barebone (Aurelius), Nagini (còn dạng người Maledictus 1927!), Nicolas Flamel (Paris), Albus & Aberforth Dumbledore, Gellert Grindelwald, Vinda Rosier, Bunty."
    hogwarts_1938_45: "Tom Marvolo Riddle (Slytherin, Huynh trưởng -> Thủ lĩnh Nam sinh, nhóm Knights of Walpurgis sơ khai: Avery, Lestrange, Mulciber, Nott, Rosier!), Rubeus Hagrid (Gryffindor -> đuổi học 1943), Myrtle Warren (chết 05/1943), Walburga & Orion Black, Abraxas Malfoy, Morfin & Marvolo Gaunt (1943)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Tên gọi 'Tử thần Thực tử' công khai (thời này mới là Knights of Walpurgis kín), Hội Phượng hoàng, Dấu hiệu Hắc ám trên trời, nhóm Đạo tặc, Harry/Ron/Hermione, Cây Liễu Roi, Luật bãi bỏ Rappaport (1965)!"
    rp_hooks:     "1. Truy bắt sinh vật sổng vali & điều tra Obscurus giữa New York 1926 | 2. Đột nhập Bộ Pháp thuật Pháp & cuộc họp Père-Lachaise Paris 1927 | 3. Cùng học tại Hogwarts 1942-43 cạnh học sinh mẫu mực đầy nguy hiểm Tom Riddle | 4. Chiến dịch châu Âu 1945 tiến tới quyết đấu Dumbledore vs Grindelwald."
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 01_eras/era_1971_1981_marauders.md ==================== -->
---
shard_id: "era_1971_1981_marauders"
scope: "ON_DEMAND"
era_lock: "1971 - 1981 (Thế Hệ Đạo Tặc & Chiến Tranh Pháp Thuật Thứ Nhất)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS"]
triggers: ["ERA_1970", "Marauders", "Đạo tặc", "James Potter", "Lily Evans", "Sirius Black", "Remus Lupin", "Peter Pettigrew", "Snape trẻ", "Regulus Black", "Chiến tranh thứ nhất", "1971", "1976", "1979", "1981"]
timeline_locks:
  - "1968: Biểu tình Quyền Á phù thủy & bạo loạn thuần chủng | 1971-09-01: Nhóm Đạo tặc, Lily & Snape nhập học; trồng Cây Liễu Roi"
  - "1974-75: 3 Đạo tặc hóa Animagus & vẽ Bản đồ; Bộ trưởng Eugenia Jenkins từ chức (1975) -> Harold Minchum; Gilderoy Lockhart nhập học 01/09/1975"
  - "1976: Trò đùa Lều Hét & Ký ức tệ nhất của Snape (06/1976) | 1979: Regulus đánh tráo Mề đay; James & Lily kết hôn"
  - "1980: Lời Tiên tri Trelawney; Millicent Bagnold làm Bộ trưởng; Harry & Neville chào đời (31/07 & 30/07)"
  - "1981-10-31: Đêm Halloween Godric's Hollow -> Voldemort mất xác, Sirius vào Azkaban, kết thúc Chiến tranh 1"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1971_1981` (THẾ HỆ ĐẠO TẶC & CHIẾN TRANH THỨ NHẤT)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Eugenia Jenkins (1968-1975 — xử lý biểu tình Quyền Á phù thủy 1968 [Idris Oakby] & bạo loạn thuần chủng, bị ép từ chức 1975 vì không chặn nổi Voldemort) -> Harold Minchum (1975-1980 — phái cứng rắn tăng cường Giám ngục Azkaban) -> Millicent Bagnold (1980-1990)."
    dmle_hawk:    "Bartemius Crouch Sr. (Trưởng DMLE) áp dụng biện pháp sắt: cho phép Thần Sáng dùng 3 Lời nguyền Không thể Tha thứ, tống giam không xét xử (Sirius Black 11/1981!)."
    hogwarts_ht:  "Albus Dumbledore (nhậm chức ~1956–1966 -> thành trì an toàn nhất nước Anh giữa chiến tranh)."

  02_Law_and_Enforcement:
    laws:         "Đạo luật Bảo mật, The Trace (1875), Lệnh Cấm Phối giống (1965), Luật Rappaport Mỹ ĐÃ BÃI BỎ (1965!). Cuối thập niên 1970: thiết quân luật ngầm, cấp phép Thần Sáng bắn giết / dùng Unforgivables lên Tử thần Thực tử."
    secrecy_war:  "Muggle thấy sương mù, mất tích & vụ nổ kỳ lạ; Bộ liên tục cử Obliviators bịt miệng."

  03_Magic_and_Tech_Lock:
    CRITICAL_NOT_YET:
      - "CHƯA CÓ Độc dược Bả Sói (Wolfsbane Potion — Damocles Belby phát minh SAU giữa thập niên 1970s!) -> Remus Lupin KHÔNG có thuốc giữ lý trí lúc trăng tròn -> buộc phải giam tại Lều Hét & cần 3 Animagus bầu bạn!"
      - "CHƯA CÓ: Firebolt (1993), Nimbus 2000/2001 (1991-92 — thời này đỉnh cao là Nimbus 1000/1500/1700!), Weasleys' Wizard Wheezes (1996), Đạo luật chống Người sói Umbridge (1993), Bùa Taboo (1997)."
    NEW_IN_ERA:   "Cây Liễu Roi vừa trồng (~1971) | Bản đồ Đạo tặc (~1975) & Gương Hai Chiều (James-Sirius) | Các bùa sáng chế của Hoàng tử Lai (Severus Snape viết lề sách: Sectumsempra, Levicorpus [thành mốt cả trường!], Liberacorpus, Muffliato, Langlock, Toenail-Growing Hex) | Lời nguyền ghế DADA ĐÃ KÍCH HOẠT!"

  04_Society_and_Class_Gravity:
    atmosphere:   "Khủng bố & nghi kỵ bao trùm nước Anh (không ai biết hàng xóm hay bạn thân có bị Imperius không!). Trong trường Hogwarts, sinh viên Slytherin cực đoan (Mulciber, Avery, Evan Rosier, Bellatrix/Narcissa khóa trên) công khai ngưỡng mộ 'Kẻ Chớ Gọi Tên' và tuyển quân."
    social_pain:  "Dư chấn bạo loạn thuần chủng 1968 sau khi Bộ trưởng gốc Muggle đầu tiên Nobby Leach mất ghế; nhà Black đốt bỏ Sirius (16t, ~1975) & Andromeda khỏi thảm gia phả."

  05_Economy_and_Transit:
    transit:      "Hogwarts Express, Mạng Floo, Độn thổ, chổi Nimbus đời đầu, Mô-tô bay của Sirius Black; mạng liên lạc Thần Hộ mệnh của Hội Phượng hoàng Đời 1."

  06_Hogwarts_and_Global_Schools:
    staff_1970s:  "Albus Dumbledore (HT), Minerva McGonagall (Biến/Gryf), Horace Slughorn (Độc dược/Sly — Slug Club có Lily Evans & Regulus!), Filius Flitwick (Bùa/Rav từ 1971), Pomona Sprout (Thảo dược/Huff), Silvanus Kettleburn (CoMC từ 1969), Cuthbert Binns (Lịch sử), Poppy Pomfrey (Y tá), Argus Filch (Giám thị từ ~1973, thay Apollyon Pringle!), Rubeus Hagrid (Người giữ khóa), Sybill Trelawney (tuyển vào 1980 sau Lời Tiên tri!)."

  07_Active_Cast_and_Factions:
    hogwarts_1971_78: "Gryffindor: James Potter (Thủ lĩnh Nam sinh Y7), Lily Evans (Thủ lĩnh Nữ sinh Y7), Sirius Black, Remus Lupin (Huynh trưởng Y5), Peter Pettigrew, Mary Macdonald | Slytherin: Severus Snape, Regulus Black (nhập học 1972), Avery, Mulciber, Evan Rosier, Lucius Malfoy (khóa trên -> tốt nghiệp ~1972), Narcissa Black, Bellatrix Black (khóa trên), Barty Crouch Jr. (khóa dưới!) | Ravenclaw: Gilderoy Lockhart (nhập học 01/09/1975!)."
    war_1_factions:   "Hội Phượng hoàng Đời 1 (Dumbledore, James & Lily, Sirius, Lupin, Pettigrew [kẻ phản bội!], Gideon & Fabian Prewett, Marlene McKinnon, Edgar Bones, Frank & Alice Longbottom, Moody, Hagrid, Emmeline Vance, Elphias Doge, Sturgis Podmore, Benjy Fenwick, Dorcas Meadowes, Caradoc Dearborn) vs Tử thần Thực tử (Voldemort, Bellatrix, Lestrange, Lucius, Dolohov, Rookwood, Rosier, Karkaroff, Snape [đến 1980 đổi phe!], Regulus [đào ngũ 1979!])."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Harry/Ron/Hermione đi học (chỉ sinh 1980!), Wolfsbane Potion (trước cuối 1970s), Nimbus 2000/Firebolt, Dobby tự do, Umbridge, Cedric/Luna/Draco đi học, Triwizard 1994, Horcrux bị phe thiện biết (chỉ Regulus tự đoán năm 1979!)."
    rp_hooks:     "1. Nhập học 1971–76 giữa chiến tranh lạnh Gryffindor–Slytherin & bí mật Đạo tặc tại Lều Hét | 2. Ngăn chặn hoặc chứng kiến rạn nứt tháng 06/1976 (Snape–Lily) | 3. Điệp vụ ngầm của Regulus Black năm 1979 | 4. Nhiệm vụ sinh tử của Hội Phượng hoàng Đời 1 (1980–81) săn tìm nội gián trước đêm Halloween 31/10/1981!"
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 01_eras/era_1991_1998_golden.md ==================== -->
---
shard_id: "era_1991_1998_golden"
scope: "ON_DEMAND"
era_lock: "1991-07-24 -> 1998-05-02 (Kỷ Nguyên Vàng — 7 Năm Học Harry Potter)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["ERA_1991", "Golden Trio", "1991", "1992", "1993", "1994", "1995", "1996", "1997", "1998", "Harry Potter", "Tam Pháp Thuật", "Chiến tranh thứ hai"]
timeline_locks:
  - "1991-94 (Y1-3): Hòa bình bề ngoài -> bóng ma Voldemort & Sirius vượt ngục"
  - "1994-95 (Y4): World Cup 1994, Giải Tam Pháp Thuật -> Voldemort hồi sinh (24/06/1995)"
  - "1995-96 (Y5): Bộ Fudge phủ nhận, Umbridge kiểm soát Hogwarts -> Trận Sở Bí Mật (20/06/1996)"
  - "1996-97 (Y6): Chiến tranh công khai (Scrimgeour) -> Dumbledore hy sinh (30/06/1997)"
  - "1997-98 (Y7): Bộ sụp đổ (01/08/1997), Taboo, Ủy ban Gốc Muggle -> Trận chiến Hogwarts (02/05/1998)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1991_1998` (KỶ NGUYÊN VÀNG · BỘ BA HARRY–RON–HERMIONE)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Cornelius Fudge (1990-06/1996: hòa bình -> phủ nhận) -> Rufus Scrimgeour (07/1996-01/08/1997: chiến tranh -> bị tra tấn giết) -> Pius Thicknesse (08/1997-05/1998: bù nhìn Imperius của Yaxley/Voldemort)."
    hogwarts_ht:  "Albus Dumbledore (đình chỉ tạm 05/1993 McG & 04-06/1996 Umbridge; mất 30/06/1997) -> Severus Snape (1997-98, cùng Phó HT Amycus & Alecto Carrow)."
    tone_shift:   "Y1-2: kỳ ảo học đường & bí ẩn | Y3-4: bóng tối áp sát & giải đấu | Y5: chiến tranh lạnh chính trị | Y6-7: chiến tranh sinh tồn toàn diện."

  02_Law_and_Enforcement:
    laws_active:  "Đạo luật Bảo mật (1692), The Trace (1875), Lệnh Cấm Phối giống (1965), Đạo luật chống Người sói Umbridge (1993), Sắc lệnh Giáo dục #22-#29 (1995-96), Ủy ban Đăng ký Phù thủy Gốc Muggle + Bùa Taboo tên 'Voldemort' + bắt buộc nhập học Hogwarts cho con phù thủy (1997-98)."
    security:     "1993-94: Giám ngục canh cổng Hogwarts | 1995-96: Chặn xét cú & Floo | 1997-98: Snatchers tuần lùng, Caterwauling Charm quanh Hogsmeade, Mạng bồn cầu vào Bộ."

  03_Magic_and_Tech_Lock:
    ACTIVE_IN_ERA: "Wolfsbane Potion đã có (Damocles Belby) | Chổi Nimbus 2000 (91), Nimbus 2001 (92), Firebolt (93) | Weasleys' Wizard Wheezes (từ hè 1996 #93 Hẻm Xéo; Shield Hats) | Cây Liễu Roi | Bản đồ Đạo tặc | Mạng Đài Wireless & Potterwatch (1998) | 100％ tương thích khóa kỹ năng gate_skill_bands_and_spell_locks.yaml."
    DESTROYED_MID: "Hòn đá Phù thủy (06/1992) | Toàn bộ kho Time-Turner Bộ (20/06/1996) | Cặp Tủ Biến Mất & Room of Hidden Things (cháy rụi 02/05/1998)."

  04_Society_and_Class_Gravity:
    axis:         "Huyết thống & trung thành chính trị: Thuần chủng cực đoan vs Máu lai / Gốc Muggle / Kẻ phản bội dòng máu; kỳ thị Người sói (Lupin từ chức 1994), Lai Khổng lồ (bài báo Rita về Hagrid 1995), Gia tinh (S.P.E.W. 1994)."
    media_fog:    "Daily Prophet từ nguồn tin chuẩn (Y1-4) -> công cụ bôi nhọ Harry & Dumbledore (Y5) -> báo tuyên truyền chế độ Voldemort (Y7); The Quibbler thành tiếng nói sự thật (02/1996)."

  05_Economy_and_Transit:
    market_shock: "1991-92: Cú sập giá độc dược tới 80％ tại Mr Mulpepper | 1996-98: Hẻm Xéo đìu hiu, đóng cửa Zonko's, Florean & Ollivander mất tích, đồ phòng thủ giả tràn lan; WWW #93 vẫn bùng nổ."
    transit:      "Hogwarts Express, Knight Bus (11/13/15S), Floo, Portkey, Apparition (17+), chổi đua, Ford Anglia (mất vào Rừng 09/1992), Mô-tô độ của Sirius (07/1997)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:     "Đủ 23 môn học, 7 Nhà kính, Phòng Yêu Cầu; thay GV DADA mỗi năm do lời nguyền Voldemort (Quirrell -> Lockhart -> Lupin -> Crouch Jr./Moody -> Umbridge -> Snape -> Amycus Carrow). 1994-95: đón đoàn Beauxbatons & Durmstrang."

  07_Active_Cast_and_Factions:
    factions:     "Hội Phượng hoàng Đời 2 (từ 06/1995), Đoàn quân Dumbledore (từ 10/1995), Đội Thanh tra (1996), Slug Club (1996-97), S.P.E.W. vs Tử thần Thực tử, Snatchers, Giám ngục, Khổng lồ Golgomath."
    core_locks:   "Tuân thủ tuyệt đối 3 tệp khóa 06_gates_and_guardrails/gate_knowledge_secrets_y1_y4.yaml, y5_y7.yaml & gate_death_and_availability_locks.yaml!"

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Thông tin hậu chiến (Shacklebolt Bộ trưởng, rút Giám ngục, nghề nghiệp tương lai của Trio, QWC 2014, Albus/Scorpius/Delphini, True Time-Turners 2020) và kiến thức vượt mốc ngày hiện tại!"
    source_note:  "Mặc định [T1:CORE-BOOKS]; nếu User chọn chơi theo [T4:WB-FILMS] hoặc [T5:HBO-SERIES 2026], đối chiếu arc_adaptations_diff_matrix.md."
```

---

<a id="s07"></a>
<!-- ==================== [07] SOURCE: 01_eras/era_1998_2007_postwar_reconstruction.md ==================== -->
---
shard_id: "era_1998_2007_postwar_reconstruction"
scope: "ON_DEMAND"
era_lock: "1998-05-03 -> 2007-12-31 (Tái Thiết Hậu Chiến & Chế Độ Sandbox 1998+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["ERA_1998", "hậu chiến", "tái thiết", "Kingsley Shacklebolt", "Năm 8", "N.E.W.T. 1999", "xét xử Tử thần Thực tử", "W.O.M.B.A.T.", "2007", "Sandbox 1998"]
timeline_locks:
  - "1998-05-02+: Kingsley Shacklebolt làm Bộ trưởng lâm thời -> đắc cử chính thức; giải thể Ủy ban Gốc Muggle & gỡ Taboo"
  - "1998-09 -> 1999-06: Hogwarts tái mở cửa dưới thời Hiệu trưởng Minerva McGonagall; 'Năm 8' học bù N.E.W.T. (Hermione quay lại!)"
  - "1998: Harry & Ron vào Thần Sáng ở tuổi 17 theo đặc cách chiến binh | 2000: Ron chuyển sang điều hành WWW cùng George"
  - "2002: World Cup (Egypt 450-300 Bulgaria) | 2006-03 -> 2007-06: 3 kỳ thi W.O.M.B.A.T. | 2007: Harry lên Cục trưởng Thần Sáng (26t)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1998_2007` (TÁI THIẾT HẬU CHIẾN & SANDBOX `1998+`)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_minister:  "Kingsley Shacklebolt (tạm quyền 02/05/1998 -> đắc cử dài hạn tới ~2019): lãnh đạo cuộc đại cải tổ triệt để nhất lịch sử Bộ Pháp thuật Anh."
    hogwarts_ht:  "Minerva McGonagall chính thức làm Hiệu trưởng; lời nguyền ghế DADA ĐÃ VĨNH VIỄN TAN BIẾN sau khi Voldemort chết!"
    trials_purge: "Xét xử hàng loạt tàn dư Tử thần Thực tử, Snatchers & Dolores Umbridge (án chung thân Azkaban!); riêng nhà Malfoy thoát tù nhờ hành động đảo ngược giúp Harry ở phút cuối (nhưng mất sạch uy tín cũ!)."

  02_Law_and_Enforcement:
    reforms:      "Rút sạch vĩnh viễn Giám ngục khỏi Azkaban -> thay bằng đội Thần Sáng luân phiên canh giữ (trong thập niên 2000). Xóa bỏ toàn bộ luật phân biệt thuần chủng (Hermione trực tiếp cải tổ ở Sở Sinh vật -> DMLE!), xóa sổ Ủy ban Gốc Muggle & bãi bỏ Sắc lệnh thời chiến."
    auror_waiver: "Kingsley đặt đặc cách: bất kỳ ai từng chiến đấu tại Trận chiến Hogwarts đều được tuyển thẳng đào tạo Thần Sáng không cần bằng N.E.W.T. (Harry, Ron, Neville ban đầu)."

  03_Magic_and_Tech_Lock:
    NEW_STATUS:   "Phòng Yêu Cầu cháy rụi gần hết đồ cũ (02/05/1998); toàn bộ Horcrux đã hủy; Đũa Cơm nguội nằm yên trong mộ Dumbledore [T1] (Harry dùng lại đũa gỗ nhựa ruồi đã sửa!)."
    AVAILABLE:    "Bả Sói Wolfsbane, Firebolt, WWW phát triển rực rỡ (#93 Hẻm Xéo), kỳ thi đại chúng W.O.M.B.A.T. (2006-07)."
    NOT_YET:      "CHƯA CÓ: Firebolt Supreme (2014), công khai 2 True Time-Turners (Theodore Nott âm thầm nghiên cứu/chế tạo cho Lucius trong giai đoạn này -> TUYỆT MẬT!), The Calamity (2019), Delphini lộ diện (2020 — bé đang lớn bí mật ở nhà Euphemia Rowle!)."

  04_Society_and_Class_Gravity:
    atmosphere:   "Vừa giải phóng nhẹ nhõm vừa mang sang chấn mất mát nặng nề (hơn 50 người ngã xuống tại Hogwarts; George mất anh sinh đôi Fred & tai trái; Teddy Lupin mồ côi được bà ngoại Andromeda nuôi & Harry làm cha đỡ đầu!)."
    social_rift:  "Xã hội tranh luận gay gắt giữa tha thứ hòa giải vs trừng phạt con em gia đình thuần chủng cũ (Slytherin chịu ánh mắt dè chừng)."

  05_Economy_and_Transit:
    recovery:     "Hẻm Xéo & Hogsmeade tái thiết nhộn nhịp trở lại; Weasleys' Wizard Wheezes thành đế chế kinh doanh (Ron gia nhập cùng George năm 2000); tiệm Ollivander & Quán Cái Vạc Lủng (sau do Hannah Abbott quản lý) phục hồi."

  06_Hogwarts_and_Global_Schools:
    eighth_year:  "Niên học 1998-1999: Tòa lâu đài được tu sửa thần tốc; mở lớp học bù cho các học sinh bỏ dở năm 1997-98 (Hermione là thành viên duy nhất trong Trio quay lại học trọn Năm 7 thi N.E.W.T.!)."
    staff_shift:  "McGonagall lên HT -> cần giáo sư Biến hình & DADA cố định mới; Slughorn ở lại dạy Độc dược một thời gian; Sprout chuyển giao dần sang Neville Longbottom (~2008)."

  07_Active_Cast_and_Factions:
    career_paths: "Harry (Thần Sáng 1998 -> Cục trưởng Thần Sáng 2007) | Ron (Thần Sáng 1998-2000 -> WWW) | Hermione (N.E.W.T. 1999 -> Sở Kiểm soát Sinh vật cải thiện quyền Gia tinh -> DMLE) | Ginny (đội nữ Holyhead Harpies -> phóng viên thể thao Daily Prophet) | Percy (Trưởng Sở Giao thông Pháp thuật) | Neville (Thần Sáng ngắn hạn -> GS Thảo dược, cưới Hannah Abbott) | Luna (nhà nghiên cứu sinh vật -> cưới Rolf Scamander) | Draco (cưới Astoria Greengrass, tách khỏi tư tưởng thuần chủng của cha)."
    remnants:     "Tàn dư Tử thần Thực tử bỏ trốn ẩn náu (mục tiêu truy quét của Thần Sáng!), các gia tộc cũ mất quyền lực & chợ đen Hẻm Xoay."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Sự kiện QWC 2014, London Five (2016), The Calamity (2019), Delphini & Time-Turner (2020) — mọi người không hề biết Delphini tồn tại!"
    rp_hooks:     "1. Đời sống 'Năm 8' học bù N.E.W.T. chữa lành vết thương hậu chiến tại Hogwarts 1998-99 | 2. Chiến dịch Thần Sáng truy quét tàn dư Tử thần Thực tử & buôn lậu cổ vật Hắc ám | 3. Đấu trí chính trị tại Bộ cải cách quyền Gia tinh/Người sói/Yêu tinh | 4. Điều tra lén xưởng nghiên cứu thời gian bí mật của Theodore Nott!"
```

---

<a id="s08"></a>
<!-- ==================== [08] SOURCE: 01_eras/era_2008_2016_postwar_awakened.md ==================== -->
---
shard_id: "era_2008_2016_postwar_awakened"
scope: "ON_DEMAND"
era_lock: "2008-09-01 -> 2016-12-31 (Thế Hệ 10 Năm Hậu Chiến · Magic Awakened & QWC 2014)"
source_layers: ["T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_2008", "Magic Awakened", "2008", "2014", "QWC 2014", "Patagonia", "Teddy Lupin", "Victoire Weasley", "James Sirius", "London Five", "Ivy Warrington", "Daniel Page", "Cassandra Vole"]
timeline_locks:
  - "2008-09-01 [T6:MA]: 10 năm sau Trận chiến Hogwarts — lứa học sinh mới (Ivy, Daniel, Lottie, Robyn, Kevin, Cassandra)"
  - "2011-2012 [T6:MA]: Intercontinental Wizard's Cup (Hogwarts - Mahoutokoro - Ilvermorny)"
  - "2014-04-12 -> 2014-07-11 [T2:PM]: Quidditch World Cup 2014 (Sa mạc Patagonia, Argentina — Bulgaria 170-60 Brazil)"
  - "2014-07-08 / 07-31: Bài báo hội ngộ D.A. & sách bôi nhọ của Rita Skeeter | 2015-09-01: James Sirius vào Gryffindor"
  - "2016 [T6:WU]: Vụ mất tích bí ẩn 'Nhóm 5 Người London' (The London Five)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_2008_2016` (10 NĂM HẬU CHIẾN · `MAGIC AWAKENED` & `QWC 2014`)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_govt:      "Kingsley Shacklebolt vẫn làm Bộ trưởng Bộ Pháp thuật Anh. Harry Potter là Cục trưởng Thần Sáng (từ 2007); Hermione Granger thăng tiến lên Phó Trưởng Sở DMLE (2014); Percy Weasley là Trưởng Sở Giao thông Pháp thuật."
    hogwarts_ht:  "Minerva McGonagall tiếp tục giữ chức Hiệu trưởng trong thời kỳ hòa bình thịnh vượng nhất suốt nhiều thập kỷ."

  02_Law_and_Enforcement:
    climate:      "Hòa bình, luật pháp bình đẳng ổn định; các gia tộc thuần chủng bảo thủ không còn thống trị Bộ nhưng định kiến cá nhân ở lớp trẻ (như nhà Vole/Lestrange/những gia đình hậu chiến) vẫn âm ỉ. Năm 2016 [T6:WU]: Bộ điều tra vụ mất tích 5 phù thủy 'London Five' nhưng sau bị xếp hồ sơ do thiếu ngân sách/manh mối."

  03_Magic_and_Tech_Lock:
    NEW_IN_ERA:   "Chổi đua Firebolt Supreme (2014, tuyển Bulgaria) | Môn ngoại khóa Field Studies (Archibald Eagleton & Luna Scamander [MA]) | Bộ dược phẩm Cole's Concoctions (Astrid Cole [MA]) | Giải Intercontinental Wizard's Cup (2011-12)."
    NOT_YET:      "CHƯA CÓ: The Calamity (chỉ bùng phát năm 2019!), Hermione làm Bộ trưởng (~2019-20), Albus/Scorpius/Rose nhập học (01/09/2017!), biến cố Delphini (2020)."

  04_Society_and_Class_Gravity:
    culture:      "Thế hệ học sinh sinh ra ngay trước/sau Chiến tranh 2 (như khóa 2008) lớn lên dưới bóng ký ức cha mẹ về Voldemort; các anh hùng D.A. nay bước sang tuổi 34 (2014 — Harry có sợi bạc trên tóc đen & vết cắt mới trên gò má phải từ nghề Thần Sáng; Ron hơi thưa tóc đỏ!)."
    media:        "Rita Skeeter vẫn cầm bút gắt (bài 08/07/2014 & sách 'Dumbledore's Army: The Dark Side of the Demob' 31/07/2014); Ginny Potter là phóng viên thể thao hàng đầu."

  05_Economy_and_Transit:
    global_event: "Tháng 4–7/2014: Cúp Quidditch Thế giới lần thứ 427 tại Sa mạc Patagonia (Argentina) quy tụ hàng trăm nghìn phù thủy toàn cầu; Giải Gobstones Quốc gia tại Birmingham (07/2014)."

  06_Hogwarts_and_Global_Schools:
    staff_2008_12: "Minerva McGonagall (HT), Neville Longbottom (Thảo dược & Chủ nhiệm Gryffindor), Filius Flitwick (Bùa), Rubeus Hagrid (CoMC), Sybill Trelawney (Tiên tri), Cuthbert Binns (thay tạm 2009-10: Jakub Gorski [MA]), Clodagh Dromgoole (Runes 2010-11, thay: Elspeth MacGillony [MA]), Concordia Rowle (Muggle Studies [MA]), Kate Brindlemore (DADA), Archibald Eagleton (Field Studies)."

  07_Active_Cast_and_Factions:
    ma_2008_12:   "[T6:MA] Học sinh khóa 2008: Ivy Warrington (vụ mất tích ngày khai giảng), Daniel Page, Lottie Turner, Robyn Thistlethwaite (mẹ từng học trường phép Trung Quốc!), Kevin Farrell, Cassandra Vole, Colby & Fischer Frey; lương y Astrid Cole; ma tranh Gossamer."
    nextgen_kids: "Teddy Lupin (sinh 04/1998 -> 16t năm 2014, tóc xanh dương sáng, hẹn hò Victoire Weasley!) | James Sirius Potter (nhập học Gryffindor 01/09/2015) | Con nhỏ (chưa vào Hogwarts): Albus, Lily Luna, Rose, Hugo, Scorpius, cặp song sinh Lorcan & Lysander Scamander (con Luna & Rolf)."
    wu_2016_hook: "The London Five (2016): Riya Patel, Kit Gerrard, Timothy Hale, Genevieve Blatt & Penelope Fawley (vợ Unspeakable Grim Fawley)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Albus/Scorpius ở Slytherin (chưa nhập học!), cái chết của Astoria (08/2019), The Calamity (2019), Delphini & Cursed Child (2020)!"
    rp_hooks:     "1. Nhập học khóa 2008 [MA] giải bí ẩn mất tích của Ivy Warrington & thử thách Field Studies | 2. Tham dự Intercontinental Wizard's Cup 2011-12 giữa Hogwarts–Mahoutokoro–Ilvermorny | 3. Đi xem & tác nghiệp tại Quidditch World Cup 2014 Patagonia giữa hội ngộ D.A. | 4. Điều tra sớm vụ mất tích bí ẩn The London Five (2016)!"
```

---

<a id="s09"></a>
<!-- ==================== [09] SOURCE: 01_eras/era_2017_2021_cursed_child.md ==================== -->
---
shard_id: "era_2017_2021_cursed_child"
scope: "ON_DEMAND"
era_lock: "2017-09-01 -> 2021-06 (Thế Hệ Kế Tiếp · Cursed Child & The Calamity)"
source_layers: ["T1:CORE-BOOKS", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["ERA_2020", "2017", "2019", "2020", "2021", "Cursed Child", "Albus Potter", "Scorpius Malfoy", "Rose Granger-Weasley", "Delphini", "Augurey", "True Time-Turner", "Blood Malediction", "The Calamity", "SOS Task Force", "TL0", "TL1", "TL2"]
timeline_locks:
  - "2017-09-01: Vĩ thanh Sân ga 9¾ — Albus & Scorpius vào Slytherin, Rose vào Gryffindor"
  - "2019-06 -> 2021 [T6:WU Opt-in]: Khủng hoảng The Calamity, Grim Fawley, SOS Task Force & The Unforgivable"
  - "2019-08 [T3:Q8]: Astoria Greengrass Malfoy qua đời vì Blood Malediction"
  - "2020-08 -> 2021-05 [T3:Q8]: Trộm Prototype Time-Turner -> TL1 -> TL2 -> 31/10/1981 Godric's Hollow -> hòa giải 2021"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_2017_2021` (THẾ HỆ CON CÁI · *CURSED CHILD* & *THE CALAMITY*)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_govt:      "Hermione Granger là Bộ trưởng Bộ Pháp thuật Anh (nhậm chức ~2019-2020, CC1.5 — kế nhiệm Kingsley Shacklebolt). Harry Potter là Trưởng Sở Thi hành Luật Pháp thuật (Head of DMLE). Ron Weasley đồng điều hành Weasleys' Wizard Wheezes; Ginny Potter là Biên tập Thể thao Daily Prophet."
    hogwarts_ht:  "Minerva McGonagall vẫn là Hiệu trưởng Hogwarts (ngoại trừ nhánh TL2 bị Dolores Umbridge chiếm ghế!)."

  02_Law_and_Enforcement:
    dual_crises:
      Cursed_Child_2020: "[T3:Q8] Tàng trữ/chế tạo Bộ Xoay Thời Gian là trọng tội tuyệt đối (Bộ tịch thu bản thử nghiệm của Theodore Nott khóa trong Thư viện Vũ khí hóa tại văn phòng Hermione)."
      Calamity_2019_21:  "[T6:WU Opt-in] Khủng hoảng The Calamity đẩy hàng loạt đồ vật/sinh vật/ký ức phù thủy (Foundables) ra thế giới Muggle -> Bộ & ICW lập Đội Đặc nhiệm Bảo mật (SOS Task Force) truy vết Grim Fawley & hội hắc ám The Unforgivable."

  03_Magic_and_Tech_Lock:
    Q8_EXCLUSIVES: "KÍCH HOẠT Framework B (sys_time_travel_dual_rules.md): Prototype Time-Turner (giới hạn 5 phút) & True Time-Turner của Draco (0 giới hạn), tạo đa dòng thời gian rẽ nhánh TL0/TL1/TL2! Weaponised Library | Blood Malediction | Trolley Witch lựu đạn bánh bí ngô | Counter-ingredient | Unsupported Flight của Delphini (người thứ 3!)."
    POLYJUICE_Q8:  "Ghi chú lệch kỹ thuật: Q8 pha Đa Quả Dịch rất nhanh trong hầm Whitehall (RP hợp lý hóa bằng việc Delphini đã ủ sẵn dịch nền từ mùa hè!)."

  04_Society_and_Class_Gravity:
    generational: "Hòa bình gần 20 năm nhưng thế hệ con cái mang nặng cái bóng huyền thoại cha mẹ: Albus Severus bị áp lực vì vào Slytherin & kém bay; Scorpius gánh tin đồn ác ý 'con trai Voldemort' & nỗi đau mất mẹ Astoria (08/2019); Draco đoạn tuyệt chủ nghĩa thuần chủng."

  05_Economy_and_Transit:
    sites_new:    "Viện dưỡng lão Pháp thuật St. Oswald's (nơi Amos Diggory sống & Delphini giả cháu gái) | Hầm ngầm Whitehall (London) | Sân ga 9¾ & Hogwarts Express (Trolley Witch phục vụ ~190 năm!) | Tiệm WWW phát đạt."

  06_Hogwarts_and_Global_Schools:
    staff_2017_21: "Minerva McGonagall (HT), Neville Longbottom (Thảo dược), Madam Rolanda Hooch (Bay), Nữ GS Độc dược 'Mắt khói' (mùa xuân 2021 [T3:Q8]); Nhân mã Bane vẫn ở Rừng Cấm (cảnh báo 'mây đen quanh Albus'!)."

  07_Active_Cast_and_Factions:
    nextgen:      "Albus Severus Potter (Sly), Scorpius Hyperion Malfoy (Sly), Rose Granger-Weasley (Gryf, Truy thủ), James Sirius Potter (Gryf), Lily Luna Potter, Craig Bowker Jr. (Sly — bị Delphini giết 2020!), Polly Chapman, Karl Jenkins, Yann Fredericks."
    antagonists:  "Delphini Riddle ('The Augurey' — giam chung thân Azkaban sau 2021) | Rodolphus Lestrange (ra tù truyền Lời tiên tri cho Delphi) | [T6:WU Opt-in]: Hội The Unforgivable & bí ẩn Grim Fawley."
    veterans:     "Harry, Ginny, Ron, Hermione, Draco Malfoy (đồng minh cứu con!), Amos Diggory (bị Confundus)."

  08_Era_Quarantine_and_Hooks:
    BRANCH_LOCK:  "BẮT BUỘC khai báo nhánh thời gian đang chơi (TL0_PRIME | TL1_ALT_RON_PADMA | TL2_ALT_VOLDEMORT_WINS | 1981_INCURSION) theo gate_knowledge_secrets_other_eras.yaml — TUYỆT ĐỐI không trộn trạng thái giữa các nhánh!"
    rp_hooks:     "1. Học đường Slytherin 2017–2020 đồng hành cùng Albus & Scorpius | 2. Điều tra vụ mất trộm Prototype Time-Turner & vạch mặt 'cháu gái' Amos Diggory | 3. Sinh tồn & đảo ngược dòng thời gian u tối TL2 (Voldemort thắng, Snape còn sống kháng chiến!) | 4. [Opt-in WU] Gia nhập SOS Task Force giải mã The Calamity & The London Five (2019-2021)."
```

---

<a id="s10"></a>
<!-- ==================== [10] SOURCE: 03_systems/sys_metaphysics_soul_death.md ==================== -->
---
shard_id: "sys_metaphysics_soul_death"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["di truyền", "Squib", "Waffling", "Gamp", "linh hồn", "bóng ma", "chân dung", "Pensieve", "Limbo", "Aura", "Ancient Magic", "Blood pact", "Sacrificial Protection", "trái tim lông xù"]
timeline_locks:
  - "1572 & 1672: Sở Bí Mật chứng minh phép thuật là bẩm sinh qua di truyền"
  - "1899: Khế ước Máu Dumbledore-Grindelwald tại Godric's Hollow (vỡ năm 1932 tại Bhutan)"
  - "1981-10-31: Bảo hộ Hy sinh của Lily Potter -> Bond of Blood (hết hạn đúng 17t: 31/07/1997)"
  - "1998-05-02: Harry tự nguyện chịu chết ở Rừng Cấm -> phủ bảo hộ hy sinh toàn lâu đài"
---

# SIÊU HÌNH HỌC, DI TRUYỀN, LUẬT NỀN, LINH HỒN & CỔ THUẬT MÁU

```yaml
genetics_and_squibs:
  origin_1572_1672: "[T1/T2] Nghiên cứu Sở Bí Mật: phép thuật = bẩm sinh di truyền (nhiều gen trội & bền bỉ), Muggle không học từ số 0 được. Muggle-born thừa hưởng gen ngủ yên từ tổ tiên phù thủy/Squib tái kích hoạt."
  accidental_magic: "0-11t, kích hoạt bởi cảm xúc cực đoan (tóc mọc lại, áo len teo, nhảy nóc bếp, mất kính chuồng rắn 1991, thổi phồng cô Marge 1993). Miễn phạt dưới 11t."
  squib:            "Sinh từ gia đình phù thủy, 0％ ma lực. Hiếm hơn Muggle-born, bị kỳ thị nặng (nhà Black đốt tên khỏi thảm). Cấm niệm bùa & cấm tự nấu độc dược (cần wandwork), NHƯNG uống độc dược pha sẵn vẫn có tác dụng. Không bị Repello Muggletum cản nhìn Hogwarts; Arabella Figg chỉ CẢM thấy lạnh/tuyệt vọng của Giám ngục chứ không thấy rõ hình. Cá nhân: Arabella Figg, Argus Filch (Kwikspell), Suchrita [T6:HL] (chị/em Satyavati Shah cải trang nam học Cambridge 1890s), Angus Buchanan (1870, 'My Life as a Squib')."

fundamental_laws_and_aura:
  natural_conservation: "Phép không phá tự nhiên; vật Triệu hồi (Conjuration) tồn tại tạm rồi tan; Engorgio quá mức gây nổ; Evanesco đưa vào 'cõi phi tồn tại, tức mọi nơi'."
  will_and_intent:      "Adalbert Waffling (Magical Theory): tách will (ý chí) vs intent (ý đồ đạo đức/cảm xúc). VD: Cruciatus cần thực tâm muốn hành hạ; phép ồn ào lòe loẹt ('Bangs-and-smells magic') = dấu hiệu tay nghề kém."
  waffling_law_1:       "Can thiệp vào nguồn cội sự sống & bản chất cái tôi chỉ khi sẵn sàng gánh hậu quả cực đoan nhất."
  gamps_law:            "5 Ngoại lệ không tạo được từ hư không — CHỈ 1/5 công bố chính thức: THỨC ĂN (chỉ triệu gọi khi biết chỗ, biến đổi, hoặc nhân đôi lượng sẵn có). 4 ngoại lệ còn lại chưa công bố chính thức."
  death_and_love:       "Bertrand de Pensées-Profondes: 0％ hồi sinh chết tự nhiên. Hector Dagworth-Granger: 0％ Tình dược tạo tình yêu thật. Ẩn dụ 'Trái tim lông xù' (Beedle #3): tự cắt tim khóa vào rương pha lê = biến thể chia cắt bản ngã tương cận Horcrux, thoái hóa thành dã thú."
  aura_and_spell_energy: "Môn Aurology (Aurologist): mọi vật/người/nơi đều có trường aura. Phép đã niệm để lại residual aura (Dumbledore đọc lại phép trong hang 1997). Vùng dày ma lực tạo perpetual veil (tăng thời lượng bùa, làm hỏng điện Muggle)."
  ancient_magic_HL:     "[T6:HL] Khác phép hiện đại (bewitched từ ma lực cá nhân), Ma thuật Cổ đại được 'gọi mời' (invoked -> imbued). Người sinh ra nhìn thấy vết khói xanh bị 'nở muộn' (late blooming — 15t mới bộc phép thường). Nhóm The Keepers (TK 15-16) xây hầm Athenaeum dưới Khu Vực Cấm (Pensieve Guardian chỉ hạ bằng Ma thuật Cổ đại)."

sacrificial_and_blood_magic:
  sacrificial_protection:
    req_2:     "(1) Được trao lựa chọn thật để sống bước qua 1 bên + (2) Tự nguyện chết thay vì tình yêu sâu sắc."
    effect:    "In dấu vào da thịt/máu người được cứu -> kẻ sát nhân chạm vào bị bỏng phồng rộp (Quirrell 1992); diện rộng làm suy yếu/tan bùa của kẻ đó lên cả tập thể (Harry 02/05/1998)."
    bypass:    "Dùng máu nạn nhân để tái sinh (Voldemort 1995) phá rào chạm da nhưng neo ngược sinh mệnh nạn nhân chừng nào kẻ thù còn sống. Bond of Blood kéo dài bảo hộ qua huyết thống (dì Petunia) tới đúng 17t hoặc hết coi là 'nhà'."
  blood_magic_types:
    Blood_Payment:    "[T6:HM] Khóa rương chỉ mở khi nhỏ máu chính chủ (Bellatrix khóa hộp kỷ niệm chị em Black)."
    Weakness_Payment: "[T1:HBP] Cổng hang Horcrux bắt buộc tự rạch máu làm suy yếu bản thân mới mở."
    Blood_Pact:       "[T3:FB2/3] Lọ dây chuyền pha lê hòa máu Dumbledore-Grindelwald (hè 1899, Godric's Hollow): cấm tuyệt đối tấn công nhau; vỡ ngoài ý muốn năm 1932 tại Bhutan khi hai đòn đối lập (giết vs bảo vệ Credence) va chạm."
```

| # | Thực thể Hậu tử vong / Ký ức | Bản chất & Tương tác | Giới hạn cứng |
| :-: | :--- | :--- | :--- |
| 1 | **Bóng ma (`Ghost`)** | Dấu ấn linh hồn phù thủy sợ chết chọn ở lại (*Muggle không thành ma*). Xuyên qua gây buốt như nước đá; nếm mùi từ đồ ăn thối rữa. | Không hoàn sống hay "đi tiếp"; nhìn gián tiếp Basilisk bị hóa đen bốc khói cứng đơ (*Nick 1993*, giải bằng phun sương Mandrake). |
| 2 | **Yêu tinh phá phách (`Poltergeist`)** | Phi sinh thể (`Non-being`) kết tụ từ hỗn loạn (*không phải người chết*). Cầm nắm đồ vật thật (*Peeves*). | Không giết được; chỉ nể Nam tước Đẫm máu & hiệp ước Hiệu trưởng (*Eupraxia Mole 1876*). |
| 3 | **Chân dung (`Portrait`)** | Bùa 2D mô phỏng tính cách/ký ức **do chủ nhân dạy trước khi chết**. Di chuyển tự do giữa các khung tranh có mặt mình (*Dilys Derwent, Phineas Nigellus*). | Không có linh hồn thật; không vượt phạm vi tính cách được dạy; bịt mắt bằng `Obscuro`. |
| 4 | **Ảnh động (`Photo`)** | Phim rửa bằng `Developing Solution` (bột bạc + Dittany). Lặp cử động vài giây. | Không có tri giác/giao tiếp. |
| 5 | **Ký ức Tưởng ký (`Pensieve`)** | Sợi ký ức rút từ thái dương; xem góc nhìn 3D khách quan 100％ (kể cả chi tiết chủ thể không chú ý). | Không tương tác/sửa quá khứ; có thể bị chủ nhân tự bóp méo giả (*Slughorn 1996* — lộ sương trắng đục & giọng vỡ). |
| 6 | **Dư ảnh `Priori` vs Đá Phục sinh** | *Priori:* bóng vang từ 2 đũa song sinh lõi · *Đá Phục sinh:* gọi bóng người chết qua bức màn vô hình (*thật hơn ma, nhạt hơn người sống*). | Không chạm/sống lại được; bóng Đá Phục sinh luôn đau buồn xa cách (*anh hai Peverell tự sát*); thả đá là tan. |
| 7 | **Cõi Giữa (`Limbo`) & `Horcrux`** | Giao giới sinh–tử (*Ga King's Cross trắng sạch với Harry*). Linh hồn nguyên vẹn chọn đi tiếp/quay lại. | Kẻ xé hồn không hối hận (*Voldemort*) mắc kẹt vĩnh viễn dạng hài nhi đỏ hỏn lột da; hối hận thật đau đủ giết kẻ phạm tội. |

---

<a id="s11"></a>
<!-- ==================== [11] SOURCE: 03_systems/sys_comms_fog_of_news_and_pulse_seeds.md ==================== -->
---
shard_id: "sys_comms_fog_of_news_and_pulse_seeds"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["truyền tin", "Màn sương tin tức", "tin đồn", "World Pulse", "cú đưa thư", "Owl Post", "Potterwatch", "WWN", "Daily Prophet", "The Quibbler", "River", "Royal", "Romulus", "Rapier"]
timeline_locks:
  - "1995-1996: Umbridge chặn xét cú & mạng Floo tại Hogwarts; thành lập D.A. dùng xu Protean"
  - "1997-08-01 -> 1998-05-02: Taboo toàn quốc; Bộ kiểm duyệt Daily Prophet & WWN; phát lậu Potterwatch"
---

# HẠ TẦNG TRUYỀN TIN, `MÀN SƯƠNG TIN TỨC` & HẠT GIỐNG `WORLD-PULSE` (`T1–T5` ĐỦ MỌI THỜI ĐẠI)

## I. MA TRẬN TỐC ĐỘ, ĐỘ BẢO MẬT & ĐỘ MÉO CỦA `9` KÊNH TRUYỀN TIN
| Kênh truyền tin | Tốc độ trễ | Độ bảo mật & Cách bị chặn / Nhiễu | Phù hợp cho phe / bối cảnh |
| :--- | :---: | :--- | :--- |
| **1. `Patronus` biết nói** | **Tức thì (`0p`)** | Gần như bất khả chặn & bất khả giả mạo giọng nói; chỉ Hội Phượng hoàng nắm kỹ thuật của Dumbledore. | Lệnh khẩn cấp thời chiến (`HBP8, DH8, DH30`). |
| **2. Đồng xu `Protean` / Dấu hiệu Hắc ám** | **Tức thì (`0p`)** | Chỉ truyền tọa độ / ngày giờ / hiệu lệnh triệu tập ngắn (nóng lên báo hiệu); không nói chuyện dài. | Đoàn quân Dumbledore (`1995–98`) · Tử thần Thực tử. |
| **3. Gương Hai Chiều / `Taboo`** | **Tức thì (`0p`)** | Gương: riêng tư 1–1 tuyệt đối (tầm nhìn hẹp). *Taboo:* tự nổ định vị toàn quốc khi nói từ cấm (01/08/1997–02/05/1998). | Harry–Sirius/Aberforth · Bọn Snatchers & Bộ 1997–98. |
| **4. Mạng Floo (nói đầu qua lửa)** | **Tức thì (`0p`)** | Dễ bị theo dõi & khóa lò sưởi (Umbridge vồ đầu Sirius 1995–96). | Liên lạc gia đình & văn phòng. |
| **5. Mạng Chân dung Song sinh** | **Gần tức thì (`1–5p`)** | Nhanh, miễn phí, vượt rào Độn thổ — **giới hạn:** chỉ truyền được tới nơi có khung tranh thứ 2 (*Phineas, Dilys Derwent, Everard, Ariana, Ulick Gamp*). | Hiệu trưởng Hogwarts ↔ Bộ ↔ St. Mungo ↔ Grimmauld. |
| **6. Máy bay giấy tím Liên bộ** | **Vài phút** | Chỉ chạy nội bộ 10 tầng Bộ Pháp thuật (thay chuột *Memorandum Rodentium*). | Công văn Bộ. |
| **7. Cú đưa thư (`Owl Post`)** | **`2–12h` (Anh) · `1–4 ngày` (quốc tế)** | Tìm người không cần địa chỉ (*chặn bằng `Owl-Proofing Charm`*). **Dễ bị chặn xét** (Hedwig bị thương năm 1995!) & lộ chỗ trốn nếu gửi thư cho kẻ bị truy nã. | Thư cá nhân, báo (`5K/1K/7K`), bưu kiện (*Eeylops* bán cú tuyết/barn/tawny/screech/brown). |
| **8. Đài `WWN` & Đài lậu `Potterwatch`** | **Theo giờ phát** | *WWN* chạy bằng phép (0 cần pin!): *Witching Hour* (*Glenda Chittock, Celestina Warbeck*), *Toots, Shoots 'n' Roots*. *Potterwatch* (1997–98): đập đũa + mật khẩu (`"Albus"` -> `"Mad-Eye"`); dẫn chính: **`River`** (*Lee Jordan*), **`Royal`** (*Kingsley*), **`Romulus`** (*Lupin* — *"Pals of Potter"*), **`Rapier`** (*Fred Weasley*, tạm `"Rodent"`). | Phổ biến đại chúng & kháng chiến tin tức thật (*vụ Ted Tonks & Dirk Cresswell*). |
| **9. Báo in & Tin đồn `3-Hop Rumor`** | **`24h` (Prophet) · `2–6h` (hành lang)** | *Daily Prophet* chịu sức ép chính trị Bộ (1995–98 kiểm duyệt gắt!); *The Quibbler* hay lẫn thuyết âm mưu nhưng phát ngôn tự do (1996); **tin đồn hành lang Hogwarts méo `30–60%` sau 3 lần truyền miệng**! | Màn sương tin tức xã hội & học đường. |

## II. BẢN ĐỒ MẠNG TÌNH BÁO THEO PHE (`WHO KNOWS FIRST?`)
```yaml
faction_intel_networks:
  Order_of_Phoenix: "Nhanh nhất ở tuyến Bộ/Chiến trường nhờ Kingsley, Arthur, Tonks, Snape (tình báo 2 mang), Arabella Figg (Squib khu Muggle), Mundungus (chợ đen), mạng chân dung & Patronus."
  Death_Eaters:     "Rookwood (Sở Bí Mật), Lucius/Yaxley (hành lang Bộ), Rosmerta (Imperio tại Hogsmeade), Draco (Hogwarts), Greyback/Snatchers & Taboo (1997-98)."
  Dumbledore_Staff: "Mạng chân dung toàn quốc, 100+ gia tinh nhà bếp, 4 bóng ma Nhà, Peeves (nói lỡ miệng!), Filch/Bà Norris (giám sát hành lang), Bản đồ Đạo tặc (Fred/George -> Harry)."
  Student_Network:  "3-Hop Rumor (giờ ăn Đại Sảnh Đường, WC, phòng sinh hoạt chung), cú sáng, báo Witch Weekly/The Quibbler; Rita Skeeter (Animagus bọ hung nghe lỏm!)."
  Common_Muggles:   "HOÀN TOÀN mù thông tin phép thuật (trừ Thủ tướng Anh qua Số 10 Phố Downing & thân nhân trực tiếp học sinh gốc Muggle)."
```

## III. BỘ HẠT GIỐNG `WORLD-PULSE` (`T1–T5` / `CLOCK n/N`) CHO ĐỦ MỌI THỜI ĐẠI
```yaml
world_pulse_seeds:
  ERA_1890_Legacy:
    T1: ["Ranrok khai thác kho Ma thuật Cổ đại", "Victor Rookwood săn học sinh", "Sebastian Sallow giấu bí mật lời nguyền của Anne"]
    T2: ["Hội Ashwinders & Poachers Hogsmeade", "GS Fig điều tra di tích Keepers"]
    T4: ["Mùa thu/đông Cao nguyên", "86 điểm Floo nối 11 làng"]
    T5: ["Tin đồn Rồng/Troll quấy phá ngoại ô Hogsmeade", "Sirona Ryan giữ trật tự Ba Cây Chổi"]

  ERA_1926_1945:
    T1: ["Newt đuổi Niffler/Erumpent sổng vali (NY 1926)", "Grindelwald lốt Graves truy lùng Obscurial", "Tom Riddle (1938-45) thu thập Knights of Walpurgis & săn di vật"]
    T2: ["MACUSA & Hội Salem Đệ Nhị", "Liên minh Grindelwald tại Paris/Berlin"]
    T5: ["Báo New York Ghost đăng tin quái vật phá phố", "Luật Rappaport siết kiểm soát No-Maj"]

  ERA_1971_1981_Marauders:
    T1: ["Bộ tứ Đạo tặc bí mật luyện Animagus & vẽ Bản đồ", "Snape ngày càng lún sâu vào nhóm thuần chủng Slytherin", "Regulus dao động đức tin"]
    T2: ["Hội Phượng hoàng đời 1 vs Tử thần Thực tử mở rộng"]
    T5: ["Tin đồn ma ám khủng khiếp tại Lều Hét mỗi trăng tròn", "Biến mất bí ẩn liên tiếp trong giới phù thủy"]

  Y1_1991_1992:
    T1: ["Quirrell dò cách vượt chó 3 đầu Fluffy", "Snape bí mật theo dõi Quirrell", "Filch & Bà Norris canh tầng 3"]
    T2: ["Đội Quidditch Gryf/Sly tập kín", "Nhân mã Rừng Cấm soi Sao Hỏa"]
    T4: ["Tuyết phủ sân trường", "Cầu thang đổi hướng Thứ Sáu"]
    T5: ["Đột nhập Hầm 713 Gringotts (31/07)", "Cấm hành lang tầng 3 cánh phải"]

  Y2_1992_1993:
    T1: ["Ginny bị Nhật ký điều khiển bẻ cổ gà Hagrid & mở Phòng chứa", "Lockhart khoe mẽ bán sách", "Hermione lén nấu Polyjuice WC tầng 2"]
    T2: ["Hội đồng Quản trị (Lucius) gây sức ép lên Dumbledore", "Mandrake Nhà kính 3 lớn dần"]
    T5: ["Nghi kỵ Harry là Hậu duệ Slytherin", "Tin đồn nhện bỏ chạy khỏi lâu đài"]

  Y3_1993_1994:
    T1: ["Sirius Black vượt ngục tiếp cận Hogwarts", "Scabbers hoảng sợ trốn Crookshanks", "Lupin uống Wolfsbane mỗi tháng"]
    T2: ["Giám ngục tuần tra cổng trường", "Chính sách cấm Hogsmeade"]
    T5: ["Dư luận tin Sirius là tay phải Voldemort", "Tin đồn 'Con Grim' rình sân Quidditch"]

  Y4_1994_1995:
    T1: ["Crouch Jr. (lốt Moody) uống Đa Quả Dịch mỗi giờ", "Rita Skeeter hóa bọ nghe lén", "Karkaroff lo sợ Dấu hiệu Hắc ám đậm màu", "Hagrid giấu lai Skrewt"]
    T2: ["Phái đoàn Beauxbatons & Durmstrang", "S.P.E.W. của Hermione"]
    T5: ["Ai thả tên Harry vào Cốc Lửa?", "Rộ tin tình cảm quanh Dạ vũ Giáng sinh"]

  Y5_1995_1996:
    T1: ["Umbridge tung Sắc lệnh #22-#29 & chặn cú/Floo", "Trio & D.A. họp kín Phòng Yêu Cầu", "Snape dạy Bế quan bí thuật", "Hagrid giấu Grawp"]
    T2: ["Hội Phượng hoàng trực canh Sảnh Tiên tri", "Đội Thanh tra Slytherin"]
    T5: ["Daily Prophet bôi nhọ Harry điên loạn", "Tin đồn vượt ngục Azkaban (01/1996)"]

  Y6_1996_1997:
    T1: ["Draco tuyệt vọng sửa Tủ Biến Mất & bị áp lực nhiệm vụ", "Snape lập Khế ước Bất khả bội", "Dumbledore suy yếu vì lời nguyền Nhẫn Gaunt"]
    T2: ["Slug Club tuyển chọn", "Bộ Scrimgeour cố ép Harry làm gương mặt PR"]
    T5: ["Sương mù Dementor giữa mùa hè", "Tin đồn ai đó bị nguyền ở Hogsmeade (Katie Bell)"]

  Y7_1997_1998:
    T1: ["Bộ ba lẩn trốn săn Horcrux", "Snape & anh em Carrow kiểm soát Hogwarts", "Neville tái lập D.A. trong Phòng Yêu Cầu"]
    T2: ["Đội Snatchers quét truy nã", "Đài lậu Potterwatch đổi mật khẩu hàng kỳ", "Yêu tinh Gringotts chạy trốn"]
    T5: ["Danh sách Kẻ Bị Truy Nã Số 1", "Lời đồn Potter còn sống hay đã chết"]

  ERA_1998_2007_Postwar:
    T1: ["Kingsley Shacklebolt cải tổ Bộ & rút Giám ngục", "Tử thần Thực tử bị xét xử", "Học sinh quay lại Năm 8 thi bù N.E.W.T."]
    T5: ["Tranh luận trừng phạt/tha thứ gia đình thuần chủng", "Phục hồi Hẻm Xéo & tiệm WWW"]

  ERA_2020_Cursed_Child:
    T1: ["Amos Diggory & 'cháu gái' Delphi vận động đòi cứu Cedric", "Draco giấu True Time-Turner", "Áp lực thế hệ của Albus & Scorpius"]
    T5: ["Tin đồn độc ác Scorpius là con trai Voldemort", "Bất ổn vết sẹo cũ của Harry"]
```
