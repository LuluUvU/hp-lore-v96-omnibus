---
shard_id: "cul_quidditch_brooms_games"
scope: "ON_DEMAND"
era_lock: "962 - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Quidditch", "chổi bay", "Firebolt", "Nimbus", "Cleansweep", "Comet", "Snitch", "Quaffle", "Bludger", "Wronski Feint", "World Cup", "2014", "1994", "13 đội", "Quodpot", "Cờ phù thủy", "Gobstones", "Exploding Snap"]
timeline_locks:
  - "962: Ghi chép đầu về cưỡi chổi | 1107: Guthrie Lochrin kêu đau mông/trĩ | 1269: Snidget -> Bowman Wright tạo Snitch Vàng"
  - "1473: World Cup đầu (Flanders vs Transylvania, 700 lỗi!) | 1538: Cấm dùng đũa trên sân | 1674: Lập Giải Anh-Ireland 13 đội"
  - "1926: Cleansweep | 1929: Comet (Horton-Keitch Braking Charm) | 1967: Nimbus | 1993: Firebolt | 2014: Firebolt Supreme"
  - "1994-08-25: Ireland 170-160 Bulgaria | 1998: Malawi 260-180 Senegal | 2002: Egypt 450-300 Bulgaria | 2014-07-11: Bulgaria 170-60 Brazil"
---

# BÁCH KHOA `QUIDDITCH`, CHỔI ĐUA (`962 → 2014`), `13` ĐỘI ANH–IRELAND, `WORLD CUP` & TRÒ CHƠI PHỤ

## I. LUẬT CHƠI, `4` TRÁI BÓNG, `10` LỖI PHỔ BIẾN & `13` KỸ THUẬT HIỆN ĐẠI
```yaml
quidditch_core_rules:
  pitch_and_team: "Bầu dục 500×180 ft (~152×55m), 3 vòng gôn vàng cao 50 ft (~15m) mỗi đầu. 7 cầu thủ/đội: 3 Truy thủ (Chasers), 2 Tấn thủ (Beaters — cầm gậy), 1 Thủ quân (Keeper), 1 Tầm thủ (Seeker). Trọng tài (xưa gọi Quijudge; nữ trọng tài Anh đầu: Leopoldina Smethwyck; duy nhất bị nguyền chết trên sân: Cyprian Youdle 1357)."
  balls_4:        "1 Quaffle (da đỏ 12 inch, ếm Gripping Charm 1875 -> 10đ/bàn) | 2 Bludgers (sắt đen 10 inch, bay tự do hất người — xưa làm bằng đá rồi chì mềm) | 1 Golden Snitch (cỡ óc chó, nhớ da người chạm đầu tiên để chống tranh cãi! -> +150đ & kết thúc trận; trận dài kỷ lục kéo dài 3 tháng!)."
  key_bans:       "1538: CẤM cầu thủ dùng đũa khi đang thi đấu (sau 700 lỗi trận 1473!) | 1884: Cấm Stooging | 1894: Cấm bắn tên ăn mừng của fan Appleby | Cấm đổi cầu thủ (trừ trường hợp quá dài phải luân phiên mệt kiệt!)."
  fouls_top_10:   "Blagging (nắm đuôi chổi) | Blatching (cố đâm sầm) | Blurting (khóa cán đẩy chệch) | Bumphing (đánh Bludger vào khán giả) | Cobbing (cùi chỏ) | Flacking (thò tay từ sau vòng đấm bóng) | Haversacking (còn cầm Quaffle qua vòng — bắt buộc ném!) | Quafflepocking (phá Quaffle) | Snitchnip (không phải Tầm thủ chạm Snitch) | Stooging (>=2 Truy thủ vào khu ghi điểm)."
  13_classic_moves:
    - "Bludger Backbeat (đánh trả Bludger ngược về đối thủ) | Double Eight Loop (Thủ quân lượn số 8 cản 3 vòng) | Hawkshead Attacking Formation (Darren O'Hare — đội hình mũi tên) | Parkin's Pincer (2 Truy thủ kẹp, người thứ 3 lao thẳng) | Plumpton Pass (vung tay giả lỡ hốt Snitch vào tay áo — Roderick Plumpton 3.5s, 1921!)."
    - "Porskoff Ploy (giả lao thẳng lên ném ngược cho đồng đội) | Reverse Pass (ném qua vai) | Sloth Grip Roll (treo ngược bám chổi né Bludger) | Starfish and Stick (Thủ quân vươn tứ chi giữ 1 chân trên chổi) | Starfish Without Stick (cấm/đừng thử!) | Transylvanian Tackle (giả vờ đấm mũi) | Woollongong Shimmy (lượn zíc-zắc Úc) | Wronski Defensive Feint (lao thẳng cắm đầu xuống đất đánh lừa Tầm thủ địch — Krum 1994!)."
```

