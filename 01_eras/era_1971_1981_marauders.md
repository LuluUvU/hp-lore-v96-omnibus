---
shard_id: "era_1971_1981_marauders"
scope: "ON_DEMAND"
era_lock: "1971 - 1981 (Thế Hệ Đạo Tặc & Chiến Tranh Pháp Thuật Thứ Nhất)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS"]
triggers: ["ERA_1970", "Marauders", "Đạo tặc", "James Potter", "Lily Evans", "Sirius Black", "Remus Lupin", "Peter Pettigrew", "Snape trẻ", "Regulus Black", "Chiến tranh thứ nhất", "1971", "1976", "1979", "1981"]
timeline_locks:
  - "1968: Biểu tình Quyền Á phù thủy & bạo loạn thuần chủng | 1971-09-01: Nhóm Đạo tặc, Lily & Snape nhập học; trồng Cây Liễu Roi"
  - "1974-75: 3 Đạo tặc hóa Animagus & vẽ Bản đồ; Bộ trưởng Eugenia Jenkins từ chức (1975) -> Harold Minchum; Gilderoy Lockhart nhập học 01/09/1975"
  - "1976: Trò đùa Lều Hét & Ký ức tệ nhất của Snape (06/1976) | 1979: Regulus đánh tráo Mề đay; James & Lily kết hôn"
  - "1980: Lời Tiên tri Trelawney; Millicent Bagnold làm Bộ trưởng; Harry & Neville chào đời (31/07 & 30/07)"
  - "1981-10-31: Đêm Halloween Godric's Hollow -> Voldemort mất xác, Sirius vào Azkaban, kết thúc Chiến tranh 1"
---

# KHÓA THỜI ĐẠI 8 TRỤC: `ERA_1971_1981` (THẾ HỆ ĐẠO TẶC & CHIẾN TRANH THỨ NHẤT)

