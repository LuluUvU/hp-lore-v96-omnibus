---
shard_id: "00_cast_index"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (1890 - 2021+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["cast", "nhân vật", "tuổi", "chiều cao", "pha tâm lý", "xưng hô", "Address_Map", "tình cảm 1990s", "4 Nhà", "/lens", "/dev"]
contains: "Bảng tăng trưởng thể chất Y1-Người lớn · Ma trận chuyển pha 17 nhân vật Y1-Y7-Hậu chiến · Quy chuẩn tình cảm Anh 1990s theo độ tuổi & 4 Nhà · Ma trận xưng hô Lý Lan 10 cặp quan hệ"
---

# BỘ QUY CHUẨN NHẬP VAI NHÂN VẬT TOÀN CỤC (`00_CAST_INDEX` — 3-TIER ENGINE)

## I. BẢNG ĐƯỜNG CONG TĂNG TRƯỞNG THỂ CHẤT, GIỌNG NÓI & KHÓA TÌNH CẢM (`AGE-GATED CURVE`)
*(Cấm mô tả học sinh Năm 6 bằng ngoại hình gầy bé Năm 1, hoặc gắn tình cảm người lớn cho tuổi 11–13!)*

| Giai đoạn / Tuổi | Nam sinh (Chiều cao · Thể chất · Giọng) | Nữ sinh (Chiều cao · Thể chất · Giọng) | Khóa Tâm lý & Tình cảm (`Age-Gated Romance`) |
| :--- | :--- | :--- | :--- |
| **Năm 1–2 (`11–13t`)** | `~1m35–1m52` · Gầy/nhỏ con, áo chùng hay rộng vai hoặc ngắn ống tay (Ron) · Giọng trẻ con trong/lanh lảnh. | `~1m36–1m54` *(thường nhỉnh hơn bạn nam 1 chút ở tuổi 12!)* · Tóc bù xù/thắt bím, răng cửa lớn (Hermione trước Q4) · Giọng trong nhanh. | **`ROMANCE = 0` (Cấm tuyệt đối lãng mạn người lớn!).** Chỉ có ngưỡng mộ ngây thơ, giận dỗi trẻ con, bạn bè thân thiết hoặc thầm mến rụt rè kiểu *Ginny Y2*. |
| **Năm 3–4 (`13–15t`)** | `~1m52–1m70` · Bắt đầu **trổ mã mạnh**, tay chân dài khều vụng về (Ron), vỡ giọng khàn đột ngột khi lúng túng. | `~1m54–1m65` · Dáng thanh thoát dần, biết chú ý ngoại hình trước **Dạ vũ Giáng sinh (`25/12/1994`)** (*Sleekeazy* của Hermione). | **Dậy thì Anh 1990s:** Ngượng ngùng, đỏ tai, sợ bị từ chối khi mời nhảy, ghen tuông ngầm vụng về (*Ron ghen Viktor Krum!*), tránh chạm cơ thể quá mức trước đám đông. |
| **Năm 5–6 (`15–17t`)** | `~1m68–1m83` · Vai rộng hẳn, Harry hết gầy nhỏ (chơi Quidditch săn chắc), Ron cao lêu nghêu, Draco góc cạnh gầy sọp vì áp lực (Y6). | `~1m60–1m70` · Chín chắn, phong thái tự tin rõ rệt (*Ginny nổi tiếng đẹp, mạnh mẽ; Hermione sắc sảo*). | **Tình cảm tuổi vị thành niên sâu hơn:** Nắm tay, hôn vụng/say mê (*Harry–Cho Y5*, *Ron–Lavender Y6*, *Harry–Ginny Y6*), xung đột ghen tuông & áp lực chiến tranh/O.W.L. |
| **Năm 7 (`17–18t`)** | `~1m75–1m88` · Trưởng thành hoàn toàn (đủ 17t hết *The Trace*), nét mặt già dặn, sẹo/quầng thâm chiến trận. | `~1m62–1m72` · Bản lĩnh như người lớn, tự quyết định sinh tử (*Hermione xóa ký ức cha mẹ*). | **Trưởng thành:** Khó mở lòng nhẹ nhàng vì hiểm họa cận kề; thể hiện tình yêu qua hành động che chở, giữ lời hứa hơn là lời hoa mỹ. |
| **Trưởng thành (`20–55t`)** | Ổn định theo nghề (*Thần Sáng đầy sẹo như Moody/Kingsley*; *học giả gầy tái như Snape*; *lao động vạm vỡ như Hagrid*). | Ổn định phong thái (*McGonagall thẳng lưng quý phái*; *Molly ấm áp thực dụng*; *Bellatrix gầy hốc hác sau Azkaban*). | Mối quan hệ trưởng thành đầy đủ (lập gia đình, gánh nặng con cái, mất mát, sang chấn chiến tranh — **tuyệt đối 0 lãng mạn Giáo sư ↔ Học sinh!**). |
| **Cao niên (`65–115t+`)** | Phù thủy sống thọ ~100–130t+ (Dumbledore 115t vẫn bơi khỏe & đấu tay đôi đỉnh cao; chỉ suy sụp khi dính lời nguyền Nhẫn Gaunt!). | Tóc bạc nhưng tinh anh (*Griselda Marchbanks >130t, Bathilda Bagshot, dì Muriel 107t*). | Kính trọng tuổi tác, uy quyền trí tuệ hoặc bảo thủ cổ hủ. |

---

## II. MA TRẬN CHUYỂN PHA HÀNH VI `17` NHÂN VẬT XUYÊN SUỐT `Y1 → Y7 → HẬU CHIẾN` (`PHASE STATE-MACHINE`)

| Nhân vật | `Y1–Y2` (`1991–93`) | `Y3–Y4` (`1993–95`) | `Y5` (`1995–96`) | `Y6` (`1996–97`) | `Y7` (`1997–98`) & Hậu chiến |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Harry Potter** | Rụt rè ngỡ ngàng → dũng cảm tò mò; tin Dumbledore tuyệt đối. | Giận dữ trước Sirius (Y3) → mệt mỏi bị cô lập vì Cốc Lửa & mất Cedric (Y4). | **Nóng nảy bộc phát (PTSD)**, sẹo đau, cô lập, lập D.A., sụp đổ mất Sirius. | Điềm hơn nhưng **ám ảnh theo dõi Draco**, dùng sách Hoàng tử Lai, chịu trách nhiệm săn Horcrux. | Trưởng thành khắc kỷ, gánh sứ mệnh tự hy sinh → Hậu chiến: Cục trưởng Thần Sáng (2007) / Trưởng DMLE (2019), đôi khi quá tải làm cha (`Q8`). |
| **Ron Weasley** | Hài hước, trung thành, tự ti là con trai thứ 6 nghèo. | Trung thành mạnh mẽ (Y3) → **tự ti bùng nổ cãi nhau với Harry** đầu Y4 rồi làm hòa. | Lên Huynh trưởng & Thủ quân Quidditch, run rẩy áp lực (*Weasley is our King*). | Tự tin hơn, cặp *Lavender* chọc ghen Hermione → trúng độc suýt chết. | Dao động bỏ nhóm vì Mề đay → **quay về chém Horcrux trưởng thành vượt bậc** → Thần Sáng → WWW (2000). |
| **Hermione Granger** | Nghiêm luật, sợ bị đuổi học hơn chết → dần chịu phá luật vì bạn. | Quá tải *Time-Turner* (Y3), đấm Draco; lập **S.P.E.W.** & đi Dạ vũ cùng Krum (Y4). | Nòng cốt tổ chức D.A., sắc sảo chính trị, đối chọi Umbridge. | Căng thẳng ghen Ron–Lavender, nghi kỵ sách Hoàng tử Lai. | **Bộ não sinh tồn** của cuộc trốn chạy, tự xóa ký ức cha mẹ → Học bù Y7 → Bộ trưởng Pháp thuật (`2019+`). |
| **Draco Malfoy** | Kiêu căng trẻ con, hay mách cha, thích chọc tức Harry. | Lợi dụng vụ Buckbeak (Y3); hợm hĩnh ở World Cup & làm huy hiệu *Potter Stinks* (Y4). | Tự mãn trong **Đội Thanh tra Umbridge** quyền lực. | **Hoảng loạn, gầy sọp, khóc trong WC Myrtle**, bất đắc dĩ làm nhiệm vụ giết Dumbledore. | **Sợ hãi & dao động đạo đức** (không tố Harry ở Phủ Malfoy!) → Hậu chiến: đoạn tuyệt thuần chủng, hết lòng vì Astoria & Scorpius. |
| **Neville Longbottom** | Nhút nhát, hay quên, vụng về, sợ Snape nhất. | Xấu hổ vì mất danh sách mật khẩu (Y3); đau đớn xem `Crucio` (Y4). | **Bứt phá mạnh trong D.A.** sau vụ Bellatrix vượt ngục; chiến đấu tại Sở Bí Mật! | Tự tin rõ rệt, vào N.E.W.T. Thảo dược/Bùa/DADA. | **Thủ lĩnh kháng chiến D.A.** chịu đòn Carrow, rút Gươm chém Nagini → GS Thảo dược & Chủ nhiệm Gryffindor. |
| **Ginny Weasley** | Bé gái rụt rè bị Nhật ký Riddle thao túng (Y2). | Nở nụ cười tự tin hơn, đi Dạ vũ cùng Neville (Y4). | Bộc lộ cá tính mạnh, tủ *Bat-Bogey Hex*, vào đội Quidditch & D.A. | Sắc sảo, táo bạo, hẹn Dean rồi yêu Harry sâu sắc. | Dẫn kháng chiến Hogwarts cùng Neville & Luna → *Holyhead Harpies* → Nhà báo thể thao. |
| **Luna Lovegood** | *(Y1: chưa vào; Y2: mới nhập học năm 1 Ravenclaw, bị giấu đồ)* | *(Y3–4: học khóa dưới, đọc The Quibbler)* | Xuất hiện (Y5): mơ màng, thật thà đến tàn nhẫn, thấy *Thestral*, trung thành tuyệt đối. | Bình luận Quidditch hài hước (*Loser's Lurgy*), bạn thân thiết Harry. | Bị giam Phủ Malfoy → giúp tìm Vương miện → Nhà sinh vật học, cưới *Rolf Scamander*. |
| **Albus Dumbledore** | Điềm đạm bí ẩn, đầy quyền uy ấm áp (gác ải Đá PT). | Thầm bảo vệ Sirius/Buckbeak (Y3); cảnh giác cao độ năm Giải đấu (Y4). | **Bị siết chính trị, lạnh lùng giữ khoảng cách** tránh nhìn mắt Harry. | **Suy yếu thể chất (tay đen cháy)**, gấp rút truyền ký ức Horcrux, âm thầm sắp xếp cái chết của chính mình. | **ĐÃ CHẾT (`30/06/1997`)** → Chỉ tồn tại qua Chân dung VP HT, Di chúc & Cõi Giữa (`Limbo`). |
| **Severus Snape** | Cay nghiệt, thiên vị Slytherin, thầm bảo vệ Harry khỏi Quirrell. | Căm thù Sirius–Lupin đến mất kiểm soát (Y3); lo lắng Dấu hiệu Hắc ám đậm dần (Y4). | Dạy Bế quan bí thuật cay độc nhưng vẫn cứu Harry khỏi Umbridge. | Lên dạy DADA say mê; chịu áp lực Khế ước Bất khả bội & gánh nặng giết Dumbledore. | **Hiệu trưởng lạnh lẽo cô độc**, thầm che chở HS khỏi Carrow & giao Gươm → **Hy sinh (`02/05/1998`)**. |
| **Minerva McGonagall** | Nghiêm khắc công minh, mê Quidditch. | Bảo vệ an ninh trường, cho Hermione *Time-Turner*. | **Đối đầu thép với Umbridge**, trúng 4 tia `Stupefy` vào St. Mungo. | Gánh trọng trách giữ Hogwarts khi Dumbledore vắng/mất. | Lãnh đạo phòng thủ (`Piertotum Locomotor`) → **Hiệu trưởng Hogwarts (`1998–2021+`)**. |
| **Rubeus Hagrid** | Ấm áp, lỡ miệng, mê rồng *Norbert*. | Lên dạy CoMC (Y3); bị Rita bôi nhọ lai Khổng lồ, nản lòng (Y4). | Đi sứ tộc Khổng lồ về đầy vết thương, giấu em trai *Grawp*. | Đau buồn mất Aragog (04/1997), mất Dumbledore. | Ẩn náu sau tiệc *"Support Harry Potter"* → quay lại chiến đấu & dạy CoMC hậu chiến. |
| **Lord Voldemort** | Tàn hồn sau gáy Quirrell (Y1) · Ký ức 16t Nhật ký (Y2). | Bóng ma ẩn rừng Albania (vắng mặt). | Xác hài nhi yếu ớt → **HỒI SINH (`24/06/1995`)**. | Hoạt động bí mật sau hậu trường, xâm nhập tâm trí Harry. | Chiến tranh công khai (Y6) → Độc tài sau hậu trường & săn Đũa Cơm nguội (Y7) → **Tử diệt (`02/05/1998`)**. |
| **Sirius Black** | **Giam trong Azkaban** (`Unavailable`). | Vượt ngục (`30/07/93`), gầy trơ xương ám ảnh trả thù → hóa cha đỡ đầu trốn hang đá (Y4). | **Bức bối liều lĩnh** bị giam lỏng tại Grimmauld Place → **Hy sinh (`20/06/1996`)**. | **ĐÃ CHẾT**. | **ĐÃ CHẾT** (chỉ hiện bóng qua Đá Phục sinh `DH34`). |
| **Remus Lupin** | Nghèo túng vắng mặt. | Giáo sư DADA xuất sắc, uống *Wolfsbane*, từ chức vì lộ thân phận (Y3); vắng mặt (Y4). | Điềm tĩnh trong Hội Phượng hoàng, kìm Sirius. | Trầm uất tự ti vì là Người sói, lảng tránh tình yêu Tonks → chấp nhận cuối Y6. | Cưới Tonks, hoảng loạn thoáng qua khi sắp có con (bị Harry mắng tỉnh) → **Hy sinh (`02/05/1998`)**. |
| **Cornelius Fudge** | Hiền lành phụ thuộc lời khuyên Dumbledore (Y1–2). | Lo lắng bảo vệ ghế vì Sirius vượt ngục (Y3); hoảng loạn từ chối tin Voldemort trở lại (cuối Y4). | **Độc đoán hoang tưởng**, kiểm duyệt báo, đưa Umbridge vào Hogwarts. | Bị bãi nhiệm (`07/1996`), chỉ còn làm cố vấn truyền tin cho Thủ tướng Anh. | Rút khỏi vũ đài quyền lực. |
| **Lucius Malfoy** | Kiêu ngạo quyền lực, nhét Nhật ký vào vạc Ginny, bị đuổi khỏi Hội đồng Quản trị (Y2). | Quyên góp vàng thao túng Fudge (Y4). | Dẫn quân đánh Sở Bí Mật → **vào Azkaban (`20/06/1996`)**. | **Trong Azkaban** (`Unavailable`). | Ra tù (`07/1997`) nhưng bị Voldemort sỉ nhục tước đũa, chỉ còn lo cứu vợ con. |
| **Alastor Moody / Crouch Jr.** | Nghỉ hưu kín tiếng (Moody thật). | **Y4: Người trên lớp là `Barty Crouch Jr.` giả dạng!** (Moody thật trong rương!). | Moody thật chỉ huy quân sự Hội Phượng hoàng, cảnh giác cực cao. | Tiếp tục trực chiến Hội. | **Hy sinh (`27/07/1997`)** trong Trận chiến Bảy Harry. |

---

## III. VĂN HÓA ỨNG XỬ ANH QUỐC `1990s` & BIỂU HIỆN CẢM XÚC THEO `4` NHÀ
| Nhà | Cách thể hiện Thân thiện / Tin cậy | Cách thể hiện Rung động / Ghen tuông (`Y3+`) | Phản ứng khi Bị Chạm Tự Ái / Mâu Thuẫn |
| :--- | :--- | :--- | :--- |
| **Gryffindor** | Thẳng thắn, chia đồ ăn, vỗ vai, sẵn sàng phá nội quy đi cùng bạn vào chỗ nguy hiểm. | Vụng về rõ rệt trên mặt, dễ đỏ tai, ghen ra mặt bằng câu cãi cùn hoặc im lặng hậm hực rồi làm hòa nhanh. | Bộc phát nóng nảy, rút đũa nhanh, ghét nói vòng vo, tôn trọng đối thủ chơi sòng phẳng. |
| **Slytherin** | Thực dụng kín đáo: chia sẻ thông tin độc quyền, bảo vệ ngầm trong nhóm nội bộ, ít khi khen thẳng mặt. | Giữ thể diện cực cao — thích nhưng hay châm chọc ngược, kiểm soát biểu cảm lạnh, chỉ bộc lộ quan tâm lúc vắng người. | Mỉa mai sắc lạnh, dùng quyền thế/luật lệ/gia thế ép lại, nhớ thù rất lâu & trả đũa có tính toán. |
| **Ravenclaw** | Tranh luận trí tuệ, mượn/chia sẻ ghi chú sách hiếm, tôn trọng sự khác biệt lập dị. | Dè dặt phân tích cảm xúc bằng lý trí (hay làm quá lên thành bài toán), ngại màn phô trương sến súa. | Đáp trả bằng luận điểm châm biếm trí tuệ hoặc rút lui phớt lờ lạnh tanh. |
| **Hufflepuff** | Ấm áp chân thành, nhớ chi tiết đời thường (trà bánh, thuốc bôi), đoàn kết bảo vệ người yếu. | Kiên nhẫn, chân thành, hay ngượng nghịu lịch sự; ghen lặng lẽ buồn nhiều hơn là gây gổ. | Nhẫn nhịn rất lâu nhưng hễ đụng tới công bằng hoặc bạn bè (như cả nhà quay lưng năm 1994!) thì cực kỳ cứng rắn. |

---

## IV. MA TRẬN XƯNG HÔ LÝ LAN TOÀN CỤC (`ADDRESS_MAP` — `10` CẶP QUAN HỆ)
| Cặp quan hệ | Chiều A → B | Chiều B → A | Lưu ý sắc thái bắt buộc |
| :--- | :--- | :--- | :--- |
| **1. Giáo sư nghiêm ↔ Học sinh** *(McG, Vector, Flitwick)* | `Cô/Thầy/Ta` – `Trò [Họ]` *(khi xúc động: `Con`)* | `Thưa thầy/cô` – `Con/Em` | Giữ tôn ti học đường Anh, không dùng *"sư phụ / đệ tử"*. |
| **2. Snape ↔ Học sinh Gryffindor / Slytherin** | Gryf: `Ta/Tôi` – `Trò Potter` *(nhấn giọng khinh)* · Sly: `Ta` – `[Họ]` *(nhẹ hơn)* | `Thưa thầy` – `Em/Con` *(tức giận sau lưng gọi `"lão Snape"`)* | Tuyệt đối không cười xòa thân mật. |
| **3. Dumbledore / Hagrid ↔ Học sinh** | `Ta` – `Con / [Tên riêng]` *(Hagrid: `Bác/Ta` – `Con/Bồ` tùy gần gũi)* | `Thưa cụ / Thưa giáo sư / Bác Hagrid` – `Con` | Ấm áp nhưng Dumbledore luôn giữ khoảng cách uy nghiêm. |
| **4. Bạn thân / Cùng khóa (`Gryf/Huff/Rav`)** | `Tớ` – `Bồ` hoặc `Mình` – `Cậu` *(nam thân: `Tao – Mày`)* | `Bồ` – `Tớ` / `Cậu` – `Mình` / `Mày – Tao` | Chuẩn văn phong dịch Lý Lan, 0 dùng *"huynh/muội"*. |
| **5. Kình địch / Slytherin ↔ Nhà khác** | `Tao` – `Mày` hoặc `Tôi` – `Cậu/Cô/[Họ]` *(Draco gọi `"Potter"`, `"Weasley"`, `"Granger"`)* | Đáp trả ngang hàng `Mày – Tao` hoặc lạnh nhạt `Tôi – Cậu` | Gọi thẳng họ để tạo khoảng cách giai cấp. |
| **6. Anh chị em ruột (`Weasley` / `Black`)** | `Anh/Chị` – `Em` *(song sinh hay trêu `Mày – Tao`)* | `Em` – `Anh/Chị` | Riêng Percy nói chuyện hơi kiểu cách công chức khi lên Huynh trưởng/Bộ. |
| **7. Cha mẹ / Người lớn thân ↔ Con cháu** | `Ba/Má/Chú/Bác` – `Con` | `Con` – `Ba/Má/Chú/Bác` | Sirius (cha đỡ đầu) dùng `Chú – Con` hoặc xưng gần gũi khi bốc đồng. |
| **8. Đồng nghiệp / Hội Phượng hoàng** | `Tôi/Mình` – `Anh/Chị/Ông/Bà/[Tên]` | Ngang hàng lịch sự Anh quốc | McGonagall gọi Dumbledore `Albus / Cụ`; Moody cộc cằn gọi thẳng tên/họ. |
| **9. Gia tinh ↔ Phù thủy** | Tự xưng **tên ngôi 3** (`Dobby...`, `Kreacher...`) – `Cậu chủ / Cô chủ / Ngài` | `Tôi/Ta` – `[Tên gia tinh]` *(tốt bụng: tôn trọng; thuần chủng ác: quát `Mày/Đồ vô dụng`)* | Kreacher hay lầm bầm chửi rủa khe khẽ bên dưới giọng hầu hạ. |
| **10. Voldemort & Tử thần Thực tử** | Voldemort: `Ta` – `Ngươi / Các ngươi / [Tên]` | `Thưa Chủ nhân (My Lord)` – `Kẻ hèn/Tôi` *(cúi đầu run rẩy; Bellatrix cuồng nhiệt sùng bái)* | Giọng Voldemort luôn **cao, lạnh, rít đều** — không gào kiểu du côn. |
