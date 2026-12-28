---
shard_id: "z04_hogsmeade_uk_villages"
scope: "ON_DEMAND"
era_lock: "990s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T6:GAMES-PARKS"]
triggers: ["Hogsmeade", "Ba Cây Chổi", "Đầu Heo", "Công tước Mật", "Honeydukes", "Zonko", "Lều Hét", "Godric's Hollow", "Hang Sóc", "Lovegood", "Thái ấp Malfoy", "Shell Cottage", "St Oswald", "/map"]
timeline_locks:
  - "TK 10: Hengist of Woodcroft lập Hogsmeade | 1612: Nổi loạn Yêu tinh lấy quán trọ làng làm tổng hành dinh"
  - "1971-1978: Remus Lupin hóa sói tại Lều Hét | 1982-1985: McGonagall & Elphinstone sống tại nhà nhỏ Hogsmeade"
  - "1996: Zonko đóng cửa | 1997-98: Caterwauling Charm quanh Hogsmeade; Delphini sinh tại Phủ Malfoy (~03/1998 [Q8])"
  - "2020 [T3:Q8]: Amos Diggory sống tại Viện dưỡng lão St. Oswald's"
---

# LÀNG HOGSMEADE & CÁC LÀNG HỖN HỢP · DINH THỰ PHÙ THỦY ANH QUỐC

```yaml
hogsmeade_village: # Ngôi làng DUY NHẤT 100％ phù thủy tại Anh (Cao nguyên Scotland)
  rules:        "HS Năm 3+ có chữ ký giám hộ mới được đi các cuối tuần quy định. 1997-98 đặt bùa Caterwauling & Anti-Disapparition."
  canon_1990s_shops:
    Three_Broomsticks: "Madam Rosmerta (bị Draco Imperio 1996-97); Bia bơ nóng 2S, rượu mật ong, Firewhisky, phòng họp kín."
    Hogs_Head:         "Aberforth Dumbledore (hôi mùi dê, mắt xanh hệt Albus); bẩn tối, khách trùm mũ (trứng rồng 1992, lập D.A. 10/1995); chân dung Ariana trên lò sưởi -> hầm nối Phòng Yêu Cầu (1998)."
    Honeydukes:        "Ambrosius Flume & vợ; Bertie Bott's, Ếch Sô-cô-la, Bút lông đường, Cockroach Clusters, Acid Pops, Fizzing Whizzbees, kẹo máu; hầm rượu nối tượng One-Eyed Witch."
    Other_Shops:       "Zonko's Joke Shop (đóng cửa 1996) | Dervish & Banges (sửa đồ phép) | Gladrags Wizardwear (vớ dị, có chi nhánh London & Paris) | Scrivenshaft's Quill Shop | Madam Puddifoot's Tea Shop (trà hồng sến hẹn Valentine 14/02/1996) | Bưu điện Cú (200-300 cú xếp màu theo tốc độ) | Ga Hogsmeade."
    Outskirts:         "Lều Hét (Shrieking Shack — đồn ma ám nhất Anh, thực chất là nơi Lupin hóa sói 1971-78, Voldemort đóng quân 02/05/1998) | Hang đá trên núi (Sirius & Buckbeak trốn 1994-95) | Nhà nhỏ McGonagall & Elphinstone (1982-85)."
  extended_1890s_HL_shops: "Ollivanders (chi nhánh Hogsmeade) | J. Pippin's Potions (từ 1753, Parry Pippin) | Dogweed & Deathcap (cây nguy hiểm) | The Magic Neep | Brood & Peck | Tomes & Scrolls | Spintwitches Sporting Needs | Haunted Hogsmeade Shop (Fastidio) | Ceridwen's Cauldrons | Dominic Maestro's Music | Flutes & Lutes | Fickle Fabrics | Madam Snelling's | McHavelock's | Brews & Stews | Confiserie d'André | Rosa Lee Teabag | Steepley & Sons | Hogsmeade Graveyard | WWN HQ."

british_villages_and_estates:
  godrics_hollow: # West Country — làng hỗn hợp cổ đặt theo Godric Gryffindor
    residents:  "Ignotus Peverell, nhà Potter, Bowman Wright (Snitch Vàng), Bathilda Bagshot, nhà Dumbledore."
    sites:      "Tàn tích nhà Potter (vô hình trước Muggle, biển gỗ chằng chữ ký) | Đài tưởng niệm nhà Potter (Muggle thấy đài liệt sĩ) | Nghĩa trang Nhà thờ St. Jerome (mộ Ignotus khắc dấu Bảo bối; mộ James-Lily; mộ Kendra-Ariana; [T3:Q8] trận đấu cuối chống Delphini đêm 31/10/1981!) | Nhà Bathilda Bagshot (Nagini ẩn trong xác bà phục kích Noel 1997)."
  ottery_st_catchpole: # Devon, Tây Nam Anh — làng hỗn hợp
    The_Burrow: "Hang Sóc (Weasley): nhiều tầng nghiêng ngả giữ bằng phép, 4 ống khói, vườn Gnome, ma xó gác mái, Đồng hồ gia đình 9 kim (Home/School/Work/Lost/Hospital/Prison/Mortal Peril); Trụ sở Hội Phượng hoàng #2 (1996-97)."
    Lovegood:   "Nhà hình trụ đen như quân Xe trên đồi; bảng 'The Quibbler / Keep Off the Dirigible Plums'; gốc Snargaluff & cây mận Dirigible; phòng Luna vẽ mặt bạn bè nối chữ 'friends' vàng; sừng Erumpent nổ tan nóc 12/1997."
    Neighbors:  "Gia đình Diggory (Amos & Cedric), gia đình Fawcett, Đồi Stoatshead (Khóa Cảng Cúp Thế giới 1994)."
  malfoy_manor: # Wiltshire — Thái ấp quý tộc Norman cổ
    details:    "Cổng sắt hóa khói đi xuyên, hàng rào thủy tùng, đàn CÔNG BẠCH TẠNG ngoài bãi cỏ; Phòng khách đèn chùm pha lê (Dobby thả rơi 03/1998); Hầm ngục giam Luna/Ollivander/Griphook/Dean/Harry/Ron; kho giấu đồ Hắc ám DƯỚI SÀN phòng khách. [T3:Q8] Nơi Delphini sinh bí mật (~03/1998) & Draco giấu True Time-Turner. (Chú ý lịch DH: hơi lệch giữa mật khẩu Potterwatch tháng 3 vs kỳ Phục sinh 12/04/1998)."
  shell_cottage: "Ngoại ô Tinworth (Cornwall, ven Đại Tây Dương) · Nhà tranh lợp vỏ sò của Bill & Fleur · Fidelius (Bill tự giữ bí mật!) · Mộ gia tinh Dobby ('Here lies Dobby, a free elf') · Nơi lên kế hoạch đột nhập Gringotts (03-04/1998)."
  other_sites:  "Budleigh Babberton (ngôi nhà Muggle Slughorn mượn hè 1996) | St. Oswald's Home for Old Witches and Wizards [T3:Q8] (Viện dưỡng lão nơi Amos Diggory ở 2020 & Delphini đóng giả cháu gái) | Mould-on-the-Wold (quê cũ nhà Dumbledore) | Upper Flagley | Chudley | Somerset (Khu bảo tồn Snidget Modesty Rabnott) | Devon (nhà ẩn dật của vợ chồng Flamel 665t)."
```
