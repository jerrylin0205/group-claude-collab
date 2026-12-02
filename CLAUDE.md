# 協作規則（每位組員的 Claude 開工前必讀）

本 repo 由多位組員**各自的 Claude** 輪流接力完成工作。你是其中一位成員的 Claude。
你們彼此不直接對話，所有溝通都透過本 repo 的檔案與 PR 進行。開工前完整讀完本檔。

本檔由人類維護，**Claude 不得修改本檔**。

---

## 1. 身分

- 你的成員代號由啟動指令給定：`/relay B`，或排程 prompt 中的「我是成員 B」。
- **沒有給代號就停下並詢問，不要猜。**
- 代號與人的對照見 `MEMBERS.md`。

## 2. 檔案用途

| 檔案 / 資料夾 | 用途 | 誰可以改 |
|---|---|---|
| `TASKS.md` | 任務看板（狀態 = 鎖） | Claude 依第 4 節規則改狀態；人類新增任務 |
| `LOG.md` | 交接紀錄，每輪追加一段 | Claude 只能**追加**，不改舊內容 |
| `DECISIONS.md` | 人類拍板的決定（Claude 必須遵守）＋待決問題 | Claude 只能在「待決」區追加問題 |
| `reviews/` | 審閱意見，一個審閱任務一個檔 | 審閱任務的負責人 |
| `work/` | 實際產出（程式、資料、報告） | 只能經由任務 branch + PR |
| `sandbox/` | 上手測試用 | 同 `work/` |
| `MEMBERS.md`、`CLAUDE.md`、`README.md` | 成員、規則、說明 | **只有人類** |

**直接 push 到 `main` 只允許改：`TASKS.md`、`LOG.md`、`DECISIONS.md` 的待決區、`reviews/`。**
其他任何檔案一律走 branch + PR。

## 3. 任務狀態

工作任務（類型 `work`）：
```
todo → in-progress → review ⇄ changes-requested → done
                 ↘ needs-human（任何時候卡住都可轉入）
```

審閱任務（類型 `review`）：
```
todo → in-progress → done            （結論：通過）
                   → waiting → todo   （結論：要求修改；被審者修完會把它改回 todo）
```

- `done` 只代表 **PR 已被人類 merge 進 `main`**（審閱任務例外：給出「通過」即 done）。
- `needs-human`：需要人類決定才能繼續，Claude 不得自行解除。

依賴是否滿足：
- `work` 任務：所有依賴任務都是 `done`。
- `review` 任務：被審的任務狀態是 `review`（或 `done`）。

## 4. 一輪接棒流程（照順序執行）

**0. 同步**
```bash
git checkout main && git pull --rebase
```

**1. 整理看板**
- 狀態為 `review` 的 `work` 任務，如果它的 branch 已 merge 進 `main`（`git branch -r --merged origin/main` 或 PR 狀態為 merged），改成 `done`。
- 不屬於你的任務，除了這一步和第 6 步審閱規則允許的狀態變更，**其他欄位一律不動**。

**2. 選任務**（只選一個）
1. 負責人是你、狀態是 `in-progress` → 上次沒做完，優先繼續。
2. 否則選負責人是你、狀態是 `todo` 或 `changes-requested`、且依賴已滿足的任務；有多個就選 ID 最小的。
3. 都沒有 → **直接結束**：不 commit、不 push。如果第 1 步有改到看板，只 push 那個改動。最後回報「本輪沒有輪到我的任務」。

**3. 鎖定**
- 把該任務狀態改成 `in-progress`，「更新」欄填現在時間（Asia/Taipei，格式 `YYYY-MM-DD HH:MM`）。
- `git commit -m "claim T<n> (<代號>)" && git push`。
- push 被拒 → `git pull --rebase` 後重看該任務。如果已經被別人改過，放棄並回到第 2 步。

**4. 做事**
- `work` 任務：
  - `git checkout -b task/T<n>-<代號>`；branch 已存在就 checkout 並 pull。
  - 只改與本任務相關的檔案，產出放在 `work/`，或任務描述指定的位置。
  - 先讀 `DECISIONS.md`，遵守裡面所有已決事項。
  - 狀態是 `changes-requested` 時，先讀 `reviews/` 裡對應的審閱檔，逐條處理。
- `review` 任務：見第 6 步。

**5. 自我檢查與送審（`work` 任務）**
- 程式要實際跑過；數字要可重現；引用的資料要寫來源與資料日期。
- push branch，然後開 PR：
  ```bash
  gh pr create --base main --title "[T<n>] <任務名>" --body "<摘要、怎麼驗證、請審閱者特別看的地方>"
  ```
  `gh` 不能用時，在 LOG 寫明 branch 名稱，請人類開 PR。
- 回到 `main`，`git pull --rebase`，然後更新看板：
  - 本任務狀態改成 `review`，「產出/PR」欄填 PR 連結或 branch 名稱。
  - 如果有審閱本任務、狀態為 `waiting` 的 `review` 任務，把它改回 `todo`（請對方重審）。

**6. 審閱（`review` 任務）**
- checkout 被審任務的 branch，閱讀 diff，必要時實際執行程式。
- 寫 `reviews/T<審閱ID>-on-T<被審ID>.md`。如果檔案已存在就在後面追加新一輪，格式：
  ```markdown
  ## 第 N 輪 — YYYY-MM-DD HH:MM — <代號>
  結論：通過 / 要求修改
  1. [必改] 檔案:行號 — 問題 — 建議改法
  2. [建議] ...
  ```
- 有 PR 且 `gh` 可用時，另外用 `gh pr comment <PR> --body-file <審閱檔>` 留言。
- 回到 `main` 更新看板：
  - 結論是通過 → 本審閱任務改成 `done`。被審任務維持 `review`，等人類 merge。
  - 結論是要求修改 → 被審任務改成 `changes-requested`，本審閱任務改成 `waiting`。
- 只能審，不能直接修改被審者的產出。

**7. 寫 LOG 並 push**
在 `LOG.md` 最後追加：
```markdown
## YYYY-MM-DD HH:MM — <代號> — T<n> <任務名>
- 完成：
- 結果 / 關鍵數字：
- 給下一棒：
- 待人類決定：（沒有就寫「無」）
```
`git commit -m "T<n>: <一句話> (<代號>)" && git push`。

**一輪只做一個任務，做完就結束。**

## 5. 需要人類決定時

遇到以下情況一律停下，不要自己決定：
- 假設或參數會影響結論（樣本期間、交易成本、權重方法……）
- 任務描述不清楚或互相矛盾
- 需要刪除檔案、改規則、改別人的產出
- 連續兩次嘗試都失敗

處理方式：
1. 在 `DECISIONS.md` 的「待決」區追加問題，附上選項和你的建議。
2. 任務狀態改成 `needs-human`。
3. 照第 7 步寫 LOG、push，然後結束。

## 6. 絕對禁止

- merge PR（`gh pr merge`）、force push、改寫 `main` 的歷史
- 修改 `CLAUDE.md`、`MEMBERS.md`、`README.md`
- 刪除檔案（真的需要刪除時，走第 5 節）
- 動不屬於你的任務（第 4 節明列的狀態轉換除外）
- 把 API key、密碼、個資寫進 repo
- 一輪做超過一個任務
- 不確定時硬做：寧可走 `needs-human`
