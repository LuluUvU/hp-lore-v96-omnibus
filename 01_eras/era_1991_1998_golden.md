---
shard_id: "era_1991_1998_golden"
scope: "ON_DEMAND"
era_lock: "1991-07-24 -> 1998-05-02 (Kỷ Nguyên Vàng — 7 Năm Học Harry Potter)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["ERA_1991", "Golden Trio", "1991", "1992", "1993", "1994", "1995", "1996", "1997", "1998", "Harry Potter", "Tam Pháp Thuật", "Chiến tranh thứ hai"]
timeline_locks:
  - "1991-94 (Y1-3): Hòa bình bề ngoài -> bóng ma Voldemort & Sirius vượt ngục"
  - "1994-95 (Y4): World Cup 1994, Giải Tam Pháp Thuật -> Voldemort hồi sinh (24/06/1995)"
  - "1995-96 (Y5): Bộ Fudge phủ nhận, Umbridge kiểm soát Hogwarts -> Trận Sở Bí Mật (20/06/1996)"
  - "1996-97 (Y6): Chiến tranh công khai (Scrimgeour) -> Dumbledore hy sinh (30/06/1997)"
  - "1997-98 (Y7): Bộ sụp đổ (01/08/1997), Taboo, Ủy ban Gốc Muggle -> Trận chiến Hogwarts (02/05/1998)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1991_1998` (KỶ NGUYÊN VÀNG · BỘ BA HARRY–RON–HERMIONE)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Cornelius Fudge (1990-06/1996: hòa bình -> phủ nhận) -> Rufus Scrimgeour (07/1996-01/08/1997: chiến tranh -> bị tra tấn giết) -> Pius Thicknesse (08/1997-05/1998: bù nhìn Imperius của Yaxley/Voldemort)."
    hogwarts_ht:  "Albus Dumbledore (đình chỉ tạm 05/1993 McG & 04-06/1996 Umbridge; mất 30/06/1997) -> Severus Snape (1997-98, cùng Phó HT Amycus & Alecto Carrow)."
    tone_shift:   "Y1-2: kỳ ảo học đường & bí ẩn | Y3-4: bóng tối áp sát & giải đấu | Y5: chiến tranh lạnh chính trị | Y6-7: chiến tranh sinh tồn toàn diện."

  02_Law_and_Enforcement:
    laws_active:  "Đạo luật Bảo mật (1692), The Trace (1875), Lệnh Cấm Phối giống (1965), Đạo luật chống Người sói Umbridge (1993), Sắc lệnh Giáo dục #22-#29 (1995-96), Ủy ban Đăng ký Phù thủy Gốc Muggle + Bùa Taboo tên 'Voldemort' + bắt buộc nhập học Hogwarts cho con phù thủy (1997-98)."
    security:     "1993-94: Giám ngục canh cổng Hogwarts | 1995-96: Chặn xét cú & Floo | 1997-98: Snatchers tuần lùng, Caterwauling Charm quanh Hogsmeade, Mạng bồn cầu vào Bộ."

  03_Magic_and_Tech_Lock:
    ACTIVE_IN_ERA: "Wolfsbane Potion đã có (Damocles Belby) | Chổi Nimbus 2000 (91), Nimbus 2001 (92), Firebolt (93) | Weasleys' Wizard Wheezes (từ hè 1996 #93 Hẻm Xéo; Shield Hats) | Cây Liễu Roi | Bản đồ Đạo tặc | Mạng Đài Wireless & Potterwatch (1998) | 100％ tương thích khóa kỹ năng gate_skill_bands_and_spell_locks.yaml."
    DESTROYED_MID: "Hòn đá Phù thủy (06/1992) | Toàn bộ kho Time-Turner Bộ (20/06/1996) | Cặp Tủ Biến Mất & Room of Hidden Things (cháy rụi 02/05/1998)."

  04_Society_and_Class_Gravity:
    axis:         "Huyết thống & trung thành chính trị: Thuần chủng cực đoan vs Máu lai / Gốc Muggle / Kẻ phản bội dòng máu; kỳ thị Người sói (Lupin từ chức 1994), Lai Khổng lồ (bài báo Rita về Hagrid 1995), Gia tinh (S.P.E.W. 1994)."
    media_fog:    "Daily Prophet từ nguồn tin chuẩn (Y1-4) -> công cụ bôi nhọ Harry & Dumbledore (Y5) -> báo tuyên truyền chế độ Voldemort (Y7); The Quibbler thành tiếng nói sự thật (02/1996)."

  05_Economy_and_Transit:
    market_shock: "1991-92: Cú sập giá độc dược tới 80％ tại Mr Mulpepper | 1996-98: Hẻm Xéo đìu hiu, đóng cửa Zonko's, Florean & Ollivander mất tích, đồ phòng thủ giả tràn lan; WWW #93 vẫn bùng nổ."
    transit:      "Hogwarts Express, Knight Bus (11/13/15S), Floo, Portkey, Apparition (17+), chổi đua, Ford Anglia (mất vào Rừng 09/1992), Mô-tô độ của Sirius (07/1997)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:     "Đủ 23 môn học, 7 Nhà kính, Phòng Yêu Cầu; thay GV DADA mỗi năm do lời nguyền Voldemort (Quirrell -> Lockhart -> Lupin -> Crouch Jr./Moody -> Umbridge -> Snape -> Amycus Carrow). 1994-95: đón đoàn Beauxbatons & Durmstrang."

  07_Active_Cast_and_Factions:
    factions:     "Hội Phượng hoàng Đời 2 (từ 06/1995), Đoàn quân Dumbledore (từ 10/1995), Đội Thanh tra (1996), Slug Club (1996-97), S.P.E.W. vs Tử thần Thực tử, Snatchers, Giám ngục, Khổng lồ Golgomath."
    core_locks:   "Tuân thủ tuyệt đối 3 tệp khóa 06_gates_and_guardrails/gate_knowledge_secrets_y1_y4.yaml, y5_y7.yaml & gate_death_and_availability_locks.yaml!"

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Thông tin hậu chiến (Shacklebolt Bộ trưởng, rút Giám ngục, nghề nghiệp tương lai của Trio, QWC 2014, Albus/Scorpius/Delphini, True Time-Turners 2020) và kiến thức vượt mốc ngày hiện tại!"
    source_note:  "Mặc định [T1:CORE-BOOKS]; nếu User chọn chơi theo [T4:WB-FILMS] hoặc [T5:HBO-SERIES 2026], đối chiếu arc_adaptations_diff_matrix.md."
```
