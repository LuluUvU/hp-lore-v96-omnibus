---
shard_id: "z02_hogwarts_grounds"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["khuôn viên", "chòi Hagrid", "Nhà kính", "Liễu Roi", "Sân Quidditch", "Tháp Cú", "Hồ Đen", "Rừng Cấm", "mộ Dumbledore", "/map"]
timeline_locks:
  - "1971: Trồng Cây Liễu Roi che miệng hầm Lều Hét cho Remus Lupin"
  - "1992-09-01: Xe bay Ford Anglia đâm Liễu Roi rồi chạy hoang vào Rừng Cấm"
  - "1997-06: An táng Albus Dumbledore bên bờ Nam Hồ Đen (Voldemort cạy mộ 03/1998)"
---

# KHUÔN VIÊN NGOÀI HOGWARTS (`GROUNDS`), 7 NHÀ KÍNH, `HỒ ĐEN` & `RỪNG CẤM`

```yaml
hogwarts_outer_grounds:
  hagrids_hut_and_patch: "Chòi gỗ 1 phòng ở bìa bãi cỏ gần Rừng Cấm: trần treo thịt hun khói & gà trĩ, nỏ & ủng cao su ngoài cửa, chó săn Fang, lò sưởi lớn, vườn bí rợ khổng lồ (Hagrid ếm Engorgio dịp Halloween). Bị Thorfinn Rowle phóng lửa `Incendio` đốt 30/06/1997."
  greenhouses_1_to_7:    "Tách rời ngoài bãi cỏ [T1:Sách gốc] vs nối cánh mái kính vào Hành lang Bùa chú [T4:Phim & HL]. Greenhouse 1 (Năm 1) -> Greenhouse 3 (khóa kín, cây nguy hiểm: Mandrake, Bubotuber, Venomous Tentacula, Snargaluff, Hoa Tán Dù) -> Greenhouse 4..7 + Outskirts Greenhouse + Herbology Store + Vegetable patch."
  whomping_willow:       "Trồng ~1971 trên miệng hầm Lều Hét để cách ly Remus Lupin trăng tròn. Điểm huyệt bất động: cái mấu sần nhỏ sát gốc (chọc gậy dài hoặc Crookshanks nhấn). Lịch sử: Davey Gudgeon suýt mù mắt -> cấm lại gần; Ford Anglia đâm 01/09/1992 (Sprout phải băng bó nẹp cành!); Nimbus 2000 vỡ tan 11/1993."
  quidditch_pitch:       "Hình bầu dục 500 × 180 feet (~152 × 55m), 3 vòng gôn vàng cao 50ft (~15m) mỗi đầu, khán đài cao dựng cờ 4 Nhà, phòng thay đồ & phòng bóng. Vòng 3 Tam Pháp Thuật (06/1995) cải tạo thành Mê cung hàng rào cao 20ft (chứa Skrewt, Boggart, Limbo Mist, Sphinx, Acromantula)."
  owlery_west_tower:     "Tháp đá tròn không cửa kính trên vách đá phía Tây, gió lùa lạnh buốt, đầy phân cú, rơm & xương chuột — chỗ ở của hàng trăm con cú trường & cú học sinh."

black_lake_ecosystem:
  geography:      "Hồ nước ngọt cực sâu, lạnh quanh năm ở chân vách đá lâu đài; nối cửa ngầm với Phòng chứa Bí mật & nhìn xuyên qua cửa kính hầm Slytherin."
  inhabitants:    "Mực Khổng lồ (Giant Squid — hiền lành, thích nướng bánh mì, cứu Dennis Creevey 1994) | Làng đá tộc Người cá Scotland Selkies (thủ lĩnh Merchieftainess Murcus — sân Vòng 2 Tam Pháp Thuật 24/02/1995) | Bầy thủy quái Grindylow | Hippocampus | Kelpie [HL/MA]."
  white_tomb:     "Ngôi mộ cẩm thạch trắng của Albus Dumbledore đặt bên bờ Nam Hồ Đen (lễ tang 06/1997; Voldemort cạy nắp cướp Đũa Cơm nguội tháng 03/1998; Harry trả lại Đũa Cơm nguội sau trận chiến [T1])."

forbidden_forest_territories:
  access_rule:    "Nghiêm cấm học sinh bước vào (ngoại lệ: tiết CoMC ven rừng & cấm túc cùng Hagrid)."
  zones_and_factions:
    Centaurs:     "Lãnh địa đàn Nhân mã (Magorian, Bane, Ronan; Firenze trước 1996) — cực kỳ thù địch người xâm phạm (lôi Umbridge đi 06/1996)."
    Acromantula:  "Hố sâu mạng nhện khổng lồ của gia tộc Aragog (mất 04/1997) & vợ Mosag cùng hàng trăm con cháu (tập kích lâu đài đêm 02/05/1998)."
    Other_Beasts: "Đàn Vong mã (Thestrals — kéo xe trường, Hagrid thuần dưỡng) | Bạch kỳ mã (Unicorns — bị Quirrell/Voldemort săn uống máu 1991-92) | Chó sói | Người khổng lồ Grawp (cao ~4.9m, Hagrid giấu từ 1996) | Chiếc xe bay Ford Anglia hóa hoang tự do (từ 09/1992, cứu Harry & Ron khỏi bầy nhện 05/1993) | Từng nuôi tạm Buckbeak (1994) & Fluffy (thả về Hy Lạp)."
```
