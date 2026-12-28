---
shard_id: "cul_hogwarts_daily_rules_uniforms_detention"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["đồng phục", "áo chùng", "huy hiệu", "Huynh trưởng", "Prefect", "Thủ lĩnh", "Điểm Nhà", "Cúp Nhà", "đồng hồ cát", "cấm túc", "Detention", "mật khẩu", "Bà Béo", "Ravenclaw", "câu đố", "bài hát trường", "/inv", "/dev"]
timeline_locks:
  - "1991-92: Gryffindor 482 (312+170) > Slytherin 472 > Ravenclaw 426 > Hufflepuff 352"
  - "1992-93: Gryffindor thắng (+400 Harry/Ron) | 1993-94: Gryffindor thắng nhờ Cúp Quidditch"
  - "1995-96: Chỉ GV & Inquisitorial Squad trừ được điểm; cấm túc Bút máu Umbridge"
  - "1997-98: Anh em Carrow ép cấm túc tra tấn Cruciatus"
---

# NỘI QUY HOGWARTS VI MÔ: ĐỒNG PHỤC, `4` ĐỒNG HỒ CÁT, `6` MÔ-TÍP CẤM TÚC, MẬT KHẨU & CÂU ĐỐ

## I. QUY CHUẨN ĐỒNG PHỤC (`PS5`), KHÁC BIỆT SÁCH–PHIM & HUY HIỆU
```yaml
hogwarts_uniforms_and_badges:
  official_book_list_PS5: # 100% nguyên bản thư nhập học (Madam Malkin, Hẻm Xéo)
    - "3 bộ áo chùng làm việc màu đen trơn (plain black work robes)."
    - "1 nón nhọn màu đen trơn (dùng ban ngày trên lớp)."
    - "1 đôi găng tay bảo hộ (da rồng hoặc tương đương — Thảo dược/CoMC/ngày lạnh)."
    - "1 áo choàng mùa đông màu đen có khóa cài bạc (silver fastenings)."
    - "TẤT CẢ quần áo bắt buộc phải khâu THẺ TÊN (name tags)."
  book_vs_film_style:     "[T1:Sách] HS mặc áo chùng đen trơn (lễ phục dạ hội mới sặc sỡ). [T4:Phim & RP Anh 1990s] Bổ sung áo sơ mi trắng, cà vạt/áo len cổ V/khăn sọc theo màu 4 Nhà & áo chùng lót màu Nhà -> dùng [T4] để dễ nhận diện trực quan, giữ tùy chọn đổi về [T1]."
  npc_dress_habits:       "Hermione: cài nút phẳng phiu kín cổ, cặp nặng | Ron: áo cũ của anh/cà vạt lệch, ngắn cổ tay | Draco: may đo lụa/vải xịn phẳng không nếp nhăn | Luna: hoa tai mận Dirigible, dây chuyền nút chai Bia bơ, kính Spectrespecs | Dumbledore: áo chùng tím/đỏ thêu sao, kính nửa vầng trăng | McGonagall: lục bảo/tartan Scotland."
  badges_and_formal_rule: "3 huy hiệu: Huynh trưởng (Prefect — 'P' bạc, 2 HS Năm 5/Nhà), Thủ lĩnh Nam/Nữ sinh (Head Boy/Girl — Năm 7), Đội trưởng Quidditch. Sau lễ hội đặc biệt (Dạ vũ Giáng sinh / Halloween) tự quay về đồng phục ngày thường. (Huyền hiệu S.P.E.W. = 2S; huy hiệu Đội Thanh tra = chữ 'I' bạc)."
  school_motto_and_song:  "Khẩu hiệu: 'Draco dormiens nunquam titillandus' (Đừng bao giờ cù lét con rồng đang ngủ). Bài hát 'Hogwarts, Hogwarts, Hoggy Warty Hogwarts' — ai thích giai điệu nào hát kiểu đó (song sinh Weasley luôn hát chậm như đám ma!)."
```

## II. HỆ `4` ĐỒNG HỒ CÁT ĐÁ QUÝ, ĐIỂM NHÀ & QUYỀN TRỪ ĐIỂM
| Nhà | Đá quý trong đồng hồ cát (`T1:PS15/OP28`) | Cúp Nhà chính sử đã xác nhận | Định kiến xã hội thường gặp giữa 4 Nhà |
| :--- | :--- | :--- | :--- |
| **Gryffindor** | **Hồng ngọc** (*Rubies*) | `1991–92` (**482** = 312+170) · `1992–93` (+400) · `1993–94` | Bị chê *"hữu dũng vô mưu, thích làm màu, được Dumbledore thiên vị"*. |
| **Slytherin** | **Lục bảo** (*Emeralds*) | 6–7 năm liên tiếp trước `1991` · `1991–92` hạng 2 (**472**) | Bị nghi kỵ *"độc ác, cái nôi Tử thần Thực tử, kiêu ngạo huyết thống"*. |
| **Ravenclaw** | **Lam ngọc** (*Sapphires*) | `1991–92` hạng 3 (**426**) | Bị gọi *"mọt sách lạnh lùng, lập dị, hay chơi khăm kẻ chậm"*. |
| **Hufflepuff** | **Kim cương** (*Diamonds*) *(phim/đạo cụ hay dùng vàng/topaz)* | `1991–92` hạng 4 (**352**) | Bị coi thường *"tầm thường, thừa thãi, hiền quá hóa đần"* (thực tế: trung thành & bền bỉ nhất!). |

