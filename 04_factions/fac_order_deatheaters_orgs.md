---
shard_id: "fac_order_deatheaters_orgs"
scope: "ON_DEMAND"
era_lock: "1600s - 2021+"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE", "T4:WB-FILMS", "T6:GAMES-PARKS"]
triggers: ["Hội Phượng hoàng", "Order of the Phoenix", "Tử thần Thực tử", "Death Eaters", "Knights of Walpurgis", "Đoàn quân Dumbledore", "D.A.", "Inquisitorial Squad", "Đội Thanh tra", "Snatchers", "Slug Club", "S.P.E.W.", "Grindelwald", "Second Salemers", "Scourers", "Ranrok", "Rookwood", "Tổ chức R", "STV"]
timeline_locks:
  - "1600s: Scourers Bắc Mỹ hoạt động -> MACUSA (1693) truy diệt đầu tiên"
  - "1890-1891 [T6:HL]: Khởi nghĩa Yêu tinh Ranrok & băng đảng phù thủy Hắc ám Victor Rookwood"
  - "1920s-1945: Liên minh Grindelwald ('For the Greater Good') & Hội Salem Đệ Nhị (1926)"
  - "1946-1965 -> 1998: Voldemort lập Knights of Walpurgis -> Tử thần Thực tử | 1970s: Hội Phượng hoàng Đời 1"
  - "1995-10-05 / 10-09: Lập D.A. (Đầu Heo -> Phòng Yêu Cầu) | 1996 đầu năm: Đội Thanh tra Umbridge"
  - "1997-1998: Nhóm Snatchers săn tiền thưởng & kháng chiến D.A. của Neville tại Hogwarts"
---

# HỒ SƠ `16` TỔ CHỨC & PHE PHÁI (`4L_COMPETENT_DEFENSE` · ĐỦ MỌI THỜI ĐẠI)

## I. PHE KHÁNG CHIẾN & HỌC ĐƯỜNG (`1970s – 1998`)
```yaml
F01_Order_of_the_Phoenix:
  founded:     "Đời 1: thập niên 1970 (Chiến tranh Pháp thuật 1) | Đời 2: đêm 24/06/1995 (tái lập ngay sau Voldemort hồi sinh)."
  leader_hq:   "Albus Dumbledore (1970-1997) -> Alastor Moody / Kingsley Shacklebolt. HQ: Số 12 Grimmauld Place (1995-97, Fidelius) -> Hang Sóc (1996-97) -> Shell Cottage (1998)."
  comms:       "Thần Hộ mệnh biết nói (Dumbledore sáng chế — không chặn/không giả giọng) + Mạng chân dung + Đài lậu Potterwatch (1997-98, Lee Jordan/Kingsley/Lupin/Fred)."
  roster_44:   # Danh sách đầy đủ HP Lexicon (gồm cả 2 đời + cộng tác sát)
    fallen_1st: "James & Lily Potter, Gideon & Fabian Prewett (5 Tử thần Thực tử mới hạ nổi!), Marlene McKinnon (cả gia đình), Benjy Fenwick, Caradoc Dearborn, Dorcas Meadowes, Edgar Bones (cả gia đình), Frank & Alice Longbottom (mất trí vĩnh viễn)."
    fallen_2nd: "Sirius Black (20/06/1996), Emmeline Vance (07/1996), Albus Dumbledore (30/06/1997), Alastor 'Mad-Eye' Moody (27/07/1997), Ted Tonks (chạy trốn 1998), Fred Weasley, Remus Lupin, Nymphadora Tonks (02/05/1998), Severus Snape (gián điệp 2 mang, 02/05/1998)."
    survivors:  "Aberforth Dumbledore, Andromeda Tonks, Arthur & Molly Weasley, Bill, Charlie, George, Ron, Ginny, Harry, Hermione, Fleur Delacour, Kingsley Shacklebolt, Minerva McGonagall, Rubeus Hagrid, Olympe Maxime, Elphias Doge, Dedalus Diggle, Hestia Jones, Sturgis Podmore (bị Imperius 1995), Mundungus Fletcher, Arabella Figg (Squib), Lee Jordan, dì Muriel (+ kẻ phản bội đời 1: Peter Pettigrew)."
  4L_defense_and_flaw:
    L1_Secrecy: "Fidelius Charm + Imperturbable Charm cửa bếp." | L2_Intel: "Nội gián Bộ (Kingsley, Tonks, Arthur) & Snape trong Tử thần." | L3_Comms: "Patronus bất khả giả mạo." | L4_Combat: "Hầu hết là Auror/Bậc thầy."
    Real_Flaw:  "Thiếu nhân lực & tài chính; cái chết của Dumbledore làm loãng Fidelius (~20 Secret-Keeper); lỗ hổng tình báo từ tính ích kỷ của Mundungus & sự khinh miệt Kreacher (Sirius)."

F02_Dumbledores_Army:
  aliases:    "The D.A. / Defence Association (tên do Ginny & Cho chốt)"
  timeline:   "Họp thành lập: 05/10/1995 (Quán Đầu Heo, Hogsmeade) -> buổi tập 1: 09/10/1995 (Phòng Yêu Cầu) -> tái lập kháng chiến 1997-98 (Neville, Ginny, Luna)."
  comms_sec:  "Đồng Galleon giả ếm Protean Charm (đổi số ngày giờ & nóng lên báo hiệu) + Tờ giấy ký tên ếm lời nguyền 'SNEAK' (Hermione)."
  members_28: "Harry, Hermione, Ron, Ginny, Fred, George, Neville, Luna, Cho Chang, Marietta Edgecombe (phản bội!), Lee Jordan, Katie Bell, Alicia Spinnet, Angelina Johnson, Lavender Brown, Parvati & Padma Patil, Dean Thomas, Seamus Finnigan, Colin & Dennis Creevey, Hannah Abbott, Susan Bones, Ernie Macmillan, Justin Finch-Fletchley, Zacharias Smith, Terry Boot, Michael Corner, Anthony Goldstein."
  4L_flaw:    "Phòng Yêu Cầu chống dò tìm & chặn Độn thổ; LỖ HỔNG THẬT: (1) Willy Widdershins nghe lén tại quán Đầu Heo đổi án bồn cầu nổ; (2) Marietta sợ ảnh hưởng công việc mẹ ở Bộ -> chỉ điểm phòng họp -> giải cứu bằng Dumbledore tự nhận tội & Kingsley sửa ký ức Marietta!"

F03_Inquisitorial_Squad:
  timeline:   "Đầu năm 1996 (OP28-29) — lập bởi Dolores Umbridge; giải tán khi Dumbledore phục chức 06/1996."
  powers:     "Đeo huy hiệu chữ 'I' bạc nhỏ; kiểm tra bưu kiện, theo dõi & QUYỀN TRỪ ĐIỂM CẢ HUYNH TRƯỞNG NHÀ KHÁC!"
  members_8:  "Draco Malfoy, Vincent Crabbe, Gregory Goyle, Pansy Parkinson, Millicent Bulstrode, Warrington, Montague & 1 nữ sinh Slytherin Năm 6."
  flaw:       "Bị HS cả trường thù ghét & đánh úp lén sau khi song sinh Weasley rời trường (Warrington nổi da cốm ngô; Pansy mọc gạc hươu!)."

F04_Slug_Club_and_SPEW:
  Slug_Club:  "Horace Slughorn (1930s-1981 & 1996-97+) — câu lạc bộ kết nối học sinh có tài năng hoặc gia thế khủng (Tom Riddle, Abraxas Malfoy, Lily Evans, Snape, Gwenog Jones, Barnabas Cuffe, Harry, Hermione, Ginny, Blaise, Cormac McLaggen, Marcus Belby). Lỗ hổng: hay thiên vị/bị thao túng bởi học sinh khéo nịnh (Riddle!)."
  SPEW:       "Society for the Promotion of Elfish Welfare (Hermione lập 1994, huy hiệu giá 2 Sickles, thủ quỹ Ron, thư ký Harry). Bị cả phù thủy lẫn đa số gia tinh bếp Hogwarts xa lánh (giận vì đan mũ giải phóng giấu dưới rác!) — nhưng khơi gợi ý thức đối đãi tử tế Kreacher/Dobby."
```

