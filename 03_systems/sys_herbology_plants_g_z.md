---
shard_id: "sys_herbology_plants_g_z"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Gillyweed", "Gurdyroot", "Hellebore", "Hemlock", "Honking Daffodil", "Knotgrass", "Leaping Toadstool", "Mallowsweet", "Mandrake", "Mimbulus Mimbletonia", "Stinksap", "Moly", "Moondew", "Niffler's Fancy", "Pritcher's Porritch", "Puffapod", "Screechsnap", "Self-Fertilising Shrub", "Snargaluff", "Spiky Bush", "Thaumatagoria", "Venomous Tentacula", "Whomping Willow", "Wiggentree", "Witch's Ganglion"]
timeline_locks:
  - "TK 16 [T6:HL]: Tai nạn sóng thần Stinksap tại hành lang Pungent Passage"
  - "1656-1729: Elladora Ketteridge phát hiện Gillyweed (~1 thế kỷ trước Beaumont Marjoribanks 1742-1845)"
  - "1912: Bộ trưởng Venusia Crickerly tử vong vì tai nạn làm vườn liên quan Mandrake"
  - "1971: Trồng Cây Liễu Roi che miệng hầm Lều Hét cho Remus Lupin"
  - "1992-09 -> 1993-05: Lứa Mandrake Nhà kính 3 cứu 6 nạn nhân Basilisk"
  - "1998-05-02: Sprout, Neville & Peeves thả Mandrake, Venomous Tentacula, Snargaluff pods bảo vệ Hogwarts"
---

# BÁCH KHOA THỰC VẬT & NẤM MA THUẬT CHUẨN FORENSIC DENSE (`G → Z` · `38 MỤC ĐỘC LẬP`)

*(Nối tiếp trực tiếp sau `F08_Frostlight_Lily_of_the_Valley` ở `03_systems/sys_herbology_rules_a_f.md` — bao phủ 100% loài thực vật chuyên khảo `G → Z`, tài liệu tham khảo phụ & sai khác Sách/Phim/Game.)*

