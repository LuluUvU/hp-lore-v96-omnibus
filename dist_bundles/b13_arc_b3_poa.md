# BUNDLE: B13 (`b13_arc_b3_poa.md`) | SCOPE: ON_DEMAND
# BUILD_VERSION: 2026-12-30_1755 | CANARY_TOKEN: HP-OMNI-B13-FA24A7
# BUNDLE_TRIGGERS: Q3, Azkaban, Prisoner of Azkaban, 1993, 1994, Sirius Black, Lupin, Pettigrew, Scabbers, Buckbeak, Marauder's Map, Shrieking Shack, Patronus, Time-Turner
# INCLUDED_SHARDS: 23/23 | PENDING_STUBS: 0

## TABLE OF CONTENTS
| # | Shard | Triggers | Contains | ~Tok |
| :-: | :--- | :--- | :--- | :---: |
| [`01`](#s01) | `07_timeline_arcs/b3_poa/00_b3_poa_index.yaml` | *(dùng triggers của bundle)* | keys: chapters, b3_ch01_02_lylan_lexicon_highlights, b3_ch03_04_lylan_lexicon_highlights, b3_ch05_06_lylan_lexicon_highlights, b3_ch07_08_lylan_lexicon_highlights, b3_ch09_10_lylan_lexicon_highlights… | `~7,317` |
| [`02`](#s02) | `07_timeline_arcs/b3_poa/ch01.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch01_forensics | `~2,299` |
| [`03`](#s03) | `07_timeline_arcs/b3_poa/ch02.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,589` |
| [`04`](#s04) | `07_timeline_arcs/b3_poa/ch03.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch03_forensics | `~2,328` |
| [`05`](#s05) | `07_timeline_arcs/b3_poa/ch04.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,601` |
| [`06`](#s06) | `07_timeline_arcs/b3_poa/ch05.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch05_forensics | `~3,010` |
| [`07`](#s07) | `07_timeline_arcs/b3_poa/ch06.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,868` |
| [`08`](#s08) | `07_timeline_arcs/b3_poa/ch07.md` | *(dùng triggers của bundle)* | B3_POA_CH07 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch07_forensics | `~3,509` |
| [`09`](#s09) | `07_timeline_arcs/b3_poa/ch08.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,985` |
| [`10`](#s10) | `07_timeline_arcs/b3_poa/ch09.md` | *(dùng triggers của bundle)* | B3_POA_CH09 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch09_forensics | `~3,294` |
| [`11`](#s11) | `07_timeline_arcs/b3_poa/ch10.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,948` |
| [`12`](#s12) | `07_timeline_arcs/b3_poa/ch11.md` | *(dùng triggers của bundle)* | B3_POA_CH11 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch11_forensics | `~2,959` |
| [`13`](#s13) | `07_timeline_arcs/b3_poa/ch12.md` | *(dùng triggers của bundle)* | B3_POA_CH12 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window | `~3,006` |
| [`14`](#s14) | `07_timeline_arcs/b3_poa/ch13.md` | *(dùng triggers của bundle)* | B3_POA_CH13 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch13_forensics | `~2,788` |
| [`15`](#s15) | `07_timeline_arcs/b3_poa/ch14.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch14_forensics | `~3,984` |
| [`16`](#s16) | `07_timeline_arcs/b3_poa/ch15.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch15_forensics | `~3,868` |
| [`17`](#s17) | `07_timeline_arcs/b3_poa/ch16.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch16_forensics | `~3,824` |
| [`18`](#s18) | `07_timeline_arcs/b3_poa/ch17.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch17_forensics | `~3,851` |
| [`19`](#s19) | `07_timeline_arcs/b3_poa/ch18.md` | *(dùng triggers của bundle)* | YAML: chapter, title_en, title_vi_lylan, date_window | `~2,914` |
| [`20`](#s20) | `07_timeline_arcs/b3_poa/ch19.md` | *(dùng triggers của bundle)* | B3_POA_CH19 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window | `~2,845` |
| [`21`](#s21) | `07_timeline_arcs/b3_poa/ch20.md` | *(dùng triggers của bundle)* | B3_POA_CH20 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window | `~2,845` |
| [`22`](#s22) | `07_timeline_arcs/b3_poa/ch21.md` | *(dùng triggers của bundle)* | B3_POA_CH21 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window, b3_ch21_forensics | `~3,660` |
| [`23`](#s23) | `07_timeline_arcs/b3_poa/ch22.md` | *(dùng triggers của bundle)* | B3_POA_CH22 \| 1 beat/scene \| YAML: chapter, title_en, title_vi_lylan, date_window | `~3,366` |
> **Pending stubs (0):** Đã điền đủ 100%.

---

<a id="s01"></a>
<!-- ==================== [01] SOURCE: 07_timeline_arcs/b3_poa/00_b3_poa_index.yaml ==================== -->
---
shard_id: "b3_poa_00_b3_poa_index"
scope: "ON_DEMAND"
format: "BOOK_DAY_BY_DAY_INDEX"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
---
chapters: []

b3_ch01_02_lylan_lexicon_highlights:
  - { en: "Owl Post", lylan: "Hộp thư cú", note: "Tạo nhịp mở đầu và khép lại vòng tròn đối xứng (Ch.22: Lại hộp thư cú)." }
  - { en: "Aunt Marge's Big Mistake", lylan: "Sai lầm lớn của cô Marge (bản khác: dì Marge)", note: "Tách đúng vai vế chị gái của dượng Vernon." }
  - { en: "Curse-Breaker", lylan: "Phá nguyền / Chuyên viên phá lời nguyền", note: "Giới thiệu nghề nghiệp nguy hiểm đầu tiên tại Gringotts Ai Cập (Bill Weasley)." }
  - { en: "The Monster Book of Monsters", lylan: "Quái thư của Quái vật", note: "Đạo cụ trung tâm nối thẳng tới tiết học của Hagrid ở Ch.06." }
  - { en: "Pocket Sneakoscope", lylan: "Kính dò lén bỏ túi", note: "Thiết bị dò Hắc ám đầu tiên xuất hiện trong toàn bộ 7 quyển." }
  - { en: "Lumos Maxima (T4 only)", lylan: "không có trong T1", note: "Nguyên tác T1 Harry dùng đèn pin thường (torch) để tránh vi phạm The Trace." }
b3_ch03_04_lylan_lexicon_highlights:
  - { en: "The Knight Bus", lylan: "Chuyến xe đò Hiệp sĩ", note: "Chơi chữ đồng âm tiếng Anh Knight / Night (hiệp sĩ / ban đêm) — tiếng Việt ưu tiên giữ nghĩa Hiệp sĩ bảo hộ." }
  - { en: "The Leaky Cauldron", lylan: "Quán Cái Vạc Lủng", note: "Từ Nam Bộ 'lủng' (thủng/rò) giữ nét cũ kỹ dân dã gần với nguyên gốc 'leaky'." }
  - { en: "Firebolt", lylan: "Tia Chớp", note: "Mẫu chổi đua xuất sắc nhất thế giới phù thủy thời điểm 1993." }
  - { en: "Rat Tonic", lylan: "Thuốc bổ chuột", note: "Lọ thuốc màu đỏ nhỏ cho Scabbers ở Magical Menagerie." }
  - { en: "Bighead Boy", lylan: "Đầu to / Thằng nhóc tự đại", note: "Màn phá chữ huy hiệu Head Boy cực duyên của cặp song sinh." }
  - { en: "Shrunken Head (T4 only)", lylan: "không có trong T1", note: "Cái đầu teo hài hước trên xe buýt được bổ sung riêng cho bản phim 2004." }
b3_ch05_06_lylan_lexicon_highlights:
  - { en: "Dementor", lylan: "Giám ngục Azkaban", note: "Tạo uy lực thị giác và sắc thái rùng rợn ngay trong tên gọi, thay vì dịch sát gốc 'kẻ gây điên'." }
  - { en: "Hippogriff", lylan: "Bằng mã", note: "Từ ghép Hán Việt cực chuẩn (Bằng = chim đại bàng lớn + Mã = ngựa), truyền tải đúng hình thái sinh vật thần thoại." }
  - { en: "Animagus", lylan: "Hóa thú sư", note: "Ngắn gọn, chuẩn xác về năng lực biến hình động vật có ý thức." }
  - { en: "The Grim", lylan: "Thần Chết / Con chó Grim", note: "Giữ sức nặng điềm báo tử theo văn hóa dân gian Anh." }
  - { en: "Fortuna Major", lylan: "Fortuna Major (giữ nguyên Latin)", note: "Mật khẩu Tháp Gryffindor mang nghĩa 'Vận may lớn' (trớ trêu với năm học nhiều biến cố)." }
  - { en: "Double Trouble (T4 only)", lylan: "không có trong T1", note: "Bài hợp xướng lấy lời từ vở Macbeth do bản phim 2004 sáng tạo riêng." }
b3_ch07_08_lylan_lexicon_highlights:
  - { en: "The Boggart in the Wardrobe", lylan: "Ông Kẹ trong tủ áo", note: "Chuyển hóa thành công hình tượng dân gian Anh (Boggart) sang Ông Kẹ quen thuộc trong tâm thức trẻ em Việt." }
  - { en: "Flight of the Fat Lady", lylan: "Chuyến bay của Bà Béo", note: "Ghi chú dịch thuật: nghĩa gốc 'flight' trong ngữ cảnh này là 'cuộc bỏ chạy/tháo chạy'." }
  - { en: "Waddiwasi", lylan: "Waddiwasi (giữ nguyên âm gốc)", note: "Thần chú bắn vật nhỏ — lần xuất hiện duy nhất toàn series." }
  - { en: "Riddikulus", lylan: "Riddikulus (giữ nguyên âm gốc)", note: "Chơi chữ từ ridiculous (lố bịch/buồn cười)." }
  - { en: "Shrinking Solution", lylan: "Thuốc Teo nhỏ", note: "Màu xanh lá axit khi đạt chuẩn, chuyển cam khi sai công thức." }
  - { en: "Grindylow / Red Cap / Kappa", lylan: "Tiểu thủy quái / Mũ Đỏ / Thủy quái Kappa", note: "Lưu ý chi tiết sai địa lý nhỏ trong nguyên tác: Lupin nhầm Kappa ở Mông Cổ thay vì Nhật Bản." }
b3_ch09_10_lylan_lexicon_highlights:
  - { en: "Grim Defeat", lylan: "Chiến bại ảm đạm", note: "Chơi chữ kép tiếng Anh giữa 'grim' (thảm hại) và sinh vật điềm báo tử The Grim." }
  - { en: "The Marauder's Map", lylan: "Tấm bản đồ đạo tặc", note: "Cách dùng từ Hán Việt 'đạo tặc' mang sắc thái tinh quái phóng khoáng rất đặc trưng của nhóm bốn bạn học." }
  - { en: "Fidelius Charm / Secret-Keeper", lylan: "Bùa Trung tín / Người giữ bí mật", note: "Thuật ngữ ma thuật cốt lõi tái xuất ở Q5 (Grimmauld Place) và Q7 (Shell Cottage / Hang Sóc)." }
  - { en: "Butterbeer", lylan: "Bia bơ", note: "Đồ uống biểu tượng ấm áp nhất làng Hogsmeade." }
  - { en: "Dissendium", lylan: "Dissendium (giữ nguyên Latin)", note: "Câu chú mở bướu lưng tượng Phù thủy Một mắt." }
  - { en: "Insufferable know-it-all", lylan: "Kẻ biết tuốt khó chịu / không chịu nổi", note: "Lời mắng cay nghiệt nhất của Snape nhắm vào Hermione trong toàn bộ series." }
b3_ch11_12_lylan_lexicon_highlights:
  - { en: "The Patronus / Expecto Patronum", lylan: "Thần Hộ mệnh / Expecto Patronum", note: "Chuyển dịch trang trọng mang sắc thái bảo hộ tinh thần, kết hợp giữ nguyên câu chú Latin gốc." }
  - { en: "Dementor's Kiss", lylan: "Nụ hôn của Giám ngục", note: "Hình ảnh đối lập lạnh gáy giữa cử chỉ thân mật (nụ hôn) và hành vi rút cạn linh hồn." }
  - { en: "The Grim (đối chiếu Lý Lan)", lylan: "Cái Hung", note: "Bổ sung đính chính trực tiếp từ văn bản dịch Lý Lan (bên cạnh cách quen gọi Thần Chết/Chó Grim)." }
  - { en: "Riddikulus (đối chiếu Lý Lan)", lylan: "Kì cà kì cục (câu chú gốc Riddikulus)", note: "Ghi nhận cách Việt hóa vần điệu hài hước của bản dịch cũ/NXB Trẻ." }
  - { en: "Committee for the Disposal of Dangerous Creatures", lylan: "Ủy ban Bài trừ Sinh vật Nguy hiểm", note: "Thuật ngữ pháp chế Bộ Pháp thuật tái sử dụng xuyên suốt tới Q4–Q5." }
b3_ch13_18_lylan_lexicon_highlights:
  - { en: "Moony, Wormtail, Padfoot, and Prongs", lylan: "Mơ Mộng Ngớ Ngẩn, Đuôi Trùn, Chân Nhồi Bông và Gạc Nai", note: "Cụm biệt danh bất hủ của bốn phù thủy lập Bản đồ Đạo tặc." }
  - { en: "Wolfsbane Potion", lylan: "Thuốc Bả sói", note: "Lần đầu tiên được nêu tên chính thức trong nguyên tác (tái dùng xuyên suốt Q3–Q6)." }
  - { en: "Unregistered Animagi", lylan: "Hóa thú sư bất hợp pháp", note: "Phân biệt với 7 Hóa thú sư đăng ký chính thức tại Bộ Pháp thuật (Ch.06)." }
  - { en: "Corporeal Patronus", lylan: "Thần Hộ mệnh hữu hình", note: "Harry phóng lần đầu vào bốn học sinh Slytherin giả Giám ngục ở Ch.13." }
  - { en: "Life debt / Prank", lylan: "Món nợ cứu mạng / Trò đùa chết người", note: "Đóng vòng lặp nhân quả giữa James Potter và Severus Snape từ Q1 Ch.17." }
b3_ch19_20_lylan_lexicon_highlights:
  - { en: "The Servant of Lord Voldemort", lylan: "Đầy tớ của Chúa tể Voldemort", note: "Khớp chính xác mục lục NXB Trẻ; giữ sắc thái hạ thấp nô lệ của Pettigrew." }
  - { en: "The Dementor's Kiss", lylan: "Cái hôn của Giám ngục", note: "Đính chính bản in Lý Lan dùng 'Cái hôn' (không phải 'Nụ hôn' như bản dịch mạng) — gợi cảm giác thô lạnh, vô hồn hơn." }
  - { en: "Ferula", lylan: "Ferula (bùa băng nẹp xương)", note: "Lần đầu xuất hiện qua tay Remus Lupin." }
  - { en: "Mobilicorpus", lylan: "Mobilicorpus (bùa nâng di chuyển thân thể)", note: "Lupin niệm nâng Snape; Sirius điều khiển va đầu lên trần hầm." }
  - { en: "Silver Stag", lylan: "Con Hươu bạc / Gạc Nai", note: "Nối thẳng di sản Prongs của James Potter sang Thần Hộ mệnh của Harry." }
b3_ch21_22_lylan_lexicon_highlights:
  - { en: "Hermione's Secret / Time-Turner", lylan: "Bí mật của Hermione / Xoay Thời gian", note: "Cơ chế đồng hồ cát khép kín 1 dòng thời gian (khác hẳn mẫu đa dòng thời gian ở Q8)." }
  - { en: "Owl Post Again", lylan: "Lại hộp thư cú", note: "Khép vòng tròn đối xứng với tựa đề Ch.01 (Hộp thư cú)." }
  - { en: "Alohomora (T1) vs Bombarda (T4)", lylan: "Alohomora (mở khóa êm ái)", note: "Tách biệt rõ chi tiết phim 2004 thêm bùa nổ Bombarda phá ngục." }
  - { en: "Life Debt", lylan: "Món nợ sinh mạng", note: "Mạch nhân quả cổ xưa kết nối thẳng tới cái chết của Pettigrew (Q7 Ch.23)." }
  - { en: "Prongs rode again", lylan: "Gạc Nai lại phi nước đại", note: "Ẩn dụ di sản người cha sống tiếp qua Thần Hộ mệnh của Harry." }
| Từ / cụm gốc (EN) | Chuẩn Lý Lan (NXB Trẻ) | Chương | Ghi chú học thuật / sắc thái |
| :--- | :--- | :---: | :--- |
| Snape's Grudge | Mối ác cảm của thầy Snape | `Ch.14` | Sát nghĩa mục lục bản in Lý Lan (tránh nhầm sang *Mối hận* hay *Nỗi căm thù*). |
| Magical recording | Bản ghi âm phép thuật | `Ch.14` | Lý lẽ ứng biến cực khéo của Lupin hạ cấp Bản đồ Đạo tặc xuống đồ chơi Zonko. |
| The Quidditch Final | Chung kết Quidditch | `Ch.15` | Trận đấu bạo lực nhất thời học sinh (`230–20`, lỗi *Blagging* của Malfoy). |
| Hopelessly Mundane | Tâm trí tầm thường đến vô vọng | `Ch.15` | Lời sỉ nhục làm Hermione lập tức bỏ học vĩnh viễn môn Tiên tri. |
| Professor Trelawney's Prediction | Tiên đoán của Giáo sư Trelawney | `Ch.16` | Tên chương chuẩn mục lục Lý Lan (lời tiên tri thật thứ hai về Pettigrew). |
| Swish and thud (axe) | Tiếng rìu vung soạt và bổ phịch | `Ch.16` | Đánh lừa thính giác cực khéo (thực chất Macnair chém hàng rào gỗ ở POA21). |
| Cat, Rat and Dog | Mèo, chuột và chó | `Ch.17` | Ba loài đại diện ba chìa khóa sự thật: *Crookshanks*, *Pettigrew*, *Sirius Black*. |

b3_voiceprint_additions:
  aunt_marge: { en_tokens: ["Ripper", "bad blood", "caning", "St. Brutus", "brandy", "barked"], vn_dyad: "cô/tao - mày", cadence: "ồm ồm quát tháo kiểu chủ trại chó, xen lời nịnh nọt giả tạo cho Dudley" }
  bill_weasley_context: { role: "Phá nguyền tại Gringotts Ai Cập (mới nhắc tên qua thư Ron)" }
  stan_shunpike: { en_tokens: ["wotcha", "'Arry", "bleedin'", "di'n't", "barking mad"], cadence: "phương ngữ Cockney bình dân, hụt âm h đầu/cuối từ, hào hứng hóng chuyện giật gân" }
  ernie_prang: { en_tokens: ["Ern", "Abergavenny", "hold tight"], cadence: "già nua cộc lốc, thiếu kiên nhẫn nhưng cứng tay lái phép thuật" }
  remus_lupin: { en_tokens: ["eat it'll help", "quietly", "calmly", "Dementor"], vn_dyad: "thầy - con/các em", cadence: "trầm ấm điềm đạm, giải thích sư phạm rõ ràng không áp đặt, giấu kín tổn thương sau vẻ nhã nhặn" }
  sybill_trelawney: { en_tokens: ["Inner Eye", "misty", "omen", "my dear", "gravely"], vn_dyad: "cô - con/trò", cadence: "kéo dài mờ ảo kiểu kịch sân khấu, thích đặt câu hỏi đe dọa và dự báo tai ương bất ngờ" }
  sir_cadogan: { en_tokens: ["knaves", "dogs", "duel", "onward", "bold"], vn_dyad: "ta - các ngươi/kẻ hèn", cadence: "ngôn từ hiệp sĩ Trung cổ cường điệu, hăng máu hài hước nhưng hào hiệp" }
  lavender_brown: { en_tokens: ["Binky", "Professor Trelawney", "sobbing", "predicted"], cadence: "nhạy cảm, dễ tin vào điềm báo cảm tính, phản ứng mạnh trước thái độ khô khan của Hermione" }
  fat_lady_traumatized: { en_tokens: ["slashed", "password", "Argyllshire", "terrible"], cadence: "run rẩy hoảng loạn, mất hẳn vẻ điệu đà trang trọng thường ngày" }
  madam_rosmerta: { en_tokens: ["Butterbeer", "curvy", "gossip", "dears"], cadence: "duyên dáng hoạt bát kiểu chủ quán rượu làng quê Anh, nắm rõ mọi tin đồn địa phương" }
  cedric_diggory_intro: { en_tokens: ["fair and square", "rematch", "quiet"], cadence: "điềm đạm thượng võ, không ồn ào phô trương" }
  oliver_wood_obsessive: { en_tokens: ["Snitch first", "throws him off", "last chance", "Cup"], cadence: "nói gấp gáp bất chấp lý lẽ an toàn, đặt chiến thắng Quidditch lên trên mọi yếu tố khác" }
  lupin_mentor: { en_tokens: ["positive force", "Dementor's Kiss", "worse than death", "happiest memory"], cadence: "giảng giải tâm lý sâu sắc, giọng trầm ấm giàu trải nghiệm đau thương nhưng kiểm soát chặt cảm xúc" }
  sirius_black_shack: { en_tokens: ["twelve years", "waiting", "served him right", "kill him", "finish it"], cadence: "khàn đục dồn nén sau 12 năm ngục tối, nóng nảy bốc đồng nhưng rõ ràng sự trung thành tuyệt đối với James" }
  snape_unhinged_ch18: { en_tokens: ["vengeance", "sweet", "forgot your potion", "Dementors"], cadence: "mất lớp vỏ thì thầm lạnh buốt thường ngày, bộc phát hả hê cay độc khi thấy hai kẻ thù thời học sinh sa lưới" }
  peter_pettigrew_exposed: { en_tokens: ["squeaked", "what was there to gain", "forced me", "mercy", "James would have"], vn_dyad: "chú/tôi - con/mấy đứa (hèn hạ van lạy)", cadence: "nhanh, the thé nức nở, đảo chiều đổ lỗi liên tục để bám víu bất kỳ ai còn mềm lòng" }
  sirius_godfather_soft: { en_tokens: ["different home", "understand if you don't", "free"], vn_dyad: "chú - con", cadence: "chậm lại, ngập ngừng xúc động, bỏ sạch cơn giận ngục tù khi nói chuyện về tương lai với Harry" }
  sirius_letter_voice: { en_tokens: ["thirteen birthdays", "godfather", "Crookshanks", "keep in touch"], vn_dyad: "chú - con", cadence: "ân cần bù đắp, thực tế và mang nét tinh quái phóng khoáng khi ký giấy Hogsmeade" }
  dumbledore_cryptic_ch21: { en_tokens: ["more time", "three turns", "two places at once", "good luck"], cadence: "nói ngắn có trọng âm rõ từng tọa độ, ẩn sự tinh ranh lách luật sau phong thái điềm tĩnh" }

b3_poa_index_sync:
  - { ch: 1, shard: "b3_poa_ch01", title_en: "Owl Post", title_vi: "Hộp thư cú", date: "1993-07-30 -> 1993-07-31 ~01:00", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Wendelin the Weird", "Ron telephone call", "700 Galleons & Egypt photo", "Sneakoscope", "Broomcare kit", "Monster Book", "Hogsmeade slip"] }
  - { ch: 2, shard: "b3_poa_ch02", title_en: "Aunt Marge's Big Mistake", title_vi: "Sai lầm lớn của cô Marge", date: "1993-07-31 -> 1993-08-06", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Muggle TV Black warning", "St. Brutus cover", "Ripper & Colonel Fubster", "Aunt Marge inflated", "Harry flees Privet Drive"] }
  - { ch: 3, shard: "b3_poa_ch03", title_en: "The Knight Bus", title_vi: "Chuyến xe đò Hiệp sĩ", date: "1993-08-06 đêm -> 1993-08-07 sáng", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Black dog Magnolia Crescent", "Knight Bus 11/13/15S", "Stan Shunpike & Ernie Prang", "Neville alias", "Fudge Room 11"] }
  - { ch: 4, shard: "b3_poa_ch04", title_en: "The Leaky Cauldron", title_vi: "Quán Cái Vạc Lủng", date: "1993-08-07 -> 1993-08-31", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Florean Fortescue free sundaes", "Firebolt debut", "Magical Menagerie & Crookshanks", "Bighead Boy", "Arthur-Molly argument & oath"] }
  - { ch: 5, shard: "b3_poa_ch05", title_en: "The Dementor", title_vi: "Giám ngục Azkaban", date: "1993-09-01", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Remus Lupin debut", "Dementor & chocolate remedy", "Woman screaming memory", "Hermione private McGonagall meeting (Time-Turner)", "Kettleburn retires / Hagrid CoMC", "Fortuna Major"] }
  - { ch: 6, shard: "b3_poa_ch06", title_en: "Talons and Tea Leaves", title_vi: "Móng vuốt và lá trà", date: "1993-09-02", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Hermione 9AM triple-booked timetable", "Sir Cadogan", "Sybill Trelawney & The Grim", "Animagus lore (7 registered)", "Hippogriff Buckbeak & Draco slashed"] }
  - { ch: 7, shard: "b3_poa_ch07", title_en: "The Boggart in the Wardrobe", title_vi: "Ông Kẹ trong tủ áo", date: "1993-09-09", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Shrinking Solution", "Waddiwasi", "Boggart & Riddikulus", "5 student fears + Lupin silvery orb (moon) -> cockroach"] }
  - { ch: 8, shard: "b3_poa_ch08", title_en: "Flight of the Fat Lady", title_vi: "Chuyến bay của Bà Béo", date: "10/1993 -> 1993-10-31", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Red Caps/Kappa/Grindylow", "Binky Oct 16", "Wolfsbane smoking goblet (unnamed)", "Hogsmeade shops", "Fat Lady slashed by Black", "Great Hall sleepover & Sir Cadogan"] }
  - { ch: 9, shard: "b3_poa_ch09", title_en: "Grim Defeat", title_vi: "Chiến bại ảm đạm", date: "1993-11-01 -> 1993-11-06", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Cedric Diggory debut", "Page 394 Werewolves", "Kappa Japan correction", "Impervius", "100 Dementors & 50ft fall", "Nimbus 2000 destroyed"] }
  - { ch: 10, shard: "b3_poa_ch10", title_en: "The Marauder's Map", title_vi: "Tấm bản đồ đạo tặc", date: "11/1993 -> 1993-12-18", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Marauder's Map & 7 passages", "Dissendium", "Honeydukes & Three Broomsticks", "Butterbeer", "Fidelius Charm & Secret-Keeper", "Sirius = Godfather & Pettigrew finger"] }
  - { ch: 11, shard: "b3_poa_ch11", title_en: "The Firebolt", title_vi: "Tia Chớp", date: "1993-12-19 -> 1993-12-25", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Buckbeak hearing notice", "Anonymous Firebolt gift", "13 at table (hidden Pettigrew)", "McGonagall confiscates Firebolt", "Trio rift #1"] }
  - { ch: 12, shard: "b3_poa_ch12", title_en: "The Patronus", title_vi: "Thần Hộ mệnh", date: "1993-12-26 -> đầu 02/1994", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Expecto Patronum lessons", "James & Lily death dialogue", "Dementor's Kiss lore", "Firebolt returned", "Bloody sheets & Scabbers fakes death"] }
  - { ch: 13, shard: "b3_poa_ch13", title_en: "Gryffindor versus Ravenclaw", title_vi: "Gryffindor đấu với Ravenclaw", date: "1994-02-05 -> 06", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Cho Chang debut", "Gryffindor 230-30 Ravenclaw", "Fake Dementors (-50 Slytherin)", "First corporeal Patronus", "Sirius slashes Ron's curtains & Neville password list"] }
  - { ch: "ch14.md", title_en: "Snape's Grudge", title_vi: "Mối ác cảm của thầy Snape", date: "06/02 -> 02/1994", status: "ACADEMIC_BEAT_TABLE_V2", gate: "KG_POA14_01" }
  - { ch: "ch15.md", title_en: "The Quidditch Final", title_vi: "Chung kết Quidditch", date: "Cuối 02 -> đầu 05/1994", status: "ACADEMIC_BEAT_TABLE_V2", gate: "KG_POA15_01" }
  - { ch: "ch16.md", title_en: "Professor Trelawney's Prediction", title_vi: "Tiên đoán của Giáo sư Trelawney", date: "Đầu 06 -> 1994-06-06 chiều", status: "ACADEMIC_BEAT_TABLE_V2", gate: "KG_POA16_01" }
  - { ch: "ch17.md", title_en: "Cat, Rat and Dog", title_vi: "Mèo, chuột và chó", date: "Tối 1994-06-06", status: "ACADEMIC_BEAT_TABLE_V2", gate: "KG_POA17_01" }
  - { ch: 18, shard: "b3_poa_ch18", title_en: "Moony, Wormtail, Padfoot, and Prongs", title_vi: "Mơ Mộng Ngớ Ngẩn, Đuôi Trùn, Chân Nhồi Bông và Gạc Nai", date: "1994-06-06 đêm", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Wolfsbane Potion named", "Whomping Willow & Shrieking Shack origin", "Marauders 3-year Animagi backstory", "James-Snape life debt explained", "Snape uncloaks & Lupin forgot potion"] }
  - { ch: 19, shard: "b3_poa_ch19", title_en: "The Servant of Lord Voldemort", title_vi: "Đầy tớ của Chúa tể Voldemort", date: "1994-06-06 đêm", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Triple Expelliarmus on Snape", "Azkaban innocence escape & Crookshanks link", "Pettigrew unmasked", "Secret-Keeper switch", "Harry spares Pettigrew (Life Debt)", "Ferula & Mobilicorpus"] }
  - { ch: 20, shard: "b3_poa_ch20", title_en: "The Dementor's Kiss", title_vi: "Cái hôn của Giám ngục", date: "1994-06-06 đêm", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Sirius invites Harry to live together", "Full moon Lupin transforms", "Pettigrew escapes (Trelawney prophecy fulfilled)", "100 Dementors by Black Lake", "Under Dementor hood", "Mysterious silver Stag Patronus"] }
  - { ch: 21, shard: "b3_poa_ch21", title_en: "Hermione's Secret", title_vi: "Bí mật của Hermione", date: "1994-06-06 (23:55 <-> ~20:55)", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Time-Turner (3 turns / 3 hours)", "Buckbeak rescued", "Bootstrap Paradox Silver Stag", "Flitwick office Alohomora & Sirius escape"] }
  - { ch: 22, shard: "b3_poa_ch22", title_en: "Owl Post Again", title_vi: "Lại hộp thư cú", date: "1994-06-07 -> ~1994-06-18", status: "ACADEMIC_LEXICON_VOICEPRINT", unlocks: ["Snape breakdown", "Lupin resigns (returns Map & Cloak)", "Life Debt & Prongs explained", "Time-Turner returned", "Sirius letter + Pigwidgeon + Firebolt truth + Hogsmeade slip + World Cup hook"] }
book_3_completeness: "ĐÃ ĐỦ SẠCH 22/22 CHƯƠNG QUYỂN 3!"

---

<a id="s02"></a>
<!-- ==================== [02] SOURCE: 07_timeline_arcs/b3_poa/ch01.md ==================== -->
```yaml
shard_id: "b3_poa_ch01"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 1
title_en: "Owl Post"
title_vi_lylan: "Hộp thư cú"
date_window: "Đêm 1993-07-30 -> rạng sáng 1993-07-31 (~01:00, sinh nhật thứ 13 của Harry)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đầu hè 1993 (1 tuần sau nghỉ học): Ron gọi điện thoại cho Harry làm Vernon nổi giận cắt liên lạc cả mùa hè."
  - "Đêm 1993-07-30 -> rạng sáng 1993-07-31 (~01:00): Harry làm bài luận dưới chăn bằng đèn pin thường (không dùng bùa Lumos!)."
  - "01:00 sáng 1993-07-31: Errol, Hedwig và một con cú nâu lớn giao thư cùng 3 món quà sinh nhật 13 tuổi."
  - "Xác lập mồi lửa cả Q3: Gia đình Weasley trúng giải 700 Galleon đi Ai Cập, chụp ảnh đăng báo Daily Prophet (chứa Scabbers mất 1 ngón trên vai Ron!)."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Làm bài luận dưới chăn bằng đèn pin và bối cảnh hè 1993 | Harry (13 tuổi) chờ sinh nhật dưới tấm chăn giữa đêm để viết bài luận Lịch sử Pháp thuật về vụ thiêu sống phù thủy thế kỷ 14 (trích giai thoại Wendelin the Weird cố tình bị bắt 47 lần để tận hưởng cảm giác dễ chịu của Bùa Đông băng lửa — Flame-Freezing Charm), chỉ soi bằng chiếc đèn pin Muggle bình thường và giấu sạch sách vở dưới ván sàn lỏng. Khác hai hè trước, cậu nhắc lại nỗi nhớ thế giới phù thủy và nguyên do bị cấm cửa nghiêm ngặt. | Độc thoại nội tâm: unusual, hating summer, torch, Wendelin the Weird; giọng châm biếm nhẹ nhàng tự trào. | Hộp thư cú; ván sàn lỏng; đèn pin thường (torch); Bùa Đông băng lửa (Flame-Freezing Charm); Wendelin Kì dị (47 lần bị thiêu). | Hai ghi chú học thuật quan trọng: (1) Lỗi in ấn bản đầu UK ghi tác giả *A History of Magic* là Adalbert Waffling, các bản Mỹ và tái bản UK sau đính chính thành Bathilda Bagshot (khớp Q7!); (2) Khác biệt cực lớn T1 vs T4: bản phim 2004 mở màn bằng cảnh Harry niệm liên tục *Lumos Maxima* dưới chăn — một sáng tạo thị giác gây lỗ hổng trực tiếp với luật cấm dùng phép vị thành niên (The Trace)! |
| 2. Cuộc gọi điện thoại thảm họa của Ron | Hồi tưởng sự cố một tuần sau khi về nghỉ hè: Ron lần đầu gọi vào đường dây Muggle nhà Dursley (sau khi lấy số cuối Q2 Ch.18) nhưng vì không hiểu độ nhạy của điện thoại nên hét lớn như đang gọi vọng qua không trung hỏi tìm Harry. Vernon bắt máy, điên tiết tưởng bị quấy rối rồi giật phắt tai nghe mắng xối xả, cấm Ron gọi lại và cắt đứt mọi liên lạc thư từ của Harry suốt nhiều tuần. | Ron (qua điện thoại): Harry Potter, yelling, telephone; ngây thơ quá khích. Vernon: roared, wrong number, never again; tăng xông tức thì. | Điện thoại (fellytone — cách phát âm sai quen thuộc của Ron); hét vào ống nghe; cắt liên lạc. | Hoàn tất mỏ neo vui từ cuối Q2 Ch.18, đồng thời phơi bày rõ hơn rào cản hiểu biết công nghệ giữa giới phù thủy với Muggle. Chi tiết này cũng đẩy Harry về lại trạng thái cô độc hệt hai mùa hè trước (đúng trước khi nhận bộ quà sinh nhật lúc 01:00 sáng). |
| 3. Bộ ba con cú tới lúc 01:00 sáng và bức ảnh du lịch Ai Cập (31/07) | Đúng 01:00 rạng sáng ngày 31/07, ba bóng đen bay xuyên qua cửa sổ phòng Harry: cú già Errol (kiệt sức ngã thẳng xuống giường), cú tuyết Hedwig và một con cú nâu lớn của trường Hogwarts. Ron gửi thư chúc mừng kèm mảnh báo Daily Prophet: nhà Weasley trúng giải rút thăm 700 Galleon (~£3.500), đi Ai Cập thăm Bill (làm Phá nguyền tại Gringotts), chụp ảnh cả chín người gia đình đứng trước Kim tự tháp — trên vai Ron là con chuột Scabbers mất một ngón chân! | Ron (trong thư): seven hundred Galleons, Curse-Breaker, Scabbers, Egypt, Percy Head Boy; phấn khởi khoe tin gia đình. | Giải thưởng 700 Galleon; Phá nguyền (Curse-Breaker); Kim tự tháp; chuột Scabbers; Thủ lĩnh Nam sinh (Percy). | Mắt xích nhân quả tối hậu của cả Quyển 3 (HP Lexicon nhấn mạnh): nếu Arthur không trúng số 700 Galleon, gia đình Weasley không đi Ai Cập, báo không in bức ảnh có Scabbers — thì Sirius Black trong Azkaban sẽ không bao giờ nhận ra Peter Pettigrew còn sống mà tìm cách vượt ngục! Bản T4 cắt bỏ hoàn toàn lá thư 700 Galleon và bức ảnh này ở cảnh mở màn (chỉ đưa gọn tờ báo ở quán Cái Vạc Lủng sau đó). |
| 4. Ba món quà sinh nhật 13 tuổi và tờ đơn Hogsmeade | Mở ba gói quà sinh nhật đầu tiên trong đời gửi đúng ngày từ bạn bè: (1) Ron tặng Kính dò lén bỏ túi (Pocket Sneakoscope — đồ lưu niệm Ai Cập rẻ tiền, phát sáng hú còi khi có kẻ dối trá ở gần!); (2) Hermione (đang nghỉ ở Pháp) tặng Bộ đồ nghề bảo dưỡng chổi bay (Broomstick Servicing Kit, kèm cuốn *Handbook of Do-It-Yourself Broomcare* và la bàn nhỏ); (3) Hagrid gửi cuốn *Quái thư của Quái vật* (*The Monster Book of Monsters* — tự cắn xé, phải dùng thắt lưng buộc chặt!). Cuối cùng là thư trường Hogwarts đính kèm tờ đơn xin phép tham quan làng Hogsmeade cần chữ ký người giám hộ. | Hermione (trong thư): France, broomcare, worried about Harry; chu đáo thực tế. Hagrid (trong thư): useful, next year; hồn nhiên đánh giá thấp độ nguy hiểm. | Kính dò lén / Vật dò lén bỏ túi (Pocket Sneakoscope); Bộ đồ nghề bảo dưỡng chổi bay; Quái thư của Quái vật (*The Monster Book of Monsters*); đơn xin phép đi Hogsmeade. | Thiết lập gọn bốn đạo cụ chiến lược của cả quyển 3: *Sneakoscope* (máy cảnh báo Scabbers/Pettigrew cả năm!), sách bảo dưỡng chổi (vũ khí giữ bình tĩnh cho Harry trước sự châm chọc của cô Marge ở Ch.02!), *Quái thư* (tiền đề cho tiết học đầu tiên của Hagrid ở Ch.06!) và tờ đơn Hogsmeade (động cơ nhịn nhục trực tiếp của Harry ở Ch.02!). |

```yaml
b3_ch01_forensics:
  date: "1993-07-30 đêm -> 1993-07-31 ~01:00"
  publishing_erratum: "Bản UK đầu in nhầm tác giả A History of Magic là Adalbert Waffling -> đã sửa thành Bathilda Bagshot."
  key_lylan_terms: ["Hộp thư cú", "Bùa Đông băng lửa", "Phá nguyền", "Kính dò lén bỏ túi", "Quái thư của Quái vật", "Đơn đi Hogsmeade"]
  hidden_catalyst: "Ảnh báo Daily Prophet (700 Galleons, Ai Cập, Scabbers mất ngón) là nguyên nhân trực tiếp thúc đẩy Sirius vượt ngục."
  t4_divergence: "Thay đèn pin thường bằng bùa Lumos Maxima (phá luật The Trace); cắt cuộc gọi Ron, Wendelin, 3 món quà và thư 700 Galleon."
```

---

<a id="s03"></a>
<!-- ==================== [03] SOURCE: 07_timeline_arcs/b3_poa/ch02.md ==================== -->
```yaml
shard_id: "b3_poa_ch02"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 2
title_en: "Aunt Marge's Big Mistake"
title_vi_lylan: "Sai lầm lớn của cô Marge (một số bản in: dì Marge)"
date_window: "1993-07-31 sáng -> ~1993-08-06 tối (7 ngày lưu trú của cô Marge)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1993-07-31 sáng: Bản tin TV Muggle cảnh báo tên tội phạm vượt ngục nguy hiểm mang tên Black (chưa nêu tên Sirius hay ngục Azkaban!)."
  - "1993-07-31 (~10:00): Cô Marge tới ở 1 tuần mang theo chó Ripper (12 con còn lại giao Đại tá Fubster); Harry thỏa thuận ngầm xin chữ ký Hogsmeade nếu đóng vai học sinh trường cải tạo St. Brutus."
  - "1993-08-06 tối: Tiệc tối cuối cùng với rượu brandy -> cô Marge sỉ nhục cha mẹ Harry -> Harry vô thức thổi phồng cô Marge chạm trần phòng ăn -> bỏ trốn khỏi Privet Drive."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Bản tin truyền hình về Black và thỏa thuận St. Brutus (31/07, sáng) | Bữa sáng không ai chúc mừng sinh nhật Harry; nhà Dursley ngồi dán mắt vào chiếc TV mới mua đặt ngay trong bếp cho Dudley. Bản tin cảnh báo một tên tội phạm cực kỳ nguy hiểm họ Black vừa vượt ngục (nhưng không nói rõ từ nhà tù nào — Vernon càu nhàu gã điên có thể đang đi ngay lên con phố này!). Vernon báo chị gái Marge sắp tới ở đúng một tuần và ra ba điều kiện khắt khe: cư xử lịch sự, không trò kỳ quái, và giả vờ Harry đang học ở trường giáo dưỡng trẻ phạm pháp St. Brutus. Harry nhanh trí mặc cả: cậu sẽ diễn tròn vai nếu Vernon ký tờ đơn xin phép đi Hogsmeade. | Vernon: St. Brutus, maniac, civil tongue, lunatic; gắt cộc mắng TV rồi bực tức nhận lời mặc cả. Harry: permission form, deal; lần đầu biết dùng đòn bẩy thương lượng với dượng. | Trường Giáo dục Đặc biệt Saint Brutus (dành cho những cậu bé phạm pháp hết thuốc chữa); đường dây nóng (hot line); gã điên. | Lời tiên đoán châm biếm kinh điển (dramatic irony): Vernon gắt gỏng rằng gã điên có thể đang tiến vào ngay con phố nhà mình — đúng một tuần sau, Sirius Black thực sự xuất hiện ngay bên hàng rào Privet Drive ở đầu Ch.03! Màn mặc cả Hogsmeade chứng minh Harry tuổi 13 đã trưởng thành hơn hẳn, không còn cam chịu thụ động. |
| 2. Cô Marge tới cửa cùng chó Ripper và Đại tá Fubster (31/07, trưa) | Harry giấu hết đồ phép dưới ván sàn và gửi Hedwig bay tạm sang nhà Weasley tránh rắc rối. Cô Marge (chị gái Vernon — to lớn, ria mép lưa thưa, giọng ồm như chó sủa) tới cùng con chó bun già xấu tính Ripper; bà ném vali nặng trúng người Harry nhưng ôm chặt Dudley và nhét tờ 20 bảng vào tay thằng bé. Ngồi bàn trà, bà cho Ripper uống nước trà rồi nhắc tới Đại tá Fubster (về hưu, một Muggle hoàn toàn bình thường được bà giao trông hộ 12 con chó còn lại). | Marge: barked, Ripper, twenty-pound note, caning, St. Brutus; thô lỗ độc đoán, khinh miệt người khác bằng lời lẽ cửa miệng về đòn roi và nuôi dạy chó. Vernon: đồng lõa xu nịnh chị gái. | Chó Ripper; Đại tá Fubster (Colonel Fubster); tờ 20 bảng; đánh roi (caning). | Chân dung nhân vật biếm họa sắc nét bậc nhất của sự hẹp hòi (intolerance) — JKR dùng cô Marge để tạo phản diện đời thường đáng ghét không kém gì phù thủy hắc ám. Cũng lưu ý chi tiết canon trên Pottermore/HP Lexicon: dù từng có giả thuyết fan rằng Đại tá Fubster là phù thủy do sự cố vỡ ly rượu, JKR đã xác nhận ông hoàn toàn là Muggle. |
| 3. Ba ngày chịu đựng nhờ cẩm nang bảo dưỡng chổi (03–05/08) | Suốt mấy ngày đầu tuần, cô Marge liên tục lăng mạ Harry là đứa vô ơn, bạo lực và hỏi xoáy về trường St. Brutus (nhấn mạnh tầm quan trọng của việc đánh đòn để "chỉnh tính"). Harry giữ bình tĩnh tuyệt đối nhờ đọc thuộc trong đầu cuốn cẩm nang bảo dưỡng chổi bay mới nhận (dù ánh mắt đờ đẫn khi tự niệm thầm khiến cô Marge chẩn đoán Harry bị thiểu năng!). Đỉnh điểm trước bữa cuối là lời xúc phạm trực tiếp rằng do giống loài kém cỏi ("bad blood" của cha) nên con mới hư hỏng — so sánh thẳng với việc nhân giống chó! | Marge: bad blood, bitch/pup analogy, ungrateful, mentally subnormal; tư duy huyết thống Muggle song song rợn người với tư tưởng thuần chủng Slytherin! Harry (nội tâm): broomcare manual; tự kiềm chế tột độ. | Dòng máu xấu (bad blood); nhân giống chó; cẩm nang bảo dưỡng chổi. | Lớp nghĩa xã hội học sâu sắc ít người để ý: lời lẽ hạ thấp con người thành con giống của cô Marge (Muggle) thực chất giống hệt tư tưởng thuần chủng của nhà Malfoy và Tử thần Thực tử — cho thấy định kiến máu mủ là căn bệnh chung của con người chứ không riêng thế giới phép thuật. |
| 4. Bữa tối chia tay, rượu brandy và vụ nổ thổi phồng (06/08, tối) | Tối cuối cùng, Petunia nấu tiệc sang (cá hồi, bánh meringue chanh), Vernon rót rượu vang và tiếp thêm rượu brandy khiến mặt cô Marge đỏ gay say khướt. Được đà rượu, bà buông lời xúc phạm độc địa nhắm thẳng vào cha mẹ Harry (gọi James là kẻ ăn bám vô tích sự và bịa chuyện cả hai say rượu lái xe chết!). Trong cơn giận dữ tột độ không còn kiểm soát nổi phép thuật vô thức, Harry trừng mắt khiến ly rượu của Marge vỡ nổ trước khi thân hình bà phình tròn khổng lồ như quả bóng bay khổng lồ và trôi thẳng lên đập lạch cạch vào trần phòng ăn (chiếc áo phanh cúc bung khắp nơi, Ripper sủa điên cuồng). | Marge: drunk driving, layabout, no-good, brandy; nói lắp lè nhè do say. Vernon: get down, punctured, bellow; hoảng loạn nhảy lên giữ chân chị gái. | Rượu brandy; vỡ ly thủy tinh; thổi phồng như quả bóng; trôi đụng trần phòng ăn. | Sự mỉa mai tréo ngoe cực sắc: chính người phụ nữ đang say khướt vì brandy lại mở miệng buộc tội cha mẹ Harry chết vì say rượu! Khác biệt hình ảnh T1 vs T4: trong nguyên tác T1, cô Marge chỉ phình to bay chạm trần phòng ăn (sau đó Bộ Pháp thuật tới xì hơi và xóa ký ức); bản điện ảnh T4 cho cô Marge bay hẳn qua cửa sổ lên bầu trời đêm London như khinh khí cầu (tăng kịch tính thị giác màn ảnh rộng). |
| 5. Đối đầu cuối và chạy trốn khỏi Privet Drive (06/08, đêm) | Harry chớp thời cơ giật phăng chiếc rương và lồng Hedwig (trống) dưới tủ gầm cầu thang, rút đũa phép chĩa thẳng mặt Vernon (nhớ lại luật đuổi học nhưng chọn bất chấp không chịu thêm lăng mạ!), cảnh cáo ông không dám cản đường vì cha mẹ cậu xứng đáng được tôn trọng. Rời bỏ số 4 Privet Drive giữa đêm tối không còn chữ ký Hogsmeade, Harry bước vào bóng đêm cô độc — nối thẳng sang con chó đen bí ẩn ở Ch.03. | Harry: deserved it, wand drawn, done with it; chuyển sang giọng cứng rắn lạnh lẽo hiếm thấy. Vernon: put her right, choking rage; bất lực giữa chị gái trôi trần nhà và thằng cháu cầm đũa. | Đơn Hogsmeade chưa ký; rời khỏi Privet Drive; chiếc rương nặng. | Lưu ý pháp lý thế giới phù thủy: khác với bùa có chủ ý như Dobby làm ở Q2, việc thổi phồng cô Marge là ma thuật bộc phát vô thức do cảm xúc (accidental magic) — kết hợp bối cảnh Fudge đang lo lắng cho an toàn của Harry trước Sirius Black nên Bộ quyết định tha bổng hoàn toàn (giải mã ở Ch.03!). |

---

<a id="s04"></a>
<!-- ==================== [04] SOURCE: 07_timeline_arcs/b3_poa/ch03.md ==================== -->
```yaml
shard_id: "b3_poa_ch03"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 3
title_en: "The Knight Bus"
title_vi_lylan: "Chuyến xe đò Hiệp sĩ"
date_window: "Đêm 1993-08-06 (Thứ Sáu) -> rạng sáng 1993-08-07 (Thứ Bảy, trước bình minh)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đêm 1993-08-06: Tại phố Magnolia Crescent, Harry lần đầu nhìn thấy con chó đen mắt lớn (Sirius Black hóa thú — chưa rõ danh tính)."
  - "Giá vé xe đò Hiệp sĩ (Little Whinging -> London): 11 Sickle (thường); 13 Sickle (+ sô-cô-la nóng); 15 Sickle (+ bình nước nóng & bàn chải)."
  - "Rạng sáng 1993-08-07: Gặp Cornelius Fudge tại Cái Vạc Lủng; tha bổng vụ cô Marge; từ chối ký đơn Hogsmeade; xếp vào Phòng số 11."
  - "Khóa thông tin: Harry mới biết Sirius Black là tội phạm giết 13 người bằng một lời nguyền; chưa biết động cơ săn đuổi liên quan tới chính mình (Ch.04)."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Ngã tư Magnolia Crescent và đôi mắt con chó đen (06/08, đêm) | Bỏ trốn khỏi số 4 Privet Drive với rương hành lý nặng và lồng Hedwig trống không, Harry ngồi bệt bên lề phố Magnolia Crescent tính kế dùng phép thu nhỏ rương rồi bay về London rút vàng Gringotts. Cảm giác bị theo dõi khiến cậu giơ đũa chiếu sáng bụi rậm — phát hiện một con chó đen khổng lồ mắt sáng rực giữa bóng tối. Giật mình ngã ngửa ra lòng đường, cậu vô thức vươn tay cầm đũa lên đúng lúc một tiếng nổ lớn vang lên. | Harry (độc thoại nội tâm): expelled, Gringotts, giant eyes; tâm lý của kẻ tự coi mình vừa phạm pháp giống tội phạm chạy trốn. | Phố Magnolia Crescent; con chó đen khổng lồ; tay cầm đũa phép; tiếng nổ lớn (bang). | Lần xuất hiện đầu tiên trong toàn bộ bộ sách của Sirius Black dưới hình dạng Hóa thú sư (Animagus chó đen) — đồng thời là mầm gieo cho hiểu lầm tâm lý về điềm báo tử Thần Chết (Grim) kéo dài từ Ch.06 tới Ch.17. |
| 2. Chiếc xe tím ba tầng, Stan Shunpike và cái tên giả Neville (đêm 06/08) | Chiếc xe buýt tím chói ba tầng chữ vàng Knight Bus phanh gấp xuất hiện. Anh soát vé trẻ Stan Shunpike (~18 tuổi, mặc đồng phục tím, tai vểnh, mặt mụn) giới thiệu xe cứu hộ khẩn cấp chỉ với 11 Sickle tới London (thêm 2 Sickle sô-cô-la nóng, thêm 2 nữa kèm bình nước nóng và bàn chải màu tùy chọn). Sợ bị bắt vì tội thổi phồng cô Marge, Harry khai tên giả là Neville Longbottom. Bên trong xe ban đêm kê giường đồng thau thay ghế ngồi; ông tài xế già Ernie Prang đeo kính cực dày bẻ lái khiến cây cột đèn và hộp thư tự nhảy tránh sang bên. | Stan: wotcha, 'Arry/Neville, eleven Sickles, bleedin', di'n't; khẩu ngữ Cockney bình dân đặc sệt (lược âm h đầu và phụ âm cuối). Ernie: Ern, hold tight, Abergavenny; cộc lốc thực dụng kiểu tài xế già. | Chuyến xe đò Hiệp sĩ (Knight Bus); giường đồng thau; giá vé 11/13/15 Sickle; tài xế Ernie Prang; anh soát vé Stan Shunpike; bà Marsh xuống bến Abergavenny (xứ Wales). | Chi tiết ngôn ngữ xã hội học đắt giá: Stan Shunpike dùng dày đặc phương ngữ tầng lớp lao động London (Cockney) để tạo đối trọng trực tiếp với giọng quý tộc kéo dài của Malfoy. Khác biệt T1 vs T4: bản điện ảnh 2004 cắt màn giả danh Neville Longbottom và nhân vật bà Marsh ở xứ Wales, nhưng thêm vào chiếc đầu teo nói chuyện (shrunken head) rất hài hước — sáng tạo riêng của đạo diễn Cuarón được JKR bày tỏ sự yêu thích. |
| 3. Tờ Daily Prophet và chân dung Sirius Black (đêm 06/08) | Đọc tờ Daily Prophet của Stan, Harry kinh ngạc nhận ra gã tội phạm gầy gò tóc rối trên trang nhất chính là người đàn ông họ Black chiếu trên bản tin TV Muggle sáng 31/07. Stan kể lại phiên bản dư luận công chúng về Sirius Black: tay sai khét tiếng trung thành của Voldemort, giết 13 người (một phù thủy và 12 Muggle) chỉ bằng một câu lời nguyền ngay sau đêm cha mẹ Harry mất, bị giam ở ngục Azkaban và là kẻ đầu tiên vượt ngục thành công. | Stan: mass murderer, Azkaban, single curse, barking mad; thích phóng đại tin giật gân pha vẻ hiểu biết vỉa hè. Harry (nội tâm): criminal just like Black; mặc cảm tội lỗi phóng đại tuổi 13. | Nhật báo Tiên tri (Daily Prophet); ngục Azkaban; một lời nguyền duy nhất; 13 nạn nhân; tay sai trung thành. | Đòn dẫn hướng nhận thức quan trọng đầu tiên của Q3: toàn bộ hồ sơ tội danh "13 mạng người bằng 1 lời nguyền" được nhào nặn qua giọng kể phiến diện của quần chúng và báo chí để khóa chặt định kiến Sirius là kẻ máu lạnh điên loạn (lật ngược hoàn toàn ở Ch.18–19!). |
| 4. Gặp Cornelius Fudge tại Cái Vạc Lủng (rạng sáng 07/08) | Chiếc xe dừng gấp trước quán Cái Vạc Lủng (đường Charing Cross) đúng lúc rạng sáng. Bộ trưởng Pháp thuật Cornelius Fudge bất ngờ đứng chờ sẵn, gọi tên thật Harry (khiến Stan sững sờ vỡ lẽ vừa chở người nổi tiếng nhất nước!). Vào quán cùng chủ quán Tom, Harry chuẩn bị tinh thần bị đuổi học — nhưng Fudge hoàn toàn tha bổng vụ thổi phồng cô Marge (coi là tai nạn không chủ ý), chỉ bắt buộc cậu không đi lang thang ngoài vùng Muggle suốt ba tuần còn lại và xếp cho Phòng số 11 (nơi Hedwig đã bay về chờ sẵn). Tuy nhiên khi Harry xin ký đơn đi Hogsmeade, Fudge cứng rắn từ chối vì quy định người giám hộ. | Fudge: my dear boy, accident, Azkaban joke, rules are rules; giọng dỗ dành giả lả che giấu nỗi lo lắng chính trị cực độ. Harry: official warning, last year; nhạy bén nhận ra sự bất nhất trong thực thi pháp luật của Bộ! | Phòng số 11; bánh crumpet phết bơ; tha bổng bất thường; từ chối đơn Hogsmeade. | Quan sát pháp y cực sắc của chính Harry tuổi 13: năm trước chỉ vì một cái bánh pudding (Dobby làm!) cậu nhận ngay thư cảnh cáo đuổi học chính thức từ Bộ, nay tự tay thổi phồng cả người thân lại được chính Bộ trưởng mời ăn bánh tha bổng! Sự thiên vị thái quá này là bằng chứng gián tiếp chứng minh Bộ đang hoảng loạn cực độ vì mối nguy từ Sirius Black. |

```yaml
b3_ch03_forensics:
  dates: "1993-08-06 đêm -> 1993-08-07 rạng sáng"
  pricing_logged: "Knight Bus: 11S (thường) / 13S (+ sô-cô-la nóng) / 15S (+ bình nước nóng & bàn chải)"
  key_lylan_terms: ["Chuyến xe đò Hiệp sĩ", "Giường đồng thau", "Bến Abergavenny", "Phòng số 11"]
  t4_divergence: "Cắt giả danh Neville Longbottom, cắt bà Marsh/Abergavenny; thêm đầu teo biết nói (Shrunken Head) treo gương."
```

---

<a id="s05"></a>
<!-- ==================== [05] SOURCE: 07_timeline_arcs/b3_poa/ch04.md ==================== -->
```yaml
shard_id: "b3_poa_ch04"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 4
title_en: "The Leaky Cauldron"
title_vi_lylan: "Quán Cái Vạc Lủng"
date_window: "1993-08-07 -> 1993-08-31 (3 tuần ở Hẻm Xéo -> hội ngộ gia đình Weasley & Hermione -> đêm nghe lỏm bí mật Black)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "~1993-08-14 (1 tuần sau khi tới London): Mẫu chổi đua nhanh nhất thế giới Firebolt (Tia Chớp) ra mắt tại tủ kính Quality Quidditch Supplies."
  - "1993-08-31: Harry gặp lại Ron và Hermione; ghé tiệm thú Magical Menagerie (mua Rat Tonic cho Scabbers & Hermione mua mèo Crookshanks bằng 10 Galleon tiền sinh nhật sớm)."
  - "Đêm 1993-08-31: Harry nghe lỏm cuộc cãi vã Arthur–Molly về việc Sirius Black đang truy sát cậu (do câu nói mớ tại Azkaban)."
  - "Sáng 1993-09-01 (đầu Ch.04 kết): Arthur yêu cầu Harry thề không tự đi tìm Sirius Black."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Ba tuần tự do ở Hẻm Xéo, ông chủ Fortescue và chổi Tia Chớp (~07–30/08) | Harry tận hưởng ba tuần hè dễ chịu nhất từ nhỏ tới nay tại Hẻm Xéo: ngồi làm bài luận săn phù thủy ngay trước tiệm kem Florean Fortescue (ông chủ hào phóng tặng kem sundae miễn phí mỗi nửa giờ và hỗ trợ tư liệu lịch sử!). Khi tới hiệu sách Phú Quý và Cơ Hàn, người bán phải đeo găng dày kẹp khóa những cuốn *Quái thư của Quái vật* đang cắn xé nhau trong lồng sắt. Khoảng một tuần sau khi tới London, Harry mê mẩn ngắm cây chổi đua tối tân Tia Chớp (Firebolt) vừa bày tủ kính (chưa niêm yết giá vì quá đắt, đội Ireland đặt mua bảy cây). | Fortescue: free sundaes, medieval witch-burning; thân thiện uyên bác. Chủ tiệm sách: heavy gloves, never restocking; mệt mỏi bất lực trước sách cắn nhau. | Tiệm kem Florean Fortescue; *Quái thư của Quái vật* trong lồng sắt; chổi đua Tia Chớp (Firebolt); giá theo yêu cầu (Price on request). | Điểm chiêm nghiệm đầy tiếc nuối xuyên tập: sự ân cần hồn hậu của Florean Fortescue trở thành kỷ niệm sáng đẹp để làm tăng sức nặng bi kịch khi ông bị bắt cóc mất tích đầu Q6 Ch.06 (và vốn là một tuyến phụ bí ẩn bị JKR cắt bỏ ở Q7!). Bản T4 cắt hoàn toàn ba tuần tự do, ông Fortescue lẫn tủ kính trưng bày Firebolt. |
| 2. Hội ngộ Ron – Hermione và bệnh của chuột Scabbers (31/08) | Ngày cuối kỳ nghỉ, Harry tìm thấy Ron và Hermione ngồi bàn ngoài tiệm kem. Ron lo lắng vì Scabbers ngày càng gầy rộc, rụng lông sau chuyến du lịch Ai Cập (thật ra do căng thẳng khi chứng kiến Fred–George quậy phá hoặc lo sợ tấm ảnh báo lộ tung tích cho Sirius!). Hermione có 10 Galleon tiền sinh nhật sớm tháng 9 do bố mẹ cho, định mua một con cú riêng. Cả ba băng qua đường vào tiệm thú pháp thuật Magical Menagerie để khám cho chuột và xem thú. | Hermione: ten Galleons, early birthday present, owl; dứt khoát có kế hoạch. Ron: Scabbers, Egypt, tonic; bênh vực con thú cưng già cũ kỹ dù miệng hay chê. | 10 Galleon; tiền sinh nhật sớm; chuột Scabbers ốm yếu; Trại Thú Pháp thuật (Magical Menagerie). | Gieo mầm sự xung đột giữa hai người bạn xuyên suốt gần cả năm học: sự đối lập giữa con chuột già ngày càng teo tóp (thực chất là Peter Pettigrew mất ngủ hoảng loạn sau khi biết tin Sirius vượt ngục!) với con vật nuôi mới sắp xuất hiện ngay sau đây. |
| 3. Trại thú Magical Menagerie và con mèo vàng Crookshanks (31/08) | Tiệm thú chật hẹp nồng mùi, kín mít lồng (cóc tím khổng lồ ăn ruồi xanh, rùa mai nạm ngọc, ốc sên độc, thỏ hóa hình, kỳ giông hai đầu, chuột đen nhảy dây thông minh). Cô bán hàng khuyên Ron dùng thuốc bổ chuột (Rat Tonic — lọ đỏ nhỏ). Đúng lúc đó một con mèo vàng gừng lớn lông xù, mặt tẹt dữ tợn (từng ế khách lâu năm trong tiệm) bất ngờ phóng thẳng tới chụp đánh Scabbers khiến cả tiệm náo loạn. Thương cảm con mèo xấu xí bị bỏ rơi, Hermione quyết định bỏ tiền mua nó và đặt tên là Crookshanks. | Cô bán hàng: Rat Tonic, double-ended newts, nobody wants him; giọng thực tế thương buôn. Ron: monster, lunatic cat; giận giữ bảo vệ chuột. Hermione: gorgeous, lonely; mềm lòng bênh vực kẻ yếu. | Thuốc bổ chuột (Rat Tonic); kỳ giông hai đầu; mèo vàng gừng mặt tẹt Crookshanks; ế khách lâu năm. | Mảnh ghép trinh thám xuất chúng: hành vi tấn công "có chọn lọc" của Crookshanks không hề xuất phát từ bản năng mèo săn chuột thường (nó lờ đi đám chuột đen thông minh!), vì bản chất nửa mèo nửa Kneazle của nó đã nhận ra Scabbers không phải chuột thật ngay từ giây đầu tiên! Bản T4 cắt hoàn toàn cảnh tiệm thú Magical Menagerie (Crookshanks xuất hiện đột ngột sẵn trong tay Hermione tại quán Cái Vạc Lủng). |
| 4. Bữa tối gia đình Weasley và huy hiệu "Bighead Boy" (31/08, tối) | Quán Cái Vạc Lủng đông đúc rộn rã khi cả nhà Weasley quay về nghỉ đêm trước giờ tàu chạy (bà Molly thân thiện nhưng dặn nghiêm không ra ngoài). Percy vênh váo khoe huy hiệu Thủ lĩnh Nam sinh mới nhận (bị Fred và George lén sửa chữ thành huy hiệu "Bighead Boy" — thằng nhóc đầu to tự đại!). Hai anh em kể hài hước vụ Percy từng bị nhốt kẹt trong kim tự tháp Ai Cập. | Percy: Head Boy, pomposity; trịnh trọng quá mức trước gia đình. Fred/George: Bighead Boy, pyramid; trêu chọc không kiêng nể anh cả. | Thủ lĩnh Nam sinh (Head Boy); huy hiệu Đầu to tự đại (Bighead Boy); kim tự tháp Ai Cập. | Tạo đối trọng ấm áp, rộn ràng tiếng cười ngay sát trước bầu không khí ngột ngạt chính trị của phân đoạn cuối — công thức đan xen sáng–tối đặc trưng trong cách dẫn chương của Rowling. T4 cắt hẳn màn châm chọc huy hiệu Percy ở quán rượu. |
| 5. Cuộc cãi vã Arthur – Molly và lời thề danh dự (đêm 31/08 -> sáng 01/09) | Quay xuống lầu tìm lọ mực/đồ nghề bảo dưỡng chổi bỏ quên, Harry vô tình đứng sát khe cửa nghe trọn cuộc tranh luận gay gắt giữa ông bà Weasley: Arthur khẳng định Sirius Black vượt ngục là để săn lùng giết Harry (dẫn lời lính gác Azkaban kể Black luôn nói mớ rằng hắn đang ở Hogwarts), còn Molly sợ hãi phản đối việc nói thẳng cho cậu bé 13 tuổi biết (tin trường Hogwarts và Dumbledore đủ an toàn). Sáng hôm sau lên đường tới ga King's Cross, Arthur kéo Harry lại riêng nhưng Harry bình tĩnh báo đã nghe hết mọi chuyện — ông Arthur bắt cậu phải thề danh dự tuyệt đối không bao giờ tự đi tìm Sirius Black. | Molly: too young, tell him the truth; bản năng che chở cực độ của người mẹ. Arthur: sworn promise, don't go looking for him; thẳng thắn tôn trọng bản lĩnh của Harry. Harry: why would I look for someone who wants to kill me?; mỉa mai tréo ngoe mang đậm dự báo! | Nghe lỏm; nói mớ trong ngục Azkaban; lời thề danh dự; không được đi tìm Black. | Cú lật tréo ngoe (ironic inversion) đỉnh cao của cả quyển 3: ở sáng 01/09, Harry chân thành cười hỏi tại sao mình lại điên đến mức tự đi tìm kẻ muốn giết mình — nhưng tới Ch.10 (khi nghe lỏm tin Sirius phản bội cha mẹ cậu!), chính sự căm phẫn sẽ đẩy Harry lao đi tìm đối mặt kẻ thù ở Ch.17! Bản T4 giữ cảnh Arthur cảnh báo riêng Harry ở quán nhưng cắt bỏ toàn bộ cuộc tranh cãi kịch liệt Arthur–Molly trước đó. |

---

<a id="s06"></a>
<!-- ==================== [06] SOURCE: 07_timeline_arcs/b3_poa/ch05.md ==================== -->
```yaml
shard_id: "b3_poa_ch05"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 5
title_en: "The Dementor"
title_vi_lylan: "Giám ngục Azkaban"
date_window: "1993-09-01 (Thứ Tư: rời Cái Vạc Lủng -> Hogwarts Express -> đại tiệc khai giảng)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1993-09-01 sáng: Hai xe hơi Bộ Pháp thuật hộ tống cả đoàn tới King's Cross; Arthur căn dặn Harry thề không tự đi tìm Sirius Black."
  - "1993-09-01 trưa–chiều: Ngồi chung toa với Giáo sư R. J. Lupin đang ngủ; chạm trán Malfoy; Neville và Ginny nhập toa ngay trước khi Giám ngục khám xét tàu."
  - "1993-09-01 tối: Harry ngất vì tiếng hét người phụ nữ (chưa biết là mẹ Lily!); Lupin đẩy lùi Giám ngục và phát sô-cô-la Honeydukes."
  - "1993-09-01 tối tại lâu đài: McGonagall kiểm tra Harry cùng bà Pomfrey và trao đổi kín với Hermione (bí mật nhận Xoay Thời gian!); công bố Lupin dạy DADA và Hagrid dạy Chăm sóc Sinh vật Huyền bí (thay giáo sư Kettleburn về hưu); mật khẩu mới Fortuna Major."
  - "Khóa thông tin: Chưa biết Lupin là Người sói hay bạn cũ của cha Harry; chưa biết lý do Snape nhìn Lupin bằng ánh mắt thù hận sâu sắc."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Xe Bộ Pháp thuật và khoang tàu có người khách ngủ say (01/09, sáng–trưa) | Ông chủ Tom đánh thức Harry sáng sớm; Bộ Pháp thuật điều hai chiếc xe xanh đậm hộ tống cả nhà Weasley, Harry và Hermione tới ga King's Cross. Trên sân ga 9¾, Arthur kéo Harry lại riêng chốt lời thề không tự tìm Sirius Black. Lên tàu Hogwarts Express, bộ ba chỉ còn duy nhất một khoang trống ở cuối tàu có một người đàn ông mặc áo chùng cũ vá víu đang ngủ say bên cửa sổ — trên chiếc vali sờn cũ dập chữ Giáo sư R. J. Lupin. Harry thuật lại bí mật về Black cho Ron và Hermione; Kính dò lén (Sneakoscope) hú rít khi nhét vào tất rồi bị chặn gọn, và Draco Malfoy ghé ngang định gây sự nhưng chùn bước bỏ đi khi thấy giáo sư ngủ trong toa. | Hermione: shabby robes, Professor R. J. Lupin; suy luận tức thì từ dấu vết hành lý. Malfoy: Potter, bodyguards, retreating; dừng khiêu khích ngay khi thấy người lớn. Ron: Hogsmeade, honey, Sneakoscope; sôi nổi kể chuyện làng phù thủy. | Xe Bộ Pháp thuật; áo chùng sờn cũ; Giáo sư R. J. Lupin; Kính dò lén; mật lệnh không tìm Black. | Thiết lập hoàn chỉnh hình ảnh "kẻ nghèo trí thức" của Remus Lupin ngay khi chưa mở miệng một câu nào (áo vá víu, vali bong tróc, tóc điểm bạc dù còn trẻ — dấu ấn ngầm của luật kỳ thị Người sói mà tới Q5 mới nói rõ). Bản T4 cắt hoàn toàn xe Bộ Pháp thuật lẫn màn Draco Malfoy tới gây sự trên tàu. |
| 2. Đêm mưa đột ngột và Giám ngục Azkaban khám tàu (01/09, chiều tối) | Giữa cơn mưa xối xả, tàu đột ngột phanh kẹt giữa đường tối om và đèn tắt ngóm; Neville và Ginny vừa kịp mò sang cùng toa. Nhiệt độ tụt thẳng xuống mức đóng băng, hơi thở hóa khói trắng. Một sinh vật cao chạm trần trùm áo choàng đen xám, bàn tay thối rữa có vảy ghẻ lở trồi ra kéo cửa toa và hít sâu tiếng khò khè rợn người. Mọi niềm vui như bị hút sạch; riêng Harry chìm vào sương trắng lạnh buốt, nghe tiếng một người phụ nữ thét lên thảm thiết rồi ngất xỉu co giật trên sàn. | Ron: never be cheerful again; tóm gọn chính xác bản chất tâm lý của Giám ngục. Neville: dark, cold, frightened; run rẩy bất lực. Ginny: shaking violently (kích hoạt sang chấn Nhật ký Riddle từ Q2!). | Giám ngục Azkaban (Dementor); bàn tay thối rữa có vảy; hơi thở đóng băng; sương trắng; tiếng thét người phụ nữ. | Đỉnh cao ẩn dụ văn học của J.K. Rowling (tác giả từng xác nhận công khai Giám ngục là hình tượng hóa căn bệnh trầm cảm lâm sàng). Điểm đáng chú ý là phản ứng dữ dội của Ginny (trùng khớp với sang chấn tâm lý sâu sắc sau năm học bị Riddle chiếm xác) — chi tiết bị xóa mất khi T4 cắt Ginny và Neville khỏi khoang tàu. |
| 3. Phép ánh sáng bạc của Lupin và thanh sô-cô-la (01/09, tối) | Trong lúc hỗn loạn, giáo sư Lupin điềm tĩnh đứng chắn giữa sinh vật và đám học sinh, vung đũa phun luồng ánh sáng trắng bạc đẩy lùi Giám ngục rời khỏi toa rồi ra trước báo tài xế. Quay lại, ông bẻ từng miếng lớn từ một thanh sô-cô-la khổng lồ của tiệm Honeydukes chia cho từng đứa, nhấn mạnh tác dụng giải lạnh tức thì rồi rời đi kiểm tra phần còn lại của tàu. Harry tỉnh dậy ngượng ngùng tự hỏi vì sao duy nhất mình lại ngất xỉu. | Lupin: eat, it'll help, Dementor, quiet authority; ấm áp, trầm tĩnh, không phô trương phép thuật. Harry: screaming woman, embarrassed; bối rối vì thấy mình yếu đuối hơn bạn bè. | Thanh sô-cô-la Honeydukes; luồng ánh sáng trắng bạc (tiền đề Thần Hộ mệnh chưa gọi tên); liều thuốc giải lạnh. | Lần đầu tiên Lupin bộc lộ uy quyền ngầm của một pháp sư dày dạn kinh nghiệm đằng sau lớp áo rách rưới. Việc chưa nêu câu thần chú Expecto Patronum ở đây giúp duy trì độ tò mò và dành trọn quá trình tập luyện cho Ch.12. |
| 4. Cuộc gặp kín của McGonagall với Harry và Hermione (01/09, tối tại lâu đài) | Xuống ga Hogsmeade và đi xe không ngựa lên lâu đài, Malfoy kịp châm chọc vụ Harry ngất xỉu. Ở sảnh vào, cô McGonagall gọi riêng Harry và Hermione lên văn phòng. Harry được bà Pomfrey kiểm tra nhanh (bà khen Lupin cuối cùng cũng là một giáo sư DADA biết đúng phương thuốc chữa trị!). Sau khi Harry bước ra chờ ngoài hành lang, Hermione ở lại nói chuyện riêng ngắn gọn với McGonagall rồi chạy ra cùng cậu vào Đại Sảnh Đường. | Pomfrey: knows his remedies, chocolate, fussy care; hài lòng hiếm hoi với một giáo sư mới. McGonagall: fainted, stay a moment Miss Granger; nghiêm túc và giữ bí mật tuyệt đối. | Xe ngựa không người kéo; Bệnh thất; sô-cô-la chữa lạnh; cuộc trao đổi riêng. | Mắt xích cốt truyện siêu kín của Ch.05: chính vài phút trao đổi riêng bị che khuất sau cánh cửa đóng kín này là khoảnh khắc Hermione nhận chiếc Xoay Thời gian (Time-Turner) và lời thề bảo mật từ cô McGonagall! Bản T4 cắt toàn bộ phân đoạn kiểm tra y tế và cuộc gặp riêng này, làm giảm sự chuẩn bị hợp lý cho cú lật ở Ch.21. |
| 5. Đại tiệc khai giảng: bổ nhiệm mới, ánh mắt Snape và mật khẩu Fortuna Major (01/09, đêm) | Vào Đại Sảnh Đường muộn lúc Lễ Phân loại vừa xong, Harry nghe Dumbledore thông báo ba tin lớn: (1) Giám ngục Azkaban tạm thời canh gác mọi lối vào trường (giọng cụ lộ rõ sự bất bình nghiêm khắc và cảnh báo không ai được lừa hay khiêu khích chúng); (2) Giáo sư Remus Lupin tiếp nhận chức dạy DADA — ngay khoảnh khắc ấy Harry bắt gặp Snape nhìn Lupin bằng vẻ mặt vượt quá tức giận, chứa đựng sự căm ghét thuần túy; (3) Rubeus Hagrid chính thức dạy Chăm sóc Sinh vật Huyền bí thay giáo sư Kettleburn về hưu để tận hưởng nốt những chi còn nguyên vẹn. Cuối buổi, đám học sinh lên Tháp Gryffindor qua chân dung Bà Béo với mật khẩu mới Fortuna Major. | Dumbledore: dementors, not fooled by disguises, remaining limbs; nghiêm khắc pha chút hóm hỉnh đen. Hagrid: weeping into tablecloth, overwhelmed; xúc động trước sự công nhận sau 50 năm bị đuổi học. | Giáo sư Kettleburn (về hưu tận hưởng nốt chi còn lại); ánh mắt căm ghét của Snape; mật khẩu Fortuna Major. | Bổ sung chiều sâu quan hệ: ánh mắt đặc biệt của Snape (khác hẳn sự bực bội thường ngày vì hụt ghế DADA) gieo mầm cho mối thù 20 năm của nhóm Đạo tặc. Khác biệt lớn T1 vs T4: phim 2004 cắt lời đùa về Kettleburn, cắt ánh nhìn của Snape, đồng thời thêm hợp xướng học sinh hát bài phỏng theo Macbeth (Double Trouble) cùng câu thoại triết lý nổi tiếng về ánh sáng trong bóng tối của Dumbledore (sáng tạo thuần điện ảnh, không có trong sách T1!). |

```yaml
b3_ch05_forensics:
  date: "1993-09-01 (Thứ Tư)"
  key_lylan_terms: ["Giám ngục Azkaban", "Thanh sô-cô-la Honeydukes", "Giáo sư Kettleburn", "Fortuna Major"]
  clues_planted: ["Tiếng hét người phụ nữ trong đầu Harry", "Ginny run rẩy do di chứng Q2", "Cuộc gặp kín McGonagall–Hermione (Time-Turner)", "Ánh nhìn căm hận đặc biệt của Snape dành cho Lupin"]
  t4_divergence: "Cắt xe Bộ, cắt Malfoy lên tàu, cắt Ginny & Neville trong toa, cắt màn kiểm tra của Pomfrey & cuộc gặp kín Time-Turner; thêm hợp xướng Double Trouble và lời thoại ánh sáng/bóng tối của Dumbledore."
```

---

<a id="s07"></a>
<!-- ==================== [07] SOURCE: 07_timeline_arcs/b3_poa/ch06.md ==================== -->
```yaml
shard_id: "b3_poa_ch06"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 6
title_en: "Talons and Tea Leaves"
title_vi_lylan: "Móng vuốt và lá trà"
date_window: "1993-09-02 (Thứ Năm: bữa sáng -> Hiệp sĩ Cadogan -> Tiên tri học -> Biến hình -> Chăm sóc SVHB -> tối thăm chòi Hagrid)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1993-09-02 sáng: Phát thời khóa biểu (Hermione có 3 môn trùng đúng 09:00 sáng: Tiên tri, Muggle học, Số học); gặp chân dung Hiệp sĩ Cadogan dẫn đường lên Tháp Bắc."
  - "1993-09-02 sáng: Tiết Tiên tri đầu tiên với Sybill Trelawney (bói cặn trà -> phán điềm Thần Chết The Grim; cảnh báo ngày 16/10 cho Lavender)."
  - "1993-09-02 trưa: Tiết Biến hình — McGonagall thị phạm hóa mèo (giới thiệu khái niệm Hóa thú sư / 7 người đăng ký thế kỷ 20) và bác bỏ Trelawney."
  - "1993-09-02 chiều: Tiết đầu của Hagrid — vuốt gáy Quái thư; cưỡi Bằng mã Buckbeak; Draco xúc phạm bị rạch tay."
  - "1993-09-02 tối: Thăm chòi Hagrid đang uống rượu lo mất việc; Hagrid nghiêm khắc cấm bộ ba đi đêm ra chòi vì Sirius Black."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Thời khóa biểu phi lý và Hiệp sĩ Cadogan (02/09, sáng) | Vào bữa sáng, Draco Malfoy đóng kịch giả vờ ngất xỉu chế giễu Harry trước đám Slytherin (bị George bóc mẽ rằng chính Malfoy cũng mặt cắt không còn giọt máu chạy sang toa khác khi Giám ngục tới!). McGonagall phát thời khóa biểu: Ron sững sờ thấy Hermione có tới ba môn học cùng lúc lúc 09:00 sáng (Tiên tri, Muggle học, Số học) nhưng cô gắt gỏng lảng tránh. Tìm đường lên Tháp Bắc bị lạc, bộ ba gặp bức tranh Hiệp sĩ Cadogan — một hiệp sĩ tí hon mặc giáp cỡi ngựa lùn béo phì hay gào thách đấu — nhiệt tình chạy xuyên qua các bức tranh dẫn lối tới cửa sập lên tháp. | Malfoy: fainting mock, Potter; bỡn cợt trước khán giả cùng nhà. Hermione: sharp deflection, fine; giấu bí mật bằng thái độ bực dọc khác thường. Sir Cadogan: knaves, dogs, duel, onward; khẩu khí hiệp sĩ Trung cổ cường điệu kiểu Don Quixote. | Thời khóa biểu chồng giờ; Hiệp sĩ Cadogan (Sir Cadogan); chú ngựa lùn béo; Tháp Bắc; thang bạc. | Chi tiết Sir Cadogan không chỉ mang tính giải trí (giọng điệu Don Quixote hài hước), mà còn tạo bước đệm nhân vật để ông trở thành người gác cổng thay Bà Béo bị tấn công ở Ch.08! Bản T4 cắt hoàn toàn thời khóa biểu 09:00 sáng của Hermione lẫn cuộc gặp Hiệp sĩ Cadogan. |
| 2. Tháp Bắc: Sybill Trelawney và điềm báo Thần Chết (02/09, sáng) | Leo thang bạc vào phòng học nóng bức sặc mùi hương ngọt và ánh đèn phủ khăn đỏ, lớp học ra mắt giáo sư Sybill Trelawney (gầy guộc, kính phóng đại làm mắt to như côn trùng, khoác đầy khăn choàng và chuỗi hạt lách cách). Bà phán loạt điềm vặt (Neville làm vỡ tách đúng hai lần, Lavender bị cảnh báo điều đáng sợ vào ngày 16/10, cảnh báo cảm cúm tháng 2 và một người rời lớp vào dịp Phục sinh!). Khi thực hành xem cặn trà (*Unfogging the Future*), Trelawney nhìn chén Harry rồi thét thất sắc chỉ ra biểu tượng con chó đen khổng lồ điềm báo tử — Thần Chết (The Grim). Harry bàng hoàng nhớ lại con chó đen ở phố Magnolia Crescent. | Trelawney: Inner Eye, misty voice, death omen, October sixteenth, The Grim; mờ ảo kịch nghệ, chuộng bi kịch hóa hiện tượng ngẫu nhiên. Hermione: rubbish, skeptical; phản ứng lý trí đối lập ngay từ buổi đầu. | Con mắt Thứ ba (Inner Eye); bói cặn lá trà; ngày 16 tháng 10; Thần Chết / Con chó Grim (The Grim); cuốn sách *Vén màn tương lai* (*Unfogging the Future*). | Điểm thú vị về cấu trúc trinh thám: dù đa số lời Trelawney là chiêu trò sân khấu (như việc dọa Neville khiến cậu run tay tự làm vỡ tách!), một vài câu phán vu vơ lại trùng khớp trớ trêu về sau (thỏ Binky của Lavender chết ngày 16/10; Hermione bỏ lớp đúng dịp Phục sinh; và thực sự có một "con chó đen" theo sát Harry!). T4 thêm nhân vật phụ Bem (sáng tạo riêng của phim) giải thích về Grim. |
| 3. Tiết Biến hình: Hóa thú sư và cú phản bác của McGonagall (02/09, trưa) | Cả lớp mang tâm trạng nặng nề xuống tiết Biến hình. Thấy học sinh ủ rũ dù bà vừa thị phạm màn hóa thân thành mèo mướp có viền kính quanh mắt, McGonagall thuyết giảng ngắn về Hóa thú sư (Animagus — chỉ có bảy người đăng ký chính thức suốt thế kỷ 20 vì đòi hỏi giám sát chặt của Bộ Pháp thuật!). Nghe Harry kể điềm báo tử, McGonagall lạnh lùng bác bỏ bằng một thống kê khô khốc: từ ngày tới dạy ở Hogwarts, năm nào Trelawney cũng phán tử một học sinh khóa mới để ra mắt và tới giờ chưa một em nào chết cả. | McGonagall: Animagus, seven registered, none has died yet, fuzzy; thực chứng sắc bén, khinh miệt môn Tiên tri học ra mặt. | Hóa thú sư (Animagus); bảy người đăng ký chính thức; điềm báo tử hàng năm. | Cực kỳ quan trọng cho tuyến mạch chính toàn tập 3: chính trong tiết này độc giả lần đầu tiếp nhận luật pháp và cơ chế Hóa thú sư (chìa khóa để hiểu tại sao Sirius, James và Pettigrew đều là Hóa thú sư bất hợp pháp không có trong danh sách 7 người của Bộ!). Bản T4 cắt hoàn toàn bài giảng Hóa thú sư này của McGonagall, khiến cú lật ở cuối phim bị hụt mất nền tảng lý thuyết. |
| 4. Tiết học đầu của Hagrid: Quái thư và Bằng mã Buckbeak (02/09, chiều) | Bắt đầu tiết Chăm sóc Sinh vật Huyền bí tại bãi rào bìa Rừng Cấm, Hagrid giải đáp bí quyết mở cuốn *Quái thư của Quái vật* rất đơn giản: chỉ cần vuốt nhẹ dọc gáy sách. Ông dẫn ra 12 con Bằng mã (Hippogriffs — đầu, cánh, chân trước đại bàng; thân sau ngựa), nhấn mạnh quy tắc sống còn: tuyệt đối không xúc phạm chúng, phải cúi chào giữ mắt và đợi nó cúi đáp mới được chạm vào. Harry xung phong tiếp cận chú Bằng mã xám Buckbeak, được nó chấp nhận và cưỡi bay một vòng quanh bãi cỏ. Ganh tị và khinh suất, Draco Malfoy bước tới buông lời sỉ nhục Buckbeak nên lập tức bị móng vuốt sắc rạch toạc cánh tay. | Hagrid: stroke the spine, proud creatures, insult; hào hứng nhiệt tình nhưng thiếu đề phòng với tính phá hoại của học sinh. Malfoy: great ugly brute, dying; kiêu căng chuyển tức thì sang phóng đại ăn vạ kịch tính. | Vuốt dọc gáy sách; Bằng mã (Hippogriff); Buckbeak; quy tắc cúi chào; móng vuốt thép. | Mâu thuẫn hai chiều khách quan: lỗi trực tiếp thuộc về sự ngạo mạn cố ý bỏ ngoài tai hướng dẫn của Malfoy, song việc Hagrid chọn sinh vật xếp hạng nguy hiểm XXX cho ngay tiết học đầu tiên của trẻ 13 tuổi cũng phơi bày sự thiếu kinh nghiệm sư phạm (tạo kẽ hở để Lucius Malfoy đâm đơn kiện tử hình Buckbeak!). Trong T4, bản phim kéo dài cảnh Harry bay vút qua mặt Hồ Đen rất đẹp mắt và thêm chi tiết Hermione nắm chặt tay Ron vì lo cho Harry (không có trong T1). |
| 5. Chiều tối tại chòi Hagrid: nỗi lo mất việc và cảnh báo đêm (02/09, tối) | Tin Malfoy phóng đại chấn thương lan nhanh; trong tiết Độc dược sau đó, Malfoy đeo băng lớn ăn vạ bắt Ron và Harry phải cắt nguyên liệu hộ dưới sự dung túng của Snape (mỉa mai thêm vụ tìm cách báo thù Sirius Black). Tối hôm đó bộ ba lẻn xuống chòi an ủi thấy Hagrid đang uống rượu say mèm, suy sụp vì sợ bị đuổi việc ngay ngày đầu đi dạy. Khi trời sập tối, Hagrid bất ngờ sực tỉnh quát đuổi cả ba về lâu đài ngay lập tức vì nhớ ra lệnh báo động Sirius Black đang ẩn nấp bên ngoài. | Hagrid: sacked, tankards, out after dark, Sirius Black; tủi thân pha nỗi sợ làm hại Harry. Snape: slicing roots, subtle taunt; tận dụng vụ chấn thương để chèn ép Harry. | Cắt rễ cây / gọt nguyên liệu; bình rượu lớn; lệnh giới nghiêm ngoài khuôn viên. | Cảnh kết khép chặt mạch tâm lý hai mặt của Hagrid: tuy vụng về trong công việc mới và dễ suy sụp vì mặc cảm bị đuổi năm 1943, ông vẫn đặt sự an toàn của Harry cao hơn nỗi buồn của bản thân. Bản T4 cắt toàn bộ cảnh tối thăm chòi Hagrid và màn Snape ép làm hộ nguyên liệu Độc dược. |

---

<a id="s08"></a>
<!-- ==================== [08] SOURCE: 07_timeline_arcs/b3_poa/ch07.md ==================== -->
---
shard_id: "b3_poa_ch07"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH07

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`


```yaml
shard_id: "b3_poa_ch07"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 7
title_en: "The Boggart in the Wardrobe"
title_vi_lylan: "Ông Kẹ trong tủ áo"
date_window: "Thứ Năm 1993-09-09 (tiết Độc dược đôi buổi sáng -> tiết DADA đầu tiên với Lupin buổi chiều)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1993-09-09 sáng: Malfoy tái xuất ở lớp Độc dược (băng treo tay ăn vạ); pha chế Thuốc Teo nhỏ (Shrinking Solution); Seamus báo tin Sirius Black bị nhìn thấy gần Hogwarts."
  - "1993-09-09 sáng: Snape dọa thử thuốc cam hỏng của Neville lên cóc Trevor; Hermione lén hướng dẫn cứu cóc, bị trừ 5 điểm Gryffindor."
  - "1993-09-09 chiều: Lupin dùng câu chú Waddiwasi (lần xuất hiện duy nhất trong toàn bộ 7 quyển!) xử lý Peeves; thực hành Ông Kẹ (Boggart) và bùa Riddikulus trong Phòng Giáo viên."
  - "Khóa thông tin: Harry tưởng quả cầu trắng bạc trước mặt Lupin là quả cầu pha lê (thực chất là Mặt trăng tròn!); Lupin biến nó thành con gián (T1) chứ không phải quả bóng xì hơi (T4)."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Lớp Độc dược: kịch bản ăn vạ của Malfoy và tin đồn Black (09/09, sáng) | Draco Malfoy tới giữa tiết Độc dược đôi với cánh tay phải băng kín đeo dây treo như thương binh nặng (Pansy Parkinson xuýt xoa hỏi thăm). Lấy cớ không tự cắt nguyên liệu được, Malfoy được Snape chống lưng ép Ron thái rễ hoa cúc và Harry gọt vỏ quả sung khô (Shrivelfig) để nấu Thuốc Teo nhỏ (Shrinking Solution). Khi Ron cố tình thái thô lộn xộn, Snape lập tức bắt cậu đổi sạch phần rễ đẹp của mình cho Malfoy nên Harry đành gọt sung thật kỹ. Giữa tiết, Seamus báo tin có người Muggle vừa nhìn thấy Sirius Black ở gần trường; Malfoy lập tức buông lời khích bác ẩn ý rằng nếu là Harry, hắn đã tự đi trả thù thay vì ở yên. | Malfoy: mutilating my roots, revenge, sling, drawled; ăn vạ công khai kết hợp khiêu khích ẩn ý. Snape: swap, coldly; dùng quyền hành lớp học trừng phạt bất đối xứng. Pansy: simpered; xu nịnh đặc trưng nhóm Slytherin. | Thuốc Teo nhỏ (Shrinking Solution); rễ hoa cúc (daisy roots); quả sung khô (Shrivelfig); trả thù (revenge). | Đặt cặp tương phản sư phạm đối cực làm xương sống toàn chương (HP Lexicon nhấn mạnh): sự khắc nghiệt tàn nhẫn của Snape buổi sáng đối lập trực tiếp với sự nâng đỡ nhân văn của Lupin buổi chiều, và Neville Longbottom là đối tượng hứng chịu cả hai! Chi tiết Malfoy nhắc bóng gió chuyện "trả thù Black" là lần đầu tiên độc giả thấy kẻ khác cũng biết mối liên hệ cũ giữa Black và gia đình Potter (tới Ch.10 mới vỡ lẽ). Bản T4 cắt toàn bộ phân đoạn lớp Độc dược này. |
| 2. Thử thuốc lên cóc Trevor và hình phạt 5 điểm (09/09, cuối sáng) | Dung dịch Thuốc Teo nhỏ đạt chuẩn phải mang màu xanh lá axit tươi, nhưng vạc của Neville lại chuyển màu cam đục. Khi Hermione xin phép giúp bạn, Snape lạnh lùng mắng cô thích khoe mẽ và đe dọa cuối giờ sẽ nhỏ vài giọt thuốc của Neville cho chính con cóc Trevor uống để làm động lực. Giấu sau vạc, Hermione thì thầm chỉ từng bước cứu vãn; cuối tiết, vài giọt thuốc màu xanh lá biến Trevor thành con nòng nọc sống khỏe. Snape nhỏ thuốc phục hồi trả lại hình dạng cũ rồi trừ thẳng 5 điểm Gryffindor vì Hermione đã giúp bạn. | Snape: show off, feed it to your toad, five points; sử dụng nỗi sợ thú cưng làm công cụ đe dọa tâm lý học trò. Hermione: urgent whisper; bất chấp bị mắng vẫn chọn cứu giúp người yếu. | Xanh lá axit; nòng nọc (tadpole); thuốc phục hồi; trừ 5 điểm. | Phơi bày góc tối tâm lý gây tranh cãi nhất của Severus Snape: sự chèn ép vô lý đối với một cậu bé nhút nhát mồ côi cha mẹ (bị tra tấn) không hề liên quan tới mối thù với James Potter — lý giải thuyết phục vì sao nỗi sợ lớn nhất đời Neville lại hóa thành chính Snape ngay buổi chiều cùng ngày! |
| 3. Hành lang gặp Peeves, câu chú Waddiwasi và Phòng Giáo viên (09/09, chiều) | Lupin mở tiết DADA đầu tiên bằng cách cho học sinh cất sạch sách giáo khoa và dẫn cả lớp đi dọc hành lang hướng tới Phòng Giáo viên. Giữa đường bắt gặp yêu tinh Peeves đang nhét kẹo cao su vào lỗ khóa cửa; Lupin lễ độ nhắc nhở rồi điềm tĩnh niệm câu chú Waddiwasi khiến cục kẹo bắn vọt thẳng lên lỗ mũi Peeves, làm cả lớp thích thú reo hò. Bước vào Phòng Giáo viên, Snape đang ngồi sẵn buông câu mỉa mai độc địa rằng lớp này có Neville Longbottom nên đừng giao việc gì khó trước khi sầm mặt bước ra. Lupin mỉm cười đảo ngược ngay cú đánh tâm lý đó bằng cách mời chính Neville làm người đầu tiên hỗ trợ thầy! | Lupin: Waddiwasi, quiet smile, first to assist; ứng biến dí dỏm và nâng đỡ tâm lý tinh tế. Peeves: loony, chewing gum, shrieked; hỗn xược quen thuộc. Snape: warned you, Neville, sneered; cố tình hạ nhục học trò trước đồng nghiệp mới. | Câu chú Waddiwasi (lần xuất hiện duy nhất toàn bộ 7 quyển!); Phòng Giáo viên (Staffroom); Ông Kẹ (Boggart). | Khác biệt lớn T1 vs T4: phim 2004 giữ không khí ấm áp của Lupin nhưng cắt bỏ sạch Peeves, câu chú Waddiwasi lẫn màn chạm mặt căng thẳng giữa Snape và Lupin trong Phòng Giáo viên (trong phim lớp học diễn ra ngay tại phòng DADA thông thường!). |
| 4. Thực hành Riddikulus: danh sách nỗi sợ của từng học sinh (09/09, chiều) | Chiếc tủ áo rung bần bật nhốt bên trong một con Ông Kẹ (Boggart — sinh vật biến hình ẩn nơi tối kín, hóa thành thứ người đối diện sợ nhất và bị đánh bại bằng tiếng cười thông qua bùa Riddikulus). Chuỗi biến hóa theo đúng thứ tự nguyên tác T1: (1) Neville đối diện Snape rồi biến thầy mặc váy xanh viền ren, mũ gắn con kền kền nhồi bông và túi xách đỏ khổng lồ của bà nội; (2) Parvati Patil gặp xác ướp dính máu rồi làm nó vấp dải băng lăn rụng đầu; (3) Seamus Finnigan gặp nữ ma khóc Banshee mặt xanh rồi tước mất giọng hét (Ông Kẹ bắt đầu rối loạn chớp qua chuột, rắn chuông, nhãn cầu đẫm máu!); (4) Dean Thomas gặp bàn tay đứt lìa bò như cua rồi nhốt vào bẫy chuột; (5) Ron Weasley đối diện con nhện khổng lồ cao 6 feet rồi làm biến mất toàn bộ chân khiến nó lăn tròn. | Lupin: laughter, Riddikulus, confused, excellent; dẫn dắt từng nhịp bình tĩnh như đạo diễn sân khấu. Học sinh: Riddikulus, bùng nổ tiếng cười giải tỏa căng thẳng. | Ông Kẹ (Boggart); bùa Riddikulus; con kền kền nhồi bông; xác ướp; nữ ma khóc (Banshee); bàn tay đứt lìa. | Lưu ý đối chiếu T1 vs T4 chính xác: trong sách T1, Ron làm biến mất hết chân con nhện khiến nó lăn lông lốc; còn phim T4 cho con nhện đi giày trượt patin (roller skates). T4 cũng bỏ nỗi sợ của Seamus (Banshee) và Dean (bàn tay đứt lìa), đổi nỗi sợ của Parvati thành rắn hổ mang (thay vì xác ướp!). |
| 5. Quả cầu trắng bạc của Lupin, con gián và trò đùa của Ron (09/09, cuối tiết) | Con nhện cụt chân lăn tới đúng chân Harry — vừa lúc Harry giơ đũa sẵn sàng, Lupin lập tức nhảy vọt ra chắn ngang trước mặt cậu! Ông Kẹ nổ tiếng tách biến thành một quả cầu màu trắng bạc lơ lửng giữa không trung (mặt trăng tròn — song Harry hoàn toàn hiểu nhầm là quả cầu pha lê!). Lupin niệm Riddikulus biến quả cầu thành một con gián bò dưới sàn rồi gọi Neville lao lên kết thúc bằng hình ảnh Snape mặc váy bà nội nổ tan thành khói. Lupin thưởng điểm hào phóng (+5 mỗi người thực hành, +10 cho Neville làm hai lần, +5 cho Hermione trả lời câu hỏi). Ra khỏi lớp, Ron trêu đùa rằng nếu Hermione tới lượt thì Ông Kẹ chắc chắn hóa thành bài tập chỉ được 9/10 điểm! | Lupin: Here!, almost lazily, finish him off; che giấu phản xạ kinh hoàng bằng động tác nhanh gọn. Ron: nine out of ten; châm chọc hài hước nhưng dự báo đúng nỗi sợ thất bại học thuật của Hermione (tái hiện thật ở Ch.16!). | Quả cầu trắng bạc (silvery-white orb); con gián (cockroach); bài tập 9/10 điểm. | Hai khác biệt kinh điển T1 vs T4 cần khóa cứng: (1) Trong sách gốc T1, Harry chưa kịp biến hình Ông Kẹ thì Lupin đã nhảy chặn trước (trong phim T4, Ông Kẹ hóa hẳn thành Giám ngục trước mặt Harry rồi Lupin mới nhảy chắn!); (2) Trong sách T1, Lupin biến mặt trăng thành con gián (cockroach) rơi xuống sàn, còn phim T4 đổi thành quả bóng bay xì hơi vọt quanh phòng để hợp logic trực quan hơn! |

```yaml
b3_ch07_forensics:
  date: "1993-09-09 (Thứ Năm)"
  spells_introduced: ["Waddiwasi (duy nhất ở Q3 Ch.07)", "Riddikulus"]
  boggart_sequence_t1:
    neville: "Snape -> mặc đồ bà nội Augusta (váy xanh, mũ kền kền, túi đỏ)"
    parvati: "Xác ướp dính máu -> vấp băng rụng đầu (T4 đổi thành rắn hổ mang)"
    seamus: "Nữ ma khóc Banshee -> tắt tiếng"
    dean: "Bàn tay đứt lìa -> kẹp bẫy chuột"
    ron: "Nhện khổng lồ -> mất sạch chân lăn tròn (T4 đổi sang đi giày patin)"
    lupin: "Quả cầu trắng bạc (trăng tròn) -> con gián (T4 đổi sang bóng bay xì hơi)"
  points_delta: "Gryffindor -5 (Snape phạt Hermione) -> cộng mạnh ở lớp Lupin (+10 Neville, +5 Hermione, +5 mỗi bạn thực hành)"
  t4_divergence: "Cắt toàn bộ tiết Độc dược/Trevor, cắt Peeves/Waddiwasi/Staffroom; để Boggart hóa Giám ngục trước Harry; đổi con gián thành bóng xì hơi."
```

---

<a id="s09"></a>
<!-- ==================== [09] SOURCE: 07_timeline_arcs/b3_poa/ch08.md ==================== -->
```yaml
shard_id: "b3_poa_ch08"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 8
title_en: "Flight of the Fat Lady"
title_vi_lylan: "Chuyến bay của Bà Béo"
date_window: "Tháng 10/1993 -> Thứ Bảy 1993-10-16 (thỏ Binky) -> Chủ Nhật 1993-10-31 (Halloween & Bà Béo bị tấn công)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Tháng 10/1993: Môn DADA trở thành môn được yêu thích nhất (Mũ Đỏ Red Caps, thủy quái Kappa, tiểu thủy quái Grindylow); Malfoy châm chọc áo Lupin giống gia tinh cũ nhà mình."
  - "1993-10-16: Lavender Brown nhận tin thỏ cưng Binky bị cáo cắn chết ngày 15/10; Hermione dùng logic bẻ gãy lời tiên đoán của Trelawney."
  - "1993-10-31 (Halloween & chuyến Hogsmeade #1): Harry ở lại trường uống trà trong văn phòng Lupin; Snape mang chiếc cốc bốc khói (Thuốc Bả sói - chưa gọi tên!)."
  - "1993-10-31 đêm: Bức tranh Bà Béo bị Sirius Black rạch nát; tìm thấy bà trốn trong bức bản đồ vùng Argyllshire ở tầng 2; cả trường ngủ túi ngủ tím tại Đại Sảnh Đường; Sir Cadogan nhận canh cổng Gryffindor."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Môn DADA bùng nổ, lỗi địa lý Kappa và thỏ Binky (10/1993 -> 16/10) | DADA nhanh chóng thành môn học được yêu thích nhất trường trừ nhóm Slytherin (Malfoy thì thầm châm chọc áo chùng vá víu của Lupin trông hệt gia tinh cũ nhà hắn — ám chỉ Dobby!). Lupin dạy về Mũ Đỏ (Red Caps), thủy quái Kappa (một chi tiết sơ suất nổi tiếng của sách: Lupin nói Kappa sống ở Mông Cổ thay vì Nhật Bản, về sau bị Snape chỉnh gắt ở Ch.09!). Mâu thuẫn giữa Crookshanks và Scabbers leo thang. Ngày 16/10, Lavender Brown òa khóc nhận thư báo thỏ cưng Binky bị cáo ăn thịt hôm qua — khiến cô tin sái cổ lời Trelawney ở Ch.06; Hermione lạnh lùng bóc trần ba lỗ hổng logic (chết ngày 15 chứ không phải 16, Lavender chưa từng lo sợ nó chết!) khiến Lavender càng khóc to hơn. | Malfoy: old house-elf, loud whisper; mỉa mai giai cấp. Hermione: logical flaw, yesterday, dreading; sắc sảo về lý trí nhưng thiếu tinh tế cảm xúc trước nỗi đau bạn bè. Wood: last year, Slytherin first match; ám ảnh giành Cúp Quidditch trước khi tốt nghiệp. | Mũ Đỏ (Red Caps); thủy quái Kappa; thỏ Binky; điểm yếu logic; áo chùng gia tinh cũ. | Nghiên cứu tính cách công bằng về Hermione: dù phân tích hoàn toàn chính xác về trò lừa tâm lý (confirmation bias) của Trelawney, cách cô lý luận lạnh băng ngay khi bạn cùng phòng đang khóc vì mất thú cưng cho thấy khiếm khuyết EQ ở tuổi 14 — mở màn cho giai đoạn cô bị tách biệt giữa năm học. Bản T4 cắt hoàn toàn vụ thỏ Binky lẫn bài học Red Caps/Kappa. |
| 2. Đêm Halloween ở lại trường: Grindylow và nỗi sợ Giám ngục (31/10, chiều) | Dịp Halloween trùng chuyến tham quan làng Hogsmeade đầu tiên; cô McGonagall kiên quyết từ chối châm chước cho Harry vì không có chữ ký người giám hộ. Lang thang một mình trong lâu đài vắng, Harry được Lupin mời vào văn phòng uống trà, quan sát tiểu thủy quái nước Grindylow trong bể kính (tay dài giòn dễ bẻ gãy). Harry thẳng thắn hỏi vì sao thầy ngăn cậu đối mặt Ông Kẹ — Lupin thú nhận đã lo nó hóa thành Voldemort ngay giữa trường. Khi Harry thật thà cho biết lúc đó cậu nghĩ tới Giám ngục, Lupin kinh ngạc khen ngợi sâu sắc rằng nỗi sợ lớn nhất của cậu chính là bản thân nỗi sợ hãi. | Lupin: Grindylow, Voldemort, fear itself, very wise; ấm áp tôn trọng sự chín chắn của học trò. Harry: Dementors, honest; mở lòng lần đầu về nỗi ám ảnh thật sự. | Tiểu thủy quái Grindylow; bể nước; nỗi sợ bản thân nỗi sợ hãi (fear itself); chuyến đi Hogsmeade. | Lời khen của Lupin gợi nhắc câu nói lịch sử nổi tiếng của Tổng thống Franklin D. Roosevelt (1933), nâng tầm mối quan hệ thầy trò thành sự đồng điệu trí tuệ và chuẩn bị động lực cho các buổi dạy bùa Thần Hộ mệnh ở Ch.12. Bản T4 chuyển cuộc trò chuyện sâu sắc này từ văn phòng có bể Grindylow ra cảnh tản bộ trên cây cầu gỗ phủ sương tuyệt đẹp (lược bỏ hoàn toàn bể Grindylow!). |
| 3. Chiếc cốc bốc khói của Severus Snape (31/10, chiều muộn) | Đúng lúc hai thầy trò trò chuyện, Snape bước vào không báo trước, đặt lên bàn một chiếc cốc đang bốc làn khói xanh mờ (chính là Thuốc Bả sói — Wolfsbane Potion, nhưng chưa hề gọi tên!) kèm ánh nhìn lạnh lẽo đáng sợ hướng sang Harry. Trái với cơn hoảng loạn của Harry (lo thuốc có độc!), Lupin mỉm cười cảm ơn Severus, giải thích nhẹ rằng thầy hơi mệt người và Snape là bậc thầy pha loại thuốc cực khó này rồi điềm tĩnh uống cạn (khen châm biếm rằng bỏ đường sẽ hỏng vị thuốc!). | Snape: smoking goblet, chilling stare, leave it here; nén sự căm ghét để hoàn thành nghĩa vụ theo lệnh Dumbledore. Lupin: feeling off-color, sugar ruins it; giữ thái độ điềm đạm nhã nhặn không lộ kẽ hở. | Chiếc cốc bốc khói; thuốc pha cực khó (ẩn ý Thuốc Bả sói); không bỏ đường. | Một trong những mảnh ghép trinh thám tinh vi nhất tập 3: tại đúng thời điểm trăng tròn cuối tháng 10, Snape đích thân pha và mang thuốc giúp giữ lý trí cho kẻ thù thời đi học của mình — chứng minh kỷ luật chuyên môn lẫn sự phục tùng bí ẩn đối với Dumbledore, đồng thời đánh lừa Harry một lần nữa nghĩ rằng Snape đang đầu độc Lupin! Bản T4 cắt hoàn toàn phân đoạn Snape mang thuốc vào văn phòng Lupin. |
| 4. Đại tiệc Halloween và bức chân dung Bà Béo bị rạch nát (31/10, tối) | Ron và Hermione trở về hào hứng kể trọn vẻ đẹp làng Hogsmeade (tiệm kẹo Honeydukes, tiệm đồ chơi Zonko's, quán Ba Cây Chổi, căn nhà ma ám Lều Hét) cùng túi đầy kẹo đủ loại (Acid Pops, Fizzing Whizzbees, Pepper Imps). Kết thúc đại tiệc tối, học sinh nhà Gryffindor ùn tắc trước lối vào Tháp: bức chân dung Bà Béo đã bị chém rách thành từng mảnh vải dài trống không! Giữa hỗn loạn, Peeves lượn xuống hả hê báo tin chính kẻ nóng tính Sirius Black đã nổi giận rạch tranh vì bà từ chối mở cửa khi không có mật khẩu. | Peeves: nasty temper, slashed, shrieking glee; đóng vai người đưa tin duy nhất vì chứng kiến tận mắt. Dumbledore: calm takeover, search the castle; lập tức áp dụng quy trình phong tỏa khẩn cấp. | Làng Hogsmeade; tiệm Zonko's; Honeydukes; Lều Hét; bức tranh rạch thành dải. | Nhận xét dịch thuật thú vị (T1 vs LL): nhan đề tiếng Anh *Flight of the Fat Lady* dùng danh từ "flight" theo nghĩa cổ là "cuộc tháo chạy/trốn chạy" khỏi bức tranh, còn Lý Lan dịch là *Chuyến bay của Bà Béo* — vừa giữ chất hóm hỉnh vừa gợi hình ảnh bà chạy xuyên qua các bức tranh trong lâu đài! |
| 5. Ngủ tập thể tại Đại Sảnh Đường, lời bóng gió của Snape và Hiệp sĩ Cadogan (31/10 -> 01/11 rạng sáng) | Bà Béo được tìm thấy đang run rẩy trốn trong một bức tranh bản đồ vùng Argyllshire ở tầng hai (được giao Filch phục chế). Toàn bộ học sinh bốn nhà được lệnh ngủ tập trung trên hàng trăm chiếc túi ngủ màu tím căng phồng do Dumbledore biến ra tại Đại Sảnh Đường; Percy tuần tra hách dịch suốt đêm. Khoảng 03:00 sáng, nằm giả vờ ngủ, Harry nghe lỏm cuộc báo cáo kín giữa Dumbledore và Snape: Snape lạnh lùng gợi ý rằng Sirius Black không thể tự vượt qua hàng rào phòng thủ nếu không có nội gián trong trường — ám chỉ thẳng mối quan hệ cũ của Lupin trước đầu năm học! Hôm sau, duy nhất bức tranh Hiệp sĩ Cadogan gan dạ tình nguyện thay Bà Béo canh gác cửa Tháp Gryffindor. | Snape: inside help, before term started, thinly veiled accusation; lạnh buốt cài mối nghi ngờ thẳng về phía Lupin. Dumbledore: nobody inside, map of Argyllshire; bác bỏ dứt khoát và giữ niềm tin tuyệt đối với giáo sư của mình. Percy: lights out, Head Boy; lạm dụng quyền lực nhỏ giữa lúc khẩn cấp. | Bản đồ vùng Argyllshire (tầng hai); túi ngủ màu tím căng phồng; nội gián trong lâu đài; Hiệp sĩ Cadogan canh cổng. | Khác biệt hình ảnh T1 vs T4 cần ghi rõ: trong sách gốc T1, Bà Béo trốn trong bức tranh bản đồ vùng Argyllshire ở tầng hai; còn trong bản phim T4, bà trốn sau bức tranh có con hà mã/tê giác (tạo thêm cảnh hài hước bằng giọng hát opera làm vỡ ly ở phim!). Cuộc nói chuyện giữa Dumbledore và Snape lúc 03:00 sáng trong T4 cũng đổi bớt trọng tâm — giảm bớt lời bóng gió trực tiếp chĩa sang Lupin. |

---

<a id="s10"></a>
<!-- ==================== [10] SOURCE: 07_timeline_arcs/b3_poa/ch09.md ==================== -->
---
shard_id: "b3_poa_ch09"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH09

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch09"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 9
title_en: "Grim Defeat"
title_vi_lylan: "Chiến bại ảm đạm (bản mạng hay dịch: Chiến bại ác liệt)"
date_window: "1993-11-01 -> Thứ Sáu 1993-11-05 (Snape dạy thay trang 394) -> Thứ Bảy 1993-11-06 (trận Hufflepuff & gãy Nimbus 2000)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đầu 11/1993: Sir Cadogan đổi mật khẩu nhiều lần mỗi ngày; Slytherin viện cớ cánh tay Draco xin hoãn trận -> đổi lịch sang Gryffindor gặp Hufflepuff (giới thiệu Cedric Diggory)."
  - "1993-11-05 (Thứ Sáu): Lupin nghỉ ốm (chu kỳ trăng tròn); Snape dạy thay DADA, sửa lỗi địa lý Kappa (Nhật Bản), mở thẳng trang 394 bài Người sói."
  - "1993-11-06 (Thứ Bảy): Trận Quidditch trong bão tố; xuất hiện bùa chống thấm Impervius; ~100 Giám ngục ập xuống sân; Harry ngất rơi từ 50 feet; Cedric Diggory bắt Snitch và đề nghị đấu lại; cây Nimbus 2000 bị Cây Liễu Roi đập nát."
  - "Khóa thông tin: Chỉ duy nhất Hermione nhận ra chân tướng Người sói của Lupin sau bài giảng trang 394 nhưng giữ kín tuyệt đối tới Ch.17."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Mật khẩu hỗn loạn của Sir Cadogan và đổi lịch đấu gặp Cedric Diggory | Sau đêm Halloween, an ninh Hogwarts siết chặt: giáo sư hộ tống học sinh, bà Hooch canh buổi tập Quidditch, còn Hiệp sĩ Cadogan biến việc ra vào Tháp Gryffindor thành cực hình khi tự ý đổi mật khẩu phức tạp vài lần một ngày. Wood báo tin Slytherin lấy cớ tay Malfoy chưa khỏi để né trận mưa bão nên đổi lịch thành Gryffindor gặp Hufflepuff — đội vừa có đội trưởng kiêm Tầm thủ mới cao to, điển trai, tài giỏi là Cedric Diggory. | Sir Cadogan: ridiculously complex passwords, chivalrous zeal; rườm rà lập dị. Wood: Diggory, strong silent type, Slytherin excuses; bực bội trước mưu hoãn trận nhưng thận trọng đánh giá đối thủ mới. | Mật khẩu thay liên tục; Cedric Diggory; hoãn trận tránh bão. | Lần xuất hiện đầu tiên trong toàn bộ bộ sách của Cedric Diggory — nhân vật sẽ trở thành Quán quân Hogwarts và nạn nhân bước ngoặt của toàn series ở Q4! Cách giới thiệu ngắn gọn (trầm tĩnh, tài giỏi, chính trực) đặt nền nhân cách nhất quán từ đầu. T4 cắt hẳn các rắc rối mật khẩu của Sir Cadogan lẫn phần giới thiệu nền về Cedric. |
| 2. Tiết DADA thay thế: trang 394 và bài luận Người sói (05/11) | Thứ Sáu, Lupin nghỉ vì lý do sức khỏe (rơi đúng chu kỳ trăng tròn đầu tháng 11); Snape bất ngờ bước vào dạy thay, kéo sập rèm tối om. Ông chê bai tiến độ lộn xộn của Lupin, chỉnh gắt lỗi địa lý Kappa thuộc Nhật Bản chứ không phải Mông Cổ, rồi lật nhảy vọt tới trang 394 dạy thẳng chuyên đề Người sói (Werewolves). Khi Hermione lên tiếng giải thích rành rọt sự khác biệt giữa người sói và chó sói thường, Snape sỉ nhục cô là kẻ biết tuốt khó chịu (trừ 5 điểm), còn Ron đứng lên cãi thẳng mặt thầy nên lĩnh án phạt cọ bô ở Bệnh thất. Cuối giờ Snape giao hai cuộn giấy da cách nhận diện và tiêu diệt Người sói. | Snape: page three hundred and ninety-four, werewolves, insufferable know-it-all, Japan not Mongolia; giọng lạnh cố tình tung manh mối ngầm. Ron: asked a question, detention; bênh vực Hermione tức thì không do dự. Hermione: Animagus vs Werewolf, silent realization; nhận ra bí mật thật nhưng nén im lặng. | Trang 394; Người sói (Werewolves); kẻ biết tuốt khó chịu (insufferable know-it-all); thủy quái Kappa Nhật Bản; hai cuộn giấy da. | Nước cờ hai tầng cực thâm của Snape: bị buộc giữ bí mật về đồng nghiệp theo lệnh Dumbledore nên ông cố tình dạy vượt giáo trình hòng để học sinh xuất sắc nhất tự ghép nối manh mối (và đúng là chỉ mình Hermione nhận ra!). Hành động Ron dám bật lại Snape bảo vệ Hermione bất chấp mâu thuẫn vụ mèo chuột chứng minh sức bền tình bạn bên dưới lớp vỏ cãi vã. T4 giữ cảnh kinh điển trang 394 nhưng cắt lỗi địa lý Kappa lẫn án phạt cọ bô của Ron. |
| 3. Bùa chống thấm Impervius và bóng chó đen trong bão (06/11, sáng) | Sáng Thứ Bảy trời bão tố sấm chớp mịt mù, gió giật mạnh khiến cầu thủ khó nhìn rõ mặt sân. Trong giờ tạm nghỉ, Hermione vội chạy xuống gõ đũa niệm bùa chống thấm Impervius lên cặp kính của Harry (lần đầu câu chú xuất hiện trong loạt sách!) giúp cậu lấy lại tầm nhìn rõ rệt. Bay vút giữa màn mưa xối xả, Harry đột ngột nhìn thấy dáng một con chó đen khổng lồ đứng im bất động trên hàng ghế trống cao nhất của khán đài — thoáng khựng lại tưởng điềm báo tử Thần Chết (thực chất là Sirius Black hóa thú tới xem con đỡ đầu thi đấu!). | Hermione: Impervius, water-repellent; nhanh trí ứng biến bằng kỹ năng thực tế. Wood: brilliant, Hermione; hiếm hoi khen nhiệt liệt người ngoài đội bóng. | Bùa chống thấm (Impervius); giông bão sấm sét; bóng chó đen trên khán đài. | Chi tiết cảm động khi đọc lại toàn bộ tác phẩm: ngay giữa lúc bị truy nã gắt gao nhất nước Anh, người cha đỡ đầu Sirius Black vẫn liều mạng cải trang chó đen ngồi dưới mưa gió chỉ để chứng kiến đứa con đỡ đầu thi đấu Quidditch (trùng hợp bóng dáng người bạn thân James năm xưa!). Bản T4 giữ cảnh bão và bóng chó đen ẩn trên mây sấm (thay vì đứng trên khán đài trống) nhưng cắt hẳn bùa Impervius của Hermione. |
| 4. Một trăm Giám ngục tràn sân và cú rơi 50 feet (06/11) | Đúng lúc Harry phát hiện bóng Snitch và đua tốc độ với Cedric Diggory, cái lạnh thấu xương bất ngờ bao trùm sân cỏ: khoảng một trăm Giám ngục bị hấp dẫn bởi sự hào hứng của đám đông đã tràn vào sân. Harry chìm vào sương trắng, nghe rõ ràng hơn bao giờ hết tiếng thét cầu xin của một người phụ nữ, kèm thêm tiếng quát của người đàn ông bảo vợ bồng con chạy đi và tiếng cười lạnh buốt — rồi ngất lịm rơi tự do từ độ cao 50 feet (~15 mét). Dưới sân, cụ Dumbledore tức giận khủng khiếp, lập tức vẫy đũa làm chậm cú rơi cứu Harry và phóng luồng ánh sáng bạc đuổi sạch bầy Giám ngục. | Giọng ký ức trong sương: Not Harry, please, cold laugh; mảng ký ức đêm Halloween 1981 dần rõ nét từng lớp qua mỗi lần ngất. Dumbledore: furious silver Patronus; lần hiếm hoi trong 3 quyển đầu cụ lộ cơn phẫn nộ công khai. | Rơi tự do 50 feet; một trăm Giám ngục; cơn thịnh nộ của Dumbledore; tiếng cười lạnh lẽo. | Nhan đề tiếng Anh *Grim Defeat* mang hai lớp nghĩa xuất sắc: vừa là thất bại thảm hại đầu tiên của Harry trên sân Quidditch, vừa chơi chữ trực tiếp từ chữ Grim (bóng chó đen điềm báo tử mà Harry vừa thấy trước khi rơi!). T4 đẩy khung cảnh đuổi Snitch lên tận tầng mây giông cực mãn nhãn nhưng lược bỏ cơn thịnh nộ trực tiếp của Dumbledore trước 100 Giám ngục. |
| 5. Bệnh thất: phong thái Cedric Diggory và mảnh vụn Nimbus 2000 (06–07/11) | Tỉnh dậy trên giường Bệnh thất giữa vòng vây đồng đội bùn đất lấm lem, Harry hay tin Gryffindor đã thua vì Cedric Diggory chụp được Snitch ngay khoảnh khắc Harry ngã xuống. Điều đáng kính là ngay khi nhận ra sự cố, Cedric lập tức đề nghị đấu lại công bằng — nhưng Oliver Wood thẳng thắn bác bỏ vì thừa nhận Cedric thắng hoàn toàn hợp lệ. Cú sốc thứ hai ập đến khi bạn bè lặng lẽ đưa túi đựng mười mấy mảnh gỗ vụn: chiếc chổi Nimbus 2000 từng gắn bó hai năm qua đã bị gió cuốn thẳng vào Cây Liễu Roi đập tan tành không cách nào phục hồi. | Wood: fair and square, rematch offered, devastated; giữ tinh thần thượng võ dù ám ảnh Cúp Quidditch. Harry: stunned silence; cảm giác mất mát một phần danh tính tự do của mình. | Đề nghị đấu lại; thua công bằng (fair and square); mảnh vụn gỗ Nimbus 2000; Cây Liễu Roi. | Khắc họa bản lĩnh thượng võ của Cedric Diggory chỉ qua một câu kể gián tiếp (tiền đề giải thích vì sao Harry kiên quyết tôn trọng và chia sẻ Cúp với Cedric ở Q4!). Việc phá hủy Nimbus 2000 dọn đường cần thiết cho sự xuất hiện của cây chổi Firebolt bí ẩn ở Ch.11. Bản T4 cắt hoàn toàn chi tiết Cedric đề nghị đấu lại công bằng. |

```yaml
b3_ch09_forensics:
  dates: "1993-11-05 (trang 394) -> 1993-11-06 (trận Hufflepuff)"
  spells_introduced: ["Impervius (lần đầu tiên trong series)"]
  key_lylan_terms: ["Chiến bại ảm đạm", "Trang 394", "Kẻ biết tuốt khó chịu", "Bùa chống thấm Impervius", "Đấu lại công bằng"]
  canon_self_correction: "Snape chỉnh Kappa thuộc Nhật Bản (vá trực tiếp lỗi Lupin nói Mông Cổ ở Ch.08)."
  t4_divergence: "Cắt Sir Cadogan đổi mật khẩu, cắt sửa lỗi Kappa, cắt màn Cedric đề nghị đấu lại và cắt cơn thịnh nộ xua 100 Giám ngục của Dumbledore."
```

---

<a id="s11"></a>
<!-- ==================== [11] SOURCE: 07_timeline_arcs/b3_poa/ch10.md ==================== -->
```yaml
shard_id: "b3_poa_ch10"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 10
title_en: "The Marauder's Map"
title_vi_lylan: "Tấm bản đồ đạo tặc"
date_window: "Giữa 11/1993 -> Thứ Bảy 1993-12-18 (chuyến Hogsmeade cuối học kỳ 1 & tiết lộ bí mật tại Ba Cây Chổi)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Giữa 11/1993: Lupin đi dạy trở lại, hủy bài luận Người sói của Snape và hứa dạy Harry cách chống Giám ngục sau kỳ nghỉ Giáng sinh."
  - "1993-12-18 (Thứ Bảy): Fred và George tặng Harry Tấm bản đồ đạo tặc (trộm từ ngăn kéo Filch từ năm nhất); hé lộ 4 biệt danh (Moony, Wormtail, Padfoot, Prongs) & 7 lối mật."
  - "1993-12-18 chiều: Harry niệm Dissendium qua tượng Phù thủy Một mắt chui hầm tới Honeydukes; uống Bia bơ tại Ba Cây Chổi."
  - "1993-12-18 chiều muộn: Trốn dưới gầm bàn Ba Cây Chổi, Harry nghe Fudge, McGonagall, Flitwick, Hagrid và bà Rosmerta kể về Bùa Trung tín (Fidelius), cha đỡ đầu Sirius Black và ngón tay duy nhất của Peter Pettigrew."
  - "Khóa thông tin: Toàn bộ giới chức (kể cả McGonagall, Hagrid, Fudge) đều tin sai rằng Sirius là Người giữ bí mật đã phản bội nhà Potter; Harry chưa biết tác giả bản đồ chính là cha mình và nhóm bạn."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Lupin hủy bài tập và lời hứa dạy chống Giám ngục (giữa 11/1993) | Khi Lupin hồi phục đi dạy trở lại, thầy lập tức miễn cho cả lớp không phải làm hai cuộn giấy da về Người sói mà Snape giao. Trước câu hỏi lo lắng của Harry về lý do mình bị ảnh hưởng nặng nhất bởi Giám ngục, Lupin trấn an đó không phải sự yếu đuối mà vì cậu mang quá nhiều nỗi kinh hoàng trong quá khứ (tiết lộ rằng Giám ngục buộc nạn nhân sống lại ký ức tồi tệ nhất đời — giúp Harry hiểu giọng hét kia chính là cha mẹ mình đêm 31/10/1981!). Lupin hứa sẽ bắt đầu huấn luyện riêng cách đẩy lùi Giám ngục ngay học kỳ sau. | Lupin: horrors in your past, not weak, after Christmas; đồng cảm sâu sắc nhưng chừng mực sư phạm. Harry: parents' last moments, bitter clarity; đối diện sự thật đau đớn về đêm Halloween 1981. | Ký ức kinh hoàng nhất; lời hứa huấn luyện; hủy bài luận Người sói. | Đóng vai trò giải tỏa mặc cảm tự ti lớn nhất của Harry kể từ Ch.05, đồng thời xác nhận lần đầu tiếng thét trong sương chính là giây phút cuối đời của James và Lily Potter. |
| 2. Quà Giáng sinh sớm: Tấm bản đồ đạo tặc và 7 lối mật (18/12, sáng) | Vào ngày đi làng Hogsmeade thứ hai trước Giáng sinh, thấy Harry buồn bã phải ở lại lâu đài, Fred và George kéo cậu vào lớp học trống trao món bảo vật hai anh đã chôm từ ngăn kéo "Tịch thu và Cực kỳ Nguy hiểm" trong phòng Filch từ năm nhất: Tấm bản đồ đạo tặc (The Marauder's Map). Cặp song sinh chỉ câu chú mở bản đồ (khẳng định nghiêm trang ý định quậy phá), câu chú xóa sạch (tuyên bố trò quậy xong xuôi), giới thiệu bốn biệt danh tác giả (Moony, Wormtail, Padfoot, Prongs) và sơ đồ 7 lối mật ra khỏi trường — trong đó lối duy nhất vừa an toàn vừa chưa bị Filch biết là bức tượng Phù thủy Một mắt tầng ba nối thẳng tầng hầm tiệm Honeydukes qua câu chú Dissendium. | Fred/George: solemn swear, mischief managed, owe them so much, Filch's drawer; hào phóng truyền lại "di sản phá luật" cho thế hệ đàn em. Bản đồ (chữ hiện): Messieurs Moony, Wormtail, Padfoot, and Prongs; giọng trang trọng pha trào phúng học đường. | Tấm bản đồ đạo tặc (The Marauder's Map); bốn quý ông (Mơ Mộng Ngớ Ngẩn / Đuôi Trùn / Chân Nhồi Bông / Gạc Nai); tượng Phù thủy Một mắt (One-Eyed Witch); câu chú Dissendium; bảy lối mật. | Một trong những đạo cụ kỳ diệu nổi tiếng nhất toàn bộ văn học hiện đại (ghi chú hài hước của cặp song sinh: hai anh đã thuộc lòng cả bản đồ nên truyền lại cho người cần hơn!). Chi tiết tinh tế mà độc giả chỉ nhận ra sau Ch.18: cặp song sinh thực chất vừa vô tình trao lại cho Harry chính sản phẩm thời đi học của cha cậu cùng ba người bạn thân! |
| 3. Lối hầm Honeydukes và bầu không khí Ba Cây Chổi (18/12, trưa–chiều) | Harry gõ đũa vào bướu lưng tượng Phù thủy Một mắt niệm Dissendium, trượt xuống lối đất hẹp dài gần một tiếng đồng hồ rồi đẩy cửa sập trồi lên ngay giữa tầng hầm ngập kẹo của tiệm Honeydukes. Hội ngộ Ron và Hermione (Hermione vừa sốc vừa lo lắng cho sự an toàn của Harry nhưng đành giữ im lặng), cả ba dạo phố tuyết trắng ngắm tiệm Zonko's, Bưu điện Cú và căn nhà ma ám Lều Hét rồi bước vào quán Ba Cây Chổi (Three Broomsticks) ấm áp của bà chủ duyên dáng Madam Rosmerta thưởng thức cốc Bia bơ (Butterbeer) nóng sủi bọt. | Hermione: irresponsible, Sirius Black, whispering worry; giằng co giữa nỗi sợ cho bạn và niềm vui tụ họp. Rosmerta: Butterbeer, charming bustle; hoạt bát duyên dáng kiểu chủ quán làng Anh. | Đường hầm đất tối; tiệm kẹo Honeydukes; Bia bơ nóng (Butterbeer); quán Ba Cây Chổi (Three Broomsticks); bà Rosmerta. | Lần đầu tiên độc giả được trải nghiệm trọn vẹn đời sống làng phù thủy thuần túy duy nhất nước Anh (không có bóng dáng Muggle). T4 giữ khung cảnh tuyết đẹp mắt nhưng cho Harry khoác sẵn Áo khoác Tàng hình ngay khi lẻn ra làng (trong sách gốc T1 Harry hoàn toàn KHÔNG đem theo Áo tàng hình trong chuyến đột nhập này!). |
| 4. Dưới gầm bàn quán rượu: Bùa Trung tín và sự thật về cha đỡ đầu (18/12, chiều muộn) | Đột nhiên cánh cửa quán mở đón Bộ trưởng Fudge, McGonagall, Flitwick và Hagrid cùng bước vào bàn chuyện kín với bà Rosmerta (Ron và Hermione vội đẩy Harry chui tọt xuống gầm bàn có cây thông Giáng sinh lớn che chắn). Cuộc trò chuyện phơi bày trọn vẹn bi kịch 12 năm trước theo góc nhìn giới chức: (1) Sirius Black từng là bạn thân nhất không rời của James Potter thời đi học, làm phù rể đám cưới và là cha đỡ đầu của Harry; (2) Giải thích Bùa Trung tín (Fidelius Charm — giấu bí mật trong tâm hồn duy nhất một Người giữ bí mật / Secret-Keeper); (3) Tất cả đều tin chắc Sirius là Người giữ bí mật đã phản bội nhà Potter cho Voldemort; (4) Chưa đầy một ngày sau, người bạn yếu đuối Peter Pettigrew đuổi theo đối chất thì bị Sirius cho nổ tung con phố giết 12 Muggle và tan xác Pettigrew — chỉ sót lại duy nhất một ngón tay gửi về cho mẹ kèm Huân chương Merlin Đệ nhất đẳng truy tặng! | Fudge: Fidelius Charm, Secret-Keeper, largest bit left was a finger, Order of Merlin; giọng trầm trọng pha vẻ rùng mình. McGonagall: inseparable, best man, godfather, poor little Peter; chua xót kỷ niệm thầy trò cũ. Hagrid: lent me his motorbike, sobbing guilt; đau đớn tự trách mình đã tin lầm người. | Bùa Trung tín (Fidelius Charm); Người giữ bí mật (Secret-Keeper); cha đỡ đầu (Godfather); phù rể; một ngón tay duy nhất; Huân chương Merlin Đệ nhất đẳng. | Cú lật thông tin ngoạn mục nhất nửa đầu Q3 (nhưng đồng thời cũng là một lớp ngụy trang kép siêu hạng!): mọi chi tiết đều đúng 90 phần trăm trừ đúng một sự tráo đổi cuối cùng (đổi Secret-Keeper sang Pettigrew ở phút chót!). Cũng nhấn mạnh khác biệt T1 vs T4: phim 2004 đưa Harry mặc Áo tàng hình lên phòng kín tầng trên nghe lén riêng Fudge–McGonagall–Rosmerta (cắt bỏ sạch Hagrid và Flitwick trong quán, cắt gần hết cơ chế Bùa Trung tín, rồi để Harry lao ra tuyết khóc nức nở đòi giết Black!). |
| 5. Cơn giận dữ thay thế nỗi sợ hãi (18/12, tối) | Chui ngược đường hầm trở về lâu đài trong bóng tối, toàn bộ nỗi sợ hãi của Harry trước Sirius Black bỗng hóa thành cơn căm hận sôi sục muốn đối mặt kẻ đã bán đứng cha mẹ mình — cậu lập tức hiểu vì sao Arthur Weasley lại bắt mình thề không bao giờ tự đi tìm Black. | Harry (nội tâm): betrayed them, wants to find him, cold fury; sự chuyển dịch hoàn toàn tâm thế từ nạn nhân trốn chạy sang kẻ tìm công lý (bị dẫn sai hướng). | Cơn phẫn nộ lạnh; lời thề với chú Arthur; kẻ phản bội. | Bước ngoặt tâm lý cốt yếu nhất đối với Harry năm 13 tuổi: biến cuộc săn lùng đơn chiều (kẻ sát nhân truy đuổi cậu bé) thành cuộc va chạm song chiều mà cậu bé chủ động đối đầu ở Ch.17 — làm tăng sức nặng kịch tính gấp bội khi sự thật vỡ òa. |

---

<a id="s12"></a>
<!-- ==================== [12] SOURCE: 07_timeline_arcs/b3_poa/ch11.md ==================== -->
---
shard_id: "b3_poa_ch11"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH11

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch11"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 11
title_en: "The Firebolt"
title_vi_lylan: "Tia Chớp"
date_window: "1993-12-19 (nghỉ đông & trát triệu tập Buckbeak) -> 1993-12-25 (Lễ Giáng sinh: nhận Tia Chớp, tiệc 13 người, bị tịch thu chổi)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1993-12-19: Kết thúc học kỳ 1; Hagrid nhận giấy triệu tập Buckbeak ra trước Ủy ban Bài trừ Sinh vật Nguy hiểm (gây áp lực từ Lucius Malfoy)."
  - "1993-12-25 sáng: Harry nhận cây chổi Tia Chớp (Firebolt) nặc danh không kèm thiệp; Crookshanks lại tấn công Scabbers."
  - "1993-12-25 trưa: Tiệc Giáng sinh bàn chung 12 người (nhưng thực chất là 13 vì có Peter Pettigrew/Scabbers trong túi Ron!); Trelawney nêu điều kiêng 13 người ngồi ăn."
  - "1993-12-25 chiều: Hermione báo McGonagall tịch thu Firebolt kiểm tra bùa hắc ám; Harry và Ron giận dữ tuyệt giao với Hermione."
  - "Khóa thông tin: Hermione đoán đúng 100 phần trăm người tặng là Sirius Black nhưng hiểu sai hoàn toàn mục đích (tưởng gửi để ám sát thay vì làm quà cha đỡ đầu!)."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Nỗi căm thù âm ỉ và trát triệu tập Buckbeak (19–24/12) | Sau cú sốc tại quán Ba Cây Chổi, Harry chìm trong giấc mơ lặp lại đêm Halloween 1981 và nỗi hận Sirius Black (Ron phải kéo bạn ra khỏi cơn ám ảnh bằng gợi ý thăm Hagrid). Học sinh phần lớn về nghỉ lễ, riêng bộ ba ở lại trường. Xuống chòi, họ thấy Hagrid suy sụp khóc ướt cả tạp dề vì vừa nhận trát triệu tập của Ủy ban Bài trừ Sinh vật Nguy hiểm xử vụ Buckbeak (Lucius Malfoy đứng sau gây sức ép hội đồng!). Bộ ba lập tức nhận lời lên thư viện tra án lệ pháp lý bào chữa (dù các bản án cũ gần như đều xử bất lợi cho sinh vật). | Hagrid: Committee for the Disposal, Lucius Malfoy's pocket, blubbering; bất lực trước quyền lực chính trị quý tộc. Hermione: precedents, appeal, library; phản xạ giải quyết khủng hoảng bằng tra cứu pháp luật. | Ủy ban Bài trừ Sinh vật Nguy hiểm (Committee for the Disposal of Dangerous Creatures); án lệ bào chữa (precedents); trát triệu tập. | Lưu ý học thuật nhỏ về lịch biểu từ HP Lexicon: lá thư trong Ch.11 ghi ngày điều trần của Buckbeak vào tháng 4 (20/04), song tới Ch.14 phiên điều trần thực tế lại diễn ra sớm hơn vào tháng 2 — một sai lệch ngày tháng nhỏ nổi tiếng của J.K. Rowling khi viết dài kỳ. Đồng thời khởi động tuyến pháp lý phụ giúp tôn rõ sự tận tụy của Hermione dù cô đang chịu quá tải học tập. |
| 2. Sáng Giáng sinh: gói quà Tia Chớp không tên và xung đột mèo – chuột (25/12, sáng) | Sáng 25/12, bên cạnh các món quà quen thuộc (áo len đỏ tươi đan tay của bà Molly, bánh nhân thịt băm, kẹo ngọt), Harry thấy một bọc dài, mảnh, hoàn toàn không có thiệp ký tên. Bóc lớp giấy ra là cây chổi đua đắt giá tối tân nhất thế giới: Tia Chớp (Firebolt) với cán tần bì bóng loáng và số đăng ký vàng. Ron phấn khích gào lên nhắc tới Malfoy, đoán người tặng là Dumbledore hoặc Lupin (nhưng Harry lập tức loại trừ vì tài chính của Lupin và thói quen của Dumbledore). Hermione bước vào bế theo Crookshanks khiến con mèo lao thẳng vồ Scabbers; cô vừa can mèo vừa lạnh giọng bày tỏ nghi ngờ sâu sắc về một món quà quá đắt lại giấu tên người gửi. | Ron: Firebolt, Malfoy's face, Dumbledore/Lupin; bùng nổ hưng phấn thiếu đề phòng. Hermione: anonymous, suspicious, enormously expensive; giữ đầu lạnh cảnh giác giữa không khí lễ hội. | Cây chổi Tia Chớp (Firebolt); cán gỗ tần bì (ash); không thiệp ký tên; số đăng ký vàng. | Phơi bày hai cực phản ứng kinh điển giữa tuổi thiếu niên đam mê (Harry và Ron bị sức hấp dẫn vật chất làm mờ lý trí) với tư duy phòng vệ thực chứng (Hermione đặt an toàn tính mạng lên trước tình cảm cá nhân). Chi tiết Crookshanks tiếp tục rình vồ Scabbers giữa phòng ngủ tiếp tục đẩy căng thẳng Ron – Hermione tiến sát ngưỡng bùng nổ. |
| 3. Bữa tiệc Giáng sinh 13 người và lời kiêng của Trelawney (25/12, trưa) | Do số người ở lại trường quá ít, tất cả thầy trò (Dumbledore, McGonagall, Snape, Sprout, Flitwick, Filch, bộ ba, hai học sinh khóa khác...) ngồi chung một bàn tiệc lớn gồm 12 người. Giáo sư Sybill Trelawney hiếm hoi bước từ Tháp Bắc xuống nhưng hoảng hốt đứng chôn chân từ chối ngồi vào bàn vì nỗi kiêng kỵ cổ truyền: khi mười ba người cùng dùng bữa, người đứng dậy đầu tiên sẽ là người chết trước. McGonagall gắt gỏng chế nhạo sự mê tín; Dumbledore nhã nhặn đứng lên mời ghế khiến bà mới chịu ngồi xuống (bữa ăn kéo dài hai tiếng trước khi Harry và Ron đứng dậy cùng lúc). | Trelawney: thirteen dine, first to rise, shrieked; kịch tính hóa điềm xui quen thuộc. McGonagall: risk it, exasperated; thực tế sắc lẻm. Dumbledore: polite deference, crackers; giữ hòa khí bằng phong thái quý ông. | Mười ba người cùng ăn; người đứng dậy đầu tiên; pháo nổ phù thủy; bàn tiệc chung. | Một trong những cú cài điềm báo tinh vi bậc nhất toàn bộ bảy tập truyện mà giới nghiên cứu HP thường xuyên phân tích: ngay tại thời điểm Trelawney bước tới, thực chất đã có sẵn ĐÚNG 13 người ngồi tại bàn (vì trong túi áo Ron có Peter Pettigrew dưới dạng chuột Scabbers!) — và người đầu tiên đứng dậy khỏi ghế chính là Albus Dumbledore (người quả thực qua đời đầu tiên trong số những người ngồi bàn hôm đó ở Q6 Ch.27!). |
| 4. Cuộc tịch thu chổi và rạn nứt Bộ Ba (25/12, chiều) | Vừa quay lại phòng sinh hoạt chung Gryffindor chưa kịp bay thử, Harry và Ron chết lặng khi thấy giáo sư McGonagall theo chân Hermione bước vào. Trước sự phẫn nộ của hai cậu bạn, Hermione thẳng thắn xác nhận mình đã trình báo vì tin chắc cây chổi nặc danh rất có thể do Sirius Black gửi tới kèm bùa hắc ám hòng hãm hại Harry. McGonagall đồng tình tuyệt đối với lập luận an ninh này, lập tức tịch thu cây Tia Chớp để cùng giáo sư Flitwick và bà Hooch tháo kiểm tra từng bộ phận. Hậu quả ngay tức khắc: Harry và Ron nổi giận cắt đứt nói chuyện với Hermione. | Hermione: Sirius Black, jinxed, for your own good; cương quyết chấp nhận bị bạn thân ghét để giữ an toàn. McGonagall: strip it down, Madame Hooch and Flitwick; nghiêm khắc dứt khoát không thỏa hiệp. Ron: mental, ruined it; bùng nổ cơn giận thay bạn. | Tịch thu chổi; tháo rời kiểm tra (strip it down); bùa hắc ám tiềm ẩn; chiến tranh lạnh. | Cú mỉa mai trinh thám sắc sảo: suy luận của Hermione chính xác tuyệt đối về danh tính người gửi (Sirius Black thực sự đã rút vàng từ hầm Gringotts dưới tên Harry nhờ Crookshanks gửi đơn đặt hàng!), chỉ sai duy nhất ở động cơ vì toàn thế giới phù thủy đều đang tin Sirius là kẻ sát nhân! Bản điện ảnh T4 cắt sạch toàn bộ Ch.11 (không có tiệc 13 người, không có vụ tịch thu chổi lẫn cuộc chiến tranh lạnh kéo dài nhiều tuần — đẩy cảnh nhận Firebolt xuống tận phút kết phim). |

```yaml
b3_ch11_forensics:
  dates: "1993-12-19 (trát Buckbeak) -> 1993-12-25 (nhận và bị tịch thu Firebolt)"
  hidden_irony_13_at_table: "Tính cả Scabbers (Peter Pettigrew) trong túi Ron, đã có 13 người khi Dumbledore đứng dậy đón Trelawney — ứng nghiệm ở Q6 Ch.27!"
  timeline_quirk: "Thư Ch.11 ghi xử Buckbeak tháng 4, nhưng Ch.14 diễn ra tháng 2 (sai lệch lịch nhỏ của nguyên tác)."
  key_lylan_terms: ["Tia Chớp", "Ủy ban Bài trừ Sinh vật Nguy hiểm", "Án lệ bào chữa", "Mười ba người cùng ăn"]
  t4_divergence: "Cắt hoàn toàn toàn bộ sự kiện Ch.11 ở giữa truyện; dời món quà Firebolt sang làm cảnh kết phim."
```

---

<a id="s13"></a>
<!-- ==================== [13] SOURCE: 07_timeline_arcs/b3_poa/ch12.md ==================== -->
---
shard_id: "b3_poa_ch12"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH12

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`
```yaml
shard_id: "b3_poa_ch12"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 12
title_en: "The Patronus"
title_vi_lylan: "Thần Hộ mệnh"
date_window: "1993-12-26 -> Thứ Năm 1994-01-06 (buổi học Thần Hộ mệnh #1) -> đầu 02/1994 (nhận lại Tia Chớp & Scabbers mất tích)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Cuối 12/1993 – đầu 01/1994: Harry và Ron tuyệt giao với Hermione; Oliver Wood cố đòi lại Tia Chớp nhưng bị McGonagall quát thẳng mặt."
  - "1994-01-06 (Thứ Năm, 20:00): Buổi huấn luyện Expecto Patronum đầu tiên của Lupin dùng Ông Kẹ (hóa Giám ngục) trong phòng Lịch sử Pháp thuật."
  - "Giữa 01/1994: Slytherin thắng sát nút Ravenclaw (tạo cơ hội Cúp Quidditch cho Gryffindor); Lupin kể sự khủng khiếp của Nụ hôn Giám ngục (Dementor's Kiss)."
  - "Đầu 02/1994: McGonagall trả lại cây chổi Tia Chớp nguyên vẹn -> Harry & Ron làm hòa với Hermione -> ngay tối đó Ron phát hiện ga giường dính máu cùng lông mèo Crookshanks và Scabbers mất tích."
  - "Khóa thông tin: Ron và độc giả tin Crookshanks đã ăn thịt Scabbers; thực tế Peter Pettigrew tự tạo vết máu giả chết để chạy trốn xuống chòi Hagrid!"
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Chiến tranh lạnh và màn đòi chổi của Oliver Wood (cuối 12/1993 – đầu 01/1994) | Kỳ nghỉ trôi qua nặng nề khi Harry và Ron không nói chuyện với Hermione (cô lủi thủi một mình giữa chồng sách thư viện, vừa gánh lịch học dày đặc vừa bào chữa cho Buckbeak). Đầu học kỳ mới, đội trưởng Oliver Wood tuyệt vọng khi nghe tin Tia Chớp bị tháo kiểm tra liền xông tới văn phòng McGonagall xin lại chổi (thậm chí buột miệng nói không màng chổi hất ngã Harry miễn là cậu bắt kịp Snitch trước!), khiến McGonagall nổi giận quát thẳng rằng mạng sống học sinh quan trọng hơn Cúp Quidditch. | Wood: don't care if it throws him off, catch the Snitch first; đạt đỉnh điểm hài hước cho chứng ám ảnh thể thao. McGonagall: honestly Wood, safety first; nghiêm khắc cắt ngang cơn cuồng thắng thua. | Tháo tung kiểm tra; ám ảnh Cúp Quidditch; mạng sống học sinh; chiến tranh lạnh. | Cho thấy mức độ gắn kết và xung đột tự nhiên rất đời thường ở tuổi 13–14: Harry thầm hiểu Hermione chỉ muốn tốt cho mình nhưng vẫn bướng bỉnh đứng về phía Ron vì sự mất mát cây chổi quá lớn. Cảnh Wood nài nỉ McGonagall bị T4 cắt bỏ hoàn toàn. |
| 2. Buổi học Thần Hộ mệnh đầu tiên: cơ chế Expecto Patronum (06/01, 20:00) | Tối Thứ Năm đầu tiên của học kỳ mới, Harry tới phòng học Lịch sử Pháp thuật trống gặp giáo sư Lupin cùng chiếc rương gỗ nhốt một con Ông Kẹ mới (được chọn làm hình nộm tập luyện vì hễ gặp Harry nó sẽ hóa thành Giám ngục!). Lupin giảng cặn kẽ bản chất Bùa Thần Hộ mệnh (Expecto Patronum): đây là ma thuật phòng vệ cực cao cấp, tạo ra một nguồn năng lượng tích cực thuần khiết (hy vọng, hạnh phúc, khát khao sống sót) làm lá chắn mà Giám ngục không thể làm tổn thương vì nó không biết tuyệt vọng. Yêu cầu cốt lõi là tập trung toàn lực vào một ký ức hạnh phúc mạnh mẽ nhất. | Lupin: positive force, hope, happiness, Expecto Patronum, advanced magic; truyền đạt sư phạm rõ ràng, khích lệ nhưng không giấu độ khó thực tế. | Thần Hộ mệnh (Patronus); câu chú Expecto Patronum; nguồn năng lượng tích cực; Ông Kẹ thế thân. | Thiết lập một trong những hệ thống phép thuật mang tính biểu tượng và giàu ẩn dụ tâm lý nhất toàn bộ văn học kỳ ảo: nếu Giám ngục đại diện cho trầm cảm, thì Thần Hộ mệnh là cơ chế trị liệu nhận thức (huy động ký ức tích cực chủ động để đẩy lùi bóng tối). Bản T4 dời địa điểm học sang ngay văn phòng Lupin thay vì phòng học Lịch sử Pháp thuật. |
| 3. Thất bại đầu tiên, tiếng nói cha mẹ và màn sương bạc (06/01 -> cuối 01/1994) | Hai lần thử đầu tiên với ký ức đi chổi bay hay thắng Cúp Nhà đều không đủ mạnh: Harry ngã gục xuống sàn, nghe rõ từng tiếng cha (James) hét vợ bồng con chạy trốn, tiếng mẹ (Lily) van xin Voldemort và giọng lạnh buốt tàn nhẫn ngay trước khi lời nguyền nổ ra. Harry thậm chí thoáng dằn vặt xấu hổ vì một phần nhỏ trong cậu muốn nghe tiếp để được nghe giọng cha mẹ mình! Ở lần thử thứ ba bằng ký ức ngày biết mình là phù thủy rời nhà Dursley, Harry lần đầu phóng ra được một làn sương trắng bạc mơ hồ (Thần Hộ mệnh chưa thành hình thú) chặn đứng Ông Kẹ. Các tối Thứ Năm sau đó (một tuần sau khi Slytherin thắng sát nút Ravenclaw), Lupin tiếp tục bồi dưỡng và kể sự tàn khốc của Nụ hôn Giám ngục (Dementor's Kiss — hút sạch linh hồn chỉ chừa lại thân xác sống thực vật tệ hơn cả cái chết). | Harry: heard my dad, terrible desire to hear them again; xung đột tâm lý cực kỳ nhân văn giữa nỗi sợ và nỗi khát khao tình thân. Lupin: Dementor's Kiss, worse than death, soul sucked out; trầm giọng nghiêm trọng khác hẳn vẻ nhẹ nhàng thường ngày. | Làn sương trắng bạc (non-corporeal Patronus); Nụ hôn Giám ngục (Dementor's Kiss); sống không linh hồn; ký ức hạnh phúc nhất. | Chi tiết tâm lý đắt giá bậc nhất Q3 bị T4 bỏ qua: khao khát đau đớn muốn nghe lại giọng nói của cha mẹ dù phải trả giá bằng cơn ngất xỉu lạnh buốt cho thấy vết thương mồ côi sâu sắc của Harry (nối thẳng với Tấm gương Ảo ảnh ở Q1 Ch.12!). Lời mô tả về Nụ hôn Giám ngục đặt mức rủi ro tối thượng cho màn cao trào bên bờ Hồ Đen (Ch.20) và số phận của Barty Crouch Jr. ở Q4! |
| 4. Trả lại Tia Chớp và hòa giải chớp nhoáng (đầu 02/1994) | Sau nhiều tuần kiểm tra tỉ mỉ không phát hiện dấu vết bùa hắc ám nào, McGonagall đích thân trao trả cây Tia Chớp nguyên vẹn cho Harry ngay trước trận gặp Ravenclaw (Wood suýt khóc vì sung sướng). Cơn giận tan biến hoàn toàn, Harry chủ động cùng Ron tiến lại làm hòa với Hermione trong phòng sinh hoạt chung (cô vừa mệt lả ngủ gục giữa đống bài tập Số học, Cổ ngữ và hồ sơ bào chữa Buckbeak). | McGonagall: nothing wrong with it, win the Cup; hiếm hoi thoáng nét kỳ vọng thể thao của Chủ nhiệm Gryffindor. Hermione: exhausted relief, buried in books; kiệt sức nhưng vui mừng khi có lại bạn bè. | Sạch bùa hắc ám; làm hòa; lịch học kiệt sức (Time-Turner ẩn). | Nhịp cảm xúc "thở phào giả" rất đặc trưng của Rowling: chỉ cho độc giả và nhân vật hưởng đúng vài phút hòa bình ấm áp trước khi giáng cú đấm xung đột mới nặng nề hơn ngay ở phân đoạn kết chương! |
| 5. Tấm ga giường dính máu và Scabbers mất tích (đầu 02/1994, tối) | Vừa hòa giải chưa kịp dứt lời, Ron chạy lên phòng ngủ nam kiểm tra thuốc bổ chuột rồi hét thất thanh lao xuống phòng sinh hoạt chung: trên tay cậu là tấm ga trải giường vấy mấy giọt máu tươi cùng vài sợi lông mèo màu vàng gừng đặc trưng của Crookshanks, còn con chuột Scabbers đã biến mất không dấu vết! Ron tức giận buộc tội Crookshanks đã ăn thịt người bạn thú cưng 12 năm của mình; Hermione kiên quyết phủ nhận không có chứng cứ thuyết phục — đẩy mối quan hệ giữa Ron và Hermione vào cuộc đổ vỡ nặng nề nhất từ trước tới nay. | Ron: blood, ginger cat hairs, eaten him; đau lòng xen phẫn nộ bộc trực. Hermione: no proof, defensive; bảo vệ thú cưng một cách cố chấp làm tổn thương bạn. | Ga trải giường dính máu; lông mèo vàng gừng; Scabbers mất tích; đổ vỡ mới. | Màn kịch giả chết hoàn hảo của Peter Pettigrew: nhận thấy Crookshanks cấu kết với Sirius Black tiến quá sát, Pettigrew tự rạch tạo vết máu trên ga giường (cố ý tận dụng sự hiện diện của Crookshanks!) rồi lẻn xuống trốn trong chòi Hagrid (nơi Hermione tìm ra hắn ở Ch.16!). Bản T4 cắt hoàn toàn cảnh ga giường dính máu và vụ mất tích Scabbers ở giữa truyện, khiến mâu thuẫn Ron – Hermione trở nên nhẹ và mờ nhạt hơn nhiều so với sách gốc. |

---

<a id="s14"></a>
<!-- ==================== [14] SOURCE: 07_timeline_arcs/b3_poa/ch13.md ==================== -->
---
shard_id: "b3_poa_ch13"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH13

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch13"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 13
title_en: "Gryffindor versus Ravenclaw"
title_vi_lylan: "Gryffindor đấu với Ravenclaw"
date_window: "Đầu 02/1994 -> Thứ Bảy ~1994-02-05 (trận gặp Ravenclaw & đêm Sirius đột nhập phòng ngủ nam)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Trước trận (~04/02/1994): Tập luyện công khai trên Tia Chớp (0–150 dặm/giờ trong 10 giây); giới thiệu Cho Chang (Tầm thủ Ravenclaw, chổi Comet Two Sixty)."
  - "1994-02-05 (Thứ Bảy): Trận Gryffindor gặp Ravenclaw — Gryffindor dẫn 80–30 trước khi Harry bắt Snitch thắng chung cuộc 230–30; lần đầu tiên Harry tạo ra Thần Hộ mệnh hữu hình (chưa nhìn rõ hình con hươu!) hất ngã Malfoy, Crabbe, Goyle và Flint giả Giám ngục; Slytherin bị trừ 50 điểm."
  - "Đêm 1994-02-05 rạng sáng 06/02: Sirius Black cầm dao rạch màn giường Ron sau khi đọc đúng danh sách mật khẩu cả tuần mà Neville làm rơi (thực chất do Crookshanks trộm đưa cho Sirius!)."
  - "Khóa thông tin: Cả trường tin Sirius định giết Harry nhưng nhầm giường Ron (thực chất Sirius nhằm thẳng vào con chuột Scabbers/Peter Pettigrew!)."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Tập bay trên Tia Chớp và sự cô lập của Hermione (~04/02) | Căng thẳng Ron – Hermione tiếp diễn sau vụ mất tích của Scabbers; Harry đứng giữa khó xử dù nghiêng về bạn cùng phòng. Buổi tập Quidditch cuối trên cây Tia Chớp thu hút sự trầm trồ của cả bà Hooch (khen thông số tăng tốc 0–150 dặm/giờ trong 10 giây và sự cân bằng chuẩn xác) lẫn các nhà khác; Oliver Wood gắt đuổi nhóm Malfoy đang đứng rình. Bữa sáng ngày thi đấu, cả Đại Sảnh Đường dõi theo bàn Gryffindor, duy nhất Hermione ngồi riêng vùi đầu đọc cuốn *Home Life and Social Habits of British Muggles*. | Madam Hooch: balance, acceleration, beauty; chuyên môn phấn khích hiếm thấy. Wood: spying, clear off; cảnh giác cực độ trước ngày ra quân. | Tăng tốc 0–150 dặm/giờ; cân bằng hoàn hảo; *Đời sống gia đình và thói quen xã hội của Muggle Anh*. | Cân bằng tâm lý cho Hermione: chi tiết cô ngồi riêng đọc sách Muggle giữa đám đông ồn ào phản ánh sự cô đơn nặng nề khi cùng lúc gánh gồng bí mật Xoay Thời gian, hồ sơ Buckbeak và sự lạnh nhạt từ hai người bạn duy nhất. |
| 2. Lần đầu gặp Cho Chang trên sân Quidditch (05/02, sáng) | Bước ra sân trong thời tiết quang đãng có gió nhẹ, đội Gryffindor chạm trán Ravenclaw với Tầm thủ nữ duy nhất trong đội: Cho Chang (xinh xắn, thấp hơn Harry nửa cái đầu, bay trên cây Comet Two Sixty). Vừa chạm ánh mắt Cho mỉm cười, Harry lập tức thấy bụng cồn cào khác lạ; trong trận đấu Cho bay bám đuổi thông minh hơn dự tính buộc Wood phải hét nhắc Harry ngừng cư xử như quý ông và hất đối thủ khỏi chổi nếu cần. | Wood: stop being a gentleman, knock her off; thô ráp thực dụng bất chấp lãng mạn tuổi mới lớn. Cho Chang: smiling, shadowing; bình tĩnh, kỹ thuật đeo bám tốt. | Cho Chang; chổi Comet Two Sixty; đừng làm quý ông (stop being a gentleman); bụng cồn cào lạ. | Đánh dấu rung động tình cảm đầu đời của Harry ở tuổi 13 (mở đầu tuyến tình cảm kéo dài suốt Q4 và Q5!). Sự đối lập giữa phản ứng bẽn lẽn của Harry và lời thúc giục quyết liệt của Wood tạo điểm hài duyên dáng. |
| 3. Màn giả Giám ngục và Thần Hộ mệnh hữu hình đầu tiên (05/02) | Gryffindor vượt lên dẫn 80–30; đúng lúc Harry tăng tốc trên Tia Chớp bám sát Snitch, ba bóng áo choàng đen cao lêu nghêu bất ngờ tiến vào mép sân trông hệt Giám ngục Azkaban. Không chút do dự, Harry rút đũa hô vang Expecto Patronum: một thực thể trắng bạc chói lòa (lần đầu tiên có hình khối thực sự, dù Harry bay quá nhanh không nhìn rõ hình dáng con hươu!) phóng vọt ra hất ngã lăn quay bốn tên giả dạng — Draco Malfoy đứng trên vai Goyle, kèm Crabbe và Marcus Flint hai bên! Harry lập tức bắt gọn Snitch giúp Gryffindor thắng đậm 230–30. McGonagall nổi cơn thịnh nộ hiếm có, trừ thẳng 50 điểm Slytherin và phạt cấm túc cả bốn tên vì trò hèn hạ. | Harry: Expecto Patronum, instant instinct; phản xạ hoàn thiện vượt ngoài phòng tập. McGonagall: cowardly, pathetic, fifty points from Slytherin; giận dữ thực sự vì đánh vào điểm yếu sang chấn của học trò. Lupin: some Patronus; nhẹ nhàng khen ngợi đầy tự hào. | Thực thể trắng bạc (corporeal Patronus — chưa nhận rõ hình hươu); giả dạng Giám ngục; tỷ số 230–30; trừ 50 điểm Slytherin; trò hèn hạ. | Cột mốc bước ngoặt kép: (1) chứng minh khả năng tạo Thần Hộ mệnh hữu hình vượt xa tuổi 13 ngay khi không bị áp lực từ Giám ngục thật; (2) trò phá hoại phản tác dụng của nhóm Malfoy giúp đẩy Gryffindor tiến sát Cúp Quidditch (chuẩn bị cho trận chung kết Ch.15). |
| 4. Đêm tiệc ăn mừng và vết rạch màn giường Ron (đêm 05 -> rạng sáng 06/02) | Phòng sinh hoạt chung bùng nổ tiệc chiến thắng với Bia bơ và bánh kẹo Honeydukes do Fred và George lén lấy từ lối mật (Hermione vẫn bị Ron phớt lờ khi cố chúc mừng). Khoảng 02:00 rạng sáng, tiếng hét xé màn đêm của Ron đánh thức cả phòng ngủ nam: cậu bàng hoàng kể vừa tỉnh dậy thấy Sirius Black tóc rối mặt như sọ người đứng ngay cạnh giường cầm dao lớn rạch nát màn nhung rồi bỏ chạy khi Ron kêu cứu! McGonagall chạy tới chất vấn Hiệp sĩ Cadogan: ông hiệp sĩ thú nhận đã cho người đàn ông lạ vào vì ông ta đọc vanh vách cả danh sách mật khẩu trong tuần mà Neville Longbottom lỡ ghi ra giấy rồi đánh rơi! | Ron: knife, slashed my curtains, standing over me; kinh hoàng thật sự sau cú sốc sinh tử. Sir Cadogan: had the passwords for the whole week, defiant; giữ nguyên thái độ hào sảng ngay cả khi làm hỏng an ninh. McGonagall: which abysmally foolish person; phẫn nộ tột cùng trước sự bất cẩn của Neville. | Màn nhung bị rạch nát; con dao lớn; danh sách mật khẩu cả tuần; lệnh cấm đi Hogsmeade của Neville. | Mấu chốt trinh thám cực khéo của Q3: ai cũng nghĩ Sirius định giết Harry nhưng lạc nhầm giường — tới Ch.19 mới vỡ lẽ Sirius đã tới đúng chiếc giường có mục tiêu duy nhất của mình là con chuột Scabbers (nhưng con chuột đã trốn xuống chòi Hagrid từ Ch.12!), và kẻ đánh cắp tờ mật khẩu từ bàn Neville đưa cho Sirius chính là con mèo Crookshanks! Cần ghi rõ bản phim T4 cắt sạch 100 phần trăm toàn bộ Ch.13 (bỏ trận Ravenclaw, đẩy Cho Chang sang tận Q4, bỏ trò giả Giám ngục lẫn màn rạch màn giường Ron!). |

```yaml
b3_ch13_forensics:
  date: "1994-02-05 (Thứ Bảy) -> rạng sáng 1994-02-06"
  quidditch_data: "Gryffindor dẫn 80-30 -> thắng chung cuộc 230-30 trước Ravenclaw (Tầm thủ Cho Chang)."
  key_lylan_terms: ["Tầm thủ Cho Chang", "Giả dạng Giám ngục", "Thần Hộ mệnh hữu hình", "Màn nhung bị rạch", "Danh sách mật khẩu cả tuần"]
  hidden_truth: "Crookshanks trộm tờ giấy mật khẩu của Neville đưa Sirius; Sirius chỉ tìm Scabbers chứ không định hại Harry hay Ron."
  t4_divergence: "Cắt hoàn toàn 100 phần trăm Ch.13 (không trận Ravenclaw, không Cho Chang ở Q3, không Malfoy giả Giám ngục, không vụ rạch màn giường)."
```

---

<a id="s15"></a>
<!-- ==================== [15] SOURCE: 07_timeline_arcs/b3_poa/ch14.md ==================== -->
```yaml
shard_id: "b3_poa_ch14"
scope: "ON_DEMAND"
format: "ACADEMIC_BEAT_TABLE_V2"
chapter: 14
title_en: "Snape's Grudge"
title_vi_lylan: "Mối ác cảm của thầy Snape"
date_window: "Chủ Nhật 1994-02-06 (hậu chấn rạch màn giường) -> Thứ Bảy 1994-02-12/19 (chuyến đi làng Hogsmeade thứ ba)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
translator_vn: "Lý Lan (NXB Trẻ)"
triggers: ["POA14", "B3_CH14", "Snape's Grudge", "Mối ác cảm của thầy Snape", "Security Trolls", "Sir Cadogan sacked", "value yer friend", "Dungbombs", "Frog Spawn Soap", "Hiccough Sweets", "Shrieking Shack mud", "floating head", "Moony Wormtail Padfoot Prongs insult", "magical recording", "Buckbeak loses case"]
timeline_locks:
  - "1994-02-06 (Chủ Nhật): Siết chặt an ninh hậu đột nhập — sa thải Sir Cadogan, phục chức Bà Béo kèm Quỷ gác an ninh (Security Trolls); Neville bị cấm Hogsmeade và tịch thu mật khẩu; Ron nổi tiếng khắp trường; Hagrid mắng Harry & Ron lạnh nhạt với Hermione."
  - "Cuối tuần Hogsmeade tiếp theo: Harry mang Áo khoác Tàng hình + Bản đồ Đạo tặc chui tượng Phù thủy Một mắt (gặp Neville ngoài tượng khi vừa giấu cặp!); ném bùn trêu nhóm Malfoy trước Lều Hét -> trượt mũ lộ cái đầu lơ lửng!"
  - "Trở về tầng 3: Đụng trực diện Snape -> túi đồ Zonko (Bom phân, Xà phòng trứng ếch, Kẹo nấc cụt) & Bản đồ Đạo tặc sỉ nhục Snape qua 4 bút danh Moony/Wormtail/Padfoot/Prongs -> Lupin tới giải vây, thu giữ Bản đồ và mắng Harry."
  - "Khóa thông tin: Trong T1, Harry KHÔNG hề kể cho Lupin chuyện nhìn thấy Peter Pettigrew trên Bản đồ (đó là sáng tạo của phim T4!); cuối chương nhận thư Hagrid báo Buckbeak THUA KIỆN lĩnh án tử hình."
```

| Beat · Mốc & Không gian · Nhân vật | Diễn biến tuần tự chi tiết | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý · Chi tiết · Điềm báo · Đối chiếu T1 / LL / T4 / T5 |
| :--- | :--- | :--- | :--- | :--- |
| Beat 01 · An ninh siết chặt & lời mắng của Hagrid · 06/02 sáng–chiều, Đại Sảnh Đường & chòi Hagrid · Harry, Ron, Hermione, McGonagall, Filch, Flitwick, Hagrid, Neville | 1. Cả trường xôn xao quanh vụ rạch màn giường; Ron tận hưởng sự chú ý hiếm có khi kể đi kể lại chuyện cầm dao của Sirius Black. 2. Hội đồng giáo sư lập tức sa thải Hiệp sĩ Cadogan, đưa Bà Béo quay lại gác cổng với điều kiện bổ sung Quỷ gác an ninh (Security Trolls) đứng canh ngoài hành lang tầng 7; Neville bị cấm đi Hogsmeade và bị phạt không được cấp mật khẩu mới (chờ người mở cửa). 3. Hagrid mời riêng Harry và Ron xuống chòi uống trà và nghiêm giọng quở trách cả hai vì đã xa lánh Hermione suốt nhiều tuần chỉ vì cái chổi và con chuột trong khi cô thường xuyên xuống chòi khóc một mình giữa áp lực ôn thi và vụ bào chữa cho Buckbeak. | Hagrid: broomsticks or rats, crying alone, value yer friend; mộc mạc nhưng công tâm sâu sắc, bênh vực Hermione trước hai cậu bạn ích kỷ. Ron: attention, basking; thích thú thoáng chốc khi thoát khỏi cái bóng lu mờ bên cạnh Harry. | Quỷ gác an ninh (Security Trolls); phục chức Bà Béo; giá trị tình bạn; cấm Hogsmeade. | Tâm lý: Lời mắng của Hagrid lần đầu khiến hai cậu bé thấy áy náy thật sự với Hermione (nhưng tự ái tuổi 13 vẫn ngăn Ron chủ động xin lỗi). Chi tiết: Lần đầu tiên nhắc rõ Hermione thường ghé chòi Hagrid khóc cô độc từ Giáng sinh. Điềm báo: Phản ứng gắt gỏng của Hermione cuối đoạn đòi cấm Harry đi Hogsmeade báo trước rủi ro lớn sắp nổ ở Beat 03. Đối chiếu: T1 đủ Quỷ gác an ninh, sa thải Cadogan và bài học của Hagrid; T4 cắt sạch 100 phần trăm; T5 tiền kỳ Mùa 3 (chưa gia hạn chính thức tính đến 29/12/2026). |
| Beat 02 · Chui tượng Phù thủy Một mắt & trò ném bùn trước Lều Hét · Sáng Thứ Bảy Hogsmeade, tầng 3 & rìa làng Hogsmeade · Harry, Ron, Neville, Draco Malfoy, Crabbe, Goyle | 1. Dù Hermione cảnh báo gay gắt sẽ mách giáo sư, Harry vẫn mang Áo khoác Tàng hình trong cặp và nhét Bản đồ Đạo tặc vào túi, chờ sáng Thứ Bảy leo lên tầng 3 sau lưng tượng Phù thủy Một mắt. 2. Đang mở Bản đồ đọc Dissendium và vừa kịp nhét cặp vào bướu tượng thì chấm mực Neville Longbottom hiện sát góc hành lang; Harry vội tránh khỏi tượng tán gẫu đánh lạc hướng rồi mới lẻn xuống hầm gặp Ron ngoài Honeydukes (đã mua sẵn đồ tại Zonko's). 3. Ghé nhìn Lều Hét, hai cậu đụng Draco Malfoy (đang khoe khoang chê bai chòi Hagrid và giễu cảnh nhà Ron) cùng Crabbe và Goyle; Harry vô tình ném bùn trêu ghẹo khiến bọn Slytherin hoảng sợ trước "hồn ma ném bùn". 4. Trong lúc cười trượt chân dưới rãnh băng, mũ Áo tàng hình tuột khỏi đầu Harry để lộ cái đầu lơ lửng giữa không trung — Malfoy hét thất thanh rồi chạy thục mạng về lâu đài mách thẳng cho Snape! | Harry: silly prank, mudballs; chủ quan ham vui bất chấp cảnh báo an ninh. Malfoy: shrieking, floating head; chuyển đột ngột từ tự mãn sang hoảng loạn rồi cơ hội trả đũa. | Cái đầu lơ lửng; trò nghịch dại ném bùn; rìa Lều Hét; tiệm Zonko's. | Tâm lý: Sự bốc đồng thiếu thận trọng của tuổi 13 phơi bày thẳng qua sai lầm tự đánh mất lợi thế tàng hình chỉ vì chọc tức Malfoy. Chi tiết: Đây là lần duy nhất hai quy tắc bảo mật của Harry (chấm mực Neville trên bản đồ và Áo tàng hình bị trượt!) suýt đổ bể cùng một lúc. Đối chiếu: T1 Harry để nguyên cặp gần tượng khi đụng Neville rồi mới chui hầm; T4 cắt bỏ hoàn toàn cảnh Neville ngoài tượng lẫn vụ lộ đầu ném bùn và dời toàn bộ màn ném tuyết sang POA10! |
| Beat 03 · Đụng độ Snape & Bản đồ Đạo tặc sỉ nhục bốn dòng · Chiều Thứ Bảy Hogsmeade, tầng 3 & hầm văn phòng Snape · Harry, Severus Snape, Ron (chạy tới sau) | 1. Harry chạy bán sống bán chết xuyên hầm đất gần một tiếng, giấu vội Áo khoác Tàng hình vào hộc tượng vừa bước ra thì đụng trực diện Severus Snape (Malfoy đã chạy về trước và báo thẳng chỗ nghi ngờ!). 2. Giải Harry xuống văn phòng hầm ngục, Snape lạnh giọng ép cậu dốc sạch túi áo (đổ ra Bom phân Dungbombs, Xà phòng trứng ếch Frog Spawn Soap, Kẹo nấc cụt Hiccough Sweets từ tiệm Zonko) rồi buông câu hỏi vặn mỉa mai rằng không bộ phận nào trên người Potter, kể cả cái đầu, được phép đặt chân tới Hogsmeade! 3. Phát hiện tấm giấy da cũ trống trơn (Bản đồ vừa được đóng bằng Mischief managed), Snape gõ đũa ra lệnh tiết lộ bí mật -> lập tức bốn dòng chữ xanh lần lượt hiện ra nhục mạ không thương tiếc Snape ký tên Ngài Moony, Ngài Prongs, Ngài Padfoot và Ngài Wormtail (chê cái mũi quá khổ, mái tóc nhờn bết và trí thông minh!). 4. Snape mặt trắng bệch giận dữ, gọi khẩn cấp qua lò sưởi triệu tập giáo sư Remus Lupin (bộ môn Phòng chống Nghệ thuật Hắc ám!) xuống kiểm tra vật phẩm có chứa bùa Hắc ám hay không. | Snape: head in Hogsmeade, turn out your pockets, jaw rigid; lạnh buốt đầy đắc ý khi tưởng nắm thóp đuổi học Harry trước khi chuyển sang phẫn nộ nghẹt thở. Bản đồ (Moony/Prongs/Padfoot/Wormtail): big nose, ugly git, wash his hair; sắc thái trào phúng bén nhọn tái hiện đúng tính cách thời thiếu niên nhóm Đạo tặc! | Bom phân (Dungbombs); Xà phòng trứng ếch (Frog Spawn Soap); Kẹo nấc cụt (Hiccough Sweets); bản đồ chửi Snape; Ngài Moony–Prongs–Padfoot–Wormtail. | Tâm lý: Khoảnh khắc Snape tái mặt gọi Lupin là biểu hiện sống động của vết sẹo tâm lý bị bắt nạt 15 năm trước (tới Q5 Ch.28 mới lộ trọn vẹn!) — cơn giận không nhắm riêng vào Harry mà bùng lên khi nghe lại giọng cười cũ của kẻ thù James/Sirius. Chi tiết đắt giá: Đây là lần đầu tiên bốn biệt danh của nhóm Đạo tặc trực tiếp "phát ngôn" sống động thay vì chỉ nằm im ở đầu bìa. Đối chiếu: T1 Snape thu giữ cả túi Zonko lẫn Bản đồ và đích thân gọi Lupin xuống văn phòng; T4 đổi thành Harry đi đêm gặp Snape ngoài hành lang tối và Lupin tình cờ bước tới giải vây (không có túi đồ Zonko và câu "đầu không được phép tới Hogsmeade"!). |
| Beat 04 · Lupin giải vây, tịch thu Bản đồ & tin Buckbeak thua kiện · Chiều tối cùng ngày, văn phòng Snape -> Sảnh Đón tiếp -> Tháp Gryffindor · Harry, Ron, Lupin, Snape, Hermione | 1. Lupin liếc qua tấm giấy da lập tức nhận ra đứa con tinh thần của nhóm mình nhưng điềm nhiên phủ nhận phép Hắc ám, giải thích đó có thể chỉ là một đoạn "ghi âm phép thuật" (magical recording) mua từ cửa hàng đồ chơi chọc phá Zonko; đúng lúc đó Ron hớt hải chạy tới nhận lỗi đã mua túi đồ Zonko gửi Harry khiến Snape hết cớ trừng phạt nhưng vẫn cay cú nghi ngờ. 2. Chờ ra hẳn tới Sảnh Đón tiếp vắng người, Lupin mới đổi sang giọng nghiêm khắc thất vọng tột độ, tịch thu giữ luôn Bản đồ Đạo tặc và mắng thẳng mặt Harry vì dám lấy mạng sống ra đùa bằng một túi kẹo — nhắc câu đau nhói rằng cha mẹ cậu đã chết để bảo vệ cậu chứ không phải để cậu tự nộp mạng vì trò nghịch ngợm! 3. Harry im lặng hổ thẹn lê bước về phòng sinh hoạt chung thì gặp Hermione chạy tới với đôi mắt đỏ hoe báo tin dữ: Hagrid vừa gửi thư từ London báo Buckbeak đã THUA KIỆN trước Ủy ban Bài trừ Sinh vật Nguy hiểm và bị tuyên án TỬ HÌNH! | Lupin: magical recording, died to protect you, bag of magic tricks; tách bạch hoàn toàn lớp mặt nạ bảo vệ học trò trước mặt Snape với kỷ luật cứng rắn riêng tư. Hermione: weeping, lost the case; giọng vỡ vụn đẩy bi kịch vào cao trào mới. | Bản ghi âm phép thuật (magical recording); chết để bảo vệ con; Buckbeak thua kiện; án tử hình. | Tâm lý: Cú mắng thẳng của Lupin đánh trúng vào lương tâm hơn mọi hình phạt cấm túc của Snape (Harry lần đầu nhận thức trọn vẹn trách nhiệm phải sống xứng đáng với sự hy sinh của cha mẹ). Chi tiết pháp y cần chốt cứng: Trong T1, Harry hoàn toàn KHÔNG kể chuyện nhìn thấy tên Peter Pettigrew trên Bản đồ cho Lupin ở chương này! Điềm báo: Việc Lupin giữ Bản đồ Đạo tặc trên bàn văn phòng đêm trăng tròn tạo điều kiện trực tiếp để ông nhìn thấy cả Peter lẫn cứu Harry ở POA17–18 (và để Snape tình cờ thấy nó mở sẵn!). Đối chiếu: T4 tự chế cảnh Harry kể với Lupin rằng mình thấy tên Peter Pettigrew di chuyển trên Bản đồ trong hành lang (làm lộ trước manh mối lớn!). |

```yaml
b3_ch14_forensics:
  date: "1994-02-06 -> Thứ Bảy cuối tuần Hogsmeade kế tiếp (02/1994)"
  spells_and_props: ["Dissendium", "Dungbombs", "Frog Spawn Soap", "Hiccough Sweets", "Tấm bản đồ đạo tặc", "Áo khoác Tàng hình"]
  key_reveals: "Sir Cadogan bị sa thải; Bà Béo trở lại kèm Quỷ gác an ninh; Bản đồ sỉ nhục Snape bằng 4 biệt danh Đạo tặc; Lupin tịch thu Bản đồ; Buckbeak thua kiện lĩnh án tử hình."
  knowledge_gate_unlocks: "KG_POA14_01 (An ninh Quỷ đá tầng 7, câu mắng của Hagrid vì Hermione, sự nghi ngờ giữa Snape và Lupin quanh Bản đồ, phán quyết tử hình của Buckbeak)."
  butterfly_hooks: "Nếu Harry không đánh rơi mũ Áo tàng hình trước mặt Malfoy, Lupin sẽ không tịch thu Bản đồ -> đến đêm 06/06 không ai phát hiện Harry, Ron, Hermione và Pettigrew tụ tập tại Lều Hét!"
  t4_divergence: "Cắt sạch Quỷ gác an ninh, lời mắng Hagrid, Neville ngoài tượng, màn lộ đầu ném bùn, đồ Zonko; đổi thành Harry đi đêm đụng Snape và tự chế chi tiết Harry báo Lupin thấy tên Pettigrew trên Bản đồ."
  t5_status: "Chưa chính thức gia hạn Mùa 3 (tiền kỳ Toby Britton tháng 12/2026, dự kiến quay 2027)."
```

---

<a id="s16"></a>
<!-- ==================== [16] SOURCE: 07_timeline_arcs/b3_poa/ch15.md ==================== -->
```yaml
shard_id: "b3_poa_ch15"
scope: "ON_DEMAND"
format: "ACADEMIC_BEAT_TABLE_V2"
chapter: 15
title_en: "The Quidditch Final"
title_vi_lylan: "Chung kết Quidditch"
date_window: "Từ ngày Buckbeak thua kiện (cuối 02/1994) -> Kỳ nghỉ Phục sinh -> Thứ Bảy đầu tiên sau Phục sinh (04–05/1994)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
translator_vn: "Lý Lan (NXB Trẻ)"
triggers: ["POA15", "B3_CH15", "The Quidditch Final", "Chung kết Quidditch", "Ron Hermione make up", "Hermione slaps Malfoy", "Cheering Charms", "hopelessly Mundane", "Hermione drops Divination", "200 points lead", "only catch if 50 points up", "Blagging foul", "Gryffindor 230-20 Slytherin", "Quidditch Cup"]
timeline_locks:
  - "Ngay sau Ch.14: Ron & Hermione chính thức làm hòa (hết chiến tranh lạnh kéo dài từ POA12) khi Hermione òa khóc nhận lỗi vì chuyện Crookshanks để dồn sức bào chữa kháng cáo cho Buckbeak."
  - "Tại tiết Chăm sóc SVHB: Draco Malfoy sỉ nhục Hagrid đang khóc -> Hermione TÁT thẳng mặt Draco (T1 là TÁT, KHÔNG phải ĐẤM như T4!) và rút đũa đe dọa."
  - "Do kiệt sức chồng lịch Xoay Thời gian + hồ sơ kiện: Hermione ngủ gục bỏ lỡ tiết Bùa chú (Cheering Charms) và nổi giận bỏ học vĩnh viễn môn Tiên tri học sau lời mỉa mai 'tâm trí tầm thường' của Trelawney."
  - "Thứ Bảy sau Phục sinh: Slytherin dẫn trước đúng 200 điểm trên bảng tổng sắp -> Gryffindor bắt buộc thắng cách biệt TRÊN 200 điểm (Wood dặn chỉ bắt Snitch khi dẫn trên 50 điểm!)."
  - "Trận chung kết bạo lực nhất thời học sinh: Gryffindor thắng 230–20 (Angelina ghi bàn đưa cách biệt 80–20 trước khi Harry vượt mặt Malfoy phạm lỗi Blagging chụp Snitch!) -> đoạt Cúp Quidditch đầu tiên sau 7 năm."
```

| Beat · Mốc & Không gian · Nhân vật | Diễn biến tuần tự chi tiết | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý · Chi tiết · Điềm báo · Đối chiếu T1 / LL / T4 / T5 |
| :--- | :--- | :--- | :--- | :--- |
| Beat 01 · Làm hòa bên bếp lửa & cú tát trời giáng lên Draco Malfoy · Tối Ch.14 -> sáng hôm sau, Tháp Gryffindor & bãi rào chòi Hagrid · Harry, Ron, Hermione, Hagrid, Draco, Crabbe, Goyle | 1. Nghe tin Buckbeak lãnh án tử, Hermione òa khóc nức nở thú nhận không còn hơi sức cãi vã và xin lỗi Ron vụ Crookshanks; Ron lập tức mềm lòng hứa cùng Harry cày sách chuẩn bị kháng cáo cứu Buckbeak — chấm dứt hoàn toàn chiến tranh lạnh. 2. Ngày hôm sau tại tiết SVHB, Hagrid mắt đỏ sưng buồn bã kể Lucius Malfoy đã uy hiếp Ủy ban khiến ông run rẩy quên mất bản ghi chép thua kiện (tiếp tục hẹn ngày kháng cáo cuối năm). 3. Nghe Draco Malfoy cười khẩy mỉa mai Hagrid thảm hại trước nhóm Slytherin, Hermione bất ngờ xông thẳng tới TÁT một cú vang dội thẳng vào mặt Draco (mạnh tới mức khiến cả Harry, Ron lẫn băng Malfoy chết sững!), rồi rút đũa chĩa sát cổ hắn gào cảnh cáo không được gọi Hagrid là thảm hại! | Hermione: crying apology -> slapped across the face, pathetic; chuyển biến chớp nhoáng từ cô bé kiệt sức sang cơn bùng nổ chính nghĩa thép. Ron: help with the appeal; gạt bỏ tự ái quá khứ để đoàn kết ngay lúc bạn cần nhất. Malfoy: stunned backstep; bị đánh bất ngờ đến mức quên cả phản kháng. | Làm hòa bên bếp lửa; cú tát trời giáng (T1); bản kháng cáo Buckbeak; khóc vì quá tải. | Tâm lý: Hai sự kiện cùng xác nhận bước trưởng thành vượt bậc của Hermione — sẵn sàng hạ cái tôi nhận lỗi với Ron, đồng thời dám phá bỏ hình ảnh "con ngoan trò giỏi" để bảo vệ người yếu thế trước kẻ bắt nạt. Chi tiết đắt giá & Đối chiếu: Điểm khác biệt kinh điển T1 vs T4 — trong sách gốc T1, Hermione **tát (slap)** Draco ngay trước chòi Hagrid; sang phim T4, Emma Watson tung **cú đấm (punch)** móc thẳng cằm Draco ở sân đá trên đồi (bỏ luôn cảnh khóc làm hòa với Ron!). T5 tiền kỳ Mùa 3 (2027). |
| Beat 02 · Ngủ gục lỡ lớp Bùa chú & bỏ học vĩnh viễn môn Tiên tri · Vài ngày sau, Tháp Gryffindor -> lớp Tiên tri học Tháp Bắc · Harry, Ron, Hermione, Flitwick, Sybill Trelawney | 1. Vì gánh cùng lúc đống môn học chồng giờ (`Time-Turner`) và hồ sơ pháp lý cho Buckbeak, Hermione rơi vào trạng thái quá tải nặng nề tới mức ngủ gục ngay trên bàn và bỏ lỡ hoàn toàn tiết Bùa Chúc vui (Cheering Charms) của thầy Flitwick — khiến Harry và Ron sững sờ chưa từng thấy. 2. Sáng cùng ngày leo lên Tháp Bắc học xem Quả cầu pha lê, cô Trelawney lướt qua phán chắc nịch bà nhìn thấy điềm Cái Hung (The Grim) rình rập trong quả cầu của Harry; không kìm nổi sự khinh miệt trước lối bói hù dọa vô căn cứ, Hermione đứng phắt dậy phản bác thẳng thừng. 3. Khi Trelawney buông lời cay độc chê Hermione có "tâm trí tầm thường đến vô vọng" (hopelessly Mundane), Hermione lạnh lùng vơ gọn sách vở vào cặp, tuyên bố **bỏ học vĩnh viễn môn Tiên tri học** rồi sải bước khỏi lớp trước mắt cả khóa học! | Trelawney: hopelessly Mundane, Inner Eye a burden; giữ nguyên giọng kịch nghệ kiêu hãnh khi tự ái chuyên môn bị đụng chạm. Hermione: leaving, packed away; quyết đoán cắt bỏ gánh nặng vô ích đầu tiên trong đời học thuật! | Bùa Chúc vui (Cheering Charms); quả cầu pha lê; tâm trí tầm thường đến vô vọng (hopelessly Mundane); bỏ học Tiên tri. | Tâm lý: Đây là khoảnh khắc cực kỳ quan trọng trong đường cung nhân vật Hermione — cô lần đầu học cách từ chối một môn học không có giá trị thực tiễn để bảo vệ sức khỏe và thời gian của mình (tiền đề cho quyết định bỏ thêm Muggle học và trả lại Xoay Thời gian ở POA22!). Chi tiết: Lời tiên đoán *Miss Granger sẽ rời đi dịp Phục sinh* từ POA06 tình cờ ứng nghiệm hài hước! Đối chiếu: T1 diễn ra trọn vẹn hai cảnh lỡ tiết *Cheering Charms* và rời lớp Tiên tri; T4 cắt sạch hoàn toàn 100 phần trăm toàn bộ Beat 02–04 của chương! |
| Beat 03 · Áp lực cách biệt 200 điểm & trận chung kết bạo lực nhất thời học sinh · Thứ Bảy đầu tiên sau Phục sinh, Sân Quidditch Hogwarts · Đội Gryffindor (Wood, Angelina, Katie, Alicia, Fred, George, Harry) vs Slytherin (Flint, Warrington, Montague, Pucey, Bole, Derrick, Malfoy), Madam Hooch, Lee Jordan | 1. Bảng xếp hạng trước chung kết: Slytherin dẫn trước **đúng 200 điểm** -> Wood ngày đêm nhắc nhở Harry một luật thép duy nhất: **CHỈ được bắt Snitch khi Gryffindor đang dẫn TRÊN 50 điểm** (nếu không sẽ thắng trận nhưng thua Cúp!). Đêm trước trận Harry mơ ác mộng thấy con chó đen đi cùng mèo Crookshanks ngoài sân tối (dấu hiệu ngầm hai sinh vật hợp tác!). 2. Tiếng còi khai cuộc mở ra trận đấu bẩn thỉu bạo lực nhất Harry từng dự: Bole và Derrick dùng chày đánh thẳng Bludger vào bụng Wood, Marcus Flint cố ý đâm sầm Harry, Montague túm đầu Katie Bell khiến Madam Hooch thổi phạt đền cho cả hai bên (cả Fred cũng bị phạt vì đáp trả ném chày!). 3. Bình luận viên Lee Jordan chửi thẳng Slytherin trên loa bị cô McGonagall túm cổ áo ngăn liên tục nhưng vẫn hào hứng reo hò khi Angelina, Katie và Alicia phối hợp ghi điểm áp đảo. | Wood: more than fifty points up; lặp lại như ám ảnh sống còn trước giờ ra sân. Madam Hooch: unprovoked attack, deliberate damage, penalty; nghiêm khắc cân bằng trước cơn hỗn loạn bạo lực hai bên. Lee Jordan: loud biased outrage; giải nén tiếng cười giữa nhịp trận căng như dây đàn. | Dẫn trước 200 điểm; chỉ bắt Snitch khi hơn 50 điểm; chó đen đi cùng Crookshanks; phạt đền hai chiều. | Tâm lý: Khắc họa rõ bản năng đồng đội và sức chịu đựng áp lực của Harry (chấp nhận bay né vòng ngoài không bắt Snitch sớm dù nhìn thấy bóng!). Chi tiết đắt giá: Hình ảnh thoáng qua "chó đen ngồi cạnh Crookshanks" ngoài bãi cỏ đêm trước trận là manh mối trực quan rõ nhất xác nhận con chó hoàn toàn không phải ma điềm báo *The Grim*! Đối chiếu: Toàn bộ trận Chung kết Quidditch bị bản phim T4 cắt sạch 100 phần trăm khỏi lịch sử điện ảnh. |
| Beat 04 · Lỗi kéo đuôi chổi Blagging, tỷ số 230–20 & Cúp Quidditch sau 7 năm · Cuối trận chung kết, Sân Quidditch Hogwarts · Harry, Draco Malfoy, Wood, cả đội Gryffindor, McGonagall, Dumbledore | 1. Ngay khi Angelina Johnson tung cú sút đẹp mắt nâng tỷ số lên **80–20** (cách biệt **60 điểm > 50 điểm**!), Harry lập tức bứt tốc trên cây Tia Chớp lao thẳng xuống phía Snitch Vàng dù Draco Malfoy đã bám sát phía trước. 2. Bị tốc độ vượt trội của Tia Chớp đuổi kịp sát gót, **Draco Malfoy tuyệt vọng phạm lỗi Blagging — thò tay túm cứng đuôi chổi Harry kéo ngược lại!** (đòn chơi bẩn khiến cả sân rầm rộ phẫn nộ và Gryffindor hưởng phạt đền). 3. Sau khoảnh khắc lấy lại thăng bằng, Harry nhấn ga hết tốc lực trên Tia Chớp vượt hẳn lên chụp gọn trái Snitch Vàng trong tiếng nổ tung vỡ òa của cả khán đài đỏ vàng — ấn định chiến thắng chung cuộc **230–20** (cách biệt **210 điểm**, vượt đúng 10 điểm để đoạt Cúp Quidditch đầu tiên cho Gryffindor sau 7 năm!). 4. Oliver Wood òa khóc nức nở trao Cúp cho Harry (cô McGonagall cũng khóc sướt mướt trong chiếc khăn caro đỏ vàng!), Harry cảm thấy hạnh phúc tới mức ngay lúc này cậu có thể phóng ra **Thần Hộ mệnh vĩ đại nhất thế giới**! | Wood: sobbing passing the Cup; giải tỏa trọn vẹn giấc mơ 7 năm trước khi tốt nghiệp. Harry (nội tâm): world's best Patronus; cảm giác hạnh phúc đỉnh cao hiếm có ngay trước biến cố sinh tử của tháng 6! | Lỗi Blagging (túm đuôi chổi); tỷ số 230–20; 7 năm chờ đợi; Thần Hộ mệnh vĩ đại nhất thế giới. | Tâm lý: Câu bình luận cuối chương (*"cậu có thể tạo ra Thần Hộ mệnh vĩ đại nhất thế giới ngay lúc đó"*) khéo léo đo lường năng lượng cảm xúc tích cực — tạo nền đối chiếu sâu sắc cho sự thiếu hụt ký ức vui ở POA20 và bùng nổ ý chí ở POA21! Đối chiếu: T1 tường thuật chi tiết từ pha *Blagging* tới nước mắt của McGonagall; T4 cắt sạch 100 phần trăm; T5 tiền kỳ Mùa 3 (2027). |

```yaml
b3_ch15_forensics:
  date: "Cuối 02/1994 -> Thứ Bảy đầu tiên sau Phục sinh (04–05/1994)"
  quidditch_final_data: "Trước trận Slytherin dẫn đúng 200đ -> Angelina ghi bàn 80-20 -> Harry bắt Snitch -> chung cuộc Gryffindor 230–20 Slytherin (cách biệt +210đ, đoạt Cúp sau 7 năm!)."
  foul_record: "Draco Malfoy phạm lỗi Blagging (nắm đuôi chổi Tia Chớp); Bole/Derrick đánh Bludger trúng Wood; Flint đâm sầm Harry."
  knowledge_gate_unlocks: "KG_POA15_01 (Ron–Hermione làm hòa, Hermione tát Malfoy & bỏ học Tiên tri, thấy chó đen cạnh Crookshanks đêm trước trận, Gryffindor đoạt Cúp Quidditch 230–20)."
  butterfly_hooks: "Nếu Harry bắt Snitch sớm hơn 1 phút (trước bàn thắng 80–20 của Angelina), Gryffindor thắng trận nhưng vẫn mất Cúp Quidditch vào tay Slytherin!"
  t4_divergence: "Đổi cú tát (slap) thành cú đấm (punch) trên đồi; cắt sạch 100 phần trăm cảnh bỏ học Tiên tri, Cheering Charms và toàn bộ trận Chung kết Quidditch 230–20!"
  t5_status: "Chưa chính thức gia hạn Mùa 3 (tiền kỳ Toby Britton tháng 12/2026, dự kiến quay 2027)."
```

---

<a id="s17"></a>
<!-- ==================== [17] SOURCE: 07_timeline_arcs/b3_poa/ch16.md ==================== -->
```yaml
shard_id: "b3_poa_ch16"
scope: "ON_DEMAND"
format: "ACADEMIC_BEAT_TABLE_V2"
chapter: 16
title_en: "Professor Trelawney's Prediction"
title_vi_lylan: "Tiên đoán của Giáo sư Trelawney"
date_window: "Tuần thi cuối năm đầu tháng 06/1994 -> Thứ Hai 1994-06-06 (ngày thi cuối & ngày hành quyết Buckbeak)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
translator_vn: "Lý Lan (NXB Trẻ)"
triggers: ["POA16", "B3_CH16", "Professor Trelawney's Prediction", "Tiên đoán của Giáo sư Trelawney", "Flobberworm", "Confusing Concoction lovage", "Hermione Boggart failed everything", "second real prophecy", "chained twelve years", "Scabbers in milk jug", "Walden Macnair", "axe swish thud", "June 6 1994"]
timeline_locks:
  - "Lưu ý biên niên học thuật (HP Lexicon): Ngày thi cuối & hành quyết Buckbeak CHUẨN TRONG VĂN BẢN là 06/06/1994 (một biểu đồ Time-Turner cũ trên HP Lexicon từng ghi nhầm thành 09/06!)."
  - "Tuần thi cuối năm ba: Biến hình (ấm trà -> rùa), Bùa chú (Cheering Charm), SVHB (nuôi sống Flobberworm 1 tiếng), Độc dược (Confusing Concoction quên lovage), DADA (mê cung vượt chướng ngại vật: Harry điểm tuyệt đối, Hermione hoảng sợ trước Ông Kẹ hóa McGonagall báo trượt hết môn!)."
  - "1994-06-06 chiều (thi Tiên tri trên Tháp Bắc): Sybill Trelawney nhập thần thốt ra LỜI TIÊN TRI THẬT THỨ HAI trong đời (đầy đủ nội dung về tên đầy tớ bị xiềng 12 năm sắp trốn thoát trước nửa đêm nay để giúp Chúa tể Hắc ám trỗi dậy!)."
  - "1994-06-06 hoàng hôn: Buckbeak thua kháng cáo; Bộ ba trùm Áo khoác Tàng hình xuống chòi Hagrid -> Hermione tìm thấy Scabbers còn sống trong bình sữa gốm -> đoàn Fudge/Dumbledore/đao phủ Walden Macnair tới -> rút ra cửa sau nghe tiếng rìu bổ!"
```

| Beat · Mốc & Không gian · Nhân vật | Diễn biến tuần tự chi tiết | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý · Chi tiết · Điềm báo · Đối chiếu T1 / LL / T4 / T5 |
| :--- | :--- | :--- | :--- | :--- |
| Beat 01 · Tuần thi cuối năm ba & Ông Kẹ trượt môn của Hermione · Tuần đầu 06/1994, các phòng thi Hogwarts & bãi rào · Harry, Ron, Hermione, McGonagall, Flitwick, Snape, Hagrid, Lupin | 1. Tháng 6 nắng rực mở ra tuần lễ thi cuối năm dày đặc; bộ ba chú ý trên lịch thi của Hermione có tới 2 ca sáng + 2 ca chiều trùng nhau vào đúng Thứ Hai nhưng cô vẫn bình thản không giải thích. 2. Chuỗi môn thi chuẩn T1: Bùa chú (`Cheering Charm` — Harry làm lố khiến Ron cười ngặt nghẽo); Biến hình (biến ấm trà thành rùa không phun hơi nước); SVHB (nuôi sống con sên Flobberworm 1 tiếng là đậu!); Độc dược (`Confusing Concoction` — Harry quên bỏ *lovage* nên bị Snape lạnh lùng ghi số 0!). 3. Thi thực hành DADA của thầy Lupin (bãi vượt chướng ngại vật: *Grindylow -> Red Cap -> Hinkypunk -> Boggart*): Harry đạt điểm tuyệt đối xuất sắc, còn **Hermione bỏ dở khóc chạy ra khỏi rương Ông Kẹ vì nó hóa thành cô McGonagall báo cô trượt sạch mọi môn**! (ứng nghiệm đúng trò đùa "9/10 điểm" của Ron ở POA07!). | Hermione: failed everything; lần đầu nỗi sợ thất bại học thuật bộc lộ trần trụi y như lời Ron trêu hồi tháng 9. Snape: zero; giữ nguyên sự thiên vị lạnh lùng tới cuối năm học. | Bùa Chúc vui; ấm trà hóa rùa; Thuốc Lú lẫn (Confusing Concoction); cây cần núi (lovage); sên Flobberworm; trượt sạch mọi môn. | Tâm lý: Chi tiết Ông Kẹ của Hermione làm sâu sắc hẳn nhân vật — cô không sợ nhện hay quái vật sinh học, mà sợ sự kém cỏi và bị phủ nhận năng lực trí tuệ. Chi tiết: Đây là lần đầu tiên toàn bộ bài thi cuối năm 3 được liệt kê đầy đủ theo chuẩn chương trình giảng dạy. Đối chiếu: T1 giữ trọn tuần thi và nỗi sợ *McGonagall báo trượt*; T4 cắt sạch 100 phần trăm tuần thi cuối năm. |
| Beat 02 · Lời tiên tri thật thứ hai của giáo sư Sybill Trelawney · Chiều Thứ Hai 06/06/1994, phòng học Tháp Bắc · Harry Potter, Sybill Trelawney | 1. Ngay sau buổi thực hành DADA, Harry bước lên Tháp Bắc dự bài thi vấn đáp cuối cùng: soi quả cầu pha lê. Mọi chuyện vẫn lố bịch quen thuộc cho tới lúc Harry định đứng dậy rời phòng thì **bỗng nhiên giọng cô Trelawney đổi thành khàn đặc, rền rĩ xa xăm, mắt trợn mờ trong cơn xuất thần thật sự!** 2. Trelawney thốt ra **lời tiên tri đích thực thứ hai trong đời bà** (một trong bốn cột mốc định mệnh lớn nhất cả bộ truyện!): Chúa tể Hắc ám hiện đang cô độc không bạn bè bị thuộc hạ bỏ rơi; người đầy tớ bị xiềng xích suốt 12 năm sẽ thoát thân ngay **trước nửa đêm hôm nay** để tìm về chủ nhân, và nhờ tên đầy tớ đó Chúa tể Hắc ám sẽ trỗi dậy mạnh mẽ và khủng khiếp hơn bao giờ hết! 3. Dứt cơn nhập thần, Trelawney thở phào hỏi Harry nói gì mà khiến bà ngủ gục — hoàn toàn **quên sạch không nhớ một chữ** về lời tiên tri mình vừa đọc! | Trelawney (xuất thần): alone and friendless, chained twelve years, before midnight tonight, greater and more terrible; biến mất hoàn toàn chất giọng phù phiếm thường ngày, vang rền lạnh gáy như loa từ cõi định mệnh! Trelawney (tỉnh lại): dozed off; ngơ ngác vô tư tạo độ rùng mình tương phản. | Xuất thần (trance); tên đầy tớ bị xiềng 12 năm; trước nửa đêm nay; trỗi dậy khủng khiếp hơn bao giờ hết. | Tâm lý: Cú rơi tâm lý bất ngờ khiến Harry chết lặng — suốt năm học cả cậu lẫn cô McGonagall đều khinh thường Trelawney là kẻ bịp bợm, nên khi đối diện lời tiên tri thật đầu tiên trong đời cậu hoàn toàn bối rối không hiểu nó ám chỉ Sirius Black (hay ai khác!). Điềm báo: Chính cụm từ *"bị xiềng xích 12 năm"* đánh lừa cả độc giả lần đầu tưởng nhắc tới Sirius trong Azkaban, trong khi sự thật là **Peter Pettigrew (bị trói xích trong lớp da chuột suốt 12 năm)**! Đối chiếu: T1 diễn ra ngay cuối bài thi quả cầu; T4 dời thành cảnh Harry quay lại trả quả cầu rớt dưới đất sau khi cả lớp về hết. |
| Beat 03 · Buckbeak thua kháng cáo & Scabbers còn sống trong bình sữa gốm · Hoàng hôn ngày 06/06/1994, chòi gỗ của Hagrid · Harry, Ron, Hermione (dưới Áo tàng hình), Hagrid, chuột Scabbers | 1. Quay xuống phòng sinh hoạt chung, Ron báo tin dữ: **Buckbeak đã THUA kháng cáo** và đoàn hành quyết (Bộ trưởng Fudge, đại diện Ủy ban và **đao phủ Walden Macnair**) sắp xuống chòi xử trảm lúc hoàng hôn đúng ngày `06/06/1994`. 2. Cả ba trùm Áo khoác Tàng hình lẻn xuống chòi an ủi Hagrid (ông khóc ròng mệt lả, lờ đờ làm rớt bình nước); lúc Harry và Ron pha trà an ủi, **Hermione đột nhiên reo khẽ kinh ngạc khi lật mở chiếc bình sữa gốm trên kệ và lôi ra `Scabbers` còn sống nguyên!** 3. Ron sửng sốt ôm lại con chuột gầy rộc mất lông đang giãy giụa cắn xé điên cuồng muốn trốn lại vào bình — **minh oan 100 phần trăm cho con mèo `Crookshanks`** (khép lại lời oán hận từ POA12!). | Hagrid: appeal failed, Macnair, hopeless sobbing; gục ngã hoàn toàn trước quyền lực Bộ Pháp thuật và gia tộc Malfoy. Hermione: milk jug, Scabbers; lanh lợi phát hiện chi tiết ẩn giữa lúc mọi người đều mất tinh thần. | Bình sữa gốm (milk jug); thua kháng cáo; đao phủ Walden Macnair; giải oan cho Crookshanks. | Tâm lý: Cú giải oan kịp thời cho Crookshanks giúp mối quan hệ Ron–Hermione hồi phục trọn vẹn trước khi bước vào đêm cao trào sinh tử. Chi tiết: Đây là lần đầu tiên tên đao phủ **Walden Macnair** xuất hiện trong chính sử (kẻ sau này lộ mặt là Tử thần Thực tử ở GOF33 và chiêu mộ Người Khổng lồ ở OP20!). Đối chiếu: T1 bộ ba trùm Áo tàng hình xuống chòi và tìm thấy Scabbers ngay trong bình sữa; T4 đi ban ngày không Áo tàng hình (nhờ Ron tìm thấy sẵn Scabbers ở cảnh khác!). |
| Beat 04 · Rời cửa sau chòi & tiếng rìu bổ khô khốc sau vườn bí ngô · Chạng vạng 06/06/1994, rìa vườn bí ngô dốc đồi Hogwarts · Harry, Ron, Hermione (dưới Áo tàng hình); đoàn Fudge, Dumbledore, Macnair & cụ già Ủy ban | 1. Thấy đoàn Fudge, Dumbledore, một cụ già Ủy ban và gã đao phủ **Walden Macnair** (đang lăm lăm lưỡi rìu lớn sáng loáng!) bước xuống bãi cỏ từ cửa chính lâu đài, Hagrid vội vã đẩy bộ ba trùm Áo khoác Tàng hình lách thoát ra **cửa sau chòi**. 2. Bộ ba leo ngược dốc cỏ trở về lâu đài (Ron nhét Scabbers đang điên cuồng cựa quậy vào sâu trong túi áo), rồi đột nhiên khựng đứng chết lặng bên hàng rào sau vườn bí ngô khi nghe **tiếng rìu vung *"soạt!"* sắc lạnh nối liền một tiếng *"phịch!"* khô khốc** vang vọng giữa hoàng hôn! 3. Cả ba đứng trân trong nước mắt nghẹn ngào tưởng đầu Buckbeak vừa lìa khỏi cổ — mà hoàn toàn chưa thể biết tới vòng lặp thời gian **POA21** (thực chất **Macnair** chỉ điên tiết chặt rìu xuống hàng rào gỗ sau khi thấy Buckbeak đã biến mất!). | Hagrid: go, out the back; hối thúc run rẩy giữ an toàn cho học trò trước khoảnh khắc tuyệt vọng. Âm thanh ngoài sân: swish and thud of the axe; chi tiết âm thanh đánh lừa giác quan bậc thầy khiến cả nhân vật lẫn độc giả tin 100 phần trăm án tử đã thi hành! | Cửa sau chòi gỗ; tiếng rìu soạt và phịch (swish and thud); ngày 06 tháng 06 năm 1994. | Tâm lý: Cú đánh cảm xúc cực mạnh làm cả ba mất hết phòng bị tinh thần ngay trước giây phút con chuột Scabbers bật thoát ở mở màn POA17. Chi tiết kỹ thuật: Ghi chú lỗi lịch nổi tiếng trên *HP Lexicon* — bản gốc trong sách chốt cứng ngày hành quyết là **`06/06/1994` (`sixth of June`)**, không phải 09/06 như biểu đồ đồ họa cũ! Đối chiếu: T1 bộ ba tưởng Buckbeak chết khi nghe tiếng rìu lúc lên dốc (vừa đi vừa thấy con quạ bay quanh); T4 giữ âm thanh rìu chặt quả bí ngô/hàng rào và để nhóm thấy đàn quạ đen bay vụt lên từ xa. |

```yaml
b3_ch16_forensics:
  date: "Tuần thi đầu 06/1994 -> Thứ Hai 1994-06-06 (lưu ý đính chính biểu đồ cũ HP Lexicon ghi nhầm 09/06!)"
  exam_tasks_t1: "Bùa chú (Cheering Charm), Biến hình (ấm trà -> rùa), SVHB (Flobberworm), Độc dược (Confusing Concoction), DADA (Grindylow/Red Cap/Hinkypunk/Boggart — Hermione sợ McGonagall báo trượt sạch!)."
  prophecy_text_core: "Lời tiên tri thật thứ hai của Trelawney: 'Chúa tể Hắc ám cô độc -> đầy tớ xiềng 12 năm trốn thoát trước nửa đêm nay -> trỗi dậy khủng khiếp hơn'."
  knowledge_gate_unlocks: "KG_POA16_01 (Lời tiên tri thật thứ hai của Trelawney, Buckbeak thua kháng cáo, Scabbers còn sống trong bình sữa gốm -> minh oan Crookshanks, Walden Macnair lần đầu xuất hiện, tiếng rìu giả sau vườn bí)."
  butterfly_hooks: "Nếu Hermione không lật bình sữa gốm tìm thấy Scabbers đúng phút đó, Pettigrew sẽ lẩn thoát êm đẹp trước khi Sirius Black kịp phát hiện ở rìa rừng!"
  t4_divergence: "Cắt sạch 100 phần trăm tuần thi cuối năm và Boggart trượt môn của Hermione; dời thời điểm Trelawney xuất thần sang sau giờ thi."
  t5_status: "Chưa chính thức gia hạn Mùa 3 (tiền kỳ Toby Britton tháng 12/2026, dự kiến quay 2027)."
```

---

<a id="s18"></a>
<!-- ==================== [18] SOURCE: 07_timeline_arcs/b3_poa/ch17.md ==================== -->
```yaml
shard_id: "b3_poa_ch17"
scope: "ON_DEMAND"
format: "ACADEMIC_BEAT_TABLE_V2"
chapter: 17
title_en: "Cat, Rat and Dog"
title_vi_lylan: "Mèo, chuột và chó"
date_window: "Tối Thứ Hai 1994-06-06 (liền mạch ngay sau tiếng rìu cuối Ch.16 -> bãi cỏ Cây Liễu Roi -> bên trong Lều Hét)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
translator_vn: "Lý Lan (NXB Trẻ)"
triggers: ["POA17", "B3_CH17", "Cat, Rat and Dog", "Mèo, chuột và chó", "Scabbers bites Ron", "Crookshanks Whomping Willow knot", "Cloak left behind", "broken leg Ron", "Shrieking Shack", "decrepit four-poster bed", "Sirius Black Animagus", "Ron stands on broken leg", "only one murder tonight", "Lupin bursts in", "Hermione exposes werewolf"]
timeline_locks:
  - "Tối 1994-06-06 (liền mạch sau tiếng rìu): Scabbers cắn rách tay Ron bỏ chạy -> Harry & Hermione hất tung Áo khoác Tàng hình đuổi theo -> chó đen khổng lồ (Sirius) kéo tuột Ron vào hốc rễ Cây Liễu Roi (làm GÃY CHÂN Ron!)."
  - "Crookshanks lao dưới các cành roi, nhấn đúng mấu cây đóng băng Cây Liễu Roi -> Harry & Hermione bỏ quên Áo khoác Tàng hình tại gốc cây chui xuống đường hầm dẫn tới Lều Hét."
  - "Trong căn phòng giường bốn cột đổ nát Lều Hét: Chó đen biến lại thành Sirius Black -> dùng đũa Ron tước đũa Harry & Hermione -> RON (dù gãy chân!) dõng dạc chắn trước Harry nói phải giết cả ba trước! (T1 = RON, T4 cướp câu thoại trao cho Hermione!)."
  - "Harry lao vào đè vật Sirius (Hermione đá, Ron giật tay cầm đũa, Crookshanks cào tay Harry) -> Harry & Hermione cướp lại được 3 cây đũa phép."
  - "Cuối chương: Cửa bật mở, Remus Lupin xông vào tước đũa (Expelliarmus!) rồi ôm chặt Sirius như anh em ruột -> Hermione hét tố cáo Lupin là NGƯỜI SÓI -> Lupin trả lại 3 cây đũa bình tĩnh."
```

| Beat · Mốc & Không gian · Nhân vật | Diễn biến tuần tự chi tiết | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý · Chi tiết · Điềm báo · Đối chiếu T1 / LL / T4 / T5 |
| :--- | :--- | :--- | :--- | :--- |
| Beat 01 · Scabbers thoát thân, Cây Liễu Roi gãy chân Ron & Crookshanks bấm mấu · Tối 06/06/1994, bãi cỏ dốc đồi -> gốc Cây Liễu Roi · Harry, Ron, Hermione, Scabbers, Crookshanks, con chó đen (Sirius) | 1. Còn bàng hoàng dưới Áo khoác Tàng hình vì tiếng rìu, cả ba bàn có nên quay lại chòi Hagrid không thì **Scabbers đột ngột cắn rách tay Ron rồi nhảy phóc thoát thân**, phóng thục mạng giữa bãi cỏ tối về phía Cây Liễu Roi (cùng lúc Crookshanks lao tới đuổi theo tiếng kêu chít chít!). 2. Ron lao theo không màng hiểm nguy -> **Harry và Hermione hất văng Áo khoác Tàng hình xuống cỏ** đuổi theo. Vừa kịp chụp được Scabbers ngay gần rễ cây, **con chó đen khổng lồ** phóng từ bóng tối ra tông văng Harry sang một bên rồi tợp tay Ron kéo tuột vào hốc đất dưới rễ Cây Liễu Roi (**chân Ron bị gãy gập!**). 3. Harry chạy theo định chui vào thì bị cành roi quật văng ra; ngay lúc đó **con mèo Crookshanks** phóng thoăn thoắt dưới làn cành quất, **giẫm chính xác vào cái mấu sần ở gốc cây** khiến toàn bộ cành Cây Liễu Roi lập tức đứng im đóng băng! Harry và Hermione chui thẳng xuống hầm đất (**bỏ quên tấm Áo khoác Tàng hình lại ngoài gốc cây**!). | Ron: got him, leg snapped shriek; bản năng bám đuổi tài sản/bạn nhỏ đẩy thẳng cả nhóm vào miệng hang. Harry: Cloak flung off, shouted warning; hành động vì bạn hoàn toàn bản năng không tính toán. | Hất tung Áo khoác Tàng hình; gãy chân dưới rễ cây; mấu sần gốc Liễu Roi; Crookshanks đóng băng cây. | Tâm lý: Chi tiết bỏ quên Áo khoác Tàng hình ngoài gốc cây không chỉ thể hiện cơn hoảng loạn tột độ mà còn là viên gạch cài chính xác để **giáo sư Snape nhặt được Áo khoác ở cuối POA18**! Chi tiết: Khác hẳn phim T4 (để Cây Liễu Roi đánh đùa ném Harry/Hermione quay vòng loạn xạ), sách gốc T1 để **Crookshanks** chủ động bấm mấu cây giải nguy chuyên nghiệp (xác nhận trước sự hợp tác với Sirius!). |
| Beat 02 · Căn phòng giường bốn cột Lều Hét: lột mặt nạ Hóa thú sư & câu nói bất tử của Ron · Tối 06/06/1994, đường hầm đất -> tầng trên Lều Hét · Harry, Ron (gãy chân), Hermione, Sirius Black | 1. Bò dọc đường hầm đất ẩm mốc tối đen, Harry và Hermione leo lên một căn phòng phủ đầy bụi, giấy dán tường rách nát cạnh chiếc giường gỗ bốn cột đổ sập — chính là **Lều Hét** (trên rìa làng Hogsmeade!). 2. Ron nằm ôm chân gãy rên rỉ trên sàn gào cảnh báo **"đó là cái bẫy — con chó chính là `Sirius Black`, một Hóa thú sư!"**. Sirius (gầy rộc như bộ xương sống, mắt sâu hốc hác!) đứng chặn cửa và **dùng chính cây đũa của Ron** phóng phép tước gọn đũa của Harry và Hermione! 3. Khi Sirius khàn giọng bảo rất mừng vì Harry hành động giống hệt cha mình (xông vào cứu bạn chứ không bỏ chạy gọi người lớn!), **Ron dù gãy chân vẫn cố gượng đứng thẳng chắn giữa Sirius và Harry, dõng dạc thốt ra câu thoại kinh điển: *"Nếu ông muốn giết Harry thì ông phải giết cả tụi này trước!"*** — Sirius lạnh giọng đáp: ***"Đêm nay sẽ chỉ có đúng một vụ giết người thôi!"*** (ý chỉ Peter Pettigrew!). | Ron: it's a trap, Animagus, kill us too; lòng trung thành gan thép đỉnh cao bất chấp chấn thương nặng! Sirius: acted like his father, only one murder tonight; khàn đục mệt mỏi nhưng hoàn toàn không nhằm vào Harry (dù người đọc lần đầu nghe tưởng ông đe dọa giết Harry!). | Lều Hét (Shrieking Shack); giường gỗ bốn cột đổ nát; Hóa thú sư (Animagus); chỉ một vụ giết người đêm nay. | Tâm lý & Đối chiếu T1 vs T4 cực kỳ nổi tiếng: Trong nguyên tác **T1**, chính **Ron Weasley (đứng bằng một chân lành, chân kia gãy!)** là người dõng dạc chắn trước Harry nói câu bất tử *"Ông phải giết cả tụi này trước!"* — trong khi bản phim **T4 (2004)** đã **cướp câu thoại này trao sang cho Hermione Granger** (để Ron ngồi co rúm trên giường!), làm mờ nhạt hẳn một trong những khoảnh khắc dũng cảm đẹp nhất của Ron trong cả 7 tập! |
| Beat 03 · Hỗn chiến giành đũa phép & sự bảo vệ của mèo Crookshanks · Tối 06/06/1994, tầng trên Lều Hét · Harry, Ron, Hermione, Sirius Black, mèo Crookshanks | 1. Cơn hận cha mẹ bị phản bội xóa sạch mọi nỗi sợ: Harry hỏi vặn xem 12 Muggle và Peter Pettigrew chưa đủ hay sao rồi bất chấp thua thể hình **lao thẳng tới đè vật Sirius Black xuống sàn, túm chặt cổ tay cầm đũa của ông**! 2. Sirius gầy yếu vùng vẫy dùng tay trống bóp cổ Harry; **Hermione lập tức tung cú đá mạnh vào Sirius**, còn **Ron gồng hết sức giật cánh tay cầm đũa** -> ba cây đũa văng rơi lăn lóc trên mặt sàn bụi! 3. Trong lúc Harry với tới chộp lại cây đũa nhựa ruồi của chính mình (còn Hermione nhặt cả đũa cô và đũa Ron!), **con mèo `Crookshanks` bất ngờ phóng tới cào mạnh tay Harry rồi nhảy đứng sừng sững chắn trước ngực Sirius** bảo vệ ông khỏi tia phép Harry sắp bắn ra! | Harry: twelve Muggles, Pettigrew, choked rage; cơn thịnh nộ hoàn toàn áp đảo bản năng tự vệ của cậu bé 13 tuổi. Crookshanks: hissing shield on Black's chest; hành động phi thường đánh sập hoàn toàn nghi ngờ trước đó của Harry về con mèo! | Bóp cổ giữa sàn bụi; Crookshanks chắn ngực bảo vệ; ba cây đũa văng rơi. | Tâm lý: Chi tiết **một con mèo nhảy lên chắn giữa mũi đũa phép của Harry và kẻ sát nhân khét tiếng** tạo ra cú sốc dừng nhịp (hesitation beat) hoàn mỹ — khiến Harry khựng tay đúng hai giây cần thiết để **tiếng bước chân dưới cầu thang** kịp vang lên ngay ở Beat 04! Đối chiếu: T1 mô tả cuộc vật lộn giành đũa cực kỳ căng thẳng và Crookshanks nhảy chắn ngực Sirius; T4 lược gọn hoàn toàn pha vật lộn giành đũa lẫn vai trò lá chắn của Crookshanks. |
| Beat 04 · Remus Lupin ập vào, cái ôm anh em & cú tố cáo "Người sói!" · Tối 06/06/1994, tầng trên Lều Hét · Harry, Ron, Hermione, Sirius Black, **Remus Lupin** | 1. Tiếng bước chân chạy gấp vọng lên cầu thang gỗ mục nát -> cánh cửa bật tung và **Giáo sư Remus Lupin** xuất hiện hổn hển, hô ngay câu chú **`Expelliarmus!`** tước sạch ba cây đũa phép khỏi tay Harry, Ron và Hermione! 2. Thay vì bắt trói kẻ vượt ngục, Lupin bước chậm rãi lại gần, chìa tay kéo Sirius Black đứng dậy rồi **ôm chặt ông ta như hai người anh em ruột vừa đoàn tụ sau 12 năm xa cách**! 3. Kinh hoàng trước cảnh thầy giáo đáng kính ôm kẻ giết người, **Hermione gào lên vạch trần bí mật lớn nhất cô giấu kín từ POA09**: rằng Lupin đã giúp Black đột nhập lâu đài — và **THẦY ẤY LÀ MỘT NGƯỜI SÓI (`werewolf`)!** 4. Thay vì nổi giận hay chối cãi, Lupin bình thản mỉm cười ghi nhận sự sắc sảo của Hermione, đồng thời **chủ động trả lại sạch cả ba cây đũa phép cho Harry, Ron và Hermione** (chứng minh thiện ý tuyệt đối trước khi giải thích câu chuyện 12 năm ở đầu **POA18**!). | Lupin: Expelliarmus, brotherly embrace, quiet smile; hoàn toàn làm chủ nhịp độ và dùng sự tin cậy ("trả lại vũ khí") để hóa giải cơn hoảng loạn. Hermione: you've been helping him, he's a werewolf!; vỡ òa toàn bộ lý trí phòng vệ khi niềm tin vào người thầy bị phản bội bề mặt! | Cái ôm anh em ruột; tố cáo Người sói (werewolf); trả lại ba cây đũa phép. | Tâm lý: Cú đảo ngược kép liên hoàn khép lại chương 17 ở độ căng hoàn hảo — độc giả cùng lúc đối mặt *hai* cú phản bội giả (mèo Crookshanks + thầy Lupin!) ngay trước khi toàn bộ sự thật lật ngược 180 độ qua lời kể ở POA18–19! Chi tiết đắt giá: Hành động **chủ động trả lại vũ khí cho học sinh** đối lập trực tiếp với cơn giận mù quáng của Snape ở cuối POA18. Đối chiếu: T1 Lupin trả lại đủ 3 cây đũa ngay sau lời tố cáo của Hermione; T4 đẩy nhanh thẳng sang màn đối chất giữa bốn người lớn và cắt màn *Expelliarmus* trả lại đũa tinh tế. |

```yaml
b3_ch17_forensics:
  date: "Tối Thứ Hai 1994-06-06 (liền mạch ngay sau tiếng rìu ở Ch.16)"
  spells_and_props: ["Expelliarmus (Sirius dùng đũa Ron & Lupin)", "Mấu sần gốc Cây Liễu Roi", "Áo khoác Tàng hình bỏ quên", "Giường bốn cột đổ nát Lều Hét"]
  key_reveals: "Con chó đen = Sirius Black (Animagus); Crookshanks hợp tác trung thành với Sirius; Remus Lupin là bạn thân của Sirius VÀ là Người sói (bị Hermione phanh phui công khai!)."
  knowledge_gate_unlocks: "KG_POA17_01 (Con chó đen là Sirius Black Animagus, Ron gãy chân, Crookshanks biết bấm mấu Liễu Roi & bảo vệ Sirius, Lupin ôm Sirius và bị lộ thân phận Người sói)."
  butterfly_hooks: "Việc bỏ quên Áo khoác Tàng hình ngay gốc Liễu Roi tạo điều kiện trực tiếp để Snape nhặt lấy và lẻn vào nghe lỏm trong Lều Hét ở cuối POA18!"
  t4_divergence: "Cướp câu thoại huyền thoại của Ron ('phải giết cả tụi này trước!') trao sang cho Hermione; cắt màn đánh vật giành đũa và cắt màn Crookshanks nhảy chắn ngực Sirius."
  t5_status: "Chưa chính thức gia hạn Mùa 3 (tiền kỳ Toby Britton tháng 12/2026, dự kiến quay 2027)."
```

---

<a id="s19"></a>
<!-- ==================== [19] SOURCE: 07_timeline_arcs/b3_poa/ch18.md ==================== -->
```yaml
shard_id: "b3_poa_ch18"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 18
title_en: "Moony, Wormtail, Padfoot, and Prongs"
title_vi_lylan: "Mơ Mộng Ngớ Ngẩn, Đuôi Trùn, Chân Nhồi Bông và Gạc Nai"
date_window: "Đêm 1994-06-06 (tiếp nối liền mạch ngay sau Ch.17 bên trong Lều Hét)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đêm 1994-06-06 (đúng kỳ trăng tròn!): Hermione công bố phát hiện Lupin là Người sói từ bài luận trang 394 của Snape (Ch.09)."
  - "Giải mã trọn bộ thân phận nhóm Đạo tặc: Remus Lupin (Moony), Peter Pettigrew (Wormtail / chuột), Sirius Black (Padfoot / chó đen), James Potter (Prongs / hươu)."
  - "Xác nhận nguồn gốc Cây Liễu Roi và Lều Hét (xây trồng riêng cho Lupin thời đi học); lần đầu gọi đúng tên chính thức Thuốc Bả sói (Wolfsbane Potion)."
  - "Giải mã món nợ cứu mạng James–Snape (từ Q1 Ch.17) và sự xuất hiện đột ngột của Snape từ dưới Áo khoác Tàng hình."
  - "Khóa thông tin: Cả phòng đều quên mất đêm 06/06 là đêm trăng tròn và Lupin CHƯA uống cốc Thuốc Bả sói Snape vừa mang lên văn phòng!"
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Hermione bóc trần thân phận Người sói và tên chính thức Thuốc Bả sói (06/06, đêm) | Sau khoảnh khắc Lupin ôm chầm Sirius và trả lại đũa cho bộ ba cuối Ch.17, Hermione khẳng định cô đã giải ra thân phận Người sói của Lupin từ tận bài luận trang 394 của Snape (ghép đủ ba dữ kiện: chu kỳ ốm đúng ngày trăng tròn, Ông Kẹ hóa quả cầu trăng trắng, và chiếc cốc thuốc bốc khói Snape đích thân pha). Lupin mỉm cười tán thưởng cô là phù thủy thông minh nhất lứa tuổi rồi xác nhận lần đầu tên chính thức của loại thuốc mới phát minh giúp giữ lý trí khi hóa sói: Thuốc Bả sói (Wolfsbane Potion). | Hermione: full moon, Snape's essay, Wolfsbane Potion; lý luận chứng cứ lạnh lùng mạch lạc giữa căng thẳng. Lupin: cleverest witch of your age, quiet resignation; bình thản đón nhận bí mật đời mình bị phơi bày. | Thuốc Bả sói (Wolfsbane Potion — lần đầu định danh chính thức); chu kỳ trăng tròn; phù thủy thông minh nhất lứa tuổi. | Đóng khóa gọn gàng toàn bộ chuỗi manh mối kéo dài suốt Ch.07–Ch.09. Đồng thời cho thấy tài năng chế dược phi thường của Severus Snape — người đã âm thầm pha chế đều đặn mỗi tháng loại thuốc cực khó và đắt đỏ cho kẻ thù cũ của mình. |
| 2. Quá khứ bị cắn, Cây Liễu Roi và bí mật ngôi nhà Lều Hét | Lupin kể lại tuổi thơ bất hạnh bị một Người sói cắn lúc còn nhỏ (chưa nêu tên kẻ cắn — tới Q6 mới lộ đó là Fenrir Greyback!), tưởng vĩnh viễn mất cơ hội tới trường cho tới khi cụ Dumbledore lên làm Hiệu trưởng và đề ra phương án nhân văn: trồng Cây Liễu Roi chặn miệng đường hầm bí mật dẫn thẳng tới căn nhà gỗ ở rìa Hogsmeade (Lều Hét). Mỗi đêm trăng tròn, bà Pomfrey đưa Lupin xuống đây tự nhốt mình; tiếng gào rú cào xé vì đau đớn đã tạo nên tin đồn dân làng coi Lều Hét là ngôi nhà ma ám khủng khiếp nhất nước Anh (cụ Dumbledore cố tình khuyến khích tin đồn đó để giữ an toàn!). | Lupin: Dumbledore's kindness, howling at myself, haunted; điềm đạm pha nỗi cô đơn sâu thẳm nhiều năm bị xã hội kỳ thị. | Trồng Cây Liễu Roi; ngôi nhà ma ám nhất nước Anh; tiếng gào xé thịt; lòng nhân từ của Dumbledore. | Lời giải đáp xuất sắc hợp nhất cùng lúc hai địa danh bí ẩn nhất Q2–Q3 (Cây Liễu Roi và Lều Hét) vào chung một câu chuyện đầy tính nhân văn. Cũng cho thấy sự tinh tế quản trị của Dumbledore khi biến tin đồn ma ám thành hàng rào bảo vệ tự nhiên không cần bạo lực. |
| 3. Nguồn gốc bốn kẻ Đạo tặc: ba năm tự luyện Hóa thú sư bất hợp pháp | Bất chấp nỗ lực giấu kín, ba người bạn thân nhất của Lupin ở Gryffindor (James Potter, Sirius Black, Peter Pettigrew) vẫn phát hiện sự thật vào năm hai. Thay vì sợ hãi xa lánh, cả ba mất gần ba năm bí mật tự luyện phép biến hình cực khó để trở thành Hóa thú sư bất hợp pháp (unregistered Animagi) vào năm năm nhằm đi cùng bầu bạn với Lupin (vì Người sói chỉ nguy hiểm với con người, không tấn công động vật cỡ lớn!): James hóa Hươu (Prongs / Gạc Nai), Sirius hóa Chó đen lớn (Padfoot / Chân Nhồi Bông), còn Peter hóa Chuột (Wormtail / Đuôi Trùn — lách qua nhánh Cây Liễu Roi nhấn vào cái mấu làm cây đứng im!). Bốn người tự lập Tấm bản đồ đạo tặc sau những đêm rong ruổi khắp trường và làng Hogsmeade. | Lupin: unregistered Animagi, huge black dog, stag, rat, ashamed of betraying Dumbledore's trust; đan xen niềm tự hào tình bạn với sự day dứt tội lỗi vì từng liều lĩnh suýt làm hại người ngoài. Sirius: grim urgency, let's finish it; sốt ruột muốn sang phần đối chất con chuột. | Hóa thú sư bất hợp pháp (unregistered Animagi); Gạc Nai (Prongs); Chân Nhồi Bông (Padfoot); Đuôi Trùn (Wormtail); Mơ Mộng Ngớ Ngẩn (Moony). | Một trong những chương mở rộng thế giới quan sâu sắc nhất cả bảy tập sách — biến bốn cái tên tinh nghịch trên mảnh giấy da thành biểu tượng bất tử về tình bạn, sự trung thành và sự phản bội. Khác biệt cực lớn T1 vs T4: bản điện ảnh 2004 cắt sạch 100 phần trăm toàn bộ câu chuyện nguồn gốc nhóm Đạo tặc này (khán giả chỉ xem phim hoàn toàn không biết ai đã tạo ra Tấm bản đồ đạo tặc, vì sao Cây Liễu Roi tồn tại, hay vì sao cha Harry lại có biệt danh Gạc Nai!). |
| 4. Trò đùa chết người với Snape và giải mã món nợ Q1 Ch.17 | Để giải thích vì sao Snape căm ghét họ thấu xương, Lupin thuật lại biến cố năm 16 tuổi: Snape khi đó nghi ngờ sự vắng mặt định kỳ của Lupin nên tìm cách theo dõi đường hầm. Sirius (vốn nóng nảy và coi thường nguy hiểm thời trẻ) đã cố ý lừa chỉ cho Snape cách bấm vào mấu gốc Cây Liễu Roi để vào hầm đúng đêm trăng tròn. Hay tin, James Potter lập tức liều mạng lao vào kéo Snape trở ra ngay trước khi đối mặt Lupin hóa sói — nhưng từ đó Snape biết rõ bí mật Người sói của Lupin (bị Dumbledore cấm tiết lộ) và không bao giờ tha thứ cho cả món nợ cứu mạng của James lẫn trò ác ý của Sirius. | Lupin: dangerous prank, saved his life, never forgave; công tâm không bênh vực lỗi sai thời trẻ của bạn. Sirius: served him right, unrepentant; giữ nguyên nét bốc đồng cố chấp không chịu hối lỗi với Snape! | Trò đùa chết người; món nợ cứu mạng (life debt); bấm mấu gốc cây; mối thù học đường. | Khép kín gọn gàng câu bỏ ngỏ từ tận Q1 Ch.17 (khi Dumbledore nói James từng cứu mạng Snape). Đồng thời khắc họa chiều sâu đa diện rất thật của Sirius Black: ông là người cha đỡ đầu hết lòng vì Harry nhưng đồng thời vẫn mang tì vết tàn nhẫn, thiếu ân hận khi nhắc tới việc từng suýt hại chết Snape năm 16 tuổi! |
| 5. Snape vén Áo khoác Tàng hình và trói cứng Lupin (06/06, đêm) | Đúng lúc Lupin khẳng định trên Tấm bản đồ đã thấy rõ Peter Pettigrew còn sống đang nằm trên tay Ron, không khí căn phòng đột ngột xoay chuyển: chiếc Áo khoác Tàng hình (bỏ quên gốc Liễu Roi ở Ch.17!) bị giật tung lên để lộ Severus Snape chĩa thẳng đũa phép với gương mặt rực lửa thù hận. Snape giải thích lý do tìm tới nơi: mang cốc Thuốc Bả sói tới văn phòng Lupin, thấy Tấm bản đồ mở sẵn chỉ thẳng lối xuống gốc Liễu Roi! Bất chấp lời cảnh báo của Lupin, Snape bắn dây thừng phép thuật trói chặt miệng và tay chân Lupin, đắc thắng tuyên bố sẽ tự tay giải cả Sirius lẫn Lupin lên giao cho Giám ngục Azkaban. | Snape: Vengeance is very sweet, Dementors, forgot your potion; mất hẳn vẻ lạnh lùng kiềm chế thường ngày, bùng nổ cơn hả hê cay nghiệt tích tụ 15 năm. Lupin: muffled plea; bất lực bị khóa miệng ngay sát giờ trăng tròn! | Áo khoác Tàng hình bỏ quên; quên uống Thuốc Bả sói; dây thừng phép thuật; sự ngọt ngào của báo thù. | Hai quả bom hẹn giờ nổ cùng một nhịp: (1) tiết lộ tình cờ nhưng chí mạng của Snape rằng Lupin ĐÃ QUÊN UỐNG Thuốc Bả sói ngay đúng đêm trăng tròn hôm nay (Ch.20!); (2) cơn thù hận mù quáng khiến Snape từ chối nghe bất kỳ lời giải thích nào, buộc Harry, Ron và Hermione phải tấn công chính giáo sư mình ở đầu Ch.19! |

---

<a id="s20"></a>
<!-- ==================== [20] SOURCE: 07_timeline_arcs/b3_poa/ch19.md ==================== -->
---
shard_id: "b3_poa_ch19"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH19

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch20"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 20
title_en: "The Dementor's Kiss"
title_vi_lylan: "Cái hôn của Giám ngục"
date_window: "Đêm 1994-06-06 (đường hầm dưới Liễu Roi -> bãi cỏ khuôn viên -> bờ Hồ Đen)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đêm 1994-06-06: Cả đoàn chui khỏi đường hầm Liễu Roi; Sirius ngỏ lời mời Harry về sống cùng."
  - "Ánh trăng tròn ló khỏi mây -> Lupin hóa Người sói -> Pettigrew giật đũa Lupin bắn ngất Ron và Crookshanks rồi hóa chuột trốn thoát (ứng nghiệm tiên tri Trelawney Ch.16!)."
  - "Sirius hóa chó đen kéo Người sói Lupin rời khỏi nhóm trẻ con rồi bị thương chạy ra bờ Hồ Đen."
  - "Khoảng 100 Giám ngục bao vây Harry, Hermione và Sirius tại bờ hồ -> một Thần Hộ mệnh hình Con Hươu bạc từ bờ bên kia cứu mạng cả ba."
  - "Khóa thông tin: Trước khi ngất, Harry tin chắc bóng người cứu mạng bên kia hồ là cha mình (James Potter) — cú đảo chiều vòng lặp thời gian chỉ lộ ở Ch.21."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Đường hầm trở về và lời mời gia đình của Sirius | Cả đoàn nối hàng chui ngược đường hầm: Crookshanks dẫn đầu nhấn mấu gốc Cây Liễu Roi, Lupin–Pettigrew–Ron bị xích ngang khó nhọc bước đi, Sirius điều khiển thân thể lơ lửng của Snape (cố tình mặc kệ đầu Snape va cồm cộp liên tục vào trần hầm thấp!), còn Harry và Hermione theo sát. Ra tới bãi cỏ đêm thoáng đãng, Sirius lúng túng nhưng chân thành ngỏ lời mời Harry rời nhà Dursley về sống chung ngay sau khi ông được minh oan — Harry lập tức vỡ òa hạnh phúc hỏi ngay khi nào có thể chuyển tới. | Sirius: godfather, want a different home, hesitant hope; gượng gạo sau 12 năm xa cách tình thân nhưng tràn đầy khao khát bù đắp. Harry: are you mad, when can I move in; niềm vui bùng nổ hiếm hoi nhất suốt ba tập đầu. | Cha đỡ đầu; mái nhà mới; rời nhà Dursley; đầu Snape đập trần hầm. | Điểm đẩy cảm xúc có chủ đích (emotional peak before disaster): Rowling cố tình đẩy Harry tới sát khoảnh khắc chạm tay vào giấc mơ lớn nhất đời mình (có một gia đình phù thủy thật sự) chỉ để giáng cú sụp đổ tàn nhẫn ngay hai phút sau khi mây tản ra! Chi tiết Sirius cố ý để đầu Snape cụng trần hầm tiếp tục nhắc nét tính cách bốc đồng chưa hoàn toàn trưởng thành của ông. |
| 2. Ánh trăng tròn ló rạng và cuộc đào tẩu của Pettigrew | Đúng lúc bầu trời quang mây để lộ mặt trăng tròn sáng vằng vặc, Hermione kêu thét sực nhớ thầy Lupin chưa uống Thuốc Bả sói tối nay. Lupin lập tức co cứng, gầm gừ biến hình thành một con Người sói lông lá dữ tợn mang hình hài gần giống sói lớn đi bốn chân. Lợi dụng giây phút hỗn loạn khi Sirius phải lao tới cản Lupin, Pettigrew vồ lấy cây đũa rơi của Lupin, bắn choáng đánh ngất cả Ron lẫn Crookshanks (chặt đứt xiềng), rồi lập tức hóa thành con chuột nhỏ biến mất vào bãi cỏ đêm — ứng nghiệm hoàn hảo lời tiên tri thật của giáo sư Trelawney từ Ch.16! | Hermione: the moon, didn't take his potion; phản ứng nhận thức nhanh nhưng quá trễ để đảo ngược sinh học. Sirius: run, transform; bản năng bảo vệ con đỡ đầu lấn át sự an toàn bản thân. | Trăng tròn lộ mây; hóa Người sói; giật đũa phép; hóa chuột trốn thoát; ứng nghiệm tiên tri. | Hai khác biệt cực quan trọng giữa T1 và T4: (1) trong sách gốc T1, Người sói mang hình dáng giống loài sói lớn khó phân biệt nếu không rành năm dấu hiệu nhỏ, còn phim T4 thiết kế sinh vật cao gầy trụi lông đứng hai chân; (2) trong sách T1, Pettigrew đánh ngất cả Ron và Crookshanks trước khi trốn, còn ở phim T4 hắn biến thẳng thành chuột mà không làm hại ai. |
| 3. Cuộc chiến chó đen – Người sói và bãi cỏ nơi Snape vẫn bất tỉnh | Sirius lập tức hóa thành con chó đen khổng lồ lao vào quần thảo, kéo Người sói Lupin lăn sâu về phía bìa Rừng Cấm để giữ an toàn cho nhóm học sinh. Bỏ lại Ron đang bất tỉnh và cơ thể Snape vẫn nằm im lìm bất động trên bãi cỏ, Harry và Hermione chạy men theo tiếng tru gầm và vết máu tìm Sirius tới tận bờ Hồ Đen, bắt gặp ông vừa biến lại dạng người nằm kiệt sức cạnh mép nước. | Harry: Sirius, follow him; không màng nguy hiểm đuổi theo điểm tựa gia đình duy nhất vừa tìm thấy. | Chó đen quần thảo Người sói; bờ Hồ Đen; bỏ lại phía sau. | Đính chính canon cực lớn giữa sách và phim: cảnh nổi tiếng trong phim T4 nơi thầy Snape tỉnh dậy đứng dang hai tay chắn trước mặt Harry, Ron và Hermione bảo vệ học trò khỏi Người sói Lupin là 100 phần trăm sáng tạo thêm của bản điện ảnh — trong sách gốc T1, Snape hoàn toàn bất tỉnh từ Ch.19 cho tới tận cuối Ch.20 nên không bao giờ chứng kiến cuộc biến hình hay cứu nhóm học sinh! Đồng thời ở sách T1, cả Harry lẫn Hermione cùng chạy ra bờ hồ chứ không phải một mình Harry. |
| 4. Một trăm Giám ngục và khoảnh khắc nhìn dưới lớp mũ trùm | Một luồng gió lạnh cắt thịt ập tới từ mặt hồ: khoảng một trăm Giám ngục Azkaban ào ạt sà xuống vây chặt Harry, Hermione và Sirius. Cố gắng tuyệt vọng tập trung vào ký ức về việc sống chung cùng Sirius, Harry niệm Expecto Patronum nhưng chỉ tạo được màn sương bạc mỏng nhanh chóng tan rã trước số lượng áp đảo. Hermione và Sirius lần lượt ngất xỉu. Một Giám ngục hạ mũ trùm cúi xuống ghì cổ Harry ngửa mặt lên: giữa hơi thở hôi thối và tiếng mẹ gào thét bên tai, cậu nhìn thẳng vào khoảng da xám không mắt cùng chiếc hố miệng đen ngòm đang chuẩn bị thực hiện Cái hôn của Giám ngục. | Harry (nội tâm): live with Sirius, putrid breath, mother's last scream; ý chí sinh tồn bị nghiền nát dần bởi tuyệt vọng. | Cái hôn của Giám ngục (Dementor's Kiss); trăm tên Giám ngục; hơi thở hôi thối; hố miệng đen không mắt; dưới lớp mũ trùm. | Chi tiết độc nhất vô nhị mà các nhà nghiên cứu HP thường nhấn mạnh: ngoài việc là người duy nhất sống sót sau Lời nguyền Chết chóc, Harry tại Chương 20 còn là người duy nhất được biết tới trong chính sử từng tận mắt nhìn thấy khuôn mặt thật bên dưới lớp mũ trùm của một Giám ngục chuẩn bị hút hồn mà vẫn sống sót kể lại! |
| 5. Con Hươu bạc bên kia bờ hồ và ảo giác về người cha | Ngay giây cuối cùng trước khi linh hồn bị rút cạn, một luồng ánh sáng trắng bạc chói lòa rực lên từ phía bờ đối diện Hồ Đen: một thực thể Thần Hộ mệnh rạng ngời hình Con Hươu đực (Stag) phi nước đại ngang mặt nước, cúi cặp gạc sáng rực húc tan tác toàn bộ bầy Giám ngục! Khi Con Hươu quay lại đứng kiêu hãnh bên bờ đối diện ngay cạnh một bóng người mờ ảo đang gọi nó về, Harry — trước khi chìm vào bóng tối bất tỉnh — tin chắc chắn rằng người vừa hiện về cứu mạng mình chính là cha cậu, James Potter. | Harry (nội tâm trước khi ngất): Prongs, my dad; niềm tin mong manh về sự bảo hộ từ người cha đã khuất trước cú lật nhận thức ở Ch.21. | Con Hươu bạc (silver Stag); cặp gạc rực sáng; bóng người bên kia hồ; Gạc Nai (Prongs). | Khoảnh khắc mở khóa biểu tượng xuyên suốt nửa sau toàn bộ series: hình tượng Con Hươu bạc (Prongs — trùng khớp hình thái Hóa thú sư của James Potter) trở thành Thần Hộ mệnh vĩnh viễn của Harry, và câu đố "bóng người bên kia hồ là ai?" lập tức đẩy người đọc bước vào vòng lặp du hành thời gian ngoạn mục của Ch.21. |

---

<a id="s21"></a>
<!-- ==================== [21] SOURCE: 07_timeline_arcs/b3_poa/ch20.md ==================== -->
---
shard_id: "b3_poa_ch20"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH20

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch20"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 20
title_en: "The Dementor's Kiss"
title_vi_lylan: "Cái hôn của Giám ngục"
date_window: "Đêm 1994-06-06 (đường hầm dưới Liễu Roi -> bãi cỏ khuôn viên -> bờ Hồ Đen)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "Đêm 1994-06-06: Cả đoàn chui khỏi đường hầm Liễu Roi; Sirius ngỏ lời mời Harry về sống cùng."
  - "Ánh trăng tròn ló khỏi mây -> Lupin hóa Người sói -> Pettigrew giật đũa Lupin bắn ngất Ron và Crookshanks rồi hóa chuột trốn thoát (ứng nghiệm tiên tri Trelawney Ch.16!)."
  - "Sirius hóa chó đen kéo Người sói Lupin rời khỏi nhóm trẻ con rồi bị thương chạy ra bờ Hồ Đen."
  - "Khoảng 100 Giám ngục bao vây Harry, Hermione và Sirius tại bờ hồ -> một Thần Hộ mệnh hình Con Hươu bạc từ bờ bên kia cứu mạng cả ba."
  - "Khóa thông tin: Trước khi ngất, Harry tin chắc bóng người cứu mạng bên kia hồ là cha mình (James Potter) — cú đảo chiều vòng lặp thời gian chỉ lộ ở Ch.21."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Đường hầm trở về và lời mời gia đình của Sirius | Cả đoàn nối hàng chui ngược đường hầm: Crookshanks dẫn đầu nhấn mấu gốc Cây Liễu Roi, Lupin–Pettigrew–Ron bị xích ngang khó nhọc bước đi, Sirius điều khiển thân thể lơ lửng của Snape (cố tình mặc kệ đầu Snape va cồm cộp liên tục vào trần hầm thấp!), còn Harry và Hermione theo sát. Ra tới bãi cỏ đêm thoáng đãng, Sirius lúng túng nhưng chân thành ngỏ lời mời Harry rời nhà Dursley về sống chung ngay sau khi ông được minh oan — Harry lập tức vỡ òa hạnh phúc hỏi ngay khi nào có thể chuyển tới. | Sirius: godfather, want a different home, hesitant hope; gượng gạo sau 12 năm xa cách tình thân nhưng tràn đầy khao khát bù đắp. Harry: are you mad, when can I move in; niềm vui bùng nổ hiếm hoi nhất suốt ba tập đầu. | Cha đỡ đầu; mái nhà mới; rời nhà Dursley; đầu Snape đập trần hầm. | Điểm đẩy cảm xúc có chủ đích (emotional peak before disaster): Rowling cố tình đẩy Harry tới sát khoảnh khắc chạm tay vào giấc mơ lớn nhất đời mình (có một gia đình phù thủy thật sự) chỉ để giáng cú sụp đổ tàn nhẫn ngay hai phút sau khi mây tản ra! Chi tiết Sirius cố ý để đầu Snape cụng trần hầm tiếp tục nhắc nét tính cách bốc đồng chưa hoàn toàn trưởng thành của ông. |
| 2. Ánh trăng tròn ló rạng và cuộc đào tẩu của Pettigrew | Đúng lúc bầu trời quang mây để lộ mặt trăng tròn sáng vằng vặc, Hermione kêu thét sực nhớ thầy Lupin chưa uống Thuốc Bả sói tối nay. Lupin lập tức co cứng, gầm gừ biến hình thành một con Người sói lông lá dữ tợn mang hình hài gần giống sói lớn đi bốn chân. Lợi dụng giây phút hỗn loạn khi Sirius phải lao tới cản Lupin, Pettigrew vồ lấy cây đũa rơi của Lupin, bắn choáng đánh ngất cả Ron lẫn Crookshanks (chặt đứt xiềng), rồi lập tức hóa thành con chuột nhỏ biến mất vào bãi cỏ đêm — ứng nghiệm hoàn hảo lời tiên tri thật của giáo sư Trelawney từ Ch.16! | Hermione: the moon, didn't take his potion; phản ứng nhận thức nhanh nhưng quá trễ để đảo ngược sinh học. Sirius: run, transform; bản năng bảo vệ con đỡ đầu lấn át sự an toàn bản thân. | Trăng tròn lộ mây; hóa Người sói; giật đũa phép; hóa chuột trốn thoát; ứng nghiệm tiên tri. | Hai khác biệt cực quan trọng giữa T1 và T4: (1) trong sách gốc T1, Người sói mang hình dáng giống loài sói lớn khó phân biệt nếu không rành năm dấu hiệu nhỏ, còn phim T4 thiết kế sinh vật cao gầy trụi lông đứng hai chân; (2) trong sách T1, Pettigrew đánh ngất cả Ron và Crookshanks trước khi trốn, còn ở phim T4 hắn biến thẳng thành chuột mà không làm hại ai. |
| 3. Cuộc chiến chó đen – Người sói và bãi cỏ nơi Snape vẫn bất tỉnh | Sirius lập tức hóa thành con chó đen khổng lồ lao vào quần thảo, kéo Người sói Lupin lăn sâu về phía bìa Rừng Cấm để giữ an toàn cho nhóm học sinh. Bỏ lại Ron đang bất tỉnh và cơ thể Snape vẫn nằm im lìm bất động trên bãi cỏ, Harry và Hermione chạy men theo tiếng tru gầm và vết máu tìm Sirius tới tận bờ Hồ Đen, bắt gặp ông vừa biến lại dạng người nằm kiệt sức cạnh mép nước. | Harry: Sirius, follow him; không màng nguy hiểm đuổi theo điểm tựa gia đình duy nhất vừa tìm thấy. | Chó đen quần thảo Người sói; bờ Hồ Đen; bỏ lại phía sau. | Đính chính canon cực lớn giữa sách và phim: cảnh nổi tiếng trong phim T4 nơi thầy Snape tỉnh dậy đứng dang hai tay chắn trước mặt Harry, Ron và Hermione bảo vệ học trò khỏi Người sói Lupin là 100 phần trăm sáng tạo thêm của bản điện ảnh — trong sách gốc T1, Snape hoàn toàn bất tỉnh từ Ch.19 cho tới tận cuối Ch.20 nên không bao giờ chứng kiến cuộc biến hình hay cứu nhóm học sinh! Đồng thời ở sách T1, cả Harry lẫn Hermione cùng chạy ra bờ hồ chứ không phải một mình Harry. |
| 4. Một trăm Giám ngục và khoảnh khắc nhìn dưới lớp mũ trùm | Một luồng gió lạnh cắt thịt ập tới từ mặt hồ: khoảng một trăm Giám ngục Azkaban ào ạt sà xuống vây chặt Harry, Hermione và Sirius. Cố gắng tuyệt vọng tập trung vào ký ức về việc sống chung cùng Sirius, Harry niệm Expecto Patronum nhưng chỉ tạo được màn sương bạc mỏng nhanh chóng tan rã trước số lượng áp đảo. Hermione và Sirius lần lượt ngất xỉu. Một Giám ngục hạ mũ trùm cúi xuống ghì cổ Harry ngửa mặt lên: giữa hơi thở hôi thối và tiếng mẹ gào thét bên tai, cậu nhìn thẳng vào khoảng da xám không mắt cùng chiếc hố miệng đen ngòm đang chuẩn bị thực hiện Cái hôn của Giám ngục. | Harry (nội tâm): live with Sirius, putrid breath, mother's last scream; ý chí sinh tồn bị nghiền nát dần bởi tuyệt vọng. | Cái hôn của Giám ngục (Dementor's Kiss); trăm tên Giám ngục; hơi thở hôi thối; hố miệng đen không mắt; dưới lớp mũ trùm. | Chi tiết độc nhất vô nhị mà các nhà nghiên cứu HP thường nhấn mạnh: ngoài việc là người duy nhất sống sót sau Lời nguyền Chết chóc, Harry tại Chương 20 còn là người duy nhất được biết tới trong chính sử từng tận mắt nhìn thấy khuôn mặt thật bên dưới lớp mũ trùm của một Giám ngục chuẩn bị hút hồn mà vẫn sống sót kể lại! |
| 5. Con Hươu bạc bên kia bờ hồ và ảo giác về người cha | Ngay giây cuối cùng trước khi linh hồn bị rút cạn, một luồng ánh sáng trắng bạc chói lòa rực lên từ phía bờ đối diện Hồ Đen: một thực thể Thần Hộ mệnh rạng ngời hình Con Hươu đực (Stag) phi nước đại ngang mặt nước, cúi cặp gạc sáng rực húc tan tác toàn bộ bầy Giám ngục! Khi Con Hươu quay lại đứng kiêu hãnh bên bờ đối diện ngay cạnh một bóng người mờ ảo đang gọi nó về, Harry — trước khi chìm vào bóng tối bất tỉnh — tin chắc chắn rằng người vừa hiện về cứu mạng mình chính là cha cậu, James Potter. | Harry (nội tâm trước khi ngất): Prongs, my dad; niềm tin mong manh về sự bảo hộ từ người cha đã khuất trước cú lật nhận thức ở Ch.21. | Con Hươu bạc (silver Stag); cặp gạc rực sáng; bóng người bên kia hồ; Gạc Nai (Prongs). | Khoảnh khắc mở khóa biểu tượng xuyên suốt nửa sau toàn bộ series: hình tượng Con Hươu bạc (Prongs — trùng khớp hình thái Hóa thú sư của James Potter) trở thành Thần Hộ mệnh vĩnh viễn của Harry, và câu đố "bóng người bên kia hồ là ai?" lập tức đẩy người đọc bước vào vòng lặp du hành thời gian ngoạn mục của Ch.21. |

---

<a id="s22"></a>
<!-- ==================== [22] SOURCE: 07_timeline_arcs/b3_poa/ch21.md ==================== -->
---
shard_id: "b3_poa_ch21"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH21

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`
```yaml
shard_id: "b3_poa_ch21"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 21
title_en: "Hermione's Secret"
title_vi_lylan: "Bí mật của Hermione"
date_window: "1994-06-06, 23:55 -> quay ngược 3 giờ về ~20:55 cùng ngày -> trở về Bệnh thất lúc 23:55"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1994-06-06 ~23:55: Harry và Hermione tỉnh dậy ở Bệnh thất (Ron vẫn bất tỉnh); Snape và Fudge từ chối tin lời khai về Pettigrew."
  - "23:55: Dumbledore gợi ý cứu nhiều hơn một mạng vô tội, báo Sirius bị giam tại văn phòng Flitwick (tầng 7, cửa sổ thứ 13 bên phải Tháp Tây) và dặn xoay đúng 3 vòng."
  - "~20:55 -> 23:55 (vòng lặp thời gian khép kín): Giải cứu Buckbeak khỏi Macnair, Harry tự phóng Thần Hộ mệnh Con Hươu bạc bên bờ Hồ Đen, Hermione mở khóa văn phòng Flitwick bằng Alohomora cứu Sirius cưỡi Buckbeak trốn thoát."
  - "Luật du hành thời gian Q3 (khác hẳn Q8 Cursed Child): Vòng lặp nhân quả khép kín một dòng thời gian duy nhất (Bootstrap Paradox), giới hạn an toàn tối đa ~5 giờ theo Pottermore."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Bệnh thất lúc nửa đêm: Snape, Fudge và lời gợi ý của Dumbledore (23:55) | Harry và Hermione tỉnh dậy trong Bệnh thất trong khi Ron vẫn nằm bất tỉnh sau cú đánh của Pettigrew. Fudge hớn hở hứa tặng Snape Huân chương Merlin nhờ bắt giữ Sirius Black và gọi Giám ngục tới thi hành Cái hôn ngay đêm nay. Bất chấp Harry và Hermione gào giải thích về Pettigrew, cả Fudge lẫn Snape đều gạt phắt (Snape cáo buộc họ bị trúng bùa Lú lẫn — Confundus!). Khi hai người lớn bước ra ngoài, cụ Dumbledore ở lại riêng, xác nhận tin lời họ nhưng không thể đơn phương đảo ngược lệnh Bộ. Cụ hạ giọng dặn mật lệnh ngắn gọn: cần thêm thời gian, Sirius bị nhốt tại văn phòng giáo sư Flitwick ở tầng 7 (cửa sổ thứ 13 tính từ bên phải Tháp Tây), nhấn mạnh luật cấm để ai nhìn thấy, xem đồng hồ báo 23:55 và dặn Hermione xoay đúng ba vòng trước khi khóa cửa ngoài. | Snape: Confunded, out of their minds, Merlin; kiên quyết bác bỏ sự thật vì mối thù và khát khao công trạng. Dumbledore: more time, thirteenth window, more than one innocent life, three turns; giọng trầm rành rọt như người đạo diễn nắm trọn cục diện mà vẫn giữ vỏ hợp pháp. | Cửa sổ thứ 13 bên phải Tháp Tây; văn phòng Flitwick (tầng 7); năm phút trước nửa đêm; xoay ba vòng; bùa Lú lẫn (Confundus). | Một trong những phân cảnh cho thấy nghệ thuật lách luật bậc thầy của Dumbledore: cụ không tự phá vỡ pháp lệnh Bộ mà trao tọa độ chính xác và khoảng cửa thời gian vừa đủ để hai học sinh hoàn tất giải cứu trong sự kín đáo tuyệt đối. Lưu ý đối chiếu T1 vs T4: trong sách gốc T1, Ron vẫn hôn mê bất tỉnh suốt màn xoay đồng hồ cát; còn bản phim T4 cho Ron tỉnh táo ngồi trên giường chứng kiến bạn biến mất. |
| 2. Chiếc Xoay Thời gian và cú nhảy về Sảnh Đón tiếp (~20:55) | Hermione lôi từ dưới cổ áo sợi dây chuyền vàng dài gắn chiếc đồng hồ cát nhỏ lấp lánh — chiếc Xoay Thời gian (Time-Turner) mà cô McGonagall phải viết thư cam kết với Bộ Pháp thuật xin cấp từ đầu năm để cô dự các tiết học trùng giờ. Cô tròng dây qua cổ cả hai rồi xoay đúng ba vòng. Phòng Bệnh thất tối tan biến trong cảm giác bay giật lùi tốc độ cao; khi tiếp đất, cả hai bất ngờ đứng giữa Sảnh Đón tiếp vắng tanh dưới ánh hoàng hôn vàng rực của khoảng 20:55 (tháng 6 ở Scotland mặt trời lặn rất muộn). Hermione giải thích nghiêm khắc quy tắc sống còn của du hành thời gian: tuyệt đối không để bản thể quá khứ nhìn thấy (từng có phù thủy phát điên tự giết mình vì tưởng có phép hắc ám). | Hermione: Time-Turner, McGonagall, must not be seen, three hours back; gấp gáp nhưng kỷ luật sắt đá trước luật ma thuật. Harry: completely bewildered, flying backward; tiếp nhận khái niệm hoàn toàn mới giữa áp lực thời gian. | Chiếc Xoay Thời gian (Time-Turner); đồng hồ cát nhỏ; ba giờ trước; quy tắc không được để nhìn thấy; Sảnh Đón tiếp. | Khác biệt vật lý quan trọng giữa T1 và T4: trong nguyên tác T1, chiếc Xoay Thời gian đưa cả hai xuất hiện thẳng tại Sảnh Đón tiếp (vị trí bản thể cũ ở đúng thời điểm 3 tiếng trước); còn ở phim T4 họ vẫn đứng nguyên trong Bệnh thất. Theo tư liệu mở rộng của J.K. Rowling (Saul Croaker, Sở Bí Mật), mỗi vòng xoay tương ứng chính xác 1 giờ và giới hạn an toàn tối đa là khoảng 5 giờ để tránh gây tổn hại không gian–thời gian. |
| 3. Giải cứu Bằng mã Buckbeak bên chòi Hagrid | Chạy xuống bìa rừng nấp gần chòi Hagrid, cả hai chứng kiến bản thể quá khứ của chính mình cùng Ron rời cửa sau chòi dưới Áo khoác Tàng hình ngay khi đoàn hành quyết (Dumbledore, Fudge, thành viên Ủy ban và đao phủ Walden Macnair) bước vào. Trong lúc Dumbledore khéo léo kéo dài thời gian bằng câu nhắc Macnair cũng cần ký biên bản hành quyết khiến tiếng bước chân dừng lại đúng tích tắc, Harry kéo dây thừng dẫn Buckbeak thoát vào sâu trong tán cây. Hai đứa nấp chờ bên rìa rừng và chứng kiến tiếng rìu Macnair chém giận dữ vào hàng rào khi thấy con vật biến mất (giải mã âm thanh kinh hoàng từng nghe ở Ch.16!), sau đó ẩn nấp trong chính căn chòi bỏ trống của Hagrid khi Người sói Lupin phóng ngang qua. | Dumbledore (vọng từ chòi): you need to sign too; câu nói tưởng như thủ tục hành chính nhưng cố tình câu đúng mấy giây sống còn cho Harry. Harry: heaved on the rope, quiet; hành động quyết đoán phối hợp ăn khớp cùng thời điểm. | Đao phủ Walden Macnair; biên bản ký tên; tiếng rìu chém hàng rào; chòi Hagrid trống. | Hai khác biệt kinh điển T1 vs T4 cần tách bạch rõ: trong bản phim 2004, Hermione ném vỏ ốc/đá xuyên cửa sổ chòi Hagrid báo động quá khứ và hú giả tiếng sói để dụ Người sói Lupin tránh xa Harry — cả hai hành động này đều KHÔNG hề có trong nguyên tác T1 (sách chỉ có hai đứa lẩn trốn yên lặng vào chòi Hagrid trống tránh sói!). |
| 4. Vòng lặp nhân quả bên Hồ Đen: Con Hươu bạc của chính Harry | Quan sát từ rìa rừng cảnh đoàn người rời khỏi gốc Cây Liễu Roi, Lupin hóa sói và Pettigrew chạy trốn (Hermione ngăn Harry lao ra bắt Pettigrew vì sẽ phá vỡ nguyên tắc ẩn thân!), Harry quyết định chạy tới bờ Hồ Đen để nhìn tận mắt người cha đã cứu mình. Đợi tới giây cuối khi thấy bản thể quá khứ sắp bị Giám ngục hút linh hồn mà chẳng hề có bóng ai xuất hiện, Harry đột ngột bừng tỉnh sự thật: người bên bờ hồ khi nãy không phải cha cậu, mà chính là bản thân cậu! Lao vọt ra mép nước với niềm tin tuyệt đối — bởi cậu biết mình làm được vì mình đã từng làm được rồi — Harry tung câu chú Expecto Patronum phóng ra Con Hươu bạc rạng rỡ đánh tan bầy Giám ngục. | Harry: wasn't my dad, saw myself, already done it; khoảnh khắc trưởng thành tâm lý đột biến khi bỏ kỳ vọng người cha cứu hộ để tự gánh vác số phận. Hermione: gasped realization; sững sờ trước sức mạnh phép thuật vượt xa chuẩn năm ba. | Vòng lặp nhân quả khép kín (Bootstrap Paradox); tự cứu chính mình; Gạc Nai (Prongs); niềm tin tuyệt đối. | Điểm sáng triết học và cấu trúc đỉnh cao của cả Quyển 3: khác với các truyện du hành thời gian tự mâu thuẫn, Ch.21 vận hành hoàn hảo theo nguyên lý tự nhất quán Novikov (một dòng thời gian duy nhất không rẽ nhánh — hoàn toàn đối lập với cơ chế đa dòng thời gian sau này của Q8 *Cursed Child*). Về mặt tâm lý, đây là nghi lễ trưởng thành then chốt nhất của Harry: không còn chờ một phép màu từ người cha đã khuất, cậu tự trở thành vị cứu tinh của chính mình. |
| 5. Bùa Alohomora tại cửa sổ tầng 7 và cuộc đào tẩu trên lưng Buckbeak (~23:45 -> 23:55) | Cưỡi Buckbeak bay vút lên tới đúng cửa sổ thứ 13 bên phải Tháp Tây (văn phòng giáo sư Flitwick ở tầng 7), Hermione dùng bùa mở khóa đơn giản Alohomora mở chốt cửa sổ. Sirius mừng rỡ nhảy lên lưng Buckbeak cùng hai đứa bay lên nóc Tháp Tây nói lời từ biệt ngắn gọn đầy xúc động (hứa sẽ sớm liên lạc lại!), rồi cưỡi Buckbeak vút bay vào bầu trời đêm tự do. Harry và Hermione phóng hết tốc lực chạy về hành lang Bệnh thất, trượt qua cánh cửa đúng giây Dumbledore bước ra khóa trái phòng sau khi gửi bản thể quá khứ của họ ngược dòng thời gian lúc 23:55. | Hermione: Alohomora; giải pháp tinh gọn không phô trương. Dumbledore: wide smile, well?; cái mỉm cười kín đáo dưới chòm râu bạc xác nhận kế hoạch toàn thắng. Sirius: we'll see each other again; ấm áp và tự do trở lại sau 13 năm tù đày. | Câu chú Alohomora (khác Bombarda ở T4!); đỉnh Tháp Tây; tự do trên lưng Bằng mã; khóa cửa Bệnh thất lúc 23:55. | Phân biệt sắc nét T1 vs T4: trong nguyên tác T1, Hermione chỉ niệm bùa Alohomora lặng lẽ mở cửa sổ văn phòng Flitwick; bản phim T4 đổi bối cảnh thành phòng giam sắt trên tháp cao và để Hermione dùng câu chú nổ *Bombarda* (sáng tạo bổ sung của bản điện ảnh 2004!) phá tung song sắt gây tiếng vang lớn. |

```yaml
b3_ch21_forensics:
  date: "1994-06-06 (23:55 -> quay ngược 3 giờ về ~20:55 -> kết thúc 23:55)"
  time_travel_rule: "Closed causal loop (Bootstrap Paradox / 1 dòng thời gian khép kín; 1 vòng = 1 giờ; giới hạn an toàn ~5 giờ)."
  cell_location: "Văn phòng giáo sư Flitwick, tầng 7, cửa sổ thứ 13 bên phải Tháp Tây."
  unlock_spell_diff: "T1: Alohomora (im lặng mở cửa sổ) vs T4: Bombarda (nổ phá chấn song sắt)."
  t4_inventions_removed_in_t1: ["Ron tỉnh xem xoay Time-Turner", "Ở nguyên trong Bệnh thất thay vì về Sảnh Đón tiếp", "Ném đá/vỏ ốc vào chòi Hagrid", "Hermione hú giả sói dụ Lupin", "Câu chú Bombarda"]
```

---

<a id="s23"></a>
<!-- ==================== [23] SOURCE: 07_timeline_arcs/b3_poa/ch22.md ==================== -->
---
shard_id: "b3_poa_ch22"
scope: "ON_DEMAND"
format: "BEAT_LEVEL_SCENE_GRAPH"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
triggers: ["<TODO>"]
timeline_locks: ["<TODO>"]
---

# B3_POA_CH22

## BEAT_01
- **datetime_and_zone:** `<TODO>`
- **participants_and_availability:** `<TODO>`
- **beat_progression:** `<TODO>`
- **key_dialogue_anchors_en_lylan:** `<TODO>`
- **sensory_and_canon_comedy:** `<TODO>`
- **knowledge_gate_unlocks:** `<TODO>`
- **butterfly_hooks:** `<TODO>`
- **adaptation_diffs:** `<TODO>`

```yaml
shard_id: "b3_poa_ch22"
scope: "ON_DEMAND"
format: "ACADEMIC_SCENE_WITH_VOICEPRINT_AND_LEXICON"
chapter: 22
title_en: "Owl Post Again"
title_vi_lylan: "Lại hộp thư cú"
date_window: "1994-06-07 rạng sáng -> giữa tháng 06/1994 (kết quả thi) -> ~1994-06-18 (tàu Hogwarts Express & ga King's Cross)"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T4:WB-FILMS", "T5:HBO-SERIES"]
timeline_locks:
  - "1994-06-07 ~00:00: Fudge và Snape xông vào Bệnh thất sau khi Sirius trốn thoát; Snape mất bình tĩnh tố cáo Harry; Dumbledore nhắc không thể Độn thổ trong Hogwarts."
  - "1994-06-07 sáng: Snape cố ý 'lỡ miệng' tiết lộ bí mật Người sói của Lupin tại bàn Slytherin -> Lupin chủ động từ chức, trả lại Áo khoác Tàng hình và Bản đồ Đạo tặc cho Harry."
  - "1994-06-07: Dumbledore giải thích Món nợ sinh mạng (Pettigrew nợ Harry) và ý nghĩa Thần Hộ mệnh Gạc Nai (Prongs); nhắc Trelawney có tổng cộng 2 lời tiên tri thật."
  - "Giữa 06/1994: Hermione bỏ môn Muggle học & trả lại Xoay Thời gian cho McGonagall; công bố điểm thi (Percy đạt 12 N.E.W.T.); Gryffindor thắng Cúp Nhà năm thứ 3 liên tiếp."
  - "~1994-06-18 (trên tàu & ga King's Cross): Cú tí hon (về sau đặt tên Pigwidgeon) giao thư Sirius — xác nhận chính Sirius tặng Tia Chớp (nhờ Crookshanks gửi đơn rút vàng hầm riêng), tặng con cú cho Ron, ký đơn Hogsmeade; Harry dùng tin cha đỡ đầu vượt ngục răn đe dượng Vernon."
```

| Phân đoạn | Diễn biến & hành động chính | Vân tay thoại lõi (che tên vẫn nhận diện) | Từ khóa chuẩn Lý Lan & từ đắt giá | Tâm lý, bình luận & đối chiếu chuyển thể |
| :--- | :--- | :--- | :--- | :--- |
| 1. Cơn thịnh nộ mất kiểm soát của Snape tại Bệnh thất (rạng sáng 07/06) | Ron tỉnh dậy ngơ ngác không hiểu sao Harry và Hermione mới đứng bên giường giờ lại ở sát cửa. Chỉ vài phút sau, Fudge và Snape (giận dữ mất sạch tự chủ vì vừa vuột mất Huân chương Merlin Hạng Nhì Fudge hứa tặng!) ập vào Bệnh thất sau khi phát hiện Sirius biến mất khỏi phòng khóa kín. Snape gào thét đổ thẳng tội cho Harry; Dumbledore lạnh lùng cắt ngang bằng lý lẽ bất khả phản bác: không thể Độn thổ trong trường, còn trừ khi Snape cho rằng hai học trò có thể xuất hiện ở hai nơi cùng lúc, bằng không chẳng có lý do gì quấy rầy họ nữa! | Snape: Potter had something to do with it, foaming rage; bộc lộ sự suy sụp tâm lý hiếm hoi nhất cả series khi công trạng và mối thù cùng vụt mất. Dumbledore: two places at once, cannot Apparate; sắc sảo hài hước mỉa mai ngay trước mặt Bộ trưởng. Fudge: vanished into thin air, baffled; hoảng loạn mất mặt chính trị. | Hai nơi cùng một lúc; không thể Độn thổ trong Hogwarts; Huân chương Merlin Hạng Nhì; mất kiểm soát. | Cú lật mỉa mai tinh tế nhất chương cuối: ngay trước mắt Snape, Dumbledore nói thẳng câu mỉa mai "ở hai nơi cùng lúc" vốn là sự thật theo đúng nghĩa đen! Bản T4 cắt hoàn toàn màn Snape nổi điên mất tự chủ trong Bệnh thất, làm giảm rõ rệt động cơ trả đũa ngay sáng hôm sau của ông. |
| 2. Lời "lỡ miệng" của Snape và buổi chia tay giáo sư Lupin (07/06, sáng) | Sáng hôm sau tại bữa ăn sáng, Snape cố tình buột miệng làm lộ bí mật Người sói của giáo sư Lupin ngay tại bàn Slytherin. Trước khi thư phản đối phẫn nộ của phụ huynh kịp ập tới trường, Lupin chủ động nộp đơn từ chức để bảo vệ uy tín cho cụ Dumbledore. Harry chạy tới văn phòng gặp Lupin đang thu dọn chiếc bể Grindylow và hành lý; thầy vui vẻ trấn an Harry, đồng thời trao trả nguyên vẹn cả chiếc Áo khoác Tàng hình lẫn Tấm bản đồ đạo tặc (vì giờ không còn là giáo sư nên không cần tịch thu nữa!). | Lupin: parents will not want a werewolf, resigning, no longer your teacher; điềm đạm, tự trọng và nhẹ nhàng dù chịu bất công nặng nề. Harry: best teacher we've ever had; chân thành tiếc nuối thầy DADA giỏi nhất suốt bảy năm học. | Chủ động từ chức; trả lại Áo khoác Tàng hình & Bản đồ Đạo tặc; định kiến Người sói; lời nguyền ghế DADA. | Phơi bày chiều sâu thành kiến xã hội trong thế giới phù thủy (tạo tiền đề trực tiếp cho hoàn cảnh túng quẫn của Lupin ở Q5–Q6 và việc lời nguyền ghế giáo sư DADA một lần nữa ứng nghiệm chính xác sau đúng một năm!). Bản T4 giữ cảnh Lupin đóng gói từ chức và trả Bản đồ nhưng lược bỏ hành động trả lại Áo khoác Tàng hình lẫn nguyên do cụ thể Snape tung tin tại bàn ăn sáng. |
| 3. Bài giảng của Dumbledore: Món nợ sinh mạng và Gạc Nai (07/06) | Sau khi tiễn Lupin ra cổng trường, Harry tâm sự đầy dằn vặt với cụ Dumbledore rằng nếu đêm qua cậu không ngăn Sirius giết Pettigrew thì Voldemort đã không có đầy tớ giúp hồi sinh như lời tiên tri của Trelawney (Dumbledore mỉm cười ghi nhận tổng số lời tiên tri thật của bà vừa lên con số hai!). Dumbledore xoa dịu Harry bằng hai chân lý sâu sắc: (1) hành động cứu mạng Pettigrew đã tạo ra một Món nợ sinh mạng cổ xưa khiến tay sai của Voldemort giờ mắc nợ Harry; (2) Thần Hộ mệnh hình Con Hươu bạc chính là hiện thân của cha cậu — người đã khuất mà ta yêu thương không bao giờ thật sự rời xa ta. | Dumbledore: magic at its deepest, indebted to you, Prongs rode again, two real predictions; kết nối sâu giữa đạo đức nhân bản với quy luật ma thuật cổ đại. Harry: guilty doubt, comforted; được gỡ gánh nặng tự trách để bước sang tuổi 14. | Món nợ sinh mạng (Life Debt); ma thuật ở tầng sâu nhất; Gạc Nai lại phi nước đại (Prongs rode again); hai lời tiên tri thật. | Hai điểm neo mang tầm vóc toàn series bị bản phim T4 cắt hoàn toàn: (a) lời tiên báo chính xác về Món nợ sinh mạng sẽ cứu sống Harry tại hầm Phủ Malfoy (Q7 Ch.23); (b) sự gắn kết tâm linh giữa Harry và cha qua Thần Hộ mệnh Gạc Nai. |
| 4. Kết thúc năm học: trả Xoay Thời gian, kết quả thi và Cúp Nhà (giữa 06/1994) | Những ngày cuối học kỳ nhẹ nhàng và rực rỡ: Hagrid mừng ra mặt kể Buckbeak đã tự giật dây trốn thoát; Hermione quyết định bỏ thêm môn Muggle học (sau khi đã bỏ Tiên tri học ở Ch.15) để quay về lịch học bình thường và tự nguyện nộp trả chiếc Xoay Thời gian lại cho cô McGonagall. Kết quả thi công bố: cả ba đều vượt qua xuất sắc (Hermione dẫn đầu, Percy đạt 12 chứng chỉ N.E.W.T. ấn tượng, Fred và George chỉ đậu ít O.W.L. nhưng vẫn vô tư). Nhờ chiến thắng Cúp Quidditch trước Slytherin, nhà Gryffindor tiếp tục đoạt Cúp Nhà năm thứ ba liên tiếp. | Hermione: normal timetable again, relief; trút bỏ gánh nặng quá tải lớn nhất năm ba. Hagrid: pulled free, relieved wink; hớn hở giả ngây thơ trước phép màu cứu Buckbeak. | Nộp trả Xoay Thời gian; bỏ môn Muggle học; 12 bằng N.E.W.T. (Percy); Cúp Nhà lần thứ ba. | Khép gọn toàn bộ các sợi dây phụ học đường của năm học thứ ba — đồng thời cho thấy bước trưởng thành nội tâm quan trọng của Hermione khi chấp nhận giới hạn con người thay vì cố gắng ôm đồm mọi môn học hoàn hảo. |
| 5. Trên tàu về London: cú tí hon của Ron, bức thư Sirius và dượng Vernon (~18/06) | Trên chuyến tàu Hogwarts Express rời trường, một chú cú xám tí hon tăng động bay đâm sầm vào cửa kính mang lá thư của Sirius Black. Đọc lớn cho cả toa nghe, bức thư mở khóa ba món quà trọn vẹn: (1) Sirius xác nhận chính ông đã đặt mua cây Tia Chớp (nhờ Crookshanks mang đơn tới Bưu điện Cú dưới tên Harry nhưng rút vàng từ chính hầm Gringotts của Sirius — xem như bù quà cho 13 mùa sinh nhật!); (2) tặng chú cú nhỏ hiếu động này cho Ron đền con chuột cũ (Ron giơ chú cú ra cho Crookshanks ngửi kiểm duyệt một cách hài hước — về sau Ginny đặt tên là Pigwidgeon!); (3) đính kèm tờ giấy đồng ý cho phép Harry đi làng Hogsmeade có chữ ký của cha đỡ đầu (đủ sức thuyết phục cụ Dumbledore!). Khi tới ga King's Cross (nơi Ron hẹn mời Harry đi xem Cúp Quidditch Thế giới hè này!), trước bộ mặt cau có của dượng Vernon, Harry tủm tỉm thông báo mình có một người cha đỡ đầu vượt ngục mang án giết người rất thích giữ liên lạc để kiểm tra xem cậu có sống vui vẻ không! | Sirius (trong thư): thirteen birthdays' worth, my own vault, godfather permission; ấm áp, chu đáo, giữ đúng khí chất người giám hộ thật sự. Harry (với Vernon): convicted murderer, likes to keep in touch, check if I'm happy; hóm hỉnh tinh quái, lật ngược thế cờ ngay trước cổng ga. | Lại hộp thư cú (vòng tròn đối xứng với Ch.01); chú cú tí hon (tiền thân Pigwidgeon); quà bù 13 sinh nhật; chữ ký Hogsmeade; Cúp Quidditch Thế giới (mồi nối Q4!). | Thiết kế cấu trúc vòng tròn (ring composition) mẫu mực từ Ch.01 (*Hộp thư cú*) tới Ch.22 (*Lại hộp thư cú*): đầu sách Harry không có chữ ký đi Hogsmeade và sợ nhà Dursley; cuối sách cậu có chữ ký hợp pháp của cha đỡ đầu, bạn thân có thú cưng mới, còn dượng Vernon thì xanh mặt khiếp vía! Bản phim T4 cắt bỏ toàn bộ bức thư của Sirius, chú cú nhỏ của Ron, tờ giấy Hogsmeade lẫn màn dọa dượng Vernon, thay bằng khung hình đóng băng Harry cưỡi Firebolt bay vút thẳng vào ống kính. |