## II. PHE HẮC ÁM & CHỢ ĐEN (`1600s – 1998`)
```yaml
F05_Death_Eaters:
  origin:      "Lập khoảng 1946-1965 (tên sơ khai thời học sinh Slytherin thập niên 1940s: 'Knights of Walpurgis'). Phục tùng Lord Voldemort; xăm Dấu hiệu Hắc ám (Protean Charm) ở cẳng tay trái."
  inner_circle: "Bellatrix, Rodolphus & Rabastan Lestrange | Lucius & (liên đới) Narcissa Malfoy | Barty Crouch Jr. | Antonin Dolohov | Augustus Rookwood (nội gián Sở Bí Mật) | Severus Snape (điệp viên 2 mang!) | Yaxley | Thorfinn Rowle | Travers | Avery | Mulciber | Walden Macnair | Nott Sr. | Crabbe Sr. | Goyle Sr. | Jugson | Gibbon | Selwyn | Amycus & Alecto Carrow | Evan Rosier | Regulus Black (đào ngũ 1979) | Igor Karkaroff (phản bội khai tên 1981 -> bị giết 1996) | Peter Pettigrew | Fenrir Greyback (đồng minh không được xăm Dấu hiệu!)."
  4L_defense_and_flaw:
    L1_Fear:    "Khủng bố tâm lý, Imperius bộ máy (Thicknesse 1997), kiểm duyệt Daily Prophet, bùa Taboo toàn quốc (01/08/1997)."
    L2_Cells:   "Tách vòng trong/ngoài; ẩn tại Phủ Malfoy & Grimmauld bị bao vây."
    Real_Flaw:  "Phục tùng dựa trên SỢ HÃI chứ không trung thành -> phản bội/chạy trốn khi mất chỗ dựa (1981: Lucius khai gian Imperius; Karkaroff bán đồng bọn); khinh thường Gia tinh, trẻ con & tình mẫu tử (Regulus, Kreacher, Narcissa nói dối ở Rừng Cấm!)."

F06_Snatchers:
  timeline:   "1997-1998 (thời Voldemort chiếm Bộ Pháp thuật)."
  role:       "Đội săn tiền thưởng ô hợp (lùng bắt phù thủy gốc Muggle, HS bỏ trốn, Kẻ bị truy nã để nhận vàng Bộ). Nhóm nổi bật: Fenrir Greyback, Scabior (làm lộ mặt Harry do sẹo mờ 03/1998!). Điểm yếu: tham lam, thiếu kỷ luật, tranh công."

F07_Grindelwald_Alliance_1920s_1945:
  ideology:   "'For the Greater Good' (Vì lợi ích tối thượng) — lật đổ Đạo luật Bảo mật 1692 để phù thủy cai trị Muggle."
  hq_members: "Căn cứ/nhà ngục Nurmengard (Áo). Cốt cán: Vinda Rosier, Abernathy (lưỡi rắn), Krall (bị lửa xanh thiêu vì nghi ngờ 1927!), Carrow, Nagel, Krafft, Gunnar Grimmson (thợ săn đánh thuê), Queenie Goldstein (tạm thời 1927-32), Credence Barebone (1927-32)."
  4L_flaw:    "Thao túng diễn thuyết đại chúng bậc thầy & mạng lưới chính trị trong Bộ Đức (Anton Vogel); gãy đổ khi vỡ Khế ước Máu & thua trận tay đôi lịch sử năm 1945 trước Dumbledore."

F08_Second_Salemers_and_Scourers:
  Scourers_1600s:  "[T2:JKR/FB] Băng lính đánh thuê phù thủy vô luật pháp Bắc Mỹ TK 17: săn tiền thưởng, tra tấn, buôn phù thủy & giao nộp cả No-Maj vô tội cho kẻ săn phù thủy lấy vàng. Mục tiêu ĐẦU TIÊN bị MACUSA (1693) xét xử/tử hình -> tàn quân trốn vào xã hội No-Maj, diệt con có phép & truyền nỗi thù hận phép thuật đời sau."
  Second_Salemers: "[T3:FB1] New Salem Philanthropic Society (NY 1926) — tổ chức bài phù thủy của Mary Lou Barebone (cùng con nuôi Credence, Chastity, Modesty), biểu tình rải truyền đơn tại Steen National Bank & đòi Thượng nghị sĩ Shaw hỗ trợ."
```

