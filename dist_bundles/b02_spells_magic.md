# BUNDLE: B02 (`b02_spells_magic.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B02-834BCC
# BUNDLE_TRIGGERS: bùa chú, niệm phép, phản chú, kết giới, sáng tạo bùa, đấu tay đôi, Expecto Patronum, Fidelius, Imperio, Obliviate, Protego, Sectumsempra, Stupefy, Taboo
# INCLUDED_SHARDS: 6/6 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `03_systems/sys_magic_laws_spellcraft.md` | Lý thuyết Phép thuật, Magical Theory, Adalbert Waffling, Catullus Spangle, Spell Energy, Committee on Experimental Charms, Balfour Blane, Gilbert Wimple, pháp y Thần Sáng, Appare Vestigium, tạo bùa… | I. NỀN TẢNG MAGICAL THEORY, SPELL ENERGY & LÝ THUYẾT PATRONUS \| II. KIỂM DUYỆT BÙA THỬ NGHIỆM & TAI NẠN PHÉP LỊCH SỬ \| III. PHÁP Y THẦN SÁNG (AUROR FORENSICS) & BẬC KỸ NĂNG PHÁP THUẬT (SKILL BANDS) | `~2,749` |
| [`02`](#s02) | `03_systems/sys_counter_spells_enchanting.md` | bùa chú, Accio, Aguamenti, Alohomora, Avada Kedavra, Bombarda, Confringo, Confundo, Crucio, Diffindo, Disillusionment, Expecto Patronum, Expelliarmus, Expulso, Fidelius, Fiendfyre (+2) | I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN A → F \| II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ A → F (~150 MỤC) | `~5,688` |
| [`03`](#s03) | `03_systems/sys_spells_a_f.md` | bùa chú, Accio, Aguamenti, Alohomora, Avada Kedavra, Bombarda, Confringo, Confundo, Crucio, Diffindo, Disillusionment, Expecto Patronum, Expelliarmus, Expulso, Fidelius, Fiendfyre (+2) | I. CHUYÊN KHẢO CƠ CHẾ 6 BÙA CỐT TỬ TRONG VẦN A → F \| II. BẢNG TRA CỨU ĐẦY ĐỦ BÙA CHÚ A → F (~150 MỤC) | `~5,688` |
| [`04`](#s04) | `03_systems/sys_spells_g_l.md` | Geminio, Glacius, Glisseo, Gubraithian, Harmonia Nectere Passus, Homenum Revelio, Homonculous, Horcrux, Hour-Reversal, Immobulus, Impedimenta, Imperio, Imperturbable, Impervius, Incarcerous… | PHẦN G (23 MỤC) \| PHẦN H (24 MỤC) \| PHẦN I · J · K · L (49 MỤC) | `~10,745` |
| [`05`](#s05) | `03_systems/sys_spells_m_r.md` | Meteolojinx, Mimblewimble, Mobiliarbus, Mobilicorpus, Molliare, Morsmordre, Muffliato, Nebulus, Nox, Obliviate, Obscuro, Oppugno, Oscausi, Petrificus Totalus, Piertotum Locomotor, Point Me (+12) | PHẦN M · N · O (21 MỤC) \| PHẦN P · Q · R (34 MỤC) | `~6,781` |
| [`06`](#s06) | `03_systems/sys_spells_s_z.md` | Sacrificial Protection, Salvio Hexia, Scarpin, Specialis Revelio, Scourgify, Sectumsempra, Serpensortia, Silencio, Stupefy, Taboo, Tarantallegra, Tergeo, Unbreakable Vow, Unsupported Flight, Vipera… | PHẦN S (29 MỤC) \| PHẦN T · U · V · W · X · Y · Z (27 MỤC) | `~6,748` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 03_systems/sys_magic_laws_spellcraft.md ==================== -->
---
shard_id: "sys_magic_laws_spellcraft"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Lý thuyết Phép thuật", "Magical Theory", "Adalbert Waffling", "Catullus Spangle", "Spell Energy", "Committee on Experimental Charms", "Balfour Blane", "Gilbert Wimple", "pháp y Thần Sáng", "Appare Vestigium", "tạo bùa", "phản phệ", "skill band"]
timeline_locks:
  - "1492: Sir Nicholas bị hành hình do bùa lỗi mọc răng nanh nữ quý tộc"
  - "Trước 1629: Balfour Blane lập Ủy ban Bùa chú Thử nghiệm (tiền Bộ Pháp thuật 1707)"
  - "TK 18: Catullus Spangle viết Charms of Defence and Deterrence & chuyên khảo Spell Energy"
  - "1990/1991: Pandora Lovegood tử vong khi bùa thử nghiệm phản phệ (Luna 9t)"
  - "1992: Mortlake bị Ủy ban thẩm vấn vụ chồn sương kỳ dị | 1994: Gilbert Wimple mọc sừng"
---

# LÝ THUYẾT PHÉP THUẬT, KIỂM DUYỆT THỬ NGHIỆM, PHÁP Y THẦN SÁNG & BẬC KỸ NĂNG

## I. NỀN TẢNG `MAGICAL THEORY`, `SPELL ENERGY` & LÝ THUYẾT `PATRONUS`
```yaml
magical_theory_pillars:
  adalbert_waffling: # 1899-1981 · Tác giả SGK Năm 1 'Magical Theory' · Thư từ với Dumbledore
    core_finding:    "Mọi phép thuật truyền năng lượng từ phù thủy qua đũa/ngữ âm/cử chỉ: 1 số phép phụ thuộc 'will' (ý chí tập trung), số khác phụ thuộc 'intent' (ý đồ đạo đức/cảm xúc). Là nền cho Biến hình, Bùa chú, Thảo dược & Độc dược."
    fundamental_law: "'Can thiệp vào những bí ẩn sâu thẳm nhất — nguồn cội sự sống, bản chất của cái tôi — chỉ khi đã sẵn sàng gánh chịu những hậu quả cực đoan và nguy hiểm nhất.' (Waffling không hiểu sâu Ma thuật Cổ đại [HL])."
    eleazar_fig:     "Dạy môn Lý thuyết Phép thuật tại Class 67 (Tầng 4) từ thập niên 1890s [T6:HL] (cả Hogwarts & Durmstrang đều giảng dạy)."

  catullus_spangle: # TK 18 · 'Charms of Defence and Deterrence'
    patronus_thesis: "Thần Hộ mệnh = 'bản ngã bí mật đang ngủ yên, chỉ thức tỉnh khi đối mặt cái ác phi nhân' (giải thích vì sao Patronus khác tính cách bề ngoài: rái cá nhanh nhẹn của Hermione). Phù thủy có Patronus trùng đúng con vật yêu thích thường là kẻ ám ảnh/lập dị không giấu nổi bản chất thật."
    spell_energy:    "[T6:WU] Bài viết không chính thống về phân phối năng lượng phép thuật -> tăng mạnh hiệu suất Bùa Quán trọ (Inn Charm) tại vùng tụ ma lực (perpetual veil)."

  five_casting_variables: # Tổng hợp từ Waffling, Goshawk & HP Lexicon
    1_Intent_Will:   "Tư duy, cảm xúc thật & độ quyết tâm (Patronus đòi ký ức vui thuần; Crucio đòi ác tâm thật; Imperio đòi ý chí áp đảo)."
    2_Incantation:   "Phát âm chuẩn (Latin/Pháp cổ/Hy Lạp/Aramaic). Đọc sai âm = mất tác dụng hoặc phản họa (Baruffio 'f'->'s' bị trâu rừng đè ngực)."
    3_Wand_Movement: "Quỹ đạo cổ tay chuẩn (swish & flick, chữ V của Diffindo, xoáy tròn Patronus); thao tác sai làm chệch hướng/yếu lực."
    4_Wand_Harmony:  "Độ tương thích gỗ–lõi–chủ & quyền sở hữu (đũa mượn/cướp không khuất phục = nặng tay, yếu lực; đũa gãy lõi = phản ngược)."
    5_Power_Scale:   "Khối lượng mục tiêu, độ phức tạp sinh học (Evanesco: ốc sên < chuột < mèo < cự đà) & kháng phép tự nhiên (Rồng/Khổng lồ/Troll)."
```

## II. KIỂM DUYỆT BÙA THỬ NGHIỆM & TAI NẠN PHÉP LỊCH SỬ
```yaml
experimental_charms_oversight:
  committee:       "Committee on Experimental Charms — do Balfour Blane (mất 1629) sáng lập -> CỔ HƠN Bộ Pháp thuật Anh (1707), khả năng cao từng thuộc Wizards' Council cũ."
  known_cases:
    - "1992 (CS3): Thụ lý bắt giữ thẩm vấn pháp sư Mortlake vì sở hữu 'những con chồn sương cực kỳ kỳ dị' (odd ferrets)."
    - "1994 (GF7): Thành viên Gilbert Wimple mọc cặp sừng trên đầu vì công việc thử nghiệm (vẫn giữ sừng đi xem Cúp Thế giới!)."
    - "Atmospheric Charms: Thực hiện khảo sát điều tiết bùa thời tiết vì lo ngại tác động môi trường."
    - "1996 (OotP): Phù thủy trực ngoài văn phòng Umbridge nhầm Decoy Detonator của Harry là vật thử nghiệm sổng từ Ủy ban này."
  related_offices: "Ludicrous Patents Office (Tầng 7 — đăng ký phát minh kỳ quái) | Registry of Proscribed Charmable Objects (cấm phù phép đồ Muggle hàng loạt) | Office for the Removal of Curses, Jinxes, and Hexes."

notable_spell_backfires:
  - { year: "1492", actor: "Sir Nicholas de Mimsy-Porpington", event: "Bùa lỗi làm răng nữ quý tộc mọc như ngà voi -> bị hành hình hụt (Nick Suýt Mất Đầu)." }
  - { year: "1544-07-16", actor: "Jarleth Hobart", event: "Thử Wingardium Leviosa tưởng nâng người -> cởi đồ rơi 10ft gãy 16 xương." }
  - { year: "1623", actor: "Archibald Alderton", event: "Đánh kem bánh sinh nhật bằng phép -> thổi bay cả làng Little Dropping." }
  - { year: "1970s", actor: "James Potter & Sirius Black", event: "Hex Bertram Aubrey làm đầu phình gấp đôi (bị cấm túc, HBP24)." }
  - { year: "1990/1991", actor: "Pandora Lovegood", event: "Bùa tự sáng chế phản phệ ngay trước mặt con gái 9t Luna -> tử vong." }
  - { year: "1992-1993", actor: "Ron Weasley / Gilderoy Lockhart", event: "Đũa gãy dán Spellotape -> Ron nôn sên; Lockhart tự xóa sạch trí nhớ vĩnh viễn." }
```

## III. PHÁP Y THẦN SÁNG (`AUROR FORENSICS`) & BẬC KỸ NĂNG PHÁP THUẬT (`SKILL BANDS`)
| Công cụ Pháp y | Cơ chế Dò vết & Giới hạn Cứng |
| :--- | :--- |
| **`Prior Incantato`** | Ép đũa phép mục tiêu phun bóng khói xám câu chú **cuối cùng** vừa niệm (`Deletrius` xóa ảnh bóng). |
| **`Appare Vestigium`** `[T3:FB2]` | Xoáy bụi ánh vàng hiện dấu vết hoạt động phép thuật & di chuyển gần đây (`CG48`, Newt dò tìm Tina ở Paris 1927). |
| **`Residual Aura` Reading** | Phù thủy đỉnh cao (Dumbledore trong hang đá 1997) tự cảm nhận được dấu vết ma lực cổ đã từng yểm lên đá/cửa. |
| **`Specialis Revelio`** *(`Scarpin's`)* | Bóc tách bùa yểm ẩn trên sách/đồ vật & định danh độc chất pha trộn. |
| **`Homenum Revelio` / `Revelio`** | Dò người sống ẩn (bỏ qua Gia tinh/Yêu tinh; 0 báo tên/số lượng) & bóc mặt nạ Biến hình người. |
| **`The Trace` (`<17t`)** | Chỉ báo *tọa độ + loại bùa* — **không phân biệt AI niệm** (*Who vs Where*!). |
| **`Dark Detectors` (`7` loại)** | *Sneakoscope, Secrecy Sensor, Probity Probe, Foe-Glass, Stealth Sensoring, Thief's Downfall, Wand Analyzer* (xem `sys_dark_arts_and_detectors.md`). |

```yaml
skill_bands_and_costs: # Khung trọng tài thực lực cho RP_ENGINE v9.5_CORE
  Band_Y1_Y2_Novice:    "Lumos, Nox, Alohomora, Wingardium Leviosa, Reparo, Incendio, Diffindo cơ bản, Rictusempra, Expelliarmus sơ cấp. Hụt hơi/lệch quỹ đạo khi gặp áp lực; ép bùa Y4+ -> xịt tia khói, mất sức hoặc phản phệ nhẹ."
  Band_Y3_Y4_Junior:    "Immobulus, Riddikulus, Impedimenta, Accio, Depulso, Conjunctivitis cơ bản, Ferula, Point Me. Bắt đầu đối phó sinh vật XXX; khó đa mục tiêu."
  Band_Y5_OWL_Capable:  "Evanesco, Silencio, Stupefy, Protego cơ bản, Reducto, Incarcerous, Confundo, Scourgify; thiểu số xuất sắc gọi được Patronus (D.A.)."
  Band_Y6_Y7_NEWT:      "Không lời (Nonverbal), Aguamenti, Human Transfiguration, Conjuration, Aparition 3D (17+), Appare Vestigium, Episkey, Tergeo, Muffliato, Langlock. Đủ nền tự vệ trước Tử thần Thực tử thường."
  Band_Auror_Master:    "Bậc thầy đấu tay đôi không lời, Legilimency/Occlumency, Patronus gửi tin nhắn, Fidelius, Protego Horribilis, bùa diện rộng, sáng chế bùa mới. Hậu quả ép phép không đũa vượt tầm: choáng, chảy máu mũi/run tay, mất kiểm soát bùa."
  Band_Legend_Apex:     "Dumbledore, Grindelwald, Voldemort, Snape (một số mảng): Disillusionment tàng hình 100％, Unsupported Flight, Gubraithian Fire, Firestorm, Protego Diabolica, Ma thuật Cổ đại [HL]."
```

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 03_systems/sys_counter_spells_enchanting.md ==================== -->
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
<!-- ==================== [03] SOURCE: 03_systems/sys_spells_a_f.md ==================== -->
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

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 03_systems/sys_spells_g_l.md ==================== -->
---
shard_id: "sys_spells_g_l"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Geminio", "Glacius", "Glisseo", "Gubraithian", "Harmonia Nectere Passus", "Homenum Revelio", "Homonculous", "Horcrux", "Hour-Reversal", "Immobulus", "Impedimenta", "Imperio", "Imperturbable", "Impervius", "Incarcerous", "Incendio", "Inflatus", "Langlock", "Legilimens", "Levicorpus", "Liberacorpus", "Levioso", "Locomotor", "Lumos"]
timeline_locks:
  - "1635: Gormlaith Gaunt dùng lời nguyền định danh & Xà ngữ khóa ngủ đũa Slytherin"
  - "1717: Cấm tuyệt đối Imperio (án chung thân Azkaban)"
  - "1772: Levina Monkstanley phát minh Lumos | 1875: Gripping Charm trên Quaffle | 1929: Horton-Keitch Braking Charm"
  - "c.1956-1967 -> 1998-05-02: Lời nguyền vĩnh cửu của Voldemort lên chức Giáo sư DADA"
  - "1970s: Severus Snape sáng tạo Langlock, Levicorpus & Liberacorpus"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `G · H · I · J · K · L` (`96 MỤC RIÊNG BIỆT`)

## PHẦN G (`23 MỤC`)
```yaml
G01_Grindelwald_Lightning:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Trắng xanh / Lam chói" | src: "[T3:FB1]"
  mech: "Phóng chuỗi tia sét điện gây giật cơ & đau đớn tra tấn cực độ."
  log:  "12/1926 (NY): Grindelwald (lốt Graves) tra khảo Newt Scamander dưới hầm MACUSA."

G02_Grindelwald_Ripple:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Đen–xanh" | src: "[T3:FB1]"
  mech: "Sóng xung kích xé dọc mặt đất/đồ vật, hất tung chướng ngại & quật văng nạn nhân lên không."
  log:  "12/1926: Grindelwald dùng đánh ngã Newt tại ga tàu điện ngầm bỏ hoang NY."

G03_Grindelwald_WaterFilling:
  type: "Conjuration" | inc: "(Unnamed)" | src: "[T3:FB2]"
  mech: "Chạm đũa vào nguồn nước (dòng sông bên dưới) -> bơm ngập nước khoang kín trong tích tắc."
  log:  "1927: Grindelwald dùng khi đào tẩu khỏi xe bay áp giải MACUSA trên sông Hudson."

G04_Grindelwald_Whip:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Dải sáng dài" | src: "[T3:FB3]"
  mech: "Quất dải ma lực như roi khổng lồ từ trên cao xuống mặt đất gây chấn động lớn."
  log:  "1932 (Bhutan): Grindelwald đấu tay đôi với Albus Dumbledore."

G05_Geminio:
  name: "Doubling Charm / Gemino Curse" | type: "Charm / Curse" | pron: "jeh-MIH-nee-oh" | etym: "Latin gemino (nhân đôi)" | src: "[T1:DH + T2:BoS/BoP]"
  mech: "(1) Bản đơn: tạo 1 bản sao y hệt về hình dáng. (2) Bản Lời nguyền (Gemino Curse): vật bị chạm lập tức đẻ vô hạn bản sao để chôn vùi/nghiền chết kẻ trộm — CÁC BẢN SAO CŨNG TIẾP TỤC NHÂN ĐÔI KHI CHẠM!"
  limits: "Bản sao vô giá trị (Griphook xác nhận), tồn tại vài giờ rồi nhanh chóng xỉn/hỏng; KHÔNG sao chép ma lực gốc (Horcrux/Đá Phù thủy) và không nhân đôi sinh vật sống."
  log:  "09/1997 (DH13): Hermione nhân đôi Mề đay Slytherin giả để đeo lại lên cổ Umbridge | 01/05/1998 (DH26): Hầm Lestrange (Gringotts) ghép Gemino Curse + Flagrante Curse."

G06_Ghostly_Head:
  type: "Dark Charm" | inc: "(Unnamed)" | src: "[T6:Game]"
  mech: "Triệu cái đầu ma quái phát sáng lao tới mục tiêu gây hoảng loạn tinh thần."

G07_Lockhart_Face_Projection:
  type: "Charm" | inc: "(Unnamed)" | src: "[T2:JKR/PM]"
  mech: "Chiếu hình khuôn mặt tự phát sáng khổng lồ của người niệm lên bầu trời đêm (mô phỏng cơ chế thị giác của Morsmordre)."
  log:  "Gilderoy Lockhart tự sáng chế thời học Ravenclaw, bắn lên trời phía trên Sân Quidditch Hogwarts."

G08_Glacius:
  name: "Freezing Spell (+ Duo / Tria / Maxima)" | type: "Charm (Ice)" | pron: "GLAY-see-us (DOO-oh / TREE-ah / MAX-ih-mah)" | etym: "Latin glacies (băng)" | light: "Xanh băng sáng" | move: "Vẽ tam giác sắc / vẩy chéo" | src: "[T6:HL/HM/Games]"
  mech: "Phóng hàn khí tạo BĂNG VẬT LÝ thật: đóng băng mặt nước thành cầu đi qua, dập lửa (Salamander), bọc khối băng giòn quanh mục tiêu (trong HL đòn đánh tiếp gây vỡ sát thương cực mạnh). 4 bậc tăng dần diện tích & độ dày: Cơ bản -> Duo -> Tria -> Maxima."
  diff: "KHÁC (Freezing Charm) [T1] tắt báo động Muggle & Immobulus [T4] bất động hóa không tạo băng lạnh."

G09_Glass_to_Jelly:
  type: "Transfiguration" | inc: "(Unnamed)" | src: "[T3:FB1]"
  mech: "Biến tấm kính cứng thành lớp thạch dẻo dính tạm thời để thò tay/bẫy thú mà không vỡ kính."
  log:  "12/1926 (NY): Newt dùng lên tủ kính tiệm kim hoàn vây bắt Niffler."

G10_Glass_to_Sand:
  type: "Transfiguration (Defensive)" | inc: "(Unnamed)" | src: "[T1:OotP36]"
  mech: "Dựng màng khiên chuyển hóa toàn bộ bão mảnh thủy tinh lao qua thành cát mịn vô hại."
  log:  "20/06/1996 (Atrium Bộ Pháp thuật): Dumbledore bảo vệ Harry khỏi đòn kính vỡ của Voldemort."

G11_Glass_Shard_Levitation:
  type: "Spell (Combat)" | inc: "(Unnamed)" | src: "[T4:OotP Film]"
  mech: "Đập vỡ kính quanh phòng rồi hút lơ lửng phóng hàng ngàn mảnh kính như mưa dao (Voldemort vs Dumbledore)."

G12_Glisseo:
  name: "Sliding Spell" | type: "Charm" | pron: "GLISS-ee-oh" | etym: "Pháp glisser (trượt)" | src: "[T1:DH32]"
  mech: "Làm phẳng toàn bộ bậc thang đá thành cầu trượt dốc trơn (cùng nguyên lý nền bẫy cầu thang phòng nữ Gryffindor)."
  log:  "02/05/1998: Hermione hất trượt 2 Tử thần Thực tử đuổi theo rồi ghép Duro biến tấm thảm thành tường đá."

G13_Gnomes_to_Lawn_Gnomes: { type: "Transfiguration", src: "[T6:Game]", mech: "Biến Ma lùm vườn (Gnome) sống thành tượng chú lùn gốm trang trí." }
G14_Gobstone_Transforms:   { type: "Transfiguration", src: "[T6:HM]", mech: "Gobstone to Butterfly (thành bướm) & Gobstone to Skunk (thành chồn hôi — dễ gây mùi trong lớp)." }
G15_Goldfinch_to_Snitch:   { type: "Transfiguration", src: "[T6:HM]", mech: "Biến chim sẻ vàng thành trái Snitch Vàng (O.W.L. Năm 5)." }
G16_GuineaFowl_to_Pig:     { type: "Cross-Species Transfiguration", src: "[T1:GoF]", mech: "Biến gà sao thành chuột lang (giáo trình Biến hình Năm 4)." }
G17_Golden_Flame_Jinx:     { type: "Spell / Jinx", src: "[T1/T6]", mech: "Golden Flame (vầng quang/lửa vàng bảo hộ) & Golden Jinx (tia sáng vàng gây choáng nhẹ)." }
G18_Golemus_Mobilia:       { type: "Transfiguration", src: "[T6:HM]", etym: "golem + mobilia", mech: "Không công bố chi tiết; xuất hiện trên đề thi N.E.W.T. 1990-91." }

G19_Gormlaith_Gaunt_Curse:
  type: "Dark Curse (Name-Targeted)" | inc: "(Unnamed)" | src: "[T2:JKR Ilvermorny]"
  mech: "Lời nguyền định danh theo TÊN THẬT ép nạn nhân chìm vào giấc ngủ mê nguyền rủa kéo dài. Năm 1635, Gormlaith Gaunt phóng lên nhà Isolt Sayre & James Steward, đồng thời buông 1 từ Xà ngữ làm cây đũa gỗ Rắn của Slytherin lập tức 'ngủ đông' vô hiệu hóa."

G20_Granum_Dale_Curse:
  type: "Curse / Transfiguration" | inc: "(Unnamed)" | src: "[T6:HL]"
  mech: "Biến đôi chân kẻ xâm phạm thành 2 củ dền tím (yểm lên Lăng mộ gia tộc Dale ngăn hậu duệ vào)."

G21_Green_Sparks_and_Special:
  Green_Sparks:       "Tia sáng xanh lục báo tín hiệu (gần chắc là Verdimillious); 1992 (PS15) Hagrid quy định mật hiệu tìm thấy Kỳ lân bị thương trong Rừng Cấm."
  Green_Special_Jinx: "[T6:Game] Sét xanh lục sát thương cao hơn chú thường (khác Avada Kedavra)."

G22_Gripping_Charm_and_Growth:
  Gripping_Charm: "[T1:QA] Phát minh năm 1875, yểm lên trái Quaffle giúp Truy thủ ôm chắc bóng da trơn bằng 1 tay trần (thay thế dây da/lỗ xỏ ngón xưa)."
  Growth_Charm:   "[T1:OotP] Tăng kích thước mục tiêu (thi thực hành O.W.L. Bùa chú 1996; nhẹ hơn Engorgio). (Greenhouse Charm = Celescere, đã ở vần C)."

G23_Gubraithian_Fire:
  type: "Charm (Ancient Enchantment)" | inc: "(Unnamed)" | etym: "Gael Scotland 'gu bràth' (mãi mãi)" | src: "[T1:OotP20]"
  mech: "Lửa vĩnh cửu không bao giờ tắt, không cần nhiên liệu, cháy rực ngay cả khi NHÚNG THẲNG XUỐNG HỒ NƯỚC LẠNH. Cực kỳ khó (chỉ thấy Dumbledore thi triển)."
  diff: "KHÁC Fiendfyre: Gubraithian thuần khiết, cháy êm vĩnh cửu, kiểm soát 100％, không săn mồi."
  log:  "Hè 1995: Dumbledore ếm lên cành cây cho Hagrid & Olympe Maxime tặng Gurg Karkus của tộc Người Khổng lồ."

G24_Gusts_and_Gytrash:
  Gusts:            "[T6:Game] Phép gió giật đẩy lệch/xô ngã mục tiêu."
  Gytrash_Conjure:  "[T6:Game] Triệu chó ma Gytrash phát sáng xanh lục lao vào tấn công."
```

## PHẦN H (`24 MỤC`)
```yaml
H01_Hair_Spells:
  Hair_Loss_Curse:      "Cross-ref: Calvorio (vần C)."
  Hair_Regrowing:       "[T1/T6] Phục hồi tóc rụng/cạo trọc (thay Hair-Regrowth Potion)."
  Hair_Thickening:      "[T1:OotP] Làm tóc/lông mày mọc rậm che kín mắt (1995-96: Miles Bletchley bắn Alicia Spinnet nhưng Snape bao che bảo cô tự làm hỏng bùa!)."
  Hair_to_Broccoli:     "[T6] Biến tóc thành nhánh súp lơ xanh."

H02_Handcuff_Conjuring: { type: "Conjuration", src: "[T1/T6]", mech: "Triệu cặp còng tay kim loại khóa chặt cổ tay (khác Arrest Spell [FB1] & Fulgari dây sáng)." }
H03_Hardenus:           { type: "Transfiguration", src: "[T6:HM]", mech: "Đề thi N.E.W.T. 1990-91 (khác Duro thuộc nhóm Charm)." }

H04_Harmonia_Nectere_Passus:
  type: "Charm (Spatial Link)" | pron: "har-MOH-nee-ah NECK-teh-ray PASS-us" | etym: "Latin harmonia+nectere+passus" | src: "[T1:HBP (không câu chú) + T4:HBP Film (câu chú)]"
  mech: "Sửa & đồng bộ cặp Tủ Biến Mất (Vanishing Cabinets) -> dịch chuyển xuyên qua mọi kết giới chống Độn thổ & bảo vệ lâu đài."
  risk: "Tủ chưa sửa xong nhốt vật sống lơ lửng giữa hai không gian (Graham Montague 1996 phải cưỡng ép Độn thổ ra bồn cầu tầng 4 suýt chết; chim thử nghiệm bị chết)."
  log:  "1996-97: Draco Malfoy sửa gần trọn 1 năm học nối Borgin & Burkes <-> Phòng Yêu Cầu, đưa Tử thần Thực tử vào Hogwarts đêm 30/06/1997."

H05_Head_Growing_Curse: { type: "Curse (Egyptian)", src: "[T1:PoA]", mech: "Khiến kẻ trộm lăng mộ cổ Ai Cập mọc thêm đầu thứ 2 (thường gây tử vong; xương Muggle nhiều đầu Ron kể hè 1993)." }
H06_Head_Shrink:        { ref: "Redactum Skullus (vần R — phản chú của Engorgio Skullus)." }
H07_Herbifors:          { type: "Transfiguration", pron: "HERB-ih-fors", src: "[T6:Game]", mech: "Làm hoa tươi mọc bung từ đầu/cơ thể mục tiêu (trêu đùa; bán ở Wiseacre's Hẻm Xéo)." }

H08_Herbivicus:
  variants: "Herbivicus / Herbivicus Duo" | type: "Charm (Herbology)" | pron: "her-BIV-ih-kus" | etym: "Latin herba+vivus" | src: "[T6:HM/HL + T2]"
  mech: "Thúc cây cối/thảo dược lớn nhanh tới độ trưởng thành (dạy ở Thảo dược học Sprout; nền tạo Celescere cùng Gemino). Duo mạnh & diện rộng hơn."

H09_Hex_Counters:       { type: "Defensive", src: "[T1/T6]", mech: "Hex-Deflection (làm lệch Hex bay tới), Hex-Breaker & Hex Zapper (phá cấu trúc bùa ác)." }
H10_Herstrifors:        { type: "Transfiguration", src: "[T6:HM]", mech: "Đề thi N.E.W.T. 1990-91." }

H11_Hive_Conjuring:
  type: "Dark Charm" | inc: "(Unnamed)" | src: "[T1:HBP10]"
  mech: "Làm toàn bộ khuôn mặt nạn nhân nổi chi chít mề đay/phỏng đỏ đau rát dữ dội."
  log:  "1920s (Little Hangleton): Morfin Gaunt bắn Tom Riddle Sr. khi lão cười nhạo Merope (ký ức Bob Ogden)."

H12_Homenum_Revelio:
  name: "Human-Presence-Revealing Spell" | type: "Charm (Detection)" | pron: "HOM-eh-num reh-VEH-lee-oh" | etym: "Latin homo / Bồ Đào Nha homem + revelare" | light: "KHÔNG phát tia sáng!" | src: "[T1:DH + T2:JKR]"
  mech: "Dò sự hiện diện của CON NGƯỜI trong vùng (nhánh của Revelio). Nạn nhân cảm thấy ớn lạnh 'như có thứ gì sà thấp xuống nhúng chìm mình vào bóng tối của nó'."
  limits_3: "(1) CHỈ dò CON NGƯỜI (xuyên tường, Disillusionment & CẢ Áo Tàng hình Bảo bối — JKR xác nhận Dumbledore dùng KHÔNG LỜI phát hiện Harry ở Q1 & Q2!) — BỎ QUA Gia tinh, Yêu tinh & thú | (2) KHÔNG báo danh tính hay số lượng chính xác (Travers ở nhà Lovegood 30/12/1997 chỉ biết 'có ai đó trên lầu', không biết có 3 người!) | (3) Bị chặn ngoài tầm quét hoặc ngoài Fidelius."
  log:  "08/1997: Hermione kiểm tra Grimmauld Place | 30/12/1997: Travers vạch mặt Xenophilius Lovegood."

H13_Homing_Spell:       { type: "Dark Charm", src: "[T6:Game]", mech: "Cầu sáng vận tốc cố định tự truy đuổi mục tiêu, phát nổ khi chạm đích hoặc cột chắn." }

H14_Homonculous_Charm:
  type: "Charm (Ancient Tracking)" | inc: "(Unnamed)" | etym: "Latin homunculus (người tí hon)" | src: "[T2:JKR/PM]"
  mech: "Lõi vận hành của BẢN ĐỒ ĐẠO TẶC (kết hợp phép phản gián chửi riêng Snape): theo dõi thời gian thực mọi con người & bóng ma trong phạm vi. MIỄN NHIỄM hoàn toàn với Áo Tàng hình Bảo bối, Đa Quả Dịch (Polyjuice) & Hóa thú sư (Animagus) — luôn hiện TÊN KHAI SINH THẬT ('Peter Pettigrew' lốt Scabbers; 'Bartemius Crouch' lốt Moody!)."

H15_Homorphus_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:CoS]"
  mech: "Ép Người sói đang biến hình tạm thời quay lại dạng người (KHÔNG chữa khỏi Lycanthropy vĩnh viễn!)."
  log:  "Lockhart khoác lác trong 'Wanderings with Werewolves' đã dùng ở Wagga Wagga (thực chất dùng Obliviate cướp công phù thủy khác)."

H16_Horcrux_Making_Spell:
  type: "Forbidden Dark Ritual" | inc: "(JKR giữ bí mật vĩnh viễn)" | src: "[T1:HBP/DH + T2]"
  mech: "Giết người có chủ đích xé rách linh hồn -> nghi lễ cấm phong ấn mảnh hồn vào vật chứa (hoặc sinh vật sống). Tạo nhiều lần khiến thể xác mất nhân tính."
  destroy: "Miễn nhiễm mọi bùa nổ/cắt thường. CHỈ phá hủy bằng tổn thương vượt khả năng tự phục hồi: Nọc Basilisk (hoặc Gươm Gryffindor thấm nọc), Lửa Quỷ Fiendfyre, hoặc Avada Kedavra (nếu vật chứa là sinh vật sống như mảnh hồn trong Harry). Cách hàn gắn duy nhất: hối hận chân thành tột cùng (đau đủ giết kẻ phạm tội)."

H17_Horn_Spells:
  Horn_Growing:    "[T6:Game] Mọc sừng trên đầu."
  Horn_Tongue_Hex: "[T1:GoF20] Biến lưỡi thành sừng nhọn (sách Basic Hexes for the Busy and Vexed; Harry gạch bỏ khi tìm cách đấu Rồng Đuôi Gai)."

H18_Horton_Keitch_Braking:
  type: "Charm (Broomstick)" | inc: "(Unnamed)" | creator: "Basil Horton & Randolph Keitch (1929 — hãng Comet)" | src: "[T1:QA9]"
  mech: "Bùa phanh hãm tốc chính xác trên cán chổi (mở màn ở Comet 140; năm 1993 Firebolt nâng cấp thành 'unbreakable Braking Charm')."

H19_Hot_Air_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:OotP/HBP]"
  mech: "Phóng luồng khí nóng khô làm khô quần áo ướt tức thì & làm tan tuyết (Hermione 11/1995; Dumbledore làm khô áo mình & Harry sau khi ra khỏi hang biển 30/06/1997)."

H20_Hour_Reversal_Charm:
  type: "Charm (Time Magic)" | inc: "(Unnamed)" | src: "[T1:PoA + T2:Saul Croaker]"
  mech: "Cực bất ổn, đóng kín trong đồng hồ cát Time-Turner (1 vòng = lùi 1 giờ). Giới hạn an toàn ~5 GIỜ (vượt quá gây thảm họa như Eloise Mintumble 1899). Toàn bộ kho Bộ vỡ 20/06/1996. (Lưu ý: năm 2020 [T3:Q8] có 2 True Time-Turners riêng biệt tại sys_time_travel_dual_rules.md)."

H21_Hover_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:CoS2]"
  mech: "Nâng vật lơ lửng tại chỗ ngắn hạn (nhẹ hơn Wingardium Leviosa). 31/07/1992: Dobby nâng bánh kem tím của dì Petunia rơi vỡ tại Số 4 Privet Drive -> The Trace quy tội nhầm cho Harry."

H22_Hurling_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T1:PoA13]"
  mech: "Làm cán chổi rung lắc dữ dội cố hất tung người cưỡi (họ hàng Broom Jinx nhưng không ghi rõ cần giao tiếp mắt). Flitwick & Bà Hooch giữ Firebolt kiểm tra bùa này cuối 1993."

H23_Hystrifors:         { type: "Transfiguration", pron: "HISS-tree-fors", src: "[T6/T1:GoF]", mech: "Biến nhím thành gối cắm kim (làm lỗi gối vẫn co rúm khi giơ kim tới gần!)." }
H24_Human_Transfig:     { type: "Human Transfiguration (N.E.W.T.)", src: "[T1:GoF/HBP]", mech: "Human to Armchair (Horace Slughorn tự biến thành ghế bành trốn Tử thần Thực tử 07/1996) | Human to Ferret (Crouch Jr. biến Draco thành chồn sương 1994 -> McGonagall giải bằng Ferret to Human)." }
```

## PHẦN I · J · K · L (`49 MỤC`)
```yaml
I01_Ice_Jinx:           { type: "Jinx", src: "[T6:Game]", mech: "Phủ băng châm chích/trơn trượt nhẹ (nhẹ hơn Glacius)." }
I02_Illegal_Growth_Hex: { type: "Hex", src: "[T6]", mech: "Ép bộ phận/vật phình to méo mó bất hợp pháp." }
I03_Illegibilus:        { type: "Charm", pron: "ih-ledj-ih-BULL-is", src: "[T6:HM]", mech: "Làm chữ viết tay/in trên giấy da ngoằn ngoèo không đọc được (giải bằng Aparecium/Finite)." }
I04_Illusion_Charm:     { type: "Charm", src: "[T6]", mech: "Tạo ảo ảnh đánh lừa thị giác (khác Disillusionment & Bedazzling Hex)." }

I05_Immobulus:
  name: "Freezing Charm" | type: "Charm (Defensive)" | pron: "ih-MOH-byoo-lus" | etym: "Latin immobilis" | light: "Xanh lam lóa" | src: "[T1:CoS + T4:CoS/PoA Film]"
  mech: "Bất động hóa sinh vật sống tại chỗ (vẫn tỉnh táo & lơ lửng giữa không trung nếu đang bay)."
  diff_book_film: "[HP Lexicon] Trong Sách gốc CoS, Hermione dùng Freezing Charm dừng CHỈ VÀI CON Cornish Pixies (KHÔNG dừng sạch cả phòng như bản phim CoS/f!). Bản phim PoA Lupin cũng dùng khóa Cây Liễu Roi."

I06_Impedimenta:
  name: "Impediment Jinx" | type: "Jinx (Mỹ GoF từng ghi Curse; FB gọi Hex)" | pron: "im-ped-ih-MEN-tah" | etym: "Latin impedimentum" | light: "Xanh lam / Ngọc lam / Vô sắc" | src: "[T1:GoF/OotP/HBP/DH]"
  mech: "Làm chậm, khựng cứng, vấp ngã, trói tạm hoặc đẩy bật bất kỳ người/quái/vật nào đang lao tới trong ~10s–vài chục giây rồi tự hết. Giải nhanh: Finite."
  log:  "1995 (GoF31): Harry làm chậm Skrewt & bắn Viktor Krum | 1995-96: D.A. luyện chủ lực, dùng tại Sở Bí Mật | 1996-97: Slughorn dạy Năm 6; Harry dùng cản Inferi & Amycus Carrow."

I07_Imperio:
  name: "Imperius Curse" | type: "Unforgivable Curse (Án chung thân Azkaban từ 1717)" | pron: "im-PEER-ee-oh" | etym: "Latin imperare (ra lệnh)" | light: "Không tia màu cố định [T1] / Sương xanh bạc [T4]" | src: "[T1:GoF/OotP/HBP/DH]"
  sensation: "KHÔNG đau đớn — tạo trạng thái hạnh phúc trống rỗng, nhẹ bẫng tuyệt diệu quét sạch âu lo, chỉ còn giọng nói ngọt ngào uy lực ra lệnh trong đầu."
  rules_3: "(1) Kháng cự bằng Ý CHÍ CỰC MẠNH + tập luyện (Harry, Dumbledore, Crouch Sr., Crouch Jr. về sau) | (2) Bị khống chế lâu gây rối loạn tinh thần/lú lẫn (Barty Crouch Sr. 1994-95); rất khó kiểm chứng sau chiến tranh (Lucius Malfoy khai gian thoát tù 1981!) | (3) Khác Crucio, vẫn thi triển được không cần ác tâm tột độ trong tình thế sinh tử (Harry niệm lên Bogrod & Travers 01/05/1998; McGonagall niệm lên Amycus Carrow 02/05/1998)."
  rp_law:  "TUYỆT ĐỐI tuân thủ NO_PUPPET_WILL khi NPC bắn vào User: chỉ tả cảm giác nhẹ bẫng & mệnh lệnh vọng đầu, User toàn quyền kháng cự!"

I08_Imperturbable_Charm:
  type: "Charm (Protective)" | inc: "(Unnamed)" | src: "[T1:OotP4]"
  mech: "Màng chắn vô hình phủ cửa/tường: (1) Cách âm 100％; (2) Đẩy bật nảy ra xa mọi đồ vật chạm gần (chặn Tai Nối Dài & Bom phân). Mẹo kiểm tra của Tonks: ném Bom phân vào cửa — nếu văng lệch không chạm gỗ = đã ếm bùa!"
  log:  "Hè 1995: Molly Weasley ếm cửa bếp số 12 Grimmauld Place."

I09_Impervius:
  type: "Charm" | pron: "im-PUR-vee-us" | etym: "Latin impervius (không thể xuyên qua)" | src: "[T1:PoA/DH]"
  mech: "Đẩy bật nước, sương mù, hơi ẩm & đỡ tạm chất lỏng/nhiệt nhẹ."
  log:  "11/1993: Hermione ếm kính Harry trận gặp Hufflepuff | 09/1997: Ron ếm phòng Yaxley | 01/05/1998: Hermione ếm bảo vệ tạm khỏi cơn mưa vàng bỏng Hầm Lestrange."

I10_Inanimatus_Conjurus: { type: "Transfiguration", pron: "in-an-ih-MAH-tus CON-jur-us", src: "[T1:OotP + T6:HM]", mech: "Cải tạo bố cục vật vô tri trong phòng (bài luận khó McGonagall giao Năm 5 ngày 06/09/1995)." }
I11_Incacerata:          { type: "Conjuration", src: "[T6:Game cũ]", mech: "Biến thể tên cũ của Incarcerous." }

I12_Incarcerous:
  name: "Incarcerous Spell / Binding Jinx" | type: "Conjuration" | pron: "in-KAR-ser-us" | etym: "Anh incarcerate / Latin in carcerem" | src: "[T1:PS/PoA/OotP/HBP/DH]"
  mech: "Triệu dây thừng dày/mảnh từ không trung quấn trói chặt toàn thân (bậc thầy niệm không đũa/không lời còn bịt luôn miệng!). Phản chú: Diffindo, Emancipare, Finite."
  log:  "1992: Quirrell búng tay không đũa trói & bịt miệng Harry | 1994: Snape trói Lupin, Lupin/Sirius trói Pettigrew | 1996: Umbridge trói cổ Nhân mã Magorian | 1997: Harry bắn Inferi & Snape; Dolohov dùng không lời trói Ron bằng dây đen bóng ở Tottenham Court Road."

I13_Incarcifors: { type: "Transfiguration", src: "[T6:Game]", mech: "Biến vật thể bên cạnh thành lồng giam nhốt sinh vật/đối thủ." }

I14_Incendio:
  name: "Fire-Making Spell (+ Duo / Tria)" | type: "Charm, Conjuration" | pron: "in-SEN-dee-oh" | etym: "Latin incendium" | light: "Lửa đỏ cam (Tria: lửa xanh lam)" | src: "[T1:PS/CoS/GoF/HBP + T6]"
  mech: "Phóng tia lửa đốt cháy vật dễ cháy, nhóm lò, khắc chế Devil's Snare & Inferi (không phá nổi Horcrux!). Duo phóng cột lửa mạnh hơn; Tria tạo lửa xanh lam lan nhiều mục tiêu [HM]."
  counter: "Aguamenti, Glacius, (Extinguishing Spell)."
  log:  "31/07/1991: Hagrid dùng không lời từ chiếc ô hồng nhóm lửa túp lều biển | 01/09/1992: McGonagall dùng không lời nhóm lò văn phòng Snape | 08/1994: Arthur nhóm lò nhà Dursley | 30/06/1997: Thorfinn Rowle đốt rụi chòi Hagrid."

I15_Inflamare_Inflatus:
  Inflamare: "[T6:Game] Bắn cầu lửa nhỏ châm cháy từ xa."
  Inflatus:  "[T1:PoA + T6:Game] pron: in-FLAY-tus | Thổi phồng cơ thể như bóng bay trôi lên trần (ma thuật bột phát Harry thổi cô Marge 08/1993 -> Đội Đảo ngược phải chích xì hơi!). Khác Swelling Solution chỉ sưng cục bộ."

I16_Informous:           { type: "Charm", pron: "in-FOR-m-es", src: "[T6:Game]", mech: "Quét sinh vật ghi chép tự động vào sổ tay Folio Bruti." }
I17_Insect_Hex:          { type: "Hex", src: "[T6:Game]", mech: "Tấn công/gây hiệu ứng côn trùng nhẹ (khác Entomorphis biến trọn thành côn trùng)." }
I18_Instant_Scalping:    { type: "Hex", inc: "(Unnamed)", src: "[T1:GoF20]", mech: "Quét sạch tóc trên đầu tức thì (sách Basic Hexes; Harry gạch bỏ khi tìm cách đấu rồng)." }
I19_Memo_Routing:        { type: "Charm", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Gấp giấy tím thành máy bay giấy tự bay qua thang máy tới đúng bàn nhân viên Bộ (thay đàn cú)." }
I20_Intruder_Charm:      { type: "Charm", inc: "(Unnamed)", src: "[T1:HBP4]", mech: "Báo chuông riêng khi có người lạ xâm nhập chu vi nhà (07/1996 Slughorn ếm ở Budleigh Babberton nhưng đang tắm nên không nghe!)." }
I21_Invisible_Ropes:     { type: "Charm/Conj", src: "[T1/T6]", mech: "Dây trói vô hình (cùng họ Brachiabindo)." }

J01_Jelly_Brain_Jinx:    { type: "Jinx (Mental)", inc: "(Unnamed)", src: "[T2:PM/DP]", mech: "Suy giảm nặng tư duy/phản xạ ('não thạch'); CĐV Holyhead Harpies bắn loạn tháng 09/1999." }
J02_Jelly_Fingers_Curse: { type: "Curse", inc: "(Unnamed)", src: "[T2:QA/DP]", mech: "Ngón tay mềm run như thạch không nắm được đũa/Snitch (trận Portree vs Appleby 06/1999)." }
J03_Jelly_Legs:          { ref: "Locomotor Wibbly (mục L14)." }
J04_Jinx_Against_Marriage: { type: "Jinx (Mental)", inc: "(Unnamed)", src: "[T2]", mech: "Gây trắc trở liên tiếp ngăn nạn nhân kết hôn." }

J05_Jinx_on_DADA_Post:
  type: "Persistent Curse" | inc: "(Unnamed)" | caster: "Lord Voldemort (~1956-1967)" | src: "[T1 + T2:JKR]"
  mech: "Không 1 giáo sư DADA nào giữ ghế quá trọn vẹn 1 năm học (Quirrell chết -> Lockhart mất trí -> Lupin lộ Người sói -> Crouch Jr. chịu Nụ hôn -> Umbridge bị Nhân mã lôi -> Snape bỏ trốn -> Amycus vào Azkaban). Miễn nhiễm Finite; CHỈ tan biến khi Voldemort chết ngày 02/05/1998."

K01_Knee_Reversal_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T1:QA + T2:BoS]"
  mech: "Xoay ngược khớp đầu gối ra sau (phổ biến khi ẩu đả thể thao; ghi nhận TK 11 khi Gertie Keddle bắn gã lội vào ruộng cải bắp nhặt bóng)."
K02_Knife_to_Aeroplane:  { type: "Transfiguration", src: "[T6]", mech: "Biến dao thật thành máy bay giấy bay lượn." }
K03_Knitting_Charm:      { type: "Charm", inc: "(Unnamed)", src: "[T1:CoS]", mech: "Kim đan tự động dệt áo len/khăn mới (Molly Weasley; khác Darning Spell chỉ vá lỗ cũ)." }
K04_Knockback_Jinx:      { ref: "Flipendo (vần F)." }

L01_Lacarnum_Inflamari:
  type: "Charm" | pron: "la-KAR-num in-flah-MAR-ee/ay" | etym: "Latin lacerna (áo choàng) + inflammare" | light: "Cầu lửa cam nhỏ" | src: "[T4:PS Film]"
  mech: "Châm cháy áo chùng đối thủ làm rối nhịp niệm chú (phim Q1 Hermione đốt áo Snape; Sách gốc dùng Bluebell Flames!)."

L02_Langlock:
  type: "Jinx / Hex" | pron: "LANG-lock" | etym: "Pháp langue (lưỡi) + Anh lock" | creator: "Severus Snape (Hoàng tử Lai)" | src: "[T1:HBP12/19]"
  mech: "Dán dính phẳng lưỡi lên vòm họng -> ú ớ không nói/niệm chú có lời được (vẫn dùng được Không lời). Khác Mimblewimble xoắn cuộn lưỡi! Harry bắn lên Peeves & 2 lần vào Filch (1996-97)."

L03_Lapifors:            { type: "Transfiguration", pron: "LAP-ih-fors", etym: "Latin lepus + -fors", src: "[T6:Game]", mech: "Biến tượng/vật nhỏ thành thỏ sống chui lỗ hẹp (song sinh Draconifors)." }
L04_Lashlabask:          { type: "Charm", src: "[T6]", mech: "Chùm tia sáng ép sinh vật đang quấn/bám chặt lập tức buông thả." }
L05_Laughing_Curse:      { type: "Curse", src: "[T6]", mech: "Ép cười sằng sặc tới kiệt sức (nặng hơn Rictusempra)." }
L06_Lawn_Creating:       { type: "Conjuration", src: "[T6]", mech: "Phủ thảm cỏ xanh lên đất trống." }
L07_Leek_Jinx:           { type: "Jinx", inc: "(Unnamed)", src: "[T1/T2:OotP]", mech: "Làm cây tỏi tây mọc phụt ra từ hai lỗ tai nạn nhân." }

L08_Legilimens:
  name: "Legilimency Spell" | type: "Mind Magic" | pron: "leh-JIH-lih-menz" | etym: "Latin legere (đọc) + mens (tâm trí)" | src: "[T1:OotP24/37 + T3:FB1]"
  mech: "Lướt sâu vào ký ức, cảm xúc, nỗi sợ (hiện thành mảng hình ảnh chớp nhanh — KHÔNG phải 'đọc sách' thô kiểu Muggle!). Giao tiếp mắt là chìa khóa; phát hiện nói dối gần như tuyệt đối (Dumbledore dùng với Kreacher OotP37; Voldemort với Wormtail GoF1). Queenie Goldstein [FB1] là thiên phú bẩm sinh không cần đũa ('People are easiest to read when they're hurting')."
  counter_and_harm: "Chặn duy nhất bằng Occlumency (Bế quan bí thuật: Snape, Dumbledore, Bellatrix dạy Draco HBP15). Xâm nhập cưỡng bức thô bạo phá hủy vĩnh viễn não (Bertha Jorkins 1994)."

L09_Levicorpus_and_Liberacorpus:
  type: "Dark Jinx (thiết kế gốc Không lời: nvbl) & Counter-jinx" | pron: "leh-vee-KOR-pus | lib-er-ah-KOR-pus" | creator: "Severus Snape (1970s)" | light: "Trắng/Xanh băng/Vàng nhạt" | src: "[T1:OotP28, HBP12, DH26]"
  mech: "Levicorpus giật tung & treo ngược nạn nhân lơ lửng bằng 1 mắt cá chân (vạt áo tụt che mặt). Liberacorpus cắt ngay lực treo làm nạn nhân rơi phịch thẳng xuống sàn!"
  log:  "1970s: thành mốt cả Hogwarts -> James dùng chính bùa của Snape treo ngược Snape | 08/1994 (GoF9): Hermione nghi Tử thần Thực tử dùng treo ngược gia đình Roberts | 1996 (HBP12): Harry lỡ thử lên Ron rồi giải bằng Liberacorpus | 01/05/1998 (DH26): Harry dùng Liberacorpus giải bùa của Hermione tại Hầm Lestrange."

L10_Levioso:
  type: "Charm (Levitation)" | pron: "leh-vee-OH-soh" | src: "[T6:HL 1890s]"
  mech: "Bùa cổ hơn Wingardium Leviosa (Dinah Hecat dạy 1890): nâng thẳng mục tiêu lơ lửng tại chỗ (0 chỉnh đường bay), NHƯNG dùng trực tiếp được lên NGƯỜI & SINH VẬT để phá thế đứng, phá khiên vàng & chặn Diricawl biến mất."

L11_Liberare:            { type: "Charm", src: "[T6]", mech: "Phá mở cửa bằng ma lực (bị chặn bởi Anti-Alohomora chuyên biệt cùng Annihilare, Dunamis, Emancipare)." }
L12_Lightning_Spell:     { type: "Dark Spell", src: "[T6]", mech: "Phóng sét gây tê liệt/bỏng (khác tia sét riêng của Grindelwald)." }
L13_Limbo_Mist_Anticharm: { type: "Counter-charm", inc: "(Unnamed)", src: "[T1:GoF + Prop]", mech: "Giải thoát khỏi Sương mù Vàng (Anti-gravity Mist đảo ngược Trên–Dưới trong Mê cung 1995); khuyến cáo cất khăn dài/thú nhỏ trước khi niệm." }

L14_Locomotor_Family:
  Locomotor_Object: "pron: LOH-koh-moh-tor [Tên vật] | Nâng vật cách đất vài tấc dẫn đi theo mũi đũa (Tonks: 'Locomotor Trunk!' OP3; Flitwick chuyển rương Trelawney; Locomotor Bellows thổi lò rèn)."
  Locomotor_Mortis: "Leg-Locker Curse (LOH-koh-moh-tor MOR-tis) | Khóa dính chặt 2 chân chỉ nhảy lò cò (Draco lên Neville PS13; Ron & Hermione từng định bắn lên Snape lúc làm trọng tài!). Giải: Finite Incantatem."
  Locomotor_Wibbly: "Jelly-Legs Curse/Jinx (LOH-koh-moh-tor WIB-lee) | Hai chân mềm oặt như thạch khuỵu sụp (sách Vindictus Viridian; khi va chạm đồng thời Furnunculus -> mặt Crabbe mọc tua tủa xúc tu!). Khác Tarantallegra ép chân nhảy múa!"

L15_Lumos:
  name: "Wand-Lighting Charm (+ Duo / Maxima / Solem)" | type: "Charm" | pron: "LOO-mos (DOO-oh / MAK-sih-mah / SOH-lem)" | etym: "Latin lumen (ánh sáng)" | light: "Trắng ấm" | creator: "Levina Monkstanley (1772, Sở Bí Mật)" | src: "[T1 + T2:BoS/PM + T4 + T6]"
  history: "Chưa hề tồn tại trước TK 18! Monkstanley dùng công khai năm 1772 tại Bộ tìm bút lông rơi góc bụi; phù thủy Đức Garvin Lügner nhận vơ khi làm Bột Bóng tối (vốn chỉ làm tối đèn nhẹ) bị vạch trần."
  mechanics_and_warning: "Chiếu sáng đầu đũa & làm lộ lối vào giấu phép; NGƯỜI NIỆM VẪN NIỆM ĐƯỢC BÙA KHÁC TRONG LÚC LUMOS ĐANG SÁNG! Cảnh báo Miranda Goshawk: mất tập trung có thể ĐỐT CHÁY VĨNH VIỄN CÂY ĐŨA! Phản chú duy nhất tắt đèn: Nox. (02/08/1995: Harry gọi 'Lumos!' không cầm đũa vẫn làm cây đũa rơi dưới đất phát sáng!)."
  variants_3: "Lumos Duo [T6]: tia đèn pin chiếu xa xua Hinkypunk/Gytrash | Lumos Maxima [T4:PoA/HBP]: cầu sáng treo lơ lửng soi cả hang lớn | Lumos Solem [T4:PS + T6]: tia nắng chói nóng khắc chế Devil's Snare (phải đeo kính râm khi tập Năm 7 [HM]; Sách gốc Q1 dùng Bluebell Flames!)."

L16_Lycacomia_Curse:     { type: "Dark Curse [Prop T4:PoA — Tranh cãi Canon]", mech: "Chỉ xuất hiện trên đạo cụ sách phim Q3; sách gốc khẳng định chỉ lây Lycanthropy qua vết cắn Người sói lúc trăng tròn." }
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 03_systems/sys_spells_m_r.md ==================== -->
---
shard_id: "sys_spells_m_r"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Meteolojinx", "Mimblewimble", "Mobiliarbus", "Mobilicorpus", "Molliare", "Morsmordre", "Muffliato", "Nebulus", "Nox", "Obliviate", "Obscuro", "Oppugno", "Oscausi", "Petrificus Totalus", "Piertotum Locomotor", "Point Me", "Portus", "Prior Incantato", "Protego", "Quietus", "Reducto", "Relashio", "Rennervate", "Reparo", "Repello", "Revelio", "Rictusempra", "Riddikulus"]
timeline_locks:
  - "1484: Hannah Cockleford dùng Protego tại Poppleton cứu Edmund Gaddlegate (Earl of Paunchley hóa tâm thần 'Hairy Cyril')"
  - "1562-1649: Mnemone Radford phát triển Memory Charms -> Obliviator đầu tiên của Bộ"
  - "1754: Orabella Nuttley sáng chế Reparo sửa Đấu trường La Mã Colosseum | 1820: Elliot Smethwyck tạo Cushioning Charm"
  - "1927 [T3:FB2]: Newt dùng Papyrus Reparo (bưu thiếp Tina->Queenie); Grindelwald dùng Protego Diabolica tại Paris"
  - "1994-1998: Morsmordre, Priori Incantatem (24/06/1995), Piertotum Locomotor (02/05/1998), Reparo sửa đũa Harry"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `M · N · O · P · Q · R` (`55 MỤC RIÊNG BIỆT`)

## PHẦN M · N · O (`21 MỤC`)
```yaml
M01_Meteolojinx_Recanto:
  type: "Counter-charm" | pron: "mee-tee-OH-loh-jinks reh-KAN-toh" | etym: "Hy Lạp meteōros + jinx + Latin recanto" | src: "[T1:DH13]"
  mech: "Chấm dứt hiện tượng thời tiết phép thuật (mưa, gió, sấm) trong nhà/phạm vi hẹp (0 chặn bão tự nhiên diện rộng)."
  log:  "02/09/1997: Arthur dặn Ron (lốt Reginald Cattermole) dùng làm tạnh cơn mưa trong văn phòng Yaxley."

M02_Mimblewimble:
  name: "Tongue-Tying Curse" | type: "Curse" | pron: "MIM-bull-WIM-bull" | src: "[T1:DH + T2:Lockhart]"
  mech: "(1) Thắt nút đầu lưỡi nạn nhân khiến không thể nói rõ hay đọc đúng câu chú tiếp theo (Lockhart khen cực lợi khi đấu tay đôi). (2) Dạng bẫy bảo mật tại Grimmauld Place 1997: khóa lưỡi Snape/kẻ không mời hễ định hé lộ địa chỉ."
  diff: "KHÁC Langlock (dán phẳng lưỡi lên vòm họng) & Babbling Curse (nói nhảm liên hồi)."

M03_Mobiliarbus:
  type: "Charm" | pron: "MOH-bil-ee-AR-bus" | etym: "Latin mobilis + arbor" | src: "[T1:PoA10]"
  mech: "Nâng cây/chậu cây cách đất vài tấc và lướt nhẹ theo mũi đũa."
  log:  "12/1993 (Quán Ba Cây Chổi): Hermione nhích chậu cây thông Noel che Harry dưới gầm bàn."

M04_Mobilicorpus:
  type: "Charm" | pron: "MOH-bil-ee-KOR-pus" | etym: "Latin mobilis + corpus" | src: "[T1:PoA19]"
  mech: "Nâng cơ thể người bất tỉnh/bị trói cách đất vài tấc treo như con rối vô hình để di chuyển theo mũi đũa."
  log:  "06/1994: Sirius Black di chuyển Snape bất tỉnh từ Lều Hét về Hogwarts (cố ý để đầu Snape cụng trần hầm!)."

M05_Molliare:
  name: "Cushioning Charm" | type: "Charm" | pron: "mol-ee-AR-ay" | etym: "Latin mollire (làm êm)" | creator: "Elliot Smethwyck (1820)" | src: "[T1:QA + T6]"
  mech: "Tạo tấm đệm vô hình êm ái trên cán chổi bay (chấm dứt nạn ê mông/trĩ thời Trung cổ); cũng yểm sàn giảm chấn khi ngã."

M06_Morsmordre:
  name: "Dark Mark Summoning" | type: "Dark Arts / Conjuration" | pron: "morz-MOR-dreh" | etym: "Pháp cổ mors (chết) + mordre (cắn)" | light: "Xanh lục rực rỡ" | creator: "Lord Voldemort" | src: "[T1:GoF9, HBP27]"
  mech: "Bắn lên trời hình Đầu Lâu lửa sao xanh lục có Rắn thò khỏi miệng làm lưỡi — treo trên ngôi nhà vừa có người bị Tử thần Thực tử giết (chỉ nhóm thân cận biết)."
  counter: "(Dark Mark Counter-curse); bóng dư từ Prior Incantato xóa bằng Deletrius."
  log:  "08/1994: Crouch Jr. dùng đũa Harry bắn ở Cúp Thế giới | 30/06/1997: Gibbon bắn trên Tháp Thiên văn dụ cụ Dumbledore về trúng bẫy."

M07_Mucus_ad_Nauseam:
  name: "Curse of the Bogies" | type: "Curse / Jinx" | pron: "MYOO-kus ad NAW-zee-um" | src: "[T1:PS9 (tên) + T6 (câu chú)]"
  mech: "Gây cảm lạnh nặng, hắt hơi & sổ mũi đàm dãi xối xả tới suy kiệt. Giải: Counter-curse riêng hoặc Pepperup Potion."

M08_Muffliato:
  type: "Charm (Chưa cấp phép Bộ)" | pron: "muf-flee-AH-toh" | etym: "Anh muffle" | creator: "Severus Snape (Hoàng tử Lai)" | src: "[T1:HBP12/19, DH13/14]"
  mech: "Bơm tiếng ù vo ve không rõ nguồn vào tai người đứng gần để nói chuyện kín ngay trong cùng căn phòng (nhược điểm: người nhạy cảm vẫn nhận ra mình bị ù tai!). Khác Imperturbable Charm chắn âm trên cửa/tường."
  log:  "HBP19: Harry ếm lên VĂN PHÒNG BÀ POMFREY để bà không nghe Kreacher & Dobby đánh nhau | DH13: hành lang Bộ dưới thời Voldemort im ắng như bị ếm Muffliato | DH14+: Hermione ếm bảo vệ lều cắm trại."

M09_Multicorfors:       { type: "Transfiguration / Charm", pron: "mul-tih-KOR-fors", src: "[T6:Game]", mech: "Đổi tức thì màu & kiểu trang phục đang mặc." }
N01_Nebulus:            { type: "Charm (Weather)", pron: "NEB-yoo-lus", etym: "Latin nebula", src: "[T3:FB2]", mech: "Phủ màn sương mù dày đặc cả khu phố/cầu để ẩn thân (1927: Dumbledore gặp bí mật Newt giữa London)." }
N02_Nox:                { type: "Counter-charm", pron: "NOCKS", etym: "Latin nox (đêm)", creator: "Levina Monkstanley (1772)", src: "[T1:PoA + T2:BoS]", mech: "Phản chú duy nhất tắt ngay ánh sáng Lumos ở đầu đũa." }
N03_Nose_Biting_Teacup: { type: "Charm (Prank)", inc: "(Unnamed)", src: "[T1:CoS/HBP]", mech: "Tách trà tự chồm lên cắn chặt mũi người uống (đồ cấm Bộ hay tịch thu)." }

O01_Obliteration_Charm:
  type: "Charm (Concealment)" | inc: "(Unnamed)" | src: "[T1:OotP/DH16]"
  mech: "Xóa sạch dấu chân & dấu vết vật lý trên tuyết/bùn/bụi (khắc chế truy dấu Track_Age). Hermione dùng năm 1995 & tại Godric's Hollow 12/1997."

O02_Obliviate:
  name: "Memory Charm" | type: "Charm (Mind Magic)" | pron: "oh-BLI-vee-ate" | etym: "Latin oblivisci (quên)" | pioneer: "Mnemone Radford (1562-1649, Obliviator đầu tiên của Bộ Anh)" | src: "[T1 + T2 + T3]"
  mech: "XÓA SẠCH khoảng ký ức có thật (khác False Memory Charm vốn CẤY ký ức giả!). Dùng thường xuyên bởi Obliviators để giữ Đạo luật Bảo mật."
  limits_and_risks: "(1) Quá tay gây hỏng não vĩnh viễn (Crouch Sr. lên Bertha Jorkins -> đầu óc 'rò như rổ') | (2) Phản phệ đũa gãy xóa sạch 100％ ký ức suốt đời (Lockhart 05/1993 -> nằm khoa Janus Thickey St. Mungo) | (3) Phá vỡ được bằng tra tấn/Hắc ám cực mạnh nhưng làm tan nát trí não nạn nhân (Voldemort moi tin từ Bertha 1994) | (4) Một số Muggle đôi khi 'thoát' các đợt xóa ký ức diện rộng (Blenheim Stalk, Muggles Who Notice)."
  canon_log: "Nhân chứng vụ Pettigrew giết 12 Muggle (PA10) | Loch Ness Monster (Kelpie) quá đông Muggle thấy không xóa xuể | 08/1994: ông quản lý bãi trại Roberts bị xóa ký ức 10 LẦN MỖI NGÀY (GF7, GF9) | 07/1996 (HBP1): Bộ bí mật xóa ký ức Tổng thống một nước ngoài quên gọi cho Thủ tướng Anh! | 08/1997: Hermione xóa ký ức Dolohov & Rowle tại Tottenham Court Road."

O03_Obscuro:
  type: "Charm / Conjuration" | pron: "ob-SKOO-roh" | etym: "Latin obscurare" | src: "[T1:DH + T3:Q8]"
  mech: "Triệu dải vải đen buộc kín mắt mục tiêu (dùng được lên cả Chân dung: 1997 Hermione bịt mắt tranh Phineas Nigellus mỗi khi lấy khỏi túi hỏi tin)."

O04_Oculus_Reparo:      { type: "Charm", pron: "AHK-yoo-lus reh-PAH-roh", src: "[T4:PS/CoS Film]", mech: "Biến thể chỉ có trên phim sửa kính mắt Harry (Sách gốc & TV HBO dùng Reparo!)." }

O05_Oppugno:
  type: "Jinx" | pron: "oh-PUG-noh" | etym: "Latin oppugno (tấn công)" | src: "[T1:HBP14]"
  mech: "Ra lệnh cho vật thể/sinh vật nhỏ trí tuệ thấp đang có sẵn lập tức lao vào tấn công mục tiêu. 11/1996: Hermione niệm Avis triệu đàn chim sẻ rồi quát 'Oppugno!' tấn công Ron khi thấy Ron hôn Lavender."

O06_Orbis:              { type: "Curse", pron: "OR-biss", src: "[T6:Game]", mech: "Tạo xoáy xanh lam hút đối thủ xuống đất rồi bắn bật ngược lên không." }
O07_Orchideous:         { type: "Conjuration", pron: "or-KID-ee-us", src: "[T1:GoF18]", mech: "Phóng bó hoa lan từ đầu đũa (11/1994: Ollivander kiểm tra đũa Viktor Krum)." }
O08_Oscausi:            { type: "Dark Charm", pron: "os-KAW-see", etym: "Latin os+clausus", src: "[T3:FB1]", mech: "Hàn liền da thịt biến mất hoàn toàn cái miệng nạn nhân gây ngạt & câm kinh dị (Graves/Grindelwald 1926)." }
O09_Owl_Proofing:       { type: "Charm", inc: "(Unnamed)", src: "[T1]", mech: "Ngăn cú lạ tự động tìm tới định vị chủ nhân." }
```

## PHẦN P · Q · R (`34 MỤC`)
```yaml
P01_Pack:               { type: "Charm", pron: "PACK", src: "[T1:OotP3]", mech: "Tự đóng gói hành lý vào rương (làm ẩu như Tonks 1995 thì đồ lao nhét vo cục hỗn độn!)." }

P02_Papyrus_Reparo:
  type: "Charm" | pron: "pah-PIE-rus reh-PAH-roh" | src: "[T3:FB2 — HP Lexicon verified!]"
  mech: "Biến thể Reparo ghép liền giấy da/bưu thiếp rách. 1927 (FB2): Newt Scamander dùng khôi phục tấm bưu thiếp bị xé rách Tina Goldstein gửi em gái Queenie!"

P03_Partis_Temporus:    { type: "Charm", pron: "PAR-tis tem-POH-rus", src: "[T4:HBP Film]", mech: "Rẽ khe hở tạm xuyên qua tường lửa/rào phép (Dumbledore rẽ Firestorm dẫn Harry thoát vòng vây Inferi)." }
P04_Permanent_Sticking: { type: "Charm", inc: "(Unnamed)", src: "[T1:OotP/HBP1]", mech: "Dán dính vĩnh viễn không tháo nổi bằng tay/bùa thường (tranh Walburga Black, áp phích Sirius, tranh Ulick Gamp tại Số 10 Phố Downing)." }
P05_Periculum:          { type: "Charm (Signal)", pron: "per-ih-KYOO-lum", light: "Pháo sáng ĐỎ THẪM", src: "[T1:GoF31]", mech: "Bắn pháo đỏ báo vị trí khẩn cấp/bỏ cuộc (24/06/1995: Harry cứu Fleur trong Mê cung; bản có câu chú của Red Sparks)." }
P06_Peskipiksi:         { type: "Fake / Nonsense", pron: "PES-kee-PIK-see pes-ter-NOH-mee", src: "[T1:CoS6]", mech: "Câu vè Lockhart bịa ra trước bầy Pixies -> vô hiệu 100％." }

P07_Petrificus_Totalus:
  name: "Full Body-Bind Curse / Body Freezing Spell" | type: "Curse" | pron: "peh-TRI-fi-kus toh-TAH-lus" | etym: "Latin petra+factus+totus" | src: "[T1:PS16, OotP, HBP, DH + T2:Vindictus Viridian]"
  mech: "Đông cứng toàn thân ép thẳng hai tay chân sát sườn đổ rầm xuống sàn. KHÁC Stupefy: nạn nhân VẪN TỈNH TÁO 100％ (nghe, thấy, đảo mắt được) nhưng không cử động/nói được. Tự giải khi người ếm chết (Dumbledore ếm không lời lên Harry đêm 30/06/1997 -> tan ngay lúc cụ rơi khỏi tháp!)."
  log:  "1992: Hermione ếm Neville | 1996: Harry ếm Dolohov | 09/1996: Draco ếm Harry trên tàu rồi giẫm gãy mũi."

P08_Piertotum_Locomotor:
  type: "Charm (Animation)" | pron: "pee-air-TOH-tum loh-koh-MOH-tor" | etym: "Latin petra+totum+locomotor" | src: "[T1:DH30]"
  mech: "Thổi sinh khí chiến đấu vào toàn bộ tượng đá & áo giáp công trình bảo vệ lâu đài."
  log:  "02/05/1998: McGonagall gọi đạo quân tượng đá Hogwarts chiến đấu ('Ta luôn muốn được dùng câu chú đó!')."

P09_Placement_Charm:    { type: "Charm", inc: "(Unnamed)", src: "[T1/T2]", mech: "Đặt/giữ vật hoặc chế ngự sinh vật (khớp dây cương Kelpie) đúng vị trí." }
P10_Point_Me:           { name: "Four-Point Spell", type: "Charm", pron: "POINT ME", src: "[T1:GoF31]", mech: "Đặt đũa nằm phẳng trên lòng bàn tay đọc chú -> xoay chỉ chính xác hướng BẮC (Hermione dạy Harry trước Mê cung 1995)." }

P11_Portus:
  type: "Charm (Transport — Kiểm soát gắt Tầng 6 Bộ)" | pron: "POR-tus" | light: "Lóe xanh lam 1 giây rồi tắt" | src: "[T1:OotP36]"
  mech: "Biến vật vô tri thành Khóa Cảng (Portkey) hẹn giờ hoặc chạm kích hoạt; cảm giác móc sắt giật sau rốn. Xuyên qua rào chống Độn thổ Hogwarts khi Hiệu trưởng tạo (Dumbledore tạo từ mảnh đầu tượng vàng ở Atrium Bộ 20/06/1996)."

P12_Prior_Incantato_vs_Priori_Incantatem:
  Prior_Incantato:   "Câu chú (prye-OR in-can-TAH-toh): gõ đầu đũa ép cây đũa mục tiêu phun bóng khói xám bùa CUỐI CÙNG nó vừa niệm (Amos Diggory soi đũa Harry 08/1994 -> xóa bóng bằng Deletrius)."
  Priori_Incantatem: "HIỆN TƯỢNG HIẾM (KHÔNG phải câu chú!): khi 2 đũa CHUNG LÕI SONG SINH (2 sợi lông Fawkes của Harry & Voldemort 24/06/1995) va chạm -> khóa vòm tia vàng, ý chí mạnh hơn ép đũa đối thủ nôn ngược bóng ma các phép theo thứ tự ngược thời gian (Cedric -> Frank Bryce -> Bertha -> Lily -> James)."

P13_Protean_Charm:
  type: "Charm (N.E.W.T. Level)" | inc: "(Unnamed)" | etym: "Thần biển Proteus" | src: "[T1:OotP19 + T2:JKR]"
  mech: "Liên kết vật gốc với hàng loạt bản sao — vật gốc đổi chữ/hình/nhiệt -> mọi bản sao nóng lên báo hiệu & đổi theo y hệt (đồng Galleon giả D.A. 1995; Dấu hiệu Hắc ám trên tay Tử thần Thực tử!)."

P14_Protego_6_Tiers:
  1_Protego:           "Shield Charm (pro-TAY-goh) [T1 + T2:BoS] | Lá chắn vô hình phản/chặn chú phá, bùa ác, lời nguyền vừa & vật thể (VÔ HIỆU trước Avada Kedavra!). Lịch sử 1484 (Poppleton): Hannah Cockleford cứu cậu bé gãy chân Edmund Gaddlegate bằng Protego hất văng Earl of Paunchley bị ngựa đè -> gã tỉnh dậy tưởng mình là con lừa tên 'Hairy Cyril'! 1927 (CG56): Grimmson dựng vòm chặn Obscurus Credence; 1996 (OP26): Harry phản ngược Legilimency của Snape!"
  2_Protego_Duo:       "[T6] Cường hóa đơn mục tiêu mạnh hơn."
  3_Protego_Totalum:   "[T1:DH14] Lá chắn khu vực bảo vệ lều/nhà dài hạn (ghép Salvio Hexia, Repello Muggletum, Muffliato)."
  4_Protego_Horribilis: "[T1:DH30] Khiên chống Ma thuật Hắc ám diện rộng lên công trình (Flitwick ếm Hogwarts 02/05/1998)."
  5_Protego_Maxima:    "[T4:DH2 Film] Vòm khiên khổng lồ ghép + Fianto Duri + Repello Inimicum (bị Voldemort cầm Elder Wand đánh vỡ)."
  6_Protego_Diabolica: "[T3:FB2] Vòng Lửa Xanh–Đen tối thượng của Grindelwald (Paris 1927): đồng minh trung thành bước qua bình an, kẻ nghi ngờ (như Krall!) bị thiêu thành tro tức thì; biến thành rồng lửa suýt hủy diệt Paris (cần Flamel + Tina + Newt + Theseus + Yusuf hợp lực Finite Incantatem!)."

P15_Pullus:             { type: "Transfiguration / Jinx", src: "[T6:Game]", mech: "Biến tạm đối thủ thành gà/ngỗng." }
P16_Pus_Squirting_Hex:  { type: "Hex", inc: "(Unnamed)", src: "[T6]", mech: "Phụt dịch mủ vàng liên tục từ hai lỗ mũi." }

Q01_Quietus:
  type: "Counter-charm" | pron: "kwy-EH-tus" | etym: "Latin quietus (yên tĩnh)" | src: "[T1:GoF8]"
  mech: "Phản chú duy nhất của Sonorus — hạ giọng đang phóng đại về mức bình thường (KHÔNG làm câm như Silencio!). Ludo Bagman 1994 & Dumbledore."

R01_Redactum_Skullus:   { type: "Hex / Counter-charm", pron: "reh-DAK-tum SKULL-us", src: "[T6]", mech: "Thu nhỏ hộp sọ; phản chú trực tiếp của Engorgio Skullus." }
R02_Reducio:            { name: "Shrinking Charm", type: "Charm", pron: "reh-DOO-see-oh", src: "[T1:GoF14/DH]", mech: "Thu nhỏ vật/sinh vật; phản chú trực tiếp của Engorgio (Crouch Jr. thu nhỏ nhện 1994)." }

R03_Reducto:
  name: "Reductor Curse" | type: "Curse (Dark/Offensive)" | pron: "reh-DUK-toh" | light: "Xanh lam chói / Trắng" | src: "[T1:GoF/OotP/DH]"
  mech: "Nổ tan hoặc hóa tro bụi vật rắn (bàn, cửa sắt, hàng rào mê cung, kệ quả cầu tiên tri — không phá nổi Horcrux!)."
  log:  "1995 (GoF31): Harry đốt lỗ hàng rào Mê cung | 1996 (OotP): Parvati thổi tan bàn đồ Dark Detectors; Ginny & nhóm D.A. phá sập kệ Sảnh Tiên tri (OP35)."

R04_Refilling_Charm:    { type: "Charm", inc: "(Unnamed)", src: "[T1:HBP22]", mech: "Tự làm đầy chất lỏng đang vơi (hợp luật Gamp; 04/1997 Harry dùng không lời làm đầy liên tục 3 chai rượu mật ong chuốc say Hagrid & Slughorn)." }

R05_Relashio:
  name: "Revulsion Jinx" | type: "Jinx" | pron: "reh-LASH-ee-oh" | light: "Tia lửa nóng đỏ / Lóe tím [HP Lexicon]" | src: "[T1:GoF26, DH14/26]"
  mech: "Trên cạn: phóng tia lửa ép đối thủ buông tay hoặc đánh bung xích sắt (Hermione buộc Yaxley buông tay áo DH14; phá xích Mary Cattermole & Rồng Gringotts 1998). Dưới nước: phóng luồng NƯỚC SÔI đẩy bật Grindylow (Harry 24/02/1995)."

R06_Rennervate:
  name: "Reviving Spell" | type: "Charm (Healing)" | pron: "REN-er-vayte" | light: "Đỏ thẫm" | src: "[T1:GoF/HBP]"
  note: "Bản in đầu GoF từng viết nhầm 'Ennervate' -> JKR chính thức đổi thành 'Rennervate' từ các bản sau DH."
  mech: "Đánh thức người ngất do Stupefy (KHÔNG chữa chấn thương, mất máu hay ngủ Hắc ám như Drink of Despair!)."

R07_Reparifarge_Reparifors:
  Reparifarge: "[T2:PM] Untransfiguration (reh-PAR-i-farj): đảo ngược phép biến hình làm lỗi/dở dang về nguyên bản."
  Reparifors:  "[T6:HM] Healing (reh-PAR-i-fors): hóa giải bệnh/liệt/ngộ độc phép thuật nhẹ."

R08_Reparo:
  name: "Mending Charm" | type: "Charm (Năm 1)" | pron: "reh-PAH-roh" | creator: "Orabella Nuttley (<=1754, Văn phòng Dùng sai Pháp thuật)" | src: "[T1 + T2:BoS/PM]"
  history: "Năm 1754, Nuttley dùng & dạy đồng nghiệp sửa nguyên vẹn Đấu trường La Mã Colosseum sau khi cổ động viên đua chổi cho nổ tung!"
  limits_3: "(1) CHỈ dùng cho VẬT VÔ TRI (dùng lên người/thú gây sẹo vĩnh viễn!) | (2) KHÔNG phục hồi lõi phép đũa đã gãy (ngoại lệ DUY NHẤT: Đũa phép Cơm nguội sửa đũa gỗ nhựa ruồi của Harry — cũng là bùa cuối cùng Harry niệm trong 7 quyển!) | (3) Không sửa được Tủ Biến Mất phức tạp."

R09_Repello_Inimicum_Muggletum:
  Repello_Inimicum:  "[T4:DH2 Film] Đẩy lùi/thiêu rụi kẻ thù vượt vòm khiên (+ Protego Maxima + Fianto Duri)."
  Repello_Muggletum: "[T1:GoF/DH] Khiến Muggle tới sát ranh giới bỗng nhớ việc gấp mà quay đầu đi ngay (0 tác dụng với phù thủy/Squib; yểm Sân World Cup, Hogwarts, Durmstrang & lều cắm trại Q7)."

R10_Revelio:            { type: "Charm (Detection)", pron: "reh-VEH-lee-oh", src: "[T3:FB1 + T6:HL]", mech: "Lộ tẩy đồ ẩn, cửa bí mật, bùa che giấu & kẻ cải trang (12/1926 NY: Newt quét bóc trần lớp Biến hình Percival Graves -> Grindelwald!)." }
R11_Reverte:            { type: "Counter-charm", pron: "ree-VUHR-tay", src: "[T3:FB2]", mech: "Hoàn trả vật/cấu trúc về vị trí gốc (đối nghịch Circumrota; Leta Lestrange tại kho Bộ Pháp 1927)." }
R12_Rictusempra:        { name: "Tickling Charm", type: "Charm", pron: "rik-tus-SEM-prah", light: "Ánh bạc", src: "[T1:CoS11 + T4]", mech: "Cù lét điên cuồng làm suy yếu đối thủ (Harry bắn Draco tại CLB Đấu tay đôi 12/1992; bản phim Q2 thêm lực hất lộn nhào)." }

R13_Riddikulus:
  name: "Boggart-Banishing Spell" | type: "Charm (Defensive)" | pron: "rih-dih-KYOO-lus" | etym: "Latin ridiculus (lố bịch)" | src: "[T1:PoA7, OotP9]"
  mech: "CHỈ tác dụng lên ÔNG KẸ (Boggart)! BẮT BUỘC hình dung sẵn trong đầu 1 hình ảnh hài hước cụ thể (bùa không tự bịa thay!) -> tiếng cười giòn giã làm Ông Kẹ nổ tan thành khói."
  log:  "09/1993: Lupin dạy Năm 3 (Neville biến Snape mặc váy bà ngoại đội mũ kền kền) | 08/1995 (Grimmauld): Molly quá đau buồn trước xác người thân nên niệm trượt liên tiếp."

R14_Rose_and_Rowboat:
  Rose_Growth:   "[T6] Kích thích hoa hồng nở trang trí."
  Rowboat_Spell: "[T1:PS5] Hagrid gõ ô hồng làm thuyền gỗ tự lao rẽ sóng không cần chèo rời túp lều biển (31/07/1991)."
```

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 03_systems/sys_spells_s_z.md ==================== -->
---
shard_id: "sys_spells_s_z"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Sacrificial Protection", "Salvio Hexia", "Scarpin", "Specialis Revelio", "Scourgify", "Sectumsempra", "Serpensortia", "Silencio", "Stupefy", "Taboo", "Tarantallegra", "Tergeo", "Unbreakable Vow", "Unsupported Flight", "Vipera Evanesca", "Vulnera Sanentur", "Waddiwasi", "Weaponised Library", "Wingardium Leviosa"]
timeline_locks:
  - "1544-07-16: Jarleth Hobart sáng chế & biểu diễn thất bại Wingardium Leviosa"
  - "1970s: Severus Snape sáng chế Sectumsempra, Vulnera Sanentur & Toenail-Growing Hex"
  - "1981-10-31: Bảo hộ Hy sinh Lily Potter -> Bond of Blood (hết hạn 17t: 31/07/1997)"
  - "1997-08-01 -> 1998-05-02: Lời nguyền Taboo kích hoạt toàn quốc lên tên 'Voldemort'"
  - "2020 [T3:Q8]: Weaponised Library văn phòng Hermione; Delphini dùng Unsupported Flight; Draco niệm Silencio (CC4.11)"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `S · T · U · V · W · X · Y · Z` (`56 MỤC RIÊNG BIỆT`)

## PHẦN S (`29 MỤC`)
```yaml
S01_Sacrificial_Protection:
  type: "Ancient Counter-Charm" | inc: "(Không câu chú / Không đũa)" | src: "[T1:PS/GoF/OotP/DH + T2:JKR]"
  req_2:  "(1) Người hy sinh ĐƯỢC TRAO LỰA CHỌN THẬT để sống bước qua 1 bên (Voldemort tha Lily theo lời Snape) + (2) Tự nguyện từ chối cứu mình, chết thay che chở người yêu thương."
  mech:   "In dấu vĩnh viễn vào máu & da thịt người được cứu -> kẻ sát nhân chạm vào bị bỏng phồng rộp (Quirrell 1992); diện rộng làm suy yếu/tan bùa của kẻ đó lên cả tập thể (02/05/1998: Harry chịu chết ở Rừng Cấm khiến Silencio & bùa trói của Voldemort lên phe Hogwarts tự tan trong vài giây!)."
  bypass: "Dùng máu nạn nhân tái sinh (Voldemort 1995) phá rào chạm da NHƯNG vô tình neo giữ sự sống Harry chừng nào Voldemort còn sống. Bond of Blood kéo dài bảo hộ tại Số 4 Privet Drive cho tới đúng 17t hoặc hết coi nơi đó là 'nhà'."

S02_Salvio_Hexia:
  type: "Charm (Defensive)" | pron: "SAL-vee-oh HEK-see-ah" | etym: "Latin salveo (an toàn) + Anh hex" | src: "[T1:DH14]"
  mech: "Làm lệch & chặn chú phá/bùa ác từ bên ngoài vào khu vực khoanh vùng (Hermione ghép cùng Protego Totalum, Repello Muggletum, Muffliato bảo vệ lều 1997-98). Không chặn được Unforgivables & bị Taboo đánh sập."

S03_Sardine_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T6:Game]"
  mech: "Khiến cá mòi tươi sống phóng liên tục ra từ lỗ mũi nạn nhân."

S04_Specialis_Revelio_Scarpins_Revelaspell:
  aliases: "Scarpin's Revelaspell" | type: "Charm (Detection — nhánh Revelio)" | pron: "speh-see-AH-lis reh-VEL-ee-oh" | etym: "Latin specialis+revelare" | src: "[T1:HBP9/HBP18 + HP Lexicon/Wiki]"
  mech: "(1) Ép đồ vật khả nghi/sách vở lộ mọi bùa yểm ẩn hoặc tính chất phép ẩn giấu (HBP9: Hermione kiểm tra sách Độc dược Hoàng tử Lai -> sạch không có bùa ẩn). (2) Bóc tách định danh từng thành phần độc chất bên trong hỗn hợp độc pha trộn (HBP18: Slughorn giảng Định luật Thứ Ba Golpalott; Ernie Macmillan gõ lên vạc!)."
  diff: "KHÁC Aparecium (chỉ soi mực tàng hình trên giấy) & Homenum Revelio (chỉ dò hiện diện con người)."

S05_Scourgify:
  name: "Scouring Charm" | type: "Charm (Cleaning)" | pron: "SKUR-jih-fye" | etym: "Anh scour + -ify" | src: "[T1:OotP]"
  mech: "Cọ rửa sạch vết bẩn/bụi/Stinksap/phân cú (Tonks dọn lồng Hedwig; Ginny rửa Stinksap trên tàu 1995). Dùng chiến đấu tàn nhẫn: bắn thẳng vào miệng tạo bọt xà phòng hồng dày đặc gây sặc ngạt không đọc chú được (James Potter dùng lên Snape trong ký ức tệ nhất OP28!)."

S06_Scribblifors:       { type: "Transfiguration", src: "[T6:Game]", mech: "Biến vật nhỏ vô tri thành bút lông ngỗng (cùng họ Snufflifors)." }
S07_Sea_Urchin_Jinx:    { type: "Jinx", inc: "(Unnamed)", src: "[T6]", mech: "Toàn thân nạn nhân mọc tua tủa gai cứng nhọn như nhím biển." }

S08_Sectumsempra:
  name: "Laceration Curse" | type: "Dark Curse" | pron: "sek-tum-SEM-prah" | etym: "Latin sectura (vết cắt) + semper (vĩnh viễn)" | creator: "Severus Snape (1970s — ghi 'For enemies')" | light: "Vô hình [T1]" | src: "[T1:HBP24, DH5]"
  mech: "Chém rách sâu da thịt & quần áo theo đúng quỹ đạo vẩy đũa như lưỡi kiếm tàng hình, gây xuất huyết ồ ạt chết người trong vài phút (dùng được lên Inferi nhưng Inferi không chảy máu chết)."
  hard_rules_3: "(1) Phép chữa thường/Dittany/Episkey vô dụng -> bắt buộc hát đúng 3 lần phản chú Vulnera Sanentur để cầm máu, khép miệng & tẩy tàn dư nguyền | (2) BỘ PHẬN BỊ CẮT ĐỨT RỜI VĨNH VIỄN KHÔNG MỌC LẠI ĐƯỢC (27/07/1997 Snape bắn trượt cắt đứt tai trái George Weasley -> Molly bó tay!) | (3) Vẫn cần thuốc mỡ chuyên dụng bệnh thất để hạn chế sẹo dài (Draco HBP24)."

S09_Serpensortia:
  type: "Conjuration" | pron: "ser-pen-SOR-chah / -tee-ah" | etym: "Latin serpens+ortus" | src: "[T1:CoS11, OotP36]"
  mech: "Phóng bung 1 con rắn sống đen dài từ đầu đũa tấn công đối thủ (người nói Xà ngữ ra lệnh trực tiếp cho rắn được!)."
  counter: "Vipera Evanesca [T4:CoS Film] hoặc không lời/Evanesco [T1:CoS11 — Snape làm con rắn nổ thành khói đen]. Draco dùng 12/1992 vô tình làm lộ Xà ngữ của Harry!"

S10_Shield_Penetration: { type: "Dark Spell / Charm", inc: "(Unnamed)", src: "[T6]", mech: "Làm suy yếu hoặc xuyên phá lớp lá chắn phép Shield Charm của đối thủ." }
S11_Shooting_Spell:     { type: "Charm", inc: "(Unnamed)", src: "[T6]", mech: "Phóng đẩy vật thể bay tốc độ cao về phía mục tiêu (phạm vi rộng hơn Waddiwasi)." }

S12_Silencio:
  name: "Silencing Charm" | type: "Charm" | pron: "sih-LEN-see-oh" | etym: "Latin silentium" | src: "[T1:OotP18/35, DH36 + T3:Q8 CC4.11]"
  mech: "Tắt bặt mọi âm thanh phát ra từ miệng/cơ quan phát âm (miệng vẫn há nhưng 0 tiếng -> chặn niệm chú có lời, vẫn dùng được Phép Không lời!). Bắt buộc yểm hằng tháng lên chim Fwooper."
  diff: "KHÁC Langlock (dán phẳng lưỡi) & Mimblewimble (xoắn cuộn lưỡi)."
  log:  "OotP18 (Năm 5): Flitwick dạy tập trên ẾCH BÒ (bullfrogs) rồi tới QUẠ (ravens — Harry mất tập trung làm con quạ to bằng quả bí xanh lớn!) | OP35: Hermione khóa miệng Dolohov làm lời nguyền tím bắn không lời yếu đi cứu mạng cô | DH36: Voldemort ếm cả lâu đài nhưng Bảo hộ Hy sinh của Harry làm bùa tan sau vài giây | CC4.11 [T3:Q8]: Draco niệm Silencio lên Delphini tại Godric's Hollow 1981 để ngăn ả gọi Voldemort!"

S13_Silver_Shield:
  type: "Conjuration / Defensive" | inc: "(Unnamed)" | src: "[T1:OotP36]"
  mech: "Triệu tấm khiên KIM LOẠI BẠC THỰC THỂ lơ lửng phát tiếng ngân trầm như chuông cồng khi đỡ bùa uy lực lớn của Dumbledore (Voldemort dùng tại Atrium Bộ Pháp thuật 20/06/1996)."

S14_Skurge:             { type: "Charm", pron: "SKURJ", light: "Bọt khí xanh lục", src: "[T6:CoS Game]", mech: "Dọn sạch ngoại chất ma (ectoplasm) & xua hoảng sợ bóng ma (KHÁC Scourgify chính sử!)." }
S15_Slippery_Jinx:      { type: "Jinx", inc: "(Unnamed)", src: "[T6]", mech: "Làm đồ vật/mặt sàn trơn tuột không cầm nắm/đứng vững." }

S16_Slugulus_Eructo:
  name: "Slug-Vomiting Charm" | type: "Jinx / Hex" | pron: "SLUG-yoo-lus eh-RUK-toh" | light: "Xanh lục" | src: "[T1:CoS7 + T4 ('Eat slugs!') + T6 (câu chú)]"
  mech: "Ép nạn nhân nôn ợ sên trần khổng lồ nhầy nhụa liên tục ~10 phút rồi giảm dần tự hết (0 phản chú dứt ngay). 09/1992: Ron bắn Draco bằng đũa gãy dán Spellotape -> nổ phản trúng chính bụng mình!"

S17_Smokescreen_Ref:    { ref: "Fumos / Fumos Duo (vần F)." }
S18_Snufflifors:        { type: "Transfiguration", src: "[T6:Game]", mech: "Biến sách (nhất là sách cắn!) thành chuột nhắt chạy quanh vô hại." }

S19_Sonorus:
  type: "Charm (Amplifying)" | pron: "soh-NOHR-us" | etym: "Latin sonorus" | move: "Chĩa đầu đũa vào cổ họng" | src: "[T1:GoF8/DH]"
  mech: "Phóng đại giọng nói vang khắp sân vận động hoặc cả lâu đài (Ludo Bagman 1994, Dumbledore, Voldemort 1998). Phản chú duy nhất hạ giọng: Quietus."

S20_Spider_Conjuring:   { type: "Conjuration", inc: "(Unnamed)", src: "[T6]", mech: "Triệu đàn nhện sống (khắc chế: Arania Exumai)." }
S21_Spongify:           { name: "Softening Charm", type: "Charm (SGK Năm 1)", pron: "SPUN-jih-fye", src: "[T2:PM + T6]", mech: "Làm bề mặt cứng (đá, thảm, sàn, giáp) mềm đàn hồi như bọt biển để bật nhảy cao hoặc giảm chấn." }
S22_Squiggle_Quill:     { type: "Transfiguration", src: "[T6]", mech: "Biến bút lông ngỗng thành con giun ngoe nguẩy (biệt danh/nhánh của Vermiculus)." }
S23_Stealth_Sensoring:  { type: "Charm (Detection)", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Báo động ngay khi có người cải trang/tàng hình đi qua hành lang/cửa (Umbridge ếm văn phòng 1995-96)." }
S24_Steleus:            { type: "Jinx / Hex", pron: "STEH-lee-us", light: "Vòng tròn xanh lục", src: "[T6]", mech: "Gây hắt xì hơi liên hồi phá nhịp niệm chú đối thủ." }

S25_Stinging_Hex_Jinx:
  type: "Hex / Jinx" | inc: "(Unnamed)" | src: "[T1:OotP26, DH22]"
  mech: "Lực nhẹ: đau rát như ong đốt, vệt đỏ (Harry vô tình bắn trượt mặt Snape OP26). Lực tối đa: phồng rộp sưng biến dạng hoàn toàn khuôn mặt đến mức không nhận diện được danh tính nhiều giờ (Hermione bắn mặt Harry trước khi bọn Snatchers ập tới 03/1998 DH22!). Nâng cấp Hắc ám: Frequensting (vần F)."

S26_Stretching_Jinx:    { type: "Jinx", inc: "(Unnamed)", src: "[T1:HBP]", mech: "Kéo dài tay chân/cơ thể bất thường (Molly đùa Harry & Ron lớn nhanh như bị ếm bùa này)." }

S27_Stupefy:
  name: "Stunning Spell" | type: "Charm (Combat Core)" | pron: "STOO-puh-fye" | light: "ĐỎ THẪM chói lòa" | counter: "Rennervate" | src: "[T1:GoF/OotP/HBP/DH + HP Lexicon]"
  rules_4: "(1) Đánh bất tỉnh mất ý thức tức thì (khác Petrificus Totalus vẫn tỉnh!) | (2) Kháng phép ở sinh vật da dày & nửa Khổng lồ: 4 tia Stupefy của nhân viên Bộ bắn trúng Hagrid đều BẬT DỘI NGƯỢC (OotP31); Rồng cần >=6 phù thủy bắn đồng loạt (GoF19) | (3) CỘNG DỒN GÂY TỬ VONG: 4 tia trúng thẳng ngực Minerva McGonagall (19/06/1996, OotP31) suýt giết bà, phải cấp cứu St. Mungo! | (4) Chặn được vật thể bay lao tới (vô hiệu trước Avada Kedavra)."

S28_Surgito:
  type: "Counter-charm" | pron: "SUR-jee-toh" | etym: "Latin surgito (hãy tỉnh dậy)" | src: "[T3:FB2]"
  mech: "Giải bùa mê tâm trí/tình ái làm nạn nhân tỉnh táo lại (1927 Paris: Newt giải bùa mê của Queenie lên Jacob Kowalski)."

S29_Switching_Spell:
  type: "Transfiguration (Năm 3-4)" | inc: "(Unnamed)" | src: "[T1:GoF15/20, OotP]"
  mech: "Hoán đổi đồng thời 2 vật hoặc 2 bộ phận cơ thể (đòi hỏi tập trung song song: Neville làm lỗi khiến TAI MÌNH mọc gắn sang chậu XƯƠNG RỒNG!)."
```

## PHẦN T · U · V · W · X · Y · Z (`27 MỤC`)
```yaml
T01_Taboo:
  type: "Persistent National Dark Jinx" | inc: "(Unnamed)" | src: "[T1:DH9/11/20/22 + HP Lexicon]"
  mech: "Yểm lên 1 từ khóa (01/08/1997: Voldemort yểm lên chính tên 'Voldemort'). Ai đọc to từ đó lập tức: (1) Gửi thẳng tọa độ về Bộ/Snatchers; (2) PHÁ SẬP TOÀN BỘ KẾT GIỚI CẤP THẤP–TRUNG (Protego Totalum, Salvio Hexia, Repello Muggletum, Muffliato, Cave Inimicum). KHÔNG phá nổi Fidelius Charm (Tử thần chỉ bao vây ngoài cửa Grimmauld Place chứ không thấy/vào được!)."
  log:  "01/08/1997: Tottenham Court Road (Dolohov & Rowle) | 03/1998: Trong lều bảo vệ (Greyback bắt bộ ba về Phủ Malfoy) | Kingsley Shacklebolt suýt bị phục kích chết khi lỡ gọi tên (DH22)."

T02_Tarantallegra:
  name: "Dancing Feet Spell" | type: "Charm / Jinx" | pron: "ta-RON-ta-LEG-gra" | etym: "Ý tarantella + allegro" | counter: "Finite Incantatem" | src: "[T1:CoS11, OotP35]"
  mech: "Ép đôi chân co giật nhảy múa điên cuồng mất thăng bằng (khác Locomotor Wibbly làm chân mềm khuỵu!). Draco lên Harry (12/1992); Dolohov lên Neville tại Sở Bí Mật (20/06/1996)."

T03_Teacup_to_Tortoise: { type: "Transfiguration (Năm 3)", inc: "(Unnamed)", src: "[T1:PoA]", mech: "Biến tách/ấm trà thành rùa sống (lỗi: rùa còn quai cầm hoặc phun hơi nước nóng từ mũi!)." }
T04_Teeth_Straighten:   { type: "Healing / Charm", inc: "(Unnamed)", src: "[T1:GoF]", mech: "Chỉnh đều răng không cần niềng Muggle (tương cận cách bà Pomfrey thu gọn răng Hermione sau Densaugeo)." }
T05_Tentaclifors:       { type: "Transfiguration / Hex", src: "[T6:Game]", mech: "Biến đầu mục tiêu thành chùm xúc tu bạch tuộc." }

T06_Tergeo:
  name: "Wiping Spell" | type: "Charm (Cleaning/First Aid)" | pron: "TUR-jee-oh" | etym: "Latin tergeo (lau sạch)" | src: "[T1:HBP8, DH]"
  mech: "HÚT THẲNG vết máu khô, mực đổ, bụi bẩn biến mất vào đầu đũa như máy hút bụi (khác Scourgify tạo bọt xà phòng). Hermione hút máu trên mặt Harry sau khi Draco giẫm gãy mũi (09/1996) & dọn bụi Grimmauld Place (1997)."

T07_Titillando:         { type: "Hex", pron: "tih-tih-LAN-doh", src: "[T6:TCG]", mech: "Cù lét dữ dội đồng thời làm suy yếu phòng thủ (mạnh hơn Rictusempra)." }
T08_Toenail_Growing:    { type: "Hex", inc: "(Unnamed)", creator: "Severus Snape (Hoàng tử Lai)", src: "[T1:HBP12]", mech: "Móng chân mọc dài ngoằng phá rách giày/vớ (Harry lỡ thử lên Crabbe 1996-97)." }
T09_Transmogrifian:     { type: "Dark Curse (Độ xác thực tranh cãi do Lockhart kể)", inc: "(Unnamed)", src: "[T1:CoS9]", mech: "Lockhart khoác lác biết phản nguyền chữa lời nguyền tra tấn chí mạng này khi thấy Bà Norris hóa đá (thực tế Bà Norris bị mắt Basilisk)." }
T10_Trip_Jinx:          { type: "Jinx", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Làm chân tự vấp/chéo nhau ngã sấp mặt (Draco bắn lén Harry từ sau hành lang tầng 1 1996)." }
T11_Twitchy_Ears_Hex:   { type: "Hex", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Hai lỗ tai co giật rung liên hồi (bùa nghịch trước kỳ O.W.L.)." }

U01_Unbreakable_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:GoF37]"
  mech: "Yểm lên kính/bình khiến bất khả đập vỡ vật lý (Hermione ếm lọ thủy tinh nhốt Rita Skeeter lốt bọ hung để ả không dám biến lại thành người kẻo tự ép chết!)."

U02_Unbreakable_Vow:
  type: "Binding Magic Ritual" | inc: "(Thỏa thuận 3 bên)" | src: "[T1:HBP2]"
  mech: "3 vai: Người lập thề + Người nhận thề (nắm chặt tay phải) + Người kết nối (Bonder đặt đũa lên 2 bàn tay -> mỗi điều khoản quấn 1 sợi lửa mảnh đỏ rực quanh cổ tay). Phá thề = CHẾT NGAY LẬP TỨC không cứu được. Hè 1996 (Spinner's End): Snape lập 3 lời thề với Narcissa (Bellatrix làm Bonder)."

U03_Unsupported_Flight:
  type: "High Dark Magic" | inc: "(Không câu chú — Ý chí ma lực thuần)" | src: "[T1:DH4/30 + T3:Q8]"
  mech: "Bay tự do dạng người không cần chổi/thảm/thú (phá vỡ định luật 1000 năm!). Duy nhất 3 phù thủy sở hữu trong toàn vũ trụ: Lord Voldemort (phát minh, bay như khói đen 27/07/1997), Severus Snape (được truyền lại, nhảy cửa sổ bay thoát 01/05/1998) & Delphini Riddle [T3:Q8]."

V01_Ventus:             { variants: "Ventus / Ventus Duo", type: "Jinx", pron: "VEN-tus", etym: "Latin ventus (gió)", src: "[T3:FB2 + T6]", mech: "Phóng luồng gió xoáy hình nón cực mạnh đẩy ngã/thổi bụi khói (Newt tại Paris 1927; Duo lực gấp đôi)." }
V02_Vera_Verto:         { type: "Transfiguration", pron: "vair-uh VAIR-toh", move: "Gõ 3 cái lên con vật", src: "[T4:CoS Film]", mech: "Biến động vật nhỏ thành ly nước thủy tinh (đũa gãy của Ron biến Scabbers thành ly có lông & đuôi!)." }
V03_Verdillious:        { type: "Charm / Duelling", etym: "Latin viridis (xanh lục)", src: "[T6:TCG]", mech: "Phóng tia lửa xanh lục gây sát thương nhẹ (họ hàng Green Sparks)." }
V04_Verdimillious:      { variants: "+ Duo", type: "Charm (Detection/Combat)", pron: "ver-dih-MILL-ee-us", light: "Sét/Tia xanh lục", src: "[T6:PS/CoS Game]", mech: "Đẩy bật mục tiêu yếu & làm hiện nguyên hình đồ vật/công tắc bị Hắc ám che giấu." }
V05_Vermiculus:         { type: "Transfiguration", src: "[T6]", mech: "Biến vật nhỏ thành sâu/giun ngoe nguẩy." }
V06_Vermillious:        { type: "Charm (Signal/Duel)", pron: "ver-MILL-ee-us", light: "Tia lửa ĐỎ TƯƠI", src: "[T6:TCG]", mech: "Bắn tia đỏ báo vị trí khẩn (đối ứng Periculum & Green Sparks)." }
V07_Vipera_Evanesca:    { type: "Vanishment / Counter-spell", pron: "vee-PAIR-ah ev-ah-NES-kah", src: "[T4:CoS Film]", mech: "Đốt tan con rắn triệu hồi từ Serpensortia thành tro khói đen (Sách gốc Q2 Snape không đọc câu chú!)." }

V08_Vulnera_Sanentur:
  type: "Healing Counter-Curse" | pron: "vul-NEH-rah sah-NEN-tur" | etym: "Latin vulnera (vết thương) + sanentur (cầu mong chữa lành)" | creator: "Severus Snape" | src: "[T1:HBP24 (không ghi chữ) + T4:HBP Film (câu chú)]"
  mech: "Phản chú DUY NHẤT trị vết chém Sectumsempra — bắt buộc ngâm nga như bài ca trầm buồn ĐÚNG 3 LẦN LIÊN TIẾP: (1) Chặn dòng máu -> (2) Rửa sạch tà ma & kéo khép miệng vết thương -> (3) Hàn gắn mô da liền lạc. KHÔNG mọc lại bộ phận đã đứt lìa (tai George!)."

W01_Waddiwasi:
  type: "Charm / Jinx" | pron: "wah-dee-WAH-see" | src: "[T1:PoA7]"
  mech: "Bật bung vật nhỏ mềm đang nhét kẹt và bắn vọt như viên đạn tới mục tiêu (09/1993: Lupin bắn cục kẹo cao su trong ổ khóa bay thẳng vào lỗ mũi trái của Peeves!)."

W02_Washing_Up_Spell:   { type: "Charm (Household)", inc: "(Unnamed)", src: "[T1:CoS]", mech: "Khiến chén đĩa, nồi vạc trong chậu tự cọ rửa, tráng sạch & xếp khô (Molly Weasley)." }
W03_Weaponised_Library: { type: "Protective Enchantment", inc: "(Unnamed)", src: "[T3:Q8]", mech: "Kệ sách văn phòng Bộ trưởng Hermione năm 2020 — sách tự bay tấn công & giam nhốt kẻ đột nhập giải sai câu đố chữ (bảo vệ Prototype Time-Turner)." }
W04_White_Sparks_Ref:   { ref: "Baubillious (vần B)." }

W05_Wingardium_Leviosa:
  name: "Levitation Charm" | type: "Charm (Năm 1)" | pron: "Wing-GAR-dium Levi-O-sa (nhấn GAR, CẤM đọc levi-oh-SAR!)" | move: "Swish and Flick (Vẫy mượt cổ tay rồi hất nhẹ)" | creator: "Jarleth Hobart (16/07/1544)" | src: "[T1:PS10 + T2:BoS]"
  history_1544: "Hobart tưởng mình phát minh cách tự bay không chổi -> nhảy khỏi mái nhà thờ trước Chưởng lão Wizengamot, đứng lơ lửng 3 phút 0 nhích đi đâu được -> tưởng quần áo nặng quá nên cởi sạch đồ trên không -> rơi 10ft trần truồng gãy 16 cái xương (vì bùa chỉ nâng quần áo!). Lần 2 nâng mũ Chưởng lão lại lỡ nhấc luôn bộ tóc giả hói!"
  mech_and_limits: "Nâng & điều khiển quỹ đạo bay tự do đồ vật từ lông chim tới chùy Troll khổng lồ (Ron Halloween 1991). KHÔNG điều khiển mượt trực tiếp người lớn tự bay; bỏ đũa bắn phép khác vật lập tức rơi xuống (khác Levioso [HL]). Đọc sai âm dễ phản họa (như Baruffio đọc 'f'->'s' bị trâu rừng đè ngực!)."

XYZ_Canonical_Audit:
  status: "0 BÙA CHÚ CHÍNH THỐNG trong vần X, Y, Z xuyên suốt 7 sách gốc, Q8, FB, Pottermore & HP Wiki (tính tới 2026). Mọi câu chú kiểu Xylofors/Yew/Zippus đều là 100％ fanon bị chặn."
```
