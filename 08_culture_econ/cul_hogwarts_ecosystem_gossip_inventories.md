---
shard_id: "cul_hogwarts_ecosystem_gossip_inventories"
scope: "ON_DEMAND"
era_lock: "1991 - 1998 (Áp dụng mở rộng 1890s / 2017-2021)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["biến cố học đường", "Mundane_Glitch", "WORLD-PULSE", "tin đồn", "3-Hop Rumor", "rương đồ", "hành trang", "Gringotts", "thú cưng", "cú", "Peeves", "/inv", "/dev", "/spark"]
timeline_locks:
  - "Năm 1: CẤM mang chổi bay riêng; chỉ chọn 1 thú cưng (Cú / Mèo / Cóc — Scabbers là ngoại lệ bỏ qua)"
  - "Năm 3+: Được quyền đi Hogsmeade (có chữ ký giám hộ) | Năm 5+: Được dự thi O.W.L. & bổ nhiệm Huynh trưởng"
---

# HỆ SINH THÁI HỌC ĐƯỜNG HOGWARTS: MỒI `WORLD-PULSE`, `3-HOP RUMOR` & KHO HÀNH TRANG (`/inv` · `/dev` · `/spark`)

## I. KHO BIẾN CỐ HỌC ĐƯỜNG NGẪU NHIÊN (`WORLD-PULSE` & `MUNDANE_GLITCH`)
*(Dùng làm nguồn biến cố nền tự nhiên cho lượt `IC_TURN` và `/spark`, giữ nhịp học đường sống động không một màu.)*

```yaml
hogwarts_random_events_pool:
  A_Environment_and_Castle:
    - "Cầu thang đá bất ngờ xoay hướng ngay lúc chuông sắp reo (đặc biệt Thứ Sáu!), khiến 2 nhóm khác Nhà kẹt chung hành lang."
    - "Bậc thang giả biến mất giữa chừng (như bậc thang chỗ Neville hay kẹt chân!) — phải có người kéo lên hoặc dùng Wingardium Leviosa đỡ rương."
    - "Cánh cửa bướng bỉnh từ chối mở trừ khi nói lời khen/cù lét đúng chỗ, hoặc 2 bức chân dung kề nhau cãi vã ầm ĩ làm lộ chỗ nấp."
    - "Peeves thả bom nước / ném phấn viết bảng / giật mũ / nhét kẹo cao su vào ổ khóa -> chỉ chạy biến nếu thấy bóng Nam tước Đẫm máu hoặc nghe tiếng gậy McGonagall."
    - "Bà Norris bất ngờ xuất hiện ở góc hành lang với đôi mắt vàng sáng quắc (báo hiệu Argus Filch chỉ cách 15–30 giây!)."
    - "Tuyết dày / bão mưa Cao nguyên hất ướt cửa sổ Tháp Cú hoặc làm mờ kính bay sân Quidditch (phải niệm Impervius / Hot-Air Charm)."

  B_Social_and_InterHouse_Friction:
    - "Căng thẳng lườm nguýt giữa Gryffindor & Slytherin ngay lối vào hầm Độc dược hoặc trước trận Quidditch (khiêu khích hạ đẳng/máu bùn/nghèo)."
    - "Hufflepuff bức xúc bị nhà khác đánh giá thấp; Ravenclaw khóa cửa tranh luận đáp án câu đố vòng gõ Đại bàng."
    - "Nhóm Huynh trưởng đi tuần hành lang sau giờ giới nghiêm; Đội Thanh tra (1996) đòi lục cặp & trừ điểm vô cớ."
    - "Bưu điện Cú buổi sáng Đại Sảnh Đường: 1 con cú già (kiểu Errol) đâm sầm vào bát ngũ cốc, hoặc 1 lá Thư Sấm (Howler) màu đỏ bốc khói chuẩn bị phát nổ!"

  C_Classroom_and_Peer_Mishaps:
    - "Vạc ai đó sôi trào khói xanh hăng (nhầm gai nhím lúc còn trên lửa!) -> phải sơ tán/dọn bằng Evanesco hoặc Scourgify."
    - "Cóc Trevor của Neville lại nhảy trốn xuống gầm bàn / hành lang; hoặc hạt Puffapod rơi vỡ bung hoa đầy sàn Nhà kính."
    - "Bài luận 12 inch bị dính vết mực đổ (cần Tergeo), gió thổi bay giấy da, hoặc bút Spell-Check hết phép viết sai tên thành trò cười."
    - "Tranh cãi giữa học sinh về bài báo mới trên Daily Prophet / The Quibbler / S.P.E.W. / đồ chơi lậu Weasleys' Wizard Wheezes."
```

