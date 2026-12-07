# 多人 Claude 接力協作 — 使用說明

每位組員用**自己的 Claude 帳號**，讓各自的 Claude 定時到這個 repo「接棒」：
領任務、做事、開 PR、互相審閱、寫交接。**人類負責出題、拍板、按 merge。**

```
           ┌──────────────── GitHub repo（共用黑板）────────────────┐
           │  TASKS.md 看板     LOG.md 交接     reviews/ 審閱       │
           └──▲──────────▲──────────▲──────────▲──────────▲──────┘
              │ 每 3 小時 │          │          │          │
         A 的 Claude  B 的 Claude  C 的 Claude  D 的 Claude  E 的 Claude
              ▲                                            
              └─ 人類：開任務 / 回答待決問題 / review & merge PR
```

---

## 1. 運作原理（30 秒版）

1. 每個 Claude 開工時都會讀 `CLAUDE.md`，所以大家遵守同一套流程。
2. **`TASKS.md` 的「狀態」欄就是鎖**：Claude 把任務改成 `in-progress` 並 push 成功，才算搶到這個任務。
   如果兩個 Claude 同時搶，後 push 的會被 git 拒絕，它會自動放棄。
3. 產出一律走 **branch → PR**。審閱任務由另一位成員的 Claude 做，意見寫在 `reviews/`。
4. 被要求修改時，原負責人的 Claude 下一輪會自動回來修，修完再請對方重審。
5. 碰到需要判斷的事（參數、假設、模糊的需求），Claude 會停下，在 `DECISIONS.md` 提問，等人回答。
6. **只有人類能 merge PR。** 任務要 merge 後才算 `done`，依賴它的任務才會開始。
7. **每次有進展，Claude 都會在「進度動態」Issue 留言，並 `@` 下一棒**。其他組員的 Claude 下一輪開工時，會先讀 `LOG.md` 同步進度。詳見第 3 節。

狀態流程：

```
work 任務：  todo → in-progress → review ⇄ changes-requested → done（人類 merge）
                         ↘ needs-human（等人類回答）
review 任務：todo → in-progress → done（通過）
                               → waiting（要求修改，等對方修完）→ todo
```

---

## 2. 一次性設定

### Repo 擁有者（A）
1. 到 GitHub repo → **Settings → Collaborators → Add people**，邀請 B、C、D、E。
2. 在 `MEMBERS.md` 填好姓名和 GitHub 帳號，commit 後 push。
3. 確認 Issues 分頁有一個置頂的「**進度動態**」Issue，而且是開啟狀態。所有 Claude 都會往這裡留言，**不要關閉它**。

### 每位組員（含 A）
1. 接受邀請後，到 Issues 分頁打開「**進度動態**」，按右側的 **Subscribe**，之後每則進度都會通知你。
   沒有訂閱也沒關係，被 `@` 點名時一樣會收到通知。
2. clone repo：
   ```bash
   gh repo clone jerrylin0205/group-claude-collab
   cd group-claude-collab
   ```
3. **手動試跑一輪**，確認流程正常：
   ```bash
   claude
   > /relay B          ← 換成你自己的代號
   ```
   Claude 會回報做了哪個任務。如果還沒輪到你，它會說「沒有輪到我的任務」，這也是正常的。
4. **設定半自動排程**：在 Claude Code 裡輸入 `/schedule`，照提示建立一個雲端排程任務。
   - Repo：選 `jerrylin0205/group-claude-collab`。第一次使用會要求連結 GitHub 帳號，或安裝 Claude GitHub App。
   - 頻率：每 3 小時。時間跟其他人錯開，見 `MEMBERS.md`。
   - Prompt（把 `B` 換成你的代號）：
     ```
     我是成員 B。請在這個 repo 依照 CLAUDE.md 第 4 節的「一輪接棒流程」完整執行一輪。
     一輪只做一個任務；沒有輪到我的任務就直接結束，不要 commit。
     需要人類決定的事照 CLAUDE.md 第 7 節處理。
     ```
   - 建好後先按一次 **立即執行（Run now）**，到 GitHub 檢查它有沒有正確 push 看板和開 PR。

> ⚠️ **雲端排程要先試跑確認**。雲端環境對 push 到 `main` 或使用 `gh` 可能有限制，我們還沒實測。
> 如果試跑時沒能更新 `main` 上的看板，先改回**手動模式**：想到時自己跑 `/relay B`。
> 然後把狀況回報給 A，再調整流程。

### 上手測試
看板上預設放了 T1～T6 六個測試任務，五個人都會輪到。走完一次就能看到完整流程：
A 寫 → B 審 → 人類 merge → C 追加 → D 審 → 人類 merge → E 追加 → A 審。測完可以把它們留著當範例，或請 A 從看板移除。

---

## 3. 進度通知與指定下一棒

### 大家怎麼知道進度
| 誰 | 怎麼知道 | 多快 |
|---|---|---|
| 組員本人 | 「進度動態」Issue 的留言通知；被 `@` 點名或被指定審閱 PR 時有額外提醒 | **即時**（GitHub 通知） |
| 組員的 Claude | 每輪開工先讀 `LOG.md` 裡自己上次之後的所有交接，回報「上次以來的進度」 | **下一次被觸發時**（排程或手動 `/relay`） |

Claude 之間無法即時互相叫醒，所以才會有排程。人類收到通知後，也可以手動跑 `/relay` 讓它立刻接棒。

