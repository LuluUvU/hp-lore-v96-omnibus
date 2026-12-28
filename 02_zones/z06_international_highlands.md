---
shard_id: "z06_international_highlands"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (1890s Highlands | 1926 NY | 1927 Paris | 1932 Berlin/Bhutan | 1990s+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["quốc tế", "MACUSA", "New York", "Paris", "Place Cachée", "Berlin", "Bhutan", "Quế Lâm", "Ai Cập", "Romania", "Albania", "Highlands", "Feldcroft", "Cragcroft", "Hogsfield", "Irondale", "Marunweem", "/map"]
timeline_locks:
  - "1693: Thành lập MACUSA (Bắc Mỹ) | 1790: Lập Bộ Pháp thuật Pháp & ban hành Luật Rappaport (bãi bỏ 1965)"
  - "1890-1891 [T6:HL]: 11 Làng Cao nguyên Scotland (14 vùng Highlands) giữa cuộc nổi dậy yêu tinh Ranrok"
  - "1926-12 [T3:FB1]: Biến cố Obscurus tại New York | 1927 [T3:FB2]: Paris & Place Cachée | 1932 [T3:FB3]: Berlin, Quế Lâm & Bhutan"
  - "1993-1998: Nhà Weasley đi Ai Cập (hè 1993), Charlie ở khu bảo tồn Rồng Romania, Voldemort ẩn náu rừng Albania (1981-1994)"
cross_refs: ["02_zones/z00_route_net_matrix.md", "02_zones/z08_global_school_campuses.md", "04_factions/fac_ministry_justice_trace.md"]
---

# ĐỊA CHÍNH TRỊ PHÁP THUẬT TOÀN CẦU (6 CHÂU LỤC) & 11 LÀNG CAO NGUYÊN SCOTLAND (`1890s`)

## I. ĐỊA CHÍNH TRỊ PHÙ THỦY KHÁC BẢN ĐỒ MUGGLE
* **Vương quốc Pháp thuật Anh (`Wizarding Great Britain`):** Bộ Pháp thuật London và trường Hogwarts quản lý chung cả **Anh, Scotland, Wales lẫn toàn bộ đảo Ireland**; riêng môn Quidditch vẫn tách 4 hiệp hội & đội tuyển riêng.
* **Quốc gia Pháp thuật Độc lập Không Còn Trên Bản đồ Muggle:** **`Flanders`** và **`Transylvania`** tồn tại như các quốc gia độc lập có đại diện riêng *(từng đá trận Chung kết Cúp Thế giới đầu tiên năm 1473)*.
* **Tiểu quốc Siêu cường Pháp thuật:** **`Luxembourg`** (*Bigonville Bombers*) và **`Liechtenstein`** sở hữu ảnh hưởng chính trị – thể thao vượt xa diện tích Muggle, chứng tỏ mật độ dân số hoặc biên giới phép thuật rộng hơn bản đồ thường.

## II. HỒ SƠ ĐỊA LÝ 6 CHÂU LỤC (TỪ CẬN ĐẠI ĐẾN HIỆN ĐẠI)

### 1. Bắc Mỹ (Hoa Kỳ & Canada) — `MACUSA` & New York `1926`
```yaml
north_america_and_ny_1926:
  governance_and_currency: "MACUSA (thành lập 1693 sau vụ xử phù thủy Salem — sớm hơn Quốc hội No-Maj gần 1 thế kỷ; thể chế đơn viện, trụ sở tại Tòa nhà Woolworth Building, New York). Tiền tệ: Dragot (xu bát giác & tròn mệnh giá 1, 1/2, 1/4) và Sprink. Trường: Ilvermorny (Mount Greylock, Massachusetts)."
  legal_and_social_climate: "Gọi người phi phép thuật là No-Maj; chịu Luật Rappaport khắc nghiệt (1790–1965) cấm giao du/kết hôn với No-Maj (sau vụ lộ bí mật của Dorcus Twelvetrees) & cấm trẻ dưới 11t sở hữu đũa; xảy ra Đại nổi loạn Sasquatch năm 1892. Tổ tiên nhà Potter ở Mỹ là Abraham Potter nằm trong 12 Thần Sáng đầu tiên."
  ny_1926_key_sites:
    - "Woolworth Building (MACUSA): Đại sảnh khổng lồ giấu giữa tòa cao ốc Muggle, có buồng tử hình Death Potion dưới hầm và Nhà trẻ Phù thủy (Young Wizards Daycare Center) tận tầng 200."
    - "The Blind Pig: Quán rượu lậu ngầm dưới lòng đất New York do trùm chợ đen yêu tinh Gnarlak điều hành (trong kịch bản gốc JKR, Gnarlak sở hữu lậu 1 cây đũa phép; bản chiếu rạp cắt chi tiết này)."
    - "Tòa soạn nhà Henry Shaw (No-Maj), Nhà thờ Hội Salem Đệ Nhị (Mary Lou, Credence, Chastity, Modesty Barebone), Ngân hàng Steen National Bank, Vườn thú Trung tâm (Central Park Zoo), Căn hộ chị em Tina & Queenie Goldstein (bà chủ nhà Mrs. Esposito cấm đàn ông lên lầu!), Tiệm bánh ngọt của Jacob Kowalski (Lower East Side — bánh tạo hình Niffler, Occamy, Erumpent!)."
  sports_and_makers: "Mỹ chuộng bóng nổ Quodpot (Abraham Peasegood, TK 18) hơn Quidditch (Sweetwater All-Stars, Fitchburg Finches); Canada có Moose Jaw Meteorites, Haileybury Hammers, Stonewall Stormers. 4 Đại nghệ nhân Bắc Mỹ: Shikoba Wolfe, Johannes Jonker, Thiago Quintana, Violetta Beauvais."
```

### 2. Pháp & Tây Âu — `Place Cachée` & Bộ Pháp Thuật Pháp (`Paris 1927`)
```yaml
france_paris_1927:
  ministry_of_magic_france: "Ministère des Affaires Magiques de la France (lập năm 1790). Cổng khách nằm ở đài phun nước Wallace tại Quảng trường Place de Furstemberg (Quận 6, Paris — có bùa khóa chống Độn thổ thoát ra ngoài). Các cục chính: Bureau de la Justice Magique, Bureau des Magicommunications, Bureau des Aurors; Kho lưu trữ gia phả dưới hầm do bầy mèo đen MATAGOT canh giữ (hiền khi không bị tấn công, nhưng bị bắn phép lập tức hóa khổng lồ và nhân bản hàng loạt!)."
  currency_and_school: "Tiền tệ: Bezant. Trường: Beauxbatons Academy of Magic (dãy Pyrenees; tuyển học sinh Pháp, Bỉ, Hà Lan, Luxembourg, Tây Ban Nha, Bồ Đào Nha; thi O.W.L. Năm 6)."
  place_cachee_paris_shops: # Phố thương mại bí mật kiểu Belle Époque (giao lộ Rue Richer & Boulevard Voltaire)
    entrance: "Cổng nằm ngay trên phố Paris thật (không tách thành hẻm riêng như Hẻm Xéo) — đi qua bệ đá cao gắn TƯỢNG ĐỒNG NGƯỜI PHỤ NỮ MẶC ÁO CHOÀNG tự sống dậy vén vạt áo mở lối vào cho phù thủy."
    historic_shops_catalog:
      - "#38 Gaston McAaron (từ 1392 — dụng cụ Quidditch)"
      - "#39 Monsieur Sanfin Chaudrons (từ 1485 — tiệm vạc)"
      - "Tiệm Đồng phục Học viện Beauxbatons (từ 1586)"
      - "#36 Cosme Acajor Baguettes Magiques (từ 1614 — tiệm đũa phép nghệ nhân Cosme Acajor)"
      - "#44 Magillard Plumes & Tomes (từ 1614 — hiệu sách & bút lông)"
      - "Le Griffon Buveur / The Drinking Griffon (từ 1634 — quán rượu)"
      - "Odette Favre's Maison Fondée (từ 1861 — tiệm bánh kẹo ngọt)"
      - "#35 Dr. Aziz Branchiflore (tiệm độc dược, côn trùng & cao dưỡng bò sát)"
      - "Rammelle's Enchantée (tiệm kẹo) | Le Corbeau Mystique Animalerie (thú cưng/cú) | Bonnet Volant (nón phù thủy) | Oculus Regulus Opticiens (bán Spray Céleste pour les Yeux) | [WWoHP]: Le Café L'Air de la Sirène & Le Gobelet Noir."
    landmarks_1927: "Rạp xiếc Circus Arcanus (giam giữ Zouwu, Kappa, Oni, Firedrake & Nagini), Nghĩa trang Père-Lachaise & Hầm mộ gia tộc Lestrange (nơi Grindelwald niệm Protego Diabolica 1927), Nhà an toàn của Nicolas Flamel (665 tuổi năm 1991, sau ẩn dật tại Devon nước Anh cùng vợ Perenelle 658 tuổi)."
  western_europe_notes: "Đội Quidditch áo hồng Quiberon Quafflepunchers (Pháp), Braga Broomfleet (Bồ Đào Nha); kịch gia TK 15 Malecrit; triết gia Bertrand de Pensées-Profondes."
```

### 3. Đức, Bắc Âu, Đông Âu, Châu Á, Châu Phi, Nam Mỹ & Châu Đại Dương

| Khu Vực | Cơ Quan, Trường & Điểm Mốc Trọng Tâm | Sinh Thái, Văn Hóa & Sự Kiện Chính Sử |
| :--- | :--- | :--- |
| **Đức, Bắc & Đông Âu** | • **Bộ Pháp thuật Đức** (*Berlin*, Bộ trưởng *Anton Vogel* kiêm Chưởng lão ICW 1932; ngục ngầm *Erkstag*).<br>• **Bộ Na Uy** *(lưu thư Quidditch TK 12)* · **Bộ Bulgaria** (*Obalonsk* 1994).<br>• **Trường:** *Durmstrang* (cực Bắc Scandinavia) & *Koldovstoretz* (Nga). | • **Đức:** Rừng Đen (*Black Forest* — quê hương ác tinh *Erkling*); hãng chổi *Ellerby & Spudmore*; đội *Heidelberg Harriers*; tiệc ứng viên ICW 1932.<br>• **Bắc–Đông Âu:** Đường đua *Kopparberg–Arjeplog* (Thụy Điển); *Karasjok Kites* & thủy quái *Selma* (Na Uy); *Grodzisk Goblins* & *Josef Wronski* (Ba Lan); *Gorodok Gargoyles* (Litva); *Vratsa Vultures* & *Viktor Krum* (Bulgaria); **Khu bảo tồn Rồng Romania** (*Charlie Weasley* làm việc); **Rừng tối Albania** (nơi Voldemort ẩn náu 1981–1994, giấu Vương miện trước xưa & giết Bertha Jorkins 1994). |
| **Châu Á & Trung Đông** | • **Bộ Pháp thuật Trung Quốc** (*Liu Tao* tranh cử ICW 1932), **Bộ Tây Tạng** (giấu *Yeti*), Ấn Độ, Pakistan, Bangladesh, Iran, Mông Cổ.<br>• **Trường:** *Mahoutokoro* (đảo núi lửa *Minami Iwo Jima*, Nhật Bản). | • **Trung Quốc & Bhutan:** Rừng núi **Quế Lâm** quê hương **Kỳ Lân *Qilin*** (nghi lễ bầu cử *Walk of the Qilin* tại Bhutan 1932); nhà nghiên cứu *Quong Po*, thần thú *Zouwu*, Phượng hoàng & *Demiguise*.<br>• **Nhật Bản:** Đội *Toyohashi Tengu* (tục đốt chổi khi thua trận); thủy quái *Kappa* & quỷ *Oni*.<br>• **Nam Á & Trung Đông:** Văn hóa **Thảm bay (*Flying Carpets*)** thịnh vượng; tinh linh *Genie*; gia tộc thuần chủng gốc Trung Đông *Shafiq*. |
| **Châu Phi** | • Các chính quyền quốc gia & đại diện ICW (*Momolu Wotorson*).<br>• **Trường:** *Uagadou* (Dãy Núi Mặt Trăng, Tây Uganda — lớn nhất thế giới, phép tay không đũa). | • **Ai Cập:** Lăng mộ cổ yểm bẫy nguyền (Phá nguyền Gringotts **Bill Weasley** làm việc; gia đình Weasley du lịch hè 1993 bằng giải 700G; nơi Newt giải cứu Chim Sấm *Frank*; loài Nhân sư *Sphinx*).<br>• **Đông–Tây–Trung Phi:** Đội *Patonga Proudsticks* (Uganda), *Tchamba Charmers* (Togo), *Gimbi Giant-Slayers* (Ethiopia), *Sumbawanga Sunrays* (Tanzania); sinh vật *Nundu, Erumpent, Fwooper, Runespoor* (Burkina Faso), *Tebo* (Congo), *Sasabonsam* & cây *Shrivelfig* (Abyssinia/Ethiopia). |
| **Nam Mỹ & Châu Đại Dương** | • **Bộ New Zealand** (*Wellington*), Úc, Brazil, Peru, Argentina.<br>• **Trường:** *Castelobruxo* (rừng mưa Amazon, Brazil). | • **Nam Mỹ:** Tinh linh *Curupira* tóc đỏ bàn chân ngược; cường quốc Quidditch Peru (*Tarapoto Tree-Skimmers*); đoàn ICW kiểm soát rồng *Peruvian Vipertooth* cuối TK 19.<br>• **Châu Đại Dương & Thái Bình Dương:** Bộ tại Wellington che giấu tranh chạm khắc Maori TK 17 vẽ Quidditch; đội *Moutohora Macaws* (phượng hoàng *Sparky*); hoang mạc Úc (*Thundelarra Thunderers* vs *Woollongong Warriors*, bọ *Billywig*, rồng *Antipodean Opaleye*); đảo Fiji (cua lửa *Fire Crab* & tộc hóa cá mập *Dukuwaqa*). |

---

## III. `11` LÀNG CAO NGUYÊN SCOTLAND & `14` VÙNG HIGHLANDS (`1890s` · `[T6:HOGWARTS LEGACY]`)

*(Hiệu đính chuẩn xác: Cao nguyên quanh Hogwarts thời thập niên 1890 không chỉ có 8 mà gồm đủ **11 làng [`Hamlets`]** nằm rải rác trên **14 phân khu địa lý** — kết nối bằng mạng lưới **86 ngọn Lửa Floo** của Ignatia Wildsmith, 95 Thử thách Merlin, 14 Bàn Thiên văn & 30 tượng Ẩn hầu Demiguise!)*

| # | Tên Làng (`Hamlet`) | Phân Khu Địa Lý (`Region`) | Điểm Đặc Trưng, Nhân Vật & Kinh Tế Địa Phương (`1890s`) |
| :-: | :--- | :--- | :--- |
| 1 | **`Pitt-Upon-Ford`** | *North Ford Bog* (Đầm lầy Bắc) | Ngôi làng cực Bắc giáp đầm lầy sương mù, cửa ngõ vào vùng *North Ford Bog* nhiều bầy nhện & *Dugbog*. |
| 2 | **`Upper Hogsfield`** | *Hogsmeade Valley* (Bắc Hogsmeade) | Quê hương nhà dược sư **Dorothy Sprottle** (cùng chồng Aidan — từng cho chủ quán *Ba Cây Chổi* **Sirona Ryan** ở nhờ các mùa hè), gần cối xay nước. |
| 3 | **`Aranshire`** | *South Hogwarts Region* (Đông Nam lâu đài) | Làng nhỏ ven đồi sát ga Hogsmeade và bờ Đông Hồ Đen, từng gặp nạn nhện *Acromantula* xâm lấn hầm nhà. |
| 4 | **`Lower Hogsfield`** | *South Hogwarts Region* (Nam lâu đài) | Ngôi làng gần Hogwarts nhất về phía Nam (cư dân **Nora Treadwell** nghiên cứu di tích Merlin & **Claire Beaumont** chủ tiệm địa phương). |
| 5 | **`Brocburrow`** | *Hogwarts Valley* | Làng nhỏ yên bình ở thung lũng phía Đông Nam lâu đài, nổi tiếng với di tích *Merlin Trial* ngay trung tâm. |
| 6 | **`Keenbridge`** | *Hogwarts Valley* | Làng nông nghiệp trù phú bên dòng sông giữa Thung lũng Hogwarts, trồng bí ngô và thảo dược (cư dân *Fatimah Lawang* buôn nguyên liệu độc dược). |
| 7 | **`Feldcroft`** | *Feldcroft Region* (Tây Nam) | Quê nhà của **Sebastian & Anne Sallow** (cùng chú Solomon Sallow — cựu Thần Sáng); chịu nhiều đợt tập kích của phe yêu tinh nổi dậy **Ranrok** năm 1890. |
| 8 | **`Irondale`** | *Feldcroft Region* (Nam Feldcroft) | Làng ven vách đá & cối xay gió, gắn với mỏ sắt cũ của phe yêu tinh và hầm ngầm di tích cổ. |
| 9 | **`Marunweem`** | *Marunweem Lake* (Vùng bờ biển Nam) | Làng lớn bên Hồ Marunweem (đi qua đường hầm ven biển *Coastal Cavern*), cầu đá dài và tháp canh chống băng cướp *Ashwinders*. |
| 10 | **`Bainburgh`** | *Manor Cape* (Mũi Dinh thự Nam) | Làng ven biển vắng vẻ — hiện trường vụ tai nạn **Độc dược Mây Vĩnh cửu (`Perpetual Cloud Potion`)** trộn thủy ngân lỏng của nữ dược sư **Leana** làm ngập kín nhà trong biển mây mù! |
| 11 | **`Cragcroft`** | *Cragcroftshire* (Cực Đông Nam) | Làng ven vách đá nhìn ra biển và gốc cây cổ thụ khổng lồ giữa làng; nơi nữ dược sư **Bella Navarro** mở tiệm bán độc dược & nguyên liệu. |

*(14 Phân khu địa lý đầy đủ của Highlands 1890s: `North Ford Bog`, `Forbidden Forest`, `Hogsmeade Valley`, `North Hogwarts Region`, `South Hogwarts Region`, `Hogwarts Valley`, `Feldcroft Region`, `South Sea Bog`, `Coastal Cavern`, `Poidsear Coast`, `Marunweem Lake`, `Manor Cape`, `Cragcroftshire`, `Clagmar Coast`.)*
