# BUNDLE: B06 (`b06_zones_hogwarts_uk_global.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-28_2200 | CANARY_TOKEN: HP-OMNI-B06-0393D9
# BUNDLE_TRIGGERS: /map, ROUTE-NET, km, Hogwarts, 4 Nhà, mật khẩu, 7 lối bí mật, Phòng Yêu Cầu, Rừng Cấm, Hồ Đen, Hẻm Xéo, Hẻm Xoay, Gringotts, Grimmauld, Hogsmeade, Bộ Pháp thuật, Sở Bí Mật, St Mungo, Azkaban, MACUSA, Place Cachée, Privet Drive, trường học quốc tế
# INCLUDED_SHARDS: 9/9 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `02_zones/z00_route_net_matrix.md` | ROUTE-NET, di chuyển, khoảng cách, km, Độn thổ, Mạng Floo, Khóa Cảng, Xe đò Hiệp sĩ, Hogwarts Express, Cú đưa thư, liên lạc, /map | I. MA TRẬN CỰ LY & THỜI GIAN DI CHUYỂN ANH QUỐC – QUỐC TẾ (100％ HỆ MÉT) \| II. VẬT LÝ 8 PHƯƠNG THỨC DI CHUYỂN & 9 KÊNH LIÊN LẠC | `~2,184` |
| [`02`](#s02) | `02_zones/z01_hogwarts_castle.md` | Hogwarts, Đại Sảnh Đường, Phòng Yêu Cầu, Phòng chứa Bí mật, 4 Nhà, mật khẩu, 142 cầu thang, 7 lối bí mật, Bệnh thất, Thư viện, Nhà bếp, Văn phòng Hiệu trưởng, Filch, Peeves, /map | I. PHÒNG VỆ TỔNG THỂ & CẤU TRÚC ĐỘNG \| II. BỐN NHÀ HOGWARTS, CƠ CHẾ PHÒNG SINH HOẠT CHUNG & MẬT MÃ \| III. SƠ ĐỒ TỪNG TẦNG LÂU ĐÀI (HẦM SÂU → TẦNG 7 & THÁP) \| IV. 7+2 LỐI BÍ MẬT, PHÒNG YÊU CẦU & NHÂN SỰ QUẢN TRỊ LỊCH… | `~3,661` |
| [`03`](#s03) | `02_zones/z02_hogwarts_grounds.md` | khuôn viên, chòi Hagrid, Nhà kính, Liễu Roi, Sân Quidditch, Tháp Cú, Hồ Đen, Rừng Cấm, mộ Dumbledore, /map | KHUÔN VIÊN NGOÀI HOGWARTS (GROUNDS), 7 NHÀ KÍNH, HỒ ĐEN & RỪNG CẤM \| YAML: hogwarts_outer_grounds, black_lake_ecosystem, forbidden_forest_territories | `~1,311` |
| [`04`](#s04) | `02_zones/z03_magical_london.md` | London, Cái Vạc Lủng, Leaky Cauldron, Hẻm Xéo, Diagon Alley, Carkitt, Hẻm Xoay, Knockturn Alley, Borgin, Gringotts, Hầm 713, Hầm Lestrange, Sân ga 9 ¾, Grimmauld, /map, /inv | LONDON PHÉP THUẬT: CÁI VẠC LỦNG · HẺM XÉO · HẺM XOAY · GRINGOTTS · SÂN GA 9 ¾ & GRIMMAULD #12 \| YAML: leaky_cauldron_and_portals, diagon_alley_carkitt_horizont, knockturn_alley, gringotts_wizarding_bank… | `~2,443` |
| [`05`](#s05) | `02_zones/z04_hogsmeade_uk_villages.md` | Hogsmeade, Ba Cây Chổi, Đầu Heo, Công tước Mật, Honeydukes, Zonko, Lều Hét, Godric's Hollow, Hang Sóc, Lovegood, Thái ấp Malfoy, Shell Cottage, St Oswald, /map | LÀNG HOGSMEADE & CÁC LÀNG HỖN HỢP · DINH THỰ PHÙ THỦY ANH QUỐC \| YAML: hogsmeade_village, british_villages_and_estates | `~1,838` |
| [`06`](#s06) | `02_zones/z05_ministry_stmungo_prisons.md` | Bộ Pháp thuật, Ministry of Magic, Atrium, Sở Bí Mật, Department of Mysteries, Wizengamot, St Mungo, Purge & Dowse, Dai Llewellyn, Janus Thickey, Azkaban, Ekrizdis, Nurmengard, Erkstag, /map, /dev | I. BỘ PHÁP THUẬT ANH (BRITISH MINISTRY OF MAGIC — TRUNG TÂM LONDON, NGẦM DƯỚI LÒNG ĐẤT) \| II. BỆNH VIỆN THÁNH MUNGO (ST MUNGO'S HOSPITAL FOR MAGICAL MALADIES AND INJURIES — LONDON) \| III. HỆ THỐNG NHÀ NGỤC & NƠI GIAM… | `~6,601` |
| [`07`](#s07) | `02_zones/z06_international_highlands.md` | quốc tế, MACUSA, New York, Paris, Place Cachée, Berlin, Bhutan, Quế Lâm, Ai Cập, Romania, Albania, Highlands, Feldcroft, Cragcroft, Hogsfield, Irondale (+2) | I. ĐỊA CHÍNH TRỊ PHÙ THỦY KHÁC BẢN ĐỒ MUGGLE \| II. HỒ SƠ ĐỊA LÝ 6 CHÂU LỤC (TỪ CẬN ĐẠI ĐẾN HIỆN ĐẠI) \| III. 11 LÀNG CAO NGUYÊN SCOTLAND & 14 VÙNG HIGHLANDS (1890s · [T6:HOGWARTS LEGACY]) | `~4,528` |
| [`08`](#s08) | `02_zones/z07_muggle_liminal_horcrux.md` | Privet Drive, Little Whinging, Grunnings, Cokeworth, Railview, Spinner's End, túp lều giữa biển, Little Hangleton, Nhà Riddle, Chòi Gaunt, Stoatshead, ông Roberts, Số 10 Downing, Thủ tướng Muggle… | I. SỐ 4 ĐƯỜNG PRIVET DRIVE & VÙNG LITTLE WHINGING (HẠT SURREY) \| II. CÔNG TY GRUNNINGS, THỊ TRẤN COKEWORTH (RAILVIEW & SPINNER'S END) & TÚP LỀU GIỮA BIỂN \| III. NGÔI LÀNG LITTLE HANGLETON (4 ĐIỂM NÚT LINH HỒN… | `~3,557` |
| [`09`](#s09) | `02_zones/z08_global_school_campuses.md` | trường học, Beauxbatons, Durmstrang, Ilvermorny, Castelobruxo, Mahoutokoro, Uagadou, Koldovstoretz, W.A.D.A., trường Muggle, Smeltings, Eton, Cambridge, Tam Pháp Thuật | I. NGUYÊN TẮC GIÁO DỤC TOÀN CẦU \| II. BẢNG TỔNG HỢP 8/11 ĐẠI HỌC VIỆN PHÁP THUẬT \| III. 8 TRƯỜNG CHUYÊN NGÀNH · 3 CƠ SỞ PHỤ · 4 GIẢI LIÊN TRƯỜNG & 8 TRƯỜNG MUGGLE | `~2,682` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 02_zones/z00_route_net_matrix.md ==================== -->
---
shard_id: "z00_route_net_matrix"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["ROUTE-NET", "di chuyển", "khoảng cách", "km", "Độn thổ", "Mạng Floo", "Khóa Cảng", "Xe đò Hiệp sĩ", "Hogwarts Express", "Cú đưa thư", "liên lạc", "/map"]
timeline_locks:
  - "1827-1835: Bộ trưởng Ottaline Gambol đưa Hogwarts Express vào chạy"
  - "1935: Jocunda Sykes bay chổi Oakshaft 79 vượt Đại Tây Dương (trước đó chủ yếu đi tàu thủy)"
  - "1997-1998: Mạng bồn cầu Bộ Pháp thuật, kiểm soát Mạng Floo/Cú đưa thư, bùa Taboo"
---

# MA TRẬN CỰ LY (`ROUTE-NET km`), VẬT LÝ 8 PHƯƠNG TIỆN & 9 KÊNH LIÊN LẠC PHÁP THUẬT

## I. MA TRẬN CỰ LY & THỜI GIAN DI CHUYỂN ANH QUỐC – QUỐC TẾ (`100％ HỆ MÉT`)
| Tuyến Đường (`A ↔ B`) | Cự Ly (`km`) | Phương Tiện & `ETA` (Không Độn Thổ/Floo) | Rủi Ro & Chặn Phép |
| :--- | :---: | :--- | :--- |
| **London (King's Cross) ↔ Hogsmeade / Hogwarts** | `~750–800 km` | Hogwarts Express: ~8h (`11:00→19:00`, ~95–100 km/h) · Xe bay *Ford Anglia*: ~8–9h (quá nhiệt) · *Firebolt* (241 km/h): ~3,5–4h. | Chặn Độn thổ/Floo trực tiếp vào lâu đài (trừ Floo kiểm soát & Khóa Cảng HT). |
| **Ga Hogsmeade ↔ Cổng Hogwarts** | `~1–2 km` | Thuyền Hồ Đen: 15–20p · Xe *Thestral*: 10–15p · Đi bộ: 15–25p. | Mưa/tuyết dốc trơn. |
| **Làng Hogsmeade ↔ Cổng Hogwarts** | `~1–1,5 km` | Đi bộ: 15–20p · Hầm *One-Eyed Witch* → *Honeydukes*: 30–40p (đất gồ ghề). | 1997–98: `Caterwauling Charm` + `Anti-Disapparition`. |
| **London (Cái Vạc Lủng) ↔ Little Whinging (Surrey)** | `~40–45 km` | Xe hơi Muggle: 1–1,5h · Xe đò Hiệp sĩ: vài cú nhảy nổ *"ĐÙNG!"* (vài phút). | Lò sưởi nhà Dursley bít kín (1994). |
| **London ↔ Ottery St Catchpole (Devon · Hang Sóc)** | `~260 km` | Tàu/Xe: 3–4h · Floo/Độn thổ: tức thì (cần bằng 17+). | Độn thổ xa dễ Phân thân (*Splinching*). |
| **London ↔ Thái ấp Malfoy (Wiltshire)** | `~145–160 km` | Chổi/Ngựa bay: 1–2h · Floo/Độn thổ: tức thì (khi có quyền). | Cổng sắt rào phép chặn người lạ. |
| **London ↔ Tinworth (`Shell Cottage`, Cornwall)** | `~420–450 km` | Độn thổ: tức thì (chỉ khi Bill tiết lộ *Fidelius*). | Gió biển Đại Tây Dương. |
| **London ↔ Godric's Hollow (West Country)** | `~200–250 km` | Đường bộ: 3–4h · Độn thổ: tức thì. | Làng hỗn hợp Muggle (bắt buộc che giấu). |
| **London ↔ Cokeworth (`Spinner's End`) / Little Hangleton** | `~180–230 km` | Tàu/Xe: 2,5–3h · Độn thổ/Khóa Cảng: tức thì. | Cokeworth đông Muggle; Little Hangleton vắng. |
| **London ↔ Paris (`Place Cachée`) / Berlin / Alps (`Nurmengard`)** | `~345 / 930 / 1.100 km` | Khóa Cảng Quốc tế (Sở Giao thông cấp phép), tàu/thuyền, chổi/xe bay *Abraxan*. | Độn thổ vượt biển/biên giới rủi ro cực cao (bậc thầy như Voldemort vẫn phải bay tới gần Anh mới Độn thổ được!). |
| **Châu Âu ↔ New York (`MACUSA`) / Châu Mỹ** | `~5.500+ km` | Tàu thủy xuyên Đại Tây Dương (phổ biến trước 1935), Khóa Cảng liên lục địa, chổi đường trường (*Oakshaft 79* 1935). | KHÔNG Độn thổ xuyên đại dương. |

## II. VẬT LÝ `8` PHƯƠNG THỨC DI CHUYỂN & `9` KÊNH LIÊN LẠC
```yaml
wizarding_transit_8_modes:
  1_Apparition:       "Tức thì (nổ 'crack'); đòi hỏi tuổi 17+, bằng Bộ (học phí 12G) & nguyên tắc 3D (Destination-Determination-Deliberation). Lỗi -> Splinching (rớt chi/da). Giảm ổn định theo cự ly; bị chặn bởi Anti-Apparition/Anti-Disapparition (Gia tinh xuyên rào bình thường!)."
  2_Floo_Network:     "Bột Floo (Ignatia Wildsmith, TK 13) ném lò sưởi bùng lửa xanh lục -> bước vào đọc rõ địa chỉ (hít tro nói nhịu 'Diagonally' bay sang Hẻm Xoay!). Sở Giao thông quản lý đấu nối & có thể giám sát/khóa lò sưởi (Umbridge 1995-96)."
  3_Portkey:          "Bùa Portus (quản lý cực chặt tại Tầng 6 Bộ; tự tạo = trọng tội). Cảm giác móc sắt giật sau rốn; 2 dạng: hẹn giờ (ủng đồi Stoatshead 05:07) hoặc chạm kích hoạt (Cúp Tam Pháp Thuật 2 chiều). Xuyên được rào chống Độn thổ Hogwarts nếu HT kích hoạt."
  4_Knight_Bus:       "Xe buýt 3 tầng tím khẩn cấp; giơ tay cầm đũa ra lề đường gọi. Mọi chướng ngại tự nhảy né sang bên; bên trong xếp giường đồng thau trượt lắc. Vé London: 11S | +sô-cô-la nóng 13S | +bình nước nóng & bàn chải 15S. Lơ xe: Stan Shunpike; tài xế: Ernie Prang."
  5_Hogwarts_Express: "Đầu máy hơi nước đỏ thẫm chạy 6 chuyến khứ hồi/năm (Sân ga 9¾ King's Cross <-> Hogsmeade; 11:00 AM 01/09). [T3:Q8] Trolley Witch giữ tàu ~190 năm chặn nhảy tàu bằng bánh bí ngô nổ."
  6_Brooms_Beasts_Car: "Chổi bay (Shooting Star -> Nimbus -> Firebolt 241 km/h), Thảm bay (hợp pháp châu Á/Trung Đông, CẤM nhập Anh!), Ngựa bay (Abraxan, Thestral, Aethonan, Granian), Ô tô/Mô-tô độ phép (Ford Anglia, mô-tô Sirius) — ưu điểm: KHÔNG kích hoạt The Trace!"
  7_Vanishing_Cabinet: "Dịch chuyển tức thời giữa 2 tủ song sinh bất chấp mọi kết giới chống Độn thổ (Borgin & Burkes <-> Phòng Yêu Cầu 1997). Tủ hỏng làm vật sống kẹt lơ lửng giữa hai chiều không gian (Graham Montague 1996)."
  8_Toilet_Network:   "Mạng lưới bồn cầu công cộng tự xả cuốn nhân viên xuống Atrium Bộ Pháp thuật (1997-98) — dùng xu vàng kích hoạt, ra ngoài khô ráo."

wizarding_comms_9_channels:
  1_Instant_0m:       "Thần Hộ mệnh biết nói (Dumbledore sáng chế cho Hội — 0 thể chặn/giả giọng) | Đồng xu Protean (D.A.) & Dấu hiệu Hắc ám | Gương Hai Chiều (Sirius-Harry) | Đầu người nói qua lửa Floo | Tín hiệu Taboo (1997-98)."
  2_NearInstant_5m:   "Mạng Chân dung Song sinh (Phineas Nigellus Hogwarts<->Grimmauld; Dilys Derwent Hogwarts<->St. Mungo; Everard Hogwarts<->Bộ; Ulick Gamp Số 10 Downing)."
  3_Short_to_Slow:    "Cú đưa thư (định vị người nhận 0 cần địa chỉ; Bưu điện Hogsmeade xếp màu theo tốc độ; báo Daily Prophet 5K nhét túi chân cú; nội địa 2-12h, quốc tế 1-4 ngày; bị chặn xét 1995-98; né bằng Owl-Proofing Charm) | Chim nhiệt đới đường xa (Sirius) | Thư Sấm (Howler — gào to rồi tự đốt tro) | Máy bay giấy tím liên bộ (thay chuột Memorandum Rodentium) | Đài Wireless (WWN) & Đài lậu Potterwatch (đổi mật khẩu từng kỳ)."
```

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 02_zones/z01_hogwarts_castle.md ==================== -->
---
shard_id: "z01_hogwarts_castle"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Hogwarts", "Đại Sảnh Đường", "Phòng Yêu Cầu", "Phòng chứa Bí mật", "4 Nhà", "mật khẩu", "142 cầu thang", "7 lối bí mật", "Bệnh thất", "Thư viện", "Nhà bếp", "Văn phòng Hiệu trưởng", "Filch", "Peeves", "/map"]
timeline_locks:
  - "0990s: 4 Nhà sáng lập xây lâu đài | 1700s: Corvinus Gaunt giấu lối Phòng chứa khi lắp ống nước"
  - "1876: Eupraxia Mole ký hiệp ước 3 đặc quyền với Peeves sau vụ bẫy thất bại của Rancorous Carpe"
  - "1943: Tom Riddle mở Phòng chứa (Myrtle chết) | 1991-92: 7 ải Đá Phù thủy tầng 3 | 1992-93: Basilisk"
  - "1995-96: Văn phòng HT tự khóa không nhận Umbridge | 1996-97: Tủ Biến Mất | 1997-98: Hầm Đầu Heo, Lửa Quỷ đốt Phòng Yêu Cầu (02/05/1998)"
  - "1998-2021+: Minerva McGonagall làm Hiệu trưởng"
---

# KIẾN TRÚC VI MÔ LÂU ĐÀI HOGWARTS, 4 NHÀ, `7+2` LỐI MẬT, PHÒNG YÊU CẦU & NHÂN SỰ QUẢN TRỊ

## I. PHÒNG VỆ TỔNG THỂ & CẤU TRÚC ĐỘNG
* **Che giấu & Chặn phép:** Cao nguyên Scotland, `Unplottable`, `Repello Muggletum` (Muggle thấy phế tích đổ nát + biển *"NGUY HIỂM, CẤM VÀO"*), màn ma lực dày làm hỏng sạch điện Muggle. Chặn Độn thổ (trừ Gia tinh, Phượng hoàng, Khóa Cảng HT, Tủ Biến Mất & 1h/tuần học Độn thổ tại Đại Sảnh Đường).
* **142 Cầu thang & Cửa kén chọn:** Cầu thang rộng/hẹp đổi hướng vào Thứ Sáu, có bậc hụt phải nhảy qua, thang xoắn tự xoay; cửa chỉ mở khi xin lễ phép hoặc cù lét; tường giả; tranh tự đi thăm khung nhau; cổng sắt rèn gắn **2 trụ tượng lợn lòi có cánh (*winged boars*)**.

## II. BỐN NHÀ HOGWARTS, CƠ CHẾ PHÒNG SINH HOẠT CHUNG & MẬT MÃ
| Nhà | Sáng lập · Màu · Linh vật · Nguyên tố · Ma | Vị trí · Lối vào · Bẫy phòng vệ | Mật khẩu / Câu đố chính sử |
| :--- | :--- | :--- | :--- |
| **Gryffindor** | Godric · Đỏ thắm–Vàng · Sư tử · Lửa · *Nick Suýt Mất Đầu* | Tháp Gryffindor (Tầng 7) · **Chân dung Bà Béo** (1993: *Hiệp sĩ Cadogan*). **Bẫy:** Nam sinh bước lên cầu thang phòng nữ -> biến thành cầu trượt đá! (Nữ lên phòng nam bình thường). | Đổi định kỳ: *Caput Draconis, Pig Snout, Wattlebird, Fortuna Major, Flibbertigibbet, Oddsbodikins, Fairy Lights, Balderdash, Mimbulus Mimbletonia, Baubles, Abstinence, Quid Agis, Tapeworm, Banana Fritters, Dilligrout*. |
| **Hufflepuff** | Helga · Vàng–Đen · Con Lửng · Đất · *Cha Mập* | Hầm cạnh hành lang Nhà bếp · **Thùng gỗ hàng 2 cái thứ 2 từ dưới lên**: gõ nhịp 5 lần **`"Hel-ga Huf-fle-puff"`**. **Bẫy:** Gõ sai bị thùng kế bên **xịt giấm chua** (>1000 năm chưa người ngoài nào lọt vào!). | Cố định 1000 năm: nhịp **`Hel-ga Huf-fle-puff`**. |
| **Ravenclaw** | Rowena · Xanh lam–Đồng (`[T1]`) · **Đại bàng** (`[T4]` đổi Quạ) · Khí · *Bà Xám* | Tháp Ravenclaw (Tây) · Cửa gỗ 0 lỗ khóa gắn **vòng gõ đồng Đại bàng**. Hỏi **1 câu đố triết học mới mỗi lần** (sai đứng ngoài đợi người khác giải giúp!). | *"Phượng hoàng hay Ngọn lửa có trước?"* → *"Vòng tròn không điểm đầu"* (Luna) · *"Vật biến mất đi đâu?"* → *"Vào cõi phi tồn tại, tức mọi nơi"* (McGonagall). |
| **Slytherin** | Salazar · Lục bảo–Bạc · Rắn · Nước · *Nam tước Đẫm máu* | Hầm ngục **dưới đáy Hồ Đen** (ánh lục xuyên nước, đôi khi thấy Mực Khổng lồ) · **Tường đá ẩm trơn** trượt ngang mở lối. | Đổi mỗi 2 tuần (*1992: `"Pure-blood"`*). |

## III. SƠ ĐỒ TỪNG TẦNG LÂU ĐÀI (`HẦM SÂU → TẦNG 7 & THÁP`)
| Tầng | Khu vực & Phòng trọng yếu | Tiểu tiết kiến trúc, đạo cụ & sự kiện |
| :--- | :--- | :--- |
| **Hầm Sâu & Hầm Ngục** | `Chamber of Secrets` · `Philosopher's Stone Chambers` · `Slytherin Common Room` · `9 khu Potions` · `Deathday Party Hall` | **Phòng chứa Bí mật** (sâu dưới Hồ Đen; mở từ bồn rửa khắc rắn đồng WC Myrtle tầng 2 bằng Xà ngữ -> ống trượt -> xương nhỏ -> xác da Basilisk -> cổng rắn ngọc -> tượng Salazar thả Tử xà) · **Hầm Tử nhật:** nến đen tỏa sáng xanh, đồ ăn thối (31/10/1992). |
| **Tầng Hầm Nổi** | `Hufflepuff` · `Hogwarts Kitchens` · `Boathouse` | **Nhà bếp:** ngay dưới Đại Sảnh Đường (4 bàn ăn bản sao dịch chuyển đồ ăn thẳng lên trên!); vào qua tranh bát trái cây -> **cù lét quả lê xanh** hóa tay nắm đồng; >100 gia tinh (+ Dobby 1G/tuần & Winky từ 1994) · **Nhà thuyền:** bến Năm 1 & nơi Voldemort giết Snape (02/05/1998). |
| **Tầng Trệt** | `Entrance Hall` · `Great Hall` · `Staffroom` · `Filch's Office` · `Classroom 1B & 11 (Firenze)` · Sân trong | **Tiền sảnh:** 4 đồng hồ cát Điểm Nhà (hồng ngọc/hoàng ngọc/lam ngọc/lục bảo) · **Đại Sảnh Đường:** trần phản chiếu trời thật, nến bay, 4 bàn dài + bàn GV · **Văn phòng Filch vi mô:** 0 cửa sổ, đèn dầu treo thấp, **mùi cá chiên**, tủ hồ sơ (ngăn riêng Fred & George), xích cùm đánh bóng, **437 đồ cấm**, ngăn kéo *"Bị tịch thu & Rất nguy hiểm"* (từng chứa Bản đồ Đạo tặc), phong bì tím bạc **`Kwikspell`**! · **Phòng GV:** tủ Boggart 1993, 2 gargoyle gác. |
| **Tầng 1** | `Hospital Wing` (Bệnh thất + Văn phòng Pomfrey) · `Văn phòng McGonagall` · `4F (Lịch sử)` · `Class 1` · `Muggle Studies + Showroom` · `Tapestry Corridor` | **Văn phòng McGonagall:** có cửa mật trên tường dẫn vào **phòng ngủ lát đá đơn sơ** (từ sau khi chồng mất ~1985) · **Tapestry Corridor:** dẫn xuống Kho nguyên liệu Độc dược riêng của Snape. |
| **Tầng 2** | `Moaning Myrtle's Bathroom` · `Class 31` · `Tượng Gregory the Smarmy` (cánh Đông) | WC nữ hỏng, bồn rửa khắc rắn đồng, nấu lén *Polyjuice* 1992; Bà Norris hóa đá ngay vũng nước hành lang 31/10/1992. |
| **Tầng 3** | `Third-floor Corridor` · `Library` · `Trophy Room` · `Armour Gallery` · `2E (Bùa)` · `3C (DADA)` · `7A (Số học)` · `Tượng One-Eyed Witch` | **7 ải Đá Phù thủy (1991–92):** Fluffy → Devil's Snare → Chìa khóa bay → Bàn cờ khổng lồ → Troll núi → 7 chai độc dược Snape → Gương *Erised* · **Phòng Truyền thống:** 0 khóa, huân chương `Special Award` của T.M. Riddle. |
| **Tầng 4** | `Restricted Section` · `Class 67 (Lý thuyết PT)` · `Văn phòng Binns` · `Mirror Secret Passage` | Khu Vực Cấm ngăn dây thừng (cần chữ ký GV; **bà Irma Pince** ếm bùa đánh đầu kẻ làm hỏng sách); lối gương đã sập từ 1992. |
| **Tầng 5** | `Prefects' Bathroom` · `Art` · `Music` · `5B` | **Nhà tắm Huynh trưởng:** qua tượng `Boris the Bewildered`, cửa thứ 4 bên trái (1994–95: `"Pine-fresh"`), bồn cỡ hồ bơi có ván nhảy, ~100 vòi vàng đính ngọc phun bọt màu, tranh tiên cá ngủ; chỉ 8 Huynh trưởng + Thủ lĩnh + Đội trưởng Quidditch được vào. |
| **Tầng 6** | `6A (Cổ ngữ Runes)` · `6B` · `Boys' Bathroom` (Harry đấu Draco bằng `Sectumsempra` 03/1997) · `Văn phòng Slughorn` | Hành lang Đông yên tĩnh. |
| **Tầng 7** | `Room of Requirement` · `Gryffindor Tower` · `7B & 7C` · Cửa sập lên Tháp Bắc | Hành lang trái đối diện thảm thêu **`Barnabas the Barmy`** dạy Troll múa ba-lê. |
| **Các Tháp** | `Astronomy Tower` (cao nhất; Dumbledore mất 30/06/1997) · `Headmaster's Office` · `Ravenclaw Tower` · `North Tower` · `South Tower` · `West Tower (Owlery)` | **Văn phòng Hiệu trưởng:** tượng Gargoyle gác + mật khẩu kẹo (*Sherbet Lemon, Cockroach Cluster, Fizzing Whizzbee, Acid Pops, Dumbledore, Toffee Eclair*; tự khóa không nhận Umbridge 1996); dụng cụ bạc, `Pensieve`, Fawkes, Nón Phân loại, Gươm Gryffindor, tranh cựu HT nối St. Mungo (`Dilys Derwent`), Bộ (`Everard`) & Grimmauld (`Phineas Nigellus`). |

## IV. `7+2` LỐI BÍ MẬT, PHÒNG YÊU CẦU & NHÂN SỰ QUẢN TRỊ LỊCH SỬ
```yaml
secret_passages_and_ror:
  7_marauder_passages:
    unknown_to_filch_3: "(1) Bướu tượng One-Eyed Witch (Tầng 3, đọc 'Dissendium') -> hầm rượu Honeydukes | (2) Sau Tấm Gương Tầng 4 -> Hogsmeade (rộng chứa hội kín nhưng SẬP NĂM 1992) | (3) Dưới gốc Cây Liễu Roi (nhấn mấu sần) -> Lều Hét."
    known_to_filch_4:   "(4) Sau tượng Gregory the Smarmy (Tầng 2 cánh Đông — Fred & George tìm ra ngay tuần đầu Năm 1!) | (5-7) 3 lối khác bị Filch chặn/theo dõi (sách không ghi tọa độ cụ thể)."
  off_map_passages_2:   "(8) Cặp Tủ Biến Mất (1997: Phòng Yêu Cầu <-> Borgin & Burkes) | (9) Đường hầm sau chân dung Ariana Dumbledore (1998: Phòng Yêu Cầu <-> Quán Đầu Heo)."
  room_of_requirement_4_laws:
    open:   "Đi ngang bức tường trống Tầng 7 đúng 3 LẦN, tập trung nghĩ chính xác thứ cần. Không hiện trên Bản đồ Đạo tặc; chặn Độn thổ kể cả Gia tinh!"
    laws_4: "(1) KHÔNG tạo được thức ăn (Ngoại lệ #1 Gamp -> phải tự đục hầm sang quán Đầu Heo 1998) | (2) Không đổi dạng khi đang có người trong phòng (phải hỏi đúng câu khóa sát nghĩa) | (3) Room of Hidden Things chứa núi đồ cổ + Vương miện Ravenclaw (kháng Accio) -> cháy rụi bởi Fiendfyre của Crabbe (02/05/1998) | (4) Biến hình linh hoạt tới cả phòng đầy bô (Dumbledore) hoặc đệm giải rượu cho Winky (Dobby)."

governance_and_non_teaching_staff:
  board_of_governors: "12 thành viên có quyền bổ nhiệm/đình chỉ Hiệu trưởng (Lucius Malfoy ép 11 người đình chỉ Dumbledore 05/1993 -> bị đuổi khỏi Hội đồng)."
  headmasters:        "Phyllida Spore (<1408) · Edessa Sakndenberg (<1503) · Fytherley Undercliffe (<1531) · Niamh Fitzgerald (Tudor) · Ambrose Swott · Vindictus Viridian (~1703) · Dilys Derwent (1741-68) · Everard · Dexter Fortescue · Elizabeth Burke (<1925) · Eupraxia Mole (1870s — hiệp ước Peeves 1876!) · Phineas Nigellus Black (1847-1925, HT 1890s) · Armando Dippet (~1956) · Albus Dumbledore (~1956-30/06/1997; tạm đình chỉ 05/1993 McGonagall & 04-06/1996 Umbridge) · Severus Snape (1997-98) · Minerva McGonagall (1998-2021+). (LƯU Ý: Newt Scamander KHÔNG bao giờ là Hiệu trưởng!)"
  caretakers_5:       "(1) Hankerton Humble (Trung cổ, thù Peeves đầu tiên) | (2) Rancorous Carpe (1876, bẫy chuông kính bắt Peeves nổ khiến sơ tán trường 3 ngày -> nghỉ hưu) | (3) Gladwin Moon (1890s [HL]) | (4) Apollyon Pringle (~1961-68+, dùng roi đánh sẹo Arthur Weasley) | (5) Argus Filch (~1973+, Squib)."
  other_staff:        "Gamekeepers: Ogg (~1940s-60s) -> Rubeus Hagrid (phụ tá 1943 -> chính thức ~1960s-2011+) | Thủ thư: Agnes Scribner (1890s) -> Irma Pince (1990s) | Y tá: Noreen Blainey (1890s) -> Poppy Pomfrey (1990s) | Cung ứng: Lucinda Thomsonicle-Pocus."
```

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 02_zones/z02_hogwarts_grounds.md ==================== -->
---
shard_id: "z02_hogwarts_grounds"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["khuôn viên", "chòi Hagrid", "Nhà kính", "Liễu Roi", "Sân Quidditch", "Tháp Cú", "Hồ Đen", "Rừng Cấm", "mộ Dumbledore", "/map"]
timeline_locks:
  - "1971: Trồng Cây Liễu Roi che miệng hầm Lều Hét cho Remus Lupin"
  - "1992-09-01: Xe bay Ford Anglia đâm Liễu Roi rồi chạy hoang vào Rừng Cấm"
  - "1997-06: An táng Albus Dumbledore bên bờ Nam Hồ Đen (Voldemort cạy mộ 03/1998)"
---

# KHUÔN VIÊN NGOÀI HOGWARTS (`GROUNDS`), 7 NHÀ KÍNH, `HỒ ĐEN` & `RỪNG CẤM`

```yaml
hogwarts_outer_grounds:
  hagrids_hut_and_patch: "Chòi gỗ 1 phòng ở bìa bãi cỏ gần Rừng Cấm: trần treo thịt hun khói & gà trĩ, nỏ & ủng cao su ngoài cửa, chó săn Fang, lò sưởi lớn, vườn bí rợ khổng lồ (Hagrid ếm Engorgio dịp Halloween). Bị Thorfinn Rowle phóng lửa `Incendio` đốt 30/06/1997."
  greenhouses_1_to_7:    "Tách rời ngoài bãi cỏ [T1:Sách gốc] vs nối cánh mái kính vào Hành lang Bùa chú [T4:Phim & HL]. Greenhouse 1 (Năm 1) -> Greenhouse 3 (khóa kín, cây nguy hiểm: Mandrake, Bubotuber, Venomous Tentacula, Snargaluff, Hoa Tán Dù) -> Greenhouse 4..7 + Outskirts Greenhouse + Herbology Store + Vegetable patch."
  whomping_willow:       "Trồng ~1971 trên miệng hầm Lều Hét để cách ly Remus Lupin trăng tròn. Điểm huyệt bất động: cái mấu sần nhỏ sát gốc (chọc gậy dài hoặc Crookshanks nhấn). Lịch sử: Davey Gudgeon suýt mù mắt -> cấm lại gần; Ford Anglia đâm 01/09/1992 (Sprout phải băng bó nẹp cành!); Nimbus 2000 vỡ tan 11/1993."
  quidditch_pitch:       "Hình bầu dục 500 × 180 feet (~152 × 55m), 3 vòng gôn vàng cao 50ft (~15m) mỗi đầu, khán đài cao dựng cờ 4 Nhà, phòng thay đồ & phòng bóng. Vòng 3 Tam Pháp Thuật (06/1995) cải tạo thành Mê cung hàng rào cao 20ft (chứa Skrewt, Boggart, Limbo Mist, Sphinx, Acromantula)."
  owlery_west_tower:     "Tháp đá tròn không cửa kính trên vách đá phía Tây, gió lùa lạnh buốt, đầy phân cú, rơm & xương chuột — chỗ ở của hàng trăm con cú trường & cú học sinh."

black_lake_ecosystem:
  geography:      "Hồ nước ngọt cực sâu, lạnh quanh năm ở chân vách đá lâu đài; nối cửa ngầm với Phòng chứa Bí mật & nhìn xuyên qua cửa kính hầm Slytherin."
  inhabitants:    "Mực Khổng lồ (Giant Squid — hiền lành, thích nướng bánh mì, cứu Dennis Creevey 1994) | Làng đá tộc Người cá Scotland Selkies (thủ lĩnh Merchieftainess Murcus — sân Vòng 2 Tam Pháp Thuật 24/02/1995) | Bầy thủy quái Grindylow | Hippocampus | Kelpie [HL/MA]."
  white_tomb:     "Ngôi mộ cẩm thạch trắng của Albus Dumbledore đặt bên bờ Nam Hồ Đen (lễ tang 06/1997; Voldemort cạy nắp cướp Đũa Cơm nguội tháng 03/1998; Harry trả lại Đũa Cơm nguội sau trận chiến [T1])."

forbidden_forest_territories:
  access_rule:    "Nghiêm cấm học sinh bước vào (ngoại lệ: tiết CoMC ven rừng & cấm túc cùng Hagrid)."
  zones_and_factions:
    Centaurs:     "Lãnh địa đàn Nhân mã (Magorian, Bane, Ronan; Firenze trước 1996) — cực kỳ thù địch người xâm phạm (lôi Umbridge đi 06/1996)."
    Acromantula:  "Hố sâu mạng nhện khổng lồ của gia tộc Aragog (mất 04/1997) & vợ Mosag cùng hàng trăm con cháu (tập kích lâu đài đêm 02/05/1998)."
    Other_Beasts: "Đàn Vong mã (Thestrals — kéo xe trường, Hagrid thuần dưỡng) | Bạch kỳ mã (Unicorns — bị Quirrell/Voldemort săn uống máu 1991-92) | Chó sói | Người khổng lồ Grawp (cao ~4.9m, Hagrid giấu từ 1996) | Chiếc xe bay Ford Anglia hóa hoang tự do (từ 09/1992, cứu Harry & Ron khỏi bầy nhện 05/1993) | Từng nuôi tạm Buckbeak (1994) & Fluffy (thả về Hy Lạp)."
```

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 02_zones/z03_magical_london.md ==================== -->
---
shard_id: "z03_magical_london"
scope: "ON_DEMAND"
era_lock: "1106 - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["London", "Cái Vạc Lủng", "Leaky Cauldron", "Hẻm Xéo", "Diagon Alley", "Carkitt", "Hẻm Xoay", "Knockturn Alley", "Borgin", "Gringotts", "Hầm 713", "Hầm Lestrange", "Sân ga 9 ¾", "Grimmauld", "/map", "/inv"]
timeline_locks:
  - "1106: Lập Mr Mulpepper | 1207: Slug & Jiggers | 1474: Gringotts | TK 16: Cái Vạc Lủng"
  - "1991-1992: Giá độc dược tại Mr Mulpepper giảm 80％ | 1996-1998: Hẻm Xéo đìu hiu, WWW số 93 khai trương, Florean & Ollivander bị bắt"
  - "1997-09-02: Yaxley bám áo Hermione làm lộ Grimmauld Place #12 | 1998-05-01: Bộ ba cướp Hầm Lestrange cưỡi Rồng thoát"
---

# LONDON PHÉP THUẬT: `CÁI VẠC LỦNG` · `HẺM XÉO` · `HẺM XOAY` · `GRINGOTTS` · `SÂN GA 9 ¾` & `GRIMMAULD #12`

```yaml
leaky_cauldron_and_portals:
  portals: "Charing Cross Road -> Cái Vạc Lủng (Số 1 Hẻm Xéo) -> sân sau gõ gạch '3 lên, 2 ngang' trên thùng rác -> Hẻm Xéo | King's Cross lao qua rào gạch giữa ga 9 & 10 -> Sân ga 9¾ (Trolley Witch [Q8] canh ~190 năm)."
  leaky_cauldron: "Lập đầu TK 16 bởi Daisy Dodderidge (1467-1555); 1692 Ulick Gamp bảo vệ làm cổng Hẻm Xéo; cuối TK 19 phù thủy ếm Bùa Lú thợ xây Charing Cross Road giữ quán. Chủ quán: Tom (1990s) -> Hannah Abbott (hậu chiến). Bia đặc trưng: Gamp's Old Gregarious (>300 năm chưa ai uống hết 1 pint dù treo thưởng 100G!). Tầng trên có phòng trọ gương nói chuyện (Harry ở 3 tuần hè 1993)."

diagon_alley_carkitt_horizont:
  era_vibe:   "1991-95: sầm uất · 1996-98: đìu hiu, áp phích truy nã, đồ phòng thủ giả bán dạo, Scribbulus bỏ hoang, Florean & Ollivander mất tích."
  core_shops:
    Ollivanders:        "Từ 382 TCN · hẹp bụi, 1 gối tím · đũa chuẩn = 7G."
    Flourish_Blotts:    "Sách xếp tận trần; từng nhập Invisible Book of Invisibility (0 tìm thấy!) & Monster Book of Monsters; 1992 Lockhart ký sách + Lucius nhét nhật ký Riddle vào vạc Ginny."
    Apothecary_North:   "Mùi trứng thối + bắp cải ôi · Sừng Kỳ lân 21G, mắt bọ cứng 5K/muỗng · Penny Haywood làm việc hậu tốt nghiệp [HM]."
    Madam_Malkin_vs_TT: "Madam Malkin (áo chùng mọi dịp, gặp Draco 1991 & 1996) | Twilfitt & Tattings (áo chùng quý tộc cao cấp)."
    Quality_Quidditch:  "Trưng bày Nimbus 2000 (91), 2001 (92), Firebolt (93); sát Scribbulus & vòm vào Hẻm Xoay."
    Pets_and_Cauldrons: "Eeylops Owl Emporium (mua Hedwig 1991) | Magical Menagerie (cóc tím, chuột nhảy dây, Rat Tonic chai đỏ, Crookshanks 1993) | Potage's Cauldron Shop (Thiếc 15G, Đồng thau 21G, Đồng đỏ 25G, Tự khuấy, Gấp gọn)."
    Fortescue_and_WWW:  "Florean Fortescue Ice Cream (kem miễn phí hè 1993, bị giết hè 1996) | Weasleys' Wizard Wheezes (#93 Hẻm Xéo, vốn 1.000G từ Harry, khai trương 1996, Ron đồng quản lý từ 2000)."
    Other_Canon_Shops:  "Slug & Jiggers (1207) | Mr Mulpepper (1106) | Madam Primpernelle's (mỹ phẩm) | Gambol & Japes (đồ giỡn cũ) | Scribbulus (mực/bút) | Daily Prophet HQ | WhizzHard Books (129a) & Obscurus Books (18a) | Second-Hand Robes/Brooms | Cranville Quincey's Junkshop | GalleLoans (#343 South [T4:OotP], lãi cắt cổ 239.45％!) | Terrortours | STV HQ | Floo-Pow HQ | Amanuensis Quills | Broom Brakes Service | Jimmy Kiddell's Wands | Boogermongers | Flail & Hyde | Harvey's Hats | Accioffee! | Brews & Stews | Bernie Balls Fireworks."
  carkitt_market_17:    "[WWoHP/MA] Ngõ mái vòm sắt kiểu Victoria: Apothecary, Bowman E. Wright Blacksmith, Cogg & Bell, Concordia & Plunkett, Dr Filibuster's Fireworks, Eternelle's Elixir, Floriblunders, Globus Mundi Travel, Gringotts Money Exchange, The Hopping Pot, House-Elf Placement Agency, Jellied Eel, Museum of Muggle Curiosities, Owl Post, Shutterbutton's Photo, Stowe & Packers Bags, Wands by Gregorovitch, Wickermore's. (+ Horizont Alley nhánh song song)."

knockturn_alley:
  access:       "Vòm hẹp tối cạnh Scribbulus (hoặc nói nhịu Floo 'Diagonally!')."
  borgin_burkes: "#13B Knockturn Alley (Mr Borgin & Caractacus Burke). Tom Riddle làm nhân viên (~1945-50s). Hàng canon: Vanishing Cabinet (nối Hogwarts), Opal Necklace (giết 19 Muggle), Hand of Glory, lá bài máu, Poisonous Candles, Shrunken head, Borgin's Bottled Curio."
  mulpepper_branch_and_1991_92_crash: "Chi nhánh bí mật của Mr Mulpepper tại Hẻm Xoay [WU] bị giám sát chống buôn Máu Kỳ lân. Bảng sập giá 80％: Wiggenweld (8G 14S -> 1G 13S; Phial 8S) | Pepperup (11G 13S -> 2G 6S) | Antidote Common (8G 14S -> 2G 6S) | Anti-Paralysis (1G 3S) | Kit Y1-2 (5S) | Clabbert pustules (10S) | Dragon liver (1G) | Chizpurfle fangs (11S)."
  other_shops:  "The White Wyvern (quán rượu Hắc ám), Shyverwretch's Venoms & Poisons, Coffin House, Dystyl Phaelanges, Markus Scarr's Indelible Tattoos, Noggin & Bonce, Trackleshanks Locksmith, Starry Prophesier, Tallow & Hemp, Cobb & Webb's, Ariadne Spinner's, Moribund's, Pawnbrokers."

gringotts_wizarding_bank: # Yêu tinh vận hành từ 1474
  architecture: "Tòa cẩm thạch trắng; cửa đồng + cửa bạc khắc thơ cảnh báo trộm; ~100 yêu tinh cân tiền & soi đá quý; đường ray xe goòng lao sâu hàng dặm."
  security_5:   "(1) Chặn Độn thổ | (2) Cửa khóa: hầm nông dùng chìa; hầm sâu (713) vuốt ngón tay yêu tinh (người thường chạm bị hút nhốt bên trong, ~10 năm mở 1 lần!); hầm tối mật (Lestrange) dùng cả bàn tay yêu tinh | (3) Thác Nước Kẻ Trộm (Thief's Downfall) rửa sạch tức thì Polyjuice & mọi bùa ngụy trang rồi lật xe | (4) Rồng Bụng Sắt Ukraine 6 tấn (khống chế bằng Clankers) & xưa có Griffin (Tiffin) | (5) Lời nguyền Gemino (nhân đôi vô hạn) + Flagrante (nóng bỏng thịt)."
  vaults:       "687 (Potter — núi vàng) | 711 (Black — sâu, đối diện 687; để lại cho Harry 1996) | 713 (từng cất Hòn đá Phù thủy tới sáng 31/07/1991, chiều bị Quirrell đột nhập hụt) | Weasley (rất nông, 08/1992 còn 1G + vài Sickle) | Lestrange (sâu nhất, chứa Cúp Hufflepuff thật & Gươm Gryffindor giả)."

number_12_grimmauld_place: # Islington, London ("Grim Old Place")
  defenses:     "Unplottable + Anti-Apparition + Fidelius (Dumbledore giữ 1995-97 -> loãng ~20 thành viên Hội sau 30/06/1997) + Mimblewimble & bóng bụi chống Snape + miễn Taboo từ ngoài (lộ 02/09/1997 do Yaxley bám áo Hermione)."
  layout:       "Ẩn giữa số 11 & 13 | Hành lang trệt: Chân dung Walburga Black (Permanent Sticking Charm rít chửi), giá ô CHÂN TROLL, đầu gia tinh treo tường | Tầng khách: Thảm thêu Cây gia phả Black (đốt lỗ kẻ bị xóa), tủ Mề đay Slytherin, tổ Doxy rèm | Bếp tầng hầm: phòng họp Hội (cửa ếm Imperturbable Charm) & buồng Kreacher | Lầu trên: Phòng Sirius (áp phích Gryffindor/môtô dán vĩnh viễn) & phòng Regulus ('R.A.B.'). Harry kế thừa từ 06/1996."
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 02_zones/z04_hogsmeade_uk_villages.md ==================== -->
---
shard_id: "z04_hogsmeade_uk_villages"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Hogsmeade", "Ba Cây Chổi", "Đầu Heo", "Công tước Mật", "Honeydukes", "Zonko", "Lều Hét", "Godric's Hollow", "Hang Sóc", "Lovegood", "Thái ấp Malfoy", "Shell Cottage", "St Oswald", "/map"]
timeline_locks:
  - "TK 10: Hengist of Woodcroft lập Hogsmeade | 1612: Nổi loạn Yêu tinh lấy quán trọ làng làm tổng hành dinh"
  - "1971-1978: Remus Lupin hóa sói tại Lều Hét | 1982-1985: McGonagall & Elphinstone sống tại nhà nhỏ Hogsmeade"
  - "1996: Zonko đóng cửa | 1997-98: Caterwauling Charm quanh Hogsmeade; Delphini sinh tại Phủ Malfoy (~03/1998 [Q8])"
  - "2020 [T3:Q8]: Amos Diggory sống tại Viện dưỡng lão St. Oswald's"
---

# LÀNG HOGSMEADE & CÁC LÀNG HỖN HỢP · DINH THỰ PHÙ THỦY ANH QUỐC

```yaml
hogsmeade_village: # Ngôi làng DUY NHẤT 100％ phù thủy tại Anh (Cao nguyên Scotland)
  rules:        "HS Năm 3+ có chữ ký giám hộ mới được đi các cuối tuần quy định. 1997-98 đặt bùa Caterwauling & Anti-Disapparition."
  canon_1990s_shops:
    Three_Broomsticks: "Madam Rosmerta (bị Draco Imperio 1996-97); Bia bơ nóng 2S, rượu mật ong, Firewhisky, phòng họp kín."
    Hogs_Head:         "Aberforth Dumbledore (hôi mùi dê, mắt xanh hệt Albus); bẩn tối, khách trùm mũ (trứng rồng 1992, lập D.A. 10/1995); chân dung Ariana trên lò sưởi -> hầm nối Phòng Yêu Cầu (1998)."
    Honeydukes:        "Ambrosius Flume & vợ; Bertie Bott's, Ếch Sô-cô-la, Bút lông đường, Cockroach Clusters, Acid Pops, Fizzing Whizzbees, kẹo máu; hầm rượu nối tượng One-Eyed Witch."
    Other_Shops:       "Zonko's Joke Shop (đóng cửa 1996) | Dervish & Banges (sửa đồ phép) | Gladrags Wizardwear (vớ dị, có chi nhánh London & Paris) | Scrivenshaft's Quill Shop | Madam Puddifoot's Tea Shop (trà hồng sến hẹn Valentine 14/02/1996) | Bưu điện Cú (200-300 cú xếp màu theo tốc độ) | Ga Hogsmeade."
    Outskirts:         "Lều Hét (Shrieking Shack — đồn ma ám nhất Anh, thực chất là nơi Lupin hóa sói 1971-78, Voldemort đóng quân 02/05/1998) | Hang đá trên núi (Sirius & Buckbeak trốn 1994-95) | Nhà nhỏ McGonagall & Elphinstone (1982-85)."
  extended_1890s_HL_shops: "Ollivanders (chi nhánh Hogsmeade) | J. Pippin's Potions (từ 1753, Parry Pippin) | Dogweed & Deathcap (cây nguy hiểm) | The Magic Neep | Brood & Peck | Tomes & Scrolls | Spintwitches Sporting Needs | Haunted Hogsmeade Shop (Fastidio) | Ceridwen's Cauldrons | Dominic Maestro's Music | Flutes & Lutes | Fickle Fabrics | Madam Snelling's | McHavelock's | Brews & Stews | Confiserie d'André | Rosa Lee Teabag | Steepley & Sons | Hogsmeade Graveyard | WWN HQ."

british_villages_and_estates:
  godrics_hollow: # West Country — làng hỗn hợp cổ đặt theo Godric Gryffindor
    residents:  "Ignotus Peverell, nhà Potter, Bowman Wright (Snitch Vàng), Bathilda Bagshot, nhà Dumbledore."
    sites:      "Tàn tích nhà Potter (vô hình trước Muggle, biển gỗ chằng chữ ký) | Đài tưởng niệm nhà Potter (Muggle thấy đài liệt sĩ) | Nghĩa trang Nhà thờ St. Jerome (mộ Ignotus khắc dấu Bảo bối; mộ James-Lily; mộ Kendra-Ariana; [T3:Q8] trận đấu cuối chống Delphini đêm 31/10/1981!) | Nhà Bathilda Bagshot (Nagini ẩn trong xác bà phục kích Noel 1997)."
  ottery_st_catchpole: # Devon, Tây Nam Anh — làng hỗn hợp
    The_Burrow: "Hang Sóc (Weasley): nhiều tầng nghiêng ngả giữ bằng phép, 4 ống khói, vườn Gnome, ma xó gác mái, Đồng hồ gia đình 9 kim (Home/School/Work/Lost/Hospital/Prison/Mortal Peril); Trụ sở Hội Phượng hoàng #2 (1996-97)."
    Lovegood:   "Nhà hình trụ đen như quân Xe trên đồi; bảng 'The Quibbler / Keep Off the Dirigible Plums'; gốc Snargaluff & cây mận Dirigible; phòng Luna vẽ mặt bạn bè nối chữ 'friends' vàng; sừng Erumpent nổ tan nóc 12/1997."
    Neighbors:  "Gia đình Diggory (Amos & Cedric), gia đình Fawcett, Đồi Stoatshead (Khóa Cảng Cúp Thế giới 1994)."
  malfoy_manor: # Wiltshire — Thái ấp quý tộc Norman cổ
    details:    "Cổng sắt hóa khói đi xuyên, hàng rào thủy tùng, đàn CÔNG BẠCH TẠNG ngoài bãi cỏ; Phòng khách đèn chùm pha lê (Dobby thả rơi 03/1998); Hầm ngục giam Luna/Ollivander/Griphook/Dean/Harry/Ron; kho giấu đồ Hắc ám DƯỚI SÀN phòng khách. [T3:Q8] Nơi Delphini sinh bí mật (~03/1998) & Draco giấu True Time-Turner. (Chú ý lịch DH: hơi lệch giữa mật khẩu Potterwatch tháng 3 vs kỳ Phục sinh 12/04/1998)."
  shell_cottage: "Ngoại ô Tinworth (Cornwall, ven Đại Tây Dương) · Nhà tranh lợp vỏ sò của Bill & Fleur · Fidelius (Bill tự giữ bí mật!) · Mộ gia tinh Dobby ('Here lies Dobby, a free elf') · Nơi lên kế hoạch đột nhập Gringotts (03-04/1998)."
  other_sites:  "Budleigh Babberton (ngôi nhà Muggle Slughorn mượn hè 1996) | St. Oswald's Home for Old Witches and Wizards [T3:Q8] (Viện dưỡng lão nơi Amos Diggory ở 2020 & Delphini đóng giả cháu gái) | Mould-on-the-Wold (quê cũ nhà Dumbledore) | Upper Flagley | Chudley | Somerset (Khu bảo tồn Snidget Modesty Rabnott) | Devon (nhà ẩn dật của vợ chồng Flamel 665t)."
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 02_zones/z05_ministry_stmungo_prisons.md ==================== -->
---
shard_id: "z05_ministry_stmungo_prisons"
scope: "ON_DEMAND"
era_lock: "1707-2021+ (Sở Bí Mật từ trước 1572 · Azkaban từ TK 15)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Bộ Pháp thuật", "Ministry of Magic", "Atrium", "Sở Bí Mật", "Department of Mysteries", "Wizengamot", "St Mungo", "Purge & Dowse", "Dai Llewellyn", "Janus Thickey", "Azkaban", "Ekrizdis", "Nurmengard", "Erkstag", "/map", "/dev"]
timeline_locks:
  - "1400s: Ekrizdis xây pháo đài Azkaban trên đảo Biển Bắc (lộ diện sau khi chết)"
  - "1572/1672: Sở Bí Mật đã hoạt động trước cả khi lập Bộ Pháp thuật Anh"
  - "1707: Lập Bộ Pháp thuật Anh (Ulick Gamp) | 1718: Damocles Rowle biến Azkaban thành nhà ngục chính thức"
  - "1899: Tai nạn Eloise Mintumble -> đóng băng thí nghiệm du hành thời gian"
  - "1996-06-20: Trận chiến Sở Bí Mật -> toàn bộ Bộ Xoay Thời Gian dự trữ bị đập vỡ"
  - "1997-08-01 -> 1998-05-02: Voldemort kiểm soát ngầm (Pius Thicknesse, tượng 'Magic is Might', Ủy ban Đăng ký Gốc Muggle)"
  - "1998-05+: Bộ trưởng Kingsley Shacklebolt rút sạch Giám ngục khỏi Azkaban, thay bằng Thần Sáng luân phiên"
  - "2020 [T3:Q8]: Hermione Granger làm Bộ trưởng (Thư viện Vũ khí hóa bảo vệ Prototype Time-Turner); Harry Potter làm Trưởng DMLE"
cross_refs: ["04_factions/fac_ministry_justice_trace.md", "08_culture_econ/cul_econ_careers_maladies.md", "03_systems/sys_time_travel_dual_rules.md"]
---

# BỘ PHÁP THUẬT ANH (10 TẦNG + SỞ BÍ MẬT), BỆNH VIỆN THÁNH MUNGO (6 TẦNG) & HỆ THỐNG NHÀ NGỤC THẾ GIỚI

## I. BỘ PHÁP THUẬT ANH (`BRITISH MINISTRY OF MAGIC` — TRUNG TÂM LONDON, NGẦM DƯỚI LÒNG ĐẤT)

### 1. Kiến Trúc Cổng Vào, Giao Thông Nội Bộ & Sắc Thái Thời Đại
* **Lối vào Khách (`Visitor's Entrance`):** Bốt điện thoại công cộng màu đỏ hỏng trên con phố vắng ở trung tâm London. Nhấc ống nghe bấm **`62442`** (*"MAGIC"*) → giọng nữ lạnh đón tiếp, khai tên và mục đích thăm → nhận huy hiệu bạc kẹp áo → cả bốt điện thoại chìm thẳng xuống sàn lòng đất tới **Tầng 8 (Atrium)**.
* **Lối vào Nhân viên:** Mạng lưới lò sưởi **Mạng Floo** ở Tầng 8, Độn thổ vào điểm chỉ định, hoặc **Mạng lưới Bồn cầu Công cộng (*Toilet Network*)** trong thời kỳ kiểm soát chặt 1997–1998 *(đứng thẳng vào bồn cầu, nhét thẻ xu vàng rồi tự xả nước cuốn trôi xuống sảnh Bộ mà vẫn khô ráo!)*.
* **Liên lạc Nội bộ:** Trước đây dùng chuột đưa thư (*Memorandum Rodentium*); về sau thay bằng **Bản ghi nhớ Liên bộ (*Interdepartmental Memos*)** — tờ giấy màu tím nhạt tự gấp thành máy bay giấy bay vút qua thang máy sắt rèn (thang máy giật mạnh, chạy ngang lẫn dọc, lưới sắt kêu loảng xoảng).
* **Khuyết tật Hiến pháp:** Hợp nhất Lập pháp – Hành pháp – Tư pháp (0 tam quyền phân lập); bầu cử Bộ trưởng không cố định nhiệm kỳ (dài nhất: **Faris Spavin** `1865–1903` [38 năm]; ngắn nhất: **Basil Flack** `1752` [2 tháng]).

### 2. Sơ Đồ Chi Tiết 10 Tầng Ngầm

| Tầng | Tên Sở / Cơ Quan | Phòng Ban, Nhân Sự Chủ Chốt & Đặc Thù Thực Địa |
| :---: | :--- | :--- |
| **Tầng 1** | **Văn phòng Bộ trưởng & Nhân viên Hỗ trợ** | • Phòng Bộ trưởng (*Fudge → Scrimgeour → Thicknesse → Shacklebolt → Hermione Granger [2020]*), Thứ trưởng Cao cấp (*Dolores Umbridge*), Trợ lý Sơ cấp (*Percy Weasley* sau 1995).<br>• **1997–1998:** Lập **Ủy ban Đăng ký Phù thủy Gốc Muggle** (*Muggle-Born Registration Commission* do Umbridge cầm đầu).<br>• **2020 `[T3:Q8]`:** Kệ sách văn phòng Bộ trưởng Hermione cài bùa **Thư viện Vũ khí hóa (*Weaponised Library*)** giấu *Prototype Time-Turner*. |
| **Tầng 2** | **Sở Thi hành Luật Pháp thuật (`DMLE`)** | • Sở lớn & quyền lực nhất (do **Ulick Gamp** đặt nền móng; Trưởng sở: *Amelia Bones → Pius Thicknesse → Yaxley → Harry Potter [2019+]*).<br>• **Trụ sở Thần Sáng (*Auror Office*):** Chương trình lập thời *Eldritch Diggory* (1733–1747); các buồng gỗ ngăn thấp (*cubicles*) dán ảnh truy nã (*Rufus Scrimgeour → Gawain Robards → Harry Potter*).<br>• **Văn phòng Dùng sai Pháp thuật:** *Mafalda Hopkirk* gửi thư cảnh cáo dựa trên mạng lưới **Bùa Dấu Vết (`The Trace`)** theo Đạo luật 1875 *(cũng từng là nơi vị hôn phu có "trái tim lông xù" mê nựng Móng-đỏ của cô Honoria Dumbledore làm việc)*.<br>• **Văn phòng Dùng sai Chế tác Muggle:** Căn phòng nhỏ không cửa sổ chật ních tủ hồ sơ của **Arthur Weasley** và ông già **Perkins** *(xử lý ấm trà phun nước sôi cắn mũi, bồn cầu phun trào, xe bay)*; về sau Arthur được thăng lên đứng đầu **Văn phòng Phát hiện & Tịch thu Bùa Phòng vệ Giả** (1996).<br>• **Dịch vụ Hành chính Wizengamot.** |
| **Tầng 3** | **Sở Tai nạn & Thảm họa Pháp thuật** | • **Đội Đảo ngược Pháp thuật Ngẫu nhiên** *(đến Số 4 Privet Drive chích xì hơi cô Marge năm 1993)*.<br>• **Trụ sở Chuyên viên Xóa Ký ức (`Obliviator Headquarters`)** *(từ người tiên phong Mnemone Radford 1562–1649; nhân sự 1994: **Arnold Peasegood**)*.<br>• **Ủy ban Ngụy tạo Lý do Hợp lý cho Muggle** (*Muggle-Worthy Excuse Committee* — dựng chuyện bão/nổ gas che tai nạn phép thuật). |
| **Tầng 4** | **Sở Kiểm soát & Điều hòa Sinh vật Pháp thuật** | • Chia 3 phân bộ từ cải cách **1811** của **Grogan Stump**: **Pháp nhân (`Being`) · Thú vật (`Beast`) · Linh hồn (`Spirit`)**.<br>• Gồm: **Văn phòng Liên lạc Yêu tinh** (*Cuthbert Mockridge*), **Văn phòng Liên lạc Nhân mã**, **Sổ đăng ký & Đội săn bắt Người sói**, **Đội đặc nhiệm Ma xó** (*Ghoul Task Force*), **Đội xử lý Nấm nhầy Bundimun**, và **Ủy ban Bài trừ Sinh vật Nguy hiểm** (*Walden Macnair* — đao phủ vụ Buckbeak 1994). |
| **Tầng 5** | **Sở Hợp tác Pháp thuật Quốc tế** | • **Barty Crouch Sr.** đứng đầu (1994), **Percy Weasley** soạn báo cáo chuẩn hóa độ dày đáy vạc chống rò rỉ; **Bertha Jorkins** từng công tác trước khi chuyển ban.<br>• Gồm: **Cơ quan Tiêu chuẩn Thương mại Pháp thuật Quốc tế**, **Văn phòng Luật Pháp thuật Quốc tế**, **Đoàn Đại diện Anh tại ICW**. |
| **Tầng 6** | **Sở Giao thông Pháp thuật** | • **Cơ quan Mạng Floo** *(quản lý đấu nối lò sưởi)* · **Cục Quản lý Chổi bay** · **Văn phòng Khóa Cảng (*Portkey Office*)** · **Trung tâm Khảo thí Độn thổ** *(cử giảng viên Wilkie Twycross tới Hogwarts)*. |
| **Tầng 7** | **Sở Trò chơi & Thể thao Pháp thuật** | • Thành lập năm **1750**, hoàn thiện thời *Grogan Stump* (1811–1819); năm 1994 do cựu Tấn thủ **Ludo Bagman** đứng đầu.<br>• Gồm: **Trụ sở Giải Liên đoàn Quidditch Anh–Ireland** (13 đội từ 1674), **Câu lạc bộ Bắn bi *Gobstones* chính thức**, và **Văn phòng Bằng sáng chế Ngớ ngẩn (*Ludicrous Patents Office*)**. |
| **Tầng 8** | **Đại sảnh `Atrium`** | • Sàn gỗ đánh bóng tối màu, trần xanh khổng tước khảm phù hiệu vàng chuyển động, dãy lò sưởi dát vàng hai bên.<br>• **Đài phun nước trung tâm:** *1991–1996:* **`Đài Phun nước Huynh đệ Pháp thuật`** (tượng vàng phù thủy nam, phù thủy nữ, Nhân mã, Yêu tinh & Gia tinh — bị đập vỡ trong trận Dumbledore vs Voldemort 20/6/1996) · *1997–1998:* thay bằng tượng đá đen **`Phép thuật là Quyền năng` (*Magic is Might*)** khắc phù thủy ngồi trên ngai kết từ hàng trăm xác người Muggle bị đè bẹp.<br>• **Chốt An ninh (`Security Desk`):** Gã bảo vệ **Eric Munch** dùng que đồng cân kiểm tra và đăng ký đũa phép khách vào cửa. |
| **Tầng 9** | **Sở Bí Mật (`Department of Mysteries`)** | • Tồn tại từ trước khi lập Bộ (nghiên cứu di truyền năm 1572 & 1672). Hành lang lát gạch đen trơn láng, không cửa sổ, cửa đen trơn mở vào **Phòng Tròn Xoay (*Circular Room*)** gồm **12 cánh cửa đen giống hệt nhau** tự xoay tít vài giây sau khi đóng để đánh lạc hướng kẻ xâm nhập (đánh dấu bằng lửa `Flagrate`!). **Xem đào sâu 6 buồng ngay bên dưới.** |
| **Tầng 10** | **Phòng Xử Án `Wizengamot`** | • Thang máy **KHÔNG xuống tới Tầng 10** — phải đi bộ xuống cầu thang đá lạnh từ Tầng 9 qua hành lang đuốc thắp tường đá thô như hầm ngục.<br>• **Phòng Xử án Số 10 (`Courtroom Ten`):** Ghế đá dốc đứng xung quanh cho ~50 thẩm phán áo chùng mận chín thêu chữ **`W`** bạc; giữa sàn đặt **chiếc ghế bành có dây xích sắt tự động trói chặt bị cáo** *(không có luật sư bào chữa, không tòa phúc thẩm; từng xử vụ Harry 12/8/1995, phiên xử Tử thần Thực tử 1981, và hàng loạt án oan Sirius/Hagrid/Morfin/Hokey/Podmore)*. |

### 3. Đào Sâu Kịch Trần 6 Buồng Của Sở Bí Mật (`Tầng 9` — Chuyên Viên *Bất Khả Ngôn / Unspeakables*)
```yaml
department_of_mysteries_6_chambers:
  staff_known: "Saul Croaker (chuyên gia Thời gian), Broderick Bode (bị Imperius ép chạm quả cầu tiên tri 1995 -> bị sát hại tại St. Mungo 01/1996), Augustus Rookwood (nội gián Tử thần Thực tử), Eloise Mintumble (mất 1899), Levina Monkstanley (phát minh Lumos 1772)."
  1_Brain_Room: # Phòng Tư Tưởng
    layout:   "Căn phòng dài hẹp chữ nhật, chính giữa đặt bể thủy tinh khổng lồ chứa dung dịch xanh lục sâu thẳm."
    hazard:   "Những bộ não trắng ngọc trai bơi lơ lửng; khi bị triệu gọi (Accio!) chúng phóng ra hàng loạt xúc tu ý nghĩ siết chặt nạn nhân gây thương tích tinh thần và vết sẹo sâu đau buốt cực kỳ khó xóa (Ron Weasley 20/06/1996)."
  2_Death_Chamber: # Phòng Cái Chết
    layout:   "Đấu trường hình bậc thang đá dốc xuống hố trũng hình chữ nhật; giữa bục đá dựng một KHUNG VÒM ĐÁ CỔ SỨT MẺ treo tấm MÀN ĐEN (The Veil) mỏng tang luôn phất phơ dù phòng hoàn toàn kín gió."
    mystery:  "Người từng trải mất mát hoặc nhạy cảm nghe tiếng thì thầm yếu ớt vọng từ sau bức màn; bước hoặc ngã xuyên qua tấm màn = chết ngay lập tức, thân xác biến mất vĩnh viễn không quay lại (Sirius Black 20/06/1996)."
  3_Time_Room: # Phòng Thời Gian
    layout:   "Ánh sáng pha lê nhảy múa, kín đồng hồ đủ kích cỡ tích tắc; đặt 1 chiếc CHUÔNG PHA LÊ KHỔNG LỒ chứa dòng ánh sáng xoáy đảo ngược vòng đời liên tục (trứng -> chim ruồi -> trứng), cùng tủ kính chứa toàn bộ Bộ Xoay Thời Gian (Time-Turners)."
    events:   "1899: Thảm kịch Eloise Mintumble kẹt 5 ngày ở năm 1402 -> lão hóa 5 thế kỷ tử vong, 25 hậu duệ biến mất. | 20/06/1996: Tủ bị đập vỡ hủy sạch kho Time-Turner; đầu 1 tên Tử thần Thực tử kẹt vào chuông pha lê biến thành đầu trẻ sơ sinh kêu khóc."
  4_Space_Chamber: # Phòng Không Gian / Hành Tinh
    layout:   "Căn phòng tối đen không trọng lực, hàng loạt mô hình hành tinh Hệ Mặt Trời trôi lơ lửng tự do giữa không trung (một Tử thần Thực tử từng bị Luna đập vỡ mô hình Sao Diêm Vương vào mặt!)."
  5_Love_Chamber: # Phòng Tình Yêu (KHÓA VĨNH VIỄN!)
    layout:   "Cánh cửa DUY NHẤT không thể mở bằng Alohomora hay con dao đa năng của Sirius (dao bị tan chảy ngay khi chọc vào khe khóa!)."
    essence:  "Cụ Dumbledore xác nhận bên trong lưu giữ thứ sức mạnh cổ xưa kỳ diệu và kinh khủng hơn cái chết, trí tuệ hay tự nhiên — Tình yêu đích thực (thứ không Tình dược nào sao chép được)."
  6_Hall_of_Prophecy: # Sảnh Tiên Tri (nối qua Phòng Thời Gian)
    layout:   "Nhà thờ trần cao vút đen kịt hàng trăm dãy kệ cao chót vót (như Dãy 97) chứa hàng vạn quả cầu thủy tinh phủ bụi có nhãn ngày tháng & tên viết tắt."
    hard_law: "CHỈ người được trực tiếp nhắc tới trong lời tiên tri mới nhấc quả cầu xuống an toàn! Kẻ khác chạm vào lập tức phát điên (như Broderick Bode bị Imperius 1995). Nếu quả cầu rơi vỡ, bóng ma Người Tiên tri vang lời rồi tan biến vĩnh viễn."
```

---

## II. BỆNH VIỆN THÁNH MUNGO (`ST MUNGO'S HOSPITAL FOR MAGICAL MALADIES AND INJURIES` — LONDON)

* **Nguồn gốc & Đồng phục:** Sáng lập bởi Lương y **Mungo Bonham** (TK 16–17). Cựu Hiệu trưởng Hogwarts **Dilys Derwent** (1741–1768) từng là Lương y ở đây (1722–1741) và có chân dung đi lại trực tiếp giữa Văn phòng Hiệu trưởng ↔ Sảnh St. Mungo. Lương y mặc **áo chùng xanh lá chanh (*lime-green robes*)** thêu huy hiệu **cây đũa phép bắt chéo khúc xương**.
* **Cổng vào & Sảnh Chờ:** Ngụy trang dưới vỏ cửa hàng bách hóa gạch đỏ cũ kỹ bỏ hoang **`Purge & Dowse Ltd.`** treo biển *"Đóng cửa sửa chữa"*. Đứng trước tủ kính nói rõ lý do tới khám với **con ma-nơ-canh mặc đồ lỗi mốt** → nó gật đầu vẫy ngón tay có khớp → bước thẳng xuyên mặt kính vào sảnh chờ chật ghế gỗ ọp ẹp, chất đầy tạp chí *Witch Weekly* cũ, do **Phù thủy Tiếp đón (*Welcome Witch*)** cáu kỉnh điều phối (xung quanh đầy bệnh nhân khói phụt khỏi miệng, bàn tay mọc từ ngực!).
* **Phân bổ Đủ `6` Tầng (Tầng Trệt → Tầng 5) & Các Phòng Chức Năng Phụ:**

| Tầng | Tên Khoa Chuyên Môn | Khoa Phụ, Nhân Sự & Hồ Sơ Bệnh Nhân Điển Hình |
| :---: | :--- | :--- |
| **Tầng Trệt** | **Tai nạn Chế tác** (*Artefact Accidents*) | Nổ vạc, đũa phản phệ, đâm chổi bay, đồ Muggle yểm bùa cắn người. *(Liên hệ: cái chết vì thí nghiệm bùa của bà Pandora Lovegood).* |
| **Tầng 1** | **Thương tích do Sinh vật** (*Creature-Induced Injuries*) | • **Khoa `'Dangerous' Dai Llewellyn Ward: Serious Bites`** (đặt theo tên cầu thủ Quidditch bị Quái thú Chimaera ăn thịt): phòng nhỏ, hơi tối, 1 cửa sổ đối diện cửa ra vào, thắp sáng bằng **cụm bóng pha lê treo trần**.<br>• *Nhân sự:* Lương y trưởng **Hippocrates Smethwyck** & Thực tập sinh **Augustus Pye** (mê y học bổ sung Muggle, từng thử **khâu chỉ** lên vết rắn Nagini cắn của **Arthur Weasley** tháng 12/1995 nhưng nọc độc làm bung chỉ!).<br>• *Bệnh nhân khác:* Người đàn ông bị người sói cắn, phụ nữ mất mảng thịt lớn ở chân; ca vết cào *Fenrir Greyback* (Bill Weasley), vết cắn *Venomous Tentacula* tử vong (Elphinstone Urquart). *(Có thêm **`Werewolf Wing`**).* |
| **Tầng 2** | **Bọ độc & Dịch bệnh Phép thuật** (*Magical Bugs and Diseases*) | Bệnh truyền nhiễm riêng của phù thủy: **Đậu rồng (*Dragon Pox*)** (thuốc giải của *Gunhilda of Gorsemoor*), **Nấm mủ *Spattergroit***, **Bệnh Tan biến (*Vanishing Sickness*)**, **Scrofungulus**. *(Bức chân dung Lương y Trung cổ hay đoán mò bậy Ron bị Spattergroit!)*. |
| **Tầng 3** | **Ngộ độc Độc dược & Thực vật** (*Potions and Plant Poisoning*) | Ngộ độc *Venomous Tentacula, Aconite, Belladonna, Cowbane*, phồng rộp mủ *Bubotuber*, dị ứng, nôn mửa, cười cuồng loạn (*Alihotsy*). *(Cũng có **`Alchemy Room`** lưu kho).* |
| **Tầng 4** | **Tổn thương do Bùa chú** (*Spell Damage*) | • Chữa các lời nguyền không tự gỡ, bùa sai, di chứng tâm thần.<br>• **Khoa Nội trú Dài hạn `Janus Thickey Ward` (Phòng 49):** Cửa **luôn khóa kín**, phải niệm **`Alohomora`** mới mở để bệnh nhân mất trí không đũa khỏi đi lang thang. Lương y phụ trách: **Miriam Strout**.<br>• *Bệnh nhân nội trú dài hạn:* **Frank & Alice Longbottom** (mất trí vĩnh viễn do *Cruciatus* — Alice vẫn đưa vỏ kẹo *Drooble* cho Neville!), **Gilderoy Lockhart** (mất sạch trí nhớ do *Obliviate* phản phệ 1993), **Agnes** (lông mọc kín mặt, sủa gâu gâu), **Broderick Bode** (bị ám sát tháng 1/1996 bằng nhánh *Devil's Snare* ngụy trang làm chậu *Flitterbloom* mà Miriam Strout tưởng quà!).<br>• *Bệnh nhân điều trị ngắn hạn:* **Minerva McGonagall** (4 tia *Stupefy* vào ngực 19/6/1996), **Nymphadora Tonks** (thương tích Sở Bí Mật), **Herbert Chorley** (Thứ trưởng Muggle trúng *Imperius* lỗi tưởng mình là con vịt, từng lao vào bóp cổ Lương y!). |
| **Tầng 5** | **Phòng Trà Khách Thăm & Cửa Hàng Bệnh Viện** | Nơi thân nhân nghỉ chân, uống trà và mua quà thăm bệnh. *(Ngoài ra cộng đồng còn gây quỹ từ thiện cho bệnh viện, như bản thu bài ca Puddlemere United của Celestina Warbeck).* |

---

## III. HỆ THỐNG NHÀ NGỤC & NƠI GIAM GIỮ PHÁP THUẬT TOÀN CẦU

```yaml
global_wizarding_prisons:
  azkaban_north_sea: # Nhà ngục Trung ương Anh Quốc (Đảo biệt lập ngoài Biển Bắc — Unplottable)
    origin_15th_century: "Vốn là pháo đài hắc ám của phù thủy điên loạn khét tiếng không rõ quốc tịch tên EKRIZDIS — kẻ chuyên dụ, tra tấn và giết thủy thủ Muggle để tiêu khiển. Khi Ekrizdis chết, các bùa che giấu tan biến để lộ hòn đảo trước Bộ Pháp thuật Anh: đoàn điều tra vào bên trong từ chối kể lại bất kỳ chi tiết nào, chỉ tiết lộ rằng bầy Giám ngục (Dementors) lúc nhúc trên đảo mới là thứ ÍT ĐÁNG SỢ NHẤT ở đó."
    establishment_1718: "Bộ từng lên kế hoạch xây nhà tù chuẩn trên đảo xa vùng Hebrides, nhưng Bộ trưởng thứ 2 DAMOCLES ROWLE (1718–1726, tàn nhẫn chống Muggle) hủy kế hoạch năm 1718 và trưng dụng luôn Azkaban, ký thỏa thuận dùng Giám ngục canh tù để tiết kiệm chi phí (Perseus Parkinson tiếp tục ủng hộ). Bộ trưởng Eldritch Diggory (1733–1747) kinh hoàng sau khi thị sát thực địa và lập ủy ban đòi bỏ Giám ngục nhưng qua đời vì Đậu rồng trước khi hoàn tất."
    mechanics_and_escapes:
      - "Không cần tường quá kín vì tù nhân bị Giám ngục hút sạch mọi ký ức hạnh phúc, phát điên hoặc bỏ ăn chết chỉ sau vài tuần. Án tối cao: Nụ hôn của Giám ngục hút sạch linh hồn để lại vỏ xác rỗng."
      - "Các vụ vượt ngục chính sử: ~1982 (Barty Crouch Jr. tráo xác mẹ bằng Đa Quả Dịch) | 1993 (Sirius Black giữ tỉnh táo nhờ nỗi ám ảnh vô tội không phải ký ức vui, hóa chó gầy trơ xương lách qua song sắt bơi vào bờ!) | 01/1996 (10 Tử thần Thực tử cốt cán đào tẩu hàng loạt khi Giám ngục bắt đầu ngả theo Voldemort) | 1997–1998 (Tù nhân gốc Muggle & đối lập bị giam tràn lan)."
    postwar_reform_1998: "Bộ trưởng Kingsley Shacklebolt chấm dứt vĩnh viễn việc dùng Giám ngục, thay bằng đội Thần Sáng luân phiên canh gác định kỳ."

  nurmengard_castle: # Pháo đài Giam Cầm tại Châu Âu Lục Địa (dãy Alps / Áo)
    history: "Do chính Gellert Grindelwald xây dựng để nhốt đối thủ, trên cổng khắc khẩu hiệu 'FOR THE GREATER GOOD' ('Vì lợi ích tối thượng'). Sau thất bại năm 1945 trước Albus Dumbledore, chính Grindelwald bị giam giữ ở buồng cao nhất tại đây suốt 53 năm cho đến khi Voldemort đột nhập tra hỏi Đũa Cơm nguội và giết ông mùa xuân 1998."

  erkstag_germany: # Ngục Ngầm Nước Đức [T3:FB3]
    history: "Nhà ngục ngầm sâu ẩm ướt dưới quyền Bộ Pháp thuật Đức tại Berlin (1932, thời Bộ trưởng Anton Vogel); có bầy sinh vật rết bò cạp khổng lồ Manticore con & Manticore mẹ gác hầm giam (Theseus Scamander bị giam & Newt giải cứu bằng điệu nhảy bắt chước nhịp đi của chúng!)."

  macusa_death_cell_ny: # Buồng Tử Hình Dưới Tòa Nhà Woolworth (New York, 1926) [T3:FB1]
    mechanics: "Phòng thi hành án tử bằng Dược dịch Tử thần (Death Potion) đen đặc xoáy trong hố sâu — rút ký ức đẹp nhất của tử tù lơ lửng trên mặt nước để dụ họ tự nguyện thả mình xuống rồi bị hòa tan tức thì (Tina Goldstein suýt bị hành hình năm 1926 trước khi Newt & Swooping Evil cứu thoát)."

---

<a id="s07"></a>
<!-- ==================== [07] SOURCE: 02_zones/z06_international_highlands.md ==================== -->
---
shard_id: "z06_international_highlands"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (1890s Highlands | 1926 NY | 1927 Paris | 1932 Berlin/Bhutan | 1990s+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["quốc tế", "MACUSA", "New York", "Paris", "Place Cachée", "Berlin", "Bhutan", "Quế Lâm", "Ai Cập", "Romania", "Albania", "Highlands", "Feldcroft", "Cragcroft", "Hogsfield", "Irondale", "Marunweem", "/map"]
timeline_locks:
  - "1693: Thành lập MACUSA (Bắc Mỹ) | 1790: Lập Bộ Pháp thuật Pháp & ban hành Luật Rappaport (bãi bỏ 1965)"
  - "1890-1891 [T6:HL]: 11 Làng Cao nguyên Scotland (14 vùng Highlands) giữa cuộc nổi dậy yêu tinh Ranrok"
  - "1926-12 [T3:FB1]: Biến cố Obscurus tại New York | 1927 [T3:FB2]: Paris & Place Cachée | 1932 [T3:FB3]: Berlin, Quế Lâm & Bhutan"
  - "1993-1998: Nhà Weasley đi Ai Cập (hè 1993), Charlie ở khu bảo tồn Rồng Romania, Voldemort ẩn náu rừng Albania (1981-1994)"
cross_refs: ["02_zones/z00_route_net_matrix.md", "02_zones/z08_global_school_campuses.md", "04_factions/fac_ministry_justice_trace.md"]
---

# ĐỊA CHÍNH TRỊ PHÁP THUẬT TOÀN CẦU (6 CHÂU LỤC) & 11 LÀNG CAO NGUYÊN SCOTLAND (`1890s`)

## I. ĐỊA CHÍNH TRỊ PHÙ THỦY KHÁC BẢN ĐỒ MUGGLE
* **Vương quốc Pháp thuật Anh (`Wizarding Great Britain`):** Bộ Pháp thuật London và trường Hogwarts quản lý chung cả **Anh, Scotland, Wales lẫn toàn bộ đảo Ireland**; riêng môn Quidditch vẫn tách 4 hiệp hội & đội tuyển riêng.
* **Quốc gia Pháp thuật Độc lập Không Còn Trên Bản đồ Muggle:** **`Flanders`** và **`Transylvania`** tồn tại như các quốc gia độc lập có đại diện riêng *(từng đá trận Chung kết Cúp Thế giới đầu tiên năm 1473)*.
* **Tiểu quốc Siêu cường Pháp thuật:** **`Luxembourg`** (*Bigonville Bombers*) và **`Liechtenstein`** sở hữu ảnh hưởng chính trị – thể thao vượt xa diện tích Muggle, chứng tỏ mật độ dân số hoặc biên giới phép thuật rộng hơn bản đồ thường.

## II. HỒ SƠ ĐỊA LÝ 6 CHÂU LỤC (TỪ CẬN ĐẠI ĐẾN HIỆN ĐẠI)

### 1. Bắc Mỹ (Hoa Kỳ & Canada) — `MACUSA` & New York `1926`
```yaml
north_america_and_ny_1926:
  governance_and_currency: "MACUSA (thành lập 1693 sau vụ xử phù thủy Salem — sớm hơn Quốc hội No-Maj gần 1 thế kỷ; thể chế đơn viện, trụ sở tại Tòa nhà Woolworth Building, New York). Tiền tệ: Dragot (xu bát giác & tròn mệnh giá 1, 1/2, 1/4) và Sprink. Trường: Ilvermorny (Mount Greylock, Massachusetts)."
  legal_and_social_climate: "Gọi người phi phép thuật là No-Maj; chịu Luật Rappaport khắc nghiệt (1790–1965) cấm giao du/kết hôn với No-Maj (sau vụ lộ bí mật của Dorcus Twelvetrees) & cấm trẻ dưới 11t sở hữu đũa; xảy ra Đại nổi loạn Sasquatch năm 1892. Tổ tiên nhà Potter ở Mỹ là Abraham Potter nằm trong 12 Thần Sáng đầu tiên."
  ny_1926_key_sites:
    - "Woolworth Building (MACUSA): Đại sảnh khổng lồ giấu giữa tòa cao ốc Muggle, có buồng tử hình Death Potion dưới hầm và Nhà trẻ Phù thủy (Young Wizards Daycare Center) tận tầng 200."
    - "The Blind Pig: Quán rượu lậu ngầm dưới lòng đất New York do trùm chợ đen yêu tinh Gnarlak điều hành (trong kịch bản gốc JKR, Gnarlak sở hữu lậu 1 cây đũa phép; bản chiếu rạp cắt chi tiết này)."
    - "Tòa soạn nhà Henry Shaw (No-Maj), Nhà thờ Hội Salem Đệ Nhị (Mary Lou, Credence, Chastity, Modesty Barebone), Ngân hàng Steen National Bank, Vườn thú Trung tâm (Central Park Zoo), Căn hộ chị em Tina & Queenie Goldstein (bà chủ nhà Mrs. Esposito cấm đàn ông lên lầu!), Tiệm bánh ngọt của Jacob Kowalski (Lower East Side — bánh tạo hình Niffler, Occamy, Erumpent!)."
  sports_and_makers: "Mỹ chuộng bóng nổ Quodpot (Abraham Peasegood, TK 18) hơn Quidditch (Sweetwater All-Stars, Fitchburg Finches); Canada có Moose Jaw Meteorites, Haileybury Hammers, Stonewall Stormers. 4 Đại nghệ nhân Bắc Mỹ: Shikoba Wolfe, Johannes Jonker, Thiago Quintana, Violetta Beauvais."
```

### 2. Pháp & Tây Âu — `Place Cachée` & Bộ Pháp Thuật Pháp (`Paris 1927`)
```yaml
france_paris_1927:
  ministry_of_magic_france: "Ministère des Affaires Magiques de la France (lập năm 1790). Cổng khách nằm ở đài phun nước Wallace tại Quảng trường Place de Furstemberg (Quận 6, Paris — có bùa khóa chống Độn thổ thoát ra ngoài). Các cục chính: Bureau de la Justice Magique, Bureau des Magicommunications, Bureau des Aurors; Kho lưu trữ gia phả dưới hầm do bầy mèo đen MATAGOT canh giữ (hiền khi không bị tấn công, nhưng bị bắn phép lập tức hóa khổng lồ và nhân bản hàng loạt!)."
  currency_and_school: "Tiền tệ: Bezant. Trường: Beauxbatons Academy of Magic (dãy Pyrenees; tuyển học sinh Pháp, Bỉ, Hà Lan, Luxembourg, Tây Ban Nha, Bồ Đào Nha; thi O.W.L. Năm 6)."
  place_cachee_paris_shops: # Phố thương mại bí mật kiểu Belle Époque (giao lộ Rue Richer & Boulevard Voltaire)
    entrance: "Cổng nằm ngay trên phố Paris thật (không tách thành hẻm riêng như Hẻm Xéo) — đi qua bệ đá cao gắn TƯỢNG ĐỒNG NGƯỜI PHỤ NỮ MẶC ÁO CHOÀNG tự sống dậy vén vạt áo mở lối vào cho phù thủy."
    historic_shops_catalog:
      - "#38 Gaston McAaron (từ 1392 — dụng cụ Quidditch)"
      - "#39 Monsieur Sanfin Chaudrons (từ 1485 — tiệm vạc)"
      - "Tiệm Đồng phục Học viện Beauxbatons (từ 1586)"
      - "#36 Cosme Acajor Baguettes Magiques (từ 1614 — tiệm đũa phép nghệ nhân Cosme Acajor)"
      - "#44 Magillard Plumes & Tomes (từ 1614 — hiệu sách & bút lông)"
      - "Le Griffon Buveur / The Drinking Griffon (từ 1634 — quán rượu)"
      - "Odette Favre's Maison Fondée (từ 1861 — tiệm bánh kẹo ngọt)"
      - "#35 Dr. Aziz Branchiflore (tiệm độc dược, côn trùng & cao dưỡng bò sát)"
      - "Rammelle's Enchantée (tiệm kẹo) | Le Corbeau Mystique Animalerie (thú cưng/cú) | Bonnet Volant (nón phù thủy) | Oculus Regulus Opticiens (bán Spray Céleste pour les Yeux) | [WWoHP]: Le Café L'Air de la Sirène & Le Gobelet Noir."
    landmarks_1927: "Rạp xiếc Circus Arcanus (giam giữ Zouwu, Kappa, Oni, Firedrake & Nagini), Nghĩa trang Père-Lachaise & Hầm mộ gia tộc Lestrange (nơi Grindelwald niệm Protego Diabolica 1927), Nhà an toàn của Nicolas Flamel (665 tuổi năm 1991, sau ẩn dật tại Devon nước Anh cùng vợ Perenelle 658 tuổi)."
  western_europe_notes: "Đội Quidditch áo hồng Quiberon Quafflepunchers (Pháp), Braga Broomfleet (Bồ Đào Nha); kịch gia TK 15 Malecrit; triết gia Bertrand de Pensées-Profondes."
```

### 3. Đức, Bắc Âu, Đông Âu, Châu Á, Châu Phi, Nam Mỹ & Châu Đại Dương

| Khu Vực | Cơ Quan, Trường & Điểm Mốc Trọng Tâm | Sinh Thái, Văn Hóa & Sự Kiện Chính Sử |
| :--- | :--- | :--- |
| **Đức, Bắc & Đông Âu** | • **Bộ Pháp thuật Đức** (*Berlin*, Bộ trưởng *Anton Vogel* kiêm Chưởng lão ICW 1932; ngục ngầm *Erkstag*).<br>• **Bộ Na Uy** *(lưu thư Quidditch TK 12)* · **Bộ Bulgaria** (*Obalonsk* 1994).<br>• **Trường:** *Durmstrang* (cực Bắc Scandinavia) & *Koldovstoretz* (Nga). | • **Đức:** Rừng Đen (*Black Forest* — quê hương ác tinh *Erkling*); hãng chổi *Ellerby & Spudmore*; đội *Heidelberg Harriers*; tiệc ứng viên ICW 1932.<br>• **Bắc–Đông Âu:** Đường đua *Kopparberg–Arjeplog* (Thụy Điển); *Karasjok Kites* & thủy quái *Selma* (Na Uy); *Grodzisk Goblins* & *Josef Wronski* (Ba Lan); *Gorodok Gargoyles* (Litva); *Vratsa Vultures* & *Viktor Krum* (Bulgaria); **Khu bảo tồn Rồng Romania** (*Charlie Weasley* làm việc); **Rừng tối Albania** (nơi Voldemort ẩn náu 1981–1994, giấu Vương miện trước xưa & giết Bertha Jorkins 1994). |
| **Châu Á & Trung Đông** | • **Bộ Pháp thuật Trung Quốc** (*Liu Tao* tranh cử ICW 1932), **Bộ Tây Tạng** (giấu *Yeti*), Ấn Độ, Pakistan, Bangladesh, Iran, Mông Cổ.<br>• **Trường:** *Mahoutokoro* (đảo núi lửa *Minami Iwo Jima*, Nhật Bản). | • **Trung Quốc & Bhutan:** Rừng núi **Quế Lâm** quê hương **Kỳ Lân *Qilin*** (nghi lễ bầu cử *Walk of the Qilin* tại Bhutan 1932); nhà nghiên cứu *Quong Po*, thần thú *Zouwu*, Phượng hoàng & *Demiguise*.<br>• **Nhật Bản:** Đội *Toyohashi Tengu* (tục đốt chổi khi thua trận); thủy quái *Kappa* & quỷ *Oni*.<br>• **Nam Á & Trung Đông:** Văn hóa **Thảm bay (*Flying Carpets*)** thịnh vượng; tinh linh *Genie*; gia tộc thuần chủng gốc Trung Đông *Shafiq*. |
| **Châu Phi** | • Các chính quyền quốc gia & đại diện ICW (*Momolu Wotorson*).<br>• **Trường:** *Uagadou* (Dãy Núi Mặt Trăng, Tây Uganda — lớn nhất thế giới, phép tay không đũa). | • **Ai Cập:** Lăng mộ cổ yểm bẫy nguyền (Phá nguyền Gringotts **Bill Weasley** làm việc; gia đình Weasley du lịch hè 1993 bằng giải 700G; nơi Newt giải cứu Chim Sấm *Frank*; loài Nhân sư *Sphinx*).<br>• **Đông–Tây–Trung Phi:** Đội *Patonga Proudsticks* (Uganda), *Tchamba Charmers* (Togo), *Gimbi Giant-Slayers* (Ethiopia), *Sumbawanga Sunrays* (Tanzania); sinh vật *Nundu, Erumpent, Fwooper, Runespoor* (Burkina Faso), *Tebo* (Congo), *Sasabonsam* & cây *Shrivelfig* (Abyssinia/Ethiopia). |
| **Nam Mỹ & Châu Đại Dương** | • **Bộ New Zealand** (*Wellington*), Úc, Brazil, Peru, Argentina.<br>• **Trường:** *Castelobruxo* (rừng mưa Amazon, Brazil). | • **Nam Mỹ:** Tinh linh *Curupira* tóc đỏ bàn chân ngược; cường quốc Quidditch Peru (*Tarapoto Tree-Skimmers*); đoàn ICW kiểm soát rồng *Peruvian Vipertooth* cuối TK 19.<br>• **Châu Đại Dương & Thái Bình Dương:** Bộ tại Wellington che giấu tranh chạm khắc Maori TK 17 vẽ Quidditch; đội *Moutohora Macaws* (phượng hoàng *Sparky*); hoang mạc Úc (*Thundelarra Thunderers* vs *Woollongong Warriors*, bọ *Billywig*, rồng *Antipodean Opaleye*); đảo Fiji (cua lửa *Fire Crab* & tộc hóa cá mập *Dukuwaqa*). |

---

## III. `11` LÀNG CAO NGUYÊN SCOTLAND & `14` VÙNG HIGHLANDS (`1890s` · `[T6:HOGWARTS LEGACY]`)

*(Hiệu đính chuẩn xác: Cao nguyên quanh Hogwarts thời thập niên 1890 không chỉ có 8 mà gồm đủ **11 làng [`Hamlets`]** nằm rải rác trên **14 phân khu địa lý** — kết nối bằng mạng lưới **86 ngọn Lửa Floo** của Ignatia Wildsmith, 95 Thử thách Merlin, 14 Bàn Thiên văn & 30 tượng Ẩn hầu Demiguise!)*

| # | Tên Làng (`Hamlet`) | Phân Khu Địa Lý (`Region`) | Điểm Đặc Trưng, Nhân Vật & Kinh Tế Địa Phương (`1890s`) |
| :-: | :--- | :--- | :--- |
| 1 | **`Pitt-Upon-Ford`** | *North Ford Bog* (Đầm lầy Bắc) | Ngôi làng cực Bắc giáp đầm lầy sương mù, cửa ngõ vào vùng *North Ford Bog* nhiều bầy nhện & *Dugbog*. |
| 2 | **`Upper Hogsfield`** | *Hogsmeade Valley* (Bắc Hogsmeade) | Quê hương nhà dược sư **Dorothy Sprottle** (cùng chồng Aidan — từng cho chủ quán *Ba Cây Chổi* **Sirona Ryan** ở nhờ các mùa hè), gần cối xay nước. |
| 3 | **`Aranshire`** | *South Hogwarts Region* (Đông Nam lâu đài) | Làng nhỏ ven đồi sát ga Hogsmeade và bờ Đông Hồ Đen, từng gặp nạn nhện *Acromantula* xâm lấn hầm nhà. |
| 4 | **`Lower Hogsfield`** | *South Hogwarts Region* (Nam lâu đài) | Ngôi làng gần Hogwarts nhất về phía Nam (cư dân **Nora Treadwell** nghiên cứu di tích Merlin & **Claire Beaumont** chủ tiệm địa phương). |
| 5 | **`Brocburrow`** | *Hogwarts Valley* | Làng nhỏ yên bình ở thung lũng phía Đông Nam lâu đài, nổi tiếng với di tích *Merlin Trial* ngay trung tâm. |
| 6 | **`Keenbridge`** | *Hogwarts Valley* | Làng nông nghiệp trù phú bên dòng sông giữa Thung lũng Hogwarts, trồng bí ngô và thảo dược (cư dân *Fatimah Lawang* buôn nguyên liệu độc dược). |
| 7 | **`Feldcroft`** | *Feldcroft Region* (Tây Nam) | Quê nhà của **Sebastian & Anne Sallow** (cùng chú Solomon Sallow — cựu Thần Sáng); chịu nhiều đợt tập kích của phe yêu tinh nổi dậy **Ranrok** năm 1890. |
| 8 | **`Irondale`** | *Feldcroft Region* (Nam Feldcroft) | Làng ven vách đá & cối xay gió, gắn với mỏ sắt cũ của phe yêu tinh và hầm ngầm di tích cổ. |
| 9 | **`Marunweem`** | *Marunweem Lake* (Vùng bờ biển Nam) | Làng lớn bên Hồ Marunweem (đi qua đường hầm ven biển *Coastal Cavern*), cầu đá dài và tháp canh chống băng cướp *Ashwinders*. |
| 10 | **`Bainburgh`** | *Manor Cape* (Mũi Dinh thự Nam) | Làng ven biển vắng vẻ — hiện trường vụ tai nạn **Độc dược Mây Vĩnh cửu (`Perpetual Cloud Potion`)** trộn thủy ngân lỏng của nữ dược sư **Leana** làm ngập kín nhà trong biển mây mù! |
| 11 | **`Cragcroft`** | *Cragcroftshire* (Cực Đông Nam) | Làng ven vách đá nhìn ra biển và gốc cây cổ thụ khổng lồ giữa làng; nơi nữ dược sư **Bella Navarro** mở tiệm bán độc dược & nguyên liệu. |

*(14 Phân khu địa lý đầy đủ của Highlands 1890s: `North Ford Bog`, `Forbidden Forest`, `Hogsmeade Valley`, `North Hogwarts Region`, `South Hogwarts Region`, `Hogwarts Valley`, `Feldcroft Region`, `South Sea Bog`, `Coastal Cavern`, `Poidsear Coast`, `Marunweem Lake`, `Manor Cape`, `Cragcroftshire`, `Clagmar Coast`.)*

---

<a id="s08"></a>
<!-- ==================== [08] SOURCE: 02_zones/z07_muggle_liminal_horcrux.md ==================== -->
---
shard_id: "z07_muggle_liminal_horcrux"
scope: "ON_DEMAND"
era_lock: "1943-1998 (và 1981-2021)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["Privet Drive", "Little Whinging", "Grunnings", "Cokeworth", "Railview", "Spinner's End", "túp lều giữa biển", "Little Hangleton", "Nhà Riddle", "Chòi Gaunt", "Stoatshead", "ông Roberts", "Số 10 Downing", "Thủ tướng Muggle", "Hang động biển", "Rừng Dean", "/map"]
timeline_locks:
  - "1943-08: Tom Riddle sát hại 3 người nhà Riddle tại Little Hangleton, cấy ký ức giả vu oan Morfin Gaunt"
  - "1979: Regulus Black & Kreacher đột nhập Hang động biển đánh tráo Mề đay Slytherin"
  - "1981-11-01 -> 1997-07-27: Harry sống tại Số 4 Privet Drive dưới bùa Bond of Blood (hết hạn đúng 17 tuổi)"
  - "1994-08: Frank Bryce bị giết tại Nhà Riddle; Cúp Thế giới tại bãi trại ông Roberts bị Tử thần Thực tử phá"
  - "1995-06-24: Voldemort hồi sinh tại Nghĩa trang Little Hangleton; Cedric Diggory tử vong"
  - "1996-07: Bộ trưởng Fudge & Scrimgeour gặp Thủ tướng Muggle tại Số 10 phố Downing"
  - "1997-06-30: Dumbledore & Harry đột nhập Hang động biển | 1997-12-26: Harry lấy Gươm Gryffindor dưới hồ băng Rừng Dean"
cross_refs: ["02_zones/z03_magical_london.md", "02_zones/z04_hogsmeade_uk_villages.md", "03_systems/sys_artifacts_hallows_horcruxes.md"]
---

# VÙNG ĐỆM MUGGLE, NHÀ Ở PHÙ THỦY ẨN & CÁC TỌA ĐỘ TRƯỜNG SINH LINH GIÁ TẠI ANH

## I. SỐ 4 ĐƯỜNG PRIVET DRIVE & VÙNG LITTLE WHINGING (HẠT SURREY)
```yaml
number_4_privet_drive:
  ward_protection: "Bùa Bond of Blood do Albus Dumbledore yểm lên máu chị em Lily–Petunia: bảo vệ Harry tuyệt đối trước Voldemort chừng nào cậu còn gọi nơi đây là 'nhà' và CHƯA ĐỦ 17 TUỔI (vỡ vĩnh viễn đêm 27/07/1997 khi Hội Phượng hoàng sơ tán trong Trận chiến Bảy Harry)."
  micro_layout_and_props:
    living_room:       "Sạch bóng không tì vết, rèm ren phẳng phiu; lò sưởi giả gắn lò sưởi điện (bị Arthur Weasley cho nổ tung hè 1994 vì đường ống Mạng Floo bị bít kín!); bệ lò sưởi bày kín ảnh Dudley nhưng KHÔNG có một tấm ảnh nào của Harry."
    front_door_kitchen: "Khe nhét thư bị dượng Vernon đóng ván gỗ bít kín hè 1991; nhà bếp có chiếc tivi mới mua hè 1993 phát tin truy nã Sirius Black."
    cupboard_under_stairs: "Tủ chén gầm cầu thang chật tối đầy mạng nhện — chỗ ngủ 10 năm đầu của Harry (1981–1991), sau thành kho khóa rương, đũa, vạc & chổi Nimbus 2000 (Fred & George nạy khóa bằng kẹp tóc Muggle năm 1992!)."
    dudleys_second_bedroom: "Phòng ngủ lầu trên chuyển cho Harry hè 1991: chất đầy đồ chơi hỏng của Dudley (máy quay phim hỏng, xe tăng từng cán chó hàng xóm, tivi cũ bị Dudley đá thủng màn hình, lồng vẹt trống đổi lấy súng hơi bị ngồi bẹp). DƯỚI SÀN GIƯỜNG có tấm ván lỏng nơi Harry giấu áo gối đựng sách bài tập, đèn pin & 4 ổ bánh sinh nhật (1993). Hè 1992 bị lắp chấn song sắt ngoài cửa sổ (xe bay Ford Anglia giật tung!) và khoét khe đẩy bát súp nguội dưới chân cửa."
    back_garden:       "Hàng rào dâm bụt (nơi đôi mắt xanh to như bóng tennis của Dobby rình rập 1992) và băng ghế gỗ Harry phải cọ sơn dưới nắng gắt."
  surrounding_streets:
    Wisteria_Walk:     "Cách 2 con phố — nhà bà Á phù thủy Arabella Figg nồng mùi bắp cải luộc, đầy album ảnh mèo lai Kneazle (Tibbles, Snowy, Mr. Paws, Tufty)."
    Magnolia_Crescent: "Khoảng tối giữa nhà để xe và hàng rào — nơi Sirius Black lốt chó đen đứng nhìn Harry tối tháng 8/1993 trước khi Xe đò Hiệp sĩ (Stan Shunpike & Ernie Prang) phanh gấp."
    Alleyway_1995:     "Con hẻm bê tông tối giữa đường Magnolia Crescent và Wisteria Walk — nơi 2 Giám ngục phục kích Harry & Dudley tối 02/08/1995 (do Dolores Umbridge bí mật cử đi!)."
```

## II. CÔNG TY GRUNNINGS, THỊ TRẤN COKEWORTH (`RAILVIEW` & `SPINNER'S END`) & TÚP LỀU GIỮA BIỂN
* **Hãng Máy khoan `Grunnings`:** Trụ sở nơi dượng Vernon làm Giám đốc; văn phòng đặt ở **tầng 9** (Vernon ngồi quay lưng ra cửa sổ nên không thấy đàn cú bay ban ngày 01/11/1981), đối diện bên kia phố là tiệm bánh nơi ông đụng phải **Dedalus Diggle** mặc áo chùng tím.
* **Thị trấn Công nghiệp `Cokeworth` (Midlands — quê hương Lily, Petunia & Snape):**
  * **Khách sạn `Railview` (Phòng số 17):** U ám, ẩm thấp; nơi nhà Dursley chạy trốn thư Hogwarts (ăn sáng bằng ngũ cốc ỉu và cà chua hộp lạnh trên bánh mì nướng) nhưng sáng hôm sau vẫn bị hơn trăm lá thư gửi thẳng quầy lễ tân. *(Được khôi phục trực tiếp trong `[T5:HBO-SERIES]` Mùa 1!)*.
  * **Phố `Spinner's End` (Nhà Severus Snape):** Cuối dãy phố gạch đỏ xám xịt sát dòng sông bẩn bốc mùi và ống khói nhà máy bỏ hoang (nơi Bellatrix giết con cáo hoang trong bụi rậm đầu Q6). Phòng khách tối om như buồng giam tường phủ kín sách da đen, đèn treo trần thắp nến, cửa ẩn giấu sau kệ sách dẫn lên cầu thang gỗ hẹp (nơi Snape lập *Lời thề Bất khả bội* với Narcissa Malfoy hè 1996).
* **Túp Lều Trên Tảng Đá Giữa Biển (`The Hut-on-the-Rock`):** Thuê thuyền mộc của ông lão Muggle sún răng. Căn chòi 2 phòng mục nát nồng mùi rong biển, gió bão rít qua khe ván, lò sưởi ẩm mốc trống không; bữa tối đêm **31/07/1991** chỉ có 1 gói khoai tây chiên và 4 quả chuối cho tới đúng nửa đêm lúc **Hagrid** phá sập cửa gỗ, bẻ cong nòng súng trường hai nòng của Vernon và nướng xúc xích bằng chiếc ô hồng.

## III. NGÔI LÀNG `LITTLE HANGLETON` (4 ĐIỂM NÚT LINH HỒN VOLDEMORT)
| Địa điểm | Hiện trạng & Sự kiện Chính sử Chốt Chặt |
| :--- | :--- |
| **1. Dinh thự Riddle** (*Riddle House*, trên đồi) | Bỏ hoang, dây thường xuân leo kín, bụi phủ dày từ án mạng phòng ăn tháng **8/1943** (Thomas, Mary & Tom Riddle Sr. chết không vết thương bởi *Avada Kedavra*). Tháng **8/1994**: lão làm vườn thương binh chân thọt **Frank Bryce** nghe lén Voldemort & Đuôi Trùn bàn vụ Bertha Jorkins rồi bị giết chết. |
| **2. Quán rượu `The Hanged Man`** (*Gã Treo Cổ*) | Quán rượu Muggle giữa làng — nơi dân địa phương tụ tập bàn tán nghi kỵ Frank Bryce suốt nửa thế kỷ. |
| **3. Chòi nhà `Gaunt`** (*Gaunt Shack*, trong lùm cây rậm) | Túp lều mục nát ghê rợn đóng đinh xác con rắn chết ngoài cửa; nơi sống của 3 cha con *Marvolo, Morfin, Merope Gaunt* & nơi cất Nhẫn Peverell/Mề đay Slytherin. Hiện trường Tom Riddle (1943) lợi dụng lỗ hổng *The Trace* đổ tội cho Morfin, và sau này giấu **Nhẫn Marvolo Gaunt** dưới lớp bùa nguyền hắc ám làm tay Dumbledore cháy đen năm 1996. |
| **4. Nghĩa trang `Little Hangleton`** | Đặt mộ đá **Tom Riddle Sr.** cạnh tượng Thần Chết cầm lưỡi hái. Đêm **24/06/1995**: Cúp Tam Pháp Thuật (Khóa Cảng 2 chiều) đưa Harry & Cedric tới đây → Đuôi Trùn giết Cedric (*"Giết tên thừa thãi đi!"*), nấu *Regeneration Potion* (*Xương của cha – Thịt của đầy tớ – Máu của kẻ thù*) hồi sinh Voldemort → xảy ra hiện tượng *Priori Incantatem*. |

## IV. VĂN PHÒNG THỦ TƯỚNG MUGGLE (`SỐ 10 PHỐ DOWNING`) & CÁC ĐIỂM NÚT CHÍNH SỬ KHÁC
* **Số 10 Phố Downing (*10 Downing Street*, London):**
  * Góc tường văn phòng Thủ tướng Anh có **một bức tranh sơn dầu nhỏ vẽ gã đàn ông lùn dáng giống con ếch đội tóc giả bạc dài (`Ulick Gamp`)** dính chặt bằng *Permanent Sticking Charm* (công nhân sửa phòng không sao gỡ nổi!).
  * Khi Bộ trưởng Pháp thuật Anh cần gặp khẩn cấp, bức tranh hắng giọng báo trước → lò sưởi cẩm thạch bùng lửa **xanh ngọc lục bảo** và Bộ trưởng bước ra từ Mạng Floo *(tháng 7/1996: Cornelius Fudge tới báo tin từ chức sau vụ sập **Cầu Brockdale**, cơn bão bất thường do Khổng lồ gây ra, cái chết của Amelia Bones & Emmeline Vance, vụ Thứ trưởng **Herbert Chorley** giả làm vịt vì *Imperius*, rồi giới thiệu Tân Bộ trưởng **Rufus Scrimgeour** — đồng thời bố trí **Kingsley Shacklebolt** làm thư ký bảo vệ bí mật ngay ngoài cửa văn phòng!)*.
* **Đồi `Stoatshead` & Bãi Cắm trại Ông `Roberts` (08/1994):** Điểm hẹn Khóa Cảng chiếc ủng cũ lúc `05:07` sáng ngoại ô Ottery St Catchpole → bãi đất hoang rộng lớn của ông quản lý Muggle **Roberts** *(liên tục bị nhân viên Bộ tên **Basil** dùng `Obliviate` vì thắc mắc khách trả tiền vàng & mặc váy ngủ; đêm bạo loạn sau trận Chung kết bị Tử thần Thực tử đeo mặt nạ treo lơ lửng cả gia đình trên không trung)*.
* **Ga `Paddington` & Ga `King's Cross` (London):** *Paddington* là nơi Hagrid mua hamburger cho Harry sau lần đầu đi Hẻm Xéo (31/07/1991); *King's Cross* đặt rào gạch xuyên tường giữa sân ga 9 & 10 dẫn tới Sân ga 9 ¾ (bị Dobby phong tỏa ngày 01/09/1992).
* **Hang Động Ven Biển (`The Horcrux Sea Cave`):**
  * Vách đá đen dựng đứng sóng đánh dữ dội nơi cậu bé **Tom Riddle** từng đưa 2 đứa trẻ cô nhi viện *Wool's* (*Amy Benson & Dennis Bishop*) vào hù dọa làm chấn thương tâm lý suốt đời.
  * **4 lớp bẫy chết người:** (1) **Cổng Đá `Weakness Payment`** bắt buộc rạch tay nhỏ máu lên đá để mở lối; (2) **Hồ Đen ngầm chứa hàng trăm xác sống `Inferi`** dưới làn nước lạnh; (3) **Chiếc thuyền xanh lục chìm** gọi bằng dây xích đồng — chỉ cảm ứng và cho phép tối đa **1 phù thủy trưởng thành** lên thuyền (Voldemort tự phụ không tính tới phù thủy vị thành niên hay gia tinh!); (4) **Hòn đảo giữa hồ đặt chậu đá chứa `Drink of Despair`** *(không thể múc đổ, biến mất hay xuyên qua — bắt buộc phải uống cạn mới chạm đáy lấy Mề đay; vừa chạm nước hồ gọi nước uống sẽ đánh thức toàn bộ bầy Inferi — chỉ chống được bằng Lửa lớn `Firestorm`!)*. **1979:** Regulus Black uống cạn thuốc hy sinh để Kreacher mang Mề đay thật về và đặt bản giả ký **`R.A.B.`**; **30/06/1997:** Dumbledore & Harry tới lấy bản giả.
* **Rừng `Dean` (*Forest of Dean*, Gloucestershire):** Khu rừng cổ rậm rạp phủ tuyết mùa đông 1997 — nơi Harry và Hermione dựng lều trốn chạy, và đêm **26/12/1997**, Thần Hộ mệnh **Nai cái bạc (*Doe*)** của Severus Snape dẫn Harry tới hồ đóng băng lấy **Thanh gươm Godric Gryffindor** (Ron Weasley quay về cứu Harry khỏi chết đuối và chém tan Mề đay Slytherin!).

---

<a id="s09"></a>
<!-- ==================== [09] SOURCE: 02_zones/z08_global_school_campuses.md ==================== -->
---
shard_id: "z08_global_school_campuses"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["trường học", "Beauxbatons", "Durmstrang", "Ilvermorny", "Castelobruxo", "Mahoutokoro", "Uagadou", "Koldovstoretz", "W.A.D.A.", "trường Muggle", "Smeltings", "Eton", "Cambridge", "Tam Pháp Thuật"]
timeline_locks:
  - "990s: Lập Hogwarts, Uagadou & Castelobruxo | Trước 1294: Beauxbatons & Durmstrang"
  - "1627: Isolt Sayre & James Steward lập Ilvermorny (nhà gỗ lập sau 1620; đính chính từ 1624)"
  - "1790-1965: Học sinh Ilvermorny phải nộp lại đũa mỗi kỳ nghỉ hè theo Luật Rappaport"
  - "1994-1995: Tái khởi động Giải Tam Pháp Thuật sau 200 năm đình chỉ"
---

# 8/11 ĐẠI HỌC VIỆN PHÁP THUẬT, 8 TRƯỜNG CHUYÊN NGÀNH, GIẢI LIÊN TRƯỜNG & 8 TRƯỜNG MUGGLE

## I. NGUYÊN TẮC GIÁO DỤC TOÀN CẦU
* **11 Đại Học Viện (*The Great Eleven*):** Đăng ký dưới **ICW Educational Office** (8 đã công bố, 3 chưa đặt tên — JKR gợi ý 1 tại Úc; `[T6:MA]` nhắc 1 trường tại Trung Quốc nhưng chưa xác nhận thuộc nhóm 11). Đa số quốc gia không có trường lớn → phổ biến **dạy tại nhà (*home-schooling*)** hoặc **khóa hàm thụ**.
* **Đính chính `Salem Witches' Institute`:** **KHÔNG phải trường học**, chỉ là hội phụ nữ phù thủy Mỹ nhại *Women's Institute* Anh.

## II. BẢNG TỔNG HỢP `8/11` ĐẠI HỌC VIỆN PHÁP THUẬT
| Trường & Vị trí | Tuyển sinh & Quy mô | Kiến trúc, Nhập học & Đồng phục | Thế mạnh, Quy tắc riêng & Nhân vật |
| :--- | :--- | :--- | :--- |
| **1. Hogwarts** *(Cao nguyên Scotland)* | Anh & toàn đảo Ireland · Cuối TK 10 | Lâu đài *Unplottable* (phế tích trước Muggle); *Book of Admittance*; Nón Phân loại 4 Nhà. | 7 năm (11–18t), O.W.L. Năm 5 / N.E.W.T. Năm 7 *(xem chi tiết tại `z01` & `sys_academics`)*. |
| **2. Beauxbatons** *(Dãy Pyrenees, Pháp)* | Pháp, TBN, BĐN, Hà Lan, Bỉ, Luxembourg · Trước 1294 | Cung điện nguy nga giữa vườn cảnh & **đài phun nước Flamel** *(nước tương truyền chữa lành & làm đẹp)*. **Đông hơn Hogwarts.** | Tài trợ gốc từ vàng giả kim **Nicolas & Perenelle Flamel** (gặp nhau tại đây!). Đứng nghiêm đón HT (*Olympe Maxime*); thi **O.W.L. Năm 6**; mạnh **Cờ Phù thủy** & trao đổi học sinh; cỗ xe bay kéo bởi ngựa khổng lồ *Abraxan* uống whiskey mạch nha. |
| **3. Durmstrang** *(Cực Bắc Na Uy/Thụy Điển)* | Bắc & Đông Âu + quốc tế (Bulgaria) · Trước 1294 | Lâu đài 4 tầng *Unplottable*, chỉ nhóm lửa làm phép, bao quanh bởi hồ & núi băng; áo choàng lông thú. **Đông hơn Hogwarts.** | Sáng lập: **Nerida Vulchanova** (Bulgaria); danh tiếng đấu tay đôi thời **Harfang Munter**. **Cấm tuyệt đối gốc Muggle** & **dạy thẳng Nghệ thuật Hắc ám**. Từng đuổi học **Gellert Grindelwald (16t)**; HT 1994: *Igor Karkaroff*; học sinh: *Viktor Krum*. |
| **4. Ilvermorny** *(Đỉnh núi Greylock, Massachusetts, Mỹ)* | Toàn Bắc Mỹ · **1627** *(từ nhà gỗ ~1620s)* | Lâu đài đá hoa cương ẩn mây sương; tượng *Isolt & James* gác cửa; đồng phục **xanh lam & đỏ** gắn khóa **`Gordian Knot`**. | Sáng lập: *Isolt Sayre, James Steward, Chadwick & Webster Boot*. **4 Nhà chọn tại sảnh nút *Gordian Knot*:** `Horned Serpent` *(tinh thể sáng · Trí tuệ)*, `Wampus` *(gầm · Thân thể/Chiến binh)*, `Thunderbird` *(vỗ cánh · Linh hồn)*, `Pukwudgie` *(giơ tên · Trái tim/Lương y)* — ~10 năm/lần mới có người được cả 4 nhà chọn (*Seraphina Picquery*). Dân chủ nhất; SGK *Chadwick's Charms I–VII*; DADA có *Rionach Steward*; Bùa chú 1927 có *Eulalie Hicks*. |
| **5. Castelobruxo** *(Rừng Amazon, Brazil)* | Toàn Nam Mỹ · TK 10–11 *(cùng tuổi Hogwarts)* | Đền đá vuông **vàng kim**, giả phế tích trước mắt Muggle; đồng phục **xanh lá sáng**. | Được tiểu tinh linh **`Caipora`** & tinh linh **`Curupira`** bảo vệ (cựu HT *Benedita Dourado*). Đỉnh cao **Thảo dược học & Sinh vật học Huyền bí**; trao đổi học sinh châu Âu (*vụ Bill Weasley bị gửi mũ teo tai*). Cựu HS: *Libatius Borage*, *João Coelho*. |
| **6. Mahoutokoro** *(Đảo núi lửa Minami Iwo Jima, Nhật)* | Nhật Bản · Rất cổ · **Ít HS nhất** | Cung điện **ngọc trắng béo (*mutton-fat jade*)**. Nhận từ **7t** (sáng đi tối về cưỡi **Hải âu bão khổng lồ**; 11t mới nội trú). | **Áo choàng phù phép:** tự lớn & đổi màu theo học lực (**hồng nhạt → vàng kim**); **hóa TRẮNG** = vi phạm Đạo luật Bảo mật / dùng Hắc ám → **đuổi học & xét xử ngay!** Cực tôn sùng **đũa gỗ Anh đào**; tập Quidditch giữa bão biển & né máy bay Muggle (*Toyohashi Tengu*, *Chiyo Kogawa*). |
| **7. Uagadou** *(Dãy Núi Mặt Trăng, Tây Uganda)* | Toàn Châu Phi · **>1.000 năm** · **Đông HS nhất** | Tạc vào vách núi mờ sương như lơ lửng giữa không trung. | Nhập học qua **Sứ giả Giấc mơ (*Dream Messengers*)** đặt hòn đá khắc chữ vào tay trẻ khi ngủ! **Niệm phép bằng cử chỉ tay không đũa**. Đỉnh cao **Thiên văn, Giả kim & Tự Biến hình (*Animagus*)** (hóa voi, báo săn tuổi thiếu niên). Cựu HS/GV: *Babajide Akingbade*, *Mudiwa & Natsai Onai*. |
| **8. Koldovstoretz** *(Nga)* | Nga · Chưa rõ niên đại | Chưa công bố chi tiết kiến trúc. | Chơi Quidditch cưỡi **cả thân cây bật rễ** thay chổi; tham gia Giải Vô địch Độc dược Các trường. |

## III. 8 TRƯỜNG CHUYÊN NGÀNH · 3 CƠ SỞ PHỤ · 4 GIẢI LIÊN TRƯỜNG & 8 TRƯỜNG MUGGLE
```yaml
specialized_and_support_schools:
  8_specialized:
    - "Wizarding Academy of Dramatic Arts (W.A.D.A.): Hàn lâm viện Kịch nghệ Pháp thuật (cựu GS Thảo dược Herbert Beery chuyển sang dạy)."
    - "Academy of Broom Flying (bay nhào lộn mạo hiểm, quảng cáo trên Xe đò Hiệp sĩ 1993)."
    - "Charm School (chuyên sâu Bùa chú) | École D'Apparition Démoniste Limus (dạy Độn thổ, Pháp) | École de Cuisine, de Restauration et de Mixologie (Ẩm thực & Pha chế, Pháp)."
    - "Euro-Glyph School of Extraordinary Languages (cổ ngữ hiếm & chữ tượng hình; 6 cơ sở: London, Leeds, Montreal, Nairobi, Santiago, Caracas)."
    - "Merge School of Under-Water Spellage (phép dưới nước tại Biển Đỏ; tặng miễn phí Gillyweed)."
    - "The Naaszcademy of Magizoology (Brussels, Bỉ, lập 2020 — chưa kiểm định chính thức)."
  3_support_orgs: "Institute of Muggle Studies | Young Wizards Daycare Center (tầng 200 tòa Woolworth MACUSA!) | Kwikspell (khóa hàm thụ cho phù thủy yếu/Squib, không phải trường)."
  4_tournaments:  "Triwizard Tournament (5 năm/lần: Hogwarts-Beauxbatons-Durmstrang, 1.000G) | Wizarding Schools Potions Championship (7 năm/lần từ 1407: Hogwarts-Koldovstoretz-Mahoutokoro-Uagadou, Cúp Vạc Vàng) | Walter Aragon Wizard Chess (Hogwarts vs Beauxbatons) | Intercontinental Wizard's Cup (2011-12 [MA]: Hogwarts-Mahoutokoro-Ilvermorny)."

muggle_schools_8:
  - "St. Grogory's Primary School (Little Whinging; HT C. Roemmele; Harry, Dudley, Piers; Harry đổi xanh tóc giả cô giáo & nhảy nóc bếp)."
  - "Stonewall High (trung học công lập đồng phục xám Harry suýt phải học)."
  - "Smeltings Academy (tư thục của Vernon, Dudley, Piers; áo đuôi tôm nâu đỏ, quần chẽn cam, mũ rơm, gậy gộc)."
  - "Eton College (tư thục danh giá Justin Finch-Fletchley đã ghi danh trước khi sang Hogwarts)."
  - "Cambridge University (ĐH Cambridge — nơi Suchrita [Squib, HL 1890s] cải trang nam học Thiên văn)."
  - "Black Lion Boxing Academy (giải Quyền Anh trẻ Dudley thắng hè 1995) | Stads-Muziek-Collegie (nhạc viện Utrecht Hà Lan có sách trong Thư viện Hogwarts) | St Brutus's Secure Centre (bình phong Vernon bịa ra với cô Marge 1993)."
```
