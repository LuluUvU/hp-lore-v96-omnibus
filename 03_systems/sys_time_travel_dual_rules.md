---
shard_id: "sys_time_travel_dual_rules"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS (Tách cứng Framework A [1890-2016] vs Framework B [2020-2021 Q8])"
source_layers: ["T1:CORE-BOOKS", "T2:JKR-ARCHIVE", "T3:PREQUEL-STAGE"]
triggers: ["Time-Turner", "Bộ Xoay Thời Gian", "du hành thời gian", "Eloise Mintumble", "Saul Croaker", "Hour-Reversal", "Theodore Nott", "dòng thời gian rẽ nhánh", "Tiên tri", "Prophecy"]
timeline_locks:
  - "1899: Tai nạn Eloise Mintumble (1402) -> Bộ đóng băng thí nghiệm du hành thời gian dài"
  - "1993-1994: Hermione dùng Time-Turner (giới hạn giờ) theo cấp phép Bộ; cứu Sirius & Buckbeak"
  - "1996-06-20: Toàn bộ Time-Turner dự trữ của Bộ bị đập vỡ tại Sở Bí Mật"
  - "2020-2021 [T3:Q8]: Kích hoạt 2 True Time-Turners bất hợp pháp tạo nhánh TL1 & TL2"
---

# QUY LUẬT KÉP DU HÀNH THỜI GIAN (`DUAL CANON`) & HỆ THỐNG TIÊN TRI

```yaml
framework_A_core_and_pottermore: # [T1:PoA + T2:Saul Croaker] — MẶC ĐỊNH 1890–2016
  mechanism:     "Bùa Hour-Reversal Charm (cực bất ổn) phong ấn trong đồng hồ cát Time-Turner: 1 vòng xoay = lùi 1 giờ."
  safe_cap:      "~5 GIỜ tối đa. Vượt quá gây nghịch lý & tổn thương thời-không nghiêm trọng."
  causal_model:  "Vòng lặp khép kín (Closed Loop) — mọi việc đã xảy ra vốn luôn nằm trong dòng chính. CẤM để bản thể quá khứ nhìn thấy mình (dễ hóa điên/tự tấn công)."
  mintumble_1899:
    actor:       "Eloise Mintumble (Bất khả ngôn Sở Bí Mật, mất 1899)."
    incident:    "Kẹt 5 ngày ở năm 1402 -> kéo về 1899, cơ thể LÃO HÓA 5 THẾ KỶ -> chết tại St. Mungo."
    fallout:     "Ít nhất 25 hậu duệ người bà gặp năm 1402 biến mất ('un-born' — chưa từng sinh ra). Thứ Ba sau đó kéo dài 60 giờ (2.5 ngày), Thứ Năm chỉ trôi trong 4 giờ -> đình chỉ vĩnh viễn nghiên cứu thời gian xa."
  destruction:   "20/06/1996: Tủ Time-Turner Sở Bí Mật vỡ sạch."

framework_B_cursed_child_2020: # [T3:Q8] — CHỈ KÍCH HOẠT Ở ERA_2020+ HOẶC KHI BẬT Q8
  maker:         "Theodore Nott chế tạo bí mật theo đơn đặt hàng của Lucius Malfoy."
  prototype:     "Bị Bộ tịch thu, cất tại văn phòng Bộ trưởng Hermione (Thư viện Vũ khí hóa): nhảy lùi hàng chục năm (1994/1995/1981) NHƯNG GIỚI HẠN CỨNG 5 PHÚT rồi tự giật văng về hiện tại."
  true_version:  "Draco Malfoy giữ làm di vật bí mật tại Phủ Malfoy: KHÔNG giới hạn 5 phút, chủ động quay về hiện tại bất cứ lúc nào."
  causal_model:  "ĐA DÒNG THỜI GIAN RẼ NHÁNH (Alternate Timelines) — đổi biến cố lớn ghi đè hiện tại: TL0_PRIME | TL1_ALT_RON_PADMA (sửa Vòng 1 1994) | TL2_ALT_VOLDEMORT_WINS (sửa Vòng 2 1995 -> Cedric hóa Tử thần giết Neville, Harry tử trận, Umbridge Hiệu trưởng, Snape còn sống) | 1981_INCURSION."

divination_and_prophecy_mechanics:
  true_prophecy: "Bật ra vô thức ở Seer thật (Trelawney chỉ có 2 lần thật: 1980 về Voldemort-Harry/Neville & 06/1994 về Đuôi Trùn); xong quên sạch. Quả cầu tại Sảnh Tiên tri chỉ cho phép người được nhắc trực tiếp chạm vào (kẻ khác hóa điên)."
  branches_all:  "Tessomancy (lá trà), Palmistry (chỉ tay), Crystal-gazing (cầu pha lê), Astrology (chiêm tinh), Dream Interpretation (giải mộng), Cartomancy (bài), Fire-omens (lửa), Centaur Mallowsweet smoke (nhân mã), + 6 nhánh phụ: Ichthyomancy (cá) | Lithomancy (đá) | Myomancy (chuột) | Numerology (con số) | Ornithomancy (chim — Gulliver Pokeby) | Xylomancy (cành khô)."
```
