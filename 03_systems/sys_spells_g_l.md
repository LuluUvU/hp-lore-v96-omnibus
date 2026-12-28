---
shard_id: "sys_spells_g_l"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Geminio", "Glacius", "Glisseo", "Gubraithian", "Harmonia Nectere Passus", "Homenum Revelio", "Homonculous", "Horcrux", "Hour-Reversal", "Immobulus", "Impedimenta", "Imperio", "Imperturbable", "Impervius", "Incarcerous", "Incendio", "Inflatus", "Langlock", "Legilimens", "Levicorpus", "Liberacorpus", "Levioso", "Locomotor", "Lumos"]
timeline_locks:
  - "1635: Gormlaith Gaunt dùng lời nguyền định danh & Xà ngữ khóa ngủ đũa Slytherin"
  - "1717: Cấm tuyệt đối Imperio (án chung thân Azkaban)"
  - "1772: Levina Monkstanley phát minh Lumos | 1875: Gripping Charm trên Quaffle | 1929: Horton-Keitch Braking Charm"
  - "c.1956-1967 -> 1998-05-02: Lời nguyền vĩnh cửu của Voldemort lên chức Giáo sư DADA"
  - "1970s: Severus Snape sáng tạo Langlock, Levicorpus & Liberacorpus"
---

# TỪ ĐIỂN BÙA CHÚ CHUẨN FORENSIC DENSE: VẦN `G · H · I · J · K · L` (`96 MỤC RIÊNG BIỆT`)

