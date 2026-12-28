# BUNDLE: B05 (`b05_creatures_beings_spirits.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-28_2200 | CANARY_TOKEN: HP-OMNI-B05-23C839
# BUNDLE_TRIGGERS: sinh vật, M.O.M., rồng, Basilisk, Acromantula, Phượng hoàng, Kỳ lân, Vali Newt, Vivarium, cú đưa thư, Yêu tinh, Gia tinh, Nhân mã, Người cá, Khổng lồ, Người sói, Ma cà rồng, Giám ngục, Ông Kẹ, Peeves, Inferi
# INCLUDED_SHARDS: 4/4 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `03_systems/sys_creatures_beasts_a_m.md` | sinh vật, M.O.M., XXXXX, rồng, Dragon, Basilisk, Acromantula, Demiguise, Erumpent, Graphorn, Hippogriff, Kelpie, Kneazle, Lethifold, Manticore, Matagot (+2) | I. THANG PHÂN LOẠI NGUY HIỂM PHÁP ĐỊNH (M.O.M. — TẦNG 4 BỘ PHÁP THUẬT) \| II. CHUYÊN KHẢO 14 LOÀI RỒNG & RỒNG BIỂN (DRAGON SPECIES — XXXXX) \| III. BÁCH KHOA SINH VẬT HUYỀN BÍ A → M (ĐÃ LỌC SẠCH TRÙNG LẶP) | `~8,635` |
| [`02`](#s02) | `03_systems/sys_creatures_beasts_n_z_vivarium.md` | Niffler, Nundu, Occamy, Phoenix, Pixie, Qilin, Quintaped, Red Cap, Re'em, Runespoor, Salamander, Sphinx, Swooping Evil, Thestral, Thunderbird, Troll (+7) | I. BÁCH KHOA SINH VẬT HUYỀN BÍ N → Z (ĐÃ XÓA SẠCH BẢN ĐÚP 33 CON) \| II. KỸ THUẬT THU PHỤC, NUÔI DƯỠNG (MAGIZOOLOGY · VALI NEWT · VIVARIUM · 6 KHU BẢO TỒN) \| III. ĐỘNG VẬT TỰ NHIÊN TƯƠNG TÁC PHÉP (ORDINARY ANIMALS) | `~5,215` |
| [`03`](#s03) | `03_systems/sys_beings_goblins_elves_forest_aquatic.md` | Pháp nhân, Being Division, Grogan Stump, Burdock Muldoon, Yêu tinh, Goblin, Gia tinh, House-elf, S.P.E.W., Nhân mã, Centaur, Người cá, Merpeople, Veela, Pukwudgie, Dwarf | PHÂN LOẠI PHÁP NHÂN (1811) & XÃ HỘI YÊU TINH · GIA TINH · NHÂN MÃ · NGƯỜI CÁ · TỘC BẢN ĐỊA \| YAML: classification_history_1300s_to_1811, goblins, house_elves_and_yumbos | `~2,124` |
| [`04`](#s04) | `03_systems/sys_beings_giants_werewolves_spirits_undead.md` | Người khổng lồ, Giant, Gurg, Người sói, Werewolf, Greyback, Ma cà rồng, Hag, Bóng ma, Hội Kỵ sĩ Không đầu, Giám ngục, Dementor, Ông Kẹ, Peeves, Banshee, Inferi | NGƯỜI KHỔNG LỒ · NGƯỜI SÓI · MA CÀ RỒNG · PHÂN BỘ LINH HỒN · PHI SINH THỂ & XÁC SỐNG \| YAML: giants_and_half_giants, werewolves, vampires_hags_disputed, spirit_division_ghosts, non_beings_amortal, living_dead_constructs | `~1,810` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 03_systems/sys_creatures_beasts_a_m.md ==================== -->
---
shard_id: "sys_creatures_beasts_a_m"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["sinh vật", "M.O.M.", "XXXXX", "rồng", "Dragon", "Basilisk", "Acromantula", "Demiguise", "Erumpent", "Graphorn", "Hippogriff", "Kelpie", "Kneazle", "Lethifold", "Manticore", "Matagot", "Mooncalf", "Murtlap"]
timeline_locks:
  - "1269: Snitch Vàng thay chim Snidget Vàng | 1792: Cockatrice phá Tam Pháp Thuật"
  - "1932: Sự cố Rồng Xanh xứ Wales tại Ilfracombe | 1965: Lệnh cấm Phối giống Thực nghiệm (Newt Scamander)"
  - "1998-2021 [T3:Q8]: Delphini mang biệt danh 'The Augurey' và hình xăm chim Augurey sau gáy"
---

# THANG NGUY HIỂM M.O.M., 14 LOÀI RỒNG & BÁCH KHOA SINH VẬT HUYỀN BÍ (`A → M`)

## I. THANG PHÂN LOẠI NGUY HIỂM PHÁP ĐỊNH (`M.O.M.` — TẦNG 4 BỘ PHÁP THUẬT)
```yaml
mom_danger_scale:
  XXXXX: "Sát phù thủy / Không thể huấn luyện hay thuần hóa (Acromantula, Basilisk, Chimaera, Cockatrice, Dragon, Horned Serpent, Hydra, Kraken, Lethifold, Manticore, Nundu, Quintaped, Three-Headed Dog, Wampus Cat, Werewolf [dạng sói])."
  XXXX:  "Nguy hiểm / Đòi hỏi kiến thức chuyên môn & phù thủy lành nghề (Centaur & Merpeople [tự nguyện xếp Beast], Phoenix & Golden Snidget [để bảo tồn/khó thuần, KHÔNG phải ác!], Demiguise, Erkling, Erumpent, Graphorn, Griffin, Hidebehind, Kappa, Kelpie, Occamy, Qilin, Re'em, Runespoor, Selma, Snallygaster, Sphinx, Tebo, Thestral, Thunderbird, Troll, Yeti)."
  XXX:   "Phù thủy trình độ trung bình đối phó được (Ashwinder, Billywig, Bundimun, Crup, Doxy, Dugbog, Fire Crab, Firedrake, Fwooper, Glumbumble, Hippocampus, Hippogriff, Hodag, Jackalope, Jarvey, Knarl, Kneazle, Leprechaun, Lobalug, Malaclaw, Moke, Murtlap, Niffler, Nogtail, Pixie, Plimpy, Pogrebin, Red Cap, Salamander, Sea Serpent, Shrake, Streeler)."
  XX:    "Vô hại / Thuần hóa làm thú nuôi (Augurey, Bowtruckle, Chizpurfle, Clabbert, Diricawl, Fairy, Flitterby, Ghoul, Gnome, Grindylow, Imp, Jobberknoll, Mooncalf, Porlock, Puffskein, Ramora)."
  X:     "Nhàm chán / Không có phép chủ động (Flobberworm, Horklump)."
```

## II. CHUYÊN KHẢO `14` LOÀI RỒNG & RỒNG BIỂN (`DRAGON SPECIES` — `XXXXX`)
*(Đặc tính chung: da cổ kháng hầu hết bùa đơn lẻ [phải nhiều phù thủy cùng Stupefy], **điểm yếu ở mắt → `Conjunctivitis Curse`**; trứng Rồng = Hàng cấm Loại A; máu rồng có 12 công dụng.)*

| Loài Rồng | Địa bàn & Ngoại hình | Tập tính, Hỏa lực, Nguyên liệu & Chính sử |
| :--- | :--- | :--- |
| **1. Antipodean Opaleye** | New Zealand / Úc · 2–3 tấn, vảy xà cừ ngọc trai, mắt không con ngươi đa sắc đá Opal. | Khá ôn hòa, ăn cừu; lửa đỏ tía rực; vảy bẻ cong/tán sắc tia phép (cực đắt chợ đen). |
| **2. Chinese Fireball** *(Lân Rồng)* | Trung Quốc (duy nhất ở phương Đông) · 2–4 tấn, vảy đỏ ánh vàng, rìa gai vàng quanh mặt, mũi vểnh. | Đôi khi chia sẻ lãnh thổ với 2 rồng khác; khạc cầu lửa hình nấm; vỏ trứng đỏ đốm vàng quý cho độc dược TQ; **Viktor Krum** đấu Vòng 1 (1994). |
| **3. Common Welsh Green** | Thung lũng cao xứ Wales · vảy xanh lục mịn ngụy trang đồng cỏ. | Hiền nhất họ rồng, tiếng gầm du dương, ăn cừu, né người. **1932:** Vụ lộ diện tại *Ilfracombe* suýt vỡ Đạo luật Bảo mật. **1994:** **Fleur Delacour** đấu Vòng 1. |
| **4. Hebridean Black** | Quần đảo Hebrides (Scotland) · dài ~10m, vảy đen xám, gai lưng, đuôi mũi tên. | Cực hung dữ với rồng khác, đòi lãnh thổ rộng; gia tộc **MacFusty** bảo tồn nhiều thế kỷ; da kháng Hắc ám tốt. |
| **5. Hungarian Horntail** | Hungary · vảy đen sẫm, mắt đỏ, đuôi tua tủa gai đồng nhọn như giáo. | **Hung tợn & nguy hiểm nhất**, tầm phun lửa xa nhất; trứng xám bạc cực cứng; **Harry Potter** dùng *Firebolt* đấu Vòng 1 (1994). |
| **6. Norwegian Ridgeback** | Na Uy · đường gờ gai đen dọc sống lưng, giống Horntail. | Cực dữ ngay từ lúc mới nở, ăn cả thú cạn lẫn sinh vật nước; nanh có độc nhẹ (cắn tay Ron mưng mủ xanh). **Norbert(a)** nở tại chòi Hagrid (1992 -> gửi Charlie ở Romania). |
| **7. Peruvian Vipertooth** | Peru · nhỏ nhất (~4.5m), nhanh nhất, vảy đồng nhạt, cặp nanh độc nhô ra. | Đặc biệt thèm thịt người; cuối TK 19 ICW phái đoàn Thần Sáng sang kiểm soát; gốc lây bệnh **Đậu rồng**; nọc độc cực đắt. |
| **8. Portuguese Long-Snout** | Bán đảo Iberia (TBN/BĐN) · vảy đồng đỏ, mõm dài thon tăng áp lực lửa. | Sống vách đá biển, săn cá & hải ẩu; hay nhầm với *Catalonian Fireball*. |
| **9. Romanian Longhorn** | Romania · vảy xanh rêu sẫm, 2 sừng vàng dài hướng trước để húc & nướng mồi. | Bột sừng là **Hàng cấm Loại B**; suýt tuyệt chủng nên lập Khu bảo tồn Rồng lớn nhất thế giới tại Romania (*Charlie Weasley*). |
| **10. Swedish Short-Snout** | Núi tuyết Thụy Điển · vảy xanh lam ánh bạc, mõm ngắn bẹt. | Né người; **lửa xanh rực** hóa tro gỗ/xương trong vài giây; da dệt găng & khiên cực bền; **Cedric Diggory** biến đá thành chó đấu Vòng 1 (1994). |
| **11. Ukrainian Ironbelly** | Ukraine · **lớn & nặng nhất (6 tấn)**, vảy xám sắt đúc, mắt đỏ, móng siêu dài. | Bay chậm nhưng đè nát mọi công trình; 1 con bị Gringotts giam canh Hầm Lestrange (khống chế bằng *Clankers* kêu rít) -> bộ ba cưỡi thoát ngày 01/05/1998. |
| **12. Catalonian Fireball** | Catalonia (TBN) · vảy đỏ pha cam, mõm ngắn gồ, phun cầu lửa xoáy. | Hung hãn giữ đồi đá; vảy từng dùng đúc vạc chịu nhiệt. |
| **13. Water Dragon** *(Rồng Nước)* | Đáy hồ/đại dương sâu · thân dài không cánh, có vây & màng bơi, vảy lam ngọc sẫm. | Ăn *Grindylow* & cá lớn; hay bị nhầm với *Kelpie/Sea Serpent*; da chống thấm & chống muối biển. |
| **14. Dragon Shark** *(Cá Mập Rồng)* | Biển lạnh Bắc Hải · cá mập trắng bọc vảy xám kháng bùa nhẹ, có sừng, phun khí nóng. | Săn tàu gỗ; răng làm bùa hộ mệnh thủy thủ phù thủy. |

## III. BÁCH KHOA SINH VẬT HUYỀN BÍ `A → M` (ĐÃ LỌC SẠCH TRÙNG LẶP)
| Sinh vật (`EN / VN`) | Hạng | Ngoại hình & Địa bàn | Tập tính, Điểm yếu, Dược/Đũa & Chính sử |
| :--- | :---: | :--- | :--- |
| **Acromantula** *(Nhện Khổng Lồ)* | `XXXXX` | Cỡ xe ngựa/voi nhỏ, lông đen, 8 mắt, càng đen nhấp lách cách · rừng rậm. | Nói được tiếng người nhưng thèm thịt người; sợ **Basilisk**; trứng = Hàng cấm Loại A; nọc ~100G/pint (*Aragog* mất 04/1997). Khắc chế: `Arania Exumai`. |
| **Albino Bloodhound** | `Beast` | Chó săn lông trắng tinh, mắt đỏ. | Đánh hơi tàn dư bùa cổ; Thần Sáng TK 19 dùng truy lùng phù thủy Hắc ám. |
| **Alizor of Westacottus** | `Beast` | Bò sát vảy xanh rêu, mắt sầu, đuôi phát tiếng rầm rì · đầm lầy Tây Âu. | Sống ẩn dật gần tuyệt chủng. |
| **Ashwinder** *(Hỏa Xà)* | `XXX` | Rắn mảnh xám tro, mắt đỏ than hồng. | Sinh từ lửa phép bỏ quên, chỉ sống **1 giờ**, đẻ trứng rồi tan thành tro. Trứng hóa đông -> *Amortentia* & *Felix Felicis*; để nguyên dễ gây cháy nhà. |
| **Augurey** *(Chim Báo Điềm)* | `XX` | Gầy gù như kền kền nhỏ màu xanh xám · Anh & Ireland. | Chỉ bay khi mưa lớn; *Gulliver Pokeby* chứng minh tiếng kêu u u chỉ báo mưa (không báo tử). `[T3:Q8]` **Delphini** mang biệt danh *"The Augurey"* & xăm sau gáy. |
| **Basilisk** *(Tử Xà)* | `XXXXX` | Rắn khổng lồ xanh lục, mắt vàng lồi, sống hàng trăm năm. | Cóc ấp trứng gà (*Herpo the Foul* tạo đầu tiên). Nhìn trực diện = **chết ngay**; nhìn gián tiếp = **hóa đá** (*Mandrake* giải); **tiếng gà trống gáy giết chết nó**; chỉ nghe lệnh Xà khẩu; nọc phá được *Horcrux*. |
| **Bee-like Creature** | `XX` | Ong nhỏ cánh cầu vồng phát sáng gần ma lực. | Thụ phấn thảo dược hiếm trong nhà kính Hogwarts. |
| **Bicorn** *(Linh thú Hai sừng)* | `Beast` | Thú lực lưỡng đen/bò tót, 2 sừng dài cong. | Hung dữ, thay sừng hằng năm; bột sừng -> **`Polyjuice Potion`**. |
| **Billywig** *(Ong Bồng Bềnh)* | `XXX` | Úc · dài ½ inch, xanh sapphire, cánh xoay trên đỉnh đầu. | Bay quá nhanh khó thấy; bị đốt -> chóng mặt & bay lơ lửng (đốt nhiều bay mãi). Ngòi khô -> kẹo *Fizzing Whizzbees* & độc dược. |
| **Blast-Ended Skrewt** | `~XXXXX` | Con non như tôm hùm không vỏ; trưởng thành dài >1.3m, giáp xám không đầu/mắt, đuôi nổ lửa. | **Lai trái phép `Manticore × Fire Crab`** bởi Hagrid (1994); con đực có ngòi độc, con cái có giác hút máu; giáp chống bùa (bụng dưới là điểm yếu). |
| **Blind-Worm** *(Giun mù)* | `X` | Nhầy nhợt hồng/xám, không mắt/răng. | Vô hại; ngòi sấy dùng làm *Itching Powder*. |
| **Blood-Sucking Bugbear** | `Beast` | Quỷ lùn đen lông xồm, nanh sắt, mắt đỏ. | Hút máu gia súc về đêm; Hagrid từng nghi ngờ vụ mất gà trống 1992 (thật ra do Ginny bị nhật ký điều khiển). |
| **Bowtruckle** *(Vệ Mộc)* | `XX` | Cao vài inch như cành cây xanh/nâu, mắt bọ nâu, 2 ngón dài sắc. | Sống trên cây gỗ làm đũa (*Wiggentree*); hiền nhưng sẵn sàng móc mắt kẻ đe dọa cây -> **dỗ bằng rận gỗ (*woodlice*)**; *Pickett* của Newt. |
| **Briar Toad** *(Cóc Gai)* | `XX` | Cóc nâu xám mọc gai xanh rêu có độc tê nhẹ. | Sống bụi gai; dịch da làm độc dược lạnh. |
| **Bundimun** *(Nấm Nhầy)* | `XXX` | Mảng nấm mốc xanh xám có chân nhỏ ẩn, mùi phân rữa. | Phá gỗ/tường nhà bằng dịch axit -> Bộ có đội xử lý riêng; dịch pha loãng -> *Mrs. Skower's Mess Remover* & *Bundimun Pomade*. |
| **Catoblepas** | `Beast` | Bò đen cổ quá mảnh luôn cúi gằm đầu · Hy Lạp/Phi. | Ăn độc thảo; hơi thở & ánh nhìn gây tê liệt/hóa đá. |
| **Charmed Skeleton** | `Construct` | Bộ xương người chết ếm bùa canh hầm ngục. | Mắt phát lửa xanh, chạy cơ học theo lệnh chủ. |
| **Cherub** | `Disputed` | Hình hài trẻ sơ sinh cánh trắng (Lockhart dùng chú lùn đeo cánh giả làm Cherub năm 1993). | |
| **Chimaera** *(Hổ Dương Xà)* | `XXXXX` | Hy Lạp · đầu sư tử, thân dê núi, đuôi rồng phun lửa. | Chưa ai thuần hóa nổi; chỉ 1 ca ghi nhận giết được bằng ngựa bay; trứng = Hàng cấm Loại A. |
| **Chizpurfle** | `XX` | Giống cua tí hon <1/10 inch, càng nhỏ sắc. | Ký sinh trên lông *Crup/Augurey*, gặm đũa phép/vạc ăn ma lực (cũng gặm đồ điện Muggle!); mai -> *Antidote to Uncommon Poisons*. |
| **Chupacabra** | `~XXXX` | Châu Mỹ · thằn lằn xám đen 6 chân, gai lưng, răng sắc. | Hút máu gia súc & người; Grindelwald nuôi tạm rồi ném khỏi xe 1927 `[FB2]`. |
| **Clabbert** *(Ếch Khỉ)* | `XX` | Bắc Mỹ · lai ếch xanh–khỉ đuôi dài, giữa trán có **mụn bướu phát sáng đỏ** khi có nguy hiểm/Muggle. | Mỹ cấm nuôi ngoài vườn vì đèn đỏ làm lộ Muggle; mụn -> độc dược dò phép. |
| **Cliodna's Birds** | `Beast` | 3 chim xanh sapphire đốm bạc của nữ tư tế Druid *Cliodna* (Ireland). | Tiếng hót xoa dịu đau đớn, đưa chiến binh vào giấc ngủ chữa lành. |
| **Cobra Lily** | `Plant/Beast` | Cây ăn thịt dáng rắn hổ mang bành cổ đỏ đốm vàng. | Đớp cực nhanh, tiêu hóa mồi trong vài giờ (góc tối Nhà kính 3). |
| **Cockatrice** *(Tử Kê)* | `XXXXX` | Đầu/chân gà trống + thân/cánh/đuôi rồng · Châu Âu. | Ánh nhìn chết chóc; **năm 1792** sổng chuồng đả thương 3 Hiệu trưởng làm **đình chỉ Giải Tam Pháp Thuật 200 năm**. |
| **Coco Rumsey Catcher · Cocoon Spider · Coruscant Cuttlefish · Crazed Capybara** | `XX–XXX` | *Coco:* thú gặm dừa nhiệt đới · *Cocoon:* nhện dệt kén lọc độc dược · *Coruscant:* mực phát sáng người cá nuôi chiếu sáng hang · *Capybara:* chuột lang Amazon phát cuồng nếu ăn thảo mộc kích thích (`Castelobruxo`). | |
| **Crup** *(Chó Đuôi Nĩa)* | `XXX` | Giống chó sục Jack Russell nhưng **đuôi chẻ đôi** như nĩa. | Cực trung thành với phù thủy, hung dữ cắn Muggle; luật Bộ bắt **có giấy phép & cắt đuôi chẻ đôi từ nhỏ**; ăn mọi rác thải ma thuật. |
| **Daraliznof Freaazer · Dark Mongrel · Death's (Dark Mongrel / Shadow / Troll)** | `Beast/Spirit` | *Daraliznof:* thú băng Siberia · *Dark Mongrel:* chó hoang nhiễm Hắc ám `[HL]` · *Death's Trio:* thực thể quang phổ báo tử/gác sông sinh tử. | |
| **Demiguise** *(Ẩn Hầu)* | `XXXX` | Viễn Đông · giống đười ươi nhỏ lông bạc dài mượt, mắt đen sầu. | Hiền, ăn cỏ; **tàng hình + thấy trước xác suất tương lai gần** (chỉ bắt bằng hành vi phi logic). Lông dệt *Áo Tàng hình* thường; cồn -> *Invisibility Potion*; Runes = số **`0`**. (*Dougal* của Newt). |
| **Diricawl** *(Gà Chớp Chớp)* | `XX` | Tròn xù lông, không bay được. | **Dịch chuyển tức thời** khi nguy hiểm -> Muggle gọi là *chim Dodo* tưởng đã tuyệt chủng! |
| **Double-ended Newt · Dough Creature · Dricken · Dragon Toad · Drake** | `XX–XXX` | *Newt 2 đầu:* 2 đầu tranh ăn cùng 1 bụng (Hẻm Xéo) · *Dough:* bánh động (tiệm Jacob) · *Dricken:* gà lai rồng phun khói (cấm lai) · *Dragon Toad:* cóc vảy đồng phun tia lửa · *Drake:* bò sát rồng không cánh phun hơi nóng độc nhẹ. | |
| **Doxy** *(Tiên Cắn)* | `XXX` | Như người tí hon 4 tay 4 chân, lông đen, cánh tím, nanh độc. | Sống bầy trên rèm nhà cũ (số 12 Grimmauld); diệt bằng **`Doxycide`**; trứng làm *Skiving Snackboxes*. |
| **Dugbog** *(Quái Đầm Lầy)* | `XXX` | Châu Âu/Mỹ · nằm bất động giống hệt khúc gỗ mục trên mặt nước. | Cắn nát ngón chân lữ khách lội đầm; sợ bùa đóng băng/đẩy nước; lưỡi dùng cho độc dược. |
| **Egg Creature · Falsely Pretty Fish · Fanged Gerbil · Fenny Snake** | `XX–XXX` | *Egg:* sinh vật kẹt trong trứng tự lăn tránh họa · *Fish:* vây xà cừ dụ mồi rồi đớp nanh sắc · *Gerbil:* chuột lang nanh sắt phá rau · *Fenny Snake:* rắn đầm lầy Anh (lát thịt dùng trong độc dược cổ). | |
| **Erkling** *(Ác Tinh)* | `XXXX` | Rừng Đen (Đức) · cao ~1.5m, da xám, mũi nhọn, biết nói. | Tiếng cười/nhạc mê hoặc dụ ăn thịt trẻ con (bị tước tư cách *Being*); Bruno Schmidt từng đập chết 1 con bằng vạc gấp gọn! |
| **Erumpent** *(Thú Sừng Nổ)* | `XXXX` | Châu Phi · cỡ tê giác vài tấn, da giáp xám, sừng phát sáng trên mũi. | Hiền trừ mùa giao phối; **dịch trong sừng làm nổ tung mọi vật bị húc** (làm nổ nhà Lovegood 12/1997); Newt dùng điệu nhảy dụ vào vali 1926. |
| **Fairy** *(Tiên Nhí)* | `XX` | Cao 1–5 inch, dáng người có cánh chuồn chuồn/bướm. | Trí tuệ cực thấp, kiêu kỳ, chỉ rít không nói được; thích `Lumos` (làm đèn Noel Hogwarts); cánh -> *Beautification Potion*. |
| **Fire-breathing Chicken · Fire Slug · Firetrail Snail · Flailtail Snail · Flesh-Eating Slug** | `XXX` | *Gà phun lửa:* lai cấm gây cháy · *Fire Slug / Firetrail Snail:* để vệt lửa cháy · *Flailtail:* quất đuôi roi · *Flesh-Eating Slug:* nước bọt axit phá vườn bắp cải (diệt bằng *Flesh-Eating Slug Repellent* Hẻm Xoay!). | |
| **Fire Crab** *(+ Giant Fire Crab)* | `XXX` | Đảo **Fiji** *(đính chính!)* · rùa/cua lớn mai đính đầy đá quý. | Phun luồng lửa cực mạnh từ hậu môn khi bị trêu; bị săn lấy mai làm vạc sang; Hagrid lai với *Manticore* ra *Skrewt*. |
| **Firedrake** | `XXX` | Thằn lằn bay nhỏ có 2 râu, hay nhầm với rồng con. | Phóng tia lửa từ **chót đuôi** (không phải miệng); diễn tại *Circus Arcanus* Paris 1927. |
| **Flitterby · Flying Pig · Flying Seahorse · Forest Raco · Four-Headed Bird · Frog-Rabbit** | `XX–XXX` | *Flitterby:* bướm cánh đổi màu (`Pompion Potion`) · *Flying Pig:* heo cánh · *Flying Seahorse:* cá ngựa bay ven Hồ Đen (`Girding Potion`) · *Forest Raco:* thú rừng Bắc Âu đổi màu lông theo nhiệt · *4-Headed Bird:* chim châu Phi 4 đầu cãi nhau · *Frog-Rabbit:* lai ếch–thỏ vô hại. | |
| **Flobberworm** *(Nhu Trùng)* | `X` | Dài ~25cm, nâu nhợt không rõ đầu–đuôi. | Nhàm chán nhất, ăn rau xà lách (ăn quá sẽ tự nổ!); **dịch nhầy làm đặc cực quan trọng** (*Wiggenweld, Herbicide*). |
| **Fwooper** *(Chim Thét)* | `XXX` | Châu Phi · lông 4 sắc sặc sỡ (hồng, cam, lục, vàng). | **Tiếng hót gây điên loạn** (Uric Kỳ quái nghe **3 tháng** hóa điên đội lửng chết!). Nuôi phải có giấy phép & ếm **`Silencio` hằng tháng**; Runes = số **`4`**. |
| **Ghoul** *(+ Chameleon Ghoul)* | `XX` | Gầy nhớt hói, răng sún; *Chameleon Ghoul* đổi màu giả làm đồ đạc. | Vô hại, hay gầm gừ ném đồ gác mái (Bộ có *Ghoul Task Force*); nhà Weasley hóa trang giả Ron bị *Spattergroit* (1997). |
| **Giant Albino Rat · Giant Dung Beetle · Giant Grub · Giant Hairy Slug Elk · Giant Orange Snail · Giant Purple Toad · Giant Squid · Giant Storm Petrel · Gigantic Jellyfish · Gigantic Serpent · Gigantic White Worm · Glow Bug · Goblin Jellies · Goblin Vampire Squid** | `XX–XXXXX` | *Albino Rat:* cắn sách · *Dung Beetle:* dọn phân rồng/vali Newt · *Grub:* mồi *Hippogriff* · *Slug Elk:* sên lông đầu nai · *Orange Snail:* nhớt axit nhẹ · *Purple Toad:* mụn mủ -> *Dragon Tonic* · *Giant Squid:* hiền lành ở Hồ Đen (cứu Dennis Creevey 1994) · *Storm Petrel:* hải âu sải 3m chở HS 7–10t tới *Mahoutokoro* · *Jellyfish:* xúc tu kích cơ · *Serpent:* mãng xà Albania · *White Worm:* sâu trắng (*Quibbler*) · *Glow Bug:* phát sáng làm đèn · *Goblin Jellies/Squid:* Gringotts dùng làm mực khế ước vĩnh cửu. | |
| **Giant Black Spider / Giant Spider** | `XXXXX` | Nhện ăn thịt khổng lồ hoang dã (nhánh thấp hơn *Acromantula*). | Săn mồi rừng sâu `[HL]`. |
| **Glumbumble** *(Bọ Buồn Bã)* | `XXX` | Ong nghệ xám gù lưng, tiếng vo trầm. | Mật rỉ màu xám gây trầm u sầu -> **thuốc giải trực tiếp cho cơn cười *Alihotsy***! |
| **Gnome** *(Ma Lùm)* | `XX` | Cao ~15–25cm, đầu hói như củ khoai tây, chân gai. | Phá rễ vườn; cách diệt: **nắm cổ chân quay vòng tròn chóng mặt rồi quăng qua hàng rào** (*De-gnoming*). |
| **Golden Snidget** *(Chim Snidget Vàng)* | `XXXX` | Tròn cỡ quả óc chó, lông vàng óng, mắt đỏ, cánh xoay 360°. | 1269 *Barberus Bragge* treo thưởng 150G khai sinh Tầm thủ -> *Elfrida Clagg* cấm săn vĩnh viễn, lập khu bảo tồn *Modesty Rabnott* (Somerset); *Bowman Wright* tạo trái Snitch thay thế. |
| **Graphorn** *(Cọp Tua Rua)* | `XXXX` | Núi đá châu Âu · da tím xám **cứng & kháng phép hơn cả da rồng**, lưng gù, 2 sừng vàng, xúc tu quanh miệng. | Cực hung dữ; Newt giữ cặp sinh sản cuối cùng; bột sừng -> *Antidote to Uncommon Poisons*; Runes = số **`2`**. |
| **Griffin** *(Điểu Sư)* | `XXXX` | Hy Lạp · đầu/cánh/chân trước đại bàng + thân/chân sau sư tử. | Dùng canh kho báu; bột móng vuốt -> *Strengthening Solution*. |
| **Grindylow** *(Thủy Quái)* | `XX` | Xanh lục nhợt, có sừng, ngón tay dài cực khỏe siết cổ dưới nước. | Người cá thuần làm thú cưng; **điểm yếu: ngón tay giòn dễ bẻ gãy** & `Relashio` nước sôi. |
| **Gringwart Goff · Harpy · Hermit Crab Creature · Homo Amphibia · Hoo-hoo · Iceberg Turtle · Imperial Dragonfly · Infant Demonic · Jewel-Encrusted Tortoise · Large-eared Creature · Limax · Lion Bison Moa · Magic Hamster · Marble Gargoyle · Marmite · Mortis Bat · Muskrill** | `X–XXXX` | *Harpy:* quái điểu mặt người (*Holyhead Harpies*) · *Hoo-hoo:* cú đỏ cam Nam Mỹ · *Iceberg Turtle:* mai như tảng băng · *Imperial Dragonfly:* chuồn chuồn vàng Đông Á · *Infant Demonic:* hình hài hài nhi biến dị (Voldemort Q4) · *Jewel Tortoise:* mai ngọc dội lửa · *Limax:* sên axit nhẹ · *Marble Gargoyle:* tượng gác thức tỉnh bằng `Piertotum Locomotor` · *Marmite:* mực phát sáng Hồ Đen · *Mortis Bat:* dơi Đông Âu gây choáng · *Muskrill:* sò kẹp sắt Bắc Hải. | |
| **Hidebehind** *(Quỷ Nấp Sau)* | `XXXX` | Bắc Mỹ · cao, lông bạc, co giãn mỏng dính nấp sau mọi vật. | Lai trái phép `Demiguise × Ghoul`; ăn thịt người; tấn công *William Pukwudgie* trước khi *Isolt Sayre* cứu. |
| **Hinkypunk** *(Quỷ Đèn Lồng)* | `~XXX` | Một chân, làm bằng làn khói xanh/xám, cầm đèn lồng. | Dụ lữ khách sa xuống đầm lầy/vực sâu (đề thi DADA Lupin 1994). |
| **Hippocampus** *(Ngư Mã)* | `XXX` | Địa Trung Hải · nửa trên ngựa, nửa dưới đuôi cá bạc; trứng xanh ngọc. | Người cá thuần hóa làm thú cưỡi. |
| **Hippogriff** *(Bằng Mã)* | `XXX` | Đầu/cánh/mỏ thép/móng trước đại bàng + thân sau ngựa. | Cực kiêu hãnh: **nhìn thẳng mắt, cúi sâu, đợi cúi lại mới chạm**; luật buộc ếm *Disillusionment* mỗi ngày (*Buckbeak/Witherwings*). |
| **Hodag** *(Cóc Hề)* | `XXX` | Bắc Mỹ · cỡ chó lớn, đầu ếch có sừng, mắt đỏ rực. | Săn đêm ăn cóc; sừng -> độc dược đêm. |
| **Horklump** *(Nấm Gai)* | `X` | Nấm thịt hồng mọc gai đen, sinh sôi nhanh, mồi của Gnome. | Nước ép -> *Wiggenweld* & *Herbicide Potion*. |
| **Horned Serpent** *(Rắn Sừng)* | `XXXXX` | Rắn nước khổng lồ Bắc Mỹ, có sừng & ngọc sáng giữa trán. | Thông minh, thần giao cách cảm, hiểu Xà ngữ; sừng làm lõi đũa *Ilvermorny*; đặt tên Nhà Trí Tuệ. |
| **Hydra** *(Rắn Nhiều Đầu)* | `XXXXX` | Rồng nước 9–12 đầu · đầm lầy cổ. | Chém 1 đầu mọc 2 -> **phải đốt lửa ngay vết cắt**; Runes = số **`9`**. |
| **Imp · Jackalope · Jarvey** | `XX–XXX` | *Imp:* quỷ lùn nâu đen không cánh (khác *Pixie*), hay xô ngã/ném bùn · *Jackalope:* thỏ mọc gạc nai Bắc Mỹ · *Jarvey:* chồn béo nói tiếng người nhưng chỉ biết **chửi tục ngắn liên hồi** (*Jarvey Calming Tonic*). | |
| **Jobberknoll** *(Chim Câm)* | `XX` | Chim nhỏ xanh sapphire đốm bạc. | Câm suốt đời, **lúc chết thét ngược lại toàn bộ âm thanh từng nghe**; lông -> `Veritaserum` & `Memory Potion`. |
| **Kappa** *(Ma Da)* | `XXXX` | Nhật Bản *(Snape nhầm Mông Cổ)* · khỉ vảy cá, hốc nước trên đỉnh đầu. | Dìm chết hút máu; **điểm yếu: cúi chào lễ phép -> nó cúi chào lại làm đổ cạn nước trên đầu mất sạch phép** (hoặc ném dưa chuột khắc tên). |
| **Kelpie** *(Hà Bá)* | `XXXX` | Biến hình thành ngựa nước bờm tảo bẹ xanh. | Dụ cưỡi rồi lặn dìm ăn thịt; **Quái vật hồ Loch Ness = con Kelpie lớn nhất thế giới**; thuần phục bằng bùa khớp dây cương qua đầu (*Placement Charm*). |
| **Knarl** *(Ma Mấu)* | `XXX` | Giống hệt nhím thường. | **Phân biệt:** đặt sữa -> Knarl hoang tưởng bị đầu độc sẽ phá nát vườn; gai -> *Laughing Potion*. |
| **Kneazle** *(Mèo Linh Khôn)* | `XXX` | Mèo tai to như dơi, đuôi sư tử, lông đốm/sọc. | Nhận biết kẻ dối trá/giả dạng (*Crookshanks* nhận ra Pettigrew); cần giấy phép lai tạo (*Newt* nuôi Hoppy, Milly, Mauler). |
| **Kraken** *(Quái Biển)* | `XXXXX` | Mực khổng lồ dài hàng trăm mét, xúc tu ngòi sắt kéo đắm tàu. | Sống đáy đại dương; biến thể nhỏ nuôi bể: *Pygmy Kraken*. |
| **Leprechaun** *(Yêu Tinh Xanh)* | `XXX` | Ireland · cao ~12–15cm, mặc áo lá xanh, biết nói, ăn chay. | Linh vật tuyển Ireland 1994; tạo **vàng Leprechaun tự tan biến sau vài giờ**! |
| **Lethifold** *(Tấm Vải Liệm Sống)* | `XXXXX` | Nhiệt đới · như áo choàng đen dày ½ inch lướt sát đất ban đêm. | Siết cổ & tiêu hóa người ngủ không để dấu vết; miễn nhiễm bùa thường -> **chỉ đẩy lùi bằng `Expecto Patronum`** (*Flavius Belby* duy nhất sống sót!). |
| **Leucrotta** | `~XXX` | Nai sừng tấm có cái miệng rộng quá khổ. | Trợ lý *Bunty* của Newt phải thò cả đầu vào đánh răng `[FB2]`. |
| **Lobalug · Mackled Malaclaw** | `XXX` | *Lobalug:* sên biển Bắc phun độc (Người cá dùng làm vũ khí) · *Malaclaw:* tôm hùm xám đốm lục — **bị cắn nổi mẩn & gánh vận xui tột độ suốt 1 tuần**. | |
| **Manticore** | `XXXXX` | Hy Lạp · mặt người đàn ông, thân sư tử, đuôi bọ cạp kịch độc. | Biết nói, vừa hát êm vừa ăn thịt người; da kháng gần hết bùa; bị tước tư cách *Being*; canh ngục *Erkstag* Đức 1932 `[FB3]`. |
| **Matagot** | `Beast` | Pháp · mèo không lông đen tuyền, mắt xanh phát sáng. | Gác kho Bộ Pháp thuật Pháp; hiền nếu không đánh -> **bị tấn công lập tức hóa to & nhân bản hàng loạt** `[FB2]`. |
| **Moke** *(Thằn Lằn Moke)* | `XXX` | Dài 10 inch, vảy xanh bạc. | Thu nhỏ bằng hạt cát khi thấy người; **da may túi tiền tự co giấu đồ khỏi kẻ trộm** (Hagrid tặng Harry 1997). |
| **Mooncalf** *(Bò Mặt Trăng)* | `XX` | Xám nhẵn, mắt lồi xanh, bàn chân dẹt lớn. | Chỉ ra hang đêm trăng tròn nhảy giao phối tạo vòng tròn đồng lúa Muggle; **phân thu trước bình minh = phân bón siêu tốc**. |
| **Murtlap** *(Chuột Hải Quỳ)* | `XXX` | Bờ biển Anh · chuột xám không lông, lưng mọc xúc tu hồng như hải quỳ. | Xúc tu ngâm giấm ăn tăng kháng bùa (quá liều mọc lông tai tím); **`Murtlap Essence`** chữa vết cắt/bút máu Umbridge; cắn No-Maj (*Jacob 1926*) phản ứng cực nặng. |
| **Cross-ref `sys_beings_*`** | `Being/Spirit` | `Abarimon, Bogeyman/Boggart, Centaur, Curupira, Dukuwaqa, Dwarf, Genie, Gorgon, Grim, Inferius, Merpeople, Michigan Dogman, Mummy` | *(Xem chi tiết xã hội & chiến thuật tại 2 tệp `sys_beings_*`!)*. |

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 03_systems/sys_creatures_beasts_n_z_vivarium.md ==================== -->
---
shard_id: "sys_creatures_beasts_n_z_vivarium"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Niffler", "Nundu", "Occamy", "Phoenix", "Pixie", "Qilin", "Quintaped", "Red Cap", "Re'em", "Runespoor", "Salamander", "Sphinx", "Swooping Evil", "Thestral", "Thunderbird", "Troll", "Unicorn", "Wampus", "Zouwu", "Vali Newt", "Vivarium", "chim cú", "thú thường"]
timeline_locks:
  - "1892: Đại nổi loạn Sasquatch tại Mỹ | 1926: Newt thả Frank & nọc Swooping Evil xóa ký ức NY"
  - "1932: Nghi lễ Walk of the Qilin tại Bhutan | 1965: Lệnh cấm Phối giống Thực nghiệm"
---

# BÁCH KHOA SINH VẬT HUYỀN BÍ (`N → Z`), VALI SINH THÁI `MAGIZOOLOGY` & ĐỘNG VẬT TỰ NHIÊN

## I. BÁCH KHOA SINH VẬT HUYỀN BÍ `N → Z` (ĐÃ XÓA SẠCH BẢN ĐÚP 33 CON)
| Sinh vật (`EN / VN`) | Hạng | Ngoại hình & Địa bàn | Tập tính, Điểm yếu, Dược/Đũa & Chính sử |
| :--- | :---: | :--- | :--- |
| **Niffler** *(Con Đào Mỏ)* | `XXX` | Đen mịn lai thú mỏ vịt–chuột chũi, **túi bụng mở rộng không gian không đáy**. | Hiền, đào hang sâu 6m, ám ảnh mọi đồ lấp lánh/vàng bạc (*Teddy* của Newt; tìm vàng Leprechaun 1995). |
| **Nogtail** *(Heo Đuôi Cụt)* | `XXX` | Heo con còi cụt đuôi, móng đen. | Bú trộm sữa heo mẹ gây lụi tàn trang trại; **duy nhất 1 cách đuổi: dùng chó săn thuần chủng lông trắng tinh** rượt qua rào. |
| **Nundu** *(Báo Quỷ)* | `XXXXX` | Châu Phi · báo khổng lồ, cổ phình lớn như lồng đèn gai khi gầm. | **Nguy hiểm bậc nhất:** di chuyển hoàn toàn im lặng; **hơi thở mang dịch hạch quét sạch cả thị trấn**; cần **>=100 phù thủy lành nghề** hợp sức mới khống chế nổi! |
| **Occamy** *(Dực Xà)* | `XXXX` | Viễn Đông · thân rắn rồng 15ft, cánh & đầu chim xanh ngọc. | **Choranaptyxic** (phình to/thu nhỏ vừa khít mọi không gian); cực hung dữ giữ **trứng vỏ bạc nguyên chất** (đập trứng -> *Beautification Potion* & dầu gội Lockhart). |
| **Oni · Peluda · Pheasanthunter · Panic Spider · Plague Rat (+ Giant) · Poisonous Duck · Porcupine-like · Purple Rabbit · Pygmy Kraken · Nazzle Mumph · Octopus-like** | `X–XXXX` | *Oni:* quỷ có sừng 3–4 mắt (`Circus Arcanus` 1927) · *Peluda:* rồng đầm lầy Pháp phóng gai độc 50m · *Panic Spider:* phun khí gây hoảng loạn · *Plague Rat:* truyền bệnh ở Hẻm Xoay · *Poisonous Duck:* lông độc làm rộp tay · *Pygmy Kraken:* mực nhỏ nuôi bể. | |
| **Phoenix** *(Phượng Hoàng)* | `XXXX` *(Bảo tồn)* | Cỡ thiên nga, lông đỏ thắm, đuôi/mỏ/móng vàng kim. | Ăn thực vật, cực trung thành (*Fawkes* của Dumbledore); **nước mắt chữa mọi vết kịch độc kể cả nọc Basilisk**; tự thiêu tái sinh từ tro; tiếng hót truyền dũng khí; chở nặng vô cực; lông đuôi = lõi tối cao. |
| **Pixie** *(Cornish Pixie)* | `XXX` | Cao ~20cm, màu xanh điện, không cánh ở sách (có cánh nhỏ ở phim), giọng the thé. | Phá phách, treo Neville lên đèn chùm 1992 (Lockhart thả lồng rồi bỏ chạy -> Hermione dùng `Immobulus` bản phim). |
| **Plimpy · Pogrebin · Porlock** | `XX–XXX` | *Plimpy:* cá tròn có chân ếch rỉa chân người bơi · *Pogrebin:* quỷ Nga đầu như hòn đá cuội bám đuôi gieo tuyệt vọng (đá bay hoặc *Cheering Charm*) · *Porlock:* vệ mã lông nâu giữ ngựa. | |
| **Puffskein** *(+ Pygmy Puff / Appaloosa / Fanged)* | `XX` | Quả cầu lông mềm trứng sữa/hồng; lưỡi dài hồng ăn rỉ mũi chủ lúc ngủ. | Thú cưng lý tưởng; lông -> *Laughing Potion*; Fred & George lai ra **Pygmy Puff** mini cực chạy (*Arnold* của Ginny). |
| **Qilin** *(Kỳ Lân Phương Đông)* | `XXXX` *(Bảo tồn)* | Rừng Quế Lâm (TQ) · lai ngựa–rồng vảy khúc xạ, mắt nâu sâu. | Nhìn thấu tâm hồn thuần khiết, quỳ chào người xứng đáng trong nghi lễ ***Walk of the Qilin*** (bầu *Supreme Mugwump*). 1932: Grindelwald giết mẹ & dùng xác sống con song sinh #1 gian lận -> Newt đưa con #2 vạch trần `[FB3]`. |
| **Quintaped** *(5 Legger / Hairy MacBoon)* | `XXXXX` | Đảo *Isle of Drear* (Bắc Scotland) · 5 chân lông nâu đỏ bất đối xứng. | Ăn thịt người, 0％ thuần hóa; truyền thuyết là gia tộc *MacBoon* bị nhà *McClivert* biến hóa rồi quay sang đồ sát sạch đối thủ -> kẹt vĩnh viễn! Runes = số **`5`**. |
| **Ramora · Red Cap · Re'em** | `XX–XXXX` | *Ramora:* cá bạc neo chặt tàu chống bão (ICW bảo vệ) · *Red Cap:* quỷ lùn mũ nhuộm máu rình hố chiến trường nện chùy · *Re'em:* bò vàng hoang mạc Bắc Mỹ/Viễn Đông -> **máu uống vào tăng thể lực kinh hoàng** (*Exstimulo Potion*). | |
| **Rougarou** *(Quỷ Đầu Sói)* | `~XXXX` | Đầm lầy miền Nam Mỹ · thân người, đầu sói, mắt đỏ. | Lông làm lõi đũa Hắc ám của *Violetta Beauvais*. |
| **Runespoor** *(Rắn 3 Đầu)* | `XXXX` | Burkina Faso (Phi) · dài 2–3m, cam sọc đen, **3 đầu riêng biệt**: Trái (*Lập kế hoạch*) · Giữa (*Mơ mộng*) · Phải (*Chỉ trích* — hay bị 2 đầu kia cắn đứt!). | Trứng đỏ -> *Baruffio's Brain Elixir*; Runes = số **`3`**. |
| **Salamander** *(+ Amazonian, Blue, Frost, Peruvian)* | `XXX` | Thằn lằn cam/trắng sinh từ lửa. | Sống tối đa **6 giờ ngoài lửa** nếu ăn **hạt tiêu đỏ tươi**; máu -> *Wiggenweld & Strengthening Solution*; Runes = số **`6`**. |
| **Sandstone Gargoyle · Sasabonsam · Sasquatch** | `Beast` | *Gargoyle:* tượng gác Văn phòng HT Hogwarts · *Sasabonsam:* quỷ rừng Ghana cánh dơi chân móc sắt · *Sasquatch:* dã nhân Tây Bắc Mỹ -> **1892 Đại nổi loạn Sasquatch** buộc MACUSA đàn áp quân sự. | |
| **Sea Serpent · Selma · Shrake · Six-Legged Panda Pig · Skipping Black Rat · Spitting Snake · Sprite · Squonk · Swamp Lepus · Tent-fox · Tree-Forming Lizard · Transforming Rabbit · Three-toed Tree Toad · Trollcleg · Trollwig · Urchin · Valcore · Vampyr Mosp · Water Dragon Parasite · Wetland Jack Moose · Wide-mouth Toad · Winged Frog · Wood Nymph** | `X–XXXX` | *Sea Serpent:* rắn biển 30–40m hiền lành · *Selma:* quái hồ Na Uy cực dữ · *Shrake:* cá đầy gai thép (tạo đầu 1800s xé lưới Muggle; gai -> *Cure for Boils* Budge) · *Squonk:* thú xấu xí Pennsylvania **tan thành vũng nước mắt khi bị dồn** · *Vampyr Mosp:* muỗi lớn hút máu · *Trollcleg/Trollwig:* bọ ký sinh da & tai Troll. | |
| **Snallygaster** | `XXXX` | Bắc Mỹ · lai chim–rồng, **da chống đạn, răng thép răng cưa**. | Sợi tim làm lõi đũa Bắc Mỹ TK 17. |
| **Sphinx** *(Nhân Sư)* | `XXXX` | Ai Cập · thân sư tử, đầu phụ nữ mắt hạnh nhân. | Cực thông minh, mê đố chữ, canh kho báu & Mê cung Vòng 3 (1995); tước tư cách *Being* do hung tợn. |
| **Streeler** *(Sên Ngũ Sắc)* | `XXX` | Sên vỏ xoắn đổi màu mỗi giờ. | Để vệt dịch axit ăn cháy thực vật -> thuốc diệt *Gnome*; vỏ -> *Doxycide*. |
| **Swooping Evil** *(Sà Ác)* | `~XXXXX` | Khi thu mình là kén gai xanh; xòe ra như bướm–rắn khổng lồ sọ sói. | Ăn mô não; **da dội ngược bùa thường**; **nọc pha loãng xóa sạch ký ức xấu** (Newt dùng xóa ký ức cả New York 1926 `[FB1]`). |
| **Tebo** *(Heo Tàng Hình)* | `XXXX` | Congo/Zaire · heo rừng răng nanh cong. | Tự tàng hình khi gặp nguy; **da dệt khiên/áo giáp chống Hắc ám**. |
| **Thornback Spider & Venomous Spider** *(5 cấp `[HL]`)* | `~XXXX` | Nhện khổng lồ Highlands: *Hatchling · Scurriour · Shooter (bắn axit/độc) · Ambusher · Matriarch (giáp kháng bùa)*. | Cộng thêm *Venomous Silk-Spitting Spider* (phun tơ axit Rừng Cấm). |
| **Three-Headed Dog** *(Fluffy)* | `XXXXX` | Chó 3 đầu khổng lồ cỡ phòng học. | **Điểm yếu chí tử: nghe nhạc lập tức ngủ say như chết** (gác cửa sập Hòn đá Phù thủy 1991 -> thả về Hy Lạp). |
| **Thunderbird** *(Chim Sấm)* | `XXXX` | Arizona (Mỹ) · đại bàng khổng lồ lông đổi màu theo mây. | Đập cánh tạo bão sấm; nhạy cảm hiểm họa (*Frank* cứu từ Ai Cập thả mưa xóa ký ức NY 1926); lông đuôi = lõi đũa *Shikoba Wolfe*; đặt tên Nhà Linh Hồn *Ilvermorny*. |
| **Troll** *(4 phân loài)* | `XXXX` | Cao 4–5m, da xám dày, mùi hôi thối, vác chùy gỗ; ngu ngốc (*Mountain, Forest, River, Nadroj*). | Kháng phép thường (Quirrell thả *Mountain Troll* Halloween 1991); râu Troll là lõi đũa cũ kém chất lượng. |
| **Unicorn** *(Bạch Kỳ Mã)* | `XXXX` *(Bảo tồn)* | Ngựa non màu vàng -> 4 tuổi màu bạc -> trưởng thành trắng muốt, sừng vàng. | Rất thích nữ giới/trinh nữ; **uống máu cứu mạng gần chết nhưng mang lời nguyền sống nửa đời vĩnh viễn**; lông = lõi tối cao; sừng = 21G; Runes = số **`1`**. |
| **Wampus Cat** | `XXXXX` | Bắc Mỹ · báo 6 chân, mắt vàng phát sáng, gần như bất tử. | Mắt có khả năng **thôi miên & `Legilimency` trực tiếp**; lông = lõi đũa Mỹ; đặt tên Nhà Chiến Binh *Ilvermorny*. |
| **White River Monster** | `~XXXX` | Sông Trắng (Arkansas, Mỹ) · quái nước vảy bạc gai sừng. | Gai làm lõi đũa độc quyền *Thiago Quintana* (thất truyền). |
| **Winged Horse** *(4 giống)* | `XXX–XXXX` | *Thestral* (Vong mã đen trơ xương cánh dơi, ăn thịt, chỉ ai thấy & hiểu cái chết mới nhìn thấy) · *Abraxan* (trắng khổng lồ x3 ngựa thường, chỉ uống whiskey mạch nha, kéo xe Beauxbatons) · *Aethonan* (hạt dẻ Anh/Ireland) · *Granian* (xám bạc siêu tốc). | Luật buộc ếm **`Disillusionment Charm`** mỗi ngày! |
| **Wyvern** *(+ Wyvern of Wye)* | `~XXXXX` | Rồng 2 chân vảy ngọc; bơm phồng thể tích cơ thể giảm tỷ trọng trước khi cất cánh. | Đuôi siết nhấc bổng người bay xa 10 dặm. |
| **Yeti** *(Người Tuyết)* | `XXXX` | Tây Tạng/Himalaya · cao ~4.5–6m, lông trắng dày kháng bùa lạnh, ăn thịt người. | |
| **Zouwu** *(Sư Tử Đuôi Hoa)* | `~XXXXX` | Trung Quốc · to như voi, dáng hổ/mèo, 4 nanh cong, đuôi hoa dài x2 thân. | **Chạy 1.000 dặm/ngày**; Newt thuần hóa bằng món đồ chơi chuông lắc (Paris 1927 `[FB2]`). |
| **Quibbler Cryptids** *(Chưa kiểm chứng)* | `Unverified` | *Wrackspurt* (đốm vô hình chui vào tai làm đầu óc lơ mơ — thấy qua kính *Spectrespecs*), *Shelliferous Drogodflikerous*, *Crumple-Horned Snorkack*, *Nargles*, *Heliopaths*. | |

## II. KỸ THUẬT THU PHỤC, NUÔI DƯỠNG (`MAGIZOOLOGY` · VALI NEWT · `VIVARIUM` · 6 KHU BẢO TỒN)
```yaml
magizoology_care_and_capture:
  legal_duties:
    - "Lệnh Cấm Phối giống Thực nghiệm (1965, Newt Scamander): cấm lai tạo loài mới."
    - "Giấy phép bắt buộc: Crup (cắt đuôi chẻ đôi + giấy phép), Fwooper (giấy phép + Silencio hằng tháng), Kneazle (giấy phép lai tạo), Winged Horse & Hippogriff (ếm Disillusionment hằng ngày)."
    - "Hàng cấm Loại A: trứng Rồng, Acromantula, Chimaera; sừng Erumpent; Máu Kỳ lân."
  newts_suitcase_ecosystem: # [T3:FB1-2]
    structure:   "Vali da ếm Capacious Extremis (mở rộng không gian nhiều sinh quyển: hoang mạc Arizona cho Frank/Swooping Evil, vùng băng, thảo nguyên cho Erumpent/Nundu/Graphorn, hồ cho Kelpie) + khóa công tắc 'Muggle-Worthy' (lật chốt chỉ hiện quần áo & sổ ghi chép bình thường!)."
    husbandry:   "Chòi gỗ trung tâm đặt tủ thú y chuyên biệt (Hoof Healer Ointment, Beak Balm, Scale Sap, Crup Sleeping Draught, Jarvey Calming Tonic, 100％ Feather Floss, Treatment for Scale Rot), nuôi Giant Dung Beetle dọn phân tự nhiên, dùng hành vi phi-bạo lực thuần phục (điệu nhảy Erumpent, chuông lắc Zouwu, rận gỗ cho Bowtruckle, khớp dây cương Kelpie, hành vi phi logic cho Demiguise)."
  vivarium_and_capture_HL: # [T6:HL 1890s]
    nab_sack:    "Túi da mở rộng không gian do gia tinh Deek dạy dùng hút an toàn sinh vật hoang dã bị săn trộm đưa về khu bảo tồn Vivarium trong Phòng Yêu Cầu (4 sinh quyển: Rừng, Bờ biển, Đầm lầy, Thảo nguyên)."
    ethical_yield: "Chải lông & cho ăn đầy đủ -> sinh vật tự nhả lông/vảy/mủ tự nguyện mà không cần giết hại hay hành hạ."
  reserve_6_biomes_HM: "Grasslands (Pixie, Niffler, Knarl, Porlock, Diricawl, Abraxan) | Forest (Fairy, Bowtruckle, Gnome, Hippogriff, Welsh Green) | Dark Forest (Unicorn, Chimaera, Thestral, Acromantula, Horntail) | Lake (Plimpy, Grindylow, Murtlap, Flobberworm, Ridgeback, Kelpie, Clabbert) | Rocky Mountains (Mountain Troll, Manticore, Griffin, Doxy, Frost Salamander, Yeti) | Scorched Vale (Fire Crab, Salamander, Short-Snout, Chinese Fireball, Ironbelly, Vipertooth)."
```

## III. ĐỘNG VẬT TỰ NHIÊN TƯƠNG TÁC PHÉP (`ORDINARY ANIMALS`)
```yaml
ordinary_animals_catalog:
  owls_27_species: # Ái lực phép cực cao: định vị người nhận không cần địa chỉ!
    main_6:     "Snowy Owl (Hedwig) | Barn Owl (bưu chính Hogwarts) | Tawny Owl (Hermes của Percy) | Scops Owl (Pigwidgeon của Ron) | Great Grey Owl (Errol nhà Weasley) | Eagle Owl (cú của Draco)."
    other_19:   "Milky Eagle Owlet, Screech Owl, Barred Owl, Blakiston's Fish Owl, Boreal Owl, Brown Fish Owl, Collared Scops Owlet, Eastern Screech Owl, Great Horned Owl, Hawk Owl, Ketupa Blakistoni Doerriesi Seebohm, Little Owl, Long-whiskered Owlet, Northern Hawk-Owl, Red Owlet, Short-eared Owl, Spectacled Owl, Spot-Bellied Eagle Owlet, Spot-Bellied Owl."
    dyed_2:     "Golden Owl & Pink Owl (nhuộm phép thuật để phô trương/lễ hội)."
  snakes_10:    "Nghe hiểu Xà ngữ: Boa Constrictor (trăn Brazil Harry giải thoát 1991), Boomslang (da -> Polyjuice), Common Adder, Arizona Coral Snake, Black Mamba, Cobra & King Cobra, Grass Snake, Green Snake, Python, Rattlesnake."
  spiders_6:    "Sợ Basilisk bỏ chạy: Tarantula (Lee Jordan mang lên tàu 1991), Black Widow, Brown Recluse, Funnelweb, Redback, Whitetail."
  toads_6:      "Thú cưng truyền thống (lỗi mốt; Trevor của Neville): Common Toad, Crested, Harlequin, Horned, Natterjack, Western Green."
  rats_5:       "Albino Rat (nhảy dây đuôi ở Hẻm Xéo), Black, Black & White, Brown, Grey (Scabbers = Pettigrew)."
  rabbits_2:    "Lop-Eared Rabbit (thú cảnh) & Wild Rabbit (dùng luyện Biến hình)."
  bats_3:       "Common Bat, Fruit Bat, Vampire Bat (lách/cánh nấu độc dược; Bat-Bogey Hex của Ginny)."
  symbolic_and_misc:
    - "Linh vật 4 Nhà: Lion (Gryffindor) | Badger (Hufflepuff) | Eagle (Ravenclaw — sách gốc!) | Snake (Slytherin)."
    - "Gà trống (Rooster): tiếng gáy giết chết Tử xà Basilisk (Ginny bị khống chế bẻ cổ sạch gà của Hagrid 1992)."
    - "Mèo (Bà Norris, Crookshanks, McGonagall) | Chó săn (Boarhound Fang của Hagrid, Bulldog Ripper của cô Marge) | Công bạch tạng (Thái ấp Malfoy) | Chim trĩ (treo chòi Hagrid) | Quạ thường & Quạ đen (Crow/Raven) | Chồn sương (Draco bị biến 1994) | Cáo (Bellatrix bắn chết ở Spinner's End 1996) | Ếch & Dàn đồng ca Ếch (Frog Choir) | Đỉa (Polyjuice) | Sa giông thường (N.E.W.T.) | Nai đực Scotland (Animagus & Patronus James/Harry) | Sên & Ốc sên | Chim nhiệt đới (Sirius gửi thư từ xa 1994) | Ong bắp cày (Wimbourne Wasps) & Tarantula Hawk | Heo rừng (đầu treo quán Đầu Heo) | Chó sói (+ bản phù phép The Grim & White Wolf)."
```

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 03_systems/sys_beings_goblins_elves_forest_aquatic.md ==================== -->
---
shard_id: "sys_beings_goblins_elves_forest_aquatic"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Pháp nhân", "Being Division", "Grogan Stump", "Burdock Muldoon", "Yêu tinh", "Goblin", "Gia tinh", "House-elf", "S.P.E.W.", "Nhân mã", "Centaur", "Người cá", "Merpeople", "Veela", "Pukwudgie", "Dwarf"]
timeline_locks:
  - "1300s: Burdock Muldoon (tiêu chí 2 chân vỡ trận) -> Elfrida Clagg (Bóng ma bỏ họp)"
  - "1612 & 1752: Nổi loạn Yêu tinh | 1631: Đạo luật Cấm phi nhân dùng đũa (Code of Wand Use)"
  - "1811: Grogan Stump ấn định 3 Phân bộ (Being / Beast / Spirit)"
  - "1890-1891 [T6:HL]: Khởi nghĩa Yêu tinh cực đoan của Ranrok"
  - "1994: Hermione lập S.P.E.W.; Dobby làm công 1G/tuần tại bếp Hogwarts"
---

# PHÂN LOẠI PHÁP NHÂN (`1811`) & XÃ HỘI YÊU TINH · GIA TINH · NHÂN MÃ · NGƯỜI CÁ · TỘC BẢN ĐỊA

```yaml
classification_history_1300s_to_1811:
  1_Muldoon_1300s:  "Định nghĩa Being = mọi loài đi 2 chân. Yêu tinh chơi khăm dắt tới Pixie, Fairy, Augurey, Diricawl & Troll -> Troll đập nát phòng họp, Hag săn trẻ con, Muldoon trượt phân Porlock -> hủy bỏ."
  2_Clagg:          "Đổi tiêu chí = biết nói tiếng người -> loại Troll nhưng lọt Jarvey (chồn nói tục); Bóng ma tức giận bỏ họp vì Hội đồng phớt lờ người chết."
  3_Stump_1811:     "Định nghĩa hiện hành: Being = đủ trí tuệ hiểu & tham gia định hình luật phù thủy; tách riêng Beast Division & Spirit Division."
  exceptions:
    voluntary_beast: "Nhân mã & Người cá TỰ NGUYỆN xin xếp vào Beast để khỏi đứng chung hàng pháp lý với Hags & Ma cà rồng."
    violent_beast:   "Acromantula, Sphinx, Manticore, Erkling dù thông minh/biết nói vẫn bị tống vào Beast do bản năng ăn thịt người."

goblins:
  traits:          "Thấp hơn thiếu niên ~1 cái đầu, da sạm, mặt sắc sảo, ngón tay/chân dài."
  econ_and_craft:  "Độc quyền Ngân hàng Gringotts (đúc tiền, đổi tiền Muggle, hầm ngầm rồng canh). Bạc yêu tinh (Goblin-wrought silver) tự đẩy bụi bẩn, chỉ thấm chất làm nó mạnh hơn (nọc Basilisk -> Gươm Gryffindor; khớp sắt chổi Firebolt)."
  core_conflicts:
    ownership_law: "Quan niệm chủ sở hữu thật mãi mãi là NGƯỜI CHẾ TÁC; phù thủy trả vàng chỉ là 'thuê giữ' 1 đời -> truyền đồ yêu tinh qua đời con cháu bị yêu tinh coi là ăn cắp."
    wand_ban_1631: "Code of Wand Use (1631) cấm phi nhân giữ đũa -> yêu tinh gọi miệt thị phù thủy là 'wand bearers' (kẻ cầm đũa). [T3:FB1 Script] Trùm chợ đen Gnarlak ở NY lén giữ 1 cây đũa lậu (bản chiếu rạp cắt)."
  rebellions:      "1612 (Hogsmeade) | 1752 (liên minh Yêu tinh-Người sói đánh phá ngành xay xát, 2 Bộ trưởng Boot & Flack từ chức -> Hesphaestus Gore đàn áp đẫm máu) | 1890-91 [T6:HL] (Ranrok + Victor Rookwood tranh Ma thuật Cổ đại) | 1997-98 (Voldemort chiếm Gringotts, thảm sát sau vụ mất Cúp)."
  individuals:     "Griphook, Bogrod, Ragnok the Pigeon-Toed ('Little People, Big Plans'), Bodrod Râu Rậm, Urg the Unclean, Gornuk, Gnarlak (Blind Pig NY 1926)."

house_elves_and_yumbos:
  traits:          "Nhỏ bé, tai dơi to nhọn, mắt lồi cỡ bóng tennis; mặc vỏ gối/khăn trà rách đánh dấu nô dịch. Châu Phi có nhánh tương đương: Yumbo."
  magic:           "Ma thuật riêng không cần đũa cực mạnh (búng tay hất pháp sư, khóa rào sân ga 9¾, ếm Bludger) & ĐỘN THỔ XUYÊN KẾT GIỚI PHÙ THỦY (Hogwarts, Hang Horcrux, Phủ Malfoy); vẫn kích tín hiệu The Trace tại nhà Muggle chỉ có trẻ <17t."
  bond_and_trauma: "Bị ràng buộc ma thuật gia tộc phải tự trừng phạt thể xác nếu trái lệnh/nói xấu chủ. Bị chủ ném quần áo giải phóng (như Winky 1994) gây sang chấn tủi nhục tột độ (nghiện Bia bơ). Phong trào giải phóng: Oswald Beamish -> S.P.E.W. (Hermione 1994, >100 gia tinh bếp Hogwarts)."
  individuals:     "Dobby (tự do, 1G/tuần, hy sinh 1998), Kreacher (nhà Black, giữ Mề đay Regulus, dẫn đoàn gia tinh xung trận), Winky (nhà Crouch), Hokey (nhà Hepzibah Smith, bị cấy ký ức giả), Pitts, Gimkey, Wigby."
```

| Chủng tộc | Phân loại & Địa bàn | Cơ chế, Văn hóa & Xung đột Chính sử |
| :--- | :--- | :--- |
| **Nhân mã (`Centaurs`)** | `XXXX` (*Beast* tự nguyện) · Rừng sâu Âu (Rừng Cấm) | Bắn cung, y thuật tự nhiên, tiên tri hành tinh & đốt cỏ *Mallowsweet* (*"Sao Hỏa sáng quá"*). Cực kiêu hãnh — chở người/phục vụ phù thủy = bị coi là **"con la (`mule`)"**. *Bane & Magorian* trục xuất/tấn công *Firenze* khi ông dạy Tiên tri 1996. |
| **Người cá (`Merpeople`)** | `XXXX` (*Beast* tự nguyện) · Đại dương & Hồ sâu | Lao đinh ba, thuần *Grindylow, Hippocampus, Lobalug*, nuôi mực phát sáng. Vùng ấm Hy Lạp (**`Sirens`**) đẹp lộng lẫy ≠ vùng lạnh Scotland (**`Selkies`**, thủ lĩnh *Murcus* Hồ Đen) & Ireland (**`Merrows`**) da xám, tóc xanh đen, răng vàng. *Mirabella Plunkett* yêu người cá Loch Lomond tự hóa cá tuyết. |
| **Tiên nữ (`Veela`)** | `Being` · Đông Âu (linh vật Bulgaria 1994) | Da ánh xà cừ, tóc vàng tự bay; ca vũ thôi miên nam giới; khi giận hóa **á điểu mỏ nhọn có cánh vảy phóng cầu lửa**. Sinh con lai được với người (*bà ngoại Fleur Delacour* -> tóc làm lõi đũa Fleur). |
| **`Pukwudgie`** | `Being` tự trị · Bắc Mỹ (Mount Greylock) | Thấp, tai to, da xám, phép không đũa mạnh, săn bằng **tên tẩm độc chết người**. Đa nghi con người trừ *William* (bạn Isolt Sayre -> đặt tên 1/4 nhà *Ilvermorny*); tộc Pukwudgie bảo vệ an ninh cho trường. |
| **Người lùn (`Dwarves`)** | `Being` · Châu Âu & Anh | Thấp lực lưỡng, râu rậm, cộc cằn; làm dịch vụ phù thủy (12 chú lùn đeo cánh vàng Lockhart thuê phát thiệp Valentine 1993). |
| **`Dukuwaqa` · `Curupira` · `Abarimon`** | `Being/Beast` (tranh chấp ICW) | *Dukuwaqa* (Fiji): tộc phù thủy biển hóa cá mập bảo vệ san hô · *Curupira* (Amazon): tinh linh tóc đỏ bàn chân ngược bảo vệ *Castelobruxo* (lõi tóc bất ổn) · *Abarimon* (Himalaya): chân ngược chạy nhanh như gió. |

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 03_systems/sys_beings_giants_werewolves_spirits_undead.md ==================== -->
---
shard_id: "sys_beings_giants_werewolves_spirits_undead"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Người khổng lồ", "Giant", "Gurg", "Người sói", "Werewolf", "Greyback", "Ma cà rồng", "Hag", "Bóng ma", "Hội Kỵ sĩ Không đầu", "Giám ngục", "Dementor", "Ông Kẹ", "Peeves", "Banshee", "Inferi"]
timeline_locks:
  - "1492-10-31: Ngài Nicholas bị hành hình 45 nhát rìu cùn -> ma Tháp Gryffindor"
  - "1752: Bộ trưởng Hesphaestus Gore bác bỏ chương trình phục hồi Người sói"
  - "1811: Thành lập Spirit Division riêng biệt | 1876: Hiệp ước Eupraxia Mole với Peeves"
  - "1993: Đạo luật chống Người sói của Dolores Umbridge | 1998-05+: Loại bỏ Giám ngục khỏi Azkaban"
---

# NGƯỜI KHỔNG LỒ · NGƯỜI SÓI · MA CÀ RỒNG · PHÂN BỘ LINH HỒN · PHI SINH THỂ & XÁC SỐNG

```yaml
giants_and_half_giants:
  biology:       "Cao 6–7,5m+ (Grawp lùn bất thường ~4,9m); thể lực cực mạnh; da kháng bùa đơn lẻ (phải nhiều phù thủy cùng Stupefy; điểm yếu ở mắt -> Conjunctivitis Curse như Olympe Maxime 1995)."
  gurg_tragedy:  "Bản tính ưa sống đơn độc nhưng bị phù thủy dồn co cụm lên núi đá cằn -> tàn sát nội bộ quanh thủ lĩnh Gurg (Karkus -> Golgomath) dẫn tới bờ vực tuyệt chủng -> căm hận phù thủy, nhiều bộ lạc theo Voldemort cả 2 cuộc chiến."
  half_giants:   "Bị kỳ thị nặng (Hagrid mẹ là Fridwulfa; Olympe Maxime giấu huyết thống nói 'xương to' tránh bị phụ huynh tẩy chay)."

werewolves:
  dual_status:   "Ngày thường dạng người = Being | Đêm trăng tròn dạng sói = Beast XXXXX (mất sạch lý trí, chủ động săn người). Biến thể/họ hàng Bắc Mỹ: Rougarou (đầm lầy Nam Mỹ) & Michigan Dogman."
  bite_rules_2:  "(1) Cắn dạng Sói (trăng tròn): truyền Lycanthropy vĩnh viễn -> sơ cứu giữ mạng duy nhất bằng Hỗn hợp Bột Bạc + Bạch tiên (đạn bạc KHÔNG giết được người sói!). (2) Cắn dạng Người (Greyback cắn Bill 1997): không hóa sói, nhưng sẹo tà không xóa được & thích thịt bò tái sống."
  social_split:  "Bị cô lập việc làm (1752 Gore bác cải tạo; 1993 luật chống người sói của Umbridge). Cực đoan: Fenrir Greyback (phục kích cắn trẻ em trả thù xã hội). Nhân tính: Remus Lupin (Cây Liễu Roi + Lều Hét + thuốc Bả Sói Wolfsbane của Damocles Belby giữ lý trí khi trăng tròn — CẤM bỏ đường kẻo hỏng!)."

vampires_hags_disputed:
  Vampires:      "Being · Hút máu, tái nhợt (Transylvania/Romania; CK World Cup 1473 đội Transylvania thả 100 dơi hút máu). Được bảo vệ cấm săn bừa bởi Hội Khoan dung Ma cà rồng (STV); cá thể: Sanguini."
  Hags:          "Being · Sần sùi mụn cóc, phép thô sơ, thèm ăn thịt trẻ em. Honoria Nutcombe lập Hội Cải tổ Hags; dược sư Regulus Moonshine mất nhiều bộ phận khi tự thử thuốc ức chế cơn thèm thịt người."
  Disputed:      "Ogre (quỷ ăn thịt trí tuệ thấp) & Gorgon (tóc rắn mắt hóa đá trực diện) — vùng xám giữa Being & Beast."

spirit_division_ghosts:
  rules:         "Tách riêng năm 1811. Chỉ phù thủy sợ chết mới thành ma; đi xuyên lạnh buốt; nếm vị từ thức ăn thối rữa."
  hogwarts_cast:
    Nick:        "Sir Nicholas de Mimsy-Porpington (Gryffindor): hành hình 31/10/1492 bằng rìu cùn 45 nhát còn dính nửa phân da/gân -> bị Sir Patrick Delaney-Podmore từ chối vào Hội Kỵ sĩ Không đầu (Headless Hunt)."
    BloodyBaron: "Slytherin: vấy máu bạc, mang xiềng sám hối vì giết Helena Ravenclaw rồi tự sát — duy nhất khiến Peeves sợ tuân lệnh."
    Others:      "Helena Ravenclaw (Bà Xám - Ravenclaw) | Fat Friar (Cha Mập - Hufflepuff) | GS Cuthbert Binns (chết quên xác trước lò sưởi) | Myrtle Khóc nhè (nữ sinh gốc Muggle chết vì mắt Basilisk 1943 tại WC nữ Tầng 2, từng ám Olive Hornby tới mức Bộ can thiệp)."

non_beings_amortal:
  Dementors:     "Giám ngục Azkaban: trùm áo rách không mắt, chỉ có miệng hút hồn (Dementor's Kiss), tay xám thối vảy, đóng băng khí & hút sạch niềm vui (bật ký ức tệ nhất). Vô hình trước Muggle nhưng Muggle/Squib vẫn cảm lạnh & tuyệt vọng. Không giết được -> đẩy lùi bằng Expecto Patronum, hồi sức bằng sô-cô-la đen. Bị rút khỏi Azkaban sau 05/1998."
  Boggarts:      "Ông Kẹ: ẩn góc tối kín, không ai biết dạng gốc; hóa nỗi sợ lớn nhất người đối diện (rối loạn khi gặp nhóm đông); khắc chế bằng tiếng cười + Riddikulus."
  Poltergeists:  "Peeves (Hogwarts): cầm nắm vật lý thật (ném đồ, bẫy nước). Hiệp ước Eupraxia Mole 1876: tắm bồn cầu nam tầng trệt 1 lần/tuần, lấy bánh mì bếp ném, mũ mới hiệu Madame Bonhabille (Paris)."
  Others:        "Banshee (thét gây kinh hoàng/tử vong -> khắc chế bằng Độc dược Gây Cười) | Gytrash & The Grim (chó ma điềm báo tử) | Genie (tinh linh Trung Đông gắn vật chứa)."

living_dead_constructs:
  Inferi:        "Âm binh: xác người do phù thủy Hắc ám điều khiển (hồ hang Horcrux), vô hồn không đau, mắt trắng đục -> điểm yếu chí mạng: Lửa & Ánh sáng nhiệt cao (Firestorm, Incendio)."
  Mummies_Zomb:  "Xác ướp Ai Cập yểm bùa giữ lăng mộ (Phá nguyền Gringotts xử lý) & Zombie phương Nam do tà thuật cấp thấp."
```
