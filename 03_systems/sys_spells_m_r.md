---
shard_id: "sys_spells_m_r"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Meteolojinx", "Mimblewimble", "Mobiliarbus", "Mobilicorpus", "Molliare", "Morsmordre", "Muffliato", "Nebulus", "Nox", "Obliviate", "Obscuro", "Oppugno", "Oscausi", "Petrificus Totalus", "Piertotum Locomotor", "Point Me", "Portus", "Prior Incantato", "Protego", "Quietus", "Reducto", "Relashio", "Rennervate", "Reparo", "Repello", "Revelio", "Rictusempra", "Riddikulus"]
timeline_locks:
  - "1484: Hannah Cockleford dùng Protego tại Poppleton cứu Edmund Gaddlegate (Earl of Paunchley hóa tâm thần 'Hairy Cyril')"
  - "1562-1649: Mnemone Radford phát triển Memory Charms -> Obliviator đầu tiên của Bộ"
  - "1754: Orabella Nuttley sáng chế Reparo sửa Đấu trường La Mã Colosseum | 1820: Elliot Smethwyck tạo Cushioning Charm"
  - "1927 [T3:FB2]: Newt dùng Papyrus Reparo (bưu thiếp Tina->Queenie); Grindelwald dùng Protego Diabolica tại Paris"
  - "1994-1998: Morsmordre, Priori Incantatem (24/06/1995), Piertotum Locomotor (02/05/1998), Reparo sửa đũa Harry"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `M · N · O · P · Q · R` (`55 MỤC RIÊNG BIỆT`)