## PHẦN G (`23 MỤC`)
```yaml
G01_Grindelwald_Lightning:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Trắng xanh / Lam chói" | src: "[T3:FB1]"
  mech: "Phóng chuỗi tia sét điện gây giật cơ & đau đớn tra tấn cực độ."
  log:  "12/1926 (NY): Grindelwald (lốt Graves) tra khảo Newt Scamander dưới hầm MACUSA."

G02_Grindelwald_Ripple:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Đen–xanh" | src: "[T3:FB1]"
  mech: "Sóng xung kích xé dọc mặt đất/đồ vật, hất tung chướng ngại & quật văng nạn nhân lên không."
  log:  "12/1926: Grindelwald dùng đánh ngã Newt tại ga tàu điện ngầm bỏ hoang NY."

G03_Grindelwald_WaterFilling:
  type: "Conjuration" | inc: "(Unnamed)" | src: "[T3:FB2]"
  mech: "Chạm đũa vào nguồn nước (dòng sông bên dưới) -> bơm ngập nước khoang kín trong tích tắc."
  log:  "1927: Grindelwald dùng khi đào tẩu khỏi xe bay áp giải MACUSA trên sông Hudson."

G04_Grindelwald_Whip:
  type: "Dark Charm" | inc: "(Unnamed)" | light: "Dải sáng dài" | src: "[T3:FB3]"
  mech: "Quất dải ma lực như roi khổng lồ từ trên cao xuống mặt đất gây chấn động lớn."
  log:  "1932 (Bhutan): Grindelwald đấu tay đôi với Albus Dumbledore."

G05_Geminio:
  name: "Doubling Charm / Gemino Curse" | type: "Charm / Curse" | pron: "jeh-MIH-nee-oh" | etym: "Latin gemino (nhân đôi)" | src: "[T1:DH + T2:BoS/BoP]"
  mech: "(1) Bản đơn: tạo 1 bản sao y hệt về hình dáng. (2) Bản Lời nguyền (Gemino Curse): vật bị chạm lập tức đẻ vô hạn bản sao để chôn vùi/nghiền chết kẻ trộm — CÁC BẢN SAO CŨNG TIẾP TỤC NHÂN ĐÔI KHI CHẠM!"
  limits: "Bản sao vô giá trị (Griphook xác nhận), tồn tại vài giờ rồi nhanh chóng xỉn/hỏng; KHÔNG sao chép ma lực gốc (Horcrux/Đá Phù thủy) và không nhân đôi sinh vật sống."
  log:  "09/1997 (DH13): Hermione nhân đôi Mề đay Slytherin giả để đeo lại lên cổ Umbridge | 01/05/1998 (DH26): Hầm Lestrange (Gringotts) ghép Gemino Curse + Flagrante Curse."

G06_Ghostly_Head:
  type: "Dark Charm" | inc: "(Unnamed)" | src: "[T6:Game]"
  mech: "Triệu cái đầu ma quái phát sáng lao tới mục tiêu gây hoảng loạn tinh thần."

G07_Lockhart_Face_Projection:
  type: "Charm" | inc: "(Unnamed)" | src: "[T2:JKR/PM]"
  mech: "Chiếu hình khuôn mặt tự phát sáng khổng lồ của người niệm lên bầu trời đêm (mô phỏng cơ chế thị giác của Morsmordre)."
  log:  "Gilderoy Lockhart tự sáng chế thời học Ravenclaw, bắn lên trời phía trên Sân Quidditch Hogwarts."

G08_Glacius:
  name: "Freezing Spell (+ Duo / Tria / Maxima)" | type: "Charm (Ice)" | pron: "GLAY-see-us (DOO-oh / TREE-ah / MAX-ih-mah)" | etym: "Latin glacies (băng)" | light: "Xanh băng sáng" | move: "Vẽ tam giác sắc / vẩy chéo" | src: "[T6:HL/HM/Games]"
  mech: "Phóng hàn khí tạo BĂNG VẬT LÝ thật: đóng băng mặt nước thành cầu đi qua, dập lửa (Salamander), bọc khối băng giòn quanh mục tiêu (trong HL đòn đánh tiếp gây vỡ sát thương cực mạnh). 4 bậc tăng dần diện tích & độ dày: Cơ bản -> Duo -> Tria -> Maxima."
  diff: "KHÁC (Freezing Charm) [T1] tắt báo động Muggle & Immobulus [T4] bất động hóa không tạo băng lạnh."

G09_Glass_to_Jelly:
  type: "Transfiguration" | inc: "(Unnamed)" | src: "[T3:FB1]"
  mech: "Biến tấm kính cứng thành lớp thạch dẻo dính tạm thời để thò tay/bẫy thú mà không vỡ kính."
  log:  "12/1926 (NY): Newt dùng lên tủ kính tiệm kim hoàn vây bắt Niffler."

G10_Glass_to_Sand:
  type: "Transfiguration (Defensive)" | inc: "(Unnamed)" | src: "[T1:OotP36]"
  mech: "Dựng màng khiên chuyển hóa toàn bộ bão mảnh thủy tinh lao qua thành cát mịn vô hại."
  log:  "20/06/1996 (Atrium Bộ Pháp thuật): Dumbledore bảo vệ Harry khỏi đòn kính vỡ của Voldemort."

G11_Glass_Shard_Levitation:
  type: "Spell (Combat)" | inc: "(Unnamed)" | src: "[T4:OotP Film]"
  mech: "Đập vỡ kính quanh phòng rồi hút lơ lửng phóng hàng ngàn mảnh kính như mưa dao (Voldemort vs Dumbledore)."

G12_Glisseo:
  name: "Sliding Spell" | type: "Charm" | pron: "GLISS-ee-oh" | etym: "Pháp glisser (trượt)" | src: "[T1:DH32]"
  mech: "Làm phẳng toàn bộ bậc thang đá thành cầu trượt dốc trơn (cùng nguyên lý nền bẫy cầu thang phòng nữ Gryffindor)."
  log:  "02/05/1998: Hermione hất trượt 2 Tử thần Thực tử đuổi theo rồi ghép Duro biến tấm thảm thành tường đá."

G13_Gnomes_to_Lawn_Gnomes: { type: "Transfiguration", src: "[T6:Game]", mech: "Biến Ma lùm vườn (Gnome) sống thành tượng chú lùn gốm trang trí." }
G14_Gobstone_Transforms:   { type: "Transfiguration", src: "[T6:HM]", mech: "Gobstone to Butterfly (thành bướm) & Gobstone to Skunk (thành chồn hôi — dễ gây mùi trong lớp)." }
G15_Goldfinch_to_Snitch:   { type: "Transfiguration", src: "[T6:HM]", mech: "Biến chim sẻ vàng thành trái Snitch Vàng (O.W.L. Năm 5)." }
G16_GuineaFowl_to_Pig:     { type: "Cross-Species Transfiguration", src: "[T1:GoF]", mech: "Biến gà sao thành chuột lang (giáo trình Biến hình Năm 4)." }
G17_Golden_Flame_Jinx:     { type: "Spell / Jinx", src: "[T1/T6]", mech: "Golden Flame (vầng quang/lửa vàng bảo hộ) & Golden Jinx (tia sáng vàng gây choáng nhẹ)." }
G18_Golemus_Mobilia:       { type: "Transfiguration", src: "[T6:HM]", etym: "golem + mobilia", mech: "Không công bố chi tiết; xuất hiện trên đề thi N.E.W.T. 1990-91." }

G19_Gormlaith_Gaunt_Curse:
  type: "Dark Curse (Name-Targeted)" | inc: "(Unnamed)" | src: "[T2:JKR Ilvermorny]"
  mech: "Lời nguyền định danh theo TÊN THẬT ép nạn nhân chìm vào giấc ngủ mê nguyền rủa kéo dài. Năm 1635, Gormlaith Gaunt phóng lên nhà Isolt Sayre & James Steward, đồng thời buông 1 từ Xà ngữ làm cây đũa gỗ Rắn của Slytherin lập tức 'ngủ đông' vô hiệu hóa."

G20_Granum_Dale_Curse:
  type: "Curse / Transfiguration" | inc: "(Unnamed)" | src: "[T6:HL]"
  mech: "Biến đôi chân kẻ xâm phạm thành 2 củ dền tím (yểm lên Lăng mộ gia tộc Dale ngăn hậu duệ vào)."

G21_Green_Sparks_and_Special:
  Green_Sparks:       "Tia sáng xanh lục báo tín hiệu (gần chắc là Verdimillious); 1992 (PS15) Hagrid quy định mật hiệu tìm thấy Kỳ lân bị thương trong Rừng Cấm."
  Green_Special_Jinx: "[T6:Game] Sét xanh lục sát thương cao hơn chú thường (khác Avada Kedavra)."

G22_Gripping_Charm_and_Growth:
  Gripping_Charm: "[T1:QA] Phát minh năm 1875, yểm lên trái Quaffle giúp Truy thủ ôm chắc bóng da trơn bằng 1 tay trần (thay thế dây da/lỗ xỏ ngón xưa)."
  Growth_Charm:   "[T1:OotP] Tăng kích thước mục tiêu (thi thực hành O.W.L. Bùa chú 1996; nhẹ hơn Engorgio). (Greenhouse Charm = Celescere, đã ở vần C)."

G23_Gubraithian_Fire:
  type: "Charm (Ancient Enchantment)" | inc: "(Unnamed)" | etym: "Gael Scotland 'gu bràth' (mãi mãi)" | src: "[T1:OotP20]"
  mech: "Lửa vĩnh cửu không bao giờ tắt, không cần nhiên liệu, cháy rực ngay cả khi NHÚNG THẲNG XUỐNG HỒ NƯỚC LẠNH. Cực kỳ khó (chỉ thấy Dumbledore thi triển)."
  diff: "KHÁC Fiendfyre: Gubraithian thuần khiết, cháy êm vĩnh cửu, kiểm soát 100％, không săn mồi."
  log:  "Hè 1995: Dumbledore ếm lên cành cây cho Hagrid & Olympe Maxime tặng Gurg Karkus của tộc Người Khổng lồ."

G24_Gusts_and_Gytrash:
  Gusts:            "[T6:Game] Phép gió giật đẩy lệch/xô ngã mục tiêu."
  Gytrash_Conjure:  "[T6:Game] Triệu chó ma Gytrash phát sáng xanh lục lao vào tấn công."
```

