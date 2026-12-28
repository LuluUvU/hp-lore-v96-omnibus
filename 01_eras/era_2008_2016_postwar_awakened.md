---
shard_id: "era_2008_2016_postwar_awakened"
scope: "ON_DEMAND"
era_lock: "2008-09-01 -> 2016-12-31 (Thế Hệ 10 Năm Hậu Chiến · Magic Awakened & QWC 2014)"
source_layers: ["T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_2008", "Magic Awakened", "2008", "2014", "QWC 2014", "Patagonia", "Teddy Lupin", "Victoire Weasley", "James Sirius", "London Five", "Ivy Warrington", "Daniel Page", "Cassandra Vole"]
timeline_locks:
  - "2008-09-01 [T6:MA]: 10 năm sau Trận chiến Hogwarts — lứa học sinh mới (Ivy, Daniel, Lottie, Robyn, Kevin, Cassandra)"
  - "2011-2012 [T6:MA]: Intercontinental Wizard's Cup (Hogwarts - Mahoutokoro - Ilvermorny)"
  - "2014-04-12 -> 2014-07-11 [T2:PM]: Quidditch World Cup 2014 (Sa mạc Patagonia, Argentina — Bulgaria 170-60 Brazil)"
  - "2014-07-08 / 07-31: Bài báo hội ngộ D.A. & sách bôi nhọ của Rita Skeeter | 2015-09-01: James Sirius vào Gryffindor"
  - "2016 [T6:WU]: Vụ mất tích bí ẩn 'Nhóm 5 Người London' (The London Five)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_2008_2016` (10 NĂM HẬU CHIẾN · `MAGIC AWAKENED` & `QWC 2014`)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_govt:      "Kingsley Shacklebolt vẫn làm Bộ trưởng Bộ Pháp thuật Anh. Harry Potter là Cục trưởng Thần Sáng (từ 2007); Hermione Granger thăng tiến lên Phó Trưởng Sở DMLE (2014); Percy Weasley là Trưởng Sở Giao thông Pháp thuật."
    hogwarts_ht:  "Minerva McGonagall tiếp tục giữ chức Hiệu trưởng trong thời kỳ hòa bình thịnh vượng nhất suốt nhiều thập kỷ."

  02_Law_and_Enforcement:
    climate:      "Hòa bình, luật pháp bình đẳng ổn định; các gia tộc thuần chủng bảo thủ không còn thống trị Bộ nhưng định kiến cá nhân ở lớp trẻ (như nhà Vole/Lestrange/những gia đình hậu chiến) vẫn âm ỉ. Năm 2016 [T6:WU]: Bộ điều tra vụ mất tích 5 phù thủy 'London Five' nhưng sau bị xếp hồ sơ do thiếu ngân sách/manh mối."

  03_Magic_and_Tech_Lock:
    NEW_IN_ERA:   "Chổi đua Firebolt Supreme (2014, tuyển Bulgaria) | Môn ngoại khóa Field Studies (Archibald Eagleton & Luna Scamander [MA]) | Bộ dược phẩm Cole's Concoctions (Astrid Cole [MA]) | Giải Intercontinental Wizard's Cup (2011-12)."
    NOT_YET:      "CHƯA CÓ: The Calamity (chỉ bùng phát năm 2019!), Hermione làm Bộ trưởng (~2019-20), Albus/Scorpius/Rose nhập học (01/09/2017!), biến cố Delphini (2020)."

  04_Society_and_Class_Gravity:
    culture:      "Thế hệ học sinh sinh ra ngay trước/sau Chiến tranh 2 (như khóa 2008) lớn lên dưới bóng ký ức cha mẹ về Voldemort; các anh hùng D.A. nay bước sang tuổi 34 (2014 — Harry có sợi bạc trên tóc đen & vết cắt mới trên gò má phải từ nghề Thần Sáng; Ron hơi thưa tóc đỏ!)."
    media:        "Rita Skeeter vẫn cầm bút gắt (bài 08/07/2014 & sách 'Dumbledore's Army: The Dark Side of the Demob' 31/07/2014); Ginny Potter là phóng viên thể thao hàng đầu."

  05_Economy_and_Transit:
    global_event: "Tháng 4–7/2014: Cúp Quidditch Thế giới lần thứ 427 tại Sa mạc Patagonia (Argentina) quy tụ hàng trăm nghìn phù thủy toàn cầu; Giải Gobstones Quốc gia tại Birmingham (07/2014)."

  06_Hogwarts_and_Global_Schools:
    staff_2008_12: "Minerva McGonagall (HT), Neville Longbottom (Thảo dược & Chủ nhiệm Gryffindor), Filius Flitwick (Bùa), Rubeus Hagrid (CoMC), Sybill Trelawney (Tiên tri), Cuthbert Binns (thay tạm 2009-10: Jakub Gorski [MA]), Clodagh Dromgoole (Runes 2010-11, thay: Elspeth MacGillony [MA]), Concordia Rowle (Muggle Studies [MA]), Kate Brindlemore (DADA), Archibald Eagleton (Field Studies)."

  07_Active_Cast_and_Factions:
    ma_2008_12:   "[T6:MA] Học sinh khóa 2008: Ivy Warrington (vụ mất tích ngày khai giảng), Daniel Page, Lottie Turner, Robyn Thistlethwaite (mẹ từng học trường phép Trung Quốc!), Kevin Farrell, Cassandra Vole, Colby & Fischer Frey; lương y Astrid Cole; ma tranh Gossamer."
    nextgen_kids: "Teddy Lupin (sinh 04/1998 -> 16t năm 2014, tóc xanh dương sáng, hẹn hò Victoire Weasley!) | James Sirius Potter (nhập học Gryffindor 01/09/2015) | Con nhỏ (chưa vào Hogwarts): Albus, Lily Luna, Rose, Hugo, Scorpius, cặp song sinh Lorcan & Lysander Scamander (con Luna & Rolf)."
    wu_2016_hook: "The London Five (2016): Riya Patel, Kit Gerrard, Timothy Hale, Genevieve Blatt & Penelope Fawley (vợ Unspeakable Grim Fawley)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Albus/Scorpius ở Slytherin (chưa nhập học!), cái chết của Astoria (08/2019), The Calamity (2019), Delphini & Cursed Child (2020)!"
    rp_hooks:     "1. Nhập học khóa 2008 [MA] giải bí ẩn mất tích của Ivy Warrington & thử thách Field Studies | 2. Tham dự Intercontinental Wizard's Cup 2011-12 giữa Hogwarts–Mahoutokoro–Ilvermorny | 3. Đi xem & tác nghiệp tại Quidditch World Cup 2014 Patagonia giữa hội ngộ D.A. | 4. Điều tra sớm vụ mất tích bí ẩn The London Five (2016)!"
```
