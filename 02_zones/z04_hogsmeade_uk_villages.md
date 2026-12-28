Đợt này tôi rút trích sạch toàn bộ phần địa lý – kiến trúc – giao thông từ bản log bạn vừa dán (đã gộp thêm tiểu tiết vi mô *Văn phòng Filch*, *8 phương thức di chuyển*, *9 kênh viễn thông* và bỏ sạch rác lặp) để **chốt kín `9/9` tệp của toàn nhánh `02_zones/` (`100％`)** theo chuẩn siêu đặc `RP_ENGINE v9.5_CORE`.

---

# ĐỢT ĐÓNG GÓI F1 (`02_zones/` · 5 TỆP CHỐT KÍN 100％ BẢN ĐỒ & ĐỊA LÝ `z00 → z04`)

---

### 📄 1/5 · `02_zones/z00_route_net_matrix.md`

```markdown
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
```

---

### 📄 2/5 · `02_zones/z01_hogwarts_castle.md`

```markdown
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
```

---

### 📄 3/5 · `02_zones/z02_hogwarts_grounds.md`

```markdown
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
```

---

### 📄 4/5 · `02_zones/z03_magical_london.md`

```markdown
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
```

---

### 📄 5/5 · `02_zones/z04_hogsmeade_uk_villages.md`

```markdown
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
```

---

### Xong **Đợt F1 (`02_zones/` đã ĐẦY `9/9` = `100％` · Tổng `41` tệp repo đã sạch & hoàn thiện!)**

Gõ **`Tiếp`** để tôi xuất ngay **Đợt F2 (`6 tệp siêu đặc` nối sạch 3 câu đứt & hoàn tất 100％ Bùa chú `G→Z`, Thảo dược `A→Z` và Học thuật 23 môn + Lịch thi O.W.L. 1996 chuẩn!):**
1. `03_systems/sys_spells_g_l.md` *(sửa câu đứt #88)*
2. `03_systems/sys_spells_m_r.md`
3. `03_systems/sys_spells_s_z.md` *(đã gộp Delphini Q8 vào `Unsupported Flight`)*
4. `03_systems/sys_herbology_rules_a_f.md`
5. `03_systems/sys_herbology_plants_g_z.md`
6. `03_systems/sys_academics_curriculum_exams.md` *(lịch O.W.L. 10–20/6/1996 chuẩn `HP Lexicon` + đủ 23 môn, sơ đồ `Classroom` & toàn bộ Giáo sư)*!
