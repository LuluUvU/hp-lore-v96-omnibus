```markdown
---
shard_id: "sys_powers_tech_admissions"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["29 quyền năng", "Xà ngữ", "Metamorphmagus", "Animagus", "Obscurial", "Maledictus", "Seer", "công nghệ", "điện", "Mordicus Egg", "BWBC", "xe bay", "Book of Admittance", "Hatstall"]
timeline_locks:
  - "0990s: Lập Bút Lông ngỗng Chấp nhận & Sổ Ghi danh tại Hogwarts"
  - "1692: Đạo luật Bảo mật chia cắt công nghệ phù thủy khỏi công nghiệp Muggle"
  - "1935: Jocunda Sykes bay chổi Oakshaft 79 vượt Đại Tây Dương (thay tàu thủy)"
  - "1980s: Bộ Anh bác bỏ đài truyền hình BWBC (luận thuyết Mordicus Egg)"
---

# 29 QUYỀN NĂNG MA THUẬT, XUNG ĐỘT CÔNG NGHỆ ĐIỆN & CƠ CHẾ TUYỂN SINH HOGWARTS

## I. 7 NĂNG LỰC HIẾM & GIỚI HẠN CỨNG
| Năng lực | Nguồn | Giới hạn cứng & Cái giá | Nhân vật & Ngoại lệ Canon |
| :--- | :---: | :--- | :--- |
| **1. `Parseltongue`** *(Xà ngữ)* | Bẩm sinh / Mảnh hồn | Cộng đồng kỳ thị (coi là Hắc ám). Không tự học được (*Ron chỉ bắt chước âm `"Open"`*; *Isolt Sayre hiểu nhưng không nói được*). | Slytherin, Gaunts, Voldemort, Harry *(mất sau 1998)*, Delphini `[Q8]`, Rionach Steward. **Dumbledore hiểu nhưng không nói**; **Nagini niệm được chú bằng Xà ngữ**. |
| **2. `Metamorphmagus`** | Bẩm sinh | Bộc lộ vài giờ sau sinh; đổi diện mạo/tuổi/giới dạng người (*chưa rõ hóa thú*). **Sốc/trầm cảm nặng làm tắt tạm thời** (*Tonks 1996*). | Nymphadora Tonks & Teddy Lupin (`11/04/1998`). |
| **3. `Animagus`** | Học + Nghi lễ | 1 loài cố định khớp bản chất (không tự chọn); giữ 100％ trí người; không đăng ký = **án Azkaban**. Phổ biến ở Uagadou (châu Phi). | McGonagall, James, Sirius, Peter, Rita Skeeter, Mudiwa Onai `[HL]` (`7` người đăng ký TK 20). |
| **4. `Obscurial / Obscurus`** | Chấn thương + Tự đè nén phép | Năng lượng ký sinh tàn phá; **đa số chết <10t**. Tách khỏi vật chủ -> vật chủ chết (*bé Sudan 1926*). Harry không bị vì Dursley giấu tiệt sự tồn tại phép thuật. | Credence Barebone *(sống lâu nhờ ma lực khổng lồ)*, bé gái Sudan, Ariana Dumbledore *(sống tới 14t, mô tả trùng khít `[T1]`)*. |
| **5. `Maledictus`** `[FB2]` | Huyết nguyền mẹ→con gái | Khác *Animagus*: ban đầu biến qua lại, dần **kẹt vĩnh viễn thành thú không thể hoàn nguyên**. | Nagini *(1920s còn dạng người ở Circus Arcanus)*. |
| **6. `Legilimency / Occlumency`** | Học *(hiếm: bẩm sinh)* | Giao tiếp mắt là chìa khóa; thâm nhập thô bạo phá hủy vĩnh viễn não nạn nhân (*Bertha Jorkins*). | Thiên phú: Queenie Goldstein `[FB]`. Bậc thầy: Snape, Dumbledore, Voldemort, Bellatrix, Draco. |
| **7. `Seer`** *(Tiên tri)* | Bẩm sinh (*Inner Eye*) | Tiên tri thật chỉ bật khi mất ý thức nhập thần, xong quên sạch; **vẫn có thể hiểu sai** (*Grindelwald hiểu nhầm thị kiến Obscurial*). | Cassandra & Sybill Trelawney, Grindelwald, Mudiwa Onai. |

## II. 22 QUYỀN NĂNG & HIỆN TƯỢNG CÒN LẠI (ĐỦ 29/29)
```yaml
powers_8_to_29:
  08_Amortality:          "Phi sinh phi tử (Dementor, Boggart, Poltergeist) — không chịu cái chết sinh học."
  09_Immortality:         "Thuốc Trường sinh (Flamel 665t / Perenelle 658t -> mất dần khi hủy đá) | Máu Bạch kỳ mã (kéo dài nửa mạng bị nguyền)."
  10_Possession:          "Ký sinh hồn vào vật sống (Voldemort sau gáy Quirrell gây mùi thối -> át bằng tỏi; Nhật ký Riddle hút sinh khí Ginny gây mất trí từng chặng)."
  11_Apparition:          "Dịch chuyển nổ 'crack'; rủi ro Splinching; kém ổn định xuyên đại dương (trước 1935 đi tàu thủy). Gia tinh dùng tần số riêng xuyên kết giới Hogwarts."
  12_Unsupported_Flight:  "Bay tự do dạng người không vật nâng đỡ: Voldemort, Severus Snape, Delphini [Q8]."
  13_Gliding:             "Lướt không trọng lực sát đất (Dementor, Lethifold, Ghost)."
  14_Choranaptyxis:       "Phình to/thu nhỏ lấp kín không gian (Occamy; họ hàng: thằn lằn Moke co nhỏ như hạt cát -> da may túi chống trộm)."
  15_Invisibility_3Tier:  "(1) Áo Bảo bối Peverell-Potter: vĩnh cửu, kháng Accio | (2) Áo thường (lông Demiguise / Bedazzling Hex): phai & rách | (3) Disillusionment (bậc thầy như Dumbledore = tàng hình tuyệt đối) & Độc dược Tàng hình."
  16_Creature_MindRead:   "Queenie Goldstein & mắt vàng Mèo Wampus (thôi miên + Legilimency trực tiếp)."
  17_Hypnosis_Entrance:   "Điệu múa Veela (mất tự chủ nam giới), tiếng cười dụ trẻ của Erkling, khúc hát Manticore & Người cá Sirens."
  18_Precognitive_Sight:  "Demiguise thấy xác suất tương lai gần (chỉ bắt bằng hành vi phi logic); Qilin soi tâm thuần khiết & tương lai; Thunderbird cảm hiểm họa."
  19_Spell_Resistance:    "Da Rồng (điểm yếu mắt), da Graphorn (dày hơn da rồng!), Manticore, vỏ Skrewt, da dội phép Swooping Evil, lông Yeti, máu Khổng lồ."
  20_Superhuman_Strength: "Người Khổng lồ, Lai Khổng lồ (Hagrid bẻ cong nòng súng tay không), Troll, Ma cà rồng, Máu bò vàng Re'em."
  21_Petrification:       "Mắt Basilisk (trực diện=chết, gián tiếp qua gương/nước/máy ảnh/ma=hóa đá); mắt Gorgon; hơi thở/mắt Catoblepas."
  22_Animal_Comm:         "Chủ đũa Gỗ Táo giỏi giao tiếp loài vật; Kneazle (Crookshanks) nhận kẻ giả dạng & phối hợp Animagus; Cú định vị không cần địa chỉ."
  23_29_NonHuman_Resid:   "Ma thuật không đũa của Gia tinh, Yêu tinh, Pukwudgie, Genie; năng lượng tồn dư trong đũa thật tự nổ bất kiểm soát khi Muggle vung lên."