```yaml
G01_Gillyflower:
  type: "Thảo mộc / Hoa thơm" | src: "[T1/HP Lexicon]"
  note: "Họ hoa cẩm chướng/hương thảo cổ trồng trong vườn phù thủy (phân biệt rõ với Gillyweed thủy sinh)."

G02_Gillyweed:
  origin: "Địa Trung Hải (sách Magical Mediterranean Water-Plants and Their Properties)" | look: "Búi đuôi chuột xanh xám nhầy nhụa."
  effect: "Ăn sống trực tiếp -> mọc mang cá 2 bên cổ + màng bơi giữa ngón tay chân, thở & bơi dưới nước ~1 GIỜ. CẢNH BÁO: không thở được trên cạn (nguy cơ ngạt chết!)."
  discovery_2: "Elladora Ketteridge (1656-1729) phát hiện ĐẦU TIÊN (ăn thử suýt ngạt, kịp úp đầu vào xô nước!). Beaumont Marjoribanks (1742-1845) được ghi công phổ biến gần 1 thế kỷ sau (KHÔNG phải Colin Creevey!)."
  diff_book_film: "Vòng 2 Tam Pháp Thuật (24/02/1995): [T1:GoF26] Dobby trộm từ kho Snape đưa Harry | [T4:GoF Film] Neville Longbottom đưa Harry. Trường Merge School (Biển Đỏ) tặng miễn phí cho học viên."

G03_Ginger_and_Gurdyroot:
  Ginger:    "Rễ gừng ma thuật/tự nhiên — thành phần Wit-Sharpening, Revive, Weightless Potion (Winifred Haywood)."
  Gurdyroot: "Trông giống hành lá xanh, mùi vị kinh tởm khó nuốt. Gia đình Lovegood nấu dịch tím đãi khách (30/12/1997, DH20); Luna tin xua đuổi Gulping Plimpies & Nargles. Dùng trong Love Potion Antidote."

H01_Hellebore:
  forms: "Lê lư (Syrup of Hellebore)" | hazard: "Kịch độc tim/thần kinh nếu nuốt trần; trong Draught of Peace (O.W.L.) thừa 1 giọt gây ngủ vĩnh viễn! Thành phần Potion No. 86 & Volubilis."

H02_Hemlock:
  forms: "Độc cần (Conium / Hemlock Essence)" | hazard: "Kịch độc hô hấp; nằm trong bài luận độc dược chuẩn 'Essay on the properties of Hemlock'. Thành phần Doxycide (cùng Cowbane)."

H03_Henbane_and_Hogwort:
  note: "Henbane (thảo dược độc an thần cổ trong danh mục Lexicon) & Hogwort (cỏ có thật từng truyền cảm hứng tên cho trường Hogwarts)."

H04_Honking_Daffodil:
  look_behavior: "Giống hoa thủy tiên vàng thường, tự phát tiếng kêu 'honk! honk!' ầm ĩ như ngỗng/còi xe."
  lore: "Giáo sư Sprout trồng tại Nhà kính Hogwarts. Năm 1889 [T6:HL], bầy Chinese Chomping Cabbages của mẹ Leander Prewett ăn trụi luống Honking Daffodils sau khi diệt xong Gnome. Nuôi gần Muggle phải cách âm."

I01_Ivy_and_Knotgrass:
  Ivy:       "Thường xuân leo kín Dinh thự Riddle (và Poison Ivy dùng trong Baneberry Potion)."
  Knotgrass: "Cỏ Thắt Nút (thảo mộc tự nhiên có ma lực biến đổi). Thành phần bắt buộc: Polyjuice Potion (2 bó ở P1_S1) & Invisibility Potion [T6:HL]."

L01_Ladys_Mantle_and_Lavender:
  Ladys_Mantle: "Cỏ hoa vàng nhỏ — thành phần Beautification Potion."
  Lavender:     "Hoa oải hương — nguyên liệu dịu thần kinh cho Sleeping Draught & Draught of Peace."

L02_Leaping_Toadstool:
  look_behavior: "Nấm mũ cam đỏ đốm trắng, tự bật nhảy liên tục khỏi mặt đất; dạy từ Năm 2, ưa chỗ ẩm tối."
  uses:          "Thành phần Invisibility Potion TK 19 [T6:HL] (1 mũ nấm + Knotgrass + Troll Bogeys) & thuốc tăng bật nhảy."

L03_Lovage:
  type: "Cây cần núi" | uses: "Thành phần Confusing Concoction, Befuddlement Draught & Invigoration Draught (thi cuối Năm 3 Harry quên bỏ Lovage nên vạc bốc khói đen!)."

M01_Mallowsweet:
  etym_lore: "Cỏ cẩm quỳ. Nhân mã & GS Firenze đốt trong lớp Classroom Eleven (1996, OP27) đọc màu lửa/làn khói phụ trợ chiêm tinh. [T6:HL 1890s]: lá rải kích hoạt 95 Thử thách Merlin (Merlin Trials)."

M02_Mandrake_Mandragora:
  look: "Trên đất: túm lá xanh pha tím | Dưới đất: củ rễ hình người nâu nhăn xấu xí ('em bé gớm ghiếc' -> người trưởng thành tí hon)."
  stages_5_1year:
    S1_Seedling:  "Cây con (09/1992, CS6): khóc gây bất tỉnh vài giờ -> bắt buộc đeo chụp tai cách âm (1990s) hoặc nhét bông gòn (1890s [HL]); cây đấm đá nghiến răng khi thay chậu."
    S2_Puberty:   "Tuổi dậy thì ủ rũ: da nổi đầy mụn trứng cá (acne), tính kín đáo cáu kỉnh."
    S3_Party:     "Tiệc tháng 3 (03/1993, CS13): hết mụn, mở tiệc ồn ào náo nhiệt suốt đêm trong Nhà kính 3."
    S4_Mature:    "Trưởng thành (cuối 05/1993): dấu hiệu quyết định là TÌM CÁCH LEO SANG SỐNG CHUNG CHẬU CỦA NHAU -> tiếng thét GÂY TỬ VONG NGAY LẬP TỨC!"
    S5_Harvest:   "Nhổ với bảo hộ tai kín tuyệt đối, cắt nhỏ hầm nấu Mandrake Restorative Draught (Snape nấu; duy nhất giải hóa đá mắt gián tiếp Basilisk, kể cả bóng ma Nick qua phun sương!)."
  ecology_and_history:
    predator:     "Quái đầm lầy Dugbog cực thích đào ăn trộm Mandrake [T1:FB]."
    fatal_case:   "1912 [T2:PM]: Bộ trưởng Bộ Pháp thuật Anh Venusia Crickerly (1903-1912, cựu Thần Sáng) tử vong vì tai nạn làm vườn liên quan Mandrake (đính chính lỗi phụ gọi nhầm là HT!)."
    combat_1998:  "02/05/1998 (DH31): Sprout & Neville ném chậu Mandrake từ tường thành xuống làm bất tỉnh Tử thần Thực tử."

M03_Mangelwurzel:
  note: "Củ cải đường gia súc Muggle/nông trại, xuất hiện trong danh mục cây trồng/thảo dược."

M04_Mimbulus_Mimbletonia_and_Stinksap:
  origin: "Cực hiếm, bản địa vùng Assyria (chú Algie tặng Neville hè 1995, OP10)."
  look:   "Như xương rồng xám nhỏ không gai mà phủ chi chít NHỌT SƯNG, cả thân co bóp phập phồng như nội tạng bệnh."
  defense_stinksap: "Bị chọc mạnh -> phụt Stinksap xanh lục sẫm, KHÔNG độc, mùi 'phân bón ôi thối' (rancid manure). Ginny dọn trên tàu bằng Scourgify (OP10)."
  pungent_passage:  "TK 16 [T6:HL]: lỗi thu hoạch gây 'sóng thần Stinksap' để lại mùi thối >300 năm không Scourgify nào tẩy sạch tại hành lang Pungent Passage — Clock Tower Wing nối Tháp DADA <-> Tháp Tây (bản đạo cụ Bản đồ phim đặt ở Tầng 7 nối Porticus Olidus/Poltergeist Passage/Runic Corridor)."
  trivia: "Mật khẩu Tháp Gryffindor 09/1995 = 'Mimbulus mimbletonia'. Mở rộng game có nhắc tinh chất chống nhút nhát (0 xác nhận trong sách gốc)."

M05_Mistletoe_and_Moly:
  Mistletoe: "Tầm gửi (Luna tin chứa Nargles!); quả dùng trong Antidote to Common Poisons & Forgetfulness."
  Moly:      "Thân đen, hoa trắng, khá hiếm (One Thousand Magical Herbs). Ăn trực tiếp giúp hóa giải bùa mê/phù phép (counteract enchantments — gốc thần thoại Odyssey)."

M06_Moondew:
  discovery: "Nữ tư tế Druid Ireland Cliodna (FW) phát hiện."
  look_uses: "Hoa xanh lam tụ sương bạc dưới đêm trăng -> thành phần Wiggenweld Potion [T6:Games]."

N01_Nifflers_Fancy:
  source_book: "Wonderbook: Book of Potions (TK 16 Zygmunt Budge)."
  look_lore:   "Lá ánh đồng lấp lánh hút mạnh loài Niffler; phù thủy cổ dùng làm tiền xu trao đổi trước khi đúc Galleon/Sickle/Knut. 1 trong 4 vị của Potion of All Potential."

P01_Peppermint_and_Poison_Ivy:
  Peppermint: "Bạc hà — khử tác dụng phụ hát/véo mũi của Elixir to Induce Euphoria (mẹo Hoàng tử Lai); dùng cho Invigoration, Memory, Cough, Calming."
  Poison_Ivy: "Thường xuân độc — thành phần Baneberry Potion."

P02_Pritchers_Porritch:
  source_book: "Wonderbook: Book of Potions." | note: "Thảo mộc hiếm mọc tại Khu Vườn Phù phép; 1 trong 4 vị của Potion of All Potential."

P03_Puffapod:
  look_mech: "Quả vỏ đậu mập màu hồng chứa hạt sáng bóng (PA8, Năm 3). Đánh rơi hạt xuống đất hoặc va vật rắn -> BÙNG NỞ HOA RỰC RỠ TỨC THÌ (Ron lỡ làm rơi 10/1993!). Mở rộng game cổ: ném trúng Troll gây hắt hơi."

P04_Pumpkins_and_Pungous_Onion:
  Pumpkins:      "Bí ngô Muggle thường nhưng Hagrid ếm Engorgio to cỡ túp lều mỗi Halloween."
  Pungous_Onion: "Hành tím mùi cực hăng — dùng trong Cure for Boils, Caxambu Style Borborygmus."

S01_Sage_and_Scurvy_Grass:
  Sage:         "Xô thơm — Memory Potion, Boil Bursting."
  Scurvy_Grass: "Cỏ thìa — Confusing Concoction, Befuddlement Draught, Invigoration Draught."

S02_Screechsnap:
  trait: "Cây 'bán tri giác' (semi-sentient) — biết động đậy, kêu ré & cảm đau/dễ chịu (OP25, 01/1996)."
  care:  "Bón thừa phân rồng -> giãy giụa kêu ré khó chịu (Susan Bones lỡ tay khi nghe chuyện vượt ngục Azkaban!)."

S03_Self_Fertilising_Shrub:
  note: "Cây bụi tự tạo/hấp thụ dưỡng chất không cần bón phân ngoài liên tục; bài luận Năm 5 'Essay on self-fertilising shrubs' (OP14)."

S04_Snargaluff:
  look: "Lúc đứng yên giống hệt gốc cây khô xù xì vô hại (gnarled stump)."
  harvest_4_steps: # [T1:HBP14 — N.E.W.T. Năm 6]
    1: "Vừa tới gần -> chùm dây gai như mâm xôi phóng quất tới (bắt buộc nhóm 2-3 người, găng da rồng, kéo secateurs)."
    2: "Chộp 2 dây leo THẮT NÚT BUỘC LẠI -> giữa đám cành mở ra 1 lỗ tối."
    3: "Thọc tay vào (miệng lỗ đập sập kẹp chặt khuỷu tay như bẫy!) -> đồng đội kéo căng dây leo 2 bên để giải thoát."
    4: "Rút ra quả Snargaluff pod (xanh lục, đập thình thịch cỡ bưởi); bổ đôi lấy các củ xanh nhạt ngọ ngoạy 'y hệt giun xanh' (ngon/tươi nhất khi mới tách; cách ép nước ghi trong Flesh-Eating Trees of the World)."
  lore: "Trồng trước sân nhà Lovegood (DH20); đêm 02/05/1998 (DH30) Sprout giao rổ Snargaluff pods cho Peeves ném xuống đầu Tử thần Thực tử."

S05_Sneezewort_and_Sopophorous_Plant:
  Sneezewort:        "Cỏ hắt hơi — thành phần Befuddlement Draught."
  Sopophorous_Plant: "Sinh hạt Sopophorous trơn cứng cực khó cắt (mẹo Hoàng tử Lai HBP9: ép phẳng bằng mặt dẹt dao bạc ra nhiều nước cốt hơn -> Draught of Living Death)."

S06_Spiky_Plants_and_Squill:
  Spiky_Bush:         "[T6:PS Game] Bụi gai bắn trả khi tới gần -> đốt từ xa bằng Incendio."
  Spiky_Prickly:      "[T6:CoS Game] Dạng trồng (thân xanh, gai vàng to) bắn gai -> cắt bằng Diffindo; dạng hoang (thân mảnh, gai nâu dài) không bắn nhưng chớ chạm tay."
  Squill:             "Củ hành biển (Squill bulb) — thành phần Felix Felicis."

T01_Thaumatagoria:
  etym: "Hy Lạp thaûma = phép màu/kỳ tích (Wonderbook: Book of Potions)."
  lore: "Hiếm tới mức Zygmunt Budge suốt đời tưởng chỉ là truyền thuyết! 1 trong 4 vị của Potion of All Potential."

U01_Umbrella_Sized_Flowers:
  note: "Hoa khổng lồ to bằng chiếc ô treo trần Nhà kính 3 (CS6), tỏa mùi hương nồng quyện mùi đất ẩm & phân rồng."

V01_Venomous_Tentacula:
  look_behavior: "Dây leo khổng lồ xanh đậm/đỏ tía mang xúc tu gai có răng nanh, quất/đâm lén sau lưng, phun nọc độc/mực ăn mòn gây rát bỏng chết người. Tự nhiên ăn Chizpurfle & Doxies. Khắc chế: Diffindo (cắt xúc tu làm choáng) / Incendio."
  black_market:  "Hạt giống = Hàng cấm Loại C (Class C Non-Tradeable)! OP11 (1995): Mundungus đòi 20G -> Fred mặc cả 10G chế Skiving Snackboxes; lá khô tới 21G (Slughorn trộm ở Nhà kính tháng 04/1997!)."
  lore:          "Cắn chết ông Elphinstone Urquart (chồng McGonagall ~1985); Derwent Shimpling ăn cả cây sống sót (da tím suốt đời); Neville thả xuống tiền sảnh đêm 02/05/1998."

W01_Whomping_Willow:
  rarity: "Cực hiếm, có tri giác & cực bạo lực (Scotland & Rừng Dean). Gãy cành phải băng bó nẹp như tay người (Sprout CS6)."
  hogwarts_tree:
    planted: "Khoảng 1971, ngay trên miệng hầm bí mật dẫn sang Lều Hét -> bảo vệ Remus Lupin hóa sói (ban đầu chỉ Dumbledore, McGonagall, Pomfrey, Sprout & Lupin biết)."
    stop_knot: "Chọc gậy dài (hoặc Crookshanks) nhấn vào MẤU SẦN SÁT GỐC -> cả cây đông cứng bất động!"
    incidents: "1970s: Davey Gudgeon suýt mất 1 mắt khi chơi trò chạm thân -> cấm HS lại gần! Sirius lừa chỉ mấu cho Snape suýt chết | 01/09/1992: Xe bay Ford Anglia đâm gãy cành | 11/1993: Nimbus 2000 vỡ tan nát | 1994: Crookshanks nhấn mấu | 1998: Voldemort ẩn tại Lều Hét dùng lối này."

W02_Wiggentree:
  species: "[T2:PM] Một dạng ma thuật của cây THANH LƯƠNG TRÀ (Rowan) — chạm tay vào thân cây bảo vệ khỏi MỌI Sinh vật Hắc ám!"
  symbiosis: "Nơi sinh sống đặc trưng của Bowtruckle (phải dỗ bằng rận gỗ trước khi bóc vỏ/lấy gỗ làm đũa)."
  uses: "Vỏ thân -> Wiggenweld Potion (truyện Leticia Somnolens!) | Cành nhỏ -> Love Potion Antidote."

W03_Witchs_Ganglion_and_Wormwood:
  Witchs_Ganglion: "Thực vật thủy sinh cực hiếm ở ao hồ Viễn Đông, củ đỏ thẫm đập thình thịch (Book of Potions -> Potion of All Potential)."
  Wormwood:        "Ngải cứu đắng (ngôn ngữ hoa: vắng bóng/cay đắng); nước cốt Infusion/Essence dùng nền Draught of Living Death, Euphoria, Invigoration, Healing, Oculus."

Z_Misc_and_Herbology_Books:
  misc_flora: "Sugar Shrub | Toad-eating plant | Vampiric vegetation | Walking plant | Wax vegetables | Wild rice | Christmas Roses | Agapanthus | Artichoke | Runner Beans | Privet | Acacia/Alder/Mahogany/Rosewood/Snakewood (cây gỗ đũa phép)."
  books_6:
    - "One Thousand Magical Herbs and Fungi — Phyllida Spore (SGK Năm 1+; lỗi in 'One HUNDRED' bản Anh Q1 Ch.14 & 'A Thousand' bản Mỹ Q6)."
    - "Flesh-Eating Trees of the World (cách ép nước cốt Snargaluff pods — Hermione cầm ở HBP14)."
    - "Magical Mediterranean Water-Plants and Their Properties (tra cứu Gillyweed Vòng 2)."
    - "Winogrand's Wondrous Water Plants — Selina Sapworthy | Magical Water Plants of the Highland Lochs."
    - "Goshawk's Guide to Herbology | Shrubs & Trees for the Garden (Arthur Osborn) | The Spore Scrolls | Hogwarts Castle: A History of Cultivated Fungus."
```
