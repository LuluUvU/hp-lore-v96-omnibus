# BUNDLE: B10 (`b10_cast_master_directories.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-28_2200 | CANARY_TOKEN: HP-OMNI-B10-E4E393
# BUNDLE_TRIGGERS: Thẻ Sô-cô-la Nhái, Bộ trưởng, quan chức, cây gia phả, cầu thủ Quidditch, tác giả sách, Muggle, Squib, Dobby, Kreacher, Peeves, bóng ma, thú cưng
# INCLUDED_SHARDS: 4/7 | PENDING_STUBS: 3

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `05_cast/directories_db/db_chocolate_frog_cards.yaml` | Thẻ Sô-cô-la Nhái, Chocolate Frog, danh nhân, lịch sử phù thủy, Merlin, Morgana, Herpo, Flamel, Quái Tỷ Muội, Weird Sisters | CƠ SỞ DỮ LIỆU 98+ PHÙ THỦY LỊCH SỬ & THẺ SÔ-CÔ-LA NHÁI (DENSE YAML) · keys: founders_and_ancient_legend, elder_wand_bloody_chain, cards_scholars_inventors_and_healers, cards_politics_law_and_heroes… | `~4,166` |
| [`02`](#s02) | `05_cast/directories_db/db_ministers_and_officials.yaml` | Bộ trưởng, Minister for Magic, quan chức, Wizengamot, Fudge, Scrimgeour, Kingsley, MACUSA, Umbridge, Crouch, Bagman, Bones, Rita Skeeter | BỘ TRƯỞNG BỘ PHÁP THUẬT ANH (1707 -> 2021+), QUAN CHỨC & GIỚI CHỨC QUỐC TẾ · keys: british_ministers_for_magic, ministry_officials_healers_and_civilians, international_officials_prequels · 53 mục | `~2,850` |
| [`03`](#s03) | `05_cast/directories_db/db_muggles_and_squibs.yaml` | Muggle, No-Maj, Squib, Á phù thủy, Dursley, Riddle, Granger, Jacob Kowalski, Barebone, Arabella Figg, Argus Filch, Beedle | CƠ SỞ DỮ LIỆU NGƯỜI THƯỜNG (MUGGLE / NO-MAJ), Á PHÙ THỦY (SQUIBS) & NHÂN VẬT CỔ TÍCH BEEDLE · keys: british_muggles, north_american_nomajs_1620s_and_1926, known_squibs, beedle_the_bard_cast · 20 mục | `~1,492` |
| [`04`](#s04) | `05_cast/directories_db/db_non_human_individuals.yaml` | Dobby, Kreacher, Winky, Hokey, Peeves, Bà Béo, Nick Suýt Mất Đầu, Nam tước Đẫm máu, Bà Xám, Myrtle, Aragog, Buckbeak, Fawkes, Hedwig, Crookshanks, Nagini (+3) | CƠ SỞ DỮ LIỆU CÁ THỂ PHI NHÂN, BÓNG MA, CHÂN DUNG & THÚ CƯNG CÓ TÊN RIÊNG · keys: house_elves, goblins_centaurs_merpeople_giants, ghosts_poltergeist_and_portraits, named_pets_and_beasts · 5 mục | `~1,611` |
> **Pending stubs (3):** `05_cast/directories_db/db_authors_and_scholars.yaml`, `05_cast/directories_db/db_family_trees_ancestry.yaml`, `05_cast/directories_db/db_quidditch_athletes.yaml`

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 05_cast/directories_db/db_chocolate_frog_cards.yaml ==================== -->
---
shard_id: "db_chocolate_frog_cards"
scope: "ON_DEMAND"
era_lock: "ANCIENT - 2000s"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["Thẻ Sô-cô-la Nhái", "Chocolate Frog", "danh nhân", "lịch sử phù thủy", "Merlin", "Morgana", "Herpo", "Flamel", "Quái Tỷ Muội", "Weird Sisters"]
---
# CƠ SỞ DỮ LIỆU 98+ PHÙ THỦY LỊCH SỬ & THẺ SÔ-CÔ-LA NHÁI (DENSE YAML)
founders_and_ancient_legend:
  - { name: "Godric Gryffindor", era: "TK 10-11", note: "Sáng lập Gryffindor; chủ Gươm Yêu tinh & Nón Phân loại; quê Godric's Hollow." }
  - { name: "Helga Hufflepuff", era: "TK 10-11", note: "Sáng lập Hufflepuff; công thức tiệc Hogwarts; chủ Chiếc Cúp vàng." }
  - { name: "Rowena Ravenclaw", era: "TK 10-11", note: "Sáng lập Ravenclaw; chủ Vương miện trí tuệ; mẹ Helena Ravenclaw." }
  - { name: "Salazar Slytherin", era: "TK 10-11", note: "Sáng lập Slytherin; Xà khẩu; xây Phòng chứa Bí mật & nuôi Tử xà; đũa Snakewood/Basilisk." }
  - { name: "Merlin", era: "Trung cổ (Vua Arthur)", note: "Nhà Slytherin; pháp sư vĩ đại nhất; lập Huynh đệ Merlin bênh Muggle; tên đặt cho Huân chương Merlin." }
  - { name: "Morgan le Fay (Morgana)", era: "Trung cổ", note: "Nữ phù thủy Hắc ám kình địch Merlin, Animagus hóa chim, giỏi chữa trị." }
  - { name: "Herpo the Foul", era: "Hy Lạp cổ", note: "Phù thủy Hắc ám Xà khẩu đầu tiên ấp ra Tử xà Basilisk & chế tạo Trường sinh linh giá (Horcrux)." }
  - { name: "Circe", era: "Hy Lạp cổ", note: "Nữ phù thủy đảo Aeaea chuyên biến thủy thủ lạc đường thành lợn." }
  - { name: "Mopsus", era: "Hy Lạp cổ", note: "Nhà tiên tri cổ đại thắng Calchas; tên đặt cho Mopsus Potion." }
  - { name: "Cliodna", era: "Trung cổ Ireland", note: "Nữ tư tế Druid có 3 chú chim hót chữa lành; phát hiện công dụng sương trăng (Moondew)." }
  - { name: "Queen Maeve", era: "Trung cổ Ireland", note: "Nữ vương phù thủy huấn luyện học trò tại Ireland trước khi có Hogwarts." }
  - { name: "Nicolas Flamel", era: "TK 14 - 1992 (665t)", note: "Nhà giả kim Pháp chế Hòn đá Phù thủy & Linh dược Trường sinh; cưới Perenelle (658t); bạn Dumbledore." }
  - { name: "Paracelsus", era: "1493-1541", note: "Nhà giả kim & y học Phục hưng; công trình độc tính thảo dược & Xà ngữ." }
  - { name: "Cornelius Agrippa", era: "1486-1535", note: "Triết gia/học giả Đức bị Muggle bỏ tù vì sách 'quỷ ám'; thẻ siêu hiếm của Ron." }
  - { name: "Ptolemy", era: "Cổ đại", note: "Nhà thiên văn/chiêm tinh cổ; thẻ siêu hiếm thứ 2 của Ron." }
  - { name: "Bathilda Bagshot", era: "TK 19 - 1997", note: "Sử gia tác giả 'Một Lịch Sử Pháp Thuật', dì của Grindelwald, sống tại Godric's Hollow." }
  - { name: "Adalbert Waffling", era: "1899-1981", note: "Học giả viết 'Magical Theory' & Định luật Cơ bản Phép thuật." }

elder_wand_bloody_chain:
  - "Antioch Peverell (chủ gốc, bị cắt cổ) -> Emeric the Evil (khét tiếng Nam Anh) -> Egbert the Egregious (giết Emeric) -> Godelot (viết Magick Moste Evile) -> Hereward (bỏ đói cha chết trong hầm) -> Barnabas Deverill -> Loxias (giết Deverill) -> Arcus hoặc Livius -> Gregorovitch -> Gellert Grindelwald (trộm) -> Albus Dumbledore (1945) -> Draco Malfoy (30/06/1997) -> Harry Potter (03/1998)."

cards_scholars_inventors_and_healers:
  - { name: "Ignatia Wildsmith", era: "1227-1320", note: "Phát minh Bột Floo (Floo Powder)." }
  - { name: "Bridget Wenlock", era: "1202-1285", note: "Nhà Số học đầu tiên chứng minh tính chất ma thuật của số 7." }
  - { name: "Bowman Wright", era: "1492-1560", note: "Thợ rèn Godric's Hollow chế trái Snitch Vàng thay chim Snidget." }
  - { name: "Chauncey Oldridge", era: "1342-1379", note: "Nạn nhân tử vong đầu tiên được ghi nhận của bệnh Đậu rồng." }
  - { name: "Daisy Dodderidge", era: "1467-1555", note: "Xây quán Cái Vạc Lủng làm cổng nối Muggle - Hẻm Xéo." }
  - { name: "Balfour Blane", era: "1566-1629", note: "Sáng lập Ủy ban Bùa chú Thử nghiệm (Committee on Experimental Charms)." }
  - { name: "Gunhilda de Gorsemoor", era: "1556-1639", note: "Nữ lương y chột mắt tìm ra thuốc chữa bệnh Đậu rồng." }
  - { name: "Mungo Bonham", era: "1560-1659", note: "Sáng lập Bệnh viện Thánh Mungo." }
  - { name: "Elladora Ketteridge", era: "1656-1729", note: "Người đầu tiên phát hiện tác dụng mọc mang cá của Gillyweed." }
  - { name: "Beaumont Marjoribanks", era: "1742-1845", note: "Nhà thảo dược tiên phong, được ghi công rộng rãi về Gillyweed." }
  - { name: "Glover Hipworth", era: "1742-1805", note: "Hoàn thiện công thức Pepperup Potion trị cảm cúm." }
  - { name: "Felix Summerbee", era: "1447-1508", note: "Sáng chế Bùa Vui Vẻ (Cheering Charm)." }
  - { name: "Gaspard Shingleton", era: "1959+", note: "Phát minh Vạc Tự khuấy (Self-Stirring Cauldron)." }
  - { name: "Gregory the Smarmy", era: "Trung cổ", note: "Sáng chế Gregory's Unctuous Unction (dược nịnh bợ); tượng ở Tầng 2 Hogwarts giấu mật đạo." }
  - { name: "Laverne de Montmorency", era: "1823-1893", note: "Nhà phát minh hàng loạt Tình dược." }
  - { name: "Sacharissa Tugwood", era: "1874-1966", note: "Phát hiện mủ Bubotuber pha loãng trị mụn -> dòng mỹ phẩm làm đẹp." }
  - { name: "Hesper Starkey", era: "1881-1973", note: "Nghiên cứu ảnh hưởng pha Mặt Trăng lên bào chế độc dược." }
  - { name: "Perpetua Fancourt", era: "1900-1991", note: "Phát minh Kính Nguyệt Quang (Lunascope)." }
  - { name: "Edgar Stroulger", era: "1703-1798", note: "Phát minh Kính Dò Gian (Sneakoscope)." }
  - { name: "Gulliver Pokeby", era: "1750-1839", note: "Chuyên gia ngôn ngữ chim; chứng minh tiếng chim Augurey chỉ báo mưa chứ không báo tử." }
  - { name: "Havelock Sweeting", era: "1634-1710", note: "Chuyên gia Kỳ lân, lập nhiều khu bảo tồn Kỳ lân tại Anh." }
  - { name: "Lord Stoddard Withers", era: "1672-1769", note: "Nhà nhân giống Ngựa có cánh; thất bại khi thử chế môn Quidditch cưỡi ngựa bay." }
  - { name: "Quong Po", era: "1443-1539", note: "Học giả Trung Hoa nghiên cứu Rồng Cầu Lửa Trung Hoa & công dụng bột trứng." }
  - { name: "Blenheim Stalk", era: "1920+", note: "Chuyên gia Muggle, tác giả 'Muggles Who Notice'." }
  - { name: "Cassandra Vablatsky", era: "1894-1997", note: "Nhà tiên tri, tác giả SGK 'Unfogging the Future'." }
  - { name: "Greta Catchlove", era: "1960+", note: "Tác giả sách độc dược/biến đổi phô mai 'Charm Your Own Cheese'." }
  - { name: "Beatrix Bloxam", era: "1794-1910", note: "Viết bản kiểm duyệt 'Toadstool Tales' gây buồn nôn cho trẻ phù thủy." }
  - { name: "Devlin Whitehorn", era: "1945+", note: "Sáng lập Công ty Chổi Đua Nimbus (1967)." }

cards_politics_law_and_heroes:
  - { name: "Hengist of Woodcroft", era: "Trung cổ", note: "Sáng lập làng Hogsmeade (làng 100％ phù thủy duy nhất tại Anh)." }
  - { name: "Burdock Muldoon", era: "1429-1490", note: "Thủ lĩnh Hội đồng Pháp sư lập tiêu chí 'Being = 2 chân' gây vỡ trận." }
  - { name: "Elfrida Clagg", era: "1612-1687", note: "Thủ lĩnh Hội đồng Pháp sư cấm săn Snidget Vàng & lập khu bảo tồn Modesty Rabnott." }
  - { name: "Justus Pilliwickle", era: "1862-1953", note: "Cựu Trưởng Sở Thi hành Luật Pháp thuật (DMLE)." }
  - { name: "Oswald Beamish", era: "1850-1932", note: "Người tiên phong đấu tranh quyền lợi cho Gia tinh." }
  - { name: "Honoria Nutcombe", era: "1665-1743", note: "Sáng lập Hội Cải tổ các Mụ phù thủy Hắc ám (Hags)." }
  - { name: "Dorcas Wellbeloved", era: "1812-1904", note: "Sáng lập Hội hỗ trợ phù thủy nghèo & đau khổ (Society for Distressed Witches)." }
  - { name: "Almeric Sawbridge", era: "1602-1699", note: "Hạ quỷ sông Troll khổng lồ nặng 1 tấn tại sông Wye." }
  - { name: "Gifford Ollerton", era: "1390-1441", note: "Thợ săn khét tiếng tiêu diệt Người khổng lồ Hengist of Upper Barnton." }
  - { name: "Glanmore Peakes", era: "1677-1761", note: "Tiêu diệt Hải xà vùng Cromer." }
  - { name: "Norvel Twonk", era: "1888-1957", note: "Hy sinh cứu 1 đứa trẻ Muggle khỏi quái thú Manticore chạy rông." }
  - { name: "Flavius Belby", era: "1715-1791", note: "Phù thủy duy nhất sống sót sau vụ tấn công của Tấm Vải Liệm Sống (Lethifold) nhờ Patronus." }
  - { name: "Merwyn the Malicious", era: "Trung cổ", note: "Phù thủy Hắc ám sáng chế nhiều bùa ác & lời nguyền." }

cards_eccentrics_and_cautionary_tales:
  - { name: "Uric the Oddball", era: "Trung cổ", note: "Ngủ cùng 50 thú nuôi, nghe chim Fwooper 3 tháng rồi đội con lửng chết họp Hội đồng." }
  - { name: "Wendelin the Weird", era: "TK 14", note: "Cố tình cải trang để bị Muggle thiêu 47 lần vì thích cảm giác nhột của Flame-Freezing Charm." }
  - { name: "Archibald Alderton", era: "1568-1623", note: "Thổi bay cả ngôi làng Little Dropping khi cố đánh bánh sinh nhật bằng phép." }
  - { name: "Crispin Cronk", era: "1795-1872", note: "Vào Azkaban vì lỳ lợm nuôi Nhân sư (Sphinx) sau vườn dù bị Bộ cảnh cáo." }
  - { name: "Derwent Shimpling", era: "1912+", note: "Cá cược ăn trọn 1 cây Venomous Tentacula và sống sót (nhưng da tím suốt đời)." }
  - { name: "Dymphna Furmage", era: "1612-1698", note: "Bị bầy Pixies bắt cóc ở Cornwall -> cả đời đòi Bộ tiêu diệt Pixies (bị từ chối)." }
  - { name: "Ethelred the Ever-Ready", era: "Trung cổ", note: "Nóng nảy, hay bắn nguyền người vô tội -> chết trong tù." }
  - { name: "Fulbert the Fearful", era: "1014-1097", note: "Nhát gan đến mức không bao giờ ra khỏi nhà -> chết do Bùa Phòng vệ làm sập trần đè." }
  - { name: "Gondoline Oliphant", era: "1720-1799", note: "Nghiên cứu Troll ở Cotswolds, bị đập chết khi đang vẽ ký họa." }
  - { name: "Mirabella Plunkett", era: "1839-?", note: "Yêu người cá hồ Loch Lomond, bị gia đình cấm -> tự hóa cá tuyết biến mất." }
  - { name: "Thaddeus Thurkell", era: "1632-1692", note: "Biến cả 7 con trai thành nhím vì tức giận." }
  - { name: "Xavier Rastrick", era: "1750-1836", note: "Nghệ sĩ múa thiết hài phù thủy biến mất đột ngột trước 300 khán giả tại Painswick." }

cards_sports_and_entertainment:
  - { name: "Jocunda Sykes", era: "1915+", note: "Phù thủy đầu tiên bay chổi (Oakshaft 79) vượt Đại Tây Dương (1935)." }
  - { name: "Cyprian Youdle", era: "1312-1357", note: "Trọng tài Quidditch duy nhất bị nguyền chết ngay trên sân (trận Norfolk)." }
  - { name: "Leopoldina Smethwyck", era: "1829-1910", note: "Nữ trọng tài Quidditch người Anh đầu tiên." }
  - { name: "Dunbar Oglethorpe", era: "1968+", note: "Chủ tịch Liên đoàn Quidditch (Q.U.A.B.B.L.E.)." }
  - { name: "Joscelind Wadcock", era: "1911+", note: "Truy thủ (Chaser) đội Puddlemere United giữ kỷ lục ghi điểm thế kỷ 20." }
  - { name: "Roderick Plumpton", era: "1889-1987", note: "Tầm thủ đội Anh lập kỷ lục bắt Snitch 3.5 giây & sáng tạo cú Plumpton Pass." }
  - { name: "Roland Kegg", era: "1903+", note: "Chủ tịch đội tuyển Bắn bi Gobstones nước Anh." }
  - { name: "Celestina Warbeck", era: "1917+", note: "Danh ca 'Nữ phù thủy Giọng Ca Vàng', mẹ của fan Molly Weasley." }
  - { name: "Glenda Chittock", era: "1964+", note: "Người dẫn chương trình nổi tiếng 'Witching Hour' trên đài WWN." }
  - { name: "Musidora Barkwith", era: "1520-1666", note: "Nhạc sĩ viết giao hưởng 'Wizarding Suite' có kèn tuba nổ tung mái hội trường năm 1902 -> bị cấm diễn." }
  - { name: "The Weird Sisters (8 thành viên)", era: "1990s+", note: "Myron Wagtail (hát chính), Kirley Duke (guitar chính), Heathcote Barbary (guitar đệm), Donaghan Tremlett (bass), Merton Graves (cello), Orsino Thruston (trống), Herman Wintringham (đàn lute), Gideon Crumb (kèn túi bagpipes)." }

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 05_cast/directories_db/db_ministers_and_officials.yaml ==================== -->
---
shard_id: "db_ministers_and_officials"
scope: "ON_DEMAND"
era_lock: "1707-2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["Bộ trưởng", "Minister for Magic", "quan chức", "Wizengamot", "Fudge", "Scrimgeour", "Kingsley", "MACUSA", "Umbridge", "Crouch", "Bagman", "Bones", "Rita Skeeter"]
---
# BỘ TRƯỞNG BỘ PHÁP THUẬT ANH (1707 -> 2021+), QUAN CHỨC & GIỚI CHỨC QUỐC TẾ

british_ministers_for_magic:
  - { term: "1707-1718", name: "Ulick Gamp", note: "Bộ trưởng đầu tiên; lập DMLE; bảo vệ Cái Vạc Lủng; chân dung treo tại Số 10 Phố Downing." }
  - { term: "1718-1726", name: "Damocles Rowle", note: "Độc tài bài Muggle; biến pháo đài Azkaban thành nhà tù trung ương (1718)." }
  - { term: "1726-1733", name: "Perseus Parkinson", note: "Bảo thủ; cố thông qua luật cấm kết hôn với Muggle nhưng thất bại." }
  - { term: "1733-1747", name: "Eldritch Diggory", note: "Tiến bộ; lập chương trình tuyển Thần Sáng; đòi bỏ Giám ngục Azkaban nhưng mất sớm vì Đậu rồng." }
  - { term: "1747-1752", name: "Albert Boot", note: "Từ chức vì xử lý kém cuộc nổi loạn Yêu tinh 1752." }
  - { term: "1752 (2 tháng)", name: "Basil Flack", note: "Nhiệm kỳ ngắn nhất lịch sử — từ chức khi Yêu tinh liên minh Người sói." }
  - { term: "1752-1770", name: "Hesphaestus Gore", note: "Cựu Thần Sáng quân phiệt; đàn áp đẫm máu nổi loạn 1752; bác bỏ cải tạo Người sói." }
  - { term: "1770-1781", name: "Maximilian Crowdy", note: "Chống nhóm thuần chủng cực đoan, qua đời bí ẩn khi đương chức." }
  - { term: "1781-1789", name: "Porteus Knatchbull", note: "Bí mật chữa bệnh cho Vua Muggle George III." }
  - { term: "1789-1798", name: "Unctuous Osbert", note: "Thỏa hiệp lệ thuộc giới thuần chủng giàu có." }
  - { term: "1798-1811", name: "Artemisia Lufkin", note: "Nữ Bộ trưởng đầu tiên; lập Sở Hợp tác Quốc tế; vận động tổ chức World Cup tại Anh." }
  - { term: "1811-1819", name: "Grogan Stump", note: "Cải cách xuất sắc: phân định 3 phân bộ Being/Beast/Spirit (1811), hoàn thiện Sở Thể thao." }
  - { term: "1819-1827", name: "Josephina Flint", note: "Bảo thủ bài xích công nghệ Muggle (như điện báo)." }
  - { term: "1827-1835", name: "Ottaline Gambol", note: "Cải cách táo bạo: đưa Tàu tốc hành Hogwarts Express hoạt động." }
  - { term: "1835-1841", name: "Rodolphus Lestrange", note: "Phản động; cố đóng cửa Sở Bí Mật nhưng bị Bất khả ngôn phớt lờ." }
  - { term: "1865-1903", name: "Faris Spavin", note: "Nhiệm kỳ dài nhất (38 năm); từng bị nhân mã đá; bị cách chức năm 147t vì mặc đồ lòe loẹt dự đám tang Muggle." }
  - { term: "1912-1923", name: "Archer Evermonde", note: "Cấm phù thủy Anh hỗ trợ Muggle trong Thế chiến I (bị cụ cố Henry Potter chỉ trích)." }
  - { term: "1925-1939", name: "Hector Fawley", note: "Bị mất chức vì không đủ cứng rắn trước mối đe dọa Grindelwald." }
  - { term: "1980-1990", name: "Millicent Bagnold", note: "Bộ trưởng giai đoạn kết thúc Chiến tranh 1 (1981)." }
  - { term: "1990-1996", name: "Cornelius Oswald Fudge", note: "Nhát gan, bám ghế; phủ nhận Voldemort trở lại 1995-96; từ chức sau trận Sở Bí Mật." }
  - { term: "1996-1997", name: "Rufus Scrimgeour", note: "Cựu Cục trưởng Thần Sáng dáng sư tử; bị Voldemort tra tấn giết 01/08/1997 nhưng kiên quyết không khai chỗ Harry." }
  - { term: "1997-1998", name: "Pius Thicknesse", note: "Trưởng DMLE bị Yaxley ếm Imperius làm Bộ trưởng bù nhìn của Voldemort." }
  - { term: "1998-2019", name: "Kingsley Shacklebolt", note: "Cải cách bình đẳng hậu chiến, rút Giám ngục Azkaban, đặc cách tuyển Thần Sáng cho cựu chiến binh Hogwarts." }
  - { term: "2019+ [T3:Q8]", name: "Hermione Granger", note: "Bộ trưởng đương nhiệm thời đại Cursed Child (2020-2021)." }

ministry_officials_healers_and_civilians:
  - { name: "Bartemius Crouch Sr.", role: "Cựu Trưởng DMLE -> Trưởng Sở Hợp tác Quốc tế (1994); nói 200+ thứ tiếng; bị con trai giết 1995." }
  - { name: "Ludo Bagman", role: "Trưởng Sở Thể thao (1994); cựu Tấn thủ Wimbourne Wasps; nghiện cờ bạc nợ Yêu tinh -> trốn mất." }
  - { name: "Amelia Susan Bones", role: "Trưởng DMLE đeo kính một tròng, công tâm, cực mạnh; bị đích thân Voldemort giết hè 1996." }
  - { name: "Dolores Jane Umbridge", role: "Thứ trưởng Cao cấp; Thanh tra Tối cao (1995-96); Chủ tịch Ủy ban Đăng ký Gốc Muggle (1997-98); án chung thân Azkaban." }
  - { name: "Bertha Jorkins", role: "Nhân viên hay buôn chuyện bị Crouch Sr. xóa ký ức quá tay -> bị Voldemort tra khảo & giết ở Albania 1994." }
  - { name: "Mafalda Hopkirk", role: "Văn phòng Dùng sai Pháp thuật (gửi thư cảnh cáo The Trace 1992 & 1995; Hermione giả dạng 1997)." }
  - { name: "Perkins", role: "Pháp sư già tốt bụng ở phòng Chế tác Muggle cùng Arthur Weasley (cho mượn lều Cúp Thế giới 1994)." }
  - { name: "Cuthbert Mockridge", role: "Trưởng Văn phòng Liên lạc Yêu tinh." }
  - { name: "Gilbert Wimple", role: "Ủy ban Bùa chú Thử nghiệm (bị mọc sừng trên đầu suốt thời gian dài)." }
  - { name: "Arnold Peasegood", role: "Chuyên viên Xóa ký ức (Obliviator) làm việc tại Cúp Quidditch Thế giới 1994." }
  - { name: "Broderick Bode", role: "Bất khả ngôn Sở Bí Mật bị Imperius chạm Quả cầu Tiên tri -> bị sát hại bằng Devil's Snare tại St. Mungo 01/1996." }
  - { name: "Saul Croaker", role: "Bất khả ngôn Sở Bí Mật, chuyên gia hàng đầu về Thời gian." }
  - { name: "Hippocrates Smethwyck & Augustus Pye", role: "Lương y trưởng & Thực tập sinh Khoa Dai Llewellyn (St. Mungo) chữa vết Nagini cho Arthur Weasley." }
  - { name: "Miriam Strout", role: "Lương y Khoa Janus Thickey (Tầng 4 St. Mungo), nhầm Devil's Snare với Flitterbloom dẫn tới cái chết của Bode." }
  - { name: "Wilkie Twycross", role: "Giảng viên Độn thổ Bộ Pháp thuật dạy tại Hogwarts 1997 (nguyên tắc 3D)." }
  - { name: "Griselda Marchbanks & Tiberius Ogden", role: "Chủ tịch Cơ quan Khảo thí (chấm N.E.W.T. Dumbledore 1899) & Ủy viên Wizengamot từ chức phản đối Umbridge." }
  - { name: "Gawain Robards", role: "Cục trưởng Thần Sáng kế nhiệm Scrimgeour (1996-2007), sáng chế kỹ thuật Aeration nấu độc dược." }
  - { name: "Urquhart Rackharrow", role: "1612-1697; y sĩ sáng chế Lời nguyền Lồi ruột (Entrail-Expelling Curse), treo tranh tại St. Mungo." }
  - { name: "Barnabas Cuffe & Rita Skeeter", role: "Tổng biên tập (cựu học trò Slughorn) & nữ phóng viên Animagus bọ hung vô đạo đức của Nhật báo Tiên tri." }
  - { name: "Florean Fortescue & Madam Malkin", role: "Chủ tiệm kem Hẻm Xéo (bị giết hè 1996) & Chủ tiệm Áo chùng mọi dịp." }
  - { name: "Ambrosius Flume & Ciceron Harkiss", role: "Chủ tiệm kẹo Công tước Mật (Hogsmeade) & người nâng đỡ việc đầu đời của Flume." }
  - { name: "Inigo Imago & Wilbert Slinkhard", role: "Tác giả 'The Dream Oracle' & 'Defensive Magical Theory'." }
  - { name: "Gwenog Jones", role: "Đội trưởng khét tiếng của CLB nữ Holyhead Harpies (cựu thành viên Slug Club)." }
  - { name: "Rosalind Antigone Bungs & Rupert Axebanger Brookstanton", role: "Hai nhân vật lịch sử trùng tên viết tắt R.A.B. mà Hermione tra nhầm." }

international_officials_prequels:
  - { name: "Seraphina Picquery", region: "Mỹ (1920-1928)", role: "Chủ tịch MACUSA; từng được cả 4 nhà Ilvermorny chọn (chọn Horned Serpent)." }
  - { name: "Percival Graves", region: "Mỹ (1926)", role: "Giám đốc An ninh Pháp thuật MACUSA (bị Grindelwald giả dạng)." }
  - { name: "Abernathy", region: "Mỹ (1926-1927)", role: "Cấp trên cũ của Tina -> phản bội theo Grindelwald, bị cắt lưỡi và thay bằng lưỡi rắn." }
  - { name: "Heinrich Eberstadt & Momolu Wotorson", region: "Đức/Thụy Sĩ & Châu Phi (1926)", role: "Đại diện ICW tại phiên họp khẩn ở MACUSA New York." }
  - { name: "Anton Vogel & Liu Tao", region: "Đức & Trung Quốc (1932)", role: "Bộ trưởng Đức kiêm Supreme Mugwump thân Grindelwald; Bộ trưởng Trung Quốc ứng cử ICW." }

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 05_cast/directories_db/db_muggles_and_squibs.yaml ==================== -->
---
shard_id: "db_muggles_and_squibs"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Muggle", "No-Maj", "Squib", "Á phù thủy", "Dursley", "Riddle", "Granger", "Jacob Kowalski", "Barebone", "Arabella Figg", "Argus Filch", "Beedle"]
---
# CƠ SỞ DỮ LIỆU NGƯỜI THƯỜNG (MUGGLE / NO-MAJ), Á PHÙ THỦY (SQUIBS) & NHÂN VẬT CỔ TÍCH BEEDLE

british_muggles:
  - { name: "Vernon Dursley", role: "Dượng Harry; Giám đốc hãng khoan Grunnings (tầng 9); cục cằn, thù phép thuật." }
  - { name: "Petunia Dursley (Evans)", role: "Dì Harry, chị Lily Evans; từng viết thư xin Dumbledore vào Hogwarts bị từ chối -> sinh ganh tị cay độc; giữ bùa Bond of Blood." }
  - { name: "Dudley Dursley", role: "Anh họ Harry; học St. Grogory -> Smeltings; vô địch quyền Anh trẻ 1995; hòa giải nhẹ với Harry 1997 ('Mình không nghĩ bồ là đồ bỏ đi')." }
  - { name: "Marjorie 'Marge' Dursley", role: "Chị Vernon, nuôi chó Bun (Ripper); bị Harry vô tình thổi phồng bay lên trời hè 1993 -> Đội Đảo ngược chích xì hơi xóa ký ức." }
  - { name: "Frank Bryce", role: "Cựu binh chân thọt làm vườn nhà Riddle; bị dân làng nghi oan vụ 1943 -> bị Voldemort giết tháng 8/1994." }
  - { name: "Thomas, Mary & Tom Riddle Sr.", role: "Gia đình Muggle địa chủ hợm hĩnh tại Little Hangleton; Tom Sr. bị Merope bỏ Tình dược; cả 3 bị Tom Riddle Jr. sát hại tháng 8/1943." }
  - { name: "Ông bà Granger", role: "Nha sĩ Muggle, cha mẹ Hermione; năm 1997 bị Hermione sửa ký ức thành Wendell & Monica Wilkins sang Úc trốn Tử thần Thực tử (giải bùa hè 1998)." }
  - { name: "Ông Roberts & gia đình", role: "Chủ bãi cắm trại Cúp Thế giới 1994; liên tục bị Obliviate; bị Tử thần Thực tử treo ngược đêm bạo loạn." }
  - { name: "Thủ tướng Muggle Anh & Herbert Chorley", role: "Thủ tướng tại Số 10 Phố Downing (người Muggle duy nhất không có thân nhân phù thủy biết về Bộ); Thứ trưởng Chorley bị Imperius lỗi hóa vịt nằm St. Mungo." }
  - { name: "Mục sư Robert McGonagall & Dougal McGregor", role: "Cha Muggle chính trực của Minerva (mục sư Tin Lành Caithness) & mối tình đầu thời trẻ năm 18t (con nông dân Scotland)." }

north_american_nomajs_1620s_and_1926:
  - { name: "James Steward", era: "TK 17", role: "Chồng No-Maj của Isolt Sayre; đồng sáng lập trường Ilvermorny (đặt tên Nhà Pukwudgie)." }
  - { name: "Jacob Kowalski", era: "1926-1932", role: "Cựu binh Thế chiến I, thợ bánh Lower East Side New York; yêu Queenie Goldstein, đồng hành cùng Newt (từng được Dumbledore đưa đũa gỗ rắn không lõi năm 1932)." }
  - { name: "Mary Lou, Chastity & Modesty Barebone", era: "1926", role: "Thủ lĩnh cuồng tín Hội Salem Đệ Nhị chuyên săn phù thủy (bạo hành con nuôi Credence -> bị Obscurus giết) cùng 2 con gái nuôi." }
  - { name: "Henry Shaw Sr., Henry Shaw Jr. & Langdon Shaw", era: "1926", role: "Ông trùm báo chí NY & 2 con trai (Thượng nghị sĩ Shaw Jr. bị Obscurus của Credence giết tại buổi gây quỹ)." }

known_squibs:
  - { name: "Arabella Doreen Figg", note: "Hàng xóm đường Wisteria Walk; mê mèo lai Kneazle (buôn bán mèo lai); thành viên mạng lưới Dumbledore; nhân chứng cứu Harry tại Wizengamot 1995." }
  - { name: "Argus Filch", note: "Giám thị Hogwarts từ ~1973; ghét học sinh, lén học khóa hàm thụ Kwikspell; chủ mèo Bà Norris." }
  - { name: "Martha Steward", note: "Con gái ruột của Isolt Sayre & James Steward (sinh đôi với Rionach); lấy người đàn ông bộ tộc Pocomtuc sống như No-Maj." }
  - { name: "Suchrita [T6:HL]", note: "Chị/em gái Giáo sư Thiên văn Satyavati Shah (1890s); cải trang nam vào Đại học Cambridge học Thiên văn." }
  - { name: "Angus Buchanan [T2]", note: "1870s; viết sách 'My Life as a Squib', nổi tiếng trong giới bóng bầu dục Muggle Scotland." }

beedle_the_bard_cast:
  - "Babbitty Rabbitty (Thỏ Lách chách - Animagus giặt đồ) | Ông Vua Ngốc & Gã thầy pháp láu cá | Lữ đoàn Thợ săn Phù thủy | Vị Chiến tướng Trái Tim Lông Xù & Nàng thiếu nữ | Ba phù thủy Asha, Altheda, Amata & Hiệp sĩ Muggle Ngài Bất Hạnh (Sir Luckless) | Ba anh em Peverell & Thần Chết."

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 05_cast/directories_db/db_non_human_individuals.yaml ==================== -->
---
shard_id: "db_non_human_individuals"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Dobby", "Kreacher", "Winky", "Hokey", "Peeves", "Bà Béo", "Nick Suýt Mất Đầu", "Nam tước Đẫm máu", "Bà Xám", "Myrtle", "Aragog", "Buckbeak", "Fawkes", "Hedwig", "Crookshanks", "Nagini", "Griphook", "Firenze", "Grawp"]
---
# CƠ SỞ DỮ LIỆU CÁ THỂ PHI NHÂN, BÓNG MA, CHÂN DUNG & THÚ CƯNG CÓ TÊN RIÊNG

house_elves:
  - { name: "Dobby", note: "Cựu gia tinh nhà Malfoy; được Harry giải phóng bằng chiếc tất 1993; làm công tại bếp Hogwarts (1G/tuần); đưa Gillyweed (Sách Q4); cứu nhóm Harry khỏi Phủ Malfoy & hy sinh 03/1998 (chôn tại Shell Cottage)." }
  - { name: "Kreacher", note: "Gia tinh già nhà Black; chứng kiến Regulus uống thuốc trong hang 1979 -> giữ Mề đay; phản bội Sirius 1996 -> kế thừa sang Harry; đổi lòng sau khi nhận Mề đay giả của Regulus, dẫn gia tinh xung trận 02/05/1998." }
  - { name: "Winky", note: "Gia tinh trung thành nhà Crouch (chăm Barty Crouch Jr. suốt 12 năm); bị sa thải 08/1994 -> nghiện Bia bơ tại bếp Hogwarts." }
  - { name: "Hokey", note: "Gia tinh già của bà Hepzibah Smith; bị Tom Riddle cấy ký ức giả nhận tội đầu độc bà chủ." }
  - { name: "Pitts, Gimkey, Wigby", note: "Các gia tinh được ghi nhận trong chính sử & tư liệu mở rộng." }

goblins_centaurs_merpeople_giants:
  Goblins:    "Griphook (hầm 687/713 1991; dẫn đột nhập Hầm Lestrange lấy Gươm Gryffindor 01/05/1998) | Bogrod (bị Imperio 1998) | Ragnok the Pigeon-Toed | Bodrod Râu Rậm | Urg the Unclean | Gornuk | Gnarlak (Blind Pig NY 1926) | Ranrok (thủ lĩnh nổi dậy 1890 [HL])."
  Centaurs:   "Firenze (lông palomino, cứu Harry 1992, dạy Tiên tri 1996-98 -> bị đàn trục xuất) | Bane (lông đen, cực kỳ thù người; cảnh báo 'mây đen quanh Albus' 2020 [Q8]) | Ronan (lông đỏ hung) | Magorian (thủ lĩnh đàn Rừng Cấm)."
  Merpeople:  "Merchieftainess Murcus (thủ lĩnh tộc Selkies Hồ Đen Hogwarts, chấm điểm Vòng 2 Tam Pháp Thuật 1995)."
  Giants:     "Fridwulfa (mẹ Hagrid & Grawp) | Grawp (em cùng mẹ khác cha của Hagrid, cao ~4.9m, tham chiến 02/05/1998) | Karkus (Gurg thân thiện nhận lửa Gubraithian 1995) | Golgomath (Gurg bạo chúa giết Karkus, theo Voldemort)."
  Pukwudgie:  "William (bạn đồng hành của Isolt Sayre TK 17, tên đặt cho 1/4 nhà Ilvermorny)."

ghosts_poltergeist_and_portraits:
  Ghosts:     "Sir Nicholas de Mimsy-Porpington (Gryffindor, 31/10/1492) | Bloody Baron (Slytherin) | Helena Ravenclaw / The Grey Lady (Ravenclaw) | Fat Friar (Hufflepuff) | GS Cuthbert Binns (Lịch sử PT) | Moaning Myrtle (chết 1943 tại WC nữ Tầng 2) | Sir Patrick Delaney-Podmore (thủ lĩnh Hội Kỵ sĩ Không đầu)."
  Poltergeist: "Peeves (Hogwarts — thỏa thuận 1876 với Eupraxia Mole; chỉ sợ Bloody Baron; giúp ném Snargaluff pods vào Tử thần Thực tử 1998)."
  Portraits:  "Bà Béo / The Fat Lady (cửa Tháp Gryffindor) | Hiệp sĩ Cadogan (thay tạm 1993-94) | Phineas Nigellus Black (Hogwarts <-> Grimmauld) | Walburga Black (dán vĩnh viễn tại Grimmauld) | Dilys Derwent (Hogwarts <-> St. Mungo) | Everard (Hogwarts <-> Bộ) | Ariana Dumbledore (Quán Đầu Heo <-> Phòng Yêu Cầu 1998) | Ulick Gamp (Số 10 Phố Downing)."

named_pets_and_beasts:
  Owls:       "Hedwig (cú tuyết của Harry, hy sinh 27/07/1997) | Errol (cú Đại Xám già nhà Weasley) | Hermes (cú nâu của Percy) | Pigwidgeon / Pig (cú nhỏ Sirius tặng Ron 1994) | Cú Đại Bàng của Draco."
  Beasts_HP:  "Fawkes (Phượng hoàng của Dumbledore; cho 2 sợi lông lõi đũa Harry & Voldemort) | Buckbeak / Witherwings (Bằng mã) | Fluffy (Chó 3 đầu Hy Lạp gác cửa sập 1991) | Norbert/Norberta (Rồng Lưng gai Na Uy) | Aragog (Vua nhện Acromantula, mất 04/1997) & vợ Mosag | Nagini (Maledictus rắn Horcrux, Neville chém 02/05/1998) | Sparky (Phượng hoàng linh vật đội Moutohora Macaws)."
  Pets_HP:    "Bà Norris (mèo của Filch) | Crookshanks (mèo lai Kneazle của Hermione) | Fang (chó săn Boarhound nhát gan của Hagrid) | Ripper (chó Bun của cô Marge) | Trevor (cóc hay đi lạc của Neville) | Scabbers (lốt chuột 12 năm của Pettigrew) | Arnold (Pygmy Puff tím của Ginny) | Tibbles, Snowy, Mr. Paws, Tufty (mèo lai của bà Figg)."
  Beasts_FB:  "Pickett (Bowtruckle dính áo Newt) | Teddy (Niffler trộm đồ) | Dougal (Demiguise tàng hình) | Frank (Thunderbird cứu từ Ai Cập) | Hoppy, Milly & Mauler (3 mèo Kneazle lúc Newt nghỉ hưu tại Dorset)."
