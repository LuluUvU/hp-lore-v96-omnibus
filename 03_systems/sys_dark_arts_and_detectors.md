---
shard_id: "sys_dark_arts_and_detectors"
scope: "ON_DEMAND"
era_lock: "ANCIENT - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Dark Arts", "Nghệ thuật Hắc ám", "Dark Detectors", "Sneakoscope", "Secrecy Sensor", "Probity Probe", "Foe-Glass", "Opal Necklace", "Hand of Glory", "Poisonous Candle", "Peruvian Instant Darkness", "Herpo the Foul", "Ekrizdis", "Necromancy", "Inferi", "Borgin & Burkes", "Khu Vực Cấm"]
timeline_locks:
  - "Trước 100 SCN: Herpo the Foul ấp Basilisk & tạo Horcrux đầu tiên"
  - "TK 15: Ekrizdis xây pháo đài Azkaban | 1703-1798: Edgar Stroulger phát minh Sneakoscope"
  - "1717: Cấm 3 Lời nguyền Không thể Tha thứ (chung thân Azkaban)"
  - "1992-08: Harry lạc vào Borgin & Burkes thấy Opal Necklace, Hand of Glory & Vanishing Cabinet"
  - "1996-10: Katie Bell chạm Opal Necklace bị thương nặng | 1997-06-30: Draco dùng Darkness Powder + Hand of Glory"
  - "1997-1998: Voldemort nắm quyền -> Dark Arts dạy bắt buộc tại Hogwarts (Amycus Carrow)"
---

# BÁCH KHOA `DARK ARTS` (HẮC THUẬT), `DARK DETECTORS` & VẬT PHẨM CẤM CHỢ ĐEN

## I. PHÂN TẦNG `DARK ARTS` & LỊCH SỬ CÁC PHÙ THỦY HẮC ÁM CỔ – CẬN ĐẠI
```yaml
dark_arts_taxonomy:
  definition:     "Nhóm phép thuật, độc dược, sinh vật & cổ vật chủ đích GÂY HẠI, ĐAU ĐỚN, THAO TÚNG TÂM TRÍ, ĐOẠT MẠNG hoặc XÂM PHẠM TỰ NHIÊN (luôn đòi hỏi ý đồ hắc ám / intent). Không có ranh giới tuyệt đối giữa Jinx/Hex/Curse nhưng tăng dần độ tàn bạo."
  4_pillars:
    1_Dark_Spells:    "3 Unforgivables (Avada Kedavra, Crucio, Imperio — án Azkaban từ 1717) | Sectumsempra | Fiendfyre | Morsmordre | Dolohov's Curse | Entrail-Expelling Curse | Flagrante & Gemino Curse | Horcrux-Making | Oscausi | Protego Diabolica | Taboo."
    2_Dark_Potions:   "Drink of Despair (Emerald Potion) | Regeneration Potion | Rudimentary Body Potion | Death Potion (MACUSA) | Poisonous potions (No. 07, No. 86, Baneberry, Bloodroot, Moonseed, Noxious, Undetectable Poisons) | Dai Ryusaki's Mind-Enhancing [HM]."
    3_Dark_Creatures: "Không tính sinh vật chỉ nguy hiểm như Rồng; nhóm Hắc ám gồm: Dementor, Lethifold, Boggart, Basilisk, Red Cap, Grindylow, Kappa, Hinkypunk, Vampire, Werewolf (trăng tròn), Hag, Inferi, Mummy, Zombie, Obscurus."
    4_Dark_Objects:   "Horcruxes, Opal Necklace, Hand of Glory, Poisonous Candles, Biting Teacups, Bloodstained Cards, Shrunken Heads, Cursed Books (Magick Moste Evile, Secrets of the Darkest Art, Eye-burning book), Bút lông Đen rạch tay của Umbridge."
  necromancy_and_obscurus:
    Necromancy:       "Chiêu hồn/điều khiển xác chết tạo Inferi (KHÔNG hồi sinh linh hồn thật — trái luật Bertrand de Pensées-Profondes!); sách 'The Nightshade Guide to Necromancy'."
    Obscurus:         "Ký sinh hắc ám do trẻ <11t bị bạo hành & tự đè nén phép (đa số chết <10t; Credence Barebone, Ariana Dumbledore?)."
    Dementors_Kiss:   "Án tối cao hút sạch linh hồn để lại vỏ xác rỗng vẫn thở nhưng không ý thức."

notable_dark_wizards_timeline:
  - { name: "Herpo the Foul", era: "Hy Lạp cổ (<100 SCN)", note: "Xà khẩu; ấp Tử xà Basilisk đầu tiên & tạo Horcrux đầu tiên (duy nhất 1 cái)." }
  - { name: "Morgan le Fay (Morgana)", era: "Trung cổ", note: "Kình địch Merlin, Animagus hóa chim, trị thương giỏi nhưng chuyên Hắc thuật." }
  - { name: "Emeric the Evil", era: "Trung cổ", note: "Khét tiếng Nam Anh; chủ nhân Đũa Cơm nguội (bị Egbert the Egregious giết)." }
  - { name: "Godelot & Hereward", era: "Trung cổ", note: "Godelot viết 'Magick Moste Evile' (Khu Vực Cấm) -> bị con trai Hereward bỏ đói chết trong hầm cướp Đũa Cơm nguội." }
  - { name: "Merwyn the Malicious", era: "Trung cổ", note: "Phát minh hàng loạt lời nguyền & bùa ác." }
  - { name: "Ekrizdis", era: "TK 15", note: "Phù thủy điên xây pháo đài Azkaban ngoài Biển Bắc để tra tấn thủy thủ Muggle -> nguồn ổ Giám ngục." }
  - { name: "Raczidian", era: "Cổ (Book of Spells)", note: "Xua Giám ngục đánh làng Eliana -> thua Patronus chuột bạc của Illyius; cố niệm Patronus bị giòi trắng ăn thịt sống." }
  - { name: "Barnabas Deverill & Loxias", era: "TK 18", note: "Hai chủ nhân hung tàn nối tiếp nhau của Đũa Cơm nguội." }
  - { name: "Gormlaith Gaunt", era: "TK 17 (1635)", note: "Dì cuồng tín của Isolt Sayre; lời nguyền ngủ định danh & khóa ngủ đũa Slytherin." }
  - { name: "Gellert Grindelwald", era: "1883-1998", note: "Đuổi khỏi Durmstrang 16t; Chiến tranh Toàn cầu 1920s-1945; 'For the Greater Good'; thua Dumbledore 1945 -> giam Nurmengard." }
  - { name: "Lord Voldemort", era: "1926-1998", note: "Tom Marvolo Riddle; người ĐẦU TIÊN xé linh hồn 7 phần (6 Horcrux + mảnh vỡ Harry); tự bay không chổi." }
  - { name: "Delphini Riddle ('The Augurey')", era: "1998-2021+ [T3:Q8]", note: "Con gái Voldemort & Bellatrix; Xà khẩu, bay không chổi, Avada/Crucio/Confundus/Fulgari; giam chung thân Azkaban." }
```

