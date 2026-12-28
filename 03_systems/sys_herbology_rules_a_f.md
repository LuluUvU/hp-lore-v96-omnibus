---
shard_id: "sys_herbology_rules_a_f"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Thảo dược", "Herbology", "Nhà kính", "Greenhouse", "Shrivelfig", "Aconite", "Alihotsy", "Asphodel", "Belladonna", "Bouncing Bulb", "Bubotuber", "Chinese Chomping Cabbage", "Cowbane", "Devil's Snare", "Dirigible Plum", "Dittany", "Fanged Geranium", "Fire Seed", "Flitterbloom", "Flutterby Bush", "Fluxweed"]
timeline_locks:
  - "TK 15: Hiệu trưởng Phyllida Spore lai tạo loài nấm 'Hòn đá Phù thủy của Thảo dược'"
  - "1889 [T6:HL]: Bắp cải nhai nhà Leander Prewett ăn sạch vườn Honking Daffodils"
  - "1992-1993: Mandrake Nhà kính 3 cứu 6 nạn nhân Basilisk | 1996-01: Broderick Bode bị ám sát bằng Devil's Snare giả Flitterbloom"
  - "1998-05-02: Sprout & Neville dùng cây Nhà kính làm vũ khí sinh học bảo vệ Hogwarts"
---

# QUY CHẾ `HERBOLOGY`, 7 NHÀ KÍNH, 27 NHÀ THẢO DƯỢC & BÁCH KHOA THỰC VẬT MA THUẬT (`A → F`)

## I. QUY CHẾ NHÀ KÍNH, BÙA CHĂM CÂY, BẢO HỘ & NHÂN SỰ
```yaml
herbology_system_rules:
  6_cultivation_laws:
    1_Plant_Sentience:   "[T6:HL — Mirabel Garlick] Cây ma thuật cảm nhận rõ người trồng có yêu thương chúng không; người tiền nhiệm của Garlick ghét cây -> gặp tai nạn vào St. Mungo liên tục phải từ chức."
    2_Fertilisers:       "[Leah Lee] Chậu nhỏ thiếu chất -> bắt buộc bón Dragon dung compost (Sprout chuộng nhất), Mooncalf dung (thu TRƯỚC BÌNH MINH!), Bone meal, Rat spleen."
    3_Security_Backfire: "Cây ăn thịt (Venomous Tentacula, Chomping Cabbage, Devil's Snare) dễ bị khắc chế bởi người thạo Thảo dược & hay quậy bất trị (1889: mẹ Leander Prewett trồng Chomping Cabbages diệt Gnome -> ăn trụi luôn luống Honking Daffodils!)."
    4_Lookalike_Traps:   "Nhiều cây tử thần giống hệt cây cảnh vô hại (Flitterbloom vs Devil's Snare -> án mạng Broderick Bode 01/1996)."
    5_Hidden_Properties: "Nhiều công dụng ẩn nguy hiểm khi thử nghiệm (Elladora Ketteridge suýt chết ngạt trên cạn mới biết Gillyweed mọc mang cá)."
    6_Class_and_War:     "Học sinh được phép CHỬI THỀ THẬT TO khi cây độc đánh úp để cảnh báo bạn học! 02/05/1998: Sprout & Neville biến Nhà kính thành kho vũ khí (Mandrake, Venomous Tentacula, Devil's Snare, Snargaluff pods)."
  5_greenhouse_spells:   "Incendio | Incendio Duo | Herbivicus (+ Celescere / Rose Growth) | Diffindo | Lumos Solem [T4/T6]."
  protective_gear:       "Găng tay da rồng | Chụp tai cách âm (1990s Sprout đeo hồng xù lông; 1890s Garlick dùng BÔNG GÒN nhét tai!) | Kính bảo hộ | Dao/Kéo bạc (tránh biến chất Dittany) | Chậu đất nung & kéo tỉa secateurs."
  spores_legendary_fungus: "TK 15: Hiệu trưởng Phyllida Spore lai tạo loài nấm khuếch đại phép thuật 'vượt xa trí tưởng tượng' — Sprout gọi là 'Hòn đá Phù thủy của Thảo dược học'."
  facilities_13:         "Greenhouse 1 (Năm 1) -> Greenhouse 2 (Năm 2-3) -> Greenhouse 3 (khóa kín, cây nguy hiểm Năm 2+, mùi phân rồng & Hoa Tán Dù) -> Greenhouses 4..7 | Greenhouse tower | Outskirts Greenhouse (+ Caretaker) | Herbology Store | Hidden Herbology Corridor | Professor's office | Vegetable patch. (Khác biệt [T1] tách rời ngoài bãi cỏ vs [T4/HL] nối mái kính vào Hành lang Bùa chú)."
  awards_and_essays:     "Gold Herbology Trophy | Herbology Award | Herbology Lesson Cup | Herbology Race Cup | Botanique | 2 bài luận chuẩn: Essay on dittany and its uses & Essay on self-fertilising shrubs."
  professors_chain:      "Tiền nhiệm Garlick -> Mirabel Garlick (1890s, Hufflepuff) -> Herbert Beery (rời sang W.A.D.A.) -> Pomona Sprout (~1960s-2000s) -> Leah Lee (chuyên đề) -> Neville Longbottom (2008-2021+)."
  herbologists_27:       "Phyllida Spore (TK 15) | Elladora Ketteridge (1656-1729) | Beaumont Marjoribanks (1742-1845) | Tilden Toots ('ba ngón tay cái xanh', đài Toots, Shoots 'n' Roots, vợ Daisy Hookum; cứu cây: 6 giọt Rejuicer đỏ + 3 giọt Regerminator xanh!) | Selina Sapworthy | Winogrand | Nepali wizard (trồng cây kháng trọng lực!) | Eunon Blackwood, Sanderson Bowles, Astrid Cole, Clifford Cromwell, Marmaduke Dale, Blossom Degrasse, Miranda Goshawk, Alfred Lawley, Olgae Marinus, Fungulus Munk, Ismelda Murk, Gethsemane Prickle, Feuilles Racines, Sanjay Shanker, Yubert Thorne, Hadrian Whittle."
```

