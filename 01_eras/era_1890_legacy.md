---
shard_id: "era_1890_legacy"
scope: "ON_DEMAND"
era_lock: "1890 - 1925 (Thời Đại Hogwarts Legacy · Hậu Victoria & Thế Chiến I)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T6:GAMES-PARKS"]
triggers: ["ERA_1890", "Hogwarts Legacy", "1890", "Phineas Nigellus", "Ranrok", "Rookwood", "Sebastian Sallow", "Ominis Gaunt", "Ma thuật Cổ đại", "Eloise Mintumble", "1899", "Ariana", "Henry Potter"]
timeline_locks:
  - "1865-1903: Faris 'Spout-Hole' Spavin làm Bộ trưởng (38 năm!) | 1890-91: Nổi dậy Ranrok & Victor Rookwood"
  - "1892: Đại nổi loạn Sasquatch (Mỹ) | 1899: Thảm họa thời gian Eloise Mintumble & bi kịch Ariana Dumbledore"
  - "1903-1912: Venusia Crickerly (chết vì Mandrake 1912) | 1912-1923: Archer Evermonde (Thế chiến I)"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1890_LEGACY` (`1890–1925` · VICTORIA & CAO NGUYÊN SCOTLAND)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Faris 'Spout-Hole' Spavin (1865-1903, tại vị 38 năm!) -> Venusia Crickerly (1903-1912, cựu Thần Sáng, mất vì tai nạn Mandrake) -> Archer Evermonde (1912-1923, cấm phù thủy Anh giúp Muggle trong Thế chiến I — bị cụ cố Henry Potter phản đối công khai!) -> Lorcan McLaird (1923-1925)."
    hogwarts_ht:  "Phineas Nigellus Black (1847-1925 — cụ tổ nhà Black, Hiệu trưởng bị ghét nhất lịch sử; năm 1890 ra lệnh HỦY MÙA GIẢI QUIDDITCH Hogwarts sau tai nạn của 1 thuần chủng!)."
    crises:       "1890-91: Cuộc nổi dậy vũ trang của Yêu tinh cực đoan Ranrok liên minh băng Victor Rookwood | 1892: Đại nổi loạn Sasquatch tại Mỹ | 1899: Thảm họa thời gian Eloise Mintumble & mùa hè đẫm máu của nhà Dumbledore + Grindelwald tại Godric's Hollow."

  02_Law_and_Enforcement:
    active_laws:  "Đạo luật Bảo mật (1692), 3 Lời nguyền Cấm (1717), Azkaban (1718), 3 Phân bộ Grogan Stump (1811), Bùa Dấu Vết The Trace (1875), Luật Rappaport tại Mỹ (1790-1965)."
    enforcement:  "Sĩ quan Ruth Singer trực Hogsmeade (1890); năm 1894 cấm bắn tên ăn mừng Quidditch; từ 1896 không ai gian lận O.W.L. trót lọt; sau 1899 Bộ đóng băng thí nghiệm du hành thời gian xa."

  03_Magic_and_Tech_Lock:
    ACTIVE_ERA_SPECIALS: "Ma thuật Cổ đại (Ancient Magic — invoked/imbued, học sinh 'nở muộn' Năm 5 thấy vết khói xanh & kho Keepers) | Bùa cổ Levioso [HL] | Độc dược Edurus, Focus, Maxima, Thunderbrew, Wiggenweld (Yarrow), Invisibility (1 phút) | Túi Nab-sack & Vivarium | Mạng 86 ngọn Lửa Floo Cao nguyên."
    NOT_INVENTED_YET:
      - "CHƯA CÓ: Chổi Cleansweep (1926), Comet (1929), Nimbus (1967), Firebolt (1993) — thời này dùng Oakshaft 79 (1879), Moontrimmer (1901) & chổi tốc độ vừa!"
      - "CHƯA CÓ: Độc dược Sleekeazy (1926), Wolfsbane (sau 1975), Chụp tai cách âm Thảo dược (1890s GS Garlick nhét BÔNG GÒN vào tai xử lý Mandrake!), Bùa của Hoàng tử Lai (1970s), Quidditch World Cup hiện đại hay Weasleys' Wizard Wheezes."
      - "Cây Liễu Roi (Whomping Willow) CHƯA ĐƯỢC TRỒNG (~1971 mới trồng!)."

  04_Society_and_Class_Gravity:
    atmosphere:   "Hậu Victoria trang trọng nhưng rạn nứt giai cấp: quý tộc thuần chủng (Black, Gaunt) coi thường gốc Muggle & Yêu tinh; Yêu tinh căm phẫn bị tước quyền dùng đũa từ 1631 nên nhóm cực đoan Ranrok bùng nổ; săn trộm sinh vật (Poachers) hoành hành Cao nguyên."

  05_Economy_and_Transit:
    transit:      "Hogwarts Express (1827-35) & Sân ga 9¾ (1849-55) đã vận hành; xe ngựa bay Thestral, Mạng Floo, chổi đời cũ; vượt Đại Tây Dương phải đi TÀU THỦY (mãi 1935 mới bay chổi vượt biển!)."
    local_hubs:   "11 làng Cao nguyên Scotland (14 vùng Highlands: Aranshire, Bainburgh, Brocburrow, Cragcroft, Feldcroft, Irondale, Keenbridge, Lower/Upper Hogsfield, Marunweem, Pitt-Upon-Ford) + Hogsmeade 1890s (J. Pippin's 1753, Dogweed & Deathcap, Brood & Peck, Spintwitches, Ba Cây Chổi của Sirona Ryan!)."

  06_Hogwarts_and_Global_Schools:
    staff_1890:   "Phineas Nigellus Black (HT), Matilda Weasley (Phó HT/Biến), Abraham Ronen (Bùa/Sly), Aesop Sharp (Dược/cựu Auror), Dinah Hecat (DADA/cựu Bất khả ngôn), Mirabel Garlick (Thảo dược), Satyavati Shah (Thiên văn), Bai Howin (môn Beasts — chưa đổi tên thành CoMC!), Mudiwa Onai (Tiên tri/cựu GV Uagadou), Chiyo Kogawa (Bay/cựu HS Mahoutokoro), Eleazar Fig (Lý thuyết PT), Cuthbert Binns (Lịch sử), Gladwin Moon (Giám thị), Agnes Scribner (Thủ thư), Noreen Blainey (Y tá)."
    student_note: "Albus Dumbledore nhập học Hogwarts năm 1892 (tốt nghiệp 1899 với loạt giải Barnabus Finkley & Huy chương Vàng Cairo!)."

  07_Active_Cast_and_Factions:
    factions:     "Ranrok's Loyalists | Rookwood's Gang (Ashwinders & Poachers) | The Keepers (4 chân dung Tudor) | Gia tộc Sallow & Gaunt (Ominis)."
    peers_1890:   "Sebastian & Anne Sallow (Feldcroft), Ominis Gaunt (mù bẩm sinh, Xà khẩu, chán ghét Hắc thuật!), Poppy Sweeting (Hufflepuff), Natsai Onai (Gryffindor từ Uagadou), Amit Thakkar, Imelda Reyes, Leander Prewett, Garreth Weasley, Deek (gia tinh Phòng Yêu Cầu)."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Voldemort (chưa sinh tới 1926!), Tử thần Thực tử, Hội Phượng hoàng, Cây Liễu Roi, Độc dược Bả Sói, Cleansweep/Nimbus/Firebolt, Bản đồ Đạo tặc, Harry/Ron/Hermione!"
    rp_hooks:     "1. Học sinh chuyển cấp Năm 5 'nở muộn' điều tra kho Ma thuật Cổ đại | 2. Giải oan/truy vết kẻ thật sự nguyền Anne Sallow (Victor Rookwood) | 3. Săn lùng băng Poachers cứu sinh vật 11 làng Cao nguyên | 4. Mùa hè định mệnh 1899 tại Godric's Hollow (Albus, Aberforth, Ariana & Grindelwald!)."
```
