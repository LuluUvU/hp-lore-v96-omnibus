---
shard_id: "idx_gates_and_sandbox"
scope: "ON_DEMAND"
era_lock: "ALL_ERAS"
triggers: ["spoiler gate", "Knowledge != Disclosure", "sinh tử", "skill band", "POV-GATE-3", "RU seal", "PLOT_UNLOCK", "/lens", "/dev", "/check"]
---

# MỤC LỤC CỔNG CHỐNG SPOILER, KHÓA KỸ NĂNG & MẬT MÃ NGA (`06_gates_and_guardrails/` + `99_engine_schemas/`)

| Đường dẫn tệp | Scope | Chức năng kiểm toán ngầm cho `<thinking_gate>` & `<knowledge_gate>` |
| :--- | :---: | :--- |
| `06_gates_and_guardrails/gate_knowledge_secrets_y1_y4.yaml` | `ON_DEMAND` | Khóa bí mật, dư luận công khai vs sự thật & `POV-GATE-3` cho Năm 1 → Năm 4 (1991–1995). |
| `06_gates_and_guardrails/gate_knowledge_secrets_y5_y7.yaml` | `ON_DEMAND` | Khóa bí mật 4 nấc Horcrux, Lời Tiên tri, Tủ Biến Mất, Bảo bối Tử thần, *Taboo*, lòng trung thành Snape (1995–1998). |
| `06_gates_and_guardrails/gate_knowledge_secrets_other_eras.yaml` | `ON_DEMAND` | Khóa kiến thức & tách nhánh thời gian (`TL0/TL1/TL2`) cho 1890s, 1926–1945, 1970s Marauders & 2017–2021 [Q8]. |
| `06_gates_and_guardrails/gate_death_and_availability_locks.yaml` | `ON_DEMAND` | Khóa chính xác ngày sinh, ngày mất, và trạng thái vắng mặt/giam giữ (Azkaban, St. Mungo, bỏ học, trốn truy nã). |
| `06_gates_and_guardrails/gate_skill_bands_and_spell_locks.yaml` | `ON_DEMAND` | Khóa bậc kỹ năng Năm 1–7, danh mục phép/độc dược vượt cấp, cái giá thể chất & phản phệ khi ép dùng phép không đũa. |
| `06_gates_and_guardrails/sealed_ru_n01.md` | `GM_SEALED_RU` | Chân tướng cốt truyện bí mật của chiến dịch (100％ Cyrillic — tuyệt đối cấm lộ trước ngưỡng `Proof_Lv`). |
| `06_gates_and_guardrails/sealed_ru_n02.md` | `GM_SEALED_RU` | Hồ sơ vụ án `Murder_19`, manh mối ẩn và tọa độ `T0_site` (100％ Cyrillic). |
| `99_engine_schemas/rp_structured_output_schema.json` | `ENGINE_REF` | JSON Schema đồng bộ 100％ với `RP_ENGINE v9.5_CORE` & 7 lệnh phẳng (`/inv /map /dev /lens /spark /lulu /check`). |
| `99_engine_schemas/external_lore_router_snippet.yaml` | `ENGINE_REF` | Khối `<external_lore_router>` 9 dòng dán vào `RP_ENGINE v9.5_CORE`. |
