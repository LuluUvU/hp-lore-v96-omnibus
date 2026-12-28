---
shard_id: "sys_spells_a_f"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["bùa chú", "Accio", "Aguamenti", "Alohomora", "Avada Kedavra", "Bombarda", "Confringo", "Confundo", "Crucio", "Diffindo", "Disillusionment", "Expecto Patronum", "Expelliarmus", "Expulso", "Fidelius", "Fiendfyre", "Finite", "Flipendo"]
timeline_locks:
  - "1379: Elizabeth Smudgling phổ biến Expelliarmus tại Dartmoor | 1711: Daisy Pennifold tạo Arresto Momentum"
  - "1717: Cấm Avada Kedavra & Crucio | 1820: Elliot Smethwyck tạo Cushioning Charm"
  - "1995-1998: Bùa Bảo hộ Hy sinh, Fidelius (Grimmauld/Shell Cottage), Fiendfyre thiêu Vương miện (02/05/1998)"
---

# TỪ ĐIỂN BÙA CHÚ TOÀN TẬP: VẦN `A → F` (HỢP NHẤT & HIỆU ĐÍNH ĐẦY ĐỦ)

## I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN `A → F`
```yaml
core_a_f_mechanics:
  Accio: "Triệu gọi vật (kể cả ngoài tầm nhìn nếu hình dung rõ/đọc tên). CẤM triệu trực tiếp công trình lớn hay sinh vật sống (trừ Flobberworm; muốn kéo người/vật phải triệu đồ họ đang mặc/cầm như Harry triệu Hagrid 1997). Đồ mua thương mại & Horcrux/Áo Bảo bối thường ếm bùa kháng Accio."
  Avada_Kedavra: "Lời nguyền Giết chóc (Aramaic: 'hãy hủy diệt vật này'). Tia XANH LỤC + tiếng rít; chết tức thì không đau, 0 dấu vết thương tích, KHÔNG CÓ PHẢN CHÚ ĐỠ (vượt qua mọi Protego) — ngoại lệ duy nhất: Bảo hộ Hy sinh (Sacrificial Protection) hoặc vật cản rắn vật lý! Dùng lên người = chung thân Azkaban."
  Crucio: "Lời nguyền Tra tấn (Latin: 'ta hành hạ'). Đau hơn nghìn lưỡi dao nung trắng, kéo dài gây điên vĩnh viễn (vợ chồng Longbottom). ĐÒI HỎI ý đồ thực tâm muốn hành hạ & hưởng thụ nỗi đau nạn nhân (tức giận đơn thuần không đủ hiệu lực!). Án chung thân Azkaban."
  Disillusionment: "Tiệp màu nền như tắc kè hoa (cảm giác như quả trứng sống lạnh vỡ trên đỉnh đầu chảy lòng trắng xuống lưng!). Phù thủy thường để vệt rung quang học; bậc thầy (Dumbledore, Grindelwald, Voldemort) tàng hình hoàn toàn. Phá giải: Homenum Revelio, Mắt Moody, Bản đồ Đạo tặc."
  Expecto_Patronum: "Ánh sáng trắng bạc; BẮT BUỘC tập trung 1 Ký ức Hạnh phúc mạnh nhất. Duy nhất chống được Giám ngục & Lethifold. 2 dạng: Vô hình thể (khói bạc yếu) vs Có hình thể (sinh vật bạc; kích thước không quyết định sức mạnh — chuột bạc của Illyius đẩy lui cả đàn Giám ngục của Raczidian, còn Raczidian niệm lỗi bị hàng vạn con giòi trắng phụt ra ăn thịt sống!). Dumbledore sáng chế gửi tin nhắn giọng nói Hội Phượng hoàng. Đổi hình vĩnh viễn khi trải tình yêu/mất mát tột cùng (Tonks: Thỏ->Sói; Snape: Nai cái). Ngoại lệ ác nhân: Umbridge gọi được Mèo vì thực tâm hân hoan tin mình làm đúng! Hình chuẩn: Harry/James=Nai đực | Lily/Snape=Nai cái | Hermione=Rái cá | Ron=Chó sục | Ginny=Ngựa | Luna=Thỏ rừng | Cho=Thiên nga | Ernie=Lợn rừng | Seamus=Cáo | Dumbledore=Phượng hoàng | Aberforth=Dê | McGonagall=Mèo mướp | Arthur=Chồn | Kingsley=Linh miêu | Lupin=Sói."
  Expelliarmus: "Tia ĐỎ THẪM (Elizabeth Smudgling 1379). Giải giới đồ trên tay (đũa/vật); lực mạnh đẩy ngã bật ngửa; nhiều người cùng bắn cộng dồn đánh bất tỉnh ngay (nhóm Harry lên Snape 1994); làm lệch bùa nếu đúng nhịp; kích Priori Incantatem (1995) & đoạt chiến thắng Elder Wand (1998)."
  Fidelius_Charm: "Giấu bí mật vào linh hồn 1 Secret-Keeper sống. 6 luật cứng: (1) Ẩn tuyệt đối trước mọi giác quan/bản đồ | (2) CHỈ Secret-Keeper tự nguyện nói/viết mới lộ (miễn nhiễm Crucio/Legilimency/Imperio/Veritaserum) | (3) Khi Secret-Keeper chết, mọi người từng biết đồng loạt thành Secret-Keeper mới (hiệu ứng loãng!) | (4) Lỗ hổng Side-Along Apparition (Yaxley bám áo Hermione vào Grimmauld 1997!) | (5) Chấm dứt khi người được bảo vệ qua đời | (6) Có thể tự làm Secret-Keeper cho nhà mình (Bill ở Shell Cottage)."
  Fiendfyre: "Lửa Quỷ (câu chú game: Pestis Incendium; sách gốc không ghi). Quái thú lửa sống săn mồi, nước thường vô dụng, cực khó kiểm soát (Crabbe tự thiêu chết 02/05/1998). 1 trong rất ít thứ phá hủy được Horcrux (Vương miện Ravenclaw)."
```

