# 運作方式：一個 session 從開場到收尾

用建議的 plugin 裝法，你的專案只會多出 `CLAUDE.md`、`session_log.md`、`TODO.md`、`.claude/rules/dispatch-and-verify.md` 和 `.claude/settings.json` 裡的設定。skill、agent 和 hook 留在 plugin 裡，不會出現在專案資料夾。

用備用的 [`install.py` 裝法](install-py.md)，全部檔案都會複製進專案：

```
你的專案/
├── CLAUDE.md                 專案說明（原本沒有才會新建）
├── session_log.md            做了什麼（選裝）
├── TODO.md                   還沒做什麼（選裝，跟 session_log 一起）
└── .claude/
    ├── settings.json         hook 設定（原本的設定會保留）
    ├── rules/dispatch-and-verify.md   每個 session 自動載入的規則
    ├── skills/dispatch-template/      派 subagent 時用的 prompt 模板
    ├── agents/verifier.md             負責驗收的 subagent
    ├── hooks/                         五支 hook、兩支共用模組和測試
    └── session-log-kit/               session_log 的腳本（選裝）
```

## 一個 session 照什麼順序發生

「在哪裡」一欄寫的是 `install.py` 裝法的位置。plugin 裝法的 skill、agent、hook 名稱相同，檔案在 plugin 裡。

「機制」是 hook 自動做或自動擋，忘了也會發生；「自律」是寫在規則裡，靠 Claude 照做，不一定每次都做到。

| 階段 | 發生什麼 | 機制或自律 | 在哪裡 |
|---|---|---|---|
| 開場 | 注入 session_log 最新 1 筆全文，加前 2 筆的標題與下一步 | 機制 | `.claude/session-log-kit/sessionstart_log.py` |
| 開場 | Claude 用 1 到 2 句報告上次進度與待辦 | 自律 | CLAUDE.md 的接力說明 |
| 工作中 | 預設自己做，有三種好處之一才派 subagent | 自律 | `.claude/rules/dispatch-and-verify.md` 第一原則 |
| 派 subagent 前 | 先載入 `dispatch-template`：寫清楚目標、驗收條件、回報格式，指定模型 | 機制，沒載就擋 | `.claude/hooks/dispatch_gate.py` |
| 派 subagent 前 | `fork` 不檢查。fork 帶著主對話的 context、用主對話的模型，不吃 `model` 參數，所以要指定模型的派工不用 fork | 自律 | 規則檔第一原則下方 |
| 對話被壓縮後 | 手動 `/compact`、對話太長的自動壓縮、閒置自動壓縮（2.1.299 起預設開啟，超過 20 萬 token 又閒置約一小時）之後，刪掉載入紀錄，下次派工前要重新載入 `dispatch-template`。壓縮後 skill 只留開頭 5,000 tokens | 機制 | `.claude/hooks/compact_flag_reset.py`（PostCompact） |
| 派工沒過 | 第一次先追問同一個 subagent，再不過才換更強的模型，附上失敗經過 | 自律 | 規則檔「升降級路徑」 |
| 宣告完成前 | 依風險分三級驗收：0 級不驗、1 級跑腳本貼輸出、2 級派 `verifier` | 自律 | 規則檔「驗證不自驗」 |
| 工作中 | 主對話超過 15 萬 token 時，請 Claude 把進度補進 log，再提醒你下 `/clear` | 機制，只提醒 | `.claude/hooks/context_guard.py` |
| 回合結束 | 這一回合寫過的 .md／.json／.py 裡有控制字元就擋下 | 機制 | `.claude/hooks/ctrl_char_stop.py` |
| 收尾 | session_log 最上面補一筆，用腳本插入、檢查格式 | 自律＋腳本檢查 | `.claude/session-log-kit/add_session_log.py` |
| 收尾 | TODO 做完的刪掉，新的待辦照格式寫 | 自律 | `TODO.md` 開頭的說明 |

hook 全部 fail-open，自己出錯時一律放行，不會卡住你，但壞掉時也不會有提示。

## 要不要裝 session_log

問一句：這個專案的進度，事後查得到嗎？

- 查不到（Obsidian 筆記庫、論文資料夾、沒用 Git 的文件專案）：裝。不然每次開 session 都要重講一次上次做到哪。
- 查得到（程式 repo，看 git log 和 PR 就知道）：可以不裝，待辦另外記在 `TODO.md` 就好。

`install.py` 沒指定時會自己判斷，專案不在 git repo 裡就裝，在 git repo 裡就不裝。