## II. BỘ THIẾT BỊ DÒ HẮC ÁM & AN NINH (`DARK DETECTORS` — CHUẨN `HP LEXICON`)
*(Lưu ý kiểm chứng: **KHÔNG** có thiết bị tên `"Honesty Detector"` trong chính sử — danh sách chuẩn gồm 7 thiết bị/hệ bùa dưới đây!)*

| Thiết bị / Bùa | Ngoại hình & Người chế tạo | Cơ chế Hoạt động, Giới hạn & Ghi chú Chính sử |
| :--- | :--- | :--- |
| **`Sneakoscope`** *(+ `Pocket`)* | Con quay thủy tinh phát sáng · **Edgar Stroulger (`1703–1798`)** | **Sáng rực, xoay tít & hú rít** khi có kẻ thiếu đáng tin/dối trá quanh đó. *Lưu ý:* Bản bỏ túi rẻ tiền Ron mua ở Ai Cập (hè 1993) hú liên tục bị tưởng hỏng — thực chất do **chuột Scabbers = Pettigrew** nằm ngay trong toa tàu! Loại lớn cực nhạy ở VP Moody (1994); Hermione tặng Harry dịp 17t (`DH7`). |
| **`Secrecy Sensor`** | Anten tivi vàng ngoằn ngoèo | **Rung & ngân vo ve** khi dò thấy sự che giấu hoặc nói dối. Vô dụng ở Hogwarts (kêu suốt vì HS nói dối đã làm bài tập!). Filch chọc rà HS đầu năm 6 (`HBP11–12`) → tịch thu **đầu người teo nhỏ của Crabbe**. |
| **`Probity Probe`** *(`Security wand`)* | Thanh kim loại vàng dài, mảnh, dẻo | Quét dọc trước/sau cơ thể (như máy dò kim loại Muggle) để phát hiện **bùa che giấu & vật ma thuật giấu kín** (*Eric Munch* dùng tại Atrium `OP7`; rà cửa Gringotts `DH26`). *Cảnh báo:* Từng bị dùng kiểu "nội soi" thô bạo lên *Arkie Philpott* (`HBP6`)! |
| **`Foe-Glass`** *(Gương Soi Thù)* | Tấm gương lớn *(chơi chữ *foe/faux*)* | Không phản chiếu phòng mà hiện **bóng kẻ thù của chủ nhân** — xa thì mờ, lại gần thì rõ nét (*Crouch Jr./Moody 1994: "Thấy lòng trắng mắt chúng là lúc mở rương!"*). **Hạn chế:** Mọi Dark Detector **đều có thể bị đánh lừa** (lời Harry tại D.A. `OP18`). |
| **`Stealth Sensoring Spells`** | Hệ bùa không lời | Báo động khi có người tàng hình/cải trang vượt ranh giới cửa/hành lang (Umbridge ếm VP sau vụ 2 Niffler `OP32`). |
| **`Thief's Downfall`** | Thác nước ngầm Gringotts | Rửa sạch tức thì mọi bùa ngụy trang, *Polyjuice* & bùa ẩn giấu rồi lật nghiêng xe goòng (`DH26`). |
| **`Wand Analyzer`** | Dụng cụ kiểm tra đũa | Dùng kiểm định lõi/độ toàn vẹn đũa phép (Lễ Cân Đũa Tam Pháp Thuật `13/11/1994`, `GF18`). |