```yaml
world_era_lock_blueprint:
  01_Time_and_Power:
    uk_ministers: "Eugenia Jenkins (1968-1975 — xử lý biểu tình Quyền Á phù thủy 1968 [Idris Oakby] & bạo loạn thuần chủng, bị ép từ chức 1975 vì không chặn nổi Voldemort) -> Harold Minchum (1975-1980 — phái cứng rắn tăng cường Giám ngục Azkaban) -> Millicent Bagnold (1980-1990)."
    dmle_hawk:    "Bartemius Crouch Sr. (Trưởng DMLE) áp dụng biện pháp sắt: cho phép Thần Sáng dùng 3 Lời nguyền Không thể Tha thứ, tống giam không xét xử (Sirius Black 11/1981!)."
    hogwarts_ht:  "Albus Dumbledore (nhậm chức ~1956–1966 -> thành trì an toàn nhất nước Anh giữa chiến tranh)."

  02_Law_and_Enforcement:
    laws:         "Đạo luật Bảo mật, The Trace (1875), Lệnh Cấm Phối giống (1965), Luật Rappaport Mỹ ĐÃ BÃI BỎ (1965!). Cuối thập niên 1970: thiết quân luật ngầm, cấp phép Thần Sáng bắn giết / dùng Unforgivables lên Tử thần Thực tử."
    secrecy_war:  "Muggle thấy sương mù, mất tích & vụ nổ kỳ lạ; Bộ liên tục cử Obliviators bịt miệng."

  03_Magic_and_Tech_Lock:
    CRITICAL_NOT_YET:
      - "CHƯA CÓ Độc dược Bả Sói (Wolfsbane Potion — Damocles Belby phát minh SAU giữa thập niên 1970s!) -> Remus Lupin KHÔNG có thuốc giữ lý trí lúc trăng tròn -> buộc phải giam tại Lều Hét & cần 3 Animagus bầu bạn!"
      - "CHƯA CÓ: Firebolt (1993), Nimbus 2000/2001 (1991-92 — thời này đỉnh cao là Nimbus 1000/1500/1700!), Weasleys' Wizard Wheezes (1996), Đạo luật chống Người sói Umbridge (1993), Bùa Taboo (1997)."
    NEW_IN_ERA:   "Cây Liễu Roi vừa trồng (~1971) | Bản đồ Đạo tặc (~1975) & Gương Hai Chiều (James-Sirius) | Các bùa sáng chế của Hoàng tử Lai (Severus Snape viết lề sách: Sectumsempra, Levicorpus [thành mốt cả trường!], Liberacorpus, Muffliato, Langlock, Toenail-Growing Hex) | Lời nguyền ghế DADA ĐÃ KÍCH HOẠT!"

  04_Society_and_Class_Gravity:
    atmosphere:   "Khủng bố & nghi kỵ bao trùm nước Anh (không ai biết hàng xóm hay bạn thân có bị Imperius không!). Trong trường Hogwarts, sinh viên Slytherin cực đoan (Mulciber, Avery, Evan Rosier, Bellatrix/Narcissa khóa trên) công khai ngưỡng mộ 'Kẻ Chớ Gọi Tên' và tuyển quân."
    social_pain:  "Dư chấn bạo loạn thuần chủng 1968 sau khi Bộ trưởng gốc Muggle đầu tiên Nobby Leach mất ghế; nhà Black đốt bỏ Sirius (16t, ~1975) & Andromeda khỏi thảm gia phả."

  05_Economy_and_Transit:
    transit:      "Hogwarts Express, Mạng Floo, Độn thổ, chổi Nimbus đời đầu, Mô-tô bay của Sirius Black; mạng liên lạc Thần Hộ mệnh của Hội Phượng hoàng Đời 1."

  06_Hogwarts_and_Global_Schools:
    staff_1970s:  "Albus Dumbledore (HT), Minerva McGonagall (Biến/Gryf), Horace Slughorn (Độc dược/Sly — Slug Club có Lily Evans & Regulus!), Filius Flitwick (Bùa/Rav từ 1971), Pomona Sprout (Thảo dược/Huff), Silvanus Kettleburn (CoMC từ 1969), Cuthbert Binns (Lịch sử), Poppy Pomfrey (Y tá), Argus Filch (Giám thị từ ~1973, thay Apollyon Pringle!), Rubeus Hagrid (Người giữ khóa), Sybill Trelawney (tuyển vào 1980 sau Lời Tiên tri!)."

  07_Active_Cast_and_Factions:
    hogwarts_1971_78: "Gryffindor: James Potter (Thủ lĩnh Nam sinh Y7), Lily Evans (Thủ lĩnh Nữ sinh Y7), Sirius Black, Remus Lupin (Huynh trưởng Y5), Peter Pettigrew, Mary Macdonald | Slytherin: Severus Snape, Regulus Black (nhập học 1972), Avery, Mulciber, Evan Rosier, Lucius Malfoy (khóa trên -> tốt nghiệp ~1972), Narcissa Black, Bellatrix Black (khóa trên), Barty Crouch Jr. (khóa dưới!) | Ravenclaw: Gilderoy Lockhart (nhập học 01/09/1975!)."
    war_1_factions:   "Hội Phượng hoàng Đời 1 (Dumbledore, James & Lily, Sirius, Lupin, Pettigrew [kẻ phản bội!], Gideon & Fabian Prewett, Marlene McKinnon, Edgar Bones, Frank & Alice Longbottom, Moody, Hagrid, Emmeline Vance, Elphias Doge, Sturgis Podmore, Benjy Fenwick, Dorcas Meadowes, Caradoc Dearborn) vs Tử thần Thực tử (Voldemort, Bellatrix, Lestrange, Lucius, Dolohov, Rookwood, Rosier, Karkaroff, Snape [đến 1980 đổi phe!], Regulus [đào ngũ 1979!])."

  08_Era_Quarantine_and_Hooks:
    BAN_FUTURE:   "CẤM 100％: Harry/Ron/Hermione đi học (chỉ sinh 1980!), Wolfsbane Potion (trước cuối 1970s), Nimbus 2000/Firebolt, Dobby tự do, Umbridge, Cedric/Luna/Draco đi học, Triwizard 1994, Horcrux bị phe thiện biết (chỉ Regulus tự đoán năm 1979!)."
    rp_hooks:     "1. Nhập học 1971–76 giữa chiến tranh lạnh Gryffindor–Slytherin & bí mật Đạo tặc tại Lều Hét | 2. Ngăn chặn hoặc chứng kiến rạn nứt tháng 06/1976 (Snape–Lily) | 3. Điệp vụ ngầm của Regulus Black năm 1979 | 4. Nhiệm vụ sinh tử của Hội Phượng hoàng Đời 1 (1980–81) săn tìm nội gián trước đêm Halloween 31/10/1981!"
```
