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