## PHẦN H (`24 MỤC`)
```yaml
H01_Hair_Spells:
  Hair_Loss_Curse:      "Cross-ref: Calvorio (vần C)."
  Hair_Regrowing:       "[T1/T6] Phục hồi tóc rụng/cạo trọc (thay Hair-Regrowth Potion)."
  Hair_Thickening:      "[T1:OotP] Làm tóc/lông mày mọc rậm che kín mắt (1995-96: Miles Bletchley bắn Alicia Spinnet nhưng Snape bao che bảo cô tự làm hỏng bùa!)."
  Hair_to_Broccoli:     "[T6] Biến tóc thành nhánh súp lơ xanh."

H02_Handcuff_Conjuring: { type: "Conjuration", src: "[T1/T6]", mech: "Triệu cặp còng tay kim loại khóa chặt cổ tay (khác Arrest Spell [FB1] & Fulgari dây sáng)." }
H03_Hardenus:           { type: "Transfiguration", src: "[T6:HM]", mech: "Đề thi N.E.W.T. 1990-91 (khác Duro thuộc nhóm Charm)." }

H04_Harmonia_Nectere_Passus:
  type: "Charm (Spatial Link)" | pron: "har-MOH-nee-ah NECK-teh-ray PASS-us" | etym: "Latin harmonia+nectere+passus" | src: "[T1:HBP (không câu chú) + T4:HBP Film (câu chú)]"
  mech: "Sửa & đồng bộ cặp Tủ Biến Mất (Vanishing Cabinets) -> dịch chuyển xuyên qua mọi kết giới chống Độn thổ & bảo vệ lâu đài."
  risk: "Tủ chưa sửa xong nhốt vật sống lơ lửng giữa hai không gian (Graham Montague 1996 phải cưỡng ép Độn thổ ra bồn cầu tầng 4 suýt chết; chim thử nghiệm bị chết)."
  log:  "1996-97: Draco Malfoy sửa gần trọn 1 năm học nối Borgin & Burkes <-> Phòng Yêu Cầu, đưa Tử thần Thực tử vào Hogwarts đêm 30/06/1997."

H05_Head_Growing_Curse: { type: "Curse (Egyptian)", src: "[T1:PoA]", mech: "Khiến kẻ trộm lăng mộ cổ Ai Cập mọc thêm đầu thứ 2 (thường gây tử vong; xương Muggle nhiều đầu Ron kể hè 1993)." }
H06_Head_Shrink:        { ref: "Redactum Skullus (vần R — phản chú của Engorgio Skullus)." }
H07_Herbifors:          { type: "Transfiguration", pron: "HERB-ih-fors", src: "[T6:Game]", mech: "Làm hoa tươi mọc bung từ đầu/cơ thể mục tiêu (trêu đùa; bán ở Wiseacre's Hẻm Xéo)." }

H08_Herbivicus:
  variants: "Herbivicus / Herbivicus Duo" | type: "Charm (Herbology)" | pron: "her-BIV-ih-kus" | etym: "Latin herba+vivus" | src: "[T6:HM/HL + T2]"
  mech: "Thúc cây cối/thảo dược lớn nhanh tới độ trưởng thành (dạy ở Thảo dược học Sprout; nền tạo Celescere cùng Gemino). Duo mạnh & diện rộng hơn."

H09_Hex_Counters:       { type: "Defensive", src: "[T1/T6]", mech: "Hex-Deflection (làm lệch Hex bay tới), Hex-Breaker & Hex Zapper (phá cấu trúc bùa ác)." }
H10_Herstrifors:        { type: "Transfiguration", src: "[T6:HM]", mech: "Đề thi N.E.W.T. 1990-91." }

H11_Hive_Conjuring:
  type: "Dark Charm" | inc: "(Unnamed)" | src: "[T1:HBP10]"
  mech: "Làm toàn bộ khuôn mặt nạn nhân nổi chi chít mề đay/phỏng đỏ đau rát dữ dội."
  log:  "1920s (Little Hangleton): Morfin Gaunt bắn Tom Riddle Sr. khi lão cười nhạo Merope (ký ức Bob Ogden)."

H12_Homenum_Revelio:
  name: "Human-Presence-Revealing Spell" | type: "Charm (Detection)" | pron: "HOM-eh-num reh-VEH-lee-oh" | etym: "Latin homo / Bồ Đào Nha homem + revelare" | light: "KHÔNG phát tia sáng!" | src: "[T1:DH + T2:JKR]"
  mech: "Dò sự hiện diện của CON NGƯỜI trong vùng (nhánh của Revelio). Nạn nhân cảm thấy ớn lạnh 'như có thứ gì sà thấp xuống nhúng chìm mình vào bóng tối của nó'."
  limits_3: "(1) CHỈ dò CON NGƯỜI (xuyên tường, Disillusionment & CẢ Áo Tàng hình Bảo bối — JKR xác nhận Dumbledore dùng KHÔNG LỜI phát hiện Harry ở Q1 & Q2!) — BỎ QUA Gia tinh, Yêu tinh & thú | (2) KHÔNG báo danh tính hay số lượng chính xác (Travers ở nhà Lovegood 30/12/1997 chỉ biết 'có ai đó trên lầu', không biết có 3 người!) | (3) Bị chặn ngoài tầm quét hoặc ngoài Fidelius."
  log:  "08/1997: Hermione kiểm tra Grimmauld Place | 30/12/1997: Travers vạch mặt Xenophilius Lovegood."

H13_Homing_Spell:       { type: "Dark Charm", src: "[T6:Game]", mech: "Cầu sáng vận tốc cố định tự truy đuổi mục tiêu, phát nổ khi chạm đích hoặc cột chắn." }

H14_Homonculous_Charm:
  type: "Charm (Ancient Tracking)" | inc: "(Unnamed)" | etym: "Latin homunculus (người tí hon)" | src: "[T2:JKR/PM]"
  mech: "Lõi vận hành của BẢN ĐỒ ĐẠO TẶC (kết hợp phép phản gián chửi riêng Snape): theo dõi thời gian thực mọi con người & bóng ma trong phạm vi. MIỄN NHIỄM hoàn toàn với Áo Tàng hình Bảo bối, Đa Quả Dịch (Polyjuice) & Hóa thú sư (Animagus) — luôn hiện TÊN KHAI SINH THẬT ('Peter Pettigrew' lốt Scabbers; 'Bartemius Crouch' lốt Moody!)."

H15_Homorphus_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:CoS]"
  mech: "Ép Người sói đang biến hình tạm thời quay lại dạng người (KHÔNG chữa khỏi Lycanthropy vĩnh viễn!)."
  log:  "Lockhart khoác lác trong 'Wanderings with Werewolves' đã dùng ở Wagga Wagga (thực chất dùng Obliviate cướp công phù thủy khác)."

H16_Horcrux_Making_Spell:
  type: "Forbidden Dark Ritual" | inc: "(JKR giữ bí mật vĩnh viễn)" | src: "[T1:HBP/DH + T2]"
  mech: "Giết người có chủ đích xé rách linh hồn -> nghi lễ cấm phong ấn mảnh hồn vào vật chứa (hoặc sinh vật sống). Tạo nhiều lần khiến thể xác mất nhân tính."
  destroy: "Miễn nhiễm mọi bùa nổ/cắt thường. CHỈ phá hủy bằng tổn thương vượt khả năng tự phục hồi: Nọc Basilisk (hoặc Gươm Gryffindor thấm nọc), Lửa Quỷ Fiendfyre, hoặc Avada Kedavra (nếu vật chứa là sinh vật sống như mảnh hồn trong Harry). Cách hàn gắn duy nhất: hối hận chân thành tột cùng (đau đủ giết kẻ phạm tội)."

H17_Horn_Spells:
  Horn_Growing:    "[T6:Game] Mọc sừng trên đầu."
  Horn_Tongue_Hex: "[T1:GoF20] Biến lưỡi thành sừng nhọn (sách Basic Hexes for the Busy and Vexed; Harry gạch bỏ khi tìm cách đấu Rồng Đuôi Gai)."

H18_Horton_Keitch_Braking:
  type: "Charm (Broomstick)" | inc: "(Unnamed)" | creator: "Basil Horton & Randolph Keitch (1929 — hãng Comet)" | src: "[T1:QA9]"
  mech: "Bùa phanh hãm tốc chính xác trên cán chổi (mở màn ở Comet 140; năm 1993 Firebolt nâng cấp thành 'unbreakable Braking Charm')."

H19_Hot_Air_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:OotP/HBP]"
  mech: "Phóng luồng khí nóng khô làm khô quần áo ướt tức thì & làm tan tuyết (Hermione 11/1995; Dumbledore làm khô áo mình & Harry sau khi ra khỏi hang biển 30/06/1997)."

H20_Hour_Reversal_Charm:
  type: "Charm (Time Magic)" | inc: "(Unnamed)" | src: "[T1:PoA + T2:Saul Croaker]"
  mech: "Cực bất ổn, đóng kín trong đồng hồ cát Time-Turner (1 vòng = lùi 1 giờ). Giới hạn an toàn ~5 GIỜ (vượt quá gây thảm họa như Eloise Mintumble 1899). Toàn bộ kho Bộ vỡ 20/06/1996. (Lưu ý: năm 2020 [T3:Q8] có 2 True Time-Turners riêng biệt tại sys_time_travel_dual_rules.md)."

H21_Hover_Charm:
  type: "Charm" | inc: "(Unnamed)" | src: "[T1:CoS2]"
  mech: "Nâng vật lơ lửng tại chỗ ngắn hạn (nhẹ hơn Wingardium Leviosa). 31/07/1992: Dobby nâng bánh kem tím của dì Petunia rơi vỡ tại Số 4 Privet Drive -> The Trace quy tội nhầm cho Harry."

H22_Hurling_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T1:PoA13]"
  mech: "Làm cán chổi rung lắc dữ dội cố hất tung người cưỡi (họ hàng Broom Jinx nhưng không ghi rõ cần giao tiếp mắt). Flitwick & Bà Hooch giữ Firebolt kiểm tra bùa này cuối 1993."

H23_Hystrifors:         { type: "Transfiguration", pron: "HISS-tree-fors", src: "[T6/T1:GoF]", mech: "Biến nhím thành gối cắm kim (làm lỗi gối vẫn co rúm khi giơ kim tới gần!)." }
H24_Human_Transfig:     { type: "Human Transfiguration (N.E.W.T.)", src: "[T1:GoF/HBP]", mech: "Human to Armchair (Horace Slughorn tự biến thành ghế bành trốn Tử thần Thực tử 07/1996) | Human to Ferret (Crouch Jr. biến Draco thành chồn sương 1994 -> McGonagall giải bằng Ferret to Human)." }
```

