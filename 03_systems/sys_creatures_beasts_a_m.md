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
