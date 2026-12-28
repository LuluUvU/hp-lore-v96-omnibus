---
shard_id: "era_1926_1945_grindelwald"
scope: "ON_DEMAND"
era_lock: "1926 - 1945 (Chiến Tranh Grindelwald & Thời Học Sinh Tom Riddle)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS"]
triggers: ["ERA_1926", "Fantastic Beasts", "Grindelwald", "Newt Scamander", "MACUSA", "New York 1926", "Paris 1927", "Berlin 1932", "Bhutan", "Tom Riddle", "1938", "1943", "1945", "Rappaport", "Armando Dippet"]
timeline_locks:
  - "1926-12: Khủng hoảng Obscurus NY; 31/12/1926 Tom Riddle chào đời | 1927: Paris & Place Cachée"
  - "1930s: Pure-Blood Directory (Sacred 28) | 1932: Berlin, Walk of the Qilin (Bhutan) & vỡ Khế ước Máu"
  - "1935: Jocunda Sykes bay chổi vượt Đại Tây Dương | 1938-1945: Tom Riddle học Hogwarts (1943 mở Phòng chứa & giết nhà Riddle)"
  - "1945: Trận quyết đấu lịch sử Albus Dumbledore vs Gellert Grindelwald -> kết thúc chiến tranh"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1926_1945` (CHIẾN TRANH GRINDELWALD & TOM RIDDLE TRẺ)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Hector Fawley (1925-1939 — bị mất chức vì thiếu cứng rắn với Grindelwald) -> Leonard Spencer-Moon (1939-1948 — hợp tác chặt với Thủ tướng Muggle Winston Churchill suốt Thế chiến II & đánh bại Grindelwald)."
    us_icw_de:    "Mỹ: Chủ tịch MACUSA Seraphina Picquery (1920-1928) | Đức & ICW (1932): Bộ trưởng Đức kiêm Supreme Mugwump Anton Vogel (thân Grindelwald) -> ứng viên Liu Tao (TQ) & Vicência Santos (Brazil)."
    hogwarts_ht:  "Armando Dippet (Hiệu trưởng; Dumbledore dạy DADA 1927 [FB2] -> chuyển Trưởng khoa Biến hình thập niên 1930s-40s!)."

  02_Law_and_Enforcement:
    usa_strict:   "Mỹ áp đặt LUẬT RAPPAPORT (1790-1965) cực khắc nghiệt: CẤM tuyệt đối kết bạn/kết hôn với No-Maj; CẤM trẻ <11t giữ đũa & HS Ilvermorny phải nộp đũa lại trường mỗi hè tới 17t! Buồng tử hình Death Potion dưới tòa Woolworth."
    uk_europe:    "Lệnh cấm xuất cảnh với Newt Scamander (1927); kiểm soát gắt Đạo luật Bảo mật giữa bóng đen Thế chiến II (1939-1945) & phong trào tuyên truyền thuần chủng Sacred 28 thập niên 1930s."

  03_Magic_and_Tech_Lock:
    NEW_IN_ERA:   "1926: Sleekeazy's Hair Potion (Fleamont Potter) & chổi Cleansweep 1 | 1927: Xuất bản lần đầu 'Fantastic Beasts and Where to Find Them' (Newt Scamander) | 1929: Comet 140 (Bùa phanh Horton-Keitch) | 1935: Bay chổi vượt Đại Tây Dương | 1943: Tom Riddle mở Phòng chứa Bí mật & tạo Horcrux đầu tiên (Nhật ký/Nhẫn)."
    NOT_YET:      "CHƯA CÓ: Nimbus (1967), Firebolt (1993), Độc dược Bả Sói Wolfsbane, Lệnh cấm Phối giống Thực nghiệm (1965), Cây Liễu Roi (~1971), Lời nguyền ghế DADA (Galatea Merrythought dạy yên ổn ~50 năm tới 1945!), Bản đồ Đạo tặc, Weasleys' Wizard Wheezes."

  04_Society_and_Class_Gravity:
    ideology:     "Căng thẳng cực độ giữa lý tưởng 'For the Greater Good' (Grindelwald — phù thủy cai trị Muggle để ngăn Thế chiến hạt nhân/đại chiến) vs bảo vệ Đạo luật Bảo mật. Tại Anh, tài liệu 'Pure-Blood Directory' (Cantankerus Nott) kích động chủ nghĩa thuần chủng."
    usa_hate:     "Hội Salem Đệ Nhị (Mary Lou Barebone) rải truyền đơn săn phù thủy ngay giữa New York 1926."

  05_Economy_and_Transit:
    currencies:   "3 hệ tiền hoạt động song song: Galleon/Sickle/Knut (Anh) | Dragot/Sprink (Mỹ) | Bezant (Pháp)."
    transit:      "Tàu thủy vượt Đại Tây Dương (Newt sang NY 1926), Khóa Cảng quốc tế (tới Paris/Bhutan), xe bay MACUSA, Hogwarts Express. Quán rượu lậu ngầm: The Blind Pig (NY 1926, yêu tinh Gnarlak); Phố thương mại Pháp: Place Cachée (Paris 1927)."

  06_Hogwarts_and_Global_Schools:
    hogwarts:     "Dippet làm HT, Dumbledore (Biến hình), Horace Slughorn (Độc dược, sáng lập Slug Club thời Tom Riddle!), Galatea Merrythought (DADA), Ogg (Người giữ khóa; Hagrid làm phụ tá sau khi bị đuổi Năm 3 năm 1943!). [Lưu ý xung đột tầng nguồn: T3:FB2 có cameo Minerva McGonagall dạy năm 1927, lệch với mốc sinh 1935 ở T2:Pottermore]."
    global:       "Ilvermorny (GS Eulalie Hicks), Beauxbatons, Durmstrang (từng đuổi Grindelwald 16t)."

  07_Active_Cast_and_Factions:
    prequel_1926_32: "Newt & Theseus Scamander, Tina & Queenie Goldstein, Jacob Kowalski (No-Maj), Leta Lestrange (mất 1927), Yusuf Kama, Credence Barebone (Aurelius), Nagini (còn dạng người Maledictus 1927!), Nicolas Flamel (Paris), Albus & Aberforth Dumbledore, Gellert Grindelwald, Vinda Rosier, Bunty."
    hogwarts_1938_45: "Tom Marvolo Riddle (Slytherin, Huynh trưởng -> Thủ lĩnh Nam sinh, nhóm Knights of Walpurgis sơ khai: Avery, Lestrange, Mulciber, Nott, Rosier!), Rubeus Hagrid (Gryffindor -> đuổi học 1943), Myrtle Warren (chết 05/1943), Walburga & Orion Black, Abraxas Malfoy, Morfin & Marvolo Gaunt (1943)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Tên gọi 'Tử thần Thực tử' công khai (thời này mới là Knights of Walpurgis kín), Hội Phượng hoàng, Dấu hiệu Hắc ám trên trời, nhóm Đạo tặc, Harry/Ron/Hermione, Cây Liễu Roi, Luật bãi bỏ Rappaport (1965)!"
    rp_hooks:     "1. Truy bắt sinh vật sổng vali & điều tra Obscurus giữa New York 1926 | 2. Đột nhập Bộ Pháp thuật Pháp & cuộc họp Père-Lachaise Paris 1927 | 3. Cùng học tại Hogwarts 1942-43 cạnh học sinh mẫu mực đầy nguy hiểm Tom Riddle | 4. Chiến dịch châu Âu 1945 tiến tới quyết đấu Dumbledore vs Grindelwald."
```
