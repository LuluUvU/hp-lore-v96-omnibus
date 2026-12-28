---
shard_id: "sys_wandlore_allegiance_makers"
scope: "ON_DEMAND"
era_lock: "382 BC - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["đũa phép", "Wandlore", "Ollivander", "Gregorovitch", "lõi đũa", "gỗ đũa", "đổi chủ", "độ dẻo", "gãy đũa", "Spellotape", "Đũa Cơm nguội"]
timeline_locks:
  - "382 TCN: Nhà Ollivander khởi nghiệp làm đũa phép tại Anh"
  - "1614: Lập tiệm đũa Cosme Acajor tại Place Cachée, Paris"
  - "1627: Isolt Sayre & James Steward tự chế đũa tại Ilvermorny (sừng Rắn Sừng, lông Wampus)"
  - "1996: Garrick Ollivander bị bắt cóc về Phủ Malfoy (chế đũa mới cho Pettigrew & sau giải cứu làm đũa mới cho Luna 1998)"
---

# ĐŨA PHÉP HỌC (`WANDLORE`): LÕI · GỖ · CHIỀU DÀI · ĐỘ DẺO · LUẬT ĐỔI CHỦ & NGHỆ NHÂN

## I. 3 LÕI TỐI CAO OLLIVANDER (`SUPREME CORES`) & LÕI QUỐC TẾ
```yaml
supreme_cores_ollivander: # Ollivander loại bỏ lõi thứ cấp (tóc Veela, râu Troll, tóc Kelpie, cỏ Dittany, râu Kneazle)
  Phoenix_Feather:    "Hiếm nhất | Phạm vi phép rộng & đa dạng nhất nhưng chậm lộ hết tiềm năng; tính tự chủ cực cao (đôi khi tự phóng phép); kén chọn & khó chinh phục lòng trung thành nhất."
  Dragon_Heartstring: "Hiếm/Đắt | Công phá mạnh nhất, bùa rực rỡ nhất, học phép mới nhanh nhất; dễ bị lung lạc sang Hắc ám nhất & tính khí thất thường dễ gây tai nạn."
  Unicorn_Hair:       "Phổ biến nhất trong 3 lõi tối cao | Ma lực ổn định nhất quán nhất, trung thành nhất với chủ đầu tiên, khó ngã sang Hắc ám nhất; không mạnh bộc phá bằng Rồng; bỏ bê/xử lý tệ dễ 'u sầu' héo chết lõi."

regional_and_special_cores:
  Thestral_Tail_Hair:     "Cực hiếm/Nguy hiểm | Bất định, chỉ phục người thấu hiểu & chấp nhận cái chết (lõi Đũa Cơm nguội)."
  Basilisk_Horn:          "Độc bản | Chỉ 1 cây lịch sử của Salazar Slytherin (gỗ Snakewood); có thể bị ra lệnh 'ngủ đông' bằng Xà ngữ."
  Horned_Serpent_Horn:    "Hiếm (Bắc Mỹ - Isolt Sayre) | Cực mạnh, rung & ngân tông trầm khi nghe Xà ngữ hoặc cảnh báo hiểm họa; 2 đũa cùng lõi hợp lực x10 ma lực."
  Thunderbird_Tail:       "Hiếm (Bắc Mỹ - Shikoba Wolfe) | Cực uy lực, tự phóng bùa phòng vệ trước hiểm họa tâm linh; xuất sắc cho Biến hình."
  Wampus_Cat_Hair:        "Hiếm (Bắc Mỹ - Johannes Jonker, Isolt Sayre) | Lõi Mỹ mạnh mẽ."
  White_River_Spine:      "Hiếm (Bắc Mỹ - Thiago Quintana) | Bùa công phá mạnh & tao nhã; thất truyền bí quyết săn sau khi Quintana mất."
  Rougarou_Hair:          "Hiếm (Bắc Mỹ - Violetta Beauvais) | Ái lực cực mạnh với Nghệ thuật Hắc ám."
  Veela_Hair:             "Hiếm (Châu Âu) | Đỏng đảnh thất thường (Ollivander từ chối; Fleur dùng tóc bà ngoại)."
  Curupira_Hair:          "Hiếm (Nam Mỹ) | Kém ổn định, chỉ chọn phù thủy tài năng khó lường."
  African_Mermaid_Hair:   "Siêu hiếm (Châu Phi) | Tự phóng điện giật kẻ ngoài chủ nhân thật chạm vào."
  Legacy_Substandard:     "Snallygaster heartstring, Jackalope antler (Mỹ TK 17) | Râu Troll (Sir Cadogan), Râu Kneazle, Tóc Kelpie, Cánh tiên, Vỏ sò, San hô, Cọng Dittany (lỗi thời)."
```

