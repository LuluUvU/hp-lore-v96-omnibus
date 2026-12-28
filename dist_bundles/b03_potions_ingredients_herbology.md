# BUNDLE: B03 (`b03_potions_ingredients_herbology.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-28_2200 | CANARY_TOKEN: HP-OMNI-B03-0D3B59
# BUNDLE_TRIGGERS: độc dược, vạc, Golpalott, Polyjuice, Felix Felicis, Wolfsbane, Veritaserum, nguyên liệu, giả kim, máu rồng, thảo dược, Nhà kính, Mandrake, Devil's Snare, Gillyweed
# INCLUDED_SHARDS: 6/6 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `03_systems/sys_potions_mechanics_a_l.md` | bùa chú, Accio, Aguamenti, Alohomora, Avada Kedavra, Bombarda, Confringo, Confundo, Crucio, Diffindo, Disillusionment, Expecto Patronum, Expelliarmus, Expulso, Fidelius, Fiendfyre (+2) | I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN A → F \| II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ A → F (~150 MỤC) | `~5,688` |
| [`02`](#s02) | `03_systems/sys_potions_m_z.md` | bùa chú, Accio, Aguamenti, Alohomora, Avada Kedavra, Bombarda, Confringo, Confundo, Crucio, Diffindo, Disillusionment, Expecto Patronum, Expelliarmus, Expulso, Fidelius, Fiendfyre (+2) | I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN A → F \| II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ A → F (~150 MỤC) | `~5,688` |
| [`03`](#s03) | `03_systems/sys_potion_ingredients_a_m.md` | nguyên liệu, Aconite, Acromantula, Asphodel, Bezoar, Boomslang, Bubotuber, Dittany, Máu rồng, Erumpent, Fluxweed, Gillyweed, Hellebore, Mandrake, Moonstone, Murtlap (+1) | I. 3 NHÓM KIỂM SOÁT HÀNH CHÍNH (M.O.M.) \| II. BẢNG NGUYÊN LIỆU A → M (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC) | `~5,331` |
| [`04`](#s04) | `03_systems/sys_potion_ingredients_n_z.md` | Nagini, Nettle, Occamy, Pearl Dust, Porcupine, Re'em, Runespoor, Salamander, Shrivelfig, Sopophorous, Unicorn, Valerian, Venomous Tentacula, Wiggentree, Wormwood, Yarrow (+4) | I. BẢNG NGUYÊN LIỆU N → Z (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC) \| II. CHUYÊN ĐỀ THUẬT GIẢ KIM (ALCHEMY) & 12 CÔNG DỤNG MÁU RỒNG | `~3,431` |
| [`05`](#s05) | `03_systems/sys_herbology_rules_a_f.md` | Thảo dược, Herbology, Nhà kính, Greenhouse, Shrivelfig, Aconite, Alihotsy, Asphodel, Belladonna, Bouncing Bulb, Bubotuber, Chinese Chomping Cabbage, Cowbane, Devil's Snare, Dirigible Plum, Dittany… | I. QUY CHẾ NHÀ KÍNH, BÙA CHĂM CÂY, BẢO HỘ & NHÂN SỰ \| II. BÁCH KHOA THỰC VẬT MA THUẬT (A → F · 20 BẢN GHI ĐỘC LẬP CHI TIẾT) | `~3,761` |
| [`06`](#s06) | `03_systems/sys_herbology_plants_g_z.md` | Gillyweed, Gurdyroot, Hellebore, Hemlock, Honking Daffodil, Knotgrass, Leaping Toadstool, Mallowsweet, Mandrake, Mimbulus Mimbletonia, Stinksap, Moly, Moondew, Niffler's Fancy, Pritcher's Porritch… | BÁCH KHOA THỰC VẬT & NẤM MA THUẬT CHUẨN FORENSIC DENSE (G → Z · 38 MỤC ĐỘC LẬP) \| YAML: G01_Gillyflower, G02_Gillyweed, G03_Ginger_and_Gurdyroot, H01_Hellebore, H02_Hemlock, H03_Henbane_and_Hogwort… | `~5,192` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 03_systems/sys_potions_mechanics_a_l.md ==================== -->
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

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 03_systems/sys_potions_m_z.md ==================== -->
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

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 03_systems/sys_potion_ingredients_a_m.md ==================== -->
---
shard_id: "sys_potion_ingredients_a_m"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["nguyên liệu", "Aconite", "Acromantula", "Asphodel", "Bezoar", "Boomslang", "Bubotuber", "Dittany", "Máu rồng", "Erumpent", "Fluxweed", "Gillyweed", "Hellebore", "Mandrake", "Moonstone", "Murtlap", "/inv"]
timeline_locks:
  - "1991-1992: Cú sập giá nguyên liệu/độc dược tới 80％ tại Mr. Mulpepper's Apothecary"
  - "1997-04: Slughorn lấy nọc từ xác Aragog (~100G/pint)"
---

# PHÂN HẠNG KIỂM SOÁT M.O.M. & DANH MỤC NGUYÊN LIỆU ĐỘC DƯỢC (`A → M`)

## I. 3 NHÓM KIỂM SOÁT HÀNH CHÍNH (`M.O.M.`)
* **Class A/B Restricted (Cấm / Kiểm soát gắt):** Da rắn *Boomslang*, trứng *Ashwinder*, nọc *Acromantula*, sừng/móng Rồng, sừng *Erumpent*, *Máu Kỳ lân* (cấm tuyệt đối).
* **Toxic Flora (Thảo dược Kịch độc):** *Aconite, Belladonna, Cowbane, Angel's Trumpet, Hemlock, Baneberry, Venomous Tentacula* — bắt buộc găng tay da rồng.
* **Common Supplies (Phổ thông):** *Standard Ingredient*, rễ *Asphodel*, lá *Alihotsy*, mắt bọ cứng (`5K/muỗng`), lách dơi, dịch *Flobberworm*, mật ong, thảo mộc vườn.

## II. BẢNG NGUYÊN LIỆU `A → M` (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC)
| Nguyên liệu (`EN / VN`) | Nguồn & Đặc tính vật lý | Dược tính, Công thức dùng & Lưu ý Canon |
| :--- | :--- | :--- |
| **Aconite** *(+ Fluid · Ô Đầu / Monkshood / Wolfsbane)* | Nhánh lục kịch độc; dạng `Fluid` đóng sẵn trong bộ kit HS. | **Cùng 1 loài** (câu hỏi Snape 1991). Dùng: *Wolfsbane* (CẤM bỏ đường!), *Wideye*; dạy N.E.W.T. Năm 7. |
| **Acromantula Venom** | Dịch đặc sẫm vắt ngay khi nhện vừa chết (`~100G/pint`). | Ăn mòn & ổn định hóa chất; dùng: *Armadillo Bile Mixture*, *Dai Ryusaki's Potion* (Slughorn lấy từ xác Aragog 04/1997). |
| **Adder's Fork** | Lưỡi chẻ đôi rắn *Adder*. | Dẫn truyền biến đổi mô/thanh quản trong công thức cổ. |
| **African Red Pepper** | Bột/lát ớt đỏ châu Phi; ấm mà không gây bỏng niêm mạc. | Sát khuẩn khoang miệng; dùng: *Piquant Toothpaste*, *Dentifricium Mouthwash*. |
| **African Sea Salt** | Tinh thể muối thô trắng châu Phi. | Ổn định nhiệt & sắc tố; ngâm nước cất 5p không lắc -> *Draught of Living Death* `[T4/APM]`. |
| **Agrimonia · Agrippa** | *Agrimonia:* hoa vàng lá răng cưa (*Healing, Laxative*) · *Agrippa:* bột vàng nhạy sáng (*Baruffio, Bảo hộ*). | |
| **Alcohol** *(Cồn ma thuật)* | Dung môi & bảo quản tế bào (25％ trong *Elixir 7*, 46％ trong *Pepperup Elixir*). | Hòa tan nguyên liệu không tan trong nước. |
| **Alihotsy · Aloe Vera** | *Alihotsy:* lá lục nhám gây cười cuồng (đeo găng; *Alihotsy Draught, Laughing, Babbling, Invigoration*) · *Aloe:* gel trị bỏng (*Burn-Healing Paste, Lowdour*). | |
| **Amortentia** *(tinh chất)* | Dung dịch ánh xà cừ, khói xoắn ốc, đổi mùi theo người ngửi. | Lõi nền các Tình dược thương mại cao cấp (chỉ tạo si mê). |
| **Anchovy** *(+ Pickled, Essence)* | Cá cơm/cá trích biển Bắc ủ muối. | Ổn định dung dịch muối & bảo quản hữu cơ. |
| **Angel's Trumpet · Anjelica · Antimony** | *Angel's Trumpet:* hoa kèn rủ kịch độc gây ảo giác/chết · *Anjelica:* rễ thơm cam thảo kháng Hắc ám (*Girding*) · *Antimony:* bột á kim xám bạc làm cứng da (*Edurus*). | |
| **Antipodean Opaleye Scale** | Vảy xà cừ rồng New Zealand. | Khúc xạ/bẻ cong tia phép tấn công; áo giáp & độc dược kháng phép. |
| **Armadillo Bile · Arnica** *(+ Syrup)* | *Bile:* mật xanh sẫm cực đắng, ăn mòn (*Wit-Sharpening, Armadillo Bile Mixture*) · *Arnica:* hoa vàng cam trị bầm cơ Quidditch (si-rô kịch độc nếu uống!). | |
| **Ashwinder Egg** | Trứng đỏ nóng như than; **phải hóa đông ngay** tránh cháy nhà. | Dùng: *Amortentia, Felix Felicis, Elixir to Induce Euphoria, Edurus, Erumpent Potion, Weightless Potion*. |
| **Asian Dragon Hair · Asphodel** *(+ Powdered root)* | *Dragon Hair:* lông bờm rồng Á ổn định vạc · *Asphodel:* rễ phơi khô trong bóng tối giã chày bạc -> *Draught of Living Death* (ngôn ngữ hoa: *"tiếc thương tới mộ"*). | |
| **Avocado · Balm · Banana · Baneberry** | *Avocado:* dưỡng tóc (*Sleekeazy*) · *Balm:* tía tô đất thơm chanh (*Draught of Peace*) · *Banana:* nền *Ageing Potion* · *Baneberry:* quả đỏ/đen kịch độc ngưng tim (*Baneberry Potion, Death Potion*). | |
| **Bat Spleen & Wing · Beetle & Beetle Eye** | *Bat:* lách (*Cure for Boils*), cánh (tạo sương) · *Beetle:* bọ cứng giã mịn (*Wit-Sharpening*) · **Mắt bọ cánh cứng:** **`5 Knut / muỗng xúc`** (Q1 Ch.5 — sửa từ lỗi 5G!), dùng cho *Oculus*. | |
| **Belladonna · Betony** | *Belladonna:* cà độc dược kịch độc (dạng lỏng đóng nhãn đỏ trong kit HS) · *Betony:* cỏ tím giải bùa tinh thần nhẹ. | |
| **Bezoar** *(Sỏi mật dê)* | Viên sỏi xù xì lấy từ dạ dày dê; giải hầu hết độc sinh học/thực vật. | Dùng: *Antidote to Common Poisons*; **01/03/1997:** Harry nhét vào miệng cứu Ron khỏi **rượu mật ong tẩm độc của Draco/Rosmerta** (sau khi Slughorn vừa giải Tình dược của Romilda). |
| **Billywig Sting** *(+ Slime, Wings)* | Úc · ngòi vàng, dịch nhầy & cánh xanh sapphire. | Gây bay lơ lửng; dùng: *Fizzing Whizbees, Laughing Potion, Invigoration, Antidote to Uncommon Poisons, Confidence*. |
| **Bitter Root · Blatta Pulvereus · Blind-worm's Sting** | *Bitter Root:* cực đắng giải Tình dược & *Exstimulo* · *Blatta:* bột gián Ai Cập trị mụn bọc · *Blind-worm:* ngòi làm *Itching Powder*. | |
| **Blood · Bone · Flesh** | 3 nguyên liệu nghi lễ Hắc ám: *Xương của cha (vô tình) + Thịt đầy tớ (tự nguyện) + Máu kẻ thù (cưỡng ép)* -> **`Regeneration Potion`** (24/06/1995). | *Bone meal:* bột xương canxi -> *Skele-Gro* & bón *Mandrake*. |
| **Blood-red Blossom · Bloodroot · Blowfly** | *Blossom:* hoa đỏ sườn núi lửa hồi sức · *Bloodroot:* rễ nhựa đỏ chống đông máu (*Bloodroot Poison*) · *Blowfly:* nhặng xanh ủ phân & đuổi *Gnome*. | |
| **Boom Berry · Boomslang Skin** | *Boom Berry:* quả Mỹ sủi khí nổ · *Boomslang Skin:* da rắn lục châu Phi (**Class A**) -> **`Polyjuice Potion`**, *Beautification Potion* (Hermione trộm 1992; Crouch Jr. trộm 1994). | |
| **Borage · Bouncing Bulb · Bouncing Spider Juice** | *Borage:* hoa sao lam (*Euphoria*) · *Bouncing Bulb:* củ nhảy tím (*Pompion Potion*) · *Bouncing Spider:* tăng bật nhảy Quidditch. | |
| **Bubotuber Pus** *(Mủ Nhu mủ)* | Dịch vàng lục mùi xăng từ cây *Bubotuber*; nguyên chất làm bỏng rộp da trần (**1995: độc giả *Witch Weekly* gửi thư bẫy Hermione**, KHÔNG phải Umbridge!); pha loãng trị mụn trứng cá (*Blemish Blitzer, Bruise Removal Paste*). | |
| **Bulbadox Juice · Bundimun Secretion** | *Bulbadox:* dịch tím gây mụn bọc sưng đau · *Bundimun:* dịch axit ăn mòn; pha loãng 1:100 -> *Mrs. Skower's Mess Remover, Bundimun Pomade, Doxycide*. | |
| **Bursting Mushroom** *(+ Cap)* · **Butterfly Weed · Butterscotch** | *Bursting:* nấm tím đỏ tự nổ (băm dao gỗ, KHÔNG giã chày bạc -> *Exploding Potion*) · *Butterfly Weed:* hoa cam thông phổi/tan bầm · *Butterscotch:* *Butterbeer, Dawdle Draught*. | |
| **Camphirated Spirit · Castor Oil · Cat Hair · Caterpillar** | *Camphor:* rượu long não bóp bầm · *Castor Oil:* *Laxative, Love Potion Antidote*, đánh bóng chổi · *Cat Hair:* làm hỏng *Polyjuice* của Hermione 1992 · *Caterpillar:* thái lát đều -> *Shrinking Solution*. | |
| **Centaury · Cheese · Cherry · Chicken · Chicken Lips** | *Centaury:* giải độc nhẹ · *Cheese:* *Cheese-Based Potions* · *Cherry:* son/tình dược/*Invisibility* · *Chicken:* súp bệnh thất · *Chicken Lips:* kích nói nhảm (*Babbling Beverage*). | |
| **Chinese Chomping Cabbage · Chinese Fireball Claw · Chizpurfle** *(Carapace, Fang)* | *Cabbage:* lá bắp cải ăn thịt (đeo găng da rồng) · *Fireball Claw:* móng rồng TQ · *Chizpurfle:* mai kháng tĩnh điện (*Antidote to Uncommon Poisons*), nanh mòn bùa (`11S` tại Mulpepper). | |
| **Cinnamon · Clabbert Pustule · Clover · Cockroach** | *Cinnamon:* *Butterbeer, Amortentia* · *Clabbert:* mụn phát đỏ (`10S`) · *Clover:* cỏ ba lá nền tảng · *Cockroach:* kẹo *Cockroach Clusters*. | |
| **Comfrey Root · Corn Starch · Counter-ingredient** `[Q8]` · **Cowbane · Crocodile Heart · Curious Dew** | *Comfrey:* *Skele-Gro* & *Essence of Comfrey* · *Corn Starch:* làm đặc · *Counter-ingredient:* triệt tiêu nguyên liệu sai `[T3:Q8]` · *Cowbane:* cần nước kịch độc (*Doxycide*) · *Crocodile Heart:* *Girding* · *Curious Dew:* sương đêm trăng khuyết (*Beautification*). | |
| **Daisy** *(+ Essence)* · **Dandelion** *(+ Root)* · **Dandruff · Dark Chocolate** | *Daisy:* rễ băm mịn -> *Shrinking Solution* · *Dandelion:* thanh lọc · *Dandruff:* bột ngứa · **Dark Chocolate:** hồi sức tức thì sau tấn công **Giám ngục** (Lupin 1993). | |
| **Deadlyius · Death's-head Hawk Moth · Death-Cap** | *Deadlyius:* cây tím kịch độc (cấm 1799) · *Hawk Moth:* nhộng bắt buộc cho nghi lễ **`Animagus`** · *Death-Cap:* nấm trắng kịch độc (*Death-Cap Draught*). | |
| **Dittany** *(+ Leaf, Essence)* · **Doxy Egg** | *Dittany:* cắt lá bằng kéo bạc; *Essence* bốc khói lục hàn kín vết thương hở tức thì (*Ron Splinched 1997*, vết cắn Người sói cùng Bột Bạc) · *Doxy Egg:* trứng đen (*Skiving Snackboxes*). | |
| **Dragon Parts** *(Blood · Claw · Claw Ooze · Dung · Horn · Liver)* | *Blood:* **12 công dụng** (xem `sys_potion_ingredients_n_z.md`) · *Claw:* bột kích não (hay bị giả bằng phân Doxy — vụ *Harold Dingle* 1996!) · *Dung:* phân bón siêu tốc · *Horn:* Class B (*Exstimulo*) · **Dragon Liver:** **`16 Sickle / ounce`** (Q1 Ch.5 — sửa từ 17G!; `1G` đợt giảm giá Mulpepper). | |
| **Dragon's Breath Macroalgae · Dragonfly** *(+ Thorax)* · **Dugbog Tongue** | *Macroalgae:* tảo đỏ lửa (*Fire-Breathing*) · *Dragonfly thorax:* ổn định bọt khí · *Dugbog Tongue:* lưỡi nhớt bảo quản trong rượu (*Disillusionment* nâng cao). | |
| **Eagle Owl Feather · Eel Eye · Epsom Salt · Erumpent** *(Horn, Tail)* | *Eagle Owl:* *Dragon Tonic* · *Eel Eye:* *Oculus, Memory* · *Epsom:* ngâm bầm · *Erumpent Horn:* **Class A** phát nổ kinh hoàng (*Erumpent Potion, Exploding Fluid*). | |
| **Exploding Fluid · Exploding Ginger Eyelash · Extract of Gurdyroot · Eye of Newt · Eyeball** | *Exploding Fluid:* chiết từ sừng Erumpent · *Gurdyroot:* nước tím mùi kinh tởm (*Love Potion Antidote*, trừ *Nargles*) · *Eye of Newt:* nguyên liệu cơ bản. | |
| **Fairy Wings · Fanged Geranium · Fanwort · Fenny Snake** *(+ Fillet)* · **Fir Tree Branch** | *Fairy Wings:* *Beautification, Girding* · *Fanged Geranium:* hoa có răng · *Fanwort:* lặn sâu · *Fenny Snake:* rắn đầm lầy Anh · *Fir Branch:* hạ nhiệt. | |
| **Fire · Fire Seed · Fireball Spike · Flabberghasted Leech · Flitterbloom** *(+ Tentacle)* · **Flitterby** | *Fire:* nguồn nhiệt bắt buộc · *Fire Seed:* hạt nóng tự phát nhiệt (*Antidote Uncommon, Fire Protection, Dogbreath*) · *Flitterbloom:* dễ nhầm *Devil's Snare* · *Flitterby:* *Pompion*. | |
| **Flobberworm** *(Heart, Mucus, Teeth)* · **Flower Head · Flutterby Branch · Fluxweed** | *Mucus:* chất làm đặc chuẩn (*Wiggenweld, Herbicide*) · **Fluxweed:** **BẮT BUỘC hái đúng đêm Trăng Tròn** -> **`Polyjuice Potion`**. | |
| **Fly · Flying Seahorse · Foxglove · Frog** *(+ Brain)* · **Frostlight Lily of the Valley · Fwooper Feather** | *Flying Seahorse:* *Girding* · *Foxglove:* độc tim (*Pompion*) · *Frog Brain:* làm mịn vạc · *Fwooper:* cần `Silencio` định kỳ. | |
| **Giant Purple Toad Wart · Gillyweed · Ginger** | *Toad Wart:* *Dragon Tonic, Hate Potion* · **Gillyweed:** mọc mang & màng bơi **~1 giờ** (phát hiện bởi **Elladora Ketteridge** & **Beaumont Marjoribanks**, KHÔNG phải Colin Creevey!) · *Ginger:* *Wit-Sharpening, Weightless, Revive*. | |
| **Gnat Heads · Gomas Barbadensis · Goosegrass · Granian Hair · Graphorn Horn · Gravy · Griffin Claw · Grit of Alleyway · Gulf · Gurdygrass · Gurdyroot** | *Granian Hair:* *Exstimulo* cấp 1 · *Graphorn Horn:* *Antidote Uncommon, Skele-Gro, Restoration* · *Griffin Claw:* *Strengthening, Strength, Girding*. | |
| **Hellebore** *(+ Syrup)* · **Hemlock · Herbaria · Hermit Crab Shell · Hodag Horn · Honey** *(+ Honeywater)* · **Horklump Juice** | **Syrup of Hellebore:** thừa 1 giọt gây ngủ vĩnh viễn (*Draught of Peace, Volubilis, Potion No. 86*) · *Hemlock:* độc hô hấp (*Doxycide*) · *Hermit Crab:* *Dawdle, Edurus* · *Honeywater:* *Wideye, Invigoration* · *Horklump:* *Wiggenweld, Herbicide*. | |
| **Horn of Bicorn · Horned Slug · Horned Toad · Horse Hair · Horseradish · Howlet's Wing · Human Hair** | *Bicorn:* **`Polyjuice`** · *Horned Slug:* phải luộc chín, thả sống khi vạc trên lửa làm chảy vạc (*Cure for Boils*) · *Horseradish:* *Laughing, Pepperup* · **Human Hair:** thả bước cuối **`Polyjuice`** (Hermione nhầm lông mèo 1992 phải nằm **Bệnh thất Hogwarts**, KHÔNG phải St. Mungo!). | |
| **Ice Pop · Iguana Blood · Infusion of Wormwood · Jewelweed · Jobberknoll Feather** | *Infusion of Wormwood:* nền *Draught of Living Death, Invigoration* · *Jobberknoll Feather:* lông chim câm -> **`Veritaserum`**, *Memory, Forgetfulness*. | |
| **Kelp · Knarl Quill · Kneazle Hair · Knotgrass** | *Knarl Quill:* đúng **3 gai** cho *Laughing Potion* · *Kneazle:* *Rat Spleen Mixture* · *Knotgrass:* **`Polyjuice`**, *Invisibility Potion*. | |
| **Lacewing Fly · Lady's Mantle · Lard · Lavender · Leaping Toadstool · Leech** *(+ Juice)* · **Left Handed Nazle Powder** | **Lacewing Fly:** hầm nhừ **21 ngày** -> **`Polyjuice`** · *Lady's Mantle:* *Beautification* · *Lavender:* *Sleeping, Draught of Peace* · *Leaping Toadstool:* *Invisibility* `[HL]` · *Leech:* **`Polyjuice`**, *Shrinking, Maxima*. | |
| **Lethe River Water · Lichen · Lily of the Valley · Lionfish · Liquorice · Liver · Lizard's Leg · Lobalug Venom · Lovage · Ludwigia Inclinata** | *Lethe:* *Forgetfulness* · *Lichen:* *Lowdour* · *Lionfish spines:* *Herbicide, Potion No. 07* · *Lovage:* *Confusing, Befuddlement, Invigoration*. | |
| **Mackled Malaclaw Tail · Magical Insect Cocoon · Mallowsweet** *(+ Branch)* · **Mandrake** *(+ Leaf, Root)* · **Maw · Mercury** *(+ Mars alignment)* · **Milk Chocolate · Milk of Magnesia · Mimbulus Boil · Mint · Mistletoe** *(+ Berry)* · **Moly · Mongrel Fur · Moondew · Moonseed · Moonstone · Morning Dew · Mosaic Flower · Motherwort · Murtlap Tentacle · Mushroom · Myrtle** | **Mandrake:** hầm chín -> *Mandrake Restorative Draught, Memory, Pepperup*; ngậm lá 1 tháng trăng tròn -> **`Animagus`** · *Mercury:* làm hỏng *Perpetual Cloud* của Leana `[HL]` · *Mint:* khử tác dụng phụ *Euphoria* · *Mistletoe berry:* *Antidote Common* · *Moonseed:* độc chết người · *Moonstone:* *Draught of Peace, Potion No. 86* · *Murtlap:* ngâm giấm lọc -> *Murtlap Essence*. | |
```

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 03_systems/sys_potion_ingredients_n_z.md ==================== -->
---
shard_id: "sys_potion_ingredients_n_z"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Nagini", "Nettle", "Occamy", "Pearl Dust", "Porcupine", "Re'em", "Runespoor", "Salamander", "Shrivelfig", "Sopophorous", "Unicorn", "Valerian", "Venomous Tentacula", "Wiggentree", "Wormwood", "Yarrow", "Giả kim", "Alchemy", "12 công dụng máu rồng", "Hòn đá Phù thủy"]
timeline_locks:
  - "1992-06: Nicolas & Perenelle Flamel đồng ý tiêu hủy Hòn đá Phù thủy"
  - "1995-12: Nagini cắn Arthur Weasley | 1996-07: Slughorn dùng máu rồng đỏ thẫm giả hiện trường tại Budleigh Babberton"
---

# DANH MỤC NGUYÊN LIỆU ĐỘC DƯỢC (`N → Z`) · THUẬT GIẢ KIM & `12 CÔNG DỤNG MÁU RỒNG`

## I. BẢNG NGUYÊN LIỆU `N → Z` (SIÊU ĐẶC · ĐÃ SỬA LỖI GỐC)
| Nguyên liệu (`EN / VN`) | Nguồn & Đặc tính vật lý | Dược tính, Công thức dùng & Lưu ý Canon |
| :--- | :--- | :--- |
| **Nagini's Venom** | Nọc vàng nhạt cực độc ngăn đông máu hoàn toàn (*Rắn Nagini*). | Dùng: *Rudimentary Body Potion* (1994); vết cắn cần *Antidote to Nagini's Venom* + *Blood-Replenishing* liên tục (Arthur Weasley 1995). |
| **Neem Oil · Nettle** *(Tầm ma)* | *Neem:* dầu đắng sát trùng thú · *Nettle:* gai gây bỏng rát -> phơi khô nấu *Cure for Boils* (đeo găng da rồng). | |
| **Newt** *(+ Spleen)* · **Niffler's Fancy · Nutmeg · Nux Myristica** | *Newt spleen:* *Ageing Potion* · *Niffler's Fancy:* lá ánh đồng (*Potion of All Potential*) · *Nutmeg / Nux:* nhục đậu khấu (*Drowsiness*). | |
| **Occamy Egg · Octopus Powder · Onion Juice · Orange Juice** | *Occamy:* vỏ bạc nguyên chất (*Beautification, Dầu gội Lockhart*) · *Octopus:* lặn sâu · *Onion:* giải *Conjunctivitis*. | |
| **Palamino Hair · Peacock Feather · Pearl Dust** | *Pearl Dust:* bột ngọc trai tạo ánh xà cừ -> **`Amortentia`**, *Weightless Potion, Cupid Crystals, Beguiling Bubbles*. | |
| **Peppermint** *(+ Oil)* · **Petroleum Jelly · Pickled Anchovy/Slugs · Plantain · Plimpy Eye · Poison Ivy** | *Peppermint:* khử tác dụng phụ *Euphoria* (mẹo Hoàng tử Lai), *Cough, Invigoration, Memory, Calming* · *Poison Ivy:* *Baneberry Potion*. | |
| **Polypody · Pomegranate Juice · Pond Slime · Poppy Head · Powder of Vipers-Flesh** | *Polypody + Vipers-Flesh + Rue + Spirit of Myrrh + St John's-wort + Vervain + White Wine:* 7 vị thuốc của **`The Famous French Method for the Bite of a Mad Dog`** · *Poppy head:* *Dreamless Sleep*. | |
| **Porcupine Quill** *(Gai nhím)* | Sọc đen trắng cứng nhọn. | **PHẢI nhấc vạc khỏi lửa trước khi bỏ vào** (nếu không sẽ chảy tan vạc như Neville 1991!). Dùng: *Cure for Boils, Draught of Peace, Euphoria, Hair-Raising, Wideye*. |
| **Pritcher's Porritch · Ptolemy** *(lưu chú)* | *Pritcher's Porritch:* thảo mộc hiếm (*Potion of All Potential*) · *Ptolemy:* thực chất là nhà thiên văn Thẻ Sô-cô-la Nhái (ghi chú thứ cấp liệt kê nhầm sang nguyên liệu). | |
| **Puffer-fish** *(+ Eyes)* · **Puffskein Hair · Pungous Onion · Pus** | *Puffer-fish:* *Skele-Gro*, mắt -> *Swelling Solution, Wideye* · *Puffskein hair:* cạo tươi -> *Laughing Potion* · *Pungous Onion:* hành tím cực hăng (*Cure for Boils, Caxambu*). | |
| **Rat Spleen · Rat Tail · Re'em Blood** | *Rat Spleen:* *Shrinking Solution, Dragon Dung Fertiliser, Rat Spleen Mixture* · *Rat Tail:* *Hair-Raising* · *Re'em Blood:* tăng thể lực cực hạn (*Exstimulo 3 cấp*). | |
| **Rose** *(Petals, Thorn, Oil)* · **Rotten Egg · Rue · Runespoor Egg · Russian's Dragon Nails** | *Rose Petals:* 7 cánh tươi (*Beautification, Amortentia*); *Thorn:* tăng ám ảnh; *Oil:* *Bundimun Pomade* · *Rue:* *Felix Felicis* & thuốc trị chó dại Pháp · *Runespoor Egg:* *Baruffio's Brain Elixir*. | |
| **Sage · Sal Ammoniac · Salamander Blood · Salpeter · Salt · Saltpetre · Salt Water** | *Sage:* *Memory, Boil Bursting* · *Sal Ammoniac + Salpeter + Salt + Sulphur Vive + Vinegar + Urine:* nhóm luyện kim cổ *Panacea* & đạo cụ `[T4:Moste Potente]` · *Salamander Blood:* *Strengthening, Wiggenweld* · *Salt Water + Tar + White Spirit:* **`Treatment for Scale Rot`** (trị thối vảy rồng). | |
| **Sardine · Scale of Dragon · Scarab Beetle · Scurvy Grass · Shed Viper Skin · Shrake Spine** | *Scarab:* *Skele-Gro* · *Scurvy Grass:* *Befuddlement, Confusing, Invigoration* · *Viper Skin:* *Berserking Elixir* · *Shrake Spine:* *Cure for Boils* (bản Zygmunt Budge). | |
| **Shrivelfig · Silver · Silverweed · Sloth Brain** | *Shrivelfig:* sung héo Abyssinia (gọt vỏ kỹ -> *Shrinking Solution, Euphoria*) · *Silver:* bột bạc + *Dittany* cứu vết cắn Người sói, *Developing Solution* · *Sloth Brain:* *Draught of Living Death, Dragon Dung Fertiliser*. | |
| **Snake Fang · Snake Skin · Snakeweed · Sneezewort** | *Snake Fang:* giã mịn (*Cure for Boils, Wideye, Strength*) · *Sneezewort:* *Befuddlement Draught*. | |
| **Sopophorous Bean** *(+ Plant)* | Hạt đậu bạc trơn cứng; **mẹo Hoàng tử Lai:** **ép dẹp bằng mặt phẳng lưỡi dao bạc** ra nhiều nước cốt hơn cắt dao -> **`Draught of Living Death`**. | |
| **Spiders · Spirit of Myrrh · Spleenwart · Squill** *(+ Bulb)* · **St John's-wort · Staghorn** | *Spiders:* *Invisibility* cổ · *Squill bulb:* *Felix Felicis* · *St John's-wort & Myrrh:* bài thuốc Pháp trị chó dại. | |
| **Standard Ingredient · Star Grass · Starthistle · Streeler Shells · Sugarcane · Sulphur Vive** | *Standard Ingredient:* nền tảng năm 1 (*Antidote Common, Herbicide*) · *Star Grass:* *Star Grass Salve* · *Streeler Shells:* axit cực độc (*Doxycide*) · *Sugarcane:* *Cupiditas*. | |
| **Syrup of Arnica · Syrup of Hellebore · Tar · Thaumatagoria · Thunderbird Tail Feathers · Thyme** | *Thaumatagoria:* cực hiếm (*Potion of All Potential*) · *Thunderbird:* *Thunderbrew* `[HL]` · *Thyme:* *Felix Felicis*. | |
| **Tincture of Demiguise · Toad Wart Essence · Toe of Frog · Tongue of Dog · Tooth of Wolf · Tormentil · Tubeworm · Turtle Shell** | *Demiguise:* *Invisibility Potion* · *Toad Wart:* *Berserking* · *Tormentil:* cầm máu (*Doxycide* bản Budge). | |
| **Unicorn Blood · Hair · Horn** | *Blood:* **Class A cấm tuyệt đối** (cứu mạng nhưng mang lời nguyền sống nửa đời -> *Rudimentary Body Potion*; tiệm Mulpepper treo biển cấm hỏi mua!) · *Hair:* xả dưới thác nước nguồn sạch giúp giảm thời gian nấu *Potent Exstimulo* (`[WU]` Luna) · **Unicorn Horn:** **`21 Galleon / chiếc`** (Q1 Ch.5 -> *Antidote Common, Draught of Peace, Oculus, Wiggenweld*). | |
| **Valerian** *(+ Root)* · **Venomous Tentacula** *(+ Leaf)* · **Vervain** *(+ Infusion)* · **Vinegar** | *Valerian:* *Forgetfulness, Sleeping, Draught of Peace, Draught of Living Death* · **Venomous Tentacula:** lá khô giá **`21G`** (*Potion No. 07*; hạt = Class C, Mundungus bán `10G` cho Fred) · *Vervain:* *Invigoration* & thuốc Pháp. | |
| **Wartcap Powder · Wartizome · Water · White Spirit · White Wine** | *Wartcap:* bột nấm xanh rêu gây bỏng rộp tay (bẫy hộp nhà Black làm rộp tay Sirius 1995 -> *Fire Protection*) · *Water:* dung môi bắt buộc mọi vạc. | |
| **Wiggenbush** *(+ Bark)* · **Wiggentree** *(+ Bark)* | Cây bảo hộ chống Sinh vật Hắc ám (**nơi cư trú được *Bowtruckle* bảo vệ** — sửa lỗi ngược gốc!). Vỏ -> **`Wiggenweld Potion`**; cành -> **`Love Potion Antidote`**. | |
| **Witch's Ganglion · Witches' Mummy · Woodlice** *(+ Extract 63)* · **Wool of Bat · Wormwood** *(+ Essence)* · **Yarrow** `[HL]` | *Witch's Ganglion:* củ đỏ thẫm đập thình thịch ở ao hồ Viễn Đông (`Book of Potions` -> *Potion of All Potential*; ghi chú cũ gọi hạch Hag) · *Wood louse:* mồi dỗ *Bowtruckle* · *Wormwood Essence:* nền *Draught of Living Death, Euphoria, Vitamix, Healing, Oculus* · **Yarrow** *(Cỏ thi `[HL]`):* hoa trắng mọc ở Cao nguyên Scotland (*Wiggenweld*). | |

## II. CHUYÊN ĐỀ THUẬT GIẢ KIM (`ALCHEMY`) & `12 CÔNG DỤNG MÁU RỒNG`
```yaml
alchemy_and_dragons_blood:
  alchemy_essence:
    curriculum:   "Môn tự chọn Năm 6-7 Hogwarts (chỉ mở nếu đủ sĩ số); giao thoa Biến hình + Độc dược + Hóa học Muggle; nghiên cứu 4 nguyên tố (Lửa, Đất, Khí, Nước) & khai sáng tâm hồn."
    three_goals:  "(1) Biến kim loại thường thành vàng ròng (Chrysopoeia) | (2) Dung môi vạn năng (Universal Solvent) | (3) Trường sinh / Thuốc chữa bách bệnh (Elixir of Life / Panacea)."
    philosopher_stone: "Nicolas Flamel tạo thành công duy nhất trong lịch sử -> sống tới 665t (vợ Perenelle 658t); lưu tại Hầm 713 Gringotts -> 7 ải tầng 3 Hogwarts (1991-92) -> đồng ý tiêu hủy tháng 6/1992 để ngăn Voldemort."
    notable_alchemists: "Nicolas Flamel, Albus Dumbledore (Huy chương Vàng Hội nghị Giả kim Quốc tế Cairo thời trẻ), Paracelsus."

  twelve_uses_of_dragons_blood:
    attribution:  "Ghi công cho Albus Dumbledore (trên Thẻ Sô-cô-la Nhái), nhưng pháp sư Ivor Dillonsby cáo buộc mình đã tìm ra 8 công dụng trước và Dumbledore 'mượn' sổ tay!"
    confirmed_3:  "Trong 12 công dụng, chính sử chỉ nêu đích danh 3: (1) Công dụng thứ 12 = CHẤT TẨY LÒ NƯỚNG (oven cleaner) | (2) CHẤT TẨY VẾT BẨN (spot remover) | (3) THUỐC TRỊ MỤN CÓC LÒNG BÀN CHÂN (cure for verrucas)."
    field_notes:  "Hagrid đắp miếng bít-tết rồng rướm máu XANH LỤC lên mặt bầm sau khi đụng Khổng lồ (1995, OotP) | Slughorn vẩy máu rồng ĐỎ THẪM lên tường ở Budleigh Babberton giả bị Tử thần Thực tử tấn công (07/1996, HBP) — Dumbledore nếm 1 giọt nhận ra mùi vị đặc trưng ngay! (Màu xanh vs đỏ có thể khác nhau theo từng loài rồng)."
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 03_systems/sys_herbology_rules_a_f.md ==================== -->
---
shard_id: "sys_herbology_rules_a_f"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Thảo dược", "Herbology", "Nhà kính", "Greenhouse", "Shrivelfig", "Aconite", "Alihotsy", "Asphodel", "Belladonna", "Bouncing Bulb", "Bubotuber", "Chinese Chomping Cabbage", "Cowbane", "Devil's Snare", "Dirigible Plum", "Dittany", "Fanged Geranium", "Fire Seed", "Flitterbloom", "Flutterby Bush", "Fluxweed"]
timeline_locks:
  - "TK 15: Hiệu trưởng Phyllida Spore lai tạo loài nấm 'Hòn đá Phù thủy của Thảo dược'"
  - "1889 [T6:HL]: Bắp cải nhai nhà Leander Prewett ăn sạch vườn Honking Daffodils"
  - "1992-1993: Mandrake Nhà kính 3 cứu 6 nạn nhân Basilisk | 1996-01: Broderick Bode bị ám sát bằng Devil's Snare giả Flitterbloom"
  - "1998-05-02: Sprout & Neville dùng cây Nhà kính làm vũ khí sinh học bảo vệ Hogwarts"
---

# QUY CHẾ `HERBOLOGY`, 7 NHÀ KÍNH, 27 NHÀ THẢO DƯỢC & BÁCH KHOA THỰC VẬT MA THUẬT (`A → F`)

## I. QUY CHẾ NHÀ KÍNH, BÙA CHĂM CÂY, BẢO HỘ & NHÂN SỰ
```yaml
herbology_system_rules:
  6_cultivation_laws:
    1_Plant_Sentience:   "[T6:HL — Mirabel Garlick] Cây ma thuật cảm nhận rõ người trồng có yêu thương chúng không; người tiền nhiệm của Garlick ghét cây -> gặp tai nạn vào St. Mungo liên tục phải từ chức."
    2_Fertilisers:       "[Leah Lee] Chậu nhỏ thiếu chất -> bắt buộc bón Dragon dung compost (Sprout chuộng nhất), Mooncalf dung (thu TRƯỚC BÌNH MINH!), Bone meal, Rat spleen."
    3_Security_Backfire: "Cây ăn thịt (Venomous Tentacula, Chomping Cabbage, Devil's Snare) dễ bị khắc chế bởi người thạo Thảo dược & hay quậy bất trị (1889: mẹ Leander Prewett trồng Chomping Cabbages diệt Gnome -> ăn trụi luôn luống Honking Daffodils!)."
    4_Lookalike_Traps:   "Nhiều cây tử thần giống hệt cây cảnh vô hại (Flitterbloom vs Devil's Snare -> án mạng Broderick Bode 01/1996)."
    5_Hidden_Properties: "Nhiều công dụng ẩn nguy hiểm khi thử nghiệm (Elladora Ketteridge suýt chết ngạt trên cạn mới biết Gillyweed mọc mang cá)."
    6_Class_and_War:     "Học sinh được phép CHỬI THỀ THẬT TO khi cây độc đánh úp để cảnh báo bạn học! 02/05/1998: Sprout & Neville biến Nhà kính thành kho vũ khí (Mandrake, Venomous Tentacula, Devil's Snare, Snargaluff pods)."
  5_greenhouse_spells:   "Incendio | Incendio Duo | Herbivicus (+ Celescere / Rose Growth) | Diffindo | Lumos Solem [T4/T6]."
  protective_gear:       "Găng tay da rồng | Chụp tai cách âm (1990s Sprout đeo hồng xù lông; 1890s Garlick dùng BÔNG GÒN nhét tai!) | Kính bảo hộ | Dao/Kéo bạc (tránh biến chất Dittany) | Chậu đất nung & kéo tỉa secateurs."
  spores_legendary_fungus: "TK 15: Hiệu trưởng Phyllida Spore lai tạo loài nấm khuếch đại phép thuật 'vượt xa trí tưởng tượng' — Sprout gọi là 'Hòn đá Phù thủy của Thảo dược học'."
  facilities_13:         "Greenhouse 1 (Năm 1) -> Greenhouse 2 (Năm 2-3) -> Greenhouse 3 (khóa kín, cây nguy hiểm Năm 2+, mùi phân rồng & Hoa Tán Dù) -> Greenhouses 4..7 | Greenhouse tower | Outskirts Greenhouse (+ Caretaker) | Herbology Store | Hidden Herbology Corridor | Professor's office | Vegetable patch. (Khác biệt [T1] tách rời ngoài bãi cỏ vs [T4/HL] nối mái kính vào Hành lang Bùa chú)."
  awards_and_essays:     "Gold Herbology Trophy | Herbology Award | Herbology Lesson Cup | Herbology Race Cup | Botanique | 2 bài luận chuẩn: Essay on dittany and its uses & Essay on self-fertilising shrubs."
  professors_chain:      "Tiền nhiệm Garlick -> Mirabel Garlick (1890s, Hufflepuff) -> Herbert Beery (rời sang W.A.D.A.) -> Pomona Sprout (~1960s-2000s) -> Leah Lee (chuyên đề) -> Neville Longbottom (2008-2021+)."
  herbologists_27:       "Phyllida Spore (TK 15) | Elladora Ketteridge (1656-1729) | Beaumont Marjoribanks (1742-1845) | Tilden Toots ('ba ngón tay cái xanh', đài Toots, Shoots 'n' Roots, vợ Daisy Hookum; cứu cây: 6 giọt Rejuicer đỏ + 3 giọt Regerminator xanh!) | Selina Sapworthy | Winogrand | Nepali wizard (trồng cây kháng trọng lực!) | Eunon Blackwood, Sanderson Bowles, Astrid Cole, Clifford Cromwell, Marmaduke Dale, Blossom Degrasse, Miranda Goshawk, Alfred Lawley, Olgae Marinus, Fungulus Munk, Ismelda Murk, Gethsemane Prickle, Feuilles Racines, Sanjay Shanker, Yubert Thorne, Hadrian Whittle."
```

## II. BÁCH KHOA THỰC VẬT MA THUẬT (`A → F` · `20` BẢN GHI ĐỘC LẬP CHI TIẾT)
```yaml
A01_Abyssinian_Shrivelfig:
  origin: "Abyssinia (Ethiopia cổ)" | look: "Quả sung tím sẫm vỏ nhăn khô héo chứa dịch ma thuật bên trong."
  care:   "Dạy cắt tỉa (pruning) ở Thảo dược Năm 2 (05/1993). Khi nấu thuốc phải lột vỏ kỹ (Snape ép Harry lột hộ Draco năm 1993)."
  uses:   "Shrinking Solution, Elixir to Induce Euphoria."

A02_Aconite:
  aliases: "Monkshood / Wolfsbane (3 tên = CÙNG 1 LOÀI! — câu đố Snape PS8)" | look: "Cao >1m, lá xanh lục."
  hazard:  "Toàn bộ rễ, lá, hoa đều kịch độc chết người khi chạm trần/ăn sống; kit HS chỉ đóng dạng lỏng Aconite Fluid."
  care_uses: "Dạy thực hành N.E.W.T. Năm 7; lõi của Wolfsbane Potion (CẤM bỏ đường!) & Wideye Potion."

A03_Alihotsy:
  aliases: "Hyena Tree" | look: "Cây bụi lá xanh thẫm hơi nhám, mùi hăng kích thích."
  hazard:  "Ăn/dính nhựa gây cười cuồng loạn không kiểm soát -> đeo găng da rồng. Giải độc trực tiếp: mật rỉ Glumbumble."
  uses:    "Alihotsy Draught, Laughing Potion (thái nhỏ khuấy thật chậm!), Babbling Beverage, Dizziness, Invigoration, Memory."

A04_Asphodel:
  look: "Thân thảo hoa trắng–xám/tím nhạt dọc cành (Ngôn ngữ hoa Victoria: họ Lily = 'nỗi tiếc thương theo tới nấm mồ')."
  prep_uses: "Rễ rửa sạch phơi khô trong bóng tối rồi giã chày bạc -> Draught of Living Death, Memory Potion."

B01_Belladonna:
  aliases: "Deadly Nightshade" | group: "Toxic Flora" | look: "Quả mọng tròn đen bóng quyến rũ."
  hazard:  "Lá & quả cực độc (giãn đồng tử, ảo giác nặng, liệt hô hấp); kit HS chỉ có lọ Essence/Fluid of Belladonna."

B02_Bouncing_Bulb:
  look: "Củ rễ di động màu tím có túm lá xanh rậm."
  behavior: "Cực hiếu động: không giữ chặt cả 2 tay đeo găng da rồng sẽ nhảy bật đập thẳng vào mặt! (11/1994 đập trúng mặt Harry giờ Năm 4)."
  care_uses: "Dạy thay chậu (repotting) Năm 4; nguyên liệu Pompion Potion; nhắc trên đài Toots, Shoots 'n' Roots."

B03_Bubotuber:
  etym: "Latin būbō (mụn hạch) + tuber (củ)" | look: "Như con sên đen khổng lồ mập ú mọc thẳng đứng hơi ngọ ngoạy, phủ đầy nốt phồng bóng chứa MỦ VÀNG LỤC MÙI XĂNG nồng nặc (GoF13)."
  hazard: "Bắt buộc găng da rồng bóp nốt thu mủ. Mủ NGUYÊN CHẤT làm phồng rộp bỏng mụn vàng cực đau (02/1995 GoF28: độc giả Witch Weekly gửi thư bẫy làm rộp hai tay Hermione -> bà Pomfrey băng bó!)."
  uses:   "Sacharissa Tugwood phát hiện mủ PHA LOÃNG trị sạch mụn trứng cá (Tolipan Blemish Blitzer, Bruise Removal Paste)."

C01_Chinese_Chomping_Cabbage:
  look: "Bắp cải xanh mướt có hàm răng sắc nhọn, biết đớp cắn & tự lăn lao tấn công ngay cả khi đã hái."
  use_and_lore: "Vũ khí sinh học cực hiệu quả [HL 1890s]; năm 1889 mẹ Leander Prewett trồng diệt Gnome -> sạch Gnome nhưng ăn nát luôn vườn Honking Daffodils!"

C02_Cowbane:
  species: "Cicuta virosa (Toxic Flora)" | look: "Thân rỗng hoa trắng tán dù; kịch độc thần kinh/hô hấp."
  uses:    "Doxycide (cùng Hemlock) & độc chất kiểm soát."

D01_Devils_Snare:
  habitat: "Ưa BÓNG TỐI DÀY & ẨM ƯỚT — sợ ÁNH SÁNG RỰC & LỬA/NHIỆT (vè Sprout: 'deadly fun, will sulk in the sun!')."
  mech:    "Dây leo xanh sẫm siết cổ con mồi; càng vùng vẫy càng siết nhanh tới chết -> thả lỏng bất động sẽ trượt xuống (PS16: Hermione dùng Bluebell Flames [T1] vs Lumos Solem [T4])."
  log:     "01/1996 (OotP25): Tử thần Thực tử gửi nhánh cắt giả làm cây cảnh Flitterbloom tới Khoa Janus Thickey (St. Mungo) -> Lương y Miriam Strout nhầm lẫn khiến cây siết chết Broderick Bode trên giường bệnh! | 02/05/1998: Sprout & Neville thả đánh Tử thần Thực tử."

D02_Dirigible_Plum:
  look: "Quả cam nhỏ giống củ cải đỏ cam (lơ lửng ngược trên cành [T4:DH]) mọc quanh nhà Lovegood."
  lore: "Nhà Lovegood tin giúp 'tăng khả năng chấp nhận điều phi thường'; Luna đeo làm bông tai từ Năm 4–5."

D03_Dittany:
  aliases: "Burning Bush (Dictamnus albus)" | book: "One Thousand Magical Herbs and Fungi (bản in UK 1st từng in nhầm 'One Hundred')."
  uses_2:  "(1) Nhỏ 3 giọt Essence of Dittany lên vết thương hở -> bốc khói lục, da non mọc khép vết rách ngay lập tức (02/09/1997 Hermione cứu vai Ron bị Splinched DH14; chữa vết Nagini cắn tay Harry DH17) | (2) Ăn tươi trị vết thương nông; trộn Bột Bạc cầm máu vết cắn Người sói. Cắt lá bằng kéo bạc; bài luận chuẩn 'Essay on dittany and its uses'."

F01_Fanged_Geranium:
  look_behavior: "Hoa phong lữ đỏ có hàm răng nanh sắc chủ động đớp cắn người tiếp xúc."
  log: "Nằm trong bài thi thực hành O.W.L. Thảo dược của Harry (12/06/1996 — Harry bị 1 cây cắn nhẹ nhưng vẫn đạt E); Tilden Toots từng đùa trên sóng đài."

F02_Fat_Cactus_Like_Plant:
  look_mech: "Thực vật bản nháp đầu PS (họ hàng Spiky Bush): bắn gai tự vệ khi tới gần; đốt từ xa bằng Incendio."

F03_Fire_Seed_Bush:
  look_mech: "Bụi cây sinh hạt Fire Seeds nóng rực như than hồng tự phát nhiệt -> phải đợi nguội hoặc dùng phép lạnh/găng da rồng thu hoạch (Antidote Uncommon, Fire Protection, Dogbreath)."

F04_Flitterbloom:
  look_risk: "Cây cảnh có tua nhánh mềm đung đưa HOÀN TOÀN VÔ HẠI, nhưng giống hệt Devil's Snare! Học phân biệt ở Năm 4 (vụ nhầm chết Broderick Bode 01/1996; dùng Rejuicing + Regerminating cứu cây khô trên web JKR)."

F05_Flutterby_Bush:
  etym: "Flutterby = từ cổ của butterfly" | look_mech: "Bụi cây rung lẩy bẩy liên tục cả khi không gió (tỉa ở Năm 4, GoF20). 100 NĂM NỞ HOA 1 LẦN — hoa tự biến mùi dụ từng người đi qua theo mùi họ thích nhất (tương cận Amortentia!)."

F06_Fluxweed:
  symbolism: "[T2:JKR] Biểu tượng 'tính khả biến của cơ thể' (mutability of the body)."
  harvest:   "BẮT BUỘC HÁI ĐÚNG ĐÊM TRĂNG TRÒN (hái sai ngày mất sạch dược lực biến hình!) -> thành phần cốt lõi của Polyjuice Potion."

F07_Foxglove:
  species: "Dương địa hoàng (Digitalis)" | hazard: "Độc tim nếu nuốt sống; thái lát nấu bước 3 trong Pompion Potion."

F08_Frostlight_Lily_of_the_Valley:
  src: "[T6/Wiki]" | note: "Biến thể ma thuật phát sáng lạnh của hoa Linh lan (Lily of the Valley), ứng dụng trong nguyên liệu dược phẩm lạnh/ánh sáng."
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 03_systems/sys_herbology_plants_g_z.md ==================== -->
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