## PHẦN M · N · O (`21 MỤC`)
```yaml
M01_Meteolojinx_Recanto:
  type: "Counter-charm" | pron: "mee-tee-OH-loh-jinks reh-KAN-toh" | etym: "Hy Lạp meteōros + jinx + Latin recanto" | src: "[T1:DH13]"
  mech: "Chấm dứt hiện tượng thời tiết phép thuật (mưa, gió, sấm) trong nhà/phạm vi hẹp (0 chặn bão tự nhiên diện rộng)."
  log:  "02/09/1997: Arthur dặn Ron (lốt Reginald Cattermole) dùng làm tạnh cơn mưa trong văn phòng Yaxley."

M02_Mimblewimble:
  name: "Tongue-Tying Curse" | type: "Curse" | pron: "MIM-bull-WIM-bull" | src: "[T1:DH + T2:Lockhart]"
  mech: "(1) Thắt nút đầu lưỡi nạn nhân khiến không thể nói rõ hay đọc đúng câu chú tiếp theo (Lockhart khen cực lợi khi đấu tay đôi). (2) Dạng bẫy bảo mật tại Grimmauld Place 1997: khóa lưỡi Snape/kẻ không mời hễ định hé lộ địa chỉ."
  diff: "KHÁC Langlock (dán phẳng lưỡi lên vòm họng) & Babbling Curse (nói nhảm liên hồi)."

M03_Mobiliarbus:
  type: "Charm" | pron: "MOH-bil-ee-AR-bus" | etym: "Latin mobilis + arbor" | src: "[T1:PoA10]"
  mech: "Nâng cây/chậu cây cách đất vài tấc và lướt nhẹ theo mũi đũa."
  log:  "12/1993 (Quán Ba Cây Chổi): Hermione nhích chậu cây thông Noel che Harry dưới gầm bàn."

M04_Mobilicorpus:
  type: "Charm" | pron: "MOH-bil-ee-KOR-pus" | etym: "Latin mobilis + corpus" | src: "[T1:PoA19]"
  mech: "Nâng cơ thể người bất tỉnh/bị trói cách đất vài tấc treo như con rối vô hình để di chuyển theo mũi đũa."
  log:  "06/1994: Sirius Black di chuyển Snape bất tỉnh từ Lều Hét về Hogwarts (cố ý để đầu Snape cụng trần hầm!)."

M05_Molliare:
  name: "Cushioning Charm" | type: "Charm" | pron: "mol-ee-AR-ay" | etym: "Latin mollire (làm êm)" | creator: "Elliot Smethwyck (1820)" | src: "[T1:QA + T6]"
  mech: "Tạo tấm đệm vô hình êm ái trên cán chổi bay (chấm dứt nạn ê mông/trĩ thời Trung cổ); cũng yểm sàn giảm chấn khi ngã."

M06_Morsmordre:
  name: "Dark Mark Summoning" | type: "Dark Arts / Conjuration" | pron: "morz-MOR-dreh" | etym: "Pháp cổ mors (chết) + mordre (cắn)" | light: "Xanh lục rực rỡ" | creator: "Lord Voldemort" | src: "[T1:GoF9, HBP27]"
  mech: "Bắn lên trời hình Đầu Lâu lửa sao xanh lục có Rắn thò khỏi miệng làm lưỡi — treo trên ngôi nhà vừa có người bị Tử thần Thực tử giết (chỉ nhóm thân cận biết)."
  counter: "(Dark Mark Counter-curse); bóng dư từ Prior Incantato xóa bằng Deletrius."
  log:  "08/1994: Crouch Jr. dùng đũa Harry bắn ở Cúp Thế giới | 30/06/1997: Gibbon bắn trên Tháp Thiên văn dụ cụ Dumbledore về trúng bẫy."

M07_Mucus_ad_Nauseam:
  name: "Curse of the Bogies" | type: "Curse / Jinx" | pron: "MYOO-kus ad NAW-zee-um" | src: "[T1:PS9 (tên) + T6 (câu chú)]"
  mech: "Gây cảm lạnh nặng, hắt hơi & sổ mũi đàm dãi xối xả tới suy kiệt. Giải: Counter-curse riêng hoặc Pepperup Potion."

M08_Muffliato:
  type: "Charm (Chưa cấp phép Bộ)" | pron: "muf-flee-AH-toh" | etym: "Anh muffle" | creator: "Severus Snape (Hoàng tử Lai)" | src: "[T1:HBP12/19, DH13/14]"
  mech: "Bơm tiếng ù vo ve không rõ nguồn vào tai người đứng gần để nói chuyện kín ngay trong cùng căn phòng (nhược điểm: người nhạy cảm vẫn nhận ra mình bị ù tai!). Khác Imperturbable Charm chắn âm trên cửa/tường."
  log:  "HBP19: Harry ếm lên VĂN PHÒNG BÀ POMFREY để bà không nghe Kreacher & Dobby đánh nhau | DH13: hành lang Bộ dưới thời Voldemort im ắng như bị ếm Muffliato | DH14+: Hermione ếm bảo vệ lều cắm trại."

M09_Multicorfors:       { type: "Transfiguration / Charm", pron: "mul-tih-KOR-fors", src: "[T6:Game]", mech: "Đổi tức thì màu & kiểu trang phục đang mặc." }
N01_Nebulus:            { type: "Charm (Weather)", pron: "NEB-yoo-lus", etym: "Latin nebula", src: "[T3:FB2]", mech: "Phủ màn sương mù dày đặc cả khu phố/cầu để ẩn thân (1927: Dumbledore gặp bí mật Newt giữa London)." }
N02_Nox:                { type: "Counter-charm", pron: "NOCKS", etym: "Latin nox (đêm)", creator: "Levina Monkstanley (1772)", src: "[T1:PoA + T2:BoS]", mech: "Phản chú duy nhất tắt ngay ánh sáng Lumos ở đầu đũa." }
N03_Nose_Biting_Teacup: { type: "Charm (Prank)", inc: "(Unnamed)", src: "[T1:CoS/HBP]", mech: "Tách trà tự chồm lên cắn chặt mũi người uống (đồ cấm Bộ hay tịch thu)." }

O01_Obliteration_Charm:
  type: "Charm (Concealment)" | inc: "(Unnamed)" | src: "[T1:OotP/DH16]"
  mech: "Xóa sạch dấu chân & dấu vết vật lý trên tuyết/bùn/bụi (khắc chế truy dấu Track_Age). Hermione dùng năm 1995 & tại Godric's Hollow 12/1997."

O02_Obliviate:
  name: "Memory Charm" | type: "Charm (Mind Magic)" | pron: "oh-BLI-vee-ate" | etym: "Latin oblivisci (quên)" | pioneer: "Mnemone Radford (1562-1649, Obliviator đầu tiên của Bộ Anh)" | src: "[T1 + T2 + T3]"
  mech: "XÓA SẠCH khoảng ký ức có thật (khác False Memory Charm vốn CẤY ký ức giả!). Dùng thường xuyên bởi Obliviators để giữ Đạo luật Bảo mật."
  limits_and_risks: "(1) Quá tay gây hỏng não vĩnh viễn (Crouch Sr. lên Bertha Jorkins -> đầu óc 'rò như rổ') | (2) Phản phệ đũa gãy xóa sạch 100％ ký ức suốt đời (Lockhart 05/1993 -> nằm khoa Janus Thickey St. Mungo) | (3) Phá vỡ được bằng tra tấn/Hắc ám cực mạnh nhưng làm tan nát trí não nạn nhân (Voldemort moi tin từ Bertha 1994) | (4) Một số Muggle đôi khi 'thoát' các đợt xóa ký ức diện rộng (Blenheim Stalk, Muggles Who Notice)."
  canon_log: "Nhân chứng vụ Pettigrew giết 12 Muggle (PA10) | Loch Ness Monster (Kelpie) quá đông Muggle thấy không xóa xuể | 08/1994: ông quản lý bãi trại Roberts bị xóa ký ức 10 LẦN MỖI NGÀY (GF7, GF9) | 07/1996 (HBP1): Bộ bí mật xóa ký ức Tổng thống một nước ngoài quên gọi cho Thủ tướng Anh! | 08/1997: Hermione xóa ký ức Dolohov & Rowle tại Tottenham Court Road."

O03_Obscuro:
  type: "Charm / Conjuration" | pron: "ob-SKOO-roh" | etym: "Latin obscurare" | src: "[T1:DH + T3:Q8]"
  mech: "Triệu dải vải đen buộc kín mắt mục tiêu (dùng được lên cả Chân dung: 1997 Hermione bịt mắt tranh Phineas Nigellus mỗi khi lấy khỏi túi hỏi tin)."

O04_Oculus_Reparo:      { type: "Charm", pron: "AHK-yoo-lus reh-PAH-roh", src: "[T4:PS/CoS Film]", mech: "Biến thể chỉ có trên phim sửa kính mắt Harry (Sách gốc & TV HBO dùng Reparo!)." }

O05_Oppugno:
  type: "Jinx" | pron: "oh-PUG-noh" | etym: "Latin oppugno (tấn công)" | src: "[T1:HBP14]"
  mech: "Ra lệnh cho vật thể/sinh vật nhỏ trí tuệ thấp đang có sẵn lập tức lao vào tấn công mục tiêu. 11/1996: Hermione niệm Avis triệu đàn chim sẻ rồi quát 'Oppugno!' tấn công Ron khi thấy Ron hôn Lavender."

O06_Orbis:              { type: "Curse", pron: "OR-biss", src: "[T6:Game]", mech: "Tạo xoáy xanh lam hút đối thủ xuống đất rồi bắn bật ngược lên không." }
O07_Orchideous:         { type: "Conjuration", pron: "or-KID-ee-us", src: "[T1:GoF18]", mech: "Phóng bó hoa lan từ đầu đũa (11/1994: Ollivander kiểm tra đũa Viktor Krum)." }
O08_Oscausi:            { type: "Dark Charm", pron: "os-KAW-see", etym: "Latin os+clausus", src: "[T3:FB1]", mech: "Hàn liền da thịt biến mất hoàn toàn cái miệng nạn nhân gây ngạt & câm kinh dị (Graves/Grindelwald 1926)." }
O09_Owl_Proofing:       { type: "Charm", inc: "(Unnamed)", src: "[T1]", mech: "Ngăn cú lạ tự động tìm tới định vị chủ nhân." }
```

