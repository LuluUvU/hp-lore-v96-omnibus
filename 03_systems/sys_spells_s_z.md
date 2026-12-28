---
shard_id: "sys_spells_s_z"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Sacrificial Protection", "Salvio Hexia", "Scarpin", "Specialis Revelio", "Scourgify", "Sectumsempra", "Serpensortia", "Silencio", "Stupefy", "Taboo", "Tarantallegra", "Tergeo", "Unbreakable Vow", "Unsupported Flight", "Vipera Evanesca", "Vulnera Sanentur", "Waddiwasi", "Weaponised Library", "Wingardium Leviosa"]
timeline_locks:
  - "1544-07-16: Jarleth Hobart sáng chế & biểu diễn thất bại Wingardium Leviosa"
  - "1970s: Severus Snape sáng chế Sectumsempra, Vulnera Sanentur & Toenail-Growing Hex"
  - "1981-10-31: Bảo hộ Hy sinh Lily Potter -> Bond of Blood (hết hạn 17t: 31/07/1997)"
  - "1997-08-01 -> 1998-05-02: Lời nguyền Taboo kích hoạt toàn quốc lên tên 'Voldemort'"
  - "2020 [T3:Q8]: Weaponised Library văn phòng Hermione; Delphini dùng Unsupported Flight; Draco niệm Silencio (CC4.11)"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `S · T · U · V · W · X · Y · Z` (`56 MỤC RIÊNG BIỆT`)

