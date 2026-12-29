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
