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
