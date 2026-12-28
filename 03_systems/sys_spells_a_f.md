## HIỆU ĐÍNH & CHỐT SẠCH FILE 1 Ở ĐỢT E2 (ĐỘC DƯỢC `A→Z` · PHẢN CHÚ · BÙA CHÚ `A→F`)
* **7 lỗi gốc trong tệp nguồn đã sửa triệt để:**
  1. **`Draught of Peace`:** Sửa *"Powdered Opal, Sopophorous syrup, bột lông kỳ lân"* → **`Bột Đá Mặt Trăng (Moonstone), Si-rô Lê lư (Syrup of Hellebore), Gai nhím, Sừng Kỳ lân`** (thừa si-rô lê lư = ngủ vĩnh viễn).
  2. **`Shrinking Solution`:** Sửa *"rễ cam thảo, củ cải, nước lựu"* → **`Rễ cúc dại (Daisy roots), Sung héo Abyssinia (Shrivelfig), Sâu bướm (Caterpillars), Lách chuột, Nước ép đỉa`** (xanh lục tươi = đạt; vàng = độc!).
  3. **`Skele-Gro`:** Sửa *"Rubens Winikus Caractacus Lufkin"* → sáng chế gốc TK 12 **`Linfred of Stinchcombe`**, hãng thương mại **`Rubens Winikus & Co.`**.
  4. **`Wiggenweld Potion`:** Sửa *"Malodora Grymm"* (đó là mụ Hag của *Beautification Potion*) → **`Leticia Somnolens`** đầu độc công chúa bằng *Draught of Living Death*.
  5. **`Veritaserum`:** Sửa *"Chiết tâm trí thuật (Occlumency)"* → **`Bế quan bí thuật (Occlumency)`** (`Legilimency` mới là Chiết tâm trí thuật).
  6. **`Drink of Despair`:** Sửa lỗi dịch *"Hộp quẹt/Hột quẹt Horcrux"* → **`Mề đay (Locket) của Salazar Slytherin`**.
  7. **`Arresto Momento Duo`:** Sửa lỗi copy nhầm phát âm & mô tả của `Aqua Eructo Duo` → **`ah-REST-oh moh-MEN-toh DOO-oh | Phiên bản mạnh hơn của Arresto Momentum`**; dọn lỗi gõ `bbbb;` ở *Star Grass Salve*.

---

# ĐỢT ĐÓNG GÓI E2 (`03_systems/` · 4 TỆP HOÀN TẤT 100％ FILE 1)

---

### 📄 1/4 · `03_systems/sys_potions_mechanics_a_l.md`

```markdown
---
shard_id: "sys_potions_mechanics_a_l"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["độc dược", "vạc", "Golpalott", "Aeration", "Amortentia", "Beautification", "Cure for Boils", "Draught of Living Death", "Draught of Peace", "Drink of Despair", "Felix Felicis", "Herbicide", "Invisibility", "Laughing Potion", "Tình dược", "Love Potion"]
timeline_locks:
  - "1106: Lập Mr Mulpepper's Apothecary | 1207: Lập Slug & Jiggers | 1407: Quintia McQuoid mất -> Giải Độc dược Các trường"
  - "1991-1992: Giá độc dược lao dốc 80％ tại Hẻm Xéo"
  - "1996-1997: Harry dùng sách Hoàng tử Lai học Golpalott & giành Felix Felicis"
  - "2020 [T3:Q8]: Counter-ingredient & Albus Potter's love potion"
---

# CƠ CHẾ ĐỘC DƯỢC HỌC CHUYÊN SÂU & BÁCH KHOA ĐỘC DƯỢC THÀNH PHẨM (`# · A → L`)

## I. CƠ CHẾ LÕI, VẠC, KỸ THUẬT NẤU & QUY CHẾ PHÁP ĐỊNH
```yaml
potion_mechanics_core:
  wandwork_lock:     "Mọi độc dược BẮT BUỘC có thao tác đũa phép (wandwork) để kích hoạt ma lực -> Muggle/Squib KHÔNG tự nấu được (chỉ ra súp độc). Nhưng Muggle/Squib UỐNG thuốc pha sẵn vẫn chịu tác dụng 100％! [T2] Phù thủy thổ dân Bắc Mỹ có kỹ nghệ độc dược không dùng đũa tinh vi hơn châu Âu TK 14-17."
  cauldrons_speed:   "Thiếc (Pewter, cỡ 2 = 15G): tốc độ 100％ chậm nhất, dễ nóng chảy nếu sai lửa | Đồng thau (Brass = 21G): nhanh +15％ (60p->51p) | Đồng đỏ (Copper = 25G): nhanh +25％ (60p->45p) | Bạc (kháng độc) / Vàng (phô trương) | Tự khuấy (Gaspard Shingleton) | Gấp gọn (Bruno Schmidt dùng đập chết Erkling) | Phô mai (Humphrey Belcher - thất bại). 1994: Percy Weasley soạn chuẩn độ dày đáy vạc do vạc nhập khẩu rò rỉ tăng 3％/năm."
  golpalott_3rd_law: "N.E.W.T. Năm 6 (Libatius Borage): 'Thuốc giải cho hỗn hợp độc pha trộn lớn hơn tổng từng thuốc giải lẻ cộng lại.' Quy trình 3 bước: (1) Dùng Scarpin's Revelaspell tách danh tính từng độc tố -> (2) Tập hợp thuốc giải lẻ -> (3) Tìm 1 'Thành phần Chuyển hóa Giả kim' gắn kết chúng (hoặc mẹo cấp tốc của Hoàng tử Lai: nộp thẳng viên Bezoar!)."
  advanced_boosts:   "1. Aeration (Gawain Robards): thổi hơi vào mặt vạc lúc nấu tăng dược lực | 2. Theo Strongarm: khuấy mạnh chuẩn nhịp + ngủ ngắn trước khi uống tăng hấp thụ | 3. Horace Slughorn: uống lúc bụng rỗng | 4. Luna [WU]: xả lông Kỳ lân dưới thác nước nguồn sạch giảm thời gian ủ | 5. Toad Testing: da cóc hấp thụ trực tiếp chất lỏng nên dùng thử thuốc an toàn | 6. Thay loài tuyệt chủng: Snape thay nọc loài tuyệt chủng bằng chiết xuất Venomous Tentacula + nọc Rồng Peru | 7. Counter-ingredient [T3:Q8]: thành phần đối kháng triệt tiêu nguyên liệu sai ngay trong vạc | 8. Wand-Power Gate: dược bậc cao (Dai Ryusaki) đòi cây đũa tương xứng."
  potency_and_orgs:  "Tình dược quá hạn càng để lâu càng CÔ ĐẶC & MẠNH HƠN (tác dụng chuẩn ~24h tùy cân nặng/độ hấp dẫn). Bảng ký hiệu (Potion Symbols Table - APM): sai 1 ký hiệu = hỏng mẻ. Hiệp hội Độc dược (Potions Association - Bộ Anh, mã nhãn Reg. 00012/345/009-98) & Most Extraordinary Society of Potioneers (Hector Dagworth-Granger). Cửa tiệm: Mr Mulpepper (1106, giảm 80％ 1991-92), Slug & Jiggers (1207), The Apothecary (Bắc Hẻm Xéo), J. Pippin's (1753 Hogsmeade)."
```

