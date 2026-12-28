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
