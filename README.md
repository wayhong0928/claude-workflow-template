繁體中文 | [English](README.en.md)

# claude-workflow-template

給研究生用的 Claude Code 工作流程設定，裝進你自己的專案資料夾（論文、文獻筆記、報告）就能用。裝好之後：

- 開 session 會接上次的進度。Claude 開場先讀上次的紀錄，用一兩句話告訴你做到哪、還剩什麼。
- 派 subagent 前要先寫清楚。Claude 要把工作交給 subagent 時，得先載入派工模板，寫明目標、驗收條件和回報格式；沒載入就會被擋下。
- 做完的東西由另一個 agent 驗收。重要的產出（論文段落、對外發布的內容）交給沒參與製作的 `verifier` 檢查，做的人不驗自己的活。
- 幾個常見錯誤有自動把關。檔案裡混進看不見的控制字元會被擋下；對話太長時會提醒你先存進度。
- 原始資料可以上鎖。安裝時指定的資料夾或檔案（PDF、問卷原始檔），Claude 用編輯工具或 `>` 重導向都改不了（Python 等腳本自己開檔寫入擋不到）。

幾個名詞：**hook** 是 Claude Code 在特定時間點（開場、使用工具前、回合結束）自動執行的小程式，可以補充資訊給 Claude，也可以擋下動作。**subagent** 是 Claude 另外開的一個助手，在自己的對話裡做完一件事再回報。**context** 是 Claude 目前這段對話記得的內容，太長時要用 `/clear` 清掉重來。

介紹頁：<https://wayhong0928.github.io/claude-workflow-template/>

## 適合誰