## III. TỔ CHỨC MỞ RỘNG GAME (`[T6]`), XÃ HỘI & THỂ THAO
```yaml
extended_and_civic_orgs:
  F09_Ranrok_Loyalists_1890: "[T6:HL] Quân nổi dậy Yêu tinh cực đoan do Ranrok dẫn dắt (đào mỏ Goblin silver & giếng Ma thuật Cổ đại quanh Cao nguyên 1890-91). Liên minh tạm với băng Victor Rookwood."
  F10_Rookwood_Gang_1890:    "[T6:HL] Băng đảng phù thủy Hắc ám & kẻ săn trộm sinh vật (Ashwinders & Poachers) do Victor Rookwood + Theophilus Harlow chỉ huy; đóng tại Hogsmeade/Highlands."
  F11_Cabal_R_1980s:         "[T6:HM] Hội kín phù thủy Hắc ám săn tìm Ổ khóa Bị nguyền rủa (Cursed Vaults) tại Hogwarts thập niên 1980-90; thành viên: Peregrine, Patricia Rakepick (phản bội), Eustace Burke (nội gián St. Mungo), và các con cờ bị ép."
  F12_Statute_Task_Force:    "[T6:WU] Đội Đặc nhiệm Bảo mật Quốc tế thành lập thời khủng hoảng The Calamity (gồm Harry Potter, Hermione, Grim Fawley, Constance Pickering, Gethsemane Prickle)."
  F13_Dark_Force_Defence_League: "Tổ chức dân sự cổ vũ phòng chống Hắc thuật (từng trao giải cho Gilderoy Lockhart 5 lần liên tiếp 'Nụ cười quyến rũ nhất' của Witch Weekly? Không — đó là Witch Weekly; DFDL từng nhận Lockhart làm thành viên danh dự!)."
  F14_STV_and_Goblin_Groups: "Society for Tolerance of Vampires (STV — trụ sở Hẻm Xéo) | Brotherhood of Goblins (B.O.G.) | Society for Distressed Witches (Dorcas Wellbeloved) | Society for Reformation of Hags (Honoria Nutcombe)."
  F15_Headless_Hunt:         "Hội Kỵ sĩ Không đầu của ma (Sir Patrick Delaney-Podmore; từ chối Nick Suýt Mất Đầu vì còn dính nửa phân gân cổ!)."
  F16_Sports_and_Clubs:      "Q.U.A.B.B.L.E. (Dunbar Oglethorpe) | National Gobstone Association | International Symposium of Animagi | British Wizard Duelling Association | Frog Choir & CLB Cờ/Gobstones/Thẻ Phù thủy Hogwarts."
```
