---
shard_id: "era_1998_2007_postwar_reconstruction"
scope: "ON_DEMAND"
era_lock: "1998-05-03 -> 2007-12-31 (Tái Thiết Hậu Chiến & Chế Độ Sandbox 1998+)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["ERA_1998", "hậu chiến", "tái thiết", "Kingsley Shacklebolt", "Năm 8", "N.E.W.T. 1999", "xét xử Tử thần Thực tử", "W.O.M.B.A.T.", "2007", "Sandbox 1998"]
timeline_locks:
  - "1998-05-02+: Kingsley Shacklebolt làm Bộ trưởng lâm thời -> đắc cử chính thức; giải thể Ủy ban Gốc Muggle & gỡ Taboo"
  - "1998-09 -> 1999-06: Hogwarts tái mở cửa dưới thời Hiệu trưởng Minerva McGonagall; 'Năm 8' học bù N.E.W.T. (Hermione quay lại!)"
  - "1998: Harry & Ron vào Thần Sáng ở tuổi 17 theo đặc cách chiến binh | 2000: Ron chuyển sang điều hành WWW cùng George"
  - "2002: World Cup (Egypt 450-300 Bulgaria) | 2006-03 -> 2007-06: 3 kỳ thi W.O.M.B.A.T. | 2007: Harry lên Cục trưởng Thần Sáng (26t)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1998_2007` (TÁI THIẾT HẬU CHIẾN & SANDBOX `1998+`)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_minister:  "Kingsley Shacklebolt (tạm quyền 02/05/1998 -> đắc cử dài hạn tới ~2019): lãnh đạo cuộc đại cải tổ triệt để nhất lịch sử Bộ Pháp thuật Anh."
    hogwarts_ht:  "Minerva McGonagall chính thức làm Hiệu trưởng; lời nguyền ghế DADA ĐÃ VĨNH VIỄN TAN BIẾN sau khi Voldemort chết!"
    trials_purge: "Xét xử hàng loạt tàn dư Tử thần Thực tử, Snatchers & Dolores Umbridge (án chung thân Azkaban!); riêng nhà Malfoy thoát tù nhờ hành động đảo ngược giúp Harry ở phút cuối (nhưng mất sạch uy tín cũ!)."

  02_Law_and_Enforcement:
    reforms:      "Rút sạch vĩnh viễn Giám ngục khỏi Azkaban -> thay bằng đội Thần Sáng luân phiên canh giữ (trong thập niên 2000). Xóa bỏ toàn bộ luật phân biệt thuần chủng (Hermione trực tiếp cải tổ ở Sở Sinh vật -> DMLE!), xóa sổ Ủy ban Gốc Muggle & bãi bỏ Sắc lệnh thời chiến."
    auror_waiver: "Kingsley đặt đặc cách: bất kỳ ai từng chiến đấu tại Trận chiến Hogwarts đều được tuyển thẳng đào tạo Thần Sáng không cần bằng N.E.W.T. (Harry, Ron, Neville ban đầu)."

  03_Magic_and_Tech_Lock:
    NEW_STATUS:   "Phòng Yêu Cầu cháy rụi gần hết đồ cũ (02/05/1998); toàn bộ Horcrux đã hủy; Đũa Cơm nguội nằm yên trong mộ Dumbledore [T1] (Harry dùng lại đũa gỗ nhựa ruồi đã sửa!)."
    AVAILABLE:    "Bả Sói Wolfsbane, Firebolt, WWW phát triển rực rỡ (#93 Hẻm Xéo), kỳ thi đại chúng W.O.M.B.A.T. (2006-07)."
    NOT_YET:      "CHƯA CÓ: Firebolt Supreme (2014), công khai 2 True Time-Turners (Theodore Nott âm thầm nghiên cứu/chế tạo cho Lucius trong giai đoạn này -> TUYỆT MẬT!), The Calamity (2019), Delphini lộ diện (2020 — bé đang lớn bí mật ở nhà Euphemia Rowle!)."

  04_Society_and_Class_Gravity:
    atmosphere:   "Vừa giải phóng nhẹ nhõm vừa mang sang chấn mất mát nặng nề (hơn 50 người ngã xuống tại Hogwarts; George mất anh sinh đôi Fred & tai trái; Teddy Lupin mồ côi được bà ngoại Andromeda nuôi & Harry làm cha đỡ đầu!)."
    social_rift:  "Xã hội tranh luận gay gắt giữa tha thứ hòa giải vs trừng phạt con em gia đình thuần chủng cũ (Slytherin chịu ánh mắt dè chừng)."

  05_Economy_and_Transit:
    recovery:     "Hẻm Xéo & Hogsmeade tái thiết nhộn nhịp trở lại; Weasleys' Wizard Wheezes thành đế chế kinh doanh (Ron gia nhập cùng George năm 2000); tiệm Ollivander & Quán Cái Vạc Lủng (sau do Hannah Abbott quản lý) phục hồi."

  06_Hogwarts_and_Global_Schools:
    eighth_year:  "Niên học 1998-1999: Tòa lâu đài được tu sửa thần tốc; mở lớp học bù cho các học sinh bỏ dở năm 1997-98 (Hermione là thành viên duy nhất trong Trio quay lại học trọn Năm 7 thi N.E.W.T.!)."
    staff_shift:  "McGonagall lên HT -> cần giáo sư Biến hình & DADA cố định mới; Slughorn ở lại dạy Độc dược một thời gian; Sprout chuyển giao dần sang Neville Longbottom (~2008)."

  07_Active_Cast_and_Factions:
    career_paths: "Harry (Thần Sáng 1998 -> Cục trưởng Thần Sáng 2007) | Ron (Thần Sáng 1998-2000 -> WWW) | Hermione (N.E.W.T. 1999 -> Sở Kiểm soát Sinh vật cải thiện quyền Gia tinh -> DMLE) | Ginny (đội nữ Holyhead Harpies -> phóng viên thể thao Daily Prophet) | Percy (Trưởng Sở Giao thông Pháp thuật) | Neville (Thần Sáng ngắn hạn -> GS Thảo dược, cưới Hannah Abbott) | Luna (nhà nghiên cứu sinh vật -> cưới Rolf Scamander) | Draco (cưới Astoria Greengrass, tách khỏi tư tưởng thuần chủng của cha)."
    remnants:     "Tàn dư Tử thần Thực tử bỏ trốn ẩn náu (mục tiêu truy quét của Thần Sáng!), các gia tộc cũ mất quyền lực & chợ đen Hẻm Xoay."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Sự kiện QWC 2014, London Five (2016), The Calamity (2019), Delphini & Time-Turner (2020) — mọi người không hề biết Delphini tồn tại!"
    rp_hooks:     "1. Đời sống 'Năm 8' học bù N.E.W.T. chữa lành vết thương hậu chiến tại Hogwarts 1998-99 | 2. Chiến dịch Thần Sáng truy quét tàn dư Tử thần Thực tử & buôn lậu cổ vật Hắc ám | 3. Đấu trí chính trị tại Bộ cải cách quyền Gia tinh/Người sói/Yêu tinh | 4. Điều tra lén xưởng nghiên cứu thời gian bí mật của Theodore Nott!"
```