session_log 跟 Claude Code 內建的 [auto memory](https://code.claude.com/docs/en/memory#auto-memory) 可以並用。auto memory 預設開啟，由 Claude 自己判斷什麼值得記，官方原文是「Claude doesn't save something every session」，所以不保證記下上次做到哪。session_log 的內容由你決定、格式固定，每次開場一定注入。

`/recap` 也容易跟 session_log 搞混。`/recap` 只回顧目前這個 session（官方 [interactive-mode](https://code.claude.com/docs/en/interactive-mode#session-recap)），跨 session 的接力還是靠 session_log。context_guard 的提醒是給 Claude 看的，你自己想知道 context 用了多少，打 `/context`（官方 [context-window](https://code.claude.com/docs/en/context-window#check-your-own-session)）。

## TODO 清單怎麼產生

裝了 todo plugin，`todo_core.py` 會讀各專案的 TODO.md、session_log 最新一筆的下一步、goal 計畫檔，也會掃專案裡檔頭標了到期日的 `.md`。開場清單是它每次開 session 當場整理後印出來的；`/todo`、TODO 側欄和輸入框上方的下一步讀它另外寫出的 `todo_index.json`。開了 GitHub 功能（預設關閉）時，還會另外寫一個 `gh_cache.json`。你的 TODO.md、session_log 和計畫檔，它只讀不寫。

| 哪支程式 | 什麼時候跑 | 讀什麼 | 產生什麼 |
|---|---|---|---|
| `todo_core.py index` | 開 session、Claude 改檔之後、每次送出提示時 | 各專案的 TODO.md、session_log 最新一筆、goal 計畫檔、檔頭標了到期日的 `.md`、`todo.config.json`，還有 `gh_cache.json`（開了 GitHub 功能才有） | `todo_index.json`，給 `/todo`、TODO 側欄和輸入框上方的下一步讀 |
| `todo_core.py render` | 開 session 時 | 同上 | 開場清單，放進 session 開頭的 context，超過 10,000 字元會截斷 |
| `todo_core.py gh` | 開 session 時，開了 GitHub 功能才有動作 | GitHub 上的 issue 和 PR | `gh_cache.json` |
| `todo_lint.py` | Claude 改到設定檔列的 TODO 時 | 那份 TODO.md，檢查每條待辦的格式 | 格式警告，只提醒，不會擋 |

TODO 第一行格式、設定檔欄位、什麼情況下不會動，見 [todo/README.md](https://github.com/wayhong0928/claude-workflow-template/blob/main/todo/README.md)；有期限的檔怎麼標到期日，見同一份的[「有期限的檔」](https://github.com/wayhong0928/claude-workflow-template/blob/main/todo/README.md#有期限的檔)。

## 大的工作：先讓 Claude 訪談你

寫一整章、設計問卷這類你自己也還沒想清楚的工作，先讓 Claude 問你，再動手。這是官方 [best practices](https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first) 的做法，把【】換成你的工作：

```text
我要【寫第二章文獻探討】。用 AskUserQuestion 工具詳細訪談我：這章要回答什麼問題、涵蓋哪些構念和文獻、哪些不寫，還有我可能沒想到的難處。不要問顯而易見的事。問完後寫成 plan/ch2-outline.md：每節講什麼、用哪些文獻、哪些不寫，最後一段寫怎麼檢查這章寫完了。
```

大綱寫好後開一個新 session（或下 `/clear`）照著做，新的 context 只裝執行要用的東西。大綱最後一段就是下一節 plan mode 驗收條件的底稿。

## 長任務：先規劃，再用 `/goal` 跑到完成

改一整章、整理一批文獻筆記這類動到很多檔案、要跑很多回合的工作，照這三步：

1. **先規劃**：按 `Shift+Tab` 切到 plan mode（或在訊息前加 `/plan`），請 Claude 讀檔、提計畫。plan mode 裡，你核准計畫之前，Claude 的編輯工具通常會被擋住，但它跑的指令仍可能改到檔案。計畫要附一份可以逐條勾選的驗收條件，例如「第二章每段都有引用」「`notes/` 每份筆記的研究問題、方法、發現三欄都填了」。寫成一段散文的計畫，請它重寫。
2. **核准時選 auto mode**：計畫好了，Claude Code 會問你要不要執行，選「Yes, and use auto mode」（auto mode 不能用時，例如組織關掉了，這個選項會變成「Yes, auto-accept edits」）。下一步的 `/goal` 不會改權限模式，留在手動模式的話，設定沒允許的工具呼叫都會停下來問你。auto mode 要帳號方案、模型和組織設定都允許才會出現（官方 [permission-modes](https://code.claude.com/docs/en/permission-modes)）。
3. **設 `/goal`**：打 `/goal` 加上完成條件，Claude 會一回合接一回合做，直到另一個模型判斷條件達成。這個判斷的模型只讀對話內容，不會自己跑指令或開檔，所以條件要寫成「對話裡看得到的證據」。這個判斷每回合都會跑一次，長任務會一直耗用額度，回合上限就是用來設停損的，額度少的話設低一點。

條件寫法（官方 [goal 文件](https://code.claude.com/docs/en/goal)建議要有終點、證明方式、途中不能動的東西，再加回合上限）：

```text
/goal 計畫的驗收條件逐條在對話裡貼出檢查結果，verifier 的報告已貼出且沒有致命或錯誤等級的問題；不得修改 pdf/ 與 data/；或跑滿 20 回合就停
```

小改動不用這樣做，直接交代就好。plan mode 裡第一次派 `Explore` 或 `Plan` 可能會被派工檢查擋一次，載入 `dispatch-template` 後就會放行（見 [README 的已知限制](https://github.com/wayhong0928/claude-workflow-template#已知限制)）。

## plugin 帶了什麼、沒帶什麼

plugin 裝好就生效的只有 hook、skill 和 agent。它們留在 plugin 裡，不會出現在專案資料夾。其他的要靠 `/workflow-kit:setup` 問過你再寫進專案，狀態列只告訴你怎麼設。官方說明見 [Plugin components](https://code.claude.com/docs/en/plugins/components)。

| 項目 | 由誰提供 | 怎麼生效 |
|---|---|---|
| hook（7 個） | plugin | 裝好就生效 |
| skill（`dispatch-template`、`setup`） | plugin | 裝好就生效 |
| agent（`verifier`） | plugin | 裝好就生效 |
| `session_log.md`、`TODO.md` | setup | 從範本複製到專案，已經有就不動 |
| 規則檔 | setup | 複製成 `.claude/rules/dispatch-and-verify.md`，已經有就不動 |
| CLAUDE.md | setup | 沒有就依範本新建；有的話，列出缺的段落問你要不要補。兩種情況都會在結尾加一段接力說明 |
| 鎖原始資料 | setup | 把 `permissions.deny` 整段列給你看，同意才寫進 `settings.json` |
| 狀態列 | 你自己 | setup 不替你寫，只告訴你怎麼用 `/statusline` 設定 |

## 檢查不到的地方

- 派工檢查管不到 `fork`（見上面的表）。fork mode 預設開啟（終端機互動模式從 2.1.232 起），Claude 可以自己決定開 fork，所以「派工前寫清楚」「指定模型省額度」這兩條在 fork 上不成立（官方 [sub-agents](https://code.claude.com/docs/en/sub-agents#how-forks-differ-from-other-subagents)）。
- 用 Workflow 工具（多 agent 編排腳本）派出的 agent 也不經過派工檢查，實測 `dispatch_gate.py` 不會觸發。這類派工有沒有照 `dispatch-template` 寫，只能靠 Claude 自己遵守規則檔。
- `ctrl_char_stop.py` 只檢查得到 transcript（Claude Code 存的對話紀錄）裡有完整路徑的檔案。指令裡用變數組出來的路徑會漏掉，macOS、Linux 上含空白的路徑要有引號包住才抓得到。subagent 寫的檔案記在另一份 transcript，也不在檢查範圍。同一回合最多擋 1 次。
- hook 腳本和 `.claude/settings.json` 每回合都會自動執行，安裝時沒有替它們加 deny 規則。Claude Code 本來就把 `.claude/` 當成保護路徑，手動模式和 acceptEdits 模式下寫入前一定問你，auto mode 下交給分類模型審查，settings 裡的 allow 規則也放行不了（官方 [permission-modes](https://code.claude.com/docs/en/permission-modes#protected-paths)）。再加 deny，連你自己請 Claude 改設定、setup 寫保護規則都會被擋。

## 測試過的環境與搬到 Codex

- Claude Code 實機只在 Windows 原生跑過；hook 與安裝程式的測試在 Windows 和 WSL2（Ubuntu）都跑過；macOS 沒測過。各版測試用的 Claude Code 版本記在 [CHANGELOG](../CHANGELOG.md)。
- 最低版本 2.1.292 是這樣定的：用到的功能（hook 的 `args` 寫法、plugin 設定值 `${user_config.*}`）最晚在 2.1.207 就有，2.1.292 到 2.1.308 之間沒有逐版測過。
- 想搬去 Codex 用的話，規則要放 `AGENTS.md`，skill 要放 `.agents/skills/`，hook 要放 `.codex/hooks.json`。派工檢查靠 Claude Code 的 Skill 工具事件，控制字元檢查要讀 Claude Code 的 transcript（Codex 官方文件寫明它的 transcript 格式不是穩定介面），這兩支 hook 不能直接搬過去用。

## 改成自己的版本

plugin 裝法只能改專案裡的規則檔和 `CLAUDE.md`；要改 skill、agent 或 hook，改用 [`install.py` 裝法](install-py.md)。下面的路徑都是 `install.py` 裝法的。

- 規則寫在 `.claude/rules/dispatch-and-verify.md`，派工模板在 `.claude/skills/dispatch-template/SKILL.md`，直接改就好。同一條規則只寫在一個地方，不然改了一邊，另一邊會過時。
- 改之前先備份或 commit 一次，改壞了才還原得回來。
- 改了 hook 就跑 `python .claude/hooks/tests/run_tests.py`。要加自己的 hook，照現有檔案的寫法：從 stdin 讀 JSON、出錯就放行、狀態檔路徑用 `hook_state.py` 的 `state_dir()` 取（install.py 版放在 hook 旁邊，plugin 版放在 `CLAUDE_PLUGIN_DATA` 底下依專案分的資料夾），並在測試裡補案例。