## II. ĐẶC TÍNH `34` LOẠI GỖ ĐŨA PHÉP (Nhận biết cây đạt chuẩn: có `Bowtruckle` làm tổ!)
| Gỗ (`EN / VN`) | Độ hiếm | Đặc tính cốt lõi & Chủ nhân tương thích |
| :--- | :---: | :--- |
| **Elder** *(Cơm nguội)* | Hiếm nhất | Ma lực khổng lồ, cực kiêu kỳ, chỉ theo chủ vượt trội tuyệt đối; mang tiếng xui xẻo (*"Wand of elder, never prosper"*). |
| **Snakewood** *(Gỗ Rắn)* | Độc bản | Gỗ của Slytherin; chôn xuống đất Ilvermorny mọc thành cây có lá chữa bệnh. |
| **Yew** *(Thanh tùng)* | Siêu hiếm | Tuổi thọ nghìn năm, độc kể cả khi cây chết; quyền lực sinh-tử & đấu tay đôi; không chọn kẻ tầm thường/nhút nhát. |
| **Holly** *(Nhựa ruồi)* | Siêu hiếm | Bảo vệ, đẩy lùi cái ác, hợp người cần kiềm nóng nảy; cực xung khắc khi ghép lông Phượng hoàng nhưng ghép được thì vô địch. |
| **Cherry** *(Anh đào)* | Siêu hiếm (Âu) | Tôn sùng tối cao tại *Mahoutokoro* (Nhật); sức hủy diệt lớn (*lethal power*), ghép gân Rồng đòi hỏi tự chủ thép. |
| **Apple** *(Táo)* | Siêu hiếm | Kỵ Hắc ám; chọn người lý tưởng cao đẹp, thường giao tiếp được với sinh vật bằng ngôn ngữ bản địa. |
| **Poplar** *(Bạch dương)* | Siêu hiếm | Chính trực, nhất quán, đạo đức sáng suốt (hiếm nhất trên thống kê Wizarding World). |
| **Acacia** *(Keo)* | Hiếm | Cực bướng, từ chối phóng phép cho người ngoài chủ; giấu sức mạnh trừ chủ tài hoa; không hợp *"bangs-and-smells magic"*. |
| **Blackthorn** *(Sơn tra)* | Hiếm | Gai nhọn, cho quả ngọt sau tuyết rét; hợp chiến binh (Auror/Tử thần Thực tử); chỉ gắn kết thật sau khi cùng trải sinh tử. |
| **Black Walnut** *(Hồ đào đen)* | Hiếm | Nhạy xung đột nội tâm; **mất sạch phép nếu chủ nhân tự lừa dối bản thân**. |
| **Silver Lime** *(Bách đoạn)* | Hiếm | Rất chuộng TK 19; tối ưu cho Tiên tri (*Seer*) và *Legilimency*. |
| **Redwood** *(Hồng mộc)* | Hiếm | Cung < cầu vì tiếng mang may mắn (thực chất thu hút người vốn giỏi *"ngã đâu đứng dậy đó"*). |
| **Rosewood** *(Cẩm lai)* | Hiếm | Quý hiếm châu Âu (Fleur Delacour). |
| **Sugar Maple / Tamarack** | Hiếm (Mỹ) | Gỗ quý Bắc Mỹ. |
| **Willow** *(Liễu)* | Khá hiếm | Chữa lành mạnh, đỉnh cao phép Không lời; chọn người tiềm năng lớn nhưng tự ti thầm kín. |
| **Cedar** *(Tuyết tùng)* | Khá hiếm | Kiên định, tinh tường, trung thành hiếm có (*Gervaise Ollivander: "chẳng ai lừa nổi kẻ cầm gỗ tuyết tùng"*). |
| **Aspen** *(Sồi trắng)* | Khá hiếm | Trắng như ngà; hợp đấu sĩ & nhà cách mạng. |
| **Hornbeam** *(Gỗ Trăn)* | Khá hiếm | Hợp người có 1 đam mê/tầm nhìn ám ảnh sâu sắc (Viktor Krum, Garrick Ollivander). |
| **Hawthorn** *(Táo gai)* | Khá hiếm | Nghịch lý (hoa chữa bệnh, cành mùi cái chết); hợp nội tâm giằng xé/biến động; vụng về dễ phản phệ. |
| **Walnut** *(Óc chó)* | Khá hiếm | Hợp nhà sáng chế/trí tuệ kiệt xuất; nhưng rơi vào tay kẻ vô lương tâm sẽ hấp thụ tuyệt đối mọi bùa giết chóc. |
| **Birch** *(Bạch dương trắng)* | Khá hiếm | Gỗ đũa ngắn 8" của Umbridge (cũng dùng làm đuôi chổi Firebolt). |
| **Fir** *(Linh sam)* | Khá hiếm | *"Đũa của kẻ sống sót"*, hợp người kiên cường tập trung, xuất sắc Biến hình (McGonagall). |
| **Reed / Dogwood / Mahogany** | Khá hiếm | *Sậy:* dũng cảm, hùng biện · *Thù du:* tinh nghịch, **từ chối phép Không lời** · *Dái ngựa:* dẻo, đỉnh Biến hình. |
| **Spruce / Cypress / Pine / Pear / Beech / Larch** | Khá hiếm | *Vân sam:* cần tay vững & hài hước · *Bách:* cao quý, hy sinh anh dũng (Geraint Ollivander) · *Thông:* độc lập, thọ, phép không lời · *Lê:* tốt bụng, 0％ Hắc ám · *Giẻ gai:* yếu trong tay kẻ hẹp hòi · *Thông rụng lá:* khơi tài năng ẩn. |
| **Sycamore / Laurel / Alder / Hazel / Vine / Maple / Rowan / Ash / Elm / English Oak / Chestnut / Red Oak** | Phổ biến | *Sung dâu (#1):* mê phiêu lưu, **tự bốc cháy nếu bắt làm việc nhàm chán** · *Nguyệt quế (#2):* ghét lười, **phóng sét chống trộm** · *Sơn dương (#3):* thích chủ hiền chu đáo, đỉnh Không lời · *Phỉ (#4):* nhạy cảm xúc, dò nước ngầm, **chết lõi theo chủ** · *Nho (#5):* tầm nhìn xa, tự phát phép chào chủ · *Phong (#8):* thích dịch chuyển · *Tần bì núi (#9):* phòng vệ mạnh nhất, 0％ Hắc ám · *Tần bì:* **mất phép nếu truyền cho người khác** · *Du:* tao nhã, ít lỗi phép nhất · *Sồi Anh:* dũng cảm trung thành · *Hạt dẻ:* đổi tính theo lõi & chủ · *Sồi đỏ:* tăng tốc phản xạ đấu tay đôi. |

## III. CHIỀU DÀI · ĐỘ DẺO · LUẬT ĐỔI CHỦ · HƯ HỎNG & NGHỆ NHÂN QUỐC TẾ
```yaml
length_flexibility_allegiance:
  length_rules:    "Phổ biến 9–14 inch. >=15\" cực hiếm (thể chất ngoại cỡ như Hagrid 16\" HOẶC phong cách phép phóng khoáng kịch tính như Elder Wand 15\"). <=8\" KHÔNG phải cho người lùn, mà chọn kẻ THIẾU HỤT 1 chiều sâu đạo đức/nhân cách (Umbridge 8\")."
  flexibility:     "Phản ánh độ thích nghi/sẵn sàng thay đổi của cặp đũa-chủ: Unyielding/Rigid/Inflexible (cứng rắn) -> Stiff/Solid -> Reasonably Springy/Supple -> Pliable/Bendy/Swishy/Brittle."
  muggle_handling: "Muggle vung đũa phép thật -> đũa phản kháng hất văng & dễ làm héo chết lõi."
  repair_rule:     "Sứt mẻ nhẹ thợ đũa sửa được; gãy nát lõi (Ron 1992, Harry 1997) KHÔNG sửa được bằng Reparo thường hay băng dính Spellotape (gây nổ phản phệ liên tục). Ngoại lệ duy nhất: Đũa phép Cơm nguội sửa nguyên vẹn đũa gỗ nhựa ruồi của Harry (05/1998)."
  allegiance_law:
    normal_wands:  "KHÔNG tự đổi chủ khi rơi trong tập luyện hay bị trộm lén; có thể chuyển lòng trung thành nếu bị đánh bại/tước vũ khí trong xung đột sinh tử (Harry giật đũa Draco tại Phủ Malfoy -> phục vụ Harry cực mượt), nhưng đa số vẫn giữ chút quyến luyến chủ cũ. Dùng đũa mượn/cướp không khuất phục -> nặng tay, phép yếu."
    elder_wand:    "Vô tình cảm, chỉ thờ sức mạnh tuyệt đối: hễ chủ nhân bị đánh bại/giải giới (kể cả không cầm nó trên tay như Draco giải giới Dumbledore, rồi Harry giật đũa Draco!) lập tức cắt 100％ theo chủ mới."

international_wandmakers:
  Britain:   "Nhà Ollivander (từ 382 TCN — nguồn gốc Địa Trung Hải thời La Mã; các đời: Geraint, Gerbold, Gervaise, Garrick Ollivander; chi nhánh Hẻm Xéo & Hogsmeade [HL]; đũa chuẩn = 7G) | Salazar Slytherin | Antioch Peverell | Rosamund Rossignol (TK 17) | Các Druid cổ."
  Europe:    "Mykew Gregorovitch (Đông/Trung Âu — đối thủ lớn nhất của Ollivander, làm đũa Viktor Krum, từng giữ Đũa Cơm nguội -> bị Voldemort giết 1997) | Cosme Acajor (Place Cachée #36, Paris, từ 1614) | Arturo Cephalopos."
  Americas:  "Isolt Sayre & James Steward (TK 17) | Tứ đại nghệ nhân Mỹ (1920s): Shikoba Wolfe (lông Chim Sấm, đũa giữ nguyên uy lực hàng thế kỷ!), Johannes Jonker (lông Wampus), Thiago Quintana (gai Quái vật Sông Trắng), Violetta Beauvais (lông Rougarou)."
```