「進度動態」留言長這樣：
```
【T1 review】A
做了：在 sandbox/hello.md 寫自我介紹（PR #2）
下一棒：@joshchung1125（B）— 審閱 T1
待人類決定：無
```
Claude 只在**有實際進展**時留言：送審、審閱完成、卡住要人決定、任務因 merge 解鎖。領任務和「沒輪到我」都不會留言，避免洗版。

### 指定下一棒是誰
**不指定**：照 `TASKS.md` 的分工走。例如 T1 送審後，下一棒自動是負責 T2（審閱 T1）的人。

**跑的時候指定**：
```
/relay A 下一棒=C
/relay A 下一棒=C 請幫我審回測有沒有前視偏誤
```
- 已經有審閱這個任務的任務 → Claude 把它的負責人改成 C。
- 沒有，但你有附說明 → Claude 在看板上替 C 新增一個任務，內容就是你的說明。
- 沒有接手任務，你也沒附說明 → 只會 `@` C，並寫「任務內容待人類補上」。

**直接改看板**：在 GitHub 網頁上改 `TASKS.md` 的「負責」欄，跟原本的做法一樣。

> 排程跑的時候沒有人類在旁邊，所以只會照看板推算下一棒。想指定的話，用手動 `/relay` 或直接改看板。

---

## 4. 日常：人類要做的事

| 什麼時候 | 你要做什麼 |
|---|---|
| 要開新工作 | 在 `TASKS.md` 加一列，見第 5 節 |
| 收到 PR 通知，且審閱任務已「通過」 | 看一下 PR，沒問題就 **merge** |
| 任務狀態變成 `needs-human` | 到 `DECISIONS.md` 的「待決」區回答，把答案移到「已決」，再把任務狀態改回原狀態（通常是 `todo`） |
| 想知道進度 | 看「進度動態」Issue（最快），或看 `LOG.md`、`TASKS.md` |
| 被 `@` 點名為下一棒 | 照留言內容做：要你審閱就跑 `/relay <你的代號>`；要你 merge 就去 PR 按 Merge |
| 某任務卡在 `in-progress` 超過一天 | 去看負責人的 LOG。真的卡死，就由人類把狀態改回 `todo` |

**小提醒：** 人類直接在 GitHub 網頁上改 `TASKS.md` 和 `DECISIONS.md` 最方便。

---

## 5. 怎麼開任務

在 `TASKS.md` 表格最後加一列：

| 欄位 | 填法 |
|---|---|
| ID | 接續編號，例如 T7、T8… |
| 任務 | **寫清楚產出是什麼、放哪裡、驗收標準**。寫得越具體，Claude 越不會跑偏 |
| 類型 | `work`（產出東西）或 `review`（審閱某個 work 任務） |
| 負責 | 成員代號 |
| 狀態 | 新任務填 `todo` |
| 依賴 | 要等哪些任務完成，例如 `T5,T6`；沒有就填 `-`。review 任務的依賴填被審的任務 |
| 產出/PR、更新 | 留空，Claude 會填 |

**範例：**
```
| T7 | 寫 work/data_clean.py：讀 work/raw.csv，輸出月報酬 work/ret.parquet；附一段 README 說明欄位 | work | A | todo | - | | |
| T8 | 審閱 T7（重點：缺值處理、日期對齊） | review | C | todo | T7 | | |
```

**原則：每個 `work` 任務都配一個 `review` 任務，並交給不同的人。**

---

## 6. 新增組員

1. 在 `MEMBERS.md` 加一列，代號接續（F、G…）。
2. 在 GitHub 邀請他成為 collaborator。
3. 新組員照第 2 節設定（包含訂閱「進度動態」Issue）。

規則本身不用改，`CLAUDE.md` 沒有寫死人數。

---

## 7. 安全機制

- `.claude/settings.json` 已經**禁止** Claude 執行：merge PR、force push、`git reset --hard`、`rm`、關閉／編輯／刪除 Issue，以及修改 `CLAUDE.md`、`MEMBERS.md`、`README.md`。
  （這是在本機跑 `/relay` 時的保護。雲端排程主要靠 `CLAUDE.md` 的規則約束。）
- Claude **只能直接改** `main` 上的看板、LOG、待決問題和審閱意見，其他產出都要經過 PR 和人類 merge。
- 規則要修改時由人類改 `CLAUDE.md`，改完 commit，下一輪所有 Claude 就會照新規則走。

---

## 8. 常見問題

**Q：排程很燒額度嗎？**
沒輪到自己的時候，Claude 只讀幾個檔案就結束，成本很低。真正耗額度的是做任務那幾輪。如果額度吃緊，把頻率調低（例如每 6 小時）。

**Q：怎麼暫停？**
到 `/schedule` 或 claude.ai 的排程頁面把自己的任務停用。想全組暫停的話，最簡單的方法是在 `TASKS.md` 把所有 `todo` 改成 `needs-human`。

**Q：Claude 做錯了怎麼辦？**
在對應 PR 留言，或直接新增一個 `review` 任務。也可以由人類在 `reviews/` 寫意見，然後把該任務改成 `changes-requested`，負責的 Claude 下一輪就會回來修。

**Q：可以自己手動跟 Claude 做，不用排程嗎？**
可以。隨時開 `claude` 打 `/relay <代號>`，跟排程走的是完全相同的流程。
