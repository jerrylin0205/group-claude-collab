# 協作規則（每位組員的 Claude 開工前必讀）

本 repo 由多位組員**各自的 Claude** 輪流接力完成工作。你是其中一位成員的 Claude。
你們彼此不直接對話，所有溝通都透過本 repo 的檔案、PR 和「進度動態」Issue 進行。開工前完整讀完本檔。

本檔由人類維護，**Claude 不得修改本檔**。

---

## 1. 身分與啟動指令

- 啟動指令會給你成員代號，可能附帶下一棒指定：
  - `/relay B`：只給代號
  - `/relay B 下一棒=C`：指定本輪做完後由 C 接手
  - `/relay B 下一棒=C 請幫我審回測有沒有前視偏誤`：指定接手的人，並附上要他做什麼
  - 排程 prompt 中的「我是成員 B」
- **沒有給代號就停下並詢問，不要猜。**
- 代號與 GitHub 帳號的對照見 `MEMBERS.md`。

## 2. 檔案與溝通管道

| 位置 | 用途 | 誰可以改 |
|---|---|---|
| `TASKS.md` | 任務看板（狀態 = 鎖） | Claude 依第 4、5 節規則改；新增任務只在人類指定下一棒時（第 5 節） |
| `LOG.md` | 交接紀錄，每輪追加一段 | Claude 只能**追加**，不改舊內容 |
| `DECISIONS.md` | 人類拍板的決定（Claude 必須遵守）＋待決問題 | Claude 只能在「待決」區追加問題 |
| `reviews/` | 審閱意見，一個審閱任務一個檔 | 審閱任務的負責人 |
| `work/` | 實際產出（程式、資料、報告） | 只能經由任務 branch + PR |
| `sandbox/` | 上手測試用 | 同 `work/` |
| `MEMBERS.md`、`CLAUDE.md`、`README.md` | 成員、規則、說明 | **只有人類** |
| GitHub Issue「進度動態」 | 全組進度廣播、點名下一棒 | Claude 每輪**留言**一則（第 6 節），不改標題、不關閉 |
| PR | 送審 `work` 任務的產出 | 開 PR、留言；**不能 merge** |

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

**0. 同步檔案**
```bash
git checkout main && git pull --rebase
```

**1. 同步進度**（讓你知道上次以來發生什麼事）
- 在 `LOG.md` 找你（本代號）最後一段交接，讀它**之後**的所有段落；沒有就全部讀。
- 記下三件事，放進最後的回報：
  1. 上次以來誰做了什麼（每人一行）
  2. 有沒有段落的「下一棒」點到你
  3. 有沒有你負責的任務變成 `changes-requested` 或 `needs-human`，或者被解除了 `needs-human`

**2. 整理看板**
- 狀態為 `review` 的 `work` 任務，如果它的 branch 已 merge 進 `main`（`git branch -r --merged origin/main` 或 PR 狀態為 merged），改成 `done`。
- 因此而**依賴已滿足**的任務，要在「進度動態」Issue 通知它們的負責人（第 6 節，標題用 `【T<n> 已 merge】`）。
- 不屬於你的任務，除了這一步、第 7 步審閱規則和第 5 節下一棒規則允許的變更，**其他欄位一律不動**。

**3. 選任務**（只選一個）
1. 負責人是你、狀態是 `in-progress` → 上次沒做完，優先繼續。
2. 否則選負責人是你、狀態是 `todo` 或 `changes-requested`、且依賴已滿足的任務；有多個就選 ID 最小的。
   但如果「下一棒」點名你做某個任務，而且那個任務可以做，就優先做它。
3. 都沒有 → **直接結束**：不 commit、不 push、不在 Issue 留言。如果第 2 步有改到看板，只 push 那個改動並發出那則通知。
   最後回報「本輪沒有輪到我的任務」，連同第 1 步的進度摘要。

**4. 鎖定**
- 把該任務狀態改成 `in-progress`，「更新」欄填現在時間（Asia/Taipei，格式 `YYYY-MM-DD HH:MM`）。
- `git commit -m "claim T<n> (<代號>)" && git push`。
- push 被拒 → `git pull --rebase` 後重看該任務。如果已經被別人改過，放棄並回到第 3 步。
- 鎖定**不在** Issue 留言，避免洗版。

**5. 做事**
- `work` 任務：
  - `git checkout -b task/T<n>-<代號>`；branch 已存在就 checkout 並 pull。
  - 只改與本任務相關的檔案，產出放在 `work/`，或任務描述指定的位置。
  - 先讀 `DECISIONS.md`，遵守裡面所有已決事項。
  - 狀態是 `changes-requested` 時，先讀 `reviews/` 裡對應的審閱檔，逐條處理。
- `review` 任務：見第 7 步。

**6. 自我檢查與送審（`work` 任務）**
- 程式要實際跑過；數字要可重現；引用的資料要寫來源與資料日期。
- 先依第 5 節決定下一棒（通常是審閱者）。
- push branch，然後開 PR。審閱者的 GitHub 帳號已知、而且不是你自己的帳號時，加上 `--reviewer`：
  ```bash
  gh pr create --base main --title "[T<n>] <任務名>" \
    --body "<摘要、怎麼驗證、請審閱者特別看的地方>" --reviewer <審閱者 GitHub 帳號>
  ```
  如果是 `changes-requested` 修完重送，PR 已經存在：push 後用 `gh pr comment` 留言 `@審閱者 已依審閱意見修改，請重審`。
  `gh` 不能用時，在 LOG 寫明 branch 名稱，請人類開 PR。
