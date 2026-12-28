---
shard_id: "idx_culture_econ"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
triggers: ["giá cả", "Price_Unit", "nghề nghiệp", "bệnh lý", "đồng phục", "cấm túc", "câu đố", "mật khẩu", "Quidditch", "chổi bay", "báo chí", "Beedle", "Weasleys' Wizard Wheezes", "Honeydukes", "ẩm thực", "/inv", "/dev", "/spark"]
---

# MỤC LỤC KINH TẾ, Y TẾ, HỌC ĐƯỜNG VI MÔ, VĂN HÓA & THỂ THAO (`08_culture_econ/` — 7 TỆP)

| Đường dẫn tệp | Nội dung & Triggers trọng điểm (Đồng bộ `RP_ENGINE v9.5_CORE`) |
| :--- | :--- |
| `08_culture_econ/cul_econ_careers_maladies.md` | Sổ cái giá cả đa thời kỳ (`Price_Unit` G/S/K ↔ `£`, cú sập giá 1991–1992), 40+ nghề nghiệp (O.W.L./N.E.W.T., đào tạo, thu nhập) & 40+ bệnh lý/lời nguyền St. Mungo. |
| `08_culture_econ/cul_hogwarts_daily_rules_uniforms_detention.md` | Quy chuẩn đồng phục & cá tính ăn mặc NPC, 4 đồng hồ cát Điểm Nhà, 6 mô-típ Cấm túc (Filch, Snape, McGonagall, Hagrid, bút máu Umbridge, Carrows), 20 câu đố tháp Ravenclaw & mật khẩu 4 Nhà. |
| `08_culture_econ/cul_hogwarts_ecosystem_gossip_inventories.md` | Kho biến cố học đường ngẫu nhiên cho `WORLD-PULSE` (4 làn & `Mundane_Glitch`), tin đồn `3-Hop Rumor` hành lang, và dữ liệu rương đồ / sổ quỹ Gringotts / sách Khu Vực Cấm phục vụ trực tiếp cho `/inv`, `/dev` & `/spark`. |
| `08_culture_econ/cul_daily_dress_tech_lexicon.md` | Đời sống thường nhật, trang phục mật mã tím–xanh lá, lỗi giả trang Muggle, lễ hội vòng đời, đồ gia dụng yểm bùa (đồng hồ 9 kim Weasley, gương nhắc nhở, *Kwikspell*) & xe hơi độ phép. |
| `08_culture_econ/cul_media_music_books.md` | Báo chí (*Daily Prophet, The Quibbler, Witch Weekly, New York Ghost*), đài *Wireless / Potterwatch*, âm nhạc (*Weird Sisters, Celestina Warbeck*), trọn 5 truyện *Beedle* (kèm bình luận Dumbledore) & thư mục 139+ sách + 17 sách Khu Vực Cấm. |
| `08_culture_econ/cul_shops_food_objects.yaml` | Danh mục mặt hàng *Weasleys' Wizard Wheezes* (*Skiving Snackboxes, WonderWitch, đồ phòng thủ*), *Zonko's*, *Honeydukes*, thực đơn ẩm thực & đồ uống (*Bia bơ, Firewhisky, rượu mật ong, Gamp's Old Gregarious*). |
| `08_culture_econ/cul_quidditch_brooms_games.md` | Lịch sử 1.000 năm Quidditch, 6 trò chổi cổ châu Âu, *Quodpot* Mỹ, thông số các đời chổi đua (1107 → *Oakshaft 79* → *Nimbus* → *Firebolt*), 13 đội Anh–Ireland, 13 tuyệt kỹ, 700 lỗi, World Cup 1473/1994/2014 & trò chơi bàn (*Cờ phù thủy, Gobstones, Exploding Snap*). |