- 用 Claude Code（終端機版），專案會跨很多個 session。
- 專案以寫作和研究為主：論文、文獻筆記、報告。程式專案也能用，但純寫程式的話，[Superpowers](https://github.com/obra/superpowers) 這類套件比較合適。
- 平台：Windows 原生在實機上跑過；WSL2（Ubuntu）跑過 hook 與安裝程式的測試；macOS 沒測過。hook 和 session_log 的腳本都是 Python，不需要 PowerShell。
- 帳號：Claude Code 要登入。官方列的帳號類型是 Pro、Max、Ultra、Team、Enterprise 付費方案，或 Claude Console（API 預付額度），免費方案不在其中（官方 [quickstart](https://code.claude.com/docs/en/quickstart)）。沒有付費方案的話，同系列的[一小時上手](https://wayhong0928.github.io/mis-thesis-guide/pages/ai-quickstart.html)只用網頁版。

不需要會 Git。改壞了怎麼還原，見[改壞了怎麼還原](#改壞了怎麼還原)。

## 安裝前：確認環境

| 工具 | 用來做什麼 | 必要嗎 | 怎麼檢查 | 沒有的話 |
|---|---|---|---|---|
| Claude Code 2.1.292 以上 | 這套設定就是給它用的 | 必要 | `claude --version` | 照[官方說明](https://code.claude.com/docs/en/setup)安裝。更新：原生安裝用 `claude update`，WinGet 裝的用 `winget upgrade Anthropic.ClaudeCode`，Homebrew 裝的用 `brew upgrade claude-code` |
| Python 3.8 以上 | 所有 hook、session_log 腳本 | 必要 | Windows：`python --version`（或 `py --version`）；macOS、Linux、WSL：`python3 --version` | Windows：`winget install Python.Python.3.12`；macOS：`brew install python`（要先裝 [Homebrew](https://brew.sh)，不想裝的話用 [python.org](https://www.python.org/downloads/) 的安裝檔）；Ubuntu／WSL：`sudo apt install python3` |
| Git | Claude Code 用它從 GitHub 抓 plugin（[官方說明](https://code.claude.com/docs/en/plugins/troubleshooting)），你不用自己打 Git 指令 | plugin 裝法要用 | `git --version` | Windows：`winget install Git.Git`；macOS：`xcode-select --install`；Ubuntu／WSL：`sudo apt install git`。不想裝的話改用[備用裝法](docs/install-py.md)，下載 ZIP 就好 |

Windows 上打 `python` 如果跳出 Microsoft Store，代表還沒裝 Python，那只是系統內建的捷徑。

**同一個資料夾在兩種系統開的話**：hook 用的 Python 指令名（`python` 或 `python3`）是照安裝當下的環境設的。專案放在雲端硬碟、Windows 和 Mac 兩邊都開，或同一個資料夾從 Windows 和 WSL 都開，另一邊的 hook 會全部失敗，派工檢查也跟著失效。這種情況只在其中一邊用 Claude Code。換了電腦或 Python 指令名變了，用 `/plugin configure workflow-kit@workflow-kit` 改。

**用 WSL 的話**：Claude Code、Python 都在 WSL 裡面跑，專案也放在 WSL 這一側。

## 安裝：讓 AI 幫你裝成 plugin（建議）

在**你的專案資料夾**開 Claude Code（在那個資料夾開終端機，打 `claude`），把下面整段貼給它。每一步它都會先說要跑什麼，等你同意才做。

```text
請幫我在目前這個資料夾裝 workflow-kit（https://github.com/wayhong0928/claude-workflow-template）。每一步先說要跑什麼指令，等我同意再做。
1. 檢查 claude --version 要 2.1.292 以上；Python 依序試 python、python3、py（py 只在 Windows 試），要 3.8 以上，Windows 上跳出 Microsoft Store 或印出 "Python was not found" 算沒有；git --version 要跑得出版本。缺哪個就停下來告訴我怎麼裝。
2. 跑 claude plugin marketplace add wayhong0928/claude-workflow-template
3. 跑 claude plugin install workflow-kit@workflow-kit --scope project --config python=<第 1 步找到的 Python 指令>
4. 請我關掉 Claude Code、在同一個資料夾重開，再打 /workflow-kit:setup，照它的問題一題一題回答。
```

`--scope project` 只在這個資料夾啟用，別的專案不受影響。`--config python=` 一定要給，沒設的話 hook 全都不會跑。setup 會建 `CLAUDE.md`、`session_log.md`、`TODO.md` 和派工規則檔，問你要鎖哪些資料夾；寫進 `.claude/` 的檔時，手動模式和 acceptEdits 會先問你要不要允許，這是正常的；auto mode 交給分類模型審查，多半不會問。

**做完後你要檢查**：重開 `claude`，打 `/hooks`，看得到 workflow-kit 的 7 個 hook（`PreToolUse`、`PostToolUse`、`PostCompact`、`UserPromptExpansion`、`UserPromptSubmit`、`Stop`、`SessionStart`）。

### 公司電腦擋外部套件來源時

公司或學校管理的電腦，管理員可以用 `strictKnownMarketplaces` 限制只能從核准的來源裝 plugin（官方 [plugins/org](https://code.claude.com/docs/en/plugins/org#restrict-what-users-can-install)），這時第 2 步會失敗。改用[備用裝法](docs/install-py.md)，它用 `install.py` 把檔案複製進你的專案，不經過 plugin 系統。公司如果禁止從外部下載程式，先問過 IT 再裝。

### 更新

跑 `claude plugin marketplace update workflow-kit`，再跑 `claude plugin update workflow-kit@workflow-kit`，重開 Claude Code。hook、skill、verifier 會換成新版；setup 複製進專案的 `.claude/rules/dispatch-and-verify.md` 不會跟著換，想換就請 Claude 比對它和新版的差異再決定。

自動更新預設關閉。想開的話，在 Claude Code 打 `/plugin`，到 Marketplaces 分頁選 workflow-kit，再選 Enable auto-update。開了以後在背景更新，下一個 session 才載入新版（官方 [Keep plugins updated](https://code.claude.com/docs/en/plugins/install#keep-plugins-updated)）。

### 移除 plugin

在專案資料夾跑 `claude plugin uninstall workflow-kit@workflow-kit --scope project`。裝過 TODO 側欄的話，再跑 `claude plugin uninstall todo@workflow-kit --scope <安裝時選的範圍>`（`user`、`project` 或 `local`）。setup 建的檔案會留著，不要的話自己刪：`.claude/rules/dispatch-and-verify.md`、`CLAUDE.md`（原本就有的話，只刪 setup 補進去的段落）、`session_log.md`、`TODO.md`、`.gitignore` 裡 `session_log.md` 那一行，還有 `.claude/settings.json` 的 `permissions.deny` 裡 setup 加的那幾條。側欄的 `todo.config.json` 在 Claude Code 的設定資料夾。

## 裝好之後怎麼用

王小明的碩論文獻筆記放在一個 Obsidian 資料夾，沒有用 Git。

1. 照上面裝好、跑完 setup。CLAUDE.md 這樣填：
   - 這個專案是什麼：「你是王小明的文獻筆記助理。專案目標：每篇讀過的論文都有一份筆記，標出研究問題、方法、主要發現。」
   - 不能違反的規則：「引用一律 APA 第七版」。`pdf/` 不能改，所以 setup 問要鎖什麼時回答 `pdf`，交給 Claude Code 擋，不靠 Claude 記得。
2. 每次都在筆記資料夾打 `claude`，不然 hook 和 CLAUDE.md 載不到。
3. 開場 Claude 會先說上次做到哪。照常交代工作就好。
4. 一段工作做完，跟 Claude 說「補 log」，它會照格式在 `session_log.md` 最上面加一筆，並更新 `TODO.md`。下次開 session，開場就會看到這一筆。
5. Claude 要派 subagent 時，你會看到它先載入 `dispatch-template`；重要的產出，它會派 `verifier` 驗收後才說完成。

session_log 每筆的格式和寫法見 [template/.claude/session-log-kit/README.md](template/.claude/session-log-kit/README.md)；每個機制在什麼時候發生，見 [docs/how-it-works.md](docs/how-it-works.md)。

### 派工到驗收

```mermaid
flowchart TD
  A{"要派 subagent 嗎？"} -- "不用" --> Z["主對話自己做"]
  A -- "要" --> B["載入 dispatch-template（每個 session 一次）<br/>寫目標與動機、驗收條件、回報格式、模型"]
  B -. "沒載入過，或對話壓縮後（含自動壓縮）沒重載" .-> G["dispatch_gate.py 擋下"]
  B --> C["subagent 做完回報"]
  C --> D{"依三級驗收"}
  D -- "通過" --> E["完成"]
  D -- "細節錯" --> F["續問原 agent 一次"]
  D -- "方向錯" --> U["換更強的模型重派<br/>附失敗紀錄"]
  F -- "還是不過" --> U
  U -- "opus 也不過" --> X["停下來，交給使用者決定"]
```

## 保護原始資料

PDF、問卷原始檔、已送審的文件這類不能改的東西，setup 會問你要鎖哪些資料夾或檔案。答了 `pdf` 和 `data/問卷原始檔.csv`，它會在 `.claude/settings.json` 加上這樣的設定：

```json
"permissions": {
  "deny": ["Edit(/pdf/**)", "Edit(/data/問卷原始檔.csv)"]
}
```

`/pdf/**` 指專案裡 `pdf/` 底下所有檔案；專案外的路徑會寫成 `//d/research-data/**` 這種絕對路徑。Claude 用編輯工具改檔、用 `>` 把輸出寫進去，都會被 Claude Code 擋下，略過權限詢問的模式也一樣（在 Windows 上實測過 Write、Edit、`>` 三種）。之後要加，直接照上面的格式改 settings.json。用 install.py 裝的，加 `--protect` 參數，見[備用裝法](docs/install-py.md#保護原始資料)。

擋不到的情況：Claude 寫一支 Python 之類的腳本，由腳本自己開檔寫入。官方 [permissions 文件](https://code.claude.com/docs/en/permissions#read-and-edit)寫明這類間接寫入不在範圍內，要連這種都擋，得開作業系統層級的 [sandbox](https://code.claude.com/docs/en/sandboxing)，它只支援 macOS、Linux、WSL2。所以重要的原始檔，在專案外另留一份備份。

寫在 CLAUDE.md 的「不得修改 `pdf/`」只是提醒，Claude 不一定每次照做；要真的擋，用上面的設定。

## 改壞了怎麼還原

Claude Code 每次你送出訊息都會存一個檢查點。檔案被改壞時，打 `/rewind`（或在輸入框是空的時候按兩下 `Esc`），選回到哪一則訊息之前，再選要還原程式碼、對話或兩者。詳見官方 [checkpointing 文件](https://code.claude.com/docs/en/checkpointing)。

`/rewind` 救不回來的情況：

- 只被指令改過的檔案（`rm`、`mv`、`cp`、`sed -i`、腳本寫檔）。Claude 先用編輯工具改過的檔案，之後指令對它的改動才會一起還原。
- subagent 改的檔案，多數情況不會還原。
- 你自己在 Claude Code 外面改的檔案。
- 檢查點的檔案快照預設大約 30 天後清掉。

所以長期的版本紀錄還是要另外留。會用 Git 的話，在專案資料夾 `git init`，每段工作做完請 Claude commit 一次；不用 Git 的話，至少在大改之前複製一份資料夾。

## 核對引用與主張

論文段落、文獻筆記寫完，請 Claude 派 `verifier` 核對引用。`verifier` 沒參與寫作，只拿到驗收條件和檔案路徑。條件寫得越具體，查得越準：

```text
派 verifier 核對 chapters/ch2.md 的引用：
1. 文中每筆（作者，年）在 references.md 都找得到，references.md 每筆也都有在文中出現。
2. 每筆引用旁邊的說法，跟 pdf/ 裡那篇原文講的一致；不一致的，列出原文那一句。
3. references.md 每筆有 DOI 的，DOI 頁面的作者、年份、標題跟 references.md 寫的一致。
```

它是讀檔和上網逐筆查，沒有自動化腳本，所以：

- 付費牆後面的論文它讀不到全文，會標「無法判定」。把 PDF 放進專案、在條件裡寫路徑，它才對得到原文。
- 它的指示寫明不能改檔，但技術上沒有鎖住，它有 Bash 就寫得了檔。驗收完看一下檔案有沒有被動過。
- 它也會看漏。回報「通過」的引用，要寫進論文的關鍵主張仍要自己抽查幾筆。

## TODO 側欄（選用）

`todo@workflow-kit` 是另一個 plugin，把幾個專案的 TODO 集中到側欄看。`todo_core.py` 讀各專案的 TODO.md、session_log 的下一步和 goal 計畫檔，整理成 `todo_index.json`；側欄和 `/todo` 只讀這個檔，不改你的任何檔案。在 Claude Code 裡打 `/plugin install todo@workflow-kit` 安裝（要先照上面加過 marketplace），再跑 `/workflow-kit:setup` 幫你產生設定檔。流程圖見 [docs/how-it-works.md](docs/how-it-works.md#todo-清單怎麼產生)。

側欄有四種版面，各回答一個問題（另有一頁 GitHub，預設關閉，開法見 [todo/README.md](todo/README.md)）：

| 版面（代號） | 回答什麼 | 適合 |
|---|---|---|
| 你要做的（`mine`） | 今天我要做什麼 | 每個人，預設第一頁 |
| 各專案（`project`） | 某個專案還剩什麼 | 三個以上專案、常在專案之間切換 |
| 照期限（`time`） | 哪些快到期 | 有外部截止日，例如課程作業、交件 |
| goal 逐步（`goal`） | goal 計畫走到哪一步 | 常用 `/goal` 跑長計畫 |

設定檔的 `views` 決定開哪幾頁。例如只有一兩個專案、主要靠 goal 推進，寫 `["mine", "goal"]` 就好。沒開「各專案」時，「你要做的」會把等外部與 Claude 的條目全展開，少開幾頁也不會漏看。`/workflow-kit:setup` 會問你有幾個專案、用不用 goal，再建議一組。

條目寫了「併入 … goal」、又對得上某份計畫的，只列在那份計畫底下，開場清單和側欄都不會在專案裡再列一次。欄位寫法見 [todo/README.md](todo/README.md)。

## 長任務：先規劃，再用 `/goal` 跑到完成

改一整章、整理一批文獻筆記這類會動到很多檔案的工作，先讓 Claude 規劃、你確認，再讓它自己跑到驗收條件都滿足。自己也還沒想清楚要寫什麼的話，先讓 Claude 訪談你、寫出大綱。步驟見 [docs/how-it-works.md 的「大的工作」](docs/how-it-works.md#大的工作先讓-claude-訪談你)與[「長任務」](docs/how-it-works.md#長任務先規劃再用-goal-跑到完成)。

## repo 裡有什麼

```
.claude-plugin/            plugin 與 marketplace 的設定檔
plugin/                    plugin 專用的 hook 設定、setup skill
todo/                      /todo 側欄（另一個 plugin，選用）
install.py                 備用裝法：安裝與移除
template/                  兩種裝法共用的檔案
  .claude/
    hooks/                 五支 hook、兩支共用模組、測試
    skills/dispatch-template/  派工 prompt 模板、模型選型表
    agents/verifier.md     驗收用的 subagent
    rules/dispatch-and-verify.md  什麼時候派 subagent、怎麼驗收
    session-log-kit/       session_log 的注入、寫入、歸檔腳本
  hooks-core.json          install.py 合併進 settings.json 的 hook 設定
  hooks-session-log.json   同上，session_log 用
  hooks-todo.json          同上，--todo 用
  CLAUDE.md.template       新建 CLAUDE.md 時用
  session_log.md.template、TODO.md.template
docs/
  how-it-works.md          一個 session 照什麼順序發生、要不要裝 session_log、怎麼改成自己的版本
  install-py.md            備用裝法：用 install.py 裝、更新、移除
tests/test_install.py      install.py 的測試（在 repo 資料夾跑 python tests/test_install.py）
index.html                 介紹頁
README.md、README.en.md    說明文件（繁體中文、英文）
```

在這個 repo 的資料夾裡開 `claude` 不會啟用任何 hook，東西都放在 `template/` 底下，裝進你的專案才會生效。

## 已知限制

- 規則檔和 `dispatch-template` 是寫給 Claude 看的，它不一定每次都照做；會強制的只有 hook 那幾項。
- hook 出錯時一律放行，不會卡住你，但壞掉時也不會有提示。
- 派工偶爾會被擋一次，載入模板後就會放行。常見的時機有兩個：進 plan mode 後第一次派工，以及對話被壓縮之後。對話超過 20 萬 token 又閒置約一小時，Claude Code 可能會自動壓縮（官方 [idleCompaction](https://code.claude.com/docs/en/settings-reference#idlecompaction)），所以離開座位回來也可能遇到。
- 額度：規則預設會派 opus 做第二意見和升級重派，verifier 固定用 `effort: high`，`/goal` 每回合還要另一個模型判斷條件，這幾項都比較吃額度。額度少的話，照規則檔「額度有限時」一節降級；派出去報模型不可用或額度不足時怎麼辦，也寫在規則檔。
- Claude 要改 `.claude/` 底下的檔案時，手動模式和 acceptEdits 會跳出詢問，看清楚它改什麼再同意。其他模式不一定會問你：auto mode 交給分類模型審查，dontAsk 直接拒絕，略過權限詢問的模式（bypassPermissions）直接寫入（官方 [permission-modes](https://code.claude.com/docs/en/permission-modes#protected-paths)）。
- 只支援 Claude Code。Codex 不讀 `.claude/`，裝好的東西在 Codex 裡沒有作用。

哪些派工不經過檢查、控制字元檢查漏掉什麼、哪些環境測過，見 [docs/how-it-works.md 的「檢查不到的地方」](docs/how-it-works.md#檢查不到的地方)。

## 回報問題

裝不起來、hook 誤擋或該擋沒擋，請到 [Issues](https://github.com/wayhong0928/claude-workflow-template/issues) 回報，附上作業系統和錯誤訊息；用 install.py 裝的，附上它或測試的輸出。

## 同系列

| 資源 | 適合誰 |
|---|---|
| [mis-thesis-guide](https://wayhong0928.github.io/mis-thesis-guide/) | 研究方法與論文寫作的知識庫，查觀念、查判準 |
| [一小時上手](https://wayhong0928.github.io/mis-thesis-guide/pages/ai-quickstart.html) | 只用 ChatGPT、Claude、Gemini 網頁版，想在一小時內建好論文助手（另有 [Claude Code、Codex 版](https://wayhong0928.github.io/mis-thesis-guide/pages/ai-quickstart-agent.html)） |
| [thesis-notes-template](https://github.com/wayhong0928/thesis-notes-template) | 想用 Obsidian 做文獻筆記，要現成的模板和填寫規則 |
| [mis-thesis-skills](https://github.com/wayhong0928/mis-thesis-skills) | 用 Claude Code 或 Codex，想讓 AI 陪你收斂方向、檢查研究問題 |
| [claude-workflow-template](https://github.com/wayhong0928/claude-workflow-template) | 用 Claude Code 做論文或研究專案，想要現成的工作流程設定：接續進度、派工模板、獨立驗收 |

## 授權

MIT，見 [LICENSE](LICENSE)。
