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