## PHẦN I · J · K · L (`49 MỤC`)
```yaml
I01_Ice_Jinx:           { type: "Jinx", src: "[T6:Game]", mech: "Phủ băng châm chích/trơn trượt nhẹ (nhẹ hơn Glacius)." }
I02_Illegal_Growth_Hex: { type: "Hex", src: "[T6]", mech: "Ép bộ phận/vật phình to méo mó bất hợp pháp." }
I03_Illegibilus:        { type: "Charm", pron: "ih-ledj-ih-BULL-is", src: "[T6:HM]", mech: "Làm chữ viết tay/in trên giấy da ngoằn ngoèo không đọc được (giải bằng Aparecium/Finite)." }
I04_Illusion_Charm:     { type: "Charm", src: "[T6]", mech: "Tạo ảo ảnh đánh lừa thị giác (khác Disillusionment & Bedazzling Hex)." }

I05_Immobulus:
  name: "Freezing Charm" | type: "Charm (Defensive)" | pron: "ih-MOH-byoo-lus" | etym: "Latin immobilis" | light: "Xanh lam lóa" | src: "[T1:CoS + T4:CoS/PoA Film]"
  mech: "Bất động hóa sinh vật sống tại chỗ (vẫn tỉnh táo & lơ lửng giữa không trung nếu đang bay)."
  diff_book_film: "[HP Lexicon] Trong Sách gốc CoS, Hermione dùng Freezing Charm dừng CHỈ VÀI CON Cornish Pixies (KHÔNG dừng sạch cả phòng như bản phim CoS/f!). Bản phim PoA Lupin cũng dùng khóa Cây Liễu Roi."

I06_Impedimenta:
  name: "Impediment Jinx" | type: "Jinx (Mỹ GoF từng ghi Curse; FB gọi Hex)" | pron: "im-ped-ih-MEN-tah" | etym: "Latin impedimentum" | light: "Xanh lam / Ngọc lam / Vô sắc" | src: "[T1:GoF/OotP/HBP/DH]"
  mech: "Làm chậm, khựng cứng, vấp ngã, trói tạm hoặc đẩy bật bất kỳ người/quái/vật nào đang lao tới trong ~10s–vài chục giây rồi tự hết. Giải nhanh: Finite."
  log:  "1995 (GoF31): Harry làm chậm Skrewt & bắn Viktor Krum | 1995-96: D.A. luyện chủ lực, dùng tại Sở Bí Mật | 1996-97: Slughorn dạy Năm 6; Harry dùng cản Inferi & Amycus Carrow."

I07_Imperio:
  name: "Imperius Curse" | type: "Unforgivable Curse (Án chung thân Azkaban từ 1717)" | pron: "im-PEER-ee-oh" | etym: "Latin imperare (ra lệnh)" | light: "Không tia màu cố định [T1] / Sương xanh bạc [T4]" | src: "[T1:GoF/OotP/HBP/DH]"
  sensation: "KHÔNG đau đớn — tạo trạng thái hạnh phúc trống rỗng, nhẹ bẫng tuyệt diệu quét sạch âu lo, chỉ còn giọng nói ngọt ngào uy lực ra lệnh trong đầu."
  rules_3: "(1) Kháng cự bằng Ý CHÍ CỰC MẠNH + tập luyện (Harry, Dumbledore, Crouch Sr., Crouch Jr. về sau) | (2) Bị khống chế lâu gây rối loạn tinh thần/lú lẫn (Barty Crouch Sr. 1994-95); rất khó kiểm chứng sau chiến tranh (Lucius Malfoy khai gian thoát tù 1981!) | (3) Khác Crucio, vẫn thi triển được không cần ác tâm tột độ trong tình thế sinh tử (Harry niệm lên Bogrod & Travers 01/05/1998; McGonagall niệm lên Amycus Carrow 02/05/1998)."
  rp_law:  "TUYỆT ĐỐI tuân thủ NO_PUPPET_WILL khi NPC bắn vào User: chỉ tả cảm giác nhẹ bẫng & mệnh lệnh vọng đầu, User toàn quyền kháng cự!"

I08_Imperturbable_Charm:
  type: "Charm (Protective)" | inc: "(Unnamed)" | src: "[T1:OotP4]"
  mech: "Màng chắn vô hình phủ cửa/tường: (1) Cách âm 100％; (2) Đẩy bật nảy ra xa mọi đồ vật chạm gần (chặn Tai Nối Dài & Bom phân). Mẹo kiểm tra của Tonks: ném Bom phân vào cửa — nếu văng lệch không chạm gỗ = đã ếm bùa!"
  log:  "Hè 1995: Molly Weasley ếm cửa bếp số 12 Grimmauld Place."

I09_Impervius:
  type: "Charm" | pron: "im-PUR-vee-us" | etym: "Latin impervius (không thể xuyên qua)" | src: "[T1:PoA/DH]"
  mech: "Đẩy bật nước, sương mù, hơi ẩm & đỡ tạm chất lỏng/nhiệt nhẹ."
  log:  "11/1993: Hermione ếm kính Harry trận gặp Hufflepuff | 09/1997: Ron ếm phòng Yaxley | 01/05/1998: Hermione ếm bảo vệ tạm khỏi cơn mưa vàng bỏng Hầm Lestrange."

I10_Inanimatus_Conjurus: { type: "Transfiguration", pron: "in-an-ih-MAH-tus CON-jur-us", src: "[T1:OotP + T6:HM]", mech: "Cải tạo bố cục vật vô tri trong phòng (bài luận khó McGonagall giao Năm 5 ngày 06/09/1995)." }
I11_Incacerata:          { type: "Conjuration", src: "[T6:Game cũ]", mech: "Biến thể tên cũ của Incarcerous." }

I12_Incarcerous:
  name: "Incarcerous Spell / Binding Jinx" | type: "Conjuration" | pron: "in-KAR-ser-us" | etym: "Anh incarcerate / Latin in carcerem" | src: "[T1:PS/PoA/OotP/HBP/DH]"
  mech: "Triệu dây thừng dày/mảnh từ không trung quấn trói chặt toàn thân (bậc thầy niệm không đũa/không lời còn bịt luôn miệng!). Phản chú: Diffindo, Emancipare, Finite."
  log:  "1992: Quirrell búng tay không đũa trói & bịt miệng Harry | 1994: Snape trói Lupin, Lupin/Sirius trói Pettigrew | 1996: Umbridge trói cổ Nhân mã Magorian | 1997: Harry bắn Inferi & Snape; Dolohov dùng không lời trói Ron bằng dây đen bóng ở Tottenham Court Road."

I13_Incarcifors: { type: "Transfiguration", src: "[T6:Game]", mech: "Biến vật thể bên cạnh thành lồng giam nhốt sinh vật/đối thủ." }

I14_Incendio:
  name: "Fire-Making Spell (+ Duo / Tria)" | type: "Charm, Conjuration" | pron: "in-SEN-dee-oh" | etym: "Latin incendium" | light: "Lửa đỏ cam (Tria: lửa xanh lam)" | src: "[T1:PS/CoS/GoF/HBP + T6]"
  mech: "Phóng tia lửa đốt cháy vật dễ cháy, nhóm lò, khắc chế Devil's Snare & Inferi (không phá nổi Horcrux!). Duo phóng cột lửa mạnh hơn; Tria tạo lửa xanh lam lan nhiều mục tiêu [HM]."
  counter: "Aguamenti, Glacius, (Extinguishing Spell)."
  log:  "31/07/1991: Hagrid dùng không lời từ chiếc ô hồng nhóm lửa túp lều biển | 01/09/1992: McGonagall dùng không lời nhóm lò văn phòng Snape | 08/1994: Arthur nhóm lò nhà Dursley | 30/06/1997: Thorfinn Rowle đốt rụi chòi Hagrid."

I15_Inflamare_Inflatus:
  Inflamare: "[T6:Game] Bắn cầu lửa nhỏ châm cháy từ xa."
  Inflatus:  "[T1:PoA + T6:Game] pron: in-FLAY-tus | Thổi phồng cơ thể như bóng bay trôi lên trần (ma thuật bột phát Harry thổi cô Marge 08/1993 -> Đội Đảo ngược phải chích xì hơi!). Khác Swelling Solution chỉ sưng cục bộ."

I16_Informous:           { type: "Charm", pron: "in-FOR-m-es", src: "[T6:Game]", mech: "Quét sinh vật ghi chép tự động vào sổ tay Folio Bruti." }
I17_Insect_Hex:          { type: "Hex", src: "[T6:Game]", mech: "Tấn công/gây hiệu ứng côn trùng nhẹ (khác Entomorphis biến trọn thành côn trùng)." }
I18_Instant_Scalping:    { type: "Hex", inc: "(Unnamed)", src: "[T1:GoF20]", mech: "Quét sạch tóc trên đầu tức thì (sách Basic Hexes; Harry gạch bỏ khi tìm cách đấu rồng)." }
I19_Memo_Routing:        { type: "Charm", inc: "(Unnamed)", src: "[T1:OotP]", mech: "Gấp giấy tím thành máy bay giấy tự bay qua thang máy tới đúng bàn nhân viên Bộ (thay đàn cú)." }
I20_Intruder_Charm:      { type: "Charm", inc: "(Unnamed)", src: "[T1:HBP4]", mech: "Báo chuông riêng khi có người lạ xâm nhập chu vi nhà (07/1996 Slughorn ếm ở Budleigh Babberton nhưng đang tắm nên không nghe!)." }
I21_Invisible_Ropes:     { type: "Charm/Conj", src: "[T1/T6]", mech: "Dây trói vô hình (cùng họ Brachiabindo)." }

J01_Jelly_Brain_Jinx:    { type: "Jinx (Mental)", inc: "(Unnamed)", src: "[T2:PM/DP]", mech: "Suy giảm nặng tư duy/phản xạ ('não thạch'); CĐV Holyhead Harpies bắn loạn tháng 09/1999." }
J02_Jelly_Fingers_Curse: { type: "Curse", inc: "(Unnamed)", src: "[T2:QA/DP]", mech: "Ngón tay mềm run như thạch không nắm được đũa/Snitch (trận Portree vs Appleby 06/1999)." }
J03_Jelly_Legs:          { ref: "Locomotor Wibbly (mục L14)." }
J04_Jinx_Against_Marriage: { type: "Jinx (Mental)", inc: "(Unnamed)", src: "[T2]", mech: "Gây trắc trở liên tiếp ngăn nạn nhân kết hôn." }

J05_Jinx_on_DADA_Post:
  type: "Persistent Curse" | inc: "(Unnamed)" | caster: "Lord Voldemort (~1956-1967)" | src: "[T1 + T2:JKR]"
  mech: "Không 1 giáo sư DADA nào giữ ghế quá trọn vẹn 1 năm học (Quirrell chết -> Lockhart mất trí -> Lupin lộ Người sói -> Crouch Jr. chịu Nụ hôn -> Umbridge bị Nhân mã lôi -> Snape bỏ trốn -> Amycus vào Azkaban). Miễn nhiễm Finite; CHỈ tan biến khi Voldemort chết ngày 02/05/1998."

K01_Knee_Reversal_Hex:
  type: "Hex" | inc: "(Unnamed)" | src: "[T1:QA + T2:BoS]"
  mech: "Xoay ngược khớp đầu gối ra sau (phổ biến khi ẩu đả thể thao; ghi nhận TK 11 khi Gertie Keddle bắn gã lội vào ruộng cải bắp nhặt bóng)."
K02_Knife_to_Aeroplane:  { type: "Transfiguration", src: "[T6]", mech: "Biến dao thật thành máy bay giấy bay lượn." }
K03_Knitting_Charm:      { type: "Charm", inc: "(Unnamed)", src: "[T1:CoS]", mech: "Kim đan tự động dệt áo len/khăn mới (Molly Weasley; khác Darning Spell chỉ vá lỗ cũ)." }
K04_Knockback_Jinx:      { ref: "Flipendo (vần F)." }

L01_Lacarnum_Inflamari:
  type: "Charm" | pron: "la-KAR-num in-flah-MAR-ee/ay" | etym: "Latin lacerna (áo choàng) + inflammare" | light: "Cầu lửa cam nhỏ" | src: "[T4:PS Film]"
  mech: "Châm cháy áo chùng đối thủ làm rối nhịp niệm chú (phim Q1 Hermione đốt áo Snape; Sách gốc dùng Bluebell Flames!)."

L02_Langlock:
  type: "Jinx / Hex" | pron: "LANG-lock" | etym: "Pháp langue (lưỡi) + Anh lock" | creator: "Severus Snape (Hoàng tử Lai)" | src: "[T1:HBP12/19]"
  mech: "Dán dính phẳng lưỡi lên vòm họng -> ú ớ không nói/niệm chú có lời được (vẫn dùng được Không lời). Khác Mimblewimble xoắn cuộn lưỡi! Harry bắn lên Peeves & 2 lần vào Filch (1996-97)."

L03_Lapifors:            { type: "Transfiguration", pron: "LAP-ih-fors", etym: "Latin lepus + -fors", src: "[T6:Game]", mech: "Biến tượng/vật nhỏ thành thỏ sống chui lỗ hẹp (song sinh Draconifors)." }
L04_Lashlabask:          { type: "Charm", src: "[T6]", mech: "Chùm tia sáng ép sinh vật đang quấn/bám chặt lập tức buông thả." }
L05_Laughing_Curse:      { type: "Curse", src: "[T6]", mech: "Ép cười sằng sặc tới kiệt sức (nặng hơn Rictusempra)." }
L06_Lawn_Creating:       { type: "Conjuration", src: "[T6]", mech: "Phủ thảm cỏ xanh lên đất trống." }
L07_Leek_Jinx:           { type: "Jinx", inc: "(Unnamed)", src: "[T1/T2:OotP]", mech: "Làm cây tỏi tây mọc phụt ra từ hai lỗ tai nạn nhân." }

L08_Legilimens:
  name: "Legilimency Spell" | type: "Mind Magic" | pron: "leh-JIH-lih-menz" | etym: "Latin legere (đọc) + mens (tâm trí)" | src: "[T1:OotP24/37 + T3:FB1]"
  mech: "Lướt sâu vào ký ức, cảm xúc, nỗi sợ (hiện thành mảng hình ảnh chớp nhanh — KHÔNG phải 'đọc sách' thô kiểu Muggle!). Giao tiếp mắt là chìa khóa; phát hiện nói dối gần như tuyệt đối (Dumbledore dùng với Kreacher OotP37; Voldemort với Wormtail GoF1). Queenie Goldstein [FB1] là thiên phú bẩm sinh không cần đũa ('People are easiest to read when they're hurting')."
  counter_and_harm: "Chặn duy nhất bằng Occlumency (Bế quan bí thuật: Snape, Dumbledore, Bellatrix dạy Draco HBP15). Xâm nhập cưỡng bức thô bạo phá hủy vĩnh viễn não (Bertha Jorkins 1994)."

L09_Levicorpus_and_Liberacorpus:
  type: "Dark Jinx (thiết kế gốc Không lời: nvbl) & Counter-jinx" | pron: "leh-vee-KOR-pus | lib-er-ah-KOR-pus" | creator: "Severus Snape (1970s)" | light: "Trắng/Xanh băng/Vàng nhạt" | src: "[T1:OotP28, HBP12, DH26]"
  mech: "Levicorpus giật tung & treo ngược nạn nhân lơ lửng bằng 1 mắt cá chân (vạt áo tụt che mặt). Liberacorpus cắt ngay lực treo làm nạn nhân rơi phịch thẳng xuống sàn!"
  log:  "1970s: thành mốt cả Hogwarts -> James dùng chính bùa của Snape treo ngược Snape | 08/1994 (GoF9): Hermione nghi Tử thần Thực tử dùng treo ngược gia đình Roberts | 1996 (HBP12): Harry lỡ thử lên Ron rồi giải bằng Liberacorpus | 01/05/1998 (DH26): Harry dùng Liberacorpus giải bùa của Hermione tại Hầm Lestrange."

L10_Levioso:
  type: "Charm (Levitation)" | pron: "leh-vee-OH-soh" | src: "[T6:HL 1890s]"
  mech: "Bùa cổ hơn Wingardium Leviosa (Dinah Hecat dạy 1890): nâng thẳng mục tiêu lơ lửng tại chỗ (0 chỉnh đường bay), NHƯNG dùng trực tiếp được lên NGƯỜI & SINH VẬT để phá thế đứng, phá khiên vàng & chặn Diricawl biến mất."

L11_Liberare:            { type: "Charm", src: "[T6]", mech: "Phá mở cửa bằng ma lực (bị chặn bởi Anti-Alohomora chuyên biệt cùng Annihilare, Dunamis, Emancipare)." }
L12_Lightning_Spell:     { type: "Dark Spell", src: "[T6]", mech: "Phóng sét gây tê liệt/bỏng (khác tia sét riêng của Grindelwald)." }
L13_Limbo_Mist_Anticharm: { type: "Counter-charm", inc: "(Unnamed)", src: "[T1:GoF + Prop]", mech: "Giải thoát khỏi Sương mù Vàng (Anti-gravity Mist đảo ngược Trên–Dưới trong Mê cung 1995); khuyến cáo cất khăn dài/thú nhỏ trước khi niệm." }

L14_Locomotor_Family:
  Locomotor_Object: "pron: LOH-koh-moh-tor [Tên vật] | Nâng vật cách đất vài tấc dẫn đi theo mũi đũa (Tonks: 'Locomotor Trunk!' OP3; Flitwick chuyển rương Trelawney; Locomotor Bellows thổi lò rèn)."
  Locomotor_Mortis: "Leg-Locker Curse (LOH-koh-moh-tor MOR-tis) | Khóa dính chặt 2 chân chỉ nhảy lò cò (Draco lên Neville PS13; Ron & Hermione từng định bắn lên Snape lúc làm trọng tài!). Giải: Finite Incantatem."
  Locomotor_Wibbly: "Jelly-Legs Curse/Jinx (LOH-koh-moh-tor WIB-lee) | Hai chân mềm oặt như thạch khuỵu sụp (sách Vindictus Viridian; khi va chạm đồng thời Furnunculus -> mặt Crabbe mọc tua tủa xúc tu!). Khác Tarantallegra ép chân nhảy múa!"

L15_Lumos:
  name: "Wand-Lighting Charm (+ Duo / Maxima / Solem)" | type: "Charm" | pron: "LOO-mos (DOO-oh / MAK-sih-mah / SOH-lem)" | etym: "Latin lumen (ánh sáng)" | light: "Trắng ấm" | creator: "Levina Monkstanley (1772, Sở Bí Mật)" | src: "[T1 + T2:BoS/PM + T4 + T6]"
  history: "Chưa hề tồn tại trước TK 18! Monkstanley dùng công khai năm 1772 tại Bộ tìm bút lông rơi góc bụi; phù thủy Đức Garvin Lügner nhận vơ khi làm Bột Bóng tối (vốn chỉ làm tối đèn nhẹ) bị vạch trần."
  mechanics_and_warning: "Chiếu sáng đầu đũa & làm lộ lối vào giấu phép; NGƯỜI NIỆM VẪN NIỆM ĐƯỢC BÙA KHÁC TRONG LÚC LUMOS ĐANG SÁNG! Cảnh báo Miranda Goshawk: mất tập trung có thể ĐỐT CHÁY VĨNH VIỄN CÂY ĐŨA! Phản chú duy nhất tắt đèn: Nox. (02/08/1995: Harry gọi 'Lumos!' không cầm đũa vẫn làm cây đũa rơi dưới đất phát sáng!)."
  variants_3: "Lumos Duo [T6]: tia đèn pin chiếu xa xua Hinkypunk/Gytrash | Lumos Maxima [T4:PoA/HBP]: cầu sáng treo lơ lửng soi cả hang lớn | Lumos Solem [T4:PS + T6]: tia nắng chói nóng khắc chế Devil's Snare (phải đeo kính râm khi tập Năm 7 [HM]; Sách gốc Q1 dùng Bluebell Flames!)."

L16_Lycacomia_Curse:     { type: "Dark Curse [Prop T4:PoA — Tranh cãi Canon]", mech: "Chỉ xuất hiện trên đạo cụ sách phim Q3; sách gốc khẳng định chỉ lây Lycanthropy qua vết cắn Người sói lúc trăng tròn." }
```