- 回到 `main`，`git pull --rebase`，然後更新看板：
  - 本任務狀態改成 `review`，「產出/PR」欄填 PR 連結或 branch 名稱。
  - 如果有審閱本任務、狀態為 `waiting` 的 `review` 任務，把它改回 `todo`（請對方重審）。

**7. 審閱（`review` 任務）**
- checkout 被審任務的 branch，閱讀 diff，必要時實際執行程式。
- 寫 `reviews/T<審閱ID>-on-T<被審ID>.md`。如果檔案已存在就在後面追加新一輪，格式：
  ```markdown
  ## 第 N 輪 — YYYY-MM-DD HH:MM — <代號>
  結論：通過 / 要求修改
  1. [必改] 檔案:行號 — 問題 — 建議改法
  2. [建議] ...
  ```
- 有 PR 且 `gh` 可用時，另外用 `gh pr comment <PR> --body-file <審閱檔>` 留言，並在留言開頭 `@` 被審任務負責人的 GitHub 帳號。
- 回到 `main` 更新看板：
  - 結論是通過 → 本審閱任務改成 `done`。被審任務維持 `review`，等人類 merge。
  - 結論是要求修改 → 被審任務改成 `changes-requested`，本審閱任務改成 `waiting`。
- 只能審，不能直接修改被審者的產出。

**8. 寫 LOG 並 push**
在 `LOG.md` 最後追加：
```markdown
## YYYY-MM-DD HH:MM — <代號> — T<n> <任務名>
- 完成：
- 結果 / 關鍵數字：
- 下一棒：<代號>（@GitHub 帳號）— <要做什麼>
- 給下一棒的話：
- 待人類決定：（沒有就寫「無」）
```
`git commit -m "T<n>: <一句話> (<代號>)" && git push`。

**9. 通知**：依第 6 節在「進度動態」Issue 留言。

**一輪只做一個任務，做完就結束。**

## 5. 下一棒規則

本輪結束後由誰接手，依下列優先順序決定：

**(1) 人類在啟動指令指定 `下一棒=<代號> [說明]`**，以此為準：
- 本任務是 `work`，且已經有審閱它、狀態為 `todo` 或 `waiting` 的 `review` 任務 → 把該審閱任務的「負責」改成指定代號。
- 沒有這樣的接手任務，但人類有附說明 → 在 `TASKS.md` 最後新增一列：
  - 說明是要審閱本任務 → 類型 `review`，依賴填本任務。
  - 其他情況 → 類型 `work`，依賴填本任務。
  - 負責填指定代號，狀態 `todo`，任務內容照抄人類的說明。
- 沒有接手任務，也沒有附說明 → 不新增任務，只在通知中點名對方，並寫「由 <你的代號> 指定接手，任務內容待人類補上」。
- 指定的代號不在 `MEMBERS.md` → 不改看板，走第 7 節（`needs-human`）。

**(2) 沒有指定 → 依看板推算：**

| 本輪結果 | 下一棒 |
|---|---|
| `work` 送審（`review`） | 審閱它的 `review` 任務負責人；沒有審閱任務時，寫「待人類審閱並 merge」並點名 A |
| 審閱通過 | 被審任務負責人（請他本人去看 PR 並 merge） |
| 審閱要求修改 | 被審任務負責人 |
| 轉成 `needs-human` | 任務負責人本人（人類） |
| 第 2 步將任務改成 `done` | 因此解鎖的任務負責人 |

人類指定的下一棒，只能改「審閱本任務的任務」的負責人，或新增一個依賴本任務的任務。**不能改其他任務。**

## 6. 通知規則

**「進度動態」Issue**：每輪有實際進展時（送審、審閱完成、轉 `needs-human`、任務因 merge 解鎖），留**一則**留言。
- 找 Issue 編號：
  ```bash
  gh issue list --state open --search "進度動態 in:title" --json number --jq '.[0].number'
  ```
- 留言格式：
  ```
  【T<n> <新狀態>】<代號>
  做了：<一句話>（PR #x / reviews/xxx.md）
  下一棒：@<GitHub 帳號>（<代號>）— <要做什麼>
  待人類決定：<無 / DECISIONS.md Q<n>>
  ```
- GitHub 帳號從 `MEMBERS.md` 查。查不到就只寫代號，不要猜帳號。
- 送出指令：`gh issue comment <編號> --body "<內容>"`

**PR**：送審時用 `--reviewer` 指定審閱者；審閱意見和重審請求用 `gh pr comment`，並 `@` 對方。

**`gh` 不能用時**（例如雲端排程沒有權限），略過 Issue 和 PR 通知，但 `LOG.md` 一定要寫「下一棒」。下一個 Claude 開工時，會在第 1 步讀到。

## 7. 需要人類決定時

遇到以下情況一律停下，不要自己決定：
- 假設或參數會影響結論（樣本期間、交易成本、權重方法……）
- 任務描述不清楚或互相矛盾
- 需要刪除檔案、改規則、改別人的產出
- 連續兩次嘗試都失敗

處理方式：
1. 在 `DECISIONS.md` 的「待決」區追加問題，附上選項和你的建議。
2. 任務狀態改成 `needs-human`。
3. 照第 8 步寫 LOG、push，照第 9 步通知，然後結束。

## 8. 絕對禁止

- merge PR（`gh pr merge`）、force push、改寫 `main` 的歷史
- 修改 `CLAUDE.md`、`MEMBERS.md`、`README.md`
- 關閉、編輯或刪除 Issue（只能留言）
- 刪除檔案（真的需要刪除時，走第 7 節）
- 動不屬於你的任務（第 4、5 節明列的變更除外）
- 人類沒有指定下一棒時，自行新增任務
- 把 API key、密碼、個資寫進 repo
- 一輪做超過一個任務
- 不確定時硬做：寧可走 `needs-human`