## PHẦN P · Q · R (`34 MỤC`)
```yaml
P01_Pack:               { type: "Charm", pron: "PACK", src: "[T1:OotP3]", mech: "Tự đóng gói hành lý vào rương (làm ẩu như Tonks 1995 thì đồ lao nhét vo cục hỗn độn!)." }

P02_Papyrus_Reparo:
  type: "Charm" | pron: "pah-PIE-rus reh-PAH-roh" | src: "[T3:FB2 — HP Lexicon verified!]"
  mech: "Biến thể Reparo ghép liền giấy da/bưu thiếp rách. 1927 (FB2): Newt Scamander dùng khôi phục tấm bưu thiếp bị xé rách Tina Goldstein gửi em gái Queenie!"

P03_Partis_Temporus:    { type: "Charm", pron: "PAR-tis tem-POH-rus", src: "[T4:HBP Film]", mech: "Rẽ khe hở tạm xuyên qua tường lửa/rào phép (Dumbledore rẽ Firestorm dẫn Harry thoát vòng vây Inferi)." }
P04_Permanent_Sticking: { type: "Charm", inc: "(Unnamed)", src: "[T1:OotP/HBP1]", mech: "Dán dính vĩnh viễn không tháo nổi bằng tay/bùa thường (tranh Walburga Black, áp phích Sirius, tranh Ulick Gamp tại Số 10 Phố Downing)." }
P05_Periculum:          { type: "Charm (Signal)", pron: "per-ih-KYOO-lum", light: "Pháo sáng ĐỎ THẪM", src: "[T1:GoF31]", mech: "Bắn pháo đỏ báo vị trí khẩn cấp/bỏ cuộc (24/06/1995: Harry cứu Fleur trong Mê cung; bản có câu chú của Red Sparks)." }
P06_Peskipiksi:         { type: "Fake / Nonsense", pron: "PES-kee-PIK-see pes-ter-NOH-mee", src: "[T1:CoS6]", mech: "Câu vè Lockhart bịa ra trước bầy Pixies -> vô hiệu 100％." }

P07_Petrificus_Totalus:
  name: "Full Body-Bind Curse / Body Freezing Spell" | type: "Curse" | pron: "peh-TRI-fi-kus toh-TAH-lus" | etym: "Latin petra+factus+totus" | src: "[T1:PS16, OotP, HBP, DH + T2:Vindictus Viridian]"
  mech: "Đông cứng toàn thân ép thẳng hai tay chân sát sườn đổ rầm xuống sàn. KHÁC Stupefy: nạn nhân VẪN TỈNH TÁO 100％ (nghe, thấy, đảo mắt được) nhưng không cử động/nói được. Tự giải khi người ếm chết (Dumbledore ếm không lời lên Harry đêm 30/06/1997 -> tan ngay lúc cụ rơi khỏi tháp!)."
  log:  "1992: Hermione ếm Neville | 1996: Harry ếm Dolohov | 09/1996: Draco ếm Harry trên tàu rồi giẫm gãy mũi."

P08_Piertotum_Locomotor:
  type: "Charm (Animation)" | pron: "pee-air-TOH-tum loh-koh-MOH-tor" | etym: "Latin petra+totum+locomotor" | src: "[T1:DH30]"
  mech: "Thổi sinh khí chiến đấu vào toàn bộ tượng đá & áo giáp công trình bảo vệ lâu đài."
  log:  "02/05/1998: McGonagall gọi đạo quân tượng đá Hogwarts chiến đấu ('Ta luôn muốn được dùng câu chú đó!')."

P09_Placement_Charm:    { type: "Charm", inc: "(Unnamed)", src: "[T1/T2]", mech: "Đặt/giữ vật hoặc chế ngự sinh vật (khớp dây cương Kelpie) đúng vị trí." }
P10_Point_Me:           { name: "Four-Point Spell", type: "Charm", pron: "POINT ME", src: "[T1:GoF31]", mech: "Đặt đũa nằm phẳng trên lòng bàn tay đọc chú -> xoay chỉ chính xác hướng BẮC (Hermione dạy Harry trước Mê cung 1995)." }

P11_Portus:
  type: "Charm (Transport — Kiểm soát gắt Tầng 6 Bộ)" | pron: "POR-tus" | light: "Lóe xanh lam 1 giây rồi tắt" | src: "[T1:OotP36]"
  mech: "Biến vật vô tri thành Khóa Cảng (Portkey) hẹn giờ hoặc chạm kích hoạt; cảm giác móc sắt giật sau rốn. Xuyên qua rào chống Độn thổ Hogwarts khi Hiệu trưởng tạo (Dumbledore tạo từ mảnh đầu tượng vàng ở Atrium Bộ 20/06/1996)."

P12_Prior_Incantato_vs_Priori_Incantatem:
  Prior_Incantato:   "Câu chú (prye-OR in-can-TAH-toh): gõ đầu đũa ép cây đũa mục tiêu phun bóng khói xám bùa CUỐI CÙNG nó vừa niệm (Amos Diggory soi đũa Harry 08/1994 -> xóa bóng bằng Deletrius)."
  Priori_Incantatem: "HIỆN TƯỢNG HIẾM (KHÔNG phải câu chú!): khi 2 đũa CHUNG LÕI SONG SINH (2 sợi lông Fawkes của Harry & Voldemort 24/06/1995) va chạm -> khóa vòm tia vàng, ý chí mạnh hơn ép đũa đối thủ nôn ngược bóng ma các phép theo thứ tự ngược thời gian (Cedric -> Frank Bryce -> Bertha -> Lily -> James)."

P13_Protean_Charm:
  type: "Charm (N.E.W.T. Level)" | inc: "(Unnamed)" | etym: "Thần biển Proteus" | src: "[T1:OotP19 + T2:JKR]"
  mech: "Liên kết vật gốc với hàng loạt bản sao — vật gốc đổi chữ/hình/nhiệt -> mọi bản sao nóng lên báo hiệu & đổi theo y hệt (đồng Galleon giả D.A. 1995; Dấu hiệu Hắc ám trên tay Tử thần Thực tử!)."

P14_Protego_6_Tiers:
  1_Protego:           "Shield Charm (pro-TAY-goh) [T1 + T2:BoS] | Lá chắn vô hình phản/chặn chú phá, bùa ác, lời nguyền vừa & vật thể (VÔ HIỆU trước Avada Kedavra!). Lịch sử 1484 (Poppleton): Hannah Cockleford cứu cậu bé gãy chân Edmund Gaddlegate bằng Protego hất văng Earl of Paunchley bị ngựa đè -> gã tỉnh dậy tưởng mình là con lừa tên 'Hairy Cyril'! 1927 (CG56): Grimmson dựng vòm chặn Obscurus Credence; 1996 (OP26): Harry phản ngược Legilimency của Snape!"
  2_Protego_Duo:       "[T6] Cường hóa đơn mục tiêu mạnh hơn."
  3_Protego_Totalum:   "[T1:DH14] Lá chắn khu vực bảo vệ lều/nhà dài hạn (ghép Salvio Hexia, Repello Muggletum, Muffliato)."
  4_Protego_Horribilis: "[T1:DH30] Khiên chống Ma thuật Hắc ám diện rộng lên công trình (Flitwick ếm Hogwarts 02/05/1998)."
  5_Protego_Maxima:    "[T4:DH2 Film] Vòm khiên khổng lồ ghép + Fianto Duri + Repello Inimicum (bị Voldemort cầm Elder Wand đánh vỡ)."
  6_Protego_Diabolica: "[T3:FB2] Vòng Lửa Xanh–Đen tối thượng của Grindelwald (Paris 1927): đồng minh trung thành bước qua bình an, kẻ nghi ngờ (như Krall!) bị thiêu thành tro tức thì; biến thành rồng lửa suýt hủy diệt Paris (cần Flamel + Tina + Newt + Theseus + Yusuf hợp lực Finite Incantatem!)."

P15_Pullus:             { type: "Transfiguration / Jinx", src: "[T6:Game]", mech: "Biến tạm đối thủ thành gà/ngỗng." }
P16_Pus_Squirting_Hex:  { type: "Hex", inc: "(Unnamed)", src: "[T6]", mech: "Phụt dịch mủ vàng liên tục từ hai lỗ mũi." }

Q01_Quietus:
  type: "Counter-charm" | pron: "kwy-EH-tus" | etym: "Latin quietus (yên tĩnh)" | src: "[T1:GoF8]"
  mech: "Phản chú duy nhất của Sonorus — hạ giọng đang phóng đại về mức bình thường (KHÔNG làm câm như Silencio!). Ludo Bagman 1994 & Dumbledore."

R01_Redactum_Skullus:   { type: "Hex / Counter-charm", pron: "reh-DAK-tum SKULL-us", src: "[T6]", mech: "Thu nhỏ hộp sọ; phản chú trực tiếp của Engorgio Skullus." }
R02_Reducio:            { name: "Shrinking Charm", type: "Charm", pron: "reh-DOO-see-oh", src: "[T1:GoF14/DH]", mech: "Thu nhỏ vật/sinh vật; phản chú trực tiếp của Engorgio (Crouch Jr. thu nhỏ nhện 1994)." }

R03_Reducto:
  name: "Reductor Curse" | type: "Curse (Dark/Offensive)" | pron: "reh-DUK-toh" | light: "Xanh lam chói / Trắng" | src: "[T1:GoF/OotP/DH]"
  mech: "Nổ tan hoặc hóa tro bụi vật rắn (bàn, cửa sắt, hàng rào mê cung, kệ quả cầu tiên tri — không phá nổi Horcrux!)."
  log:  "1995 (GoF31): Harry đốt lỗ hàng rào Mê cung | 1996 (OotP): Parvati thổi tan bàn đồ Dark Detectors; Ginny & nhóm D.A. phá sập kệ Sảnh Tiên tri (OP35)."

R04_Refilling_Charm:    { type: "Charm", inc: "(Unnamed)", src: "[T1:HBP22]", mech: "Tự làm đầy chất lỏng đang vơi (hợp luật Gamp; 04/1997 Harry dùng không lời làm đầy liên tục 3 chai rượu mật ong chuốc say Hagrid & Slughorn)." }

R05_Relashio:
  name: "Revulsion Jinx" | type: "Jinx" | pron: "reh-LASH-ee-oh" | light: "Tia lửa nóng đỏ / Lóe tím [HP Lexicon]" | src: "[T1:GoF26, DH14/26]"
  mech: "Trên cạn: phóng tia lửa ép đối thủ buông tay hoặc đánh bung xích sắt (Hermione buộc Yaxley buông tay áo DH14; phá xích Mary Cattermole & Rồng Gringotts 1998). Dưới nước: phóng luồng NƯỚC SÔI đẩy bật Grindylow (Harry 24/02/1995)."

R06_Rennervate:
  name: "Reviving Spell" | type: "Charm (Healing)" | pron: "REN-er-vayte" | light: "Đỏ thẫm" | src: "[T1:GoF/HBP]"
  note: "Bản in đầu GoF từng viết nhầm 'Ennervate' -> JKR chính thức đổi thành 'Rennervate' từ các bản sau DH."
  mech: "Đánh thức người ngất do Stupefy (KHÔNG chữa chấn thương, mất máu hay ngủ Hắc ám như Drink of Despair!)."

R07_Reparifarge_Reparifors:
  Reparifarge: "[T2:PM] Untransfiguration (reh-PAR-i-farj): đảo ngược phép biến hình làm lỗi/dở dang về nguyên bản."
  Reparifors:  "[T6:HM] Healing (reh-PAR-i-fors): hóa giải bệnh/liệt/ngộ độc phép thuật nhẹ."

R08_Reparo:
  name: "Mending Charm" | type: "Charm (Năm 1)" | pron: "reh-PAH-roh" | creator: "Orabella Nuttley (<=1754, Văn phòng Dùng sai Pháp thuật)" | src: "[T1 + T2:BoS/PM]"
  history: "Năm 1754, Nuttley dùng & dạy đồng nghiệp sửa nguyên vẹn Đấu trường La Mã Colosseum sau khi cổ động viên đua chổi cho nổ tung!"
  limits_3: "(1) CHỈ dùng cho VẬT VÔ TRI (dùng lên người/thú gây sẹo vĩnh viễn!) | (2) KHÔNG phục hồi lõi phép đũa đã gãy (ngoại lệ DUY NHẤT: Đũa phép Cơm nguội sửa đũa gỗ nhựa ruồi của Harry — cũng là bùa cuối cùng Harry niệm trong 7 quyển!) | (3) Không sửa được Tủ Biến Mất phức tạp."

R09_Repello_Inimicum_Muggletum:
  Repello_Inimicum:  "[T4:DH2 Film] Đẩy lùi/thiêu rụi kẻ thù vượt vòm khiên (+ Protego Maxima + Fianto Duri)."
  Repello_Muggletum: "[T1:GoF/DH] Khiến Muggle tới sát ranh giới bỗng nhớ việc gấp mà quay đầu đi ngay (0 tác dụng với phù thủy/Squib; yểm Sân World Cup, Hogwarts, Durmstrang & lều cắm trại Q7)."

R10_Revelio:            { type: "Charm (Detection)", pron: "reh-VEH-lee-oh", src: "[T3:FB1 + T6:HL]", mech: "Lộ tẩy đồ ẩn, cửa bí mật, bùa che giấu & kẻ cải trang (12/1926 NY: Newt quét bóc trần lớp Biến hình Percival Graves -> Grindelwald!)." }
R11_Reverte:            { type: "Counter-charm", pron: "ree-VUHR-tay", src: "[T3:FB2]", mech: "Hoàn trả vật/cấu trúc về vị trí gốc (đối nghịch Circumrota; Leta Lestrange tại kho Bộ Pháp 1927)." }
R12_Rictusempra:        { name: "Tickling Charm", type: "Charm", pron: "rik-tus-SEM-prah", light: "Ánh bạc", src: "[T1:CoS11 + T4]", mech: "Cù lét điên cuồng làm suy yếu đối thủ (Harry bắn Draco tại CLB Đấu tay đôi 12/1992; bản phim Q2 thêm lực hất lộn nhào)." }

R13_Riddikulus:
  name: "Boggart-Banishing Spell" | type: "Charm (Defensive)" | pron: "rih-dih-KYOO-lus" | etym: "Latin ridiculus (lố bịch)" | src: "[T1:PoA7, OotP9]"
  mech: "CHỈ tác dụng lên ÔNG KẸ (Boggart)! BẮT BUỘC hình dung sẵn trong đầu 1 hình ảnh hài hước cụ thể (bùa không tự bịa thay!) -> tiếng cười giòn giã làm Ông Kẹ nổ tan thành khói."
  log:  "09/1993: Lupin dạy Năm 3 (Neville biến Snape mặc váy bà ngoại đội mũ kền kền) | 08/1995 (Grimmauld): Molly quá đau buồn trước xác người thân nên niệm trượt liên tiếp."

R14_Rose_and_Rowboat:
  Rose_Growth:   "[T6] Kích thích hoa hồng nở trang trí."
  Rowboat_Spell: "[T1:PS5] Hagrid gõ ô hồng làm thuyền gỗ tự lao rẽ sóng không cần chèo rời túp lều biển (31/07/1991)."
```