## II. `13` ĐỘI GIẢI LIÊN ĐOÀN ANH & IRELAND (LẬP `1674`) + `6` CHÂU LỤC
| Đội (`Quốc gia` · Lập) | Áo chùng & Phù hiệu | Số Cúp · Kình địch · Đặc trưng nổi bật |
| :--- | :--- | :--- |
| **Appleby Arrows** *(Anh · 1612)* | Xanh nhạt · mũi tên bạc | Fan xưa bắn tên ăn mừng (cấm 1894); thắng *Vratsa Vultures* 1932; kình địch *Wasps*. |
| **Ballycastle Bats** *(Bắc Ireland)* | Đen · dơi đỏ thắm | **27 Cúp**; linh vật *Barny the Fruitbat* (quảng cáo Bia bơ!). |
| **Caerphilly Catapults** *(Wales · 1402)* | Sọc dọc lục nhạt–đỏ | **18 Cúp**; huyền thoại *'Dangerous' Dai Llewellyn* (bị *Chimaera* ăn thịt -> tên khoa St. Mungo!). |
| **Chudley Cannons** *(Anh)* | Cam chói · bóng đại bác & 2 chữ `C` đen | **21 Cúp** (lần cuối: **1892**!); đội tủ của Ron; khẩu hiệu: *"Cứ bắt chéo ngón tay và cầu may!"*. |
| **Falmouth Falcons** *(Anh · Cornwall)* | Xám đậm–trắng · đầu chim ưng | Chơi cực bạo lực (*Kevin & Karl Broadmoor* treo giò 14 lần!); khẩu hiệu: *"Không thắng nổi thì đập vỡ vài cái đầu!"*. |
| **Holyhead Harpies** *(Wales · 1203)* | Xanh lá đậm · móng vuốt vàng | **Đội duy nhất toàn nữ!** Thắng *Heidelberg Harriers* 7 ngày (1953); *Gwenog Jones*, hậu chiến có *Ginny Weasley*! |
| **Kenmare Kestrels** *(Ireland · 1291)* | Xanh ngọc lục bảo · 2 chữ `K` vàng quay lưng | Linh vật *Leprechaun* & fan chơi đàn hạc; *Darren O'Hare*. |
| **Montrose Magpies** *(Scotland)* | Đen–trắng · chim ác là ngực & lưng | **Thành công nhất lịch sử: 32 Cúp Liên đoàn + 2 Cúp Âu!** (*Eunice Murray*, *Hamish MacFarlan*). |
| **Pride of Portree** *(Scotland · 1292)* | Tím đậm · ngôi sao vàng | *"The Prides"*; *Catriona McCormack* (2 Cúp 1960s, con gái *Meaghan* làm Thủ quân, con trai *Kirley Duke* chơi guitar *Weird Sisters*). |
| **Puddlemere United** *(Anh · 1163)* | Xanh hải quân · 2 bông sậy vàng bắt chéo | **Đội cổ nhất Liên đoàn (22 Cúp)!** *Oliver Wood* gia nhập sau 1994; *Joscelind Wadcock* (kỷ lục ghi bàn TK 20). |
| **Tutshill Tornados** *(Anh · 1520)* | Xanh da trời · 2 chữ `T` xanh đậm | **5 Cúp liên tiếp**; *Roderick Plumpton* (kỷ lục Snitch 3.5s năm 1921); đội *Cho Chang* cổ vũ. |
| **Wigtown Wanderers** *(Scotland · 1422)* | Đỏ máu · dao chặt thịt bạc | Lập bởi 7 anh chị em nhà đồ tể *Parkin* (4 trai, 3 gái); *Parkin's Pincer*. |
| **Wimbourne Wasps** *(Anh · 1312)* | Sọc ngang vàng–đen · ong bắp cày | **18 Cúp**; cựu Tấn thủ *Ludo Bagman*; kình địch *Arrows* (từng ném tổ ong vào Tầm thủ địch!). |