## II. BÁCH KHOA ĐỘC DƯỢC THÀNH PHẨM `# · A → L` (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC)
| Tên Độc dược (`EN / VN`) | Độ khó · Màu/Đặc tính | Công dụng, Thành phần, Quy trình & Chính sử |
| :--- | :--- | :--- |
| **`100% Feather Floss` · `Aeration`** | Thú y / Kỹ thuật | Dầu dưỡng lông vũ (kho Newt `[FB]`) · Kỹ thuật thổi khí *Aeration* (Gawain Robards). |
| **`Ageing Potion`** *(Lão hóa)* | Trung–Cao | Già tạm theo liều (1 giọt = vài tháng). TP: Chuối, lách sa giông. Bị **Age Line** Dumbledore đánh bật mọc râu trắng (Fred/George/Lee 1994). |
| **`Albus Potter's Love Potion`** `[Q8]` | Học đường | Tình dược Albus nấu hỏng làm nổ vạc năm đầu (`Cursed Child`). |
| **`Alihotsy Draught`** | Trung bình | Cười cuồng không kiểm soát (TP: lá *Alihotsy*; giải bằng mật *Glumbumble*). |
| **`Altheda's Potion`** `[Beedle]` | Thảo mộc | Hỗn hợp vườn *Nguồn Suối Vạn Hạnh* chữa khỏi bệnh nan y cho Asha. |
| **`Amortentia`** *(Tình dược tối cao)* | Nâng cao · Ánh xà cừ, khói xoắn ốc | Tình dược mạnh nhất: tạo **si mê/ám ảnh**, KHÔNG tạo tình yêu thật; mùi đổi theo điều người ngửi thích nhất. TP: Bột ngọc trai, trứng *Ashwinder* đông, cánh tiên, cánh hoa hồng, bạc hà. |
| **`Angel's Trumpet Draught`** | Nâng cao · Tím đen | Kịch độc liệt thần kinh/tử vong (TP: *Angel's Trumpet*, đeo găng da rồng). |
| **`Animagus Potion`** | Nâng cao · Đỏ máu | Nghi lễ Hóa thú: lá *Mandrake* ngậm trọn 1 tháng trăng tròn + 1 sợi tóc + 1 thìa bạc sương mai 7 ngày chưa chạm nắng/người + 1 nhộng *Death's-head Hawk Moth*; sáng–tối đọc *`Amato Animo Animato Animagus`*, uống đúng khi có **bão sét**. Lỗi = lai nửa người nửa thú vĩnh viễn! |
| **`Anti-jinx Varnish`** | Chế tác | Vecni phủ cán chổi kháng bùa ác (dùng trên *Cleansweep Eleven* 1995). |
| **`Anti-Paralysis Potion`** | Trung bình · Lam ngọc | Giải tê liệt thể xác (TP: *Mandrake* hầm, bột sừng Kỳ lân; `1G 3S` tại Mulpepper). |
| **`Antidotes` (Nhóm Giải độc)** | Cơ bản → Cao | • **`Common Poisons`** *(Lục; Cơ bản)*: Bezoar giã, Standard Ingredient, quả tầm gửi, sừng Kỳ lân, Honeywater (8G 14S -> 2G 6S).<br>• **`Uncommon Poisons`** *(Vàng nghệ; Trung)*: Mai Chizpurfle, hạt Fire Seed, sừng Graphorn, ngòi Billywig.<br>• **`to Veritaserum`** *(Không màu; Cao)*: Uống phòng trước (Slughorn luôn mang theo).<br>• **`to Billywig Stings / Butterbeer / Garish Pink Blended Poison / Nagini's Venom / Mysterious Malady`**: Giải đặc hiệu từng độc tố. |
| **`Armadillo Bile Mixture`** | Trung · Xanh rực bốc khói | Ăn mòn cổ vật/bẫy (TP: Mật tatu, cánh dơi, nọc Acromantula). |
| **`Babbling Beverage`** | Trung · Vàng chanh sủi | Buộc nói nhảm liên hồi (TP: *Alihotsy*, rễ gừng; khắc chế niệm chú có lời). |
| **`Baneberry Potion`** | Cao · Đỏ thẫm | Kịch độc ngưng tim (TP: quả *Baneberry*, *Poison ivy*). |
| **`Baruffio's Brain Elixir`** | Trung · Vàng mật | Quảng bá kích não (TP: trứng *Runespoor*, não ếch); *Gethsemane Prickle* xác nhận vô hiệu/nguy hiểm nếu nấu sai; *Harold Dingle* bán đồ giả bằng phân cú/Doxy năm 1996. |
| **`Beak Balm` · `Blight-B-Gone` · `Borgin's Curio` · `Bountiful Brew`** | Mở rộng | Mỡ dưỡng mỏ thú (Newt `[FB]`) · Diệt nấm cây trái phép `[HM]` · Cổ vật đóng chai Hẻm Xoay `[MA]` · Tăng thu thập `[WU]`. |
| **`Beautification Potion`** | Trung · Đổi sắc óng ánh | Đẹp lộng lẫy tạm thời; đuổi được *Red Cap* (sợ đẹp!). Sáng chế: *Zygmunt Budge* (TK 16) & *Sacharissa Tugwood*. TP: 3 cánh tiên, sương sớm, 7 cánh hồng, *Lady's Mantle*, lông Kỳ lân, gừng, da *Boomslang*. **Nấu sai -> nói tiếng *Pig Latin*!** |
| **`Befuddlement Draught`** | Cao · Hơi xanh lơ | Nóng nảy, bối rối, liều lĩnh (TP: *Scurvy grass, Lovage, Sneezewort*; Năm 5 O.W.L.). |
| **`Beguiling Bubbles` · `Calamity Lotion` · `Cupid Crystals` · `Heartbreak Teardrops` · `Kissing Concoction` · `Love is Blind Eye Serum` · `Twilight Moonbeams`** | Trung · Hồng rực / Pha lê | Dòng Tình dược thương mại **`WonderWitch`** của Fred & George (93 Hẻm Xéo, ngụy trang chai nước hoa/thuốc ho lách Filch). Hộp Vạc Sô-cô-la Romilda tẩm loại này quá hạn -> mạnh dữ dội lên Ron (01/03/1997). |
| **`Black Fire` / `Fire Protection Potion`** | Trung · Lam nhạt lạnh | Đi xuyên lửa đen/lửa phép (TP: *Bursting mushroom, Wartcap powder*; câu đố 7 chai của Snape 1992). |
| **`Blemish Blitzer` (Tolipan)** | Cơ bản · Đồng | Trị mụn trứng cá (TP: mủ *Bubotuber* pha loãng, bột móng rồng; *Sacharissa Tugwood*). |
| **`Blood-Replenishing Potion`** | Trung · Đỏ sậm mùi sắt | Bù máu mất cấp tốc (TP: nước ép lựu, gan rồng; cứu Arthur Weasley 1995 & thương binh). |
| **`Bloodroot Poison`** | Trung · Tím đen | Kịch độc chống đông máu/hoại tử (TP: rễ *Bloodroot*). |
| **`Bruise Removal Paste` vs `Bruisewort Balm` vs `Butterfly Weed Balm`** | Cơ bản | *Paste* (Vàng — Fred & George, mủ Bubotuber + Lobelia: xóa mắt gấu trúc của Hermione 1996) · *Bruisewort Balm* (Xanh lam) · *Butterfly Weed* (giảm sưng cơ). |
| **`Bulgeye Potion`** | Trung · Tím hôi | Phồng sưng mắt tạm thời (TP: mắt lươn, mắt bọ cứng). |
| **`Bundimun Pomade` & `Secretion`** | Cơ bản–Trung | Sáp giữ nếp tóc & dịch tẩy rửa (pha loãng 1:100 khử axit; nguyên chất ăn mòn nhà). |
| **`Burn-Healing Paste`** | Cơ bản · Cam sáng mát | Chữa bỏng lửa/lửa rồng (TP: nha đam, *Dittany*; Vòng 1 Tam Pháp Thuật 1994). |
| **`Burning Bitterroot Balm` · `Calming Draught`** | Trung | *Balm* (nâu, dầu rễ đắng xoa khớp) · *Calming Draught* (tím oải hương, oải hương + bạc hà: dịu sốc tâm lý bệnh thất). |
| **`Calamity Potion` · `Carmen's Solution` · `Chrysopoeia Reversing` · `Cole's Concoctions` · `Crup Sleeping Draught`** | Mở rộng | Thuốc Prickle `[WU]` · Chữa bí ngô thối 8h `[HM]` · Đảo ngược hóa vàng · 8 bình Astrid Cole `[MA]` · Thuốc ngủ chó *Crup* (Newt `[FB2]`). |
| **`Caxambu Style Borborygmus` · `Cheese-Based` · `Chelidonium Miniscula`** | Trung | Sôi bụng ầm ĩ kiểu Brazil (*Pungous Onion*) · Dược nền phô mai · Hoàng liên dịu mắt. |
| **`Confidence Boosting` · `Confusing Concoction` · `Contortion` · `Cough Potion`** | Cơ bản–Trung | *Confidence* (cam đỏ) · *Confusing* (*Scurvy grass, Lovage* — thi cuối Năm 3 của Harry!) · *Contortion* (uốn dẻo: *Flitterby*, nước đỉa) · *Cough* (si-rô bạc hà + mật ong). |
| **`Cure for Ague` · `Cure for Boils` · `Cure for Spike Rot`** | Cơ bản | *Ague:* trị sốt rét (lỗi gây chết *Quintia McQuoid* 1407!) · **`Cure for Boils`** *(khói xanh lam; mẻ thuốc đầu Năm 1!)*: tầm ma khô, nanh rắn giã, sên sừng hầm, **gai nhím (NHẤC VẠC KHỎI LỬA TRƯỚC KHI BỎ!)**; bản *Zygmunt Budge* dùng gai cá *Shrake* · *Spike Rot:* trị thối gai cá Shrake `[HM]`. |
| **`Dai Ryusaki's Mind-Enhancing` · `Dawdle Draught`** | Trung–Cao | *Dai Ryusaki* (Hắc ám, lõi nọc Acromantula, đòi đũa mạnh `[HM]`) · **`Dawdle Draught`** *(vàng caramen; kẹo bơ + vỏ ốc mượn hồn)*: làm chậm & nhiễu tín hiệu **`The Trace`**. |
| **`Death Potion` · `Death-Cap Draught`** | Hắc ám · Đen | *Death Potion* (MACUSA 1926 `[FB1]`: rút ký ức đẹp dụ tử tù bước xuống hòa tan) · *Death-Cap* (nấm tử thần phá gan thận). |
| **`Deflating Draught`** | Cơ bản · Xanh sủi | Thuốc giải trực tiếp cho *Swelling Solution* (TP: tinh chất *Gurdyroot*). |
| **`Developing Solution`** | Trung · Bạc | Tráng phim ảnh động phù thủy (TP: bột bạc + *Dittany*; Colin Creevey 1992). |
| **`Dizziness Draught` · `Dogbane` · `Dogbreath` · `Dentifricium`** | Cơ bản–Trung | Chóng mặt (*Alihotsy*, bạc hà) · Bả chó (vô hại với Kneazle) · Phun hơi lửa tím (*Fire Seed*, bạc hà) · Nước súc miệng (ớt đỏ châu Phi). |
| **`Doxycide`** | Trung · Đen hôi | Phun diệt/tê liệt tiên cắn *Doxy* (TP: dịch *Bundimun*, vỏ *Streeler*, *Cowbane*, *Hemlock*; bản Budge thêm *Tormentil*; Grimmauld Place 1995). |
| **`Dr. Pinguis Thinning` · `Dr Ubbly's Oblivious Unction`** | Y tế | Giảm cân (`Rhubarb & Thistle` `[T4]`) · Cao trắng chữa sẹo vết xúc tu **Bộ não Sở Bí Mật** (Ron Weasley 1996). |
| **`Dragon Pox Cure` · `Dragon Poison` · `Dragon Tonic` · `Dragon Dung Fertiliser`** | Y tế/Thú y | *Gorsemoor Cure* (Gunhilda 1556-1639: trị Đậu rồng nhưng người già vẫn có thể tử vong!) · *Poison* (nọc rồng Peru) · *Tonic* (lông cú đại bàng, mụn cóc tím) · *Fertiliser* (phân rồng, não lười, lách chuột). |
| **`Draught of Living Death`** *(Cái chết Lâm sàng)* | N.E.W.T. · Đen → Tím → Trong suốt | Ngủ say như chết (giải bằng *Wiggenweld* / *Wideye*). TP: Nước cốt ngải đắng (*Wormwood*), bột rễ *Asphodel*, hạt *Sopophorous* (**ép phẳng bằng dao bạc**), rễ *Valerian*, não lười, muối biển châu Phi; khuấy 7 xuôi + 1 ngược (mẹo Hoàng tử Lai!). |
| **`Draught of Peace`** *(Hòa bình)* | O.W.L. · Khói bạc | Dịu lo âu cực mạnh (**thừa 1 giọt si-rô lê lư = ngủ vĩnh viễn!**). TP chuẩn: **Bột Đá Mặt Trăng (*Moonstone*), Si-rô Lê lư (*Hellebore*), Gai nhím, Sừng Kỳ lân**. |
| **`Draught of Perception` · `Dreamless Sleep` · `Drowsiness`** | Dễ–Trung | Tăng giác quan `[WU]` · Ngủ sâu tím đậm không ác mộng (*Poppy head*, cỏ ba lá — Pomfrey cho Harry 1995) · Buồn ngủ (*nhục đậu khấu, nữ lang*). |
| **`Drink of Despair` (`Emerald Potion`)** | Cực Hắc ám · Xanh lục phát sáng | Chế bởi **Voldemort** bảo vệ **Mề đay Slytherin** trong hang biển: **không thể `Evanesco`, múc đổ hay chạm tay — bắt buộc uống cạn**; gây đau thiêu đốt, tái hiện nỗi kinh hoàng nhất & khát điên dại (dụ chạm nước đánh thức *Inferi*). |
| **`Edurus` · `Elixir 7` · `Elixir of Life` · `Elixir to Induce Euphoria`** | Dễ → Tối cao | *Edurus* (da hóa đá: trứng Ashwinder, lông Crup `[HL]`) · *Elixir 7* (25％ cồn, tối đa 5 giọt) · *Elixir of Life* (Hòn đá Phù thủy Flamel) · *Euphoria* (vàng chanh; thêm **nhánh bạc hà** khử tác dụng phụ hát/véo mũi — Hoàng tử Lai!). |
| **`Erumpent Potion` · `Essence of Insanity` · `Everklena` · `Everlasting Elixirs` · `Exploding` · `Exstimulo (3 cấp)` · `Extra Strength QWS`** | Đa cấp | *Erumpent:* nổ dữ dội · *Insanity:* tím neon gây điên · *Everklena:* tẩy rửa lừa đảo càng lau càng bẩn (*Erica Stainwright*) · *Everlasting:* tự đầy vĩnh cửu · *Exstimulo* (cấp 1 *Granian* 2h / Strong *Abraxan* 6h / Potent *Unicorn* 8h — 3/4/5 lượt cường hóa bùa!). |
| **`Fairy Spark Dust` · `Fake Protective` · `Fatiguing Infusion` · `Fergus Fungal Budge` · `Fire-Breathing` · `Flesh-Eating Slug Repellent` · `Fluxweed Syrup` · `Focus` · `Forgetfulness` · `Foul Brew` · `Frog Parts` · `Fungiface`** | Đa cấp | *Fake Protective:* thuốc dỏm 1996 · *Fergus:* trị nấm chân · *Focus:* giảm hồi chiêu bùa `[HL]` · *Forgetfulness:* xóa trí ngắn hạn (*Lethe, Valerian, Mistletoe* — thi cuối Năm 1!) · *Fungiface:* nổi nấm mặt. |
| **`Felix Felicis`** *(Phúc Lạc Dược)* | N.E.W.T. · Vàng ròng sủi nhảy | May mắn hoàn hảo theo liều uống (**ủ 6 tháng**; nấu sai = kịch độc; lạm dụng = hoang tưởng/ngộ độc; cấm dùng thi cử/thể thao/bầu cử). Sáng chế: *Zygmunt Budge*. TP: Trứng *Ashwinder*, củ *Squill*, xúc tu *Murtlap*, *Thyme*, vỏ trứng *Occamy*, bột *Rue*. |
| **`Garrotting Gas` · `Gentleman's Paste` · `Germinating` · `Girding` · `Grand Pepperup` · `Grand Wiggenweld` · `Gregory's Unctuous Unction` · `Growth`** | Đa cấp | *Garrotting Gas:* khí không màu gây nghẹt thở · *Girding:* tăng sức bền lâu (*Griffin claw, cánh tiên, cá ngựa bay*) · *Gregory's:* khiến nạn nhân tin kẻ đưa thuốc là bạn thân nhất. |
| **`Hair-Dyeing` · `Hair-Raising` · `Hair-Regrowth` · `Hate Potion` · `Healing Potion`** | Cơ bản–Cao | *Hair-Raising:* dựng tóc (đuôi chuột, gai nhím) · *Hair-Regrowth:* mọc lại tóc · *Hate Potion:* phơi bày hết thói xấu đối phương (đối nghịch Tình dược) · *Healing:* đỏ máu (ngải đắng, phục hồi vật lý nhẹ). |
| **`Herbicide Potion`** | Cơ bản · Xanh hăng | Diệt thực vật; cực độc với người. TP: 4 gai cá sư tử, 2 Standard Ingredient, 2 nước ép Horklump, 2 dịch Flobberworm (ủ 60p/51p/45p tùy vạc; đun 10s, thả Flobberworm khi còn trên lửa, khuấy 4 vòng xuôi). |
| **`Hiccoughing Solution` · `Hoof Healer` · `Horned Slugs Mixture` · `Weightless (Winifred Haywood)` · `Ink-Shroud`** | Đa cấp | *Hiccoughing:* nấc cụt (Draco nấu Năm 6) · *Hoof Healer:* mỡ chữa móng thú (Newt) · *Weightless:* không trọng lượng + cầu vồng (gừng, trứng Ashwinder đông, ngọc trai) · *Ink-Shroud:* đen mực `[HL]`. |
| **`Invigoration Draught` · `Invisibility Potion`** | O.W.L.–Cao | *Invigoration:* tăng lực (Năm 5 — Snape đập vỡ lọ Harry cho 0đ!) · *Invisibility:* xám bạc sủi bọt, tàng hình ngắn hạn (TP `[HL]`: 1 mũ *Leaping Toadstool*, 1 *Knotgrass*, 1 *Troll Bogeys* — 1 phút; bản cổ: *Tincture of Demiguise*). |
| **`Jarvey Calming` · `Jawbind` · `Laughing Potion` · `Laxative` · `Leah Lee's Fertiliser` · `Legilimency` · `Love-a-Lot` · `Love Potion Antidote` · `Lowdour`** | Đa cấp | *Jawbind* (xanh lam, khóa hàm không niệm chú được — *Moste Potente*) · **`Laughing Potion`** *(Zygmunt Budge — khắc chế Banshee!)*: 7 TP gồm nước suối, lá Alihotsy (khuấy cực chậm!), cánh Billywig, **đúng 3 gai Knarl**, lông Puffskein, cải ngựa & **3 cấp độ tiếng cười thật của người nấu** (lỗi = cuồng loạn/trầm cảm!) · *Love Potion Antidote* (trong suốt: cành Wiggentree, dầu thầu dầu, Gurdyroot — Slughorn giải cho Ron 01/03/1997) · *Lowdour:* thanh lăn khử mùi (địa y, nụ Mandrake, nha đam). |
```

---

### 📄 2/4 · `03_systems/sys_potions_m_z.md`

```markdown
---
shard_id: "sys_potions_m_z"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Mandrake Draught", "Memory Potion", "Murtlap Essence", "Oculus", "Pepperup", "Polyjuice", "Đa Quả Dịch", "Potion of All Potential", "Regeneration", "Shrinking Solution", "Skele-Gro", "Sleekeazy", "Swelling Solution", "Veritaserum", "Wiggenweld", "Wolfsbane", "Bả Sói"]
timeline_locks:
  - "1992-12-25: Bộ ba dùng Polyjuice (Hermione lỗi lông mèo) | 1993-05: Mandrake Draught giải 6 nạn nhân hóa đá"
  - "1995-06-24: Regeneration Potion hồi sinh Voldemort tại Little Hangleton"
  - "2020 [T3:Q8]: Delphini, Albus & Scorpius dùng Polyjuice đột nhập Bộ Pháp thuật"
---

# BÁCH KHOA ĐỘC DƯỢC THÀNH PHẨM (`M → Z`) & CHUYÊN KHẢO `POLYJUICE POTION`

## I. CHUYÊN KHẢO CỰC ĐẠI: `POLYJUICE POTION` (ĐA QUẢ DỊCH)
```yaml
polyjuice_potion_master_spec:
  source_book: "Moste Potente Potions (Phineas Bourne — Khu Vực Cấm); độ khó > O.W.L., ngang N.E.W.T. cao cấp; tổng thời gian chuẩn bị & ủ ~1 THÁNG."
  ingredients_7: "Lacewing flies (hầm nhừ 21 ngày) | 4 con Đỉa (Leeches) | 3 phần Fluxweed (BẮT BUỘC hái đêm Trăng Tròn!) | 2 bó Knotgrass | 1 phần bột Sừng Bicorn | 3 phần Da rắn Boomslang xé nhỏ | 1 mẫu cơ thể người còn sống (thường là 1 sợi tóc)."
  brew_steps_4:
    P1_S1: "3 Fluxweed + 2 Knotgrass -> khuấy 4 vòng xuôi -> vẫy đũa -> ủ 80p (Thiếc) / 68p (Đồng thau) / 60p (Đồng đỏ)."
    P1_S2: "4 Đỉa + 2 phần bột nhão Lacewing flies -> lửa nhỏ 30s -> vẫy đũa."
    P2_S1: "3 Da Boomslang + 1 bột siêu mịn Sừng Bicorn -> lửa lớn 20s -> vẫy đũa -> ủ 24h (Thiếc) / 20h24p (Đồng thau) / 18h (Đồng đỏ)."
    P2_S2: "Thêm 1 muỗng Lacewing -> khuấy 3 vòng ngược -> chia riêng cốc nếu nhiều mục tiêu -> thả tóc -> vẫy đũa."
  hard_biological_laws_8:
    1_Duration:       "10 phút -> tối đa 12 giờ tùy tay nghề/liều (chuẩn phổ biến: 1 giờ — Crouch Jr. phải uống mỗi giờ suốt 10 tháng)."
    2_Essence_Mirror: "Trước khi thả tóc: sệt như bùn tối. Sau thả tóc: đổi màu & mùi phản chiếu TÂM HỒN (Harry = vàng trong dễ uống | Goyle = kaki vị bắp cải hầm | Crabbe = nâu đục vị rỉ mũi | Lông mèo lỗi = vàng ốm yếu)."
    3_Human_Only:     "Đổi được tuổi, giới tính, sắc tộc — TUYỆT ĐỐI CẤM ĐỔI LOÀI/PHI NHÂN! Lông thú gây biến dạng kẹt vĩnh viễn không tự hết (Hermione 1992); không hóa thành Hagrid (nửa Khổng lồ); Fleur (1/4 Veela = 3/4 người) vẫn uống hóa Harry được."
    4_Living_Host:    "BẮT BUỘC lấy mẫu từ người CÒN SỐNG (lý do Crouch Jr. giữ sống Moody trong rương suốt 10 tháng!)."
    5_Physical_Sync:  "Sao chép y nguyên thương tật & cận thị hiện tại (cụt chân/mất mắt của Moody; cận thị của Harry)."
    6_Voice_Change:   "[T1:Sách gốc] ĐỔI LUÔN GIỌNG NÓI 100％ giống mục tiêu ([T4:Phim] giữ giọng gốc diễn viên để khán giả dễ theo dõi)."
    7_No_Mind_Copy:   "KHÔNG chuyển ký ức, thói quen, kỹ năng hay lòng trung thành đũa phép."
    8_Counters:       "Bản đồ Đạo tặc hiện tên khai sinh thật | Mắt Moody nhìn xuyên qua | Thác Nước Kẻ Trộm (Gringotts) rửa trôi tức thì!"
  canonical_uses_10:  "1927 Newt->Theseus [FB2] | ~1982 Bà Crouch<->Crouch Jr. | 1992 Harry->Goyle, Ron->Crabbe | 1994-95 Crouch Jr.->Moody | 1996-97 Crabbe/Goyle->2 bé gái | 07/1997 6 người->Harry | 08/1997 Harry->Barny | 09/1997 Bộ ba->Runcorn/Cattermole/Hopkirk | 05/1998 Hermione->Bellatrix | 2020 [T3:Q8] Albus->Ron, Scorpius->Harry, Delphini->Hermione (lưu ý Q8 nấu nhanh trong 1 buổi chiều -> có thể RP là dịch nền đã ủ sẵn!)."
```

## II. BÁCH KHOA ĐỘC DƯỢC THÀNH PHẨM `M → Z` (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC)
| Tên Độc dược (`EN / VN`) | Độ khó · Màu/Đặc tính | Công dụng, Thành phần, Quy trình & Chính sử |
| :--- | :--- | :--- |
| **`Madame Glossy's` · `Magi-Me-More` · `Malevolent Mixture` · `Manegro` · `Max Turbo Farts`** | Gia dụng / Lẻ | Nước bóng bạc & tự đánh giày · Viên hồi ma lực tuổi già · Độc Hắc ám · Mọc tóc cấp tốc · Trung tiện liên hồi. |
| **`Mandrake Restorative Draught`** | Cao (Potions Master) | Giải biến hình, lời nguyền & **duy nhất giải Hóa đá do mắt gián tiếp Basilisk** (kể cả bóng ma qua phun sương!). TP: **Mandrake trưởng thành hầm kỹ** (đợi trọn ~1 năm học chín!). |
| **`Maxima Potion`** `[HL]` | Trung · 30 giây | Khuếch đại sát thương bùa; nâng cao đập vỡ khiên *Protego*. TP: 1 *Leech Juice* + 1 *Spider Fang* (công thức 500G tại *J. Pippin's*). |
| **`Memory Potion`** | N.E.W.T. · Vàng kim · 2p15s | Tăng trí nhớ/nhận thức (đối nghịch *Forgetfulness*; cấm tuyệt đối trong phòng thi -> đuổi học!). TP: Lông *Jobberknoll*, *Mandrake* hầm, *Sage*, *Galanthus*, *Alihotsy*, *Peppermint*, mắt lươn. |
| **`Mixture of Powdered Silver & Dittany`** | Cấp cứu | Đắp lên **vết cắn Người sói** để cầm máu giữ mạng — **KHÔNG chữa khỏi *Lycanthropy*** (đạn bạc KHÔNG giết Người sói!). |
| **`Moonlight-Oil` · `Moonseed Poison` · `Mopsus` · `Mouth Itching Antidote` · `Mrs. Norris's Calming` · `Muffling Draught` · `Mundungus's Potion`** | Đa cấp | Dầu ánh trăng `[HL]` · Độc *Moonseed* · Tạm ban năng lực Tiên tri & tâm lực · Giải ngứa miệng · An thần mèo · Làm câm/tắt âm vật thể · Dược tâm trí Mundungus. |
| **`Mrs. Skower's Mess Remover`** | Gia dụng | Tẩy bẩn vạn năng (lõi: dịch *Bundimun* pha loãng — không tẩy nổi dòng chữ máu Phòng chứa 1992). |
| **`Murtlap Essence`** *(+ Bite Pills)* | Sơ cứu · Vàng | Xúc tu *Murtlap* ngâm giấm lọc ép: dịu đau rát & lành vết cắt (cứu tay Harry & Lee sau bút máu Umbridge 1995; sửa tác dụng phụ mụn mông của *Fever Fudge*!). |
| **`Narglecide` · `Noxious Potion` · `Occamy Egg Yolk Shampoo`** | Lẻ | Trừ *Nargles* · Độc tỏa khói xanh lục dày · Dầu gội dự tính của Lockhart (quá nguy hiểm để sản xuất). |
| **`Oculus Potion`** | Trung–Cao · Cam đậm | Khôi phục thị lực & **thuốc giải trực tiếp `Conjunctivitis Curse`**. TP: Bột sừng Kỳ lân, Nước kết tinh, Mandrake hầm, Ngải đắng (chuỗi màu: Lục → Tím → Đỏ → Vàng → Ngọc lam → Hồng → Cam). |
| **`Panacea`** | Luyện kim cổ | *Sal Ammoniac, Salpeter, Salt, Vinegar, Sulphur Vive (+ Urine)* — lưu ý luật HP không có thuốc chữa bách bệnh Hắc ám tuyệt đối. |
| **`Pepperup Potion`** *(+ Elixir 46％ cồn)* | Trung · Đỏ tươi | Chữa cảm cúm & làm ấm tức thì; **tác dụng phụ: khói phụt từ hai tai nhiều giờ**. TP: Sừng *Bicorn*, rễ *Mandrake*, *Impatiens* (sáng chế gốc: *Linfred of Stinchcombe* TK 12; chuẩn hóa: *Glover Hipworth* TK 18). |
| **`Perpetual Cloud` · `Pig Latin Antidote` · `Piquant Toothpaste` · `Potio Nimbus` · `Poultices`** | Đa cấp | Mây vĩnh cửu (*Leana* thêm thủy ngân hỏng nhà `[HL]`) · Giải lỗi *Beautification* · Kem đánh răng ớt châu Phi · Ống nghiệm mây của Snape · Thuốc đắp cắn Murtlap/mụn cóc. |
| **`Pompion Potion`** | Cơ bản–Trung · Cam | Biến đầu thành quả bí ngô (~10p+). TP: Bướm *Flitterby*, *Bouncing Bulb*, *Foxglove* (chuỗi màu: Lục → Đỏ → Cam). |
| **`Potion of All Potential`** | Tối hiếm (*Book of Potions*) | Đánh thức tiềm năng tối đa; chỉ nấu trong **Chiếc Vạc Vàng** lúc uống *Felix Felicis*. TP 4 thảo dược cực hiếm: *Pritcher's Porritch, Witch's Ganglion, Niffler's Fancy, Thaumatagoria* (thả mọi thứ tự!). |
| **`Quodpot Solution`** | Thể thao Mỹ | Đổ trong vạc 2 đầu sân **Quodpot** để **hãm nổ trái bóng *Quod*** (ghi 1 điểm). |
| **`Rano` · `Rat Spleen Mixture` · `Rat Tonic` (+ Superlative) · `Rejuicing` & `Regerminating`** | Đa cấp | *Rano* ("buổi sáng" tiếng Ba Lan) · *Rat Spleen:* lách chuột + lông Kneazle · *Rat Tonic:* thuốc bổ chuột xanh trong **chai đỏ** (Hẻm Xéo 1993 cho Scabbers) · *Rejuicing* (đỏ, 6 giọt) + *Regerminating* (xanh, 3 giọt — *Tilden Toots*) hồi sinh cây chết khô! |
| **`Regeneration Potion`** | Cực Hắc ám · Đỏ → Lửa vàng | Tái sinh thân xác hoàn chỉnh từ thể phi xác: **Xương cha (vô tình) + Thịt đầy tớ (tự nguyện) + Máu kẻ thù (cưỡng ép)** (24/06/1995 hồi sinh Voldemort). |
| **`Relieviate` · `Retching Wrap` · `Smother Smoke`** `[HM]` | N.E.W.T. 1990-91 | Kịch độc · Gây nôn khan liên hồi · Khói ngạt thở. |
| **`Replenishing` · `Restoration` (+ No.2/3) · `Revive` · `Rogue Alchemist's Fake Panacea`** | Trung | Hồi ma lực · Hoàn nguyên biến hình/lời nguyền nhẹ (*nước mắt Phượng hoàng loãng, Dittany, Graphorn*) · Đánh thức người ngất (gừng, bạc hà cay) · Thần dược giả lừa tiền. |
| **`Rudimentary Body Potion`** | Cực Hắc ám · Xanh đen | Nuôi dưỡng linh hồn vô xác trong thân hài nhi tạm (TP: **Máu Kỳ lân + Nọc Nagini**; Voldemort 1994). |
| **`Scale Sap` · `Scintillation Solution` · `Screaming` · `Screaming Snakes Hair` · `Singing Potion` · `Spray Céleste`** | Đa cấp | Dưỡng vảy thú (Newt) · Đánh bóng kim loại (Filch) · La hét không dừng · Tóc hóa rắn gào · Hát khi mở nút (*Xiana Bakri* 1920s) · Xịt mắt Paris (*Place Cachée*). |
| **`Shrinking Solution`** *(Thuốc Co rút)* | Trung · **Xanh lục acid** | Thu nhỏ cơ thể (**vàng = hóa độc!** — vụ Neville & cóc Trevor Năm 3). TP chuẩn: **Rễ cúc dại băm (*Daisy*), Sung héo Abyssinia (*Shrivelfig*), Sâu bướm (*Caterpillars*), 1 Lách chuột, Nước ép đỉa** *(đã sửa sạch lỗi gốc!)*. |
| **`Skele-Gro`** *(Thuốc mọc xương)* | Cao · Vàng xám hôi rát | Mọc lại xương biến mất/gãy nát suốt 1 đêm cực đau rát (Harry 1992 mọc 33 xương tay). Sáng chế gốc TK 12: **Linfred of Stinchcombe**; hãng sản xuất: **Rubens Winikus & Co.** *(sửa lỗi ghép tên!)*. TP: bột sừng Graphorn, bọ Scarab, cá nóc, Comfrey, bột xương. |
| **`Sleekeazy's Hair Potion`** | Mỹ phẩm · Vàng kim | Ép mượt tóc bù xù (Hermione dùng Dạ vũ 1994); sáng chế năm **1926** bởi **Fleamont Potter** (nhân 4 gia sản nhà Potter!). |
| **`Sleeping Draught` · `Snuffling` · `Solution 078 / 125` · `Star Grass Salve` · `Stamina` · `Strength` · `Strengthening` · `Strong Exstimulo/Invigoration` · `Stupid Potion`** | Dễ–Cao | *Sleeping:* không mùi vị (Hermione tẩm bánh cho Crabbe/Goyle 1992) · *Star Grass Salve:* mỡ xanh trị rách da · *Strengthening:* đỏ tía (*Griffin claw*, Năm 5) · *Stupid:* dãi Troll làm ngu. |
| **`Swelling Solution`** *(Thuốc sưng phù)* | Dễ · Vàng chanh sủi | Sưng phồng bộ phận chạm vào (TP: mắt cá nóc, gai nhím; Harry ném pháo vào vạc Goyle 1992; giải bằng *Deflating Draught*). |
| **`Ten-Second Pimple Vanisher`** | Mỹ phẩm · Kem hồng | Xóa sạch mụn trong 10 giây (Fred & George, 93 Hẻm Xéo 1996). |
| **`Thick Golden Potion`** | Bậc thầy · Vàng kim đặc | **Severus Snape** pha hè 1996 cô lập lời nguyền Nhẫn Gaunt vào bàn tay phải cụ Dumbledore, kéo dài sự sống ~1 năm. |
| **`Thunderbrew` · `Tonic for Trace Detection` · `Truth Serum` · `Undetectable Poisons` · `Venomous Tentacula Juice`** | Trung–Cao | *Thunderbrew:* vòng sét tự đánh quanh người (*Thunderbird* `[HL]`) · *Trace Detection:* dò vết phép · *Truth Serum:* bản yếu hơn *Veritaserum* · *Undetectable Poisons:* không màu/mùi/vị (rượu mật ong 1997). |
| **`Veritaserum`** *(Chân Dược)* | Bậc thầy · Trong suốt 0 mùi vị | Ép khai 100％ sự thật (ủ **1 chu kỳ trăng tròn / 28 ngày**, 3 giọt là đủ; TP: lông *Jobberknoll*, nước suối thiêng). **Khắc chế:** **`Antidote to Veritaserum`**, **`Bế quan bí thuật (Occlumency)`** *(sửa từ "Chiết tâm trí"!)*, hoặc nạn nhân tin lời giả do `False Memory`! |
| **`Vitamix` · `Volubilis` · `Weakness` · `Weedosoros` · `Wideye` · `Wisdom Potion`** | Dễ–Cao | *Volubilis:* đổi giọng nói (*Jobberknoll*, mật ong) · *Weedosoros:* kịch độc cấm · *Wideye:* đỏ rực thức tỉnh, giải *Draught of Living Death* (mắt cá nóc, gai nhím, Aconite, Honeywater) · *Wisdom:* xanh lá khai trí. |
| **`Wiggenweld Potion`** *(Thần dược Hồi sinh)* | Trung · Xanh ngọc | Chữa vết rách da & đánh thức khỏi *Draught of Living Death* (truyện hoàng tử hôn cứu công chúa bị **`Leticia Somnolens`** đầu độc — sửa từ *Malodora Grymm*!). TP: Dịch *Horklump*, *Flobberworm mucus*, vỏ *Wiggentree*, máu *Salamander*, *Dittany/Yarrow* `[HL]`. |
| **`Wit-Sharpening` · `Wound-Cleaning` · `Xeep's Luscious Locks`** | Dễ–Trung | *Wit-Sharpening:* tím oải hương (mật tatu, bọ hung, gừng — Năm 4) · *Wound-Cleaning:* vàng sát trùng vết thương · *Xeep's:* mượt tóc phạm pháp nghi gây mất trí (cần *Counter-serum* `[HM]`). |
| **`Wolfsbane Potion`** *(Bả Sói Dược)* | Bậc thầy · Xanh lam cực đắng | Sáng chế: **Damocles Belby** (Huân chương Merlin). Uống đều 1 tuần trước trăng tròn giúp **Người sói giữ nguyên lý trí con người** (nằm cuộn yên ngủ); **TUYỆT ĐỐI CẤM thêm đường/chất ngọt kẻo hủy sạch dược lực**! TP chính: *Aconite* (Wolfsbane), bột bạc. |
```

---

### 📄 3/4 · `03_systems/sys_counter_spells_enchanting.md`

```markdown
---
shard_id: "sys_counter_spells_enchanting"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["sáng tạo bùa", "Ủy ban Bùa chú Thử nghiệm", "7 nhánh phép", "phản chú", "Counter-spell", "Untransfiguration", "phù phép", "Fidelius", "Unbreakable Vow", "Phép không lời", "không đũa", "đấu tay đôi", "Perfect Cast"]
timeline_locks:
  - "TK 16-17: Balfour Blane lập Ủy ban Bùa chú Thử nghiệm (Committee on Experimental Charms)"
  - "1717: Cấm 3 Lời nguyền Không thể Tha thứ (Avada Kedavra, Crucio, Imperio)"
  - "1970s: Severus Snape (Hoàng tử Lai) sáng tạo Sectumsempra, Levicorpus, Liberacorpus, Muffliato, Langlock"
---

# QUY CHẾ SÁNG TẠO PHÉP, 7 NHÁNH PHÁP THUẬT, MA TRẬN PHẢN CHÚ & PHÙ PHÉP ĐỒ VẬT

## I. QUY CHẾ SÁNG TẠO BÙA CHÚ & ĐỘC DƯỢC MỚI (`SPELL & POTION CREATION`)
```yaml
spell_and_potion_invention:
  mechanism:  "Sáng tạo bùa chú đòi hỏi kết nối chính xác: Ý chí (Intent) + Ngữ âm/Cổ ngữ (Incantation) + Quỹ đạo đũa (Wand Movement) + định luật nền Số học (Arithmancy) / Lý thuyết Phép thuật."
  lethal_risk: "Sai lệch nhỏ gây nổ phản phệ không thể đảo ngược — bà Pandora Lovegood (mẹ Luna) tử vong ngay trước mặt con gái 9t khi bùa thử nghiệm phản phệ."
  famous_creators: "Severus Snape (Sectumsempra, Levicorpus, Liberacorpus, Muffliato, Langlock, Toenail-growing Hex; cải tiến Draught of Living Death & Euphoria) | Miranda Goshawk (Bat-Bogey Hex) | Felix Summerbee (Cheering) | Elliot Smethwyck (1820 Cushioning) | Daisy Pennifold (1711 Arresto Momentum) | Urquhart Rackharrow (Entrail-Expelling) | Voldemort (Unsupported Flight) | Hermione (Protean Galleons & lời nguyền SNEAK) | Damocles Belby (Wolfsbane) | Fleamont Potter (Sleekeazy) | Zygmunt Budge | Fred & George Weasley."
  oversight:  "Ủy ban Bùa chú Thử nghiệm (Committee on Experimental Charms — Balfour Blane lập; thành viên Gilbert Wimple bị mọc sừng!) & Văn phòng Bằng sáng chế Ngớ ngẩn (Tầng 7 Bộ). Ràng buộc: không vi phạm Đạo luật Bảo mật 1692, Luật Chống lạm dụng đồ Muggle, Lệnh Cấm Phối giống 1965, Hàng cấm Loại A & 3 Lời nguyền Cấm 1717."
```

## II. 7 NHÁNH PHÉP THUẬT, PHÙ PHÉP ĐỒ VẬT & KỸ THUẬT CAO CẤP
```yaml
seven_branches_and_techniques:
  branches_7: "1. Biến hình (Transfiguration: Transformation / Vanishment / Conjuration / Untransfiguration; Định luật Gamp 1/5 = Food) | 2. Bùa chú (Charms: thêm thuộc tính/hành vi mà không đổi bản chất vật) | 3. Chú phá nhẹ (Jinx) | 4. Bùa ác trung bình (Hex) | 5. Lời nguyền nặng (Curse — đỉnh: 3 Unforgivables) | 6. Phản chú (Counter-spell) | 7. Phép Chữa trị (Healing: không mọc lại bộ phận bị cắt bởi lời nguyền Hắc ám như tai George & không hồi sinh người chết)."
  enchantments: "Khắc Cổ ngữ Runes (duy trì vĩnh viễn) | Capacious Extremis (mở rộng không gian — Bộ kiểm soát chặt) | Protean Charm (đồng bộ vật chủ & bản sao: xu D.A., Dấu hiệu Hắc ám) | Fidelius Charm (giấu bí mật vào linh hồn 1 Secret-Keeper sống) | Unbreakable Vow (3 bên, phá thề = chết ngay) | Permanent Sticking Charm | Homonculous Charm (Bản đồ Đạo tặc) | Unplottable | Anti-Cheating | Repello Muggletum | Caterwauling."
  advanced_casting:
    Nonverbal:     "Bắt buộc từ Năm 6; lợi thế 1 nhịp trong đấu tay đôi nhưng sát thương yếu hơn bản đọc tiếng nếu chưa thuần thục (lời nguyền tím của Dolohov bắn Hermione 1996)."
    Wandless:      "Cực khó (trừ ma thuật bột phát <11t, bậc thầy như Dumbledore/Voldemort, học sinh Uagadou châu Phi & ca đặc biệt Harry gọi 'Lumos!' sáng cây đũa rơi dưới đất 02/08/1995). Gia tinh/Yêu tinh có phép riêng không đũa."
    Duelling_Meta: "Signature Spell (bùa tủ: Harry=Expelliarmus, Snape=Sectumsempra) | Perfect Cast [T6:Game]: tụ quá ngưỡng gây nổ phản phệ nhẹ | Tổ chức: British Wizard Duelling Association, Ministry Duellist Certification, Defence Cup, Dunstable & Toothill Tournaments; kỹ thuật Broom Casting [HL]."
```

## III. MA TRẬN PHẢN CHÚ CHUẨN (`COUNTER-SPELLS & UNTRANSFIGURATIONS`)
| Nhóm Phản chú | Cặp Phản chú ↔ Bùa bị khắc chế (Chuẩn Wiki + Sách gốc) |
| :--- | :--- |
| **Phản chú Diện rộng** *(Undifferentiated)* | `Finite Incantatem` (quét khu vực) · `Finite` (đơn mục tiêu) · `Meteolojinx Recanto` (giải thời tiết phép) · `Surgito` (giải bùa mê `[FB2]`) · `Offero` (trả nguyên tố về trạng thái cũ) · `Reverte` (hoàn vị trí ↔ `Circumrota`) · `Vipera Evanesca` (`[T4]` hủy rắn `Serpensortia`). |
| **Phản nguyền** *(Counter-curses/jinxes)* | `Liberacorpus` ↔ `Levicorpus` · `Vulnera Sanentur` *(hát 3 lần)* ↔ `Sectumsempra` · `Emancipare` ↔ `Fulgari` / `Brachiabindo` · *Counter-curse for Leg-Locker / Jelly-Legs / Curse of the Bogies / Broom Jinx* (Snape niệm cứu Harry 1991). *(Chú ý: Wilbert Slinkhard coi "Counter-Jinx" là tên gọi làm dịu, Hermione phản đối!)* |
| **Phản bùa** *(Counter-charms)* | `Nox` ↔ `Lumos` · `Quietus` ↔ `Sonorus` · `Rennervate` ↔ `Stupefy` · `Alohomora` ↔ `Colloportus` · `Anti-Alohomora Charm` ↔ `Alohomora` · *Phản bùa ẩn* ↔ `Annihilare, Dunamis, Emancipare, Liberare` · `Anti-theft charm` ↔ `Accio` · `Counter-charm for hiccoughs` (đề thi O.W.L. 1996) · `Sacrificial Protection` ↔ `Avada Kedavra`. |
| **Hoàn nguyên Biến hình** *(Untransfiguration)* | `Reparifarge` (sửa biến hình dở dang/lỗi) · `Animagus reversal spell` (ép Hóa thú sư hiện người — Sirius/Lupin lên Pettigrew 1994) · `Pig Into Desk` ↔ `Desk Into Pig` · `Ferret to Human` ↔ `Human to Ferret` (McGonagall giải cho Draco 1994 — *W.O.M.B.A.T.* nêu tranh luận cần biết dạng gốc, McGonagall biết đó là học sinh!). |
```

---

### 📄 4/4 · `03_systems/sys_spells_a_f.md`

```markdown
---
shard_id: "sys_spells_a_f"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["bùa chú", "Accio", "Aguamenti", "Alohomora", "Avada Kedavra", "Bombarda", "Confringo", "Confundo", "Crucio", "Diffindo", "Disillusionment", "Expecto Patronum", "Expelliarmus", "Expulso", "Fidelius", "Fiendfyre", "Finite", "Flipendo"]
timeline_locks:
  - "1379: Elizabeth Smudgling phổ biến Expelliarmus tại Dartmoor | 1711: Daisy Pennifold tạo Arresto Momentum"
  - "1717: Cấm Avada Kedavra & Crucio | 1820: Elliot Smethwyck tạo Cushioning Charm"
  - "1995-1998: Bùa Bảo hộ Hy sinh, Fidelius (Grimmauld/Shell Cottage), Fiendfyre thiêu Vương miện (02/05/1998)"
---

# TỪ ĐIỂN BÙA CHÚ TOÀN TẬP: VẦN `A → F` (HỢP NHẤT & HIỆU ĐÍNH ĐẦY ĐỦ)

## I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN `A → F`
```yaml
core_a_f_mechanics:
  Accio: "Triệu gọi vật (kể cả ngoài tầm nhìn nếu hình dung rõ/đọc tên). CẤM triệu trực tiếp công trình lớn hay sinh vật sống (trừ Flobberworm; muốn kéo người/vật phải triệu đồ họ đang mặc/cầm như Harry triệu Hagrid 1997). Đồ mua thương mại & Horcrux/Áo Bảo bối thường ếm bùa kháng Accio."
  Avada_Kedavra: "Lời nguyền Giết chóc (Aramaic: 'hãy hủy diệt vật này'). Tia XANH LỤC + tiếng rít; chết tức thì không đau, 0 dấu vết thương tích, KHÔNG CÓ PHẢN CHÚ ĐỠ (vượt qua mọi Protego) — ngoại lệ duy nhất: Bảo hộ Hy sinh (Sacrificial Protection) hoặc vật cản rắn vật lý! Dùng lên người = chung thân Azkaban."
  Crucio: "Lời nguyền Tra tấn (Latin: 'ta hành hạ'). Đau hơn nghìn lưỡi dao nung trắng, kéo dài gây điên vĩnh viễn (vợ chồng Longbottom). ĐÒI HỎI ý đồ thực tâm muốn hành hạ & hưởng thụ nỗi đau nạn nhân (tức giận đơn thuần không đủ hiệu lực!). Án chung thân Azkaban."
  Disillusionment: "Tiệp màu nền như tắc kè hoa (cảm giác như quả trứng sống lạnh vỡ trên đỉnh đầu chảy lòng trắng xuống lưng!). Phù thủy thường để vệt rung quang học; bậc thầy (Dumbledore, Grindelwald, Voldemort) tàng hình hoàn toàn. Phá giải: Homenum Revelio, Mắt Moody, Bản đồ Đạo tặc."
  Expecto_Patronum: "Ánh sáng trắng bạc; BẮT BUỘC tập trung 1 Ký ức Hạnh phúc mạnh nhất. Duy nhất chống được Giám ngục & Lethifold. 2 dạng: Vô hình thể (khói bạc yếu) vs Có hình thể (sinh vật bạc; kích thước không quyết định sức mạnh — chuột bạc của Illyius đẩy lui cả đàn Giám ngục của Raczidian, còn Raczidian niệm lỗi bị hàng vạn con giòi trắng phụt ra ăn thịt sống!). Dumbledore sáng chế gửi tin nhắn giọng nói Hội Phượng hoàng. Đổi hình vĩnh viễn khi trải tình yêu/mất mát tột cùng (Tonks: Thỏ->Sói; Snape: Nai cái). Ngoại lệ ác nhân: Umbridge gọi được Mèo vì thực tâm hân hoan tin mình làm đúng! Hình chuẩn: Harry/James=Nai đực | Lily/Snape=Nai cái | Hermione=Rái cá | Ron=Chó sục | Ginny=Ngựa | Luna=Thỏ rừng | Cho=Thiên nga | Ernie=Lợn rừng | Seamus=Cáo | Dumbledore=Phượng hoàng | Aberforth=Dê | McGonagall=Mèo mướp | Arthur=Chồn | Kingsley=Linh miêu | Lupin=Sói."
  Expelliarmus: "Tia ĐỎ THẪM (Elizabeth Smudgling 1379). Giải giới đồ trên tay (đũa/vật); lực mạnh đẩy ngã bật ngửa; nhiều người cùng bắn cộng dồn đánh bất tỉnh ngay (nhóm Harry lên Snape 1994); làm lệch bùa nếu đúng nhịp; kích Priori Incantatem (1995) & đoạt chiến thắng Elder Wand (1998)."
  Fidelius_Charm: "Giấu bí mật vào linh hồn 1 Secret-Keeper sống. 6 luật cứng: (1) Ẩn tuyệt đối trước mọi giác quan/bản đồ | (2) CHỈ Secret-Keeper tự nguyện nói/viết mới lộ (miễn nhiễm Crucio/Legilimency/Imperio/Veritaserum) | (3) Khi Secret-Keeper chết, mọi người từng biết đồng loạt thành Secret-Keeper mới (hiệu ứng loãng!) | (4) Lỗ hổng Side-Along Apparition (Yaxley bám áo Hermione vào Grimmauld 1997!) | (5) Chấm dứt khi người được bảo vệ qua đời | (6) Có thể tự làm Secret-Keeper cho nhà mình (Bill ở Shell Cottage)."
  Fiendfyre: "Lửa Quỷ (câu chú game: Pestis Incendium; sách gốc không ghi). Quái thú lửa sống săn mồi, nước thường vô dụng, cực khó kiểm soát (Crabbe tự thiêu chết 02/05/1998). 1 trong rất ít thứ phá hủy được Horcrux (Vương miện Ravenclaw)."
```

## II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ `A → F` (~150 MỤC)
| Câu chú / Tên bùa | Loại · Phát âm | Hiệu ứng, Giới hạn & Chính sử (`[T1..T6]`) |
| :--- | :--- | :--- |
| **`Aberto`** | Charm · *Ah-bare-toh* | Mở cửa (Bồ Đào Nha: *mở*). |
| **`Accio`** | Charm · *AK-ee-oh* | Triệu gọi vật về phía mình *(xem cơ chế mục I)*. |
| **`(Age Line)`** | Charm | Chặn người dưới/trên tuổi quy định (Dumbledore đặt quanh Cốc Lửa 1994). |
| **`Aguamenti`** *(+ Maxima)* | Charm/Conj · *AH-gwah-MEN-tee* | Phun tia nước sạch uống được (Fleur dập lửa váy 1994; Harry 1997; Năm 6 N.E.W.T.). |
| **`Alarte Ascendare`** | Charm · *a-LAR-tay a-SEN-der-ay* | Hất mục tiêu bay vọt lên cao (Lockhart lên rắn 1992). |
| **`(Albus Dumbledore's Forceful Spell)`** | Spell | Bùa uy lực cực lớn buộc Voldemort dựng Khiên Bạc đỡ (Bộ Pháp thuật 1996). |
| **`Alohomora`** *(+ Duo)* | Charm · *ah-LOH-ho-MOR-ah* | Mở khóa cửa/rương (gốc Sidiki Tây Phi: *"thân thiện với kẻ trộm"*); bị chặn bởi cửa ếm `Anti-Alohomora` hoặc Phòng Tình yêu. |
| **`(Altering Spell)` · `Amplificus`** | Transf / Spell | Đổi hình/màu vật · `Amplificus` (N.E.W.T. 1990-91 `[HM]`, không khuếch đại âm). |
| **`Amato Animo Animato Animagus`** | Transf · *ah-MAH-toh...* | Câu chú đọc sáng–tối đặt đũa lên tim trong nghi lễ Hóa thú `Animagus`. |
| **`Anapneo`** | Healing/Vanish · *ah-NAP-nee-oh* | Thông đường thở tức thì khi hóc dị vật (Slughorn cứu Marcus Belby 1996). |
| **`(Animagus Reversal Spell)`** | Counter-charm | Ép Hóa thú sư hiện lại dạng người (Sirius/Lupin lên Pettigrew 1994). |
| **`Annihilare` · `Anteoculatia`** | Charm / Dark Charm | Phá tan cửa · Mọc gạc hươu trên đầu (Pansy Parkinson 1996). |
| **`(Anti-Cheating / Anti-Apparition / Anti-Disapparition / Anti-Intruder)`** | Charm / Jinx | Chống quay cóp bút/giấy thi · Chặn Độn thổ vào · Chặn Độn thổ thoát ra (bẫy kẻ địch: Sở Bí Mật 1996, Hogsmeade 1998) · Chặn xâm nhập Hogwarts 1996. |
| **`(Antonin Dolohov's Curse)`** | Dark Curse | Lời nguyền lửa tím gây nội thương chết người (giảm lực do bị `Silencio` khi bắn Hermione 1996 -> uống 10 độc dược/ngày!). |
| **`Aparecium` · `Appare Vestigium`** | Charm | Hiện mực tàng hình (Hermione thử nhật ký 1993) · Hiện dấu vết phép/dấu chân còn sót (Newt tìm Tina `[FB2]`). |
| **`(Apparition)`** | Transport | Độn thổ (17t+, bằng Bộ, 3D; `Side-Along` kéo theo người; rủi ro `Splinching`). |
| **`Aqua Eructo`** *(+ Duo)* | Charm · *A-kwa ee-RUCK-toh* | Phun & điều khiển tia nước mạnh dập lửa. |
| **`Aquarius Scarius` · `Arania Exumai`** | Charm | N.E.W.T. 1990-91 `[HM]` · Đánh bật nhện & *Acromantula*. |
| **`(Arrest Spell)`** | Spell `[FB1]` | Ép quỳ gối & trói ngược cổ tay sau lưng (Graves 1926). |
| **`Arresto Momentum`** *(+ Duo)* | Charm · *ah-REST-oh mo-MEN-tum* | Hãm tốc vật/người đang rơi (*Daisy Pennifold* 1711; Dumbledore cứu Harry 1993; `Duo` = phiên bản mạnh hơn — đã sửa lỗi copy!). |
| **`(Arrow-Shooting Spell)`** | Conjuration | Bắn tên từ đầu đũa (bị cấm sân Quidditch 1894 sau khi trọng tài *Nugent Potts* bị bắn thủng mũi!). |
| **`Ascendio` · `(Atmospheric Charm)`** | Charm | Kéo người thi triển vọt lên cao (dùng được dưới nước) · Điều chỉnh thời tiết. |
| **`Avada Kedavra`** | Unforgivable Curse | Lời nguyền Giết chóc *(xem cơ chế mục I)*. |
| **`Avenseguim` · `Aviatus` · `Avifors` · `Avis`** | Charm/Transf/Conj | Biến vật thành thiết bị dò về chủ gốc (Newt dò lông mũ Yusuf Kama 1927 `[FB2]`) · Ép bay · Biến thành chim · Triệu bầy chim (ghép `Oppugno` tấn công). |
| **`(Babbling Curse)` · `(Badgering)` · `(Bar-Conjuring)` · `(Basic Cast)` · `(Basil Jones's Curse)`** | Đa nhánh | Nói lảm nhảm · Biến thành lửng · Dựng song sắt (Yusuf Kama 1927) · Đòn cơ bản `[WU]` · Vụ nổ lục sinh lửa không tắt `[MA]`. |
| **`(Bat-Bogey Hex)`** | Hex | Biến rỉ mũi thành bầy dơi lớn tấn công mặt (*Miranda Goshawk* sáng chế; tủ của Ginny Weasley!). |
| **`Baubillious` · `(Bedazzling Hex)` · `(Bewitched Sleep)` · `(Bewitched Snowballs)`** | Charm / Hex | Bắn tia lửa trắng · Ngụy trang áo Tàng hình thường · Ru ngủ ngắn đấu tay đôi `[HM]` · Quả cầu tuyết tự ném (Fred/George ném sau gáy Quirrell/Voldemort 1991!). |
| **`(Biting Jinx)` · `(Blackboard Writing)` · `Bloomus` · `(Bludger Targeting)`** | Jinx / Charm | Vật tự cắn · Viết bảng phấn · N.E.W.T. 1990-91 · Ép Bludger đuổi 1 người (Dobby 1992). |
| **`(Bluebell Flames)` · `(Blue Fire)` · `(Blue Shield)` · `(Blue Sparks)` · `(Blue Special Jinx)`** | Charm / Jinx | Lửa xanh không thấm nước đựng trong lọ không bỏng tay (tủ của Hermione Q1!) · Tia lửa lam · Mạng khiên dây lam (Newt 1932 `[FB3]`) · Tia sáng xanh · Đòn sét xanh nhanh. |
| **`Bombarda`** *(+ Maxima)* | Charm · *bom-BAR-dah* | Nổ phá cửa khóa / nổ sập tường dày (`Maxima`). |
| **`Brachiabindo` · `Brackium Emendo`** | Jinx / Healing | Trói tứ chi bằng dây vô hình (Hermione trói Delphini `[Q8]`) · Nối xương gãy (*Lockhart niệm lỗi làm biến mất sạch 33 xương tay Harry 1992!*). |
| **`(Bravery / Bridge-Conjuring / Broom Jinx / Bubble-Head / Bubble / Butterfly-Conjuring)`** | Charm / Jinx | Tăng dũng khí `[WU]` · Triệu cầu (3 anh em Peverell) · Lắc hất khỏi chổi (cần giữ giao tiếp mắt — Quirrell 1991) · Bong bóng khí thở dưới nước/chống mùi hôi · Bong bóng vàng/tím · Triệu bướm. |
| **`Calvorio` · `Cantis` · `Capacious Extremis` · `Carpe Retractum`** | Curse / Charm | Rụng sạch tóc · Bắt hát không ngừng · Mở rộng không gian bên trong không đổi vỏ ngoài (vali Newt, Ford Anglia, lều, túi Hermione) · Phóng dây ánh sáng kéo vật hoặc kéo mình tới vật. |
| **`(Cascading Jinx)` · `(Caterwauling Charm)` · `(Cauldron to Badger / Sieve)`** | Jinx / Charm / Transf | Đánh lan nhiều mục tiêu gần nhau · Hú còi báo động khi xâm nhập chu vi (Hogsmeade 1998) · Biến vạc thành lửng/rây. |
| **`Cave Inimicum` · `Celescere`** | Charm | Ẩn khu cắm trại khỏi kẻ thù (Hermione Q7) · Bùa Nhà kính (`Herbivicus + Gemino`). |
| **`(Reluctant Reversers / Checking / Cheering / Choking)`** | Charm / Dark | Chữa chổi lùi chậm · Soi vật giấu · Gây vui vẻ (*Felix Summerbee*; quá liều gây cười điên — Harry lên Ron 1994) · Bóp cổ từ xa. |
| **`Circumrota` · `Cistem Aperio` · `(Cleaning / Clothing-Animating / Coin Transf)`** | Charm / Transf | Xoay cột tủ hồ sơ (Leta Lestrange 1927; đảo bằng `Reverte`) · Bắn tung nắp hòm · Làm sạch · Áo chùng tự tấn công · Đổi tiền phù thủy↔Muggle. |
| **`Colloportus` · `Colloshoo` · `Colovaria`** | Charm / Hex | Khóa chặt cửa (giải bằng `Alohomora`) · Dán chặt giày xuống sàn · Đổi màu vật (O.W.L. Năm 5). |
| **`(Combat Bolt / Concealment / Confetti)` · `Confringo` · `Confundo` · `(Confusion Hex)`** | Đa nhánh | Đòn cơ bản · Che giấu · Pháo giấy · **`Confringo`** (nổ cháy bằng **NHIỆT** — phân biệt `Expulso` nổ áp suất!) · **`Confundo`** (lú lẫn, dễ bị gợi ý — Hermione giúp Ron vào đội Quidditch 1996) · Làm suy yếu nhận thức. |
| **`(Conjunctivitis Curse)` · `(Cornflake Skin)` · `(Cracker Jinx)` · `(Crackling Rope)` · `(Cribbing)` · `Crinus Muto`** | Đa nhánh | Sưng mắt mù tạm (điểm yếu **Rồng & Khổng lồ**; giải bằng *Oculus Potion*) · Da đóng vảy cốm · Pháo phù thủy nổ · Dây sáng bạc (Newt bắt Grindelwald bản kịch bản 1926) · Gian lận thi · Đổi màu/kiểu tóc (Human Transf Năm 6). |
| **`Crucio` · `(Curse-Dependent Locking)` · `(Cursed Barrier)`** | Dark Curse | Lời nguyền Tra tấn *(mục I)* · Khóa cửa nối `Floating Eye Curse` · Hàng rào chỉ cho người có (hoặc không có) Dấu hiệu Hắc ám đi qua (Tháp Thiên văn 1997). |
| **`(Darning)` · `Deflammo` · `Defodio` · `Deletrius` · `Densaugeo` · `Deprimo`** | Charm / Hex | Vá áo · Dập lửa · **Đục khoét đá/trần** (bộ ba mở đường cho Rồng Gringotts 1998) · Xóa bóng khói `Prior Incantato` · Mọc răng cửa dài (Draco trượt trúng Hermione 1994) · **Đánh sụt áp lực thủng sàn** (Hermione ở nhà Lovegood 1997). |
| **`Depulso` · `Descendo` · `(Desk into Pig)` · `(Deterioration Hex)` · `Diffindo` · `Diminuendo`** | Charm / Transf / Hex | Đẩy văng ra xa (đối nghịch `Accio`) · Đánh hạ/sập đồ cao (Crabbe 1998) · Bàn→Heo · Hao lực · **Cắt xẻ sắc như dao** (dây/vải; run tay dễ cứa vào thịt!) · Co nhỏ `[T4/Game]`. |
| **`(Disguising / Disillusionment)` · `Dissendium` · `Draconifors` · `(Drone / Drought)` · `Ducklifors` · `(D.A. Parchment Jinx)` · `Dunamis` · `Duro`** | Đa nhánh | Ngụy trang · Hòa mình tắc kè *(mục I)* · Mở bướu tượng Phù thủy Một Mắt → *Honeydukes* · Tượng→Rồng nhỏ · Tiếng ong ù · Làm khô vũng nước (không cạn nổi Hồ Đen) · Nổi mụn ghép chữ **`SNEAK`** khó xóa (Marietta 1996) · Phá cửa · **Hóa cứng vật mềm thành đá đặc** (Hermione hóa tấm thảm 1998). |
| **`(Ears to Kumquats / Ear-Shrivelling / Earth Rupture)` · `Ebublio` · `(Echo-Detection)` · `Ectomatic` · `Emancipare`** | Đa nhánh | Tai→Quả quất · Teo tai (mũ Brazil gửi Bill) · Sóng chấn động đất (Yusuf 1932 `[FB3]`) · Nhốt bong bóng · Dò sóng âm sinh học `[FB]` · Bắn ngoại chất ma · Giải trói dây `[Q8/HM]`. |
| **`Engorgio`** *(+ Skullus)* · **`Entomorphis` · `(Entrail-Expelling)` · `Episkey` · `Epoximise` · `Erecto` · `Evanesco` · `Everte Statum`** | Đa nhánh | Phóng to (đối nghịch `Reducio`; quá mức nổ vỡ!) / Phóng đầu (giải `Redactum Skullus`) · Hóa côn trùng · Lồi ruột (*Rackharrow*) · **Sơ cứu chấn thương nhẹ** (nóng rồi lạnh: gãy mũi/rách môi; 0 chữa vết Hắc ám) · Hàn dính phân tử · Dựng lều · **Biến mất (`O.W.L.` Năm 5: ốc sên→chuột→mèo→cự đà; vào cõi phi tồn tại)** · Hất ngã lộn nhào `[T4]`. |
| **`Expecto Patronum` · `Expelliarmus` · `Expulso` · `(Extinguishing)`** | Defensive / Curse | Bùa Hộ mệnh *(mục I)* · Giải giới *(mục I)* · **Nổ bằng ÁP SUẤT** (tia xanh lam — khác `Confringo` nổ nhiệt!) · Dập lửa thường/rồng vừa. |
| **`(False Memory Charm)`** | Mind Charm | **CẤY ký ức giả** (khác `Obliviate` xóa hẳn! Nạn nhân tin thật cả khi uống `Veritaserum`: Voldemort lên Morfin 1943 & Hokey; Kingsley lên Marietta 1996; Hermione biến cha mẹ thành Wendell & Monica Wilkins 1997). |
| **`(Feather-Light)` · `Felifors` · `Ferula` · `Fianto Duri` · `(Fidelius)` · `(Fiendfyre)` · `Finestra` · `(Finger-Removing)`** | Đa nhánh | Nhẹ tựa lông vũ · Mèo→Vạc · **Nẹp gỗ + băng gạc sơ cứu** (không liền xương ngay!) · Gia cố khiên (`Protego Maxima + Fianto Duri + Repello Inimicum` `[T4]`) · Trung tín *(mục I)* · Lửa Quỷ *(mục I)* · Vỡ tung kính `[FB1]` · Mất ngón tay (*Gunhilda Kneen*). |
| **`Finite`** *(+ Incantatem)* · **`(Fire Rope / Firestorm)` · `Flagrante` · `Flagrate` · `(Flame-Freezing / Flask-Conjuring)` · `Flintifors`** | Đa nhánh | Chấm dứt bùa đơn/diện rộng · Roi lửa `[T4]` · **Vòng bão lửa kiểm soát được** (Dumbledore đánh lui *Inferi* 1997) · **Bỏng rát khi chạm** (Hầm Lestrange cặp cùng `Gemino`!) · **Vẽ chữ lửa đánh dấu** (khác `Flagrante`!) · Lạnh hóa lửa (Wendelin 47 lần) · Triệu lọ thủy tinh · Hóa hộp diêm. |
| **`Flipendo`** *(+ Duo/Tria/Maxima)* · **`(Floating Eye / Flashing Paint / Floating / Flying)` · `Focus` · `(Food-Related / Force / Fountain of Wine)` · `Fortifundus` · `Fracto Strata` · `(Freezing)` · `(Frequensting)` · `Fulgari` · `Fumos`** *(+ Duo)* · **`(Fur)` · `Furnunculus`** | Đa nhánh | Hất ngã lùi (`Maxima` do *Badeea Ali* tạo 1989 `[HM]`) · Mắt gác cửa · Sơn đổi màu · Nổi/Bay chổi · Tập trung · Ẩm thực (luật Gamp) · Xung lực · Phun rượu (đũa Fleur) · N.E.W.T. 1990-91 · Đập vỡ vật giòn · Tắt báo động Muggle (khác `Immobulus` & `Glacius`) · Đốt nhói đau tăng dần (*Grimalkin*) · **Còng dây ánh sáng** (Delphini không lời `[Q8]`) · Màn khói · Mọc lông · **Mụn nhọt sưng mủ** (Harry trượt trúng Goyle 1994). |
```

---

# HOÀN TẤT 100％ TỆP NGUỒN 1 (`36` TỆP REPO ĐÃ SẠCH & SIÊU ĐẶC!)

| Nhánh đã hoàn thành từ File 1 + Đợt đào sâu | Trạng thái |
| :--- | :---: |
| **`00_core_world.md` + 8 `00_sub_indexes/` + 2 `99_engine_schemas/`** | 🟢 **100％** |
| **`02_zones/` (`z05`, `z06`, `z07`, `z08`)** *(Bộ/St. Mungo/Ngục, Quốc tế + 11 làng HL, Vùng đệm/Horcrux, 8/11 Trường)* | 🟢 **4/9 tệp xong** *(còn đóng `z00–z04` từ Đợt `B1–B3` đã đào sẵn!)* |
| **`03_systems/`** *(Siêu hình, 29 quyền năng/Công nghệ, Thời gian kép, Runes/Ngôn ngữ, Ca dao/Lý Lan, 2 tệp Chủng tộc Beings, 2 tệp 140+ Sinh vật sạch trùng, 2 tệp 155+ Nguyên liệu + Giả kim, 2 tệp Độc dược A→Z, 3 tệp Đũa phép, Phản chú, Bùa chú A→F)* | 🟢 **18/28 tệp xong** *(còn đóng nốt 10 tệp đã đào sẵn: `spells g–z`, `herbology`, `academics`, `comms/pulse`, `artifacts/dark_arts`!)* |
| **`04_factions/` (`fac_ministry_justice_trace`, `fam_core_bloodlines`, `fam_sacred28_minor`)** | 🟢 **3/4 tệp xong** |
| **`05_cast/` (4 DB Tầng 3 + McGonagall 0–8)** · **`07_timeline_arcs/` (Chronology, Ghost Plots, Diff Matrix)** | 🟢 **8 tệp xong** |

### Bạn muốn đi bước nào tiếp theo?
1. **Dán ngay File 2 (hoặc tệp lớn tiếp theo)** *(chứa Beedle, Quidditch, cốt truyện Q1–Q4, hay System Instructions JSON `schemaVersion: 3`)* để tôi lọc lỗi & đóng gói thẳng vào đúng thư mục repo!
2. Hoặc gõ **`Tiếp`** để tôi đóng gói nốt **6 tệp siêu đặc từ dữ liệu đã đào sẵn ở trên** (`z00_route_net_matrix.md`, `z01_hogwarts_castle.md`, `z02_hogwarts_grounds.md`, `z03_magical_london.md`, `z04_hogsmeade_uk_villages.md`, `sys_academics_curriculum_exams.md`) cho kín hẳn cả nhánh `02_zones/` (`9/9`)!