```

## III. XUNG ĐỘT CÔNG NGHỆ ĐIỆN & CƠ CHẾ TUYỂN SINH HOGWARTS
```yaml
magic_vs_muggle_tech:
  interference:    "Mật độ phép cao (Hogwarts) làm hỏng điện, vi tính, radar; bọ Chizpurfle gặm nguồn điện/phép. Tích đồ điện gia dụng trong nhà bị coi là tự thú pháp lực yếu."
  adopted_hybrids: "Ống nước & bồn cầu (TK 18 Corvinus Gaunt tận dụng che cửa Phòng chứa) | Đầu máy hơi nước Hogwarts Express (1827-35) | Radio Wireless & loa phóng thanh chạy bằng phép | Máy ảnh cơ rửa thuốc động | Ô tô & mô-tô độ bay (đội xe Bộ, Ford Anglia, mô-tô Sirius, thuần chủng lén giấu Rolls-Royce bay trong gara)."
  bwbc_1980s_ban:  "Đầu thập niên 1980 Bộ bác bỏ đài truyền hình British Wizarding Broadcasting Corporation (BWBC). GS Mordicus Egg ('The Philosophy of the Mundane'): Muggle bắt nhầm radio nghe cách tỉa Venomous Tentacula/đuổi Gnome sẽ tự cho là nghe nhầm, nhưng hình ảnh TV quá khó phủ nhận -> vỡ Đạo luật Bảo mật."

hogwarts_admissions_and_hatstall:
  quill_and_book:  "Bút Lông ngỗng Chấp nhận (nhạy bén) & Sổ Ghi danh (khắt khe, hay đóng sập cho tới khi bằng chứng phép rõ ràng — VD Neville tới lúc ông cậu Algie đánh rơi từ cửa sổ nảy tưng trên lối đi; McGonagall gọi đồ/khiển mèo/kèn túi từ vài giờ tuổi). Tự ghi mọi trẻ phép thuật Anh & Ireland; 11t gửi thư cú (gốc Muggle cử giáo sư đến nhà giải thích)."
  hatstall_5min:   "Nón Phân loại đắn đo >5 phút (~50 năm/1 ca): Minerva McGonagall (5.5p Rav/Gryf -> Gryf) & Peter Pettigrew (Gryf/Sly -> Gryf). Cận Hatstall: Filius Flitwick (Gryf/Rav -> Rav), Hermione Granger (~4p Rav/Gryf), Neville Longbottom (xin Hufflepuff -> vẫn vào Gryf)."
```