## II. BÁCH KHOA THỰC VẬT MA THUẬT (`A → F` · `20` BẢN GHI ĐỘC LẬP CHI TIẾT)
```yaml
A01_Abyssinian_Shrivelfig:
  origin: "Abyssinia (Ethiopia cổ)" | look: "Quả sung tím sẫm vỏ nhăn khô héo chứa dịch ma thuật bên trong."
  care:   "Dạy cắt tỉa (pruning) ở Thảo dược Năm 2 (05/1993). Khi nấu thuốc phải lột vỏ kỹ (Snape ép Harry lột hộ Draco năm 1993)."
  uses:   "Shrinking Solution, Elixir to Induce Euphoria."

A02_Aconite:
  aliases: "Monkshood / Wolfsbane (3 tên = CÙNG 1 LOÀI! — câu đố Snape PS8)" | look: "Cao >1m, lá xanh lục."
  hazard:  "Toàn bộ rễ, lá, hoa đều kịch độc chết người khi chạm trần/ăn sống; kit HS chỉ đóng dạng lỏng Aconite Fluid."
  care_uses: "Dạy thực hành N.E.W.T. Năm 7; lõi của Wolfsbane Potion (CẤM bỏ đường!) & Wideye Potion."

A03_Alihotsy:
  aliases: "Hyena Tree" | look: "Cây bụi lá xanh thẫm hơi nhám, mùi hăng kích thích."
  hazard:  "Ăn/dính nhựa gây cười cuồng loạn không kiểm soát -> đeo găng da rồng. Giải độc trực tiếp: mật rỉ Glumbumble."
  uses:    "Alihotsy Draught, Laughing Potion (thái nhỏ khuấy thật chậm!), Babbling Beverage, Dizziness, Invigoration, Memory."

A04_Asphodel:
  look: "Thân thảo hoa trắng–xám/tím nhạt dọc cành (Ngôn ngữ hoa Victoria: họ Lily = 'nỗi tiếc thương theo tới nấm mồ')."
  prep_uses: "Rễ rửa sạch phơi khô trong bóng tối rồi giã chày bạc -> Draught of Living Death, Memory Potion."

B01_Belladonna:
  aliases: "Deadly Nightshade" | group: "Toxic Flora" | look: "Quả mọng tròn đen bóng quyến rũ."
  hazard:  "Lá & quả cực độc (giãn đồng tử, ảo giác nặng, liệt hô hấp); kit HS chỉ có lọ Essence/Fluid of Belladonna."

B02_Bouncing_Bulb:
  look: "Củ rễ di động màu tím có túm lá xanh rậm."
  behavior: "Cực hiếu động: không giữ chặt cả 2 tay đeo găng da rồng sẽ nhảy bật đập thẳng vào mặt! (11/1994 đập trúng mặt Harry giờ Năm 4)."
  care_uses: "Dạy thay chậu (repotting) Năm 4; nguyên liệu Pompion Potion; nhắc trên đài Toots, Shoots 'n' Roots."

B03_Bubotuber:
  etym: "Latin būbō (mụn hạch) + tuber (củ)" | look: "Như con sên đen khổng lồ mập ú mọc thẳng đứng hơi ngọ ngoạy, phủ đầy nốt phồng bóng chứa MỦ VÀNG LỤC MÙI XĂNG nồng nặc (GoF13)."
  hazard: "Bắt buộc găng da rồng bóp nốt thu mủ. Mủ NGUYÊN CHẤT làm phồng rộp bỏng mụn vàng cực đau (02/1995 GoF28: độc giả Witch Weekly gửi thư bẫy làm rộp hai tay Hermione -> bà Pomfrey băng bó!)."
  uses:   "Sacharissa Tugwood phát hiện mủ PHA LOÃNG trị sạch mụn trứng cá (Tolipan Blemish Blitzer, Bruise Removal Paste)."

C01_Chinese_Chomping_Cabbage:
  look: "Bắp cải xanh mướt có hàm răng sắc nhọn, biết đớp cắn & tự lăn lao tấn công ngay cả khi đã hái."
  use_and_lore: "Vũ khí sinh học cực hiệu quả [HL 1890s]; năm 1889 mẹ Leander Prewett trồng diệt Gnome -> sạch Gnome nhưng ăn nát luôn vườn Honking Daffodils!"

C02_Cowbane:
  species: "Cicuta virosa (Toxic Flora)" | look: "Thân rỗng hoa trắng tán dù; kịch độc thần kinh/hô hấp."
  uses:    "Doxycide (cùng Hemlock) & độc chất kiểm soát."

D01_Devils_Snare:
  habitat: "Ưa BÓNG TỐI DÀY & ẨM ƯỚT — sợ ÁNH SÁNG RỰC & LỬA/NHIỆT (vè Sprout: 'deadly fun, will sulk in the sun!')."
  mech:    "Dây leo xanh sẫm siết cổ con mồi; càng vùng vẫy càng siết nhanh tới chết -> thả lỏng bất động sẽ trượt xuống (PS16: Hermione dùng Bluebell Flames [T1] vs Lumos Solem [T4])."
  log:     "01/1996 (OotP25): Tử thần Thực tử gửi nhánh cắt giả làm cây cảnh Flitterbloom tới Khoa Janus Thickey (St. Mungo) -> Lương y Miriam Strout nhầm lẫn khiến cây siết chết Broderick Bode trên giường bệnh! | 02/05/1998: Sprout & Neville thả đánh Tử thần Thực tử."

D02_Dirigible_Plum:
  look: "Quả cam nhỏ giống củ cải đỏ cam (lơ lửng ngược trên cành [T4:DH]) mọc quanh nhà Lovegood."
  lore: "Nhà Lovegood tin giúp 'tăng khả năng chấp nhận điều phi thường'; Luna đeo làm bông tai từ Năm 4–5."

D03_Dittany:
  aliases: "Burning Bush (Dictamnus albus)" | book: "One Thousand Magical Herbs and Fungi (bản in UK 1st từng in nhầm 'One Hundred')."
  uses_2:  "(1) Nhỏ 3 giọt Essence of Dittany lên vết thương hở -> bốc khói lục, da non mọc khép vết rách ngay lập tức (02/09/1997 Hermione cứu vai Ron bị Splinched DH14; chữa vết Nagini cắn tay Harry DH17) | (2) Ăn tươi trị vết thương nông; trộn Bột Bạc cầm máu vết cắn Người sói. Cắt lá bằng kéo bạc; bài luận chuẩn 'Essay on dittany and its uses'."

F01_Fanged_Geranium:
  look_behavior: "Hoa phong lữ đỏ có hàm răng nanh sắc chủ động đớp cắn người tiếp xúc."
  log: "Nằm trong bài thi thực hành O.W.L. Thảo dược của Harry (12/06/1996 — Harry bị 1 cây cắn nhẹ nhưng vẫn đạt E); Tilden Toots từng đùa trên sóng đài."

F02_Fat_Cactus_Like_Plant:
  look_mech: "Thực vật bản nháp đầu PS (họ hàng Spiky Bush): bắn gai tự vệ khi tới gần; đốt từ xa bằng Incendio."

F03_Fire_Seed_Bush:
  look_mech: "Bụi cây sinh hạt Fire Seeds nóng rực như than hồng tự phát nhiệt -> phải đợi nguội hoặc dùng phép lạnh/găng da rồng thu hoạch (Antidote Uncommon, Fire Protection, Dogbreath)."

F04_Flitterbloom:
  look_risk: "Cây cảnh có tua nhánh mềm đung đưa HOÀN TOÀN VÔ HẠI, nhưng giống hệt Devil's Snare! Học phân biệt ở Năm 4 (vụ nhầm chết Broderick Bode 01/1996; dùng Rejuicing + Regerminating cứu cây khô trên web JKR)."

F05_Flutterby_Bush:
  etym: "Flutterby = từ cổ của butterfly" | look_mech: "Bụi cây rung lẩy bẩy liên tục cả khi không gió (tỉa ở Năm 4, GoF20). 100 NĂM NỞ HOA 1 LẦN — hoa tự biến mùi dụ từng người đi qua theo mùi họ thích nhất (tương cận Amortentia!)."

F06_Fluxweed:
  symbolism: "[T2:JKR] Biểu tượng 'tính khả biến của cơ thể' (mutability of the body)."
  harvest:   "BẮT BUỘC HÁI ĐÚNG ĐÊM TRĂNG TRÒN (hái sai ngày mất sạch dược lực biến hình!) -> thành phần cốt lõi của Polyjuice Potion."

F07_Foxglove:
  species: "Dương địa hoàng (Digitalis)" | hazard: "Độc tim nếu nuốt sống; thái lát nấu bước 3 trong Pompion Potion."

F08_Frostlight_Lily_of_the_Valley:
  src: "[T6/Wiki]" | note: "Biến thể ma thuật phát sáng lạnh của hoa Linh lan (Lily of the Valley), ứng dụng trong nguyên liệu dược phẩm lạnh/ánh sáng."
```
