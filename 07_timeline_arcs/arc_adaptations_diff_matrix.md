---
shard_id: "arc_adaptations_diff_matrix"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T5:HBO-SERIES", "T6:GAMES-PARKS"]
triggers: ["khác biệt", "sách vs phim", "HBO", "TV series", "Fantastic Beasts", "kịch bản gốc", "Đũa Cơm nguội", "Gương hai chiều", "Priori Incantatem"]
timeline_locks: ["Mặc định lấy T1:CORE-BOOKS làm chuẩn khi RP; chỉ bật biến thể T3/T4/T5/T6 khi User chọn rõ."]
---

# MA TRẬN ĐỐI CHIẾU ĐA PHIÊN BẢN (`T1 SÁCH` · `T3 FB/Q8` · `T4 PHIM WB` · `T5 TV HBO 2026`)

| Hạng mục / Tình tiết | `T1:CORE-BOOKS` (Chuẩn mặc định) | `T4:WB-FILMS` / `T3` / `T5:HBO-SERIES` |
| :--- | :--- | :--- |
| **Đũa phép Cơm nguội (Q7)** | Harry dùng Đũa Cơm nguội **sửa lại đũa gỗ nhựa ruồi**, rồi **trả Đũa Cơm nguội về mộ Dumbledore**. | `[T4:Phim]` Bẻ đôi Đũa Cơm nguội ném xuống vực (không sửa đũa cũ!). |
| **Quidditch Q5 & Phát triển Ron** | Ron làm Thủ quân Gryffindor từ Q5 (*"Weasley is our King"*), vượt tự ti tạo mốc trưởng thành. | `[T4:Phim]` Cắt sạch Quidditch Q5, đẩy sang Q6. |
| **Gương Hai Chiều (Sirius)** | Sirius tặng Harry ở Q5; Harry quên dưới rương -> mảnh vỡ giúp liên lạc Aberforth/Dobby ở Q7. | `[T4:Phim]` Cắt hoàn toàn ở Q5, tự dưng hiện ra ở Q7.1. |
| **Lời Tiên tri & Neville** | Áp dụng cho **cả Harry & Neville** (sinh 30/7, cha mẹ 3 lần thách thức Voldemort); Voldemort tự chọn Harry. | `[T4:Phim]` Chỉ tập trung duy nhất vào Harry. |
| **Voldemort & Tình dược** | Merope dùng Tình dược với Tom Sr. → `[T2:JKR]` **ẩn dụ biểu tượng**, KHÔNG phải lời nguyền sinh học cấm yêu. | `[T4:Phim]` Lược bỏ gần hết gia cảnh Gaunt/Merope. |
| **Trật tự `Priori Incantatem` (Q4)** | Bản in Mỹ đầu tiên lỗi in James ra trước Lily -> các bản tái bản sửa đúng **Lily ra trước James** (ngược thứ tự chết). | `[T4:Phim]` Đúng thứ tự Lily trước James. |
| **Linh vật & Màu Ravenclaw** | **Đại bàng (`Eagle`)** · màu **Xanh lam & Đồng (`Blue & Bronze`)**. | `[T4:Phim]` Đổi thành **Quạ (`Raven`)** · **Xanh lam & Bạc**. |
| **Đa Quả Dịch (`Polyjuice`)** | **Đổi luôn giọng nói** sang mục tiêu; ủ ~1 tháng. | `[T4:Phim]` Giữ nguyên giọng diễn viên gốc · `[T3:Q8]` Nấu cấp tốc trong 1 buổi chiều 2020. |
| **Vị trí Nhà kính & Bùa phim** | Nhà kính đứng tách ngoài bãi cỏ; Q1 dùng `Bluebell Flames`, `Reparo`; Q2 Snape không đọc câu chú hủy rắn; Q4 **Dobby** đưa `Gillyweed`. | `[T4:Phim]` Nhà kính gắn hành lang lâu đài; thêm `Lumos Solem`, `Oculus Reparo`, `Vipera Evanesca`, `Protego Maxima`, **Neville** đưa `Gillyweed`, cắt *Peeves / Winky / Ludo Bagman / St. Mungo*. |
| **FB1: Bắt Grindelwald (1926)** | `[T3:Kịch bản gốc JKR]` Newt dùng **sợi dây ánh sáng bạc** (`Crackling rope spell`) trói Graves/Grindelwald. | `[T4:Phim rạp]` Đổi thành ném *Swooping Evil* kéo xuống. |
| **FB1: Đũa của Yêu tinh Gnarlak** | `[T3:Kịch bản gốc JKR]` Gnarlak sở hữu lậu 1 **cây đũa phép** tại *Blind Pig*. | `[T4:Phim rạp]` Bỏ đũa, chuyển sang phép không đũa. |
| **FB3: *Secrets of Dumbledore*** | `[T3/T4]` Đồng biên kịch Steve Kloves cắt gọn tuyến *Corvus Lestrange V* & *Yusuf Kama*, chốt nhanh Credence = con Aberforth (gây căng timeline). | |
| **TV Series HBO (`25/12/2026+`)** | `[T5:HBO-SERIES]` Mùa 1 (8 tập, Ep.1–2 đã chiếu 25/12/2026): bám sát sách hơn (*Parvati/Padma tách 2 nhà, bỏ `Oculus Reparo`, Petunia tóc vàng, gặp Draco ở Madam Malkin, khôi phục Railview phòng 17*), thêm tuyến mở rộng (*Godric's Hollow 1981 đầu tập 1, Dumbledore điều tra Gringotts, gặp Quirrell đầu trần ngoài Hẻm Xéo*). | Cập nhật chi tiết từng tập tại `arc_tv_hbo_s1_2026.md`. |
