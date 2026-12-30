---
shard_id: "idx_timeline_arcs"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
triggers: ["niên biểu", "chương", "Beat Card", "lời thoại", "cánh bướm", "bù trừ", "Q1", "Q2", "Q3", "Q4", "Q5", "Q6", "Q7", "Q8", "Fantastic Beasts", "TV HBO", "Ghost Plot"]
---

# MỤC LỤC BIÊN NIÊN SỬ, 199 CHƯƠNG BEAT-LEVEL & ĐA PHIÊN BẢN (`07_timeline_arcs/`)

## I. Các Tệp Tổng Quan, Hiệu Ứng Cánh Bướm & Chuyển Thể (7 tệp)
| Đường dẫn tệp | Nội dung & Khi nào nạp |
| :--- | :--- |
| `07_timeline_arcs/arc_master_chronology_990_2021.md` | Đại niên biểu 18 lát cắt lịch sử (`382 TCN → 2026+`) + khung ngày lễ thường niên Hogwarts. |
| `07_timeline_arcs/arc_butterfly_effect_and_compensation.md` | Lực đàn hồi thời gian, Cột mốc Cứng vs Điểm rẽ Mềm & Bảng nợ bù trừ khi người chơi cứu các NPC bi kịch (*Cedric, Sirius, Dumbledore, Moody, Dobby, Fred, Lupin, Tonks, Snape, Colin*). |
| `07_timeline_arcs/arc_fb_1_2_3.md` | Diễn biến chi tiết 3 phần *Fantastic Beasts* (1926 NY · 1927 Paris · 1932 Berlin/Bhutan) + đối chiếu Kịch bản gốc JKR vs bản chiếu rạp. |
| `07_timeline_arcs/arc_b8_cursed_child_optin.md` | Toàn bộ 4 Hồi *Cursed Child* (2017–2021), 2 dòng thời gian rẽ nhánh & đêm 31/10/1981 *(nếu bạn đã chạy `add_book8.py`, chuyển đọc qua `07_timeline_arcs/b8_cc/00_b8_cc_index.yaml` + 7 tệp `act1..4`)*. |
| `07_timeline_arcs/arc_tv_hbo_s1_2026.md` | Diễn biến & thay đổi riêng của loạt phim truyền hình *Harry Potter* (HBO Max, Mùa 1 phát sóng từ 25/12/2026 → 07/02/2027). |
| `07_timeline_arcs/arc_jkr_ghost_plots.md` | Kho "cốt truyện ma" bị cắt của JKR (*vụ bắt cóc Florean Fortescue, Mafalda Slytherin, Lily Moon, Dean Thomas*) dùng cho nhánh `Plot_Shift`. |
| `07_timeline_arcs/arc_adaptations_diff_matrix.md` | Bảng đối chiếu chi tiết *Sách gốc (`T1`)* vs *8 Phim WB (`T4`)* vs *TV HBO (`T5`)* vs *Kịch bản FB/Q8 (`T3`)* vs *Game (`T6`)*. |

## II. Quy Tắc Đọc 2 Nhịp Cho 199 Chương Truyện (`Beat-Level Scene Graph`)
> **Bước 1:** Mở đúng tệp chỉ mục `00_<book>_index.yaml` của năm học đang chơi để tra chính xác ngày (`DD/MM/YYYY`), tên chương và mã `beat_id`.
> **Bước 2:** Mở duy nhất tệp `chXX.md` tương ứng để lấy diễn biến từng nhịp, lời thoại mốc song ngữ EN/Lý Lan, tấu hài canon và điểm rẽ cánh bướm.

| Quyển | Năm học | Tệp Chỉ Mục Quyển (Mở trước!) | Phạm vi tệp Chương (Mở đúng 1 chương!) |
| :--- | :---: | :--- | :--- |
| **Q1 · Hòn đá Phù thủy** | `1991–1992` | `07_timeline_arcs/b1_ps/00_b1_ps_index.yaml` | `07_timeline_arcs/b1_ps/ch01.md` → `ch17.md` *(17 ch.)* |
| **Q2 · Phòng chứa Bí mật** | `1992–1993` | `07_timeline_arcs/b2_cos/00_b2_cos_index.yaml` | `07_timeline_arcs/b2_cos/ch01.md` → `ch18.md` *(18 ch.)* |
| **Q3 · Tên tù nhân ngục Azkaban** | `1993–1994` | `07_timeline_arcs/b3_poa/00_b3_poa_index.yaml` | `07_timeline_arcs/b3_poa/ch01.md` → `ch22.md` *(22 ch.)* |
| **Q4 · Chiếc cốc Lửa** | `1994–1995` | `07_timeline_arcs/b4_gof/00_b4_gof_index.yaml` | `07_timeline_arcs/b4_gof/ch01.md` → `ch37.md` *(37 ch.)* |
| **Q5 · Hội Phượng hoàng** | `1995–1996` | `07_timeline_arcs/b5_ootp/00_b5_ootp_index.yaml` | `07_timeline_arcs/b5_ootp/ch01.md` → `ch38.md` *(38 ch.)* |
| **Q6 · Hoàng tử Lai** | `1996–1997` | `07_timeline_arcs/b6_hbp/00_b6_hbp_index.yaml` | `07_timeline_arcs/b6_hbp/ch01.md` → `ch30.md` *(30 ch.)* |
| **Q7 · Bảo bối Tử thần** | `1997–1998` | `07_timeline_arcs/b7_dh/00_b7_dh_index.yaml` | `07_timeline_arcs/b7_dh/ch01.md` → `ch36.md` + `ch37_epilogue.md` *(37 tệp)* |
   | 07_timeline_arcs/b7_dh/00_b7_dh_index.yaml | FULL (36 chương + Vĩ thanh + 2 đề từ Aeschylus & William Penn). |
   | 07_timeline_arcs/b7_dh/ch01.md -> ch37.md | FULL chuẩn học thuật 4 tầng + Từ khóa Lý Lan + Dấu vân tay thoại (che tên nhận người). |