## II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ `A → F` (~150 MỤC)
| Câu chú / Tên bùa | Loại · Phát âm | Hiệu ứng, Giới hạn & Chính sử (`[T1..T6]`) |
| :--- | :--- | :--- |
| **`Aberto`** | Charm · *Ah-bare-toh* | Mở cửa (Bồ Đào Nha: *mở*). |
| **`Accio`** | Charm · *AK-ee-oh* | Triệu gọi vật về phía mình *(xem cơ chế mục I)*. |
| **`(Age Line)`** | Charm | Chặn người dưới/trên tuổi quy định (Dumbledore đặt quanh Cốc Lửa 1994). |
| **`Aguamenti`** *(+ Maxima)* | Charm/Conj · *AH-gwah-MEN-tee* | Phun tia nước sạch uống được (Fleur dập lửa váy 1994; Harry 1997; Năm 6 N.E.W.T.). |
| **`Alarte Ascendare`** | Charm · *a-LAR-tay a-SEN-der-ay* | Hất mục tiêu bay vọt lên cao (Lockhart lên rắn 1992). |
| **`(Albus Dumbledore's Forceful Spell)`** | Spell | Bùa uy lực cực lớn buộc Voldemort dựng Khiên Bạc đỡ (Bộ Pháp thuật 1996). |
| **`Alohomora`** *(+ Duo)* | Charm · *ah-LOH-ho-MOR-ah* | Mở khóa cửa/rương (gốc Sidiki Tây Phi: *"thân thiện với kẻ trộm"*); bị chặn bởi cửa ếm `Anti-Alohomora` hoặc Phòng Tình yêu. |
| **`(Altering Spell)` · `Amplificus`** | Transf / Spell | Đổi hình/màu vật · `Amplificus` (N.E.W.T. 1990-91 `[HM]`, không khuếch đại âm). |
| **`Amato Animo Animato Animagus`** | Transf · *ah-MAH-toh...* | Câu chú đọc sáng–tối đặt đũa lên tim trong nghi lễ Hóa thú `Animagus`. |
| **`Anapneo`** | Healing/Vanish · *ah-NAP-nee-oh* | Thông đường thở tức thì khi hóc dị vật (Slughorn cứu Marcus Belby 1996). |
| **`(Animagus Reversal Spell)`** | Counter-charm | Ép Hóa thú sư hiện lại dạng người (Sirius/Lupin lên Pettigrew 1994). |
| **`Annihilare` · `Anteoculatia`** | Charm / Dark Charm | Phá tan cửa · Mọc gạc hươu trên đầu (Pansy Parkinson 1996). |
| **`(Anti-Cheating / Anti-Apparition / Anti-Disapparition / Anti-Intruder)`** | Charm / Jinx | Chống quay cóp bút/giấy thi · Chặn Độn thổ vào · Chặn Độn thổ thoát ra (bẫy kẻ địch: Sở Bí Mật 1996, Hogsmeade 1998) · Chặn xâm nhập Hogwarts 1996. |
| **`(Antonin Dolohov's Curse)`** | Dark Curse | Lời nguyền lửa tím gây nội thương chết người (giảm lực do bị `Silencio` khi bắn Hermione 1996 -> uống 10 độc dược/ngày!). |
| **`Aparecium` · `Appare Vestigium`** | Charm | Hiện mực tàng hình (Hermione thử nhật ký 1993) · Hiện dấu vết phép/dấu chân còn sót (Newt tìm Tina `[FB2]`). |
| **`(Apparition)`** | Transport | Độn thổ (17t+, bằng Bộ, 3D; `Side-Along` kéo theo người; rủi ro `Splinching`). |
| **`Aqua Eructo`** *(+ Duo)* | Charm · *A-kwa ee-RUCK-toh* | Phun & điều khiển tia nước mạnh dập lửa. |
| **`Aquarius Scarius` · `Arania Exumai`** | Charm | N.E.W.T. 1990-91 `[HM]` · Đánh bật nhện & *Acromantula*. |
| **`(Arrest Spell)`** | Spell `[FB1]` | Ép quỳ gối & trói ngược cổ tay sau lưng (Graves 1926). |
| **`Arresto Momentum`** *(+ Duo)* | Charm · *ah-REST-oh mo-MEN-tum* | Hãm tốc vật/người đang rơi (*Daisy Pennifold* 1711; Dumbledore cứu Harry 1993; `Duo` = phiên bản mạnh hơn — đã sửa lỗi copy!). |
| **`(Arrow-Shooting Spell)`** | Conjuration | Bắn tên từ đầu đũa (bị cấm sân Quidditch 1894 sau khi trọng tài *Nugent Potts* bị bắn thủng mũi!). |
| **`Ascendio` · `(Atmospheric Charm)`** | Charm | Kéo người thi triển vọt lên cao (dùng được dưới nước) · Điều chỉnh thời tiết. |
| **`Avada Kedavra`** | Unforgivable Curse | Lời nguyền Giết chóc *(xem cơ chế mục I)*. |
| **`Avenseguim` · `Aviatus` · `Avifors` · `Avis`** | Charm/Transf/Conj | Biến vật thành thiết bị dò về chủ gốc (Newt dò lông mũ Yusuf Kama 1927 `[FB2]`) · Ép bay · Biến thành chim · Triệu bầy chim (ghép `Oppugno` tấn công). |
| **`(Babbling Curse)` · `(Badgering)` · `(Bar-Conjuring)` · `(Basic Cast)` · `(Basil Jones's Curse)`** | Đa nhánh | Nói lảm nhảm · Biến thành lửng · Dựng song sắt (Yusuf Kama 1927) · Đòn cơ bản `[WU]` · Vụ nổ lục sinh lửa không tắt `[MA]`. |
| **`(Bat-Bogey Hex)`** | Hex | Biến rỉ mũi thành bầy dơi lớn tấn công mặt (*Miranda Goshawk* sáng chế; tủ của Ginny Weasley!). |
| **`Baubillious` · `(Bedazzling Hex)` · `(Bewitched Sleep)` · `(Bewitched Snowballs)`** | Charm / Hex | Bắn tia lửa trắng · Ngụy trang áo Tàng hình thường · Ru ngủ ngắn đấu tay đôi `[HM]` · Quả cầu tuyết tự ném (Fred/George ném sau gáy Quirrell/Voldemort 1991!). |
| **`(Biting Jinx)` · `(Blackboard Writing)` · `Bloomus` · `(Bludger Targeting)`** | Jinx / Charm | Vật tự cắn · Viết bảng phấn · N.E.W.T. 1990-91 · Ép Bludger đuổi 1 người (Dobby 1992). |
| **`(Bluebell Flames)` · `(Blue Fire)` · `(Blue Shield)` · `(Blue Sparks)` · `(Blue Special Jinx)`** | Charm / Jinx | Lửa xanh không thấm nước đựng trong lọ không bỏng tay (tủ của Hermione Q1!) · Tia lửa lam · Mạng khiên dây lam (Newt 1932 `[FB3]`) · Tia sáng xanh · Đòn sét xanh nhanh. |
| **`Bombarda`** *(+ Maxima)* | Charm · *bom-BAR-dah* | Nổ phá cửa khóa / nổ sập tường dày (`Maxima`). |
| **`Brachiabindo` · `Brackium Emendo`** | Jinx / Healing | Trói tứ chi bằng dây vô hình (Hermione trói Delphini `[Q8]`) · Nối xương gãy (*Lockhart niệm lỗi làm biến mất sạch 33 xương tay Harry 1992!*). |
| **`(Bravery / Bridge-Conjuring / Broom Jinx / Bubble-Head / Bubble / Butterfly-Conjuring)`** | Charm / Jinx | Tăng dũng khí `[WU]` · Triệu cầu (3 anh em Peverell) · Lắc hất khỏi chổi (cần giữ giao tiếp mắt — Quirrell 1991) · Bong bóng khí thở dưới nước/chống mùi hôi · Bong bóng vàng/tím · Triệu bướm. |
| **`Calvorio` · `Cantis` · `Capacious Extremis` · `Carpe Retractum`** | Curse / Charm | Rụng sạch tóc · Bắt hát không ngừng · Mở rộng không gian bên trong không đổi vỏ ngoài (vali Newt, Ford Anglia, lều, túi Hermione) · Phóng dây ánh sáng kéo vật hoặc kéo mình tới vật. |
| **`(Cascading Jinx)` · `(Caterwauling Charm)` · `(Cauldron to Badger / Sieve)`** | Jinx / Charm / Transf | Đánh lan nhiều mục tiêu gần nhau · Hú còi báo động khi xâm nhập chu vi (Hogsmeade 1998) · Biến vạc thành lửng/rây. |
| **`Cave Inimicum` · `Celescere`** | Charm | Ẩn khu cắm trại khỏi kẻ thù (Hermione Q7) · Bùa Nhà kính (`Herbivicus + Gemino`). |
| **`(Reluctant Reversers / Checking / Cheering / Choking)`** | Charm / Dark | Chữa chổi lùi chậm · Soi vật giấu · Gây vui vẻ (*Felix Summerbee*; quá liều gây cười điên — Harry lên Ron 1994) · Bóp cổ từ xa. |
| **`Circumrota` · `Cistem Aperio` · `(Cleaning / Clothing-Animating / Coin Transf)`** | Charm / Transf | Xoay cột tủ hồ sơ (Leta Lestrange 1927; đảo bằng `Reverte`) · Bắn tung nắp hòm · Làm sạch · Áo chùng tự tấn công · Đổi tiền phù thủy↔Muggle. |
| **`Colloportus` · `Colloshoo` · `Colovaria`** | Charm / Hex | Khóa chặt cửa (giải bằng `Alohomora`) · Dán chặt giày xuống sàn · Đổi màu vật (O.W.L. Năm 5). |
| **`(Combat Bolt / Concealment / Confetti)` · `Confringo` · `Confundo` · `(Confusion Hex)`** | Đa nhánh | Đòn cơ bản · Che giấu · Pháo giấy · **`Confringo`** (nổ cháy bằng **NHIỆT** — phân biệt `Expulso` nổ áp suất!) · **`Confundo`** (lú lẫn, dễ bị gợi ý — Hermione giúp Ron vào đội Quidditch 1996) · Làm suy yếu nhận thức. |
| **`(Conjunctivitis Curse)` · `(Cornflake Skin)` · `(Cracker Jinx)` · `(Crackling Rope)` · `(Cribbing)` · `Crinus Muto`** | Đa nhánh | Sưng mắt mù tạm (điểm yếu **Rồng & Khổng lồ**; giải bằng *Oculus Potion*) · Da đóng vảy cốm · Pháo phù thủy nổ · Dây sáng bạc (Newt bắt Grindelwald bản kịch bản 1926) · Gian lận thi · Đổi màu/kiểu tóc (Human Transf Năm 6). |
| **`Crucio` · `(Curse-Dependent Locking)` · `(Cursed Barrier)`** | Dark Curse | Lời nguyền Tra tấn *(mục I)* · Khóa cửa nối `Floating Eye Curse` · Hàng rào chỉ cho người có (hoặc không có) Dấu hiệu Hắc ám đi qua (Tháp Thiên văn 1997). |
| **`(Darning)` · `Deflammo` · `Defodio` · `Deletrius` · `Densaugeo` · `Deprimo`** | Charm / Hex | Vá áo · Dập lửa · **Đục khoét đá/trần** (bộ ba mở đường cho Rồng Gringotts 1998) · Xóa bóng khói `Prior Incantato` · Mọc răng cửa dài (Draco trượt trúng Hermione 1994) · **Đánh sụt áp lực thủng sàn** (Hermione ở nhà Lovegood 1997). |
| **`Depulso` · `Descendo` · `(Desk into Pig)` · `(Deterioration Hex)` · `Diffindo` · `Diminuendo`** | Charm / Transf / Hex | Đẩy văng ra xa (đối nghịch `Accio`) · Đánh hạ/sập đồ cao (Crabbe 1998) · Bàn→Heo · Hao lực · **Cắt xẻ sắc như dao** (dây/vải; run tay dễ cứa vào thịt!) · Co nhỏ `[T4/Game]`. |
| **`(Disguising / Disillusionment)` · `Dissendium` · `Draconifors` · `(Drone / Drought)` · `Ducklifors` · `(D.A. Parchment Jinx)` · `Dunamis` · `Duro`** | Đa nhánh | Ngụy trang · Hòa mình tắc kè *(mục I)* · Mở bướu tượng Phù thủy Một Mắt → *Honeydukes* · Tượng→Rồng nhỏ · Tiếng ong ù · Làm khô vũng nước (không cạn nổi Hồ Đen) · Nổi mụn ghép chữ **`SNEAK`** khó xóa (Marietta 1996) · Phá cửa · **Hóa cứng vật mềm thành đá đặc** (Hermione hóa tấm thảm 1998). |
| **`(Ears to Kumquats / Ear-Shrivelling / Earth Rupture)` · `Ebublio` · `(Echo-Detection)` · `Ectomatic` · `Emancipare`** | Đa nhánh | Tai→Quả quất · Teo tai (mũ Brazil gửi Bill) · Sóng chấn động đất (Yusuf 1932 `[FB3]`) · Nhốt bong bóng · Dò sóng âm sinh học `[FB]` · Bắn ngoại chất ma · Giải trói dây `[Q8/HM]`. |
| **`Engorgio`** *(+ Skullus)* · **`Entomorphis` · `(Entrail-Expelling)` · `Episkey` · `Epoximise` · `Erecto` · `Evanesco` · `Everte Statum`** | Đa nhánh | Phóng to (đối nghịch `Reducio`; quá mức nổ vỡ!) / Phóng đầu (giải `Redactum Skullus`) · Hóa côn trùng · Lồi ruột (*Rackharrow*) · **Sơ cứu chấn thương nhẹ** (nóng rồi lạnh: gãy mũi/rách môi; 0 chữa vết Hắc ám) · Hàn dính phân tử · Dựng lều · **Biến mất (`O.W.L.` Năm 5: ốc sên→chuột→mèo→cự đà; vào cõi phi tồn tại)** · Hất ngã lộn nhào `[T4]`. |
| **`Expecto Patronum` · `Expelliarmus` · `Expulso` · `(Extinguishing)`** | Defensive / Curse | Bùa Hộ mệnh *(mục I)* · Giải giới *(mục I)* · **Nổ bằng ÁP SUẤT** (tia xanh lam — khác `Confringo` nổ nhiệt!) · Dập lửa thường/rồng vừa. |
| **`(False Memory Charm)`** | Mind Charm | **CẤY ký ức giả** (khác `Obliviate` xóa hẳn! Nạn nhân tin thật cả khi uống `Veritaserum`: Voldemort lên Morfin 1943 & Hokey; Kingsley lên Marietta 1996; Hermione biến cha mẹ thành Wendell & Monica Wilkins 1997). |
| **`(Feather-Light)` · `Felifors` · `Ferula` · `Fianto Duri` · `(Fidelius)` · `(Fiendfyre)` · `Finestra` · `(Finger-Removing)`** | Đa nhánh | Nhẹ tựa lông vũ · Mèo→Vạc · **Nẹp gỗ + băng gạc sơ cứu** (không liền xương ngay!) · Gia cố khiên (`Protego Maxima + Fianto Duri + Repello Inimicum` `[T4]`) · Trung tín *(mục I)* · Lửa Quỷ *(mục I)* · Vỡ tung kính `[FB1]` · Mất ngón tay (*Gunhilda Kneen*). |
| **`Finite`** *(+ Incantatem)* · **`(Fire Rope / Firestorm)` · `Flagrante` · `Flagrate` · `(Flame-Freezing / Flask-Conjuring)` · `Flintifors`** | Đa nhánh | Chấm dứt bùa đơn/diện rộng · Roi lửa `[T4]` · **Vòng bão lửa kiểm soát được** (Dumbledore đánh lui *Inferi* 1997) · **Bỏng rát khi chạm** (Hầm Lestrange cặp cùng `Gemino`!) · **Vẽ chữ lửa đánh dấu** (khác `Flagrante`!) · Lạnh hóa lửa (Wendelin 47 lần) · Triệu lọ thủy tinh · Hóa hộp diêm. |
| **`Flipendo`** *(+ Duo/Tria/Maxima)* · **`(Floating Eye / Flashing Paint / Floating / Flying)` · `Focus` · `(Food-Related / Force / Fountain of Wine)` · `Fortifundus` · `Fracto Strata` · `(Freezing)` · `(Frequensting)` · `Fulgari` · `Fumos`** *(+ Duo)* · **`(Fur)` · `Furnunculus`** | Đa nhánh | Hất ngã lùi (`Maxima` do *Badeea Ali* tạo 1989 `[HM]`) · Mắt gác cửa · Sơn đổi màu · Nổi/Bay chổi · Tập trung · Ẩm thực (luật Gamp) · Xung lực · Phun rượu (đũa Fleur) · N.E.W.T. 1990-91 · Đập vỡ vật giòn · Tắt báo động Muggle (khác `Immobulus` & `Glacius`) · Đốt nhói đau tăng dần (*Grimalkin*) · **Còng dây ánh sáng** (Delphini không lời `[Q8]`) · Màn khói · Mọc lông · **Mụn nhọt sưng mủ** (Harry trượt trúng Goyle 1994). |
