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
