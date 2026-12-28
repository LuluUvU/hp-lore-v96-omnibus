---
shard_id: "era_2017_2021_cursed_child"
scope: "ON_DEMAND"
era_lock: "2017-09-01 -> 2021-06 (Thế Hệ Kế Tiếp · Cursed Child & The Calamity)"
source_layers: ["T1:CORE-BOOKS", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["ERA_2020", "2017", "2019", "2020", "2021", "Cursed Child", "Albus Potter", "Scorpius Malfoy", "Rose Granger-Weasley", "Delphini", "Augurey", "True Time-Turner", "Blood Malediction", "The Calamity", "SOS Task Force", "TL0", "TL1", "TL2"]
timeline_locks:
  - "2017-09-01: Vĩ thanh Sân ga 9¾ — Albus & Scorpius vào Slytherin, Rose vào Gryffindor"
  - "2019-06 -> 2021 [T6:WU Opt-in]: Khủng hoảng The Calamity, Grim Fawley, SOS Task Force & The Unforgivable"
  - "2019-08 [T3:Q8]: Astoria Greengrass Malfoy qua đời vì Blood Malediction"
  - "2020-08 -> 2021-05 [T3:Q8]: Trộm Prototype Time-Turner -> TL1 -> TL2 -> 31/10/1981 Godric's Hollow -> hòa giải 2021"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_2017_2021` (THẾ HỆ CON CÁI · *CURSED CHILD* & *THE CALAMITY*)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_govt:      "Hermione Granger là Bộ trưởng Bộ Pháp thuật Anh (nhậm chức ~2019-2020, CC1.5 — kế nhiệm Kingsley Shacklebolt). Harry Potter là Trưởng Sở Thi hành Luật Pháp thuật (Head of DMLE). Ron Weasley đồng điều hành Weasleys' Wizard Wheezes; Ginny Potter là Biên tập Thể thao Daily Prophet."
    hogwarts_ht:  "Minerva McGonagall vẫn là Hiệu trưởng Hogwarts (ngoại trừ nhánh TL2 bị Dolores Umbridge chiếm ghế!)."

  02_Law_and_Enforcement:
    dual_crises:
      Cursed_Child_2020: "[T3:Q8] Tàng trữ/chế tạo Bộ Xoay Thời Gian là trọng tội tuyệt đối (Bộ tịch thu bản thử nghiệm của Theodore Nott khóa trong Thư viện Vũ khí hóa tại văn phòng Hermione)."
      Calamity_2019_21:  "[T6:WU Opt-in] Khủng hoảng The Calamity đẩy hàng loạt đồ vật/sinh vật/ký ức phù thủy (Foundables) ra thế giới Muggle -> Bộ & ICW lập Đội Đặc nhiệm Bảo mật (SOS Task Force) truy vết Grim Fawley & hội hắc ám The Unforgivable."

  03_Magic_and_Tech_Lock:
    Q8_EXCLUSIVES: "KÍCH HOẠT Framework B (sys_time_travel_dual_rules.md): Prototype Time-Turner (giới hạn 5 phút) & True Time-Turner của Draco (0 giới hạn), tạo đa dòng thời gian rẽ nhánh TL0/TL1/TL2! Weaponised Library | Blood Malediction | Trolley Witch lựu đạn bánh bí ngô | Counter-ingredient | Unsupported Flight của Delphini (người thứ 3!)."
    POLYJUICE_Q8:  "Ghi chú lệch kỹ thuật: Q8 pha Đa Quả Dịch rất nhanh trong hầm Whitehall (RP hợp lý hóa bằng việc Delphini đã ủ sẵn dịch nền từ mùa hè!)."

  04_Society_and_Class_Gravity:
    generational: "Hòa bình gần 20 năm nhưng thế hệ con cái mang nặng cái bóng huyền thoại cha mẹ: Albus Severus bị áp lực vì vào Slytherin & kém bay; Scorpius gánh tin đồn ác ý 'con trai Voldemort' & nỗi đau mất mẹ Astoria (08/2019); Draco đoạn tuyệt chủ nghĩa thuần chủng."

  05_Economy_and_Transit:
    sites_new:    "Viện dưỡng lão Pháp thuật St. Oswald's (nơi Amos Diggory sống & Delphini giả cháu gái) | Hầm ngầm Whitehall (London) | Sân ga 9¾ & Hogwarts Express (Trolley Witch phục vụ ~190 năm!) | Tiệm WWW phát đạt."

  06_Hogwarts_and_Global_Schools:
    staff_2017_21: "Minerva McGonagall (HT), Neville Longbottom (Thảo dược), Madam Rolanda Hooch (Bay), Nữ GS Độc dược 'Mắt khói' (mùa xuân 2021 [T3:Q8]); Nhân mã Bane vẫn ở Rừng Cấm (cảnh báo 'mây đen quanh Albus'!)."

  07_Active_Cast_and_Factions:
    nextgen:      "Albus Severus Potter (Sly), Scorpius Hyperion Malfoy (Sly), Rose Granger-Weasley (Gryf, Truy thủ), James Sirius Potter (Gryf), Lily Luna Potter, Craig Bowker Jr. (Sly — bị Delphini giết 2020!), Polly Chapman, Karl Jenkins, Yann Fredericks."
    antagonists:  "Delphini Riddle ('The Augurey' — giam chung thân Azkaban sau 2021) | Rodolphus Lestrange (ra tù truyền Lời tiên tri cho Delphi) | [T6:WU Opt-in]: Hội The Unforgivable & bí ẩn Grim Fawley."
    veterans:     "Harry, Ginny, Ron, Hermione, Draco Malfoy (đồng minh cứu con!), Amos Diggory (bị Confundus)."

  08_Era_Quarantine_and_Hooks:
    BRANCH_LOCK:  "BẮT BUỘC khai báo nhánh thời gian đang chơi (TL0_PRIME | TL1_ALT_RON_PADMA | TL2_ALT_VOLDEMORT_WINS | 1981_INCURSION) theo gate_knowledge_secrets_other_eras.yaml — TUYỆT ĐỐI không trộn trạng thái giữa các nhánh!"
    rp_hooks:     "1. Học đường Slytherin 2017–2020 đồng hành cùng Albus & Scorpius | 2. Điều tra vụ mất trộm Prototype Time-Turner & vạch mặt 'cháu gái' Amos Diggory | 3. Sinh tồn & đảo ngược dòng thời gian u tối TL2 (Voldemort thắng, Snape còn sống kháng chiến!) | 4. [Opt-in WU] Gia nhập SOS Task Force giải mã The Calamity & The London Five (2019-2021)."
```
