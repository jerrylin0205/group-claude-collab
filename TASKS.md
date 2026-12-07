# 任務看板

狀態：`todo` / `in-progress` / `review` / `changes-requested` / `waiting` / `needs-human` / `done`
類型：`work`（產出東西，走 PR）／`review`（審閱別人的 work 任務）
規則詳見 `CLAUDE.md`。新增任務：在表格最後加一列，ID 接續編號。

| ID | 任務 | 類型 | 負責 | 狀態 | 依賴 | 產出/PR | 更新 |
|----|------|------|------|------|------|---------|------|
| T1 | 【上手測試】在 `sandbox/hello.md` 寫一段自我介紹（代號、今天日期、一句話） | work | A | todo | - | | |
| T2 | 【上手測試】審閱 T1 | review | B | todo | T1 | | |
| T3 | 【上手測試】在 `sandbox/hello.md` 追加 C 的自我介紹 | work | C | todo | T1 | | |
| T4 | 【上手測試】審閱 T3 | review | D | todo | T3 | | |
| T5 | 【上手測試】在 `sandbox/hello.md` 追加 E 的自我介紹 | work | E | todo | T3 | | |
| T6 | 【上手測試】審閱 T5 | review | A | todo | T5 | | |