* **Luật cộng/trừ điểm (`PS15, OP28`):** Giáo sư nói số điểm → đá quý trong đồng hồ cát tại Sảnh Tiền sảnh tự rơi/nhảy lên ngay tức khắc! **Bất nhất canon `CS9` vs `OP`:** Ở `CS9`, Huynh trưởng **Percy Weasley** trừ `-5` của Ron; sang `OP` lại ghi **chỉ Giáo sư** (và `Inquisitorial Squad` năm 1996) mới có quyền trừ điểm!
* **Khung định mức RP:** Trả lời đúng `+5 → +10` · Xuất sắc/Cứu nguy hiếm `+20 → +50` (cứu trường `+170/+400`) · Đi muộn/Cãi/Sai sót `-5 → -10` · Ra ngoài giờ giới nghiêm/Phá luật nặng `-20 → -50` (vụ Rồng `Norbert` 1992 = `-50 × 3 = -150`!).

## III. `6` MÔ-TÍP CẤM TÚC (`DETENTION`) & ĐỒ VẬT BỊ CẤM (`437` MỤC CỦA FILCH)
| # | Giám sát / Kiểu cấm túc | Hình thức thực thi & Ví dụ Chính sử (`HP Lexicon`) |
| :-: | :--- | :--- |
| **1** | **Argus Filch** *(Lao dịch 0 phép)* | Lau cúp/huy chương sáng bóng bằng tay không dùng đũa (Ron nôn sên `CS7`), chà sàn đá lạnh, sắp xếp hàng nghìn hồ sơ vi phạm của nhóm Đạo tặc (Harry `HBP`). |
| **2** | **Severus Snape** *(Sơ chế kinh dị)* | Rút ruột thùng cóc có sừng (*horned toads* — Neville làm vỡ vạc thứ 6, `GF14`!), bóc sâu *Flobberworm*, lột vỏ/cạo vạc bẩn tới nửa đêm. |
| **3** | **Minerva McGonagall** *(Học thuật/Kỷ luật)* | Chép phạt dài, thu dọn phòng học không phép, mất quyền ra Hogsmeade (*Neville mất danh sách mật khẩu 1993-94*). |
| **4** | **Rubeus Hagrid** *(Thực địa nguy hiểm)* | Đi tuần **Rừng Cấm** ban đêm tìm Kỳ lân bị thương (`PS15`), cắt chậu cây/chăm quái thú. |
| **5** | **Dolores Umbridge** *(Bất hợp pháp — 1995–96)* | **Bút lông ngỗng Đen (`Blood Quill`)** tự rút máu khắc sẹo dòng *"I must not tell lies"* lên mu bàn tay (Harry, Lee Jordan — sơ cứu bằng *Murtlap Essence*). |
| **6** | **Amycus & Alecto Carrow** *(Thời chiến — 1997–98)* | Cấm túc biến thành tra tấn bằng **`Cruciatus Curse`** (ép học sinh khác thi triển!). |
| *Phụ* | **Gilderoy Lockhart** *(1992–93)* | Ngồi trả lời hàng trăm thư người hâm mộ đến tối muộn (`CS7`). |

* **Đồ cấm tiêu biểu của Filch:** *Dungbombs, Stink Pellets, Belch Powder, Fanged Frisbees, Ever-Bashing Boomerangs, Screaming Yo-yos, Nose-Biting Teacups, Frog Spawn Soap, Hiccup Sweets, đồ chơi Zonko's & Weasleys' Wizard Wheezes, Tình dược*.

## IV. BẢNG MẬT KHẨU `4` NHÀ & CÂU ĐỐ CỬA `RAVENCLAW`
```yaml
house_passwords_canon:
  Gryffindor_FatLady:
    Y1_1991_92: "Caput Draconis | Pig Snout"
    Y2_1992_93: "Wattlebird"
    Y3_1993_94: "Fortuna Major | Flibbertigibbet | Oddsbodikins | Scurvy cur [Sir Cadogan!]" # Sir Cadogan đổi liên tục 2-3 lần/ngày -> Neville phải ghi giấy -> rơi vào tay Sirius!
    Y4_1994_95: "Balderdash | Fairy Lights | Banana Fritters"
    Y5_1995_96: "Mimbulus Mimbletonia"
    Y6_1996_97: "Abstinence | Dilligrout | Quid Agis | Tapeworm | Baubles"
  Slytherin:  "Đổi mỗi 2 tuần (Y2 1992: 'Pure-blood')."
  Hufflepuff: "Cố định >1000 năm: gõ thùng hàng 2 cái thứ 2 từ dưới lên nhịp 'Hel-ga Huf-fle-puff' (sai -> xịt giấm!)."
  Prefects_Bathroom_Y4: "Pine-fresh (tầng 5, cạnh tượng Boris the Bewildered)."

ravenclaw_eagle_riddles:
  canon_verified_2:
    - "Q: 'Which came first, the phoenix or the flame?' -> A: 'A circle has no beginning.' (Luna Lovegood, DH29)."
    - "Q: 'Where do Vanished objects go?' -> A: 'Into non-being, which is to say, everything.' (Minerva McGonagall, DH30)."
  rp_style_pool_noncanon: # Đánh dấu rõ là kho bổ trợ RP cùng văn phong triết học Ravenclaw!
    - "Q: 'Thứ gì vỡ ngay khi ngươi gọi tên nó?' -> A: 'Sự im lặng.'"
    - "Q: 'Thứ gì càng lấy đi nhiều lại càng lớn ra?' -> A: 'Một cái hố.'"
    - "Q: 'Ta có thành phố nhưng không có nhà, có sông nhưng không có nước?' -> A: 'Tấm bản đồ.'"
    - "Q: 'Ai tạo ra ta chẳng cần ta, ai mua ta chẳng dùng ta, ai dùng ta chẳng thấy ta?' -> A: 'Chiếc quan tài.'"
```