* **Các đội/CLB Quốc tế tiêu biểu:** Châu Âu (*Heidelberg Harriers [Đức], Quiberon Quafflepunchers [Pháp], Vratsa Vultures [Bulgaria], Bigonville Bombers [Luxembourg], Braga Broomfleet [BĐN], Karasjok Kites [Na Uy], Grodzisk Goblins [Ba Lan], Gorodok Gargoyles [Litva]*) · Bắc/Nam Mỹ (*Sweetwater All-Stars, Fitchburg Finches [Mỹ], Moose Jaw Meteorites, Haileybury Hammers, Stonewall Stormers [Canada], Tarapoto Tree-Skimmers [Peru]*) · Châu Phi (*Patonga Proudsticks [Uganda], Tchamba Charmers [Togo], Gimbi Giant-Slayers [Ethiopia], Sumbawanga Sunrays [Tanzania]*) · Á/Úc (*Toyohashi Tengu [Nhật — đốt chổi khi thua!], Thundelarra Thunderers, Woollongong Warriors [Úc], Moutohora Macaws [NZ — phượng hoàng Sparky]*).
* **4 Trận Chung Kết `World Cup` Chính Thống Nổi Bật (`1473 → 2014`):**
  * **`1473`:** *Flanders vs Transylvania* (World Cup đầu tiên — **đủ 700 lỗi**, thả 100 dơi hút máu!).
  * **`1994` (`25/08`):** **Ireland `170` – Bulgaria `160`** *(Krum bắt Snitch sau *Wronski Feint* hạ Aidan Lynch -> bạo loạn Tử thần Thực tử!)*.
  * **`1998`:** **Malawi `260` – Senegal `180`** *(chung kết toàn Phi lần 2; an ninh thắt chặt; linh vật **Yumboes** Senegal bị bắt trước trận!)*.
  * **`2002`:** **Egypt `450` – Bulgaria `300`** *(Tầm thủ *Rawya Zaghloul* bắt Snitch -> Krum tạm giải nghệ)*.
  * **`2014` (`11/07` · `QWC 2014`, Ginny Potter & Rita Skeeter tường thuật trực tiếp!):** **Bulgaria `170` – Brazil `60`** *(Krum **38 tuổi** tái xuất cưỡi **`Firebolt Supreme`** hạ NZ `410–170`, Na Uy `170–20`, Nhật `610–460` -> thắng Brazil; Mỹ thua Brazil BK `310–420`; Wales thua Brazil TK `300–460` [HLV Gwenog Jones cãi đánh José Barboza!]; Haiti bị loại vì Tấn thủ *Jean-Baptiste Bloncourt* phạm luật bắt Snitch; Nigeria thắng Fiji `400–160`!)*.

## III. LỊCH SỬ CHỔI ĐUA (`962 → 2014`) & CÁC TRÒ CHƠI PHỤ
```yaml
broomstick_evolution:
  early_era:       "962: bản vẽ Đức đau đớn | 1107: Guthrie Lochrin kêu đau mông/trĩ trên chổi tần bì thô buộc cành phỉ | TK 12: đổi chổi lấy độc dược | 1820: Elliot Smethwyck tạo Bùa Nệm (Cushioning Charm)!"
  classic_models:  "Oakshaft 79 (1879, sồi dày, Jocunda Sykes bay qua Đại Tây Dương 1935) | Moontrimmer (1901, Gladys Boothby) | Silver Arrow (Leonard Jewkes — 70 mph) | Cleansweep 1 (1926, anh em Ollerton), 2 (1934), 3 (1937), 5, 6, 7, 11 (1995, phủ Anti-jinx Varnish!) | Comet 140 (1929, Horton-Keitch Braking Charm), 180 (1938), 220, 260, 290 (1995 kém hơn Cleansweep 11!) | Tinderblast (1940) | Swiftstick (1952) | Shooting Star (1955, Universal Brooms -> chổi trường Hogwarts chậm rung!) | Twigger 90 (1990, Flyte & Barker) | Khác: Bluebottle, Starsweeper XXI, Thunderbolt VII, Varåpidos, Yajirushi."
  modern_apex:
    Nimbus_line:   "Devlin Whitehorn lập 1967 -> Nimbus 1000 (100 mph), 1001, 1500, 1700 -> Nimbus 2000 (1991, gỗ dái ngựa, McG mua cho Harry) -> Nimbus 2001 (1992, Lucius mua 7 cây cho Slytherin)."
    Firebolt_line: "Randolph Spudmore (1993): cán gỗ tần bì [PA4] / gỗ mun [QWC 2014 Pottermore] khắc số mạ vàng, đuôi bạch dương chọn tay, khớp sắt YÊU TINH rèn chống trượt, 0 -> 150 mph (241 km/h) trong 10s, phanh không lỗi & tự giữ thăng bằng! 2014: bản nâng cấp Firebolt Supreme (tuyển Bulgaria!)."

other_games_and_sports:
  ancient_broom_6: "Creaothceann (Scotland TK 11, đội vạc hứng đá -> cấm 1762!) | Stichstock (Đức, bóng da bàng quang rồng) | Aingingein (Ireland, chọi thùng cháy) | Shuntbumps (đâm ngã khỏi chổi) | Swivenhodge (ngồi ngược đánh bàng quang heo) | Đua Kopparberg-Arjeplog (Thụy Điển TK 10, >300 dặm xuyên khu rồng!)."
  Quodpot_USA:     "Abraham Peasegood (TK 18) phát minh: 11 người/đội chuyền bóng nổ 'Quod', ném vào vạc chứa Quodpot Solution ở 2 đầu sân để hãm nổ ghi 1 điểm!"
  tabletop_games:  "Wizard Chess (quân cờ tự đập vỡ nhau thật!) | Gobstones (bắn bi, thua bị phun dịch thối!) | Exploding Snap (bài tự phát nổ!) | Self-Shuffling Playing Cards."
```