## PHẦN S (`29 MỤC`)
```yaml
S01_Sacrificial_Protection:
  type: "Ancient Counter-Charm" | inc: "(Không câu chú / Không đũa)" | src: "[T1:PS/GoF/OotP/DH + T2:JKR]"
  req_2:  "(1) Người hy sinh ĐƯỢC TRAO LỰA CHỌN THẬT để sống bước qua 1 bên (Voldemort tha Lily theo lời Snape) + (2) Tự nguyện từ chối cứu mình, chết thay che chở người yêu thương."
  mech:   "In dấu vĩnh viễn vào máu & da thịt người được cứu -> kẻ sát nhân chạm vào bị bỏng phồng rộp (Quirrell 1992); diện rộng làm suy yếu/tan bùa của kẻ đó lên cả tập thể (02/05/1998: Harry chịu chết ở Rừng Cấm khiến Silencio & bùa trói của Voldemort lên phe Hogwarts tự tan trong vài giây!)."
  bypass: "Dùng máu nạn nhân tái sinh (Voldemort 1995) phá rào chạm da NHƯNG vô tình neo giữ sự sống Harry chừng nào Voldemort còn sống. Bond of Blood kéo dài bảo hộ tại Số 4 Privet Drive cho tới đúng 17t hoặc hết coi nơi đó là 'nhà'."

S02_Salvio_Hexia:
  type: "Charm (Defensive)" | pron: "SAL-vee-oh HEK-see-ah" | etym: "Latin salveo (an toàn) + Anh hex" | src: "[T1:DH14]"
  mech: "Làm lệch & chặn chú phá/bùa ác từ bên ngoài vào khu vực khoanh vùng (Hermione ghép cùng Protego Totalum, Repello Muggletum, Muffliato bảo vệ lều 1997-98). Không chặn được Unforgivables & bị Taboo đánh sập."

S03_Sardine_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T6:Game]"
  mech: "Khiến cá mòi tươi sống phóng liên tục ra từ lỗ mũi nạn nhân."

S04_Specialis_Revelio_Scarpins_Revelaspell:
  aliases: "Scarpin's Revelaspell" | type: "Charm (Detection — nhánh Revelio)" | pron: "speh-see-AH-lis reh-VEL-ee-oh" | etym: "Latin specialis+revelare" | src: "[T1:HBP9/HBP18 + HP Lexicon/Wiki]"
  mech: "(1) Ép đồ vật khả nghi/sách vở lộ mọi bùa yểm ẩn hoặc tính chất phép ẩn giấu (HBP9: Hermione kiểm tra sách Độc dược Hoàng tử Lai -> sạch không có bùa ẩn). (2) Bóc tách định danh từng thành phần độc chất bên trong hỗn hợp độc pha trộn (HBP18: Slughorn giảng Định luật Thứ Ba Golpalott; Ernie Macmillan gõ lên vạc!)."
  diff: "KHÁC Aparecium (chỉ soi mực tàng hình trên giấy) & Homenum Revelio (chỉ dò hiện diện con người)."

S05_Scourgify:
  name: "Scouring Charm" | type: "Charm (Cleaning)" | pron: "SKUR-jih-fye" | etym: "Anh scour + -ify" | src: "[T1:OotP]"
  mech: "Cọ rửa sạch vết bẩn/bụi/Stinksap/phân cú (Tonks dọn lồng Hedwig; Ginny rửa Stinksap trên tàu 1995). Dùng chiến đấu tàn nhẫn: bắn thẳng vào miệng tạo bọt xà phòng hồng dày đặc gây sặc ngạt không đọc chú được (James Potter dùng lên Snape trong ký ức tệ nhất OP28!)."

S06_Scribblifors:       { type: "Transfiguration", src: "[T6:Game]", mech: "Biến vật nhỏ vô tri thành bút lông ngỗng (cùng họ Snufflifors)." }
S07_Sea_Urchin_Jinx:    { type: "Jinx", inc: "(Unnamed)", src: "[T6]", mech: "Toàn thân nạn nhân mọc tua tủa gai cứng nhọn như nhím biển." }

S08_Sectumsempra:
  name: "Laceration Curse" | type: "Dark Curse" | pron: "sek-tum-SEM-prah" | etym: "Latin sectura (vết cắt) + semper (vĩnh viễn)" | creator: "Severus Snape (1970s — ghi 'For enemies')" | light: "Vô hình [T1]" | src: "[T1:HBP24, DH5]"
  mech: "Chém rách sâu da thịt & quần áo theo đúng quỹ đạo vẩy đũa như lưỡi kiếm tàng hình, gây xuất huyết ồ ạt chết người trong vài phút (dùng được lên Inferi nhưng Inferi không chảy máu chết)."
  hard_rules_3: "(1) Phép chữa thường/Dittany/Episkey vô dụng -> bắt buộc hát đúng 3 lần phản chú Vulnera Sanentur để cầm máu, khép miệng & tẩy tàn dư nguyền | (2) BỘ PHẬN BỊ CẮT ĐỨT RỜI VĨNH VIỄN KHÔNG MỌC LẠI ĐƯỢC (27/07/1997 Snape bắn trượt cắt đứt tai trái George Weasley -> Molly bó tay!) | (3) Vẫn cần thuốc mỡ chuyên dụng bệnh thất để hạn chế sẹo dài (Draco HBP24)."

S09_Serpensortia:
  type: "Conjuration" | pron: "ser-pen-SOR-chah / -tee-ah" | etym: "Latin serpens+ortus" | src: "[T1:CoS11, OotP36]"
  mech: "Phóng bung 1 con rắn sống đen dài từ đầu đũa tấn công đối thủ (người nói Xà ngữ ra lệnh trực tiếp cho rắn được!)."
  counter: "Vipera Evanesca [T4:CoS Film] hoặc không lời/Evanesco [T1:CoS11 — Snape làm con rắn nổ thành khói đen]. Draco dùng 12/1992 vô tình làm lộ Xà ngữ của Harry!"

S10_Shield_Penetration: { type: "Dark Spell / Charm", inc: "(Unnamed)", src: "[T6]", mech: "Làm suy yếu hoặc xuyên phá lớp lá chắn phép Shield Charm của đối thủ." }
S11_Shooting_Spell:     { type: "Charm", inc: "(Unnamed)", src: "[T6]", mech: "Phóng đẩy vật thể bay tốc độ cao về phía mục tiêu (phạm vi rộng hơn Waddiwasi)." }

S12_Silencio:
  name: "Silencing Charm" | type: "Charm" | pron: "sih-LEN-see-oh" | etym: "Latin silentium" | src: "[T1:OotP18/35, DH36 + T3:Q8 CC4.11]"
  mech: "Tắt bặt mọi âm thanh phát ra từ miệng/cơ quan phát âm (miệng vẫn há nhưng 0 tiếng -> chặn niệm chú có lời, vẫn dùng được Phép Không lời!). Bắt buộc yểm hằng tháng lên chim Fwooper."
  diff: "KHÁC Langlock (dán phẳng lưỡi) & Mimblewimble (xoắn cuộn lưỡi)."
  log:  "OotP18 (Năm 5): Flitwick dạy tập trên ẾCH BÒ (bullfrogs) rồi tới QUẠ (ravens — Harry mất tập trung làm con quạ to bằng quả bí xanh lớn!) | OP35: Hermione khóa miệng Dolohov làm lời nguyền tím bắn không lời yếu đi cứu mạng cô | DH36: Voldemort ếm cả lâu đài nhưng Bảo hộ Hy sinh của Harry làm bùa tan sau vài giây | CC4.11 [T3:Q8]: Draco niệm Silencio lên Delphini tại Godric's Hollow 1981 để ngăn ả gọi Voldemort!"

S13_Silver_Shield:
  type: "Conjuration / Defensive" | inc: "(Unnamed)" | src: "[T1:OotP36]"
  mech: "Triệu tấm khiên KIM LOẠI BẠC THỰC THỂ lơ lửng phát tiếng ngân trầm như chuông cồng khi đỡ bùa uy lực lớn của Dumbledore (Voldemort dùng tại Atrium Bộ Pháp thuật 20/06/1996)."

S14_Skurge:             { type: "Charm", pron: "SKURJ", light: "Bọt khí xanh lục", src: "[T6:CoS Game]", mech: "Dọn sạch ngoại chất ma (ectoplasm) & xua hoảng sợ bóng ma (KHÁC Scourgify chính sử!)." }
S15_Slippery_Jinx:      { type: "Jinx", inc: "(Unnamed)", src: "[T6]", mech: "Làm đồ vật/mặt sàn trơn tuột không cầm nắm/đứng vững." }

S16_Slugulus_Eructo:
  name: "Slug-Vomiting Charm" | type: "Jinx / Hex" | pron: "SLUG-yoo-lus eh-RUK-toh" | light: "Xanh lục" | src: "[T1:CoS7 + T4 ('Eat slugs!') + T6 (câu chú)]"
  mech: "Ép nạn nhân nôn ợ sên trần khổng lồ nhầy nhụa liên tục ~10 phút rồi giảm dần tự hết (0 phản chú dứt ngay). 09/1992: Ron bắn Draco bằng đũa gãy dán Spellotape -> nổ phản trúng chính bụng mình!"

S17_Smokescreen_Ref:    { ref: "Fumos / Fumos Duo (vần F)." }
S18_Snufflifors:        { type: "Transfiguration", src: "[T6:Game]", mech: "Biến sách (nhất là sách cắn!) thành chuột nhắt chạy quanh vô hại." }

S19_Sonorus:
  type: "Charm (Amplifying)" | pron: "soh-NOHR-us" | etym: "Latin sonorus" | move: "Chĩa đầu đũa vào cổ họng" | src: "[T1:GoF8/DH]"
  mech: "Phóng đại giọng nói vang khắp sân vận động hoặc cả lâu đài (Ludo Bagman 1994, Dumbledore, Voldemort 1998). Phản chú duy nhất hạ giọng: Quietus."

S20_Spider_Conjuring:   { type: "Conjuration", inc: "(Unnamed)", src: "[T6]", mech: "Triệu đàn nhện sống (khắc chế: Arania Exumai)." }
S21_Spongify:           { name: "Softening Charm", type: "Charm (SGK Năm 1)", pron: "SPUN-jih-fye", src: "[T2:PM + T6]", mech: "Làm bề mặt cứng (đá, thảm, sàn, giáp) mềm đàn hồi như bọt biển để bật nhảy cao hoặc giảm chấn." }
S22_Squiggle_Quill:     { type: "Transfiguration", src: "[T6]", mech: "Biến bút lông ngỗng thành con giun ngoe nguẩy (biệt danh/nhánh của Vermiculus)." }
S23_Stealth_Sensoring:  { type: "Charm (Detection)", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Báo động ngay khi có người cải trang/tàng hình đi qua hành lang/cửa (Umbridge ếm văn phòng 1995-96)." }
S24_Steleus:            { type: "Jinx / Hex", pron: "STEH-lee-us", light: "Vòng tròn xanh lục", src: "[T6]", mech: "Gây hắt xì hơi liên hồi phá nhịp niệm chú đối thủ." }

S25_Stinging_Hex_Jinx:
  type: "Hex / Jinx" | inc: "(Unnamed)" | src: "[T1:OotP26, DH22]"
  mech: "Lực nhẹ: đau rát như ong đốt, vệt đỏ (Harry vô tình bắn trượt mặt Snape OP26). Lực tối đa: phồng rộp sưng biến dạng hoàn toàn khuôn mặt đến mức không nhận diện được danh tính nhiều giờ (Hermione bắn mặt Harry trước khi bọn Snatchers ập tới 03/1998 DH22!). Nâng cấp Hắc ám: Frequensting (vần F)."

S26_Stretching_Jinx:    { type: "Jinx", inc: "(Unnamed)", src: "[T1:HBP]", mech: "Kéo dài tay chân/cơ thể bất thường (Molly đùa Harry & Ron lớn nhanh như bị ếm bùa này)." }

S27_Stupefy:
  name: "Stunning Spell" | type: "Charm (Combat Core)" | pron: "STOO-puh-fye" | light: "ĐỎ THẪM chói lòa" | counter: "Rennervate" | src: "[T1:GoF/OotP/HBP/DH + HP Lexicon]"
  rules_4: "(1) Đánh bất tỉnh mất ý thức tức thì (khác Petrificus Totalus vẫn tỉnh!) | (2) Kháng phép ở sinh vật da dày & nửa Khổng lồ: 4 tia Stupefy của nhân viên Bộ bắn trúng Hagrid đều BẬT DỘI NGƯỢC (OotP31); Rồng cần >=6 phù thủy bắn đồng loạt (GoF19) | (3) CỘNG DỒN GÂY TỬ VONG: 4 tia trúng thẳng ngực Minerva McGonagall (19/06/1996, OotP31) suýt giết bà, phải cấp cứu St. Mungo! | (4) Chặn được vật thể bay lao tới (vô hiệu trước Avada Kedavra)."

S28_Surgito:
  type: "Counter-charm" | pron: "SUR-jee-toh" | etym: "Latin surgito (hãy tỉnh dậy)" | src: "[T3:FB2]"
  mech: "Giải bùa mê tâm trí/tình ái làm nạn nhân tỉnh táo lại (1927 Paris: Newt giải bùa mê của Queenie lên Jacob Kowalski)."

S29_Switching_Spell:
  type: "Transfiguration (Năm 3-4)" | inc: "(Unnamed)" | src: "[T1:GoF15/20, OotP]"
  mech: "Hoán đổi đồng thời 2 vật hoặc 2 bộ phận cơ thể (đòi hỏi tập trung song song: Neville làm lỗi khiến TAI MÌNH mọc gắn sang chậu XƯƠNG RỒNG!)."
```

