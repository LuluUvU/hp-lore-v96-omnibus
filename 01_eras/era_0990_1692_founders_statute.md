---
shard_id: "era_0990_1692_founders_statute"
scope: "ON_DEMAND"
era_lock: "0990 - 1692 (Thời Sáng lập, Trung cổ & Tiền Bảo mật)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_0990", "Sáng lập", "Founders", "Trung cổ", "Wizards' Council", "Hội đồng Pháp sư", "săn phù thủy", "1612", "1627", "1631", "1689", "1692", "Đạo luật Bảo mật"]
timeline_locks:
  - "0990s: Lập Hogwarts, Uagadou, Castelobruxo, Hogsmeade | 1269: Snidget -> Snitch Vàng | 1294: Tam Pháp Thuật"
  - "1362/1368: Cấm Quidditch cách thị trấn Muggle 50 -> 100 dặm | 1473: World Cup đầu | 1474: Gringotts"
  - "1612: Nổi loạn Yêu tinh Hogsmeade | 1627: Lập Ilvermorny | 1631: Code of Wand Use | 1689/1692: Đạo luật Bảo mật"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_0990_1692` (THỜI SÁNG LẬP → ĐẠO LUẬT BẢO MẬT)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    government:  "CHƯA có Bộ Pháp thuật Anh (1707 mới lập!) -> quản lý bởi Hội đồng Pháp sư (Wizards' Council / Warlock's Council). Lãnh đạo tiêu biểu: Barberus Bragge (1269), Burdock Muldoon (TK 14 [FB] / 1448-50 [Thẻ]), Elfrida Clagg (TK 14 [FB] / TK 17 [Thẻ]), Cordelia Misericordia."
    global:      "Cuối TK 17 thành lập Liên đoàn Pháp sư Quốc tế (ICW) để ký Đạo luật Bảo mật (1689, thực thi 1692). Bắc Mỹ chưa có MACUSA (lập 1693) -> bị lũ lính đánh thuê Scourers hoành hành."
    major_shift: "Từ chung sống công khai bên cạnh Muggle (một số gia tộc như Malfoy phục vụ triều đình/quý tộc Muggle!) chuyển sang rạn nứt dữ dội vì nạn săn phù thủy TK 14–17 -> rút vào bóng tối vĩnh viễn năm 1692."

  02_Law_and_Enforcement:
    statute:     "TRƯỚC 1692: KHÔNG có Đạo luật Bảo mật, KHÔNG có Bùa Dấu Vết (1875), KHÔNG có án chung thân 3 Lời nguyền Cấm (1717), KHÔNG có Azkaban làm nhà tù Bộ (1718 — đảo chỉ là sào huyệt của Ekrizdis TK 15!)."
    active_laws: "1362/1368: Cấm Quidditch trong 50->100 dặm quanh thị trấn Muggle | TK 14: Elfrida Clagg cấm săn chim Snidget Vàng | 1538: Cấm dùng đũa trên sân Quidditch | 1631: Code of Wand Use cấm sinh vật phi nhân giữ đũa | TK 16-17: Balfour Blane lập Ủy ban Bùa chú Thử nghiệm."

  03_Magic_and_Tech_Lock:
    NOT_INVENTED_YET:
      - "CHƯA CÓ Lumos & Nox (phát minh năm 1772 -> phải dùng đuốc, nến, đèn lồng hoặc bùa lửa!)."
      - "CHƯA CÓ Reparo (phát minh <=1754) & Bùa Nệm chổi Cushioning Charm (1820 -> cưỡi chổi cực đau ê mông/trĩ!)."
      - "CHƯA CÓ Hogwarts Express (1827-35), Sân ga 9¾ (1849-55), ống nước bồn cầu hiện đại tại Hogwarts (TK 18 -> Phòng chứa vẫn là cửa sập thô!), Đài Wireless hay Độc dược Bả Sói."
    AVAILABLE: "Bột Floo (Ignatia Wildsmith, 1227-1320) | Wingardium Leviosa (từ 1544, Jarleth Hobart) | Expelliarmus (1379, Elizabeth Smudgling) | Protego (<=1484, Hannah Cockleford) | Flame-Freezing Charm (Wendelin Quái dị TK 14) | Độc dược cổ (Linfred TK 12, Zygmunt Budge TK 16, Gunhilda chữa Đậu rồng TK 16-17) | Đũa phép lõi cũ (tóc Kelpie, râu Troll, cọng Dittany vẫn còn phổ biến!) | Chổi gỗ tần bì thô sơ."

  04_Society_and_Class_Gravity:
    tensions:    "Salazar Slytherin ly khai Hogwarts vì bất đồng tuyển gốc Muggle -> để lại Phòng chứa Bí mật. Đỉnh điểm kỳ thị Yêu tinh sau luật cấm đũa 1631 (Đại nổi loạn 1612 tại Hogsmeade) và 2 hội nghị phân loại Being/Beast vỡ trận của Muldoon & Clagg."
    muggle_view: "Phù thủy bị Muggle săn đốt ở châu Âu & Salem (1692); từ miệt thị bài Muggle TK 17 (Brutus Malfoy 1675 'Warlock at War': Mud-dipper, Dung-licker, Scum-sucker)."

  05_Economy_and_Transit:
    transit:     "Đi bộ, cưỡi ngựa, xe ngựa, thuyền buồm, Mạng Floo (từ TK 13), chổi bay thô sơ (1 tốc độ, 0 đệm!), Độn thổ."
    economy:     "Trao đổi hàng hóa (barter — đổi chổi lấy thuốc TK 12) -> Ngân hàng Gringotts mở năm 1474; giá 1 Galleon cực lớn (150G năm 1269 là gia tài khổng lồ!). Tiệm cổ: Ollivander (382 TCN), Mr Mulpepper (1106), Slug & Jiggers (1207), Cái Vạc Lủng (đầu TK 16), Cosme Acajor Paris (1614)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:    "Học sinh tự tới trường bằng chổi/ngựa/xe/Floo; chưa có hệ thống ống nước hiện đại (phù thủy xưa giải quyết tại chỗ rồi niệm Evanesco! [T2:JKR]). Hiệu trưởng cổ: 4 Nhà sáng lập -> Phyllida Spore (<1408) -> Edessa Sakndenberg (<1503) -> Fytherley Undercliffe (<1531) -> Niamh Fitzgerald (Tudor)."
    global:      "Uagadou, Castelobruxo, Beauxbatons, Durmstrang, Mahoutokoro đã hoạt động; Ilvermorny lập năm 1627 (Isolt Sayre & James Steward)."

  07_Active_Cast_and_Factions:
    notables:    "4 Nhà sáng lập | 3 anh em Peverell (TK 13) | Nicolas & Perenelle Flamel (từ ~1326) | Beedle Người Hát Rong (TK 15) | Sir Nicholas (hành hình 31/10/1492) | Nhóm The Keepers (Tudor) | Zygmunt Budge (TK 16) | Isolt Sayre, James Steward, Gormlaith Gaunt & Pukwudgie William (1620s-1635) | Brutus Malfoy (1675) | Mungo Bonham & Gunhilda de Gorsemoor."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:  "CẤM 100％: Bộ Pháp thuật Anh (1707), Azkaban nhà tù Bộ (1718), Lumos (1772), Reparo (1754), Hogwarts Express (1827), The Trace (1875), Grindelwald, Voldemort, Harry Potter!"
    rp_hooks:    "1. Mâu thuẫn 4 Nhà sáng lập & bí ẩn Salazar bỏ đi | 2. Điều tra Nổi loạn Yêu tinh 1612 tại Hogsmeade | 3. Hành trình vượt Đại Tây Dương lập Ilvermorny & đối đầu Gormlaith Gaunt (1627-35) | 4. Cuộc tranh luận sống còn trước ngày ký Đạo luật Bảo mật 1689/1692!"
```