## III. DANH MỤC CỔ VẬT HẮC ÁM & CHỢ ĐEN (`BORGIN & BURKES` / `KNOCKTURN ALLEY`)
```yaml
dark_and_black_market_items:
  Opal_Necklace:
    price:   "1.500 Galleon (Borgin & Burkes, HBP — xác nhận Wizarding World!)."
    label:   "'Caution: Do Not Touch. Cursed – Has Claimed the Lives of Nineteen Muggle Owners to Date.'"
    effect:  "Chạm da trần qua lỗ rách găng tay -> nâng nạn nhân lơ lửng cao 6ft (~1.8m), mắt vô hồn rồi gào thét đau đớn tột cùng quằn quại; không chữa kịp = tử vong; chữa kịp mất ~6 tháng hồi phục tại St. Mungo (Katie Bell 10/1996!). Chạm cả bàn tay/đeo cổ = chết gần như tức thì."
    plot:    "Draco Malfoy mua hè 1996 -> Imperius Madam Rosmerta -> Katie Bell chuyển nhầm."

  Hand_of_Glory:
    look:    "Bàn tay người khô quắt đặt trên gối nhung (gốc truyền thuyết Anh: tay tử tù treo cổ)."
    effect:  "Cắm nến -> CHỈ người cầm nhìn thấy ánh sáng. ĐẶC BIỆT: chiếu xuyên qua được MÀN ĐEN của Peruvian Instant Darkness Powder (khi hầu hết bùa tạo sáng thường đều thất bại!)."
    plot:    "Draco đòi mua hè 1992 (CS4) -> dùng dẫn đường cho Tử thần Thực tử đêm 30/06/1997 (HBP6/27)."

  Peruvian_Instant_Darkness_Powder:
    origin:  "Nhập khẩu từ Peru bởi Fred & George Weasley (bán tại #93 Hẻm Xéo — WWW)."
    effect:  "Ném ra tạo màn bóng tối đặc kịt tức thời kháng hầu hết bùa sáng (trừ Hand of Glory!); cực tiện tẩu thoát."

  Blood_Quill_Umbridge:
    type:    "Dụng cụ tra tấn bất hợp pháp"
    effect:  "Bút lông ngỗng đen dài nhọn, viết không cần mực — RÚT CHÍNH MÁU người viết & KHẮC SẸO TRỰC TIẾP dòng chữ lên mu bàn tay ('I must not tell lies' — Harry & Lee Jordan 1995-96; để sẹo vĩnh viễn!)."

  Borgin_Burkes_Shelf:
    items:   "Tủ Biến Mất (Vanishing Cabinet nối Phòng Yêu Cầu) | Poisonous Candles (nến độc) | Bộ bài dính máu (Bloodstained playing cards) | Dây thừng treo cổ (Hangman's rope) | Đầu người teo nhỏ (Shrunken head) | Mặt nạ ác quỷ | Mắt thủy tinh nhìn chằm chằm | Borgin's Bottled Curio [MA] | Hộp bột Wartcap (bẫy nhà Black làm phồng rộp tay Sirius)."

  Other_Cursed_Texts_and_Items:
    items:   "Secrets of the Darkest Art (Owle Bullock — cách tạo & hủy Horcrux) | Magick Moste Evile (Godelot) | Eye-burning book (đốt mù mắt) | Sonnets of a Sorcerer (nói vần suốt đời) | Bewitched book ở Bath (không ngừng đọc) | Shrieking book | Cursed Hat | Biting Teakettle | Nose-Biting Teacup | Crown of Mneme [HM - Dai Ryusaki]."
```