## PHẦN T · U · V · W · X · Y · Z (`27 MỤC`)
```yaml
T01_Taboo:
  type: "Persistent National Dark Jinx" | inc: "(Unnamed)" | src: "[T1:DH9/11/20/22 + HP Lexicon]"
  mech: "Yểm lên 1 từ khóa (01/08/1997: Voldemort yểm lên chính tên 'Voldemort'). Ai đọc to từ đó lập tức: (1) Gửi thẳng tọa độ về Bộ/Snatchers; (2) PHÁ SẬP TOÀN BỘ KẾT GIỚI CẤP THẤP–TRUNG (Protego Totalum, Salvio Hexia, Repello Muggletum, Muffliato, Cave Inimicum). KHÔNG phá nổi Fidelius Charm (Tử thần chỉ bao vây ngoài cửa Grimmauld Place chứ không thấy/vào được!)."
  log:  "01/08/1997: Tottenham Court Road (Dolohov & Rowle) | 03/1998: Trong lều bảo vệ (Greyback bắt bộ ba về Phủ Malfoy) | Kingsley Shacklebolt suýt bị phục kích chết khi lỡ gọi tên (DH22)."

T02_Tarantallegra:
  name: "Dancing Feet Spell" | type: "Charm / Jinx" | pron: "ta-RON-ta-LEG-gra" | etym: "Ý tarantella + allegro" | counter: "Finite Incantatem" | src: "[T1:CoS11, OotP35]"
  mech: "Ép đôi chân co giật nhảy múa điên cuồng mất thăng bằng (khác Locomotor Wibbly làm chân mềm khuỵu!). Draco lên Harry (12/1992); Dolohov lên Neville tại Sở Bí Mật (20/06/1996)."

T03_Teacup_to_Tortoise: { type: "Transfiguration (Năm 3)", inc: "(Unnamed)", src: "[T1:PoA]", mech: "Biến tách/ấm trà thành rùa sống (lỗi: rùa còn quai cầm hoặc phun hơi nước nóng từ mũi!)." }
T04_Teeth_Straighten:   { type: "Healing / Charm", inc: "(Unnamed)", src: "[T1:GoF]", mech: "Chỉnh đều răng không cần niềng Muggle (tương cận cách bà Pomfrey thu gọn răng Hermione sau Densaugeo)." }
T05_Tentaclifors:       { type: "Transfiguration / Hex", src: "[T6:Game]", mech: "Biến đầu mục tiêu thành chùm xúc tu bạch tuộc." }

T06_Tergeo:
  name: "Wiping Spell" | type: "Charm (Cleaning/First Aid)" | pron: "TUR-jee-oh" | etym: "Latin tergeo (lau sạch)" | src: "[T1:HBP8, DH]"
  mech: "HÚT THẲNG vết máu khô, mực đổ, bụi bẩn biến mất vào đầu đũa như máy hút bụi (khác Scourgify tạo bọt xà phòng). Hermione hút máu trên mặt Harry sau khi Draco giẫm gãy mũi (09/1996) & dọn bụi Grimmauld Place (1997)."

T07_Titillando:         { type: "Hex", pron: "tih-tih-LAN-doh", src: "[T6:TCG]", mech: "Cù lét dữ dội đồng thời làm suy yếu phòng thủ (mạnh hơn Rictusempra)." }
T08_Toenail_Growing:    { type: "Hex", inc: "(Unnamed)", creator: "Severus Snape (Hoàng tử Lai)", src: "[T1:HBP12]", mech: "Móng chân mọc dài ngoằng phá rách giày/vớ (Harry lỡ thử lên Crabbe 1996-97)." }
T09_Transmogrifian:     { type: "Dark Curse (Độ xác thực tranh cãi do Lockhart kể)", inc: "(Unnamed)", src: "[T1:CoS9]", mech: "Lockhart khoác lác biết phản nguyền chữa lời nguyền tra tấn chí mạng này khi thấy Bà Norris hóa đá (thực tế Bà Norris bị mắt Basilisk)." }
T10_Trip_Jinx:          { type: "Jinx", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Làm chân tự vấp/chéo nhau ngã sấp mặt (Draco bắn lén Harry từ sau hành lang tầng 1 1996)." }
T11_Twitchy_Ears_Hex:   { type: "Hex", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Hai lỗ tai co giật rung liên hồi (bùa nghịch trước kỳ O.W.L.)." }

U01_Unbreakable_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:GoF37]"
  mech: "Yểm lên kính/bình khiến bất khả đập vỡ vật lý (Hermione ếm lọ thủy tinh nhốt Rita Skeeter lốt bọ hung để ả không dám biến lại thành người kẻo tự ép chết!)."

U02_Unbreakable_Vow:
  type: "Binding Magic Ritual" | inc: "(Thỏa thuận 3 bên)" | src: "[T1:HBP2]"
  mech: "3 vai: Người lập thề + Người nhận thề (nắm chặt tay phải) + Người kết nối (Bonder đặt đũa lên 2 bàn tay -> mỗi điều khoản quấn 1 sợi lửa mảnh đỏ rực quanh cổ tay). Phá thề = CHẾT NGAY LẬP TỨC không cứu được. Hè 1996 (Spinner's End): Snape lập 3 lời thề với Narcissa (Bellatrix làm Bonder)."

U03_Unsupported_Flight:
  type: "High Dark Magic" | inc: "(Không câu chú — Ý chí ma lực thuần)" | src: "[T1:DH4/30 + T3:Q8]"
  mech: "Bay tự do dạng người không cần chổi/thảm/thú (phá vỡ định luật 1000 năm!). Duy nhất 3 phù thủy sở hữu trong toàn vũ trụ: Lord Voldemort (phát minh, bay như khói đen 27/07/1997), Severus Snape (được truyền lại, nhảy cửa sổ bay thoát 01/05/1998) & Delphini Riddle [T3:Q8]."

V01_Ventus:             { variants: "Ventus / Ventus Duo", type: "Jinx", pron: "VEN-tus", etym: "Latin ventus (gió)", src: "[T3:FB2 + T6]", mech: "Phóng luồng gió xoáy hình nón cực mạnh đẩy ngã/thổi bụi khói (Newt tại Paris 1927; Duo lực gấp đôi)." }
V02_Vera_Verto:         { type: "Transfiguration", pron: "vair-uh VAIR-toh", move: "Gõ 3 cái lên con vật", src: "[T4:CoS Film]", mech: "Biến động vật nhỏ thành ly nước thủy tinh (đũa gãy của Ron biến Scabbers thành ly có lông & đuôi!)." }
V03_Verdillious:        { type: "Charm / Duelling", etym: "Latin viridis (xanh lục)", src: "[T6:TCG]", mech: "Phóng tia lửa xanh lục gây sát thương nhẹ (họ hàng Green Sparks)." }
V04_Verdimillious:      { variants: "+ Duo", type: "Charm (Detection/Combat)", pron: "ver-dih-MILL-ee-us", light: "Sét/Tia xanh lục", src: "[T6:PS/CoS Game]", mech: "Đẩy bật mục tiêu yếu & làm hiện nguyên hình đồ vật/công tắc bị Hắc ám che giấu." }
V05_Vermiculus:         { type: "Transfiguration", src: "[T6]", mech: "Biến vật nhỏ thành sâu/giun ngoe nguẩy." }
V06_Vermillious:        { type: "Charm (Signal/Duel)", pron: "ver-MILL-ee-us", light: "Tia lửa ĐỎ TƯƠI", src: "[T6:TCG]", mech: "Bắn tia đỏ báo vị trí khẩn (đối ứng Periculum & Green Sparks)." }
V07_Vipera_Evanesca:    { type: "Vanishment / Counter-spell", pron: "vee-PAIR-ah ev-ah-NES-kah", src: "[T4:CoS Film]", mech: "Đốt tan con rắn triệu hồi từ Serpensortia thành tro khói đen (Sách gốc Q2 Snape không đọc câu chú!)." }

V08_Vulnera_Sanentur:
  type: "Healing Counter-Curse" | pron: "vul-NEH-rah sah-NEN-tur" | etym: "Latin vulnera (vết thương) + sanentur (cầu mong chữa lành)" | creator: "Severus Snape" | src: "[T1:HBP24 (không ghi chữ) + T4:HBP Film (câu chú)]"
  mech: "Phản chú DUY NHẤT trị vết chém Sectumsempra — bắt buộc ngâm nga như bài ca trầm buồn ĐÚNG 3 LẦN LIÊN TIẾP: (1) Chặn dòng máu -> (2) Rửa sạch tà ma & kéo khép miệng vết thương -> (3) Hàn gắn mô da liền lạc. KHÔNG mọc lại bộ phận đã đứt lìa (tai George!)."

W01_Waddiwasi:
  type: "Charm / Jinx" | pron: "wah-dee-WAH-see" | src: "[T1:PoA7]"
  mech: "Bật bung vật nhỏ mềm đang nhét kẹt và bắn vọt như viên đạn tới mục tiêu (09/1993: Lupin bắn cục kẹo cao su trong ổ khóa bay thẳng vào lỗ mũi trái của Peeves!)."

W02_Washing_Up_Spell:   { type: "Charm (Household)", inc: "(Unnamed)", src: "[T1:CoS]", mech: "Khiến chén đĩa, nồi vạc trong chậu tự cọ rửa, tráng sạch & xếp khô (Molly Weasley)." }
W03_Weaponised_Library: { type: "Protective Enchantment", inc: "(Unnamed)", src: "[T3:Q8]", mech: "Kệ sách văn phòng Bộ trưởng Hermione năm 2020 — sách tự bay tấn công & giam nhốt kẻ đột nhập giải sai câu đố chữ (bảo vệ Prototype Time-Turner)." }
W04_White_Sparks_Ref:   { ref: "Baubillious (vần B)." }

W05_Wingardium_Leviosa:
  name: "Levitation Charm" | type: "Charm (Năm 1)" | pron: "Wing-GAR-dium Levi-O-sa (nhấn GAR, CẤM đọc levi-oh-SAR!)" | move: "Swish and Flick (Vẫy mượt cổ tay rồi hất nhẹ)" | creator: "Jarleth Hobart (16/07/1544)" | src: "[T1:PS10 + T2:BoS]"
  history_1544: "Hobart tưởng mình phát minh cách tự bay không chổi -> nhảy khỏi mái nhà thờ trước Chưởng lão Wizengamot, đứng lơ lửng 3 phút 0 nhích đi đâu được -> tưởng quần áo nặng quá nên cởi sạch đồ trên không -> rơi 10ft trần truồng gãy 16 cái xương (vì bùa chỉ nâng quần áo!). Lần 2 nâng mũ Chưởng lão lại lỡ nhấc luôn bộ tóc giả hói!"
  mech_and_limits: "Nâng & điều khiển quỹ đạo bay tự do đồ vật từ lông chim tới chùy Troll khổng lồ (Ron Halloween 1991). KHÔNG điều khiển mượt trực tiếp người lớn tự bay; bỏ đũa bắn phép khác vật lập tức rơi xuống (khác Levioso [HL]). Đọc sai âm dễ phản họa (như Baruffio đọc 'f'->'s' bị trâu rừng đè ngực!)."

XYZ_Canonical_Audit:
  status: "0 BÙA CHÚ CHÍNH THỐNG trong vần X, Y, Z xuyên suốt 7 sách gốc, Q8, FB, Pottermore & HP Wiki (tính tới 2026). Mọi câu chú kiểu Xylofors/Yew/Zippus đều là 100％ fanon bị chặn."
```