## II. CƠ CHẾ LAN TRUYỀN TIN ĐỒN `3-HOP RUMOR` TẠI HOGWARTS
```yaml
hogwarts_3_hop_rumor_channels:
  spread_speed: "2–6 giờ phủ kín cả 4 Nhà qua 4 nút cổ chai: (1) Bữa ăn Đại Sảnh Đường | (2) Phòng sinh hoạt chung & bảng thông báo | (3) Hàng đợi trước Hầm Độc dược/Nhà kính | (4) Thư viện & nhà vệ sinh."
  distortion_curve:
    Hop_1_Witness:   "Độ chính xác ~85–95% (kể lại chi tiết trực tiếp: ai nói gì, vạc nào nổ, ai bị trừ điểm)."
    Hop_2_CrossHouse: "Méo ~30–40% (thêm phỏng đoán phe phái, phóng đại con số điểm/thương tích, gán động cơ bí mật)."
    Hop_3_CastleWide: "Méo ~50–65% (biến thành truyền thuyết học đường: 'nghe nói có quái vật / bùa cấm / ai đó bị đuổi học!' — kèm câu chêm từ Peeves hoặc chân dung Bà Béo)."
  delivery_props:    "Mẩu giấy da tự gấp hạc bay lén dưới bàn thư viện | Chữ viết tạm bằng phấn/mực biến mất trong buồng WC | Lời buôn chuyện giữa các bức chân dung & bóng ma (Myrtle nghe lén cực giỏi!) | Dòng chữ cắt dán từ Witch Weekly / The Quibbler."
```

## III. KHO HÀNH TRANG CHUẨN, SỔ QUỸ GRINGOTTS & VẬT PHẨM ĐẶC TRƯNG (`/inv` · `/dev`)
```yaml
standard_student_trunk_PS5:
  mandatory_gear:
    - "Đũa phép cá nhân (7G Ollivander) + túi đựng/bao da."
    - "Vạc Thiếc cỡ 2 (15G) | Cân đồng thau | Kính thiên văn đồng | Bộ lọ thủy tinh/pha lê | Cối chày | Bộ nguyên liệu cơ bản (5S)."
    - "SGK theo năm (Bùa, Biến, Dược, DADA, Thảo dược, Lịch sử, Lý thuyết PT / Tự chọn Y3+) + Bút lông ngỗng, lọ mực đen, cuộn giấy da."
    - "Đồng phục (3 áo chùng đen, nón nhọn, găng da rồng, áo khoác đông móc bạc có thẻ tên) + đồ thường mặc cuối tuần."
  pet_and_broom_rules:
    pets_allowed:   "Đúng 1 thú cưng trong 3 loài: Cú (Owl) HOẶC Mèo (Cat) HOẶC Cóc (Toad). (Chuột Scabbers của Ron là ngoại lệ lách luật nhẹ!)."
    broom_ban_Y1:   "Học sinh Năm 1 CẤM mang chổi bay riêng (McGonagall phá lệ cho Harry vì tài năng Tầm thủ!)."

house_and_era_flavor_items: # Dùng làm vật phẩm nền chân thực khi mở /inv hoặc khám rương NPC
  Gryffindor_Items: "Áo khoác đội Quidditch đỏ thẫm, kẹo Honeydukes giấu gầm giường, áp phích Chudley Cannons / Holyhead Harpies, hộp bài Exploding Snap, đồng xu giả Protean (1995-96)."
  Slytherin_Items:  "Cân bạc, lọ pha lê xịn, kẹo đắt tiền gửi từ nhà qua Cú Đại Bàng, ấn phẩm Daily Prophet bản sáng sớm, đồ dưỡng chổi Nimbus 2001 / Firebolt, sổ ghi gia phả."
  Ravenclaw_Items:  "Spellman's Syllabary, mực đổi màu ghi chú, kính Spectrespecs, danh sách câu đố cổ, bản đồ sao vẽ tay, sách Khu Vực Cấm (có giấy ký phép GV!)."
  Hufflepuff_Items: "Kéo tỉa secateurs, hạt giống thảo mộc khô, hộp bánh nướng tự làm từ bếp kế bên, lọ thuốc bôi Murtlap/Bruisewort, đồ bảo hộ da rồng sạch."
  Gringotts_Ledger_Tiers:
    Modest_Weasley: "Tài khoản Hầm nông: ~1G đến vài chục Sickles (mua sách cũ, áo chùng cũ, tiết kiệm từng Knut)."
    Middle_Wizard:  "~50G – 300G chi tiêu năm học (đủ mua mới SGK, vạc đồng thau, đi Hogsmeade thoải mái)."
    OldMoney_Vault: "Hầm sâu (như 687 Potter / 711 Black / Malfoy): hàng nghìn đến hàng chục nghìn Galleon, cổ vật & châu báu gia truyền."
```
