# 備用裝法：用 install.py 裝

公司電腦裝不了 plugin、或想把所有檔案都放在專案裡自己管，用這條。其他人照 [README 的 plugin 裝法](https://github.com/wayhong0928/claude-workflow-template#安裝讓-ai-幫你裝成-plugin建議)就好。環境需求（Claude Code、Python 的版本和檢查方法）見 [README 的環境表](https://github.com/wayhong0928/claude-workflow-template#安裝前確認環境)，Git 在這條路線可有可無，沒有就下載 ZIP。

## 讓 AI 幫你裝

在**你的專案資料夾**開 Claude Code 或 Codex（打 `claude` 或 `codex`），把下面整段貼給它。它會先檢查環境、缺什麼先問你要不要裝，每一步都等你同意才做。已經用 plugin 裝過的專案不要再跑這條，install.py 偵測到會停下來。

用 Codex 裝也可以，但裝好的東西只在 Claude Code 裡有作用，因為 Codex 讀的是 `AGENTS.md`、`.agents/skills/`、`.codex/hooks.json`，不讀 `.claude/`。Codex 預設的沙箱不能連網、只能寫目前的資料夾，所以下載 template 到暫存資料夾時，它會先請你核准。

```text
請幫我把 claude-workflow-template（https://github.com/wayhong0928/claude-workflow-template）裝進目前這個資料夾。每一步先說你要做什麼、要跑什麼指令，等我同意再做。不要自己改我專案裡原本的檔案，所有修改都交給它的 install.py（它會先備份）。

1. 檢查環境，逐項回報「有／沒有」和版本：
   - 作業系統，以及是不是在 WSL 裡（Linux 上 /proc/version 含 microsoft 就是 WSL）。在 WSL 裡的話，下面的 claude 和 python3 都要是 WSL 裡裝的，不是 Windows 那一側的。
   - Claude Code：claude --version，要 2.1.292 以上。
   - Python：依序試 python、python3、py（Windows 才試 py），要 3.8 以上。Windows 上如果跳出 Microsoft Store 或印出 "Python was not found"，算沒有。
   - Git：git --version。
2. 沒有 Python 或 Claude Code 版本太舊：停下來，告訴我怎麼裝或更新（Python：Windows 用 winget install Python.Python.3.12，macOS 用 brew install python，Ubuntu／WSL 用 sudo apt install python3；Claude Code：看它是怎麼裝的，原生安裝用 claude update，WinGet 用 winget upgrade Anthropic.ClaudeCode，Homebrew 用 brew upgrade claude-code），問我要不要現在做。我說不要，就到此結束。
3. 沒有 Git：問我要不要裝（Windows：winget install Git.Git；macOS：xcode-select --install；Ubuntu／WSL：sudo apt install git）。我說不要也沒關係，下一步改下載 ZIP。
4. 把 template 的 v1.1.0 版下載到暫存資料夾，不要放進我的專案。有 Git 就用 git clone --branch v1.1.0 --depth 1 https://github.com/wayhong0928/claude-workflow-template.git；沒有就下載 https://github.com/wayhong0928/claude-workflow-template/archive/refs/tags/v1.1.0.zip 再解壓縮。
5. 問我要不要裝 session_log（每次開 session 自動接上次的進度，會在專案裡多出 session_log.md 和 TODO.md）。給我一句建議：這個資料夾不是 git repo（例如論文資料夾、Obsidian 筆記庫）就建議裝；是程式 repo 的話可以不裝。再問我有沒有不能讓你改的原始資料（PDF、問卷原始檔、已送審的文件），有的話列出資料夾或檔案。
6. 先預演：python <暫存資料夾>/install.py <我的專案資料夾> --dry-run，加上 --session-log 或 --no-session-log；第 5 步列出的原始資料，每個路徑加一個 --protect <路徑>。把它列出的動作講給我聽；我同意後，拿掉 --dry-run 正式執行。指令裡的 python 換成第 1 步找到的那個。
7. 在我的專案資料夾跑 python .claude/hooks/tests/run_tests.py（python 一樣換成第 1 步找到的那個），最後一行是「N/N 通過」，前後兩個數字一樣就是全過。沒通過就把輸出貼給我，不要自己改 hook。
8. 如果 install.py 說它新建了 CLAUDE.md：一次問我一題，把裡面的【】填完；我答不出來的那一行就刪掉。
9. 刪掉暫存資料夾。回報：裝的版本（用 Git 下載的話，附刪除前在暫存資料夾跑 git rev-parse --short HEAD 的結果）、裝了什麼、哪些原本就有、備份放在哪、哪一步失敗或被我跳過。最後提醒我關掉 Claude Code，在專案資料夾重新打 claude，再打 /hooks 確認。
```

**AI 做完後你要檢查**：在專案資料夾重新打 `claude`，再打 `/hooks`，看得到 `PreToolUse`、`PostToolUse`、`PostCompact`、`UserPromptExpansion`、`UserPromptSubmit`、`Stop` 六類（裝了 session_log 會多一個 `SessionStart`）。

## 自己跑 install.py

下面的指令假設專案資料夾是使用者資料夾底下的 `碩論筆記`（`~` 代表使用者資料夾，Windows、macOS、Linux 都通用），換成你自己的。路徑有空白的話，整段用引號包起來。macOS、Linux、WSL 把 `python` 換成 `python3`。

1. 下載 [v1.1.0 的 ZIP](https://github.com/wayhong0928/claude-workflow-template/archive/refs/tags/v1.1.0.zip)，解壓縮到任何地方（不要解壓縮到你的專案裡）。會用 Git 的話，`git clone --branch v1.1.0 --depth 1` 也可以。
2. 在解壓縮出來的資料夾打開終端機（Windows：在資料夾空白處按右鍵，選「在終端機中開啟」；macOS：開「終端機」，打 `cd `（後面有空格）再把資料夾拖進視窗、按 Enter；Linux、WSL：用 `cd` 切過去），先預演（路徑換成你的專案）：

   ```
   python install.py ~/碩論筆記 --session-log --dry-run
   ```

   它會列出要新增幾個檔案、覆蓋哪些檔案、改哪些設定，不會真的動。不想裝 session_log 就把 `--session-log` 換成 `--no-session-log`；兩個都不寫，它會自己判斷（專案不在 git repo 裡就裝）。有不能改的原始資料，加上 `--protect pdf` 這類參數（見[保護原始資料](#保護原始資料)）。
3. 確認沒問題，拿掉 `--dry-run` 再跑一次。
4. 在終端機用 `cd ~/碩論筆記` 切到你的專案資料夾，跑 `python .claude/hooks/tests/run_tests.py`，最後一行是「N/N 通過」，前後兩個數字一樣就是全過。
5. 打開專案裡的 `CLAUDE.md`，把【】填完（install.py 有新建它的話）。
6. 在專案資料夾打 `claude`，再打 `/hooks` 確認。

## install.py 會做什麼

- 把 `template/.claude/` 底下的檔案複製到你專案的 `.claude/`。
- 把 hook 設定合併進 `.claude/settings.json`。你原本的設定都保留，只加這幾項。有給 `--protect` 的話，也在同一個檔案的 `permissions.deny` 加上保護規則。
- 有給 `--todo` 才會裝待辦功能（預設不裝，開場不會多出任何輸出）。裝了會把 `todo/scripts/` 的兩支腳本複製到 `.claude/todo/`，settings.json 加兩個 hook，開場列出待辦清單，改到 TODO 檔時檢查第一行格式。清單讀的是 Claude Code 設定資料夾裡的 `todo.config.json`（寫法見 [todo/README.md](https://github.com/wayhong0928/claude-workflow-template/blob/main/todo/README.md)）；還沒有這個檔時，開場只會印一行提示說找不到設定檔，提示裡提到的 `/workflow-kit:setup` 是 plugin 的指令，這條路線請照 todo/README.md 手寫設定檔。
- 專案沒有 `CLAUDE.md` 才新建一份。專案原本有 `AGENTS.md` 的話，新建的 CLAUDE.md 第一行是 `@AGENTS.md`，把它匯入；不這樣做，有了 CLAUDE.md 之後 Claude Code 就不會再自動讀 AGENTS.md。裝 session_log 時，在 CLAUDE.md 結尾加一段接力說明，前後有 `<!-- claude-workflow-template:start -->`、`<!-- claude-workflow-template:end -->` 標記。
- 裝 session_log 時，專案沒有 `session_log.md`、`TODO.md` 才各建一份。
- 專案在 git repo 裡時，`.gitignore` 加上 hook 執行時產生的本機狀態檔和安裝備份資料夾 `.claude/backup/`。

覆蓋或修改前（包括 `.gitignore`），舊檔會先備份到 `.claude/backup/workflow-template-<時間>/`。重複執行不會重複加設定。

hook 用的 Python 指令名寫在 `.claude/settings.json`，照安裝當下的環境設（Windows 常是 `python`，macOS、Linux 常是 `python3`）。

## 保護原始資料

不能改的資料夾或檔案，安裝時用 `--protect` 鎖住，給幾次都行：

```
python install.py ~/碩論筆記 --session-log --protect pdf --protect data/問卷原始檔.csv
```

它在 `.claude/settings.json` 的 `permissions.deny` 加上規則，專案外的路徑會寫成 `//d/research-data/**` 這種絕對路徑。之後要加，帶著 `--protect` 再跑一次，已經有的規則不會重複加。路徑裡有 `*`、`?`、`[`、`]` 的話，install.py 不會幫你寫，請手動加。規則長什麼樣、擋不到什麼，見 [README 的保護原始資料](https://github.com/wayhong0928/claude-workflow-template#保護原始資料)。

## 更新

下載新版，照上面的步驟再跑一次 install.py，它會先備份再覆蓋。

## 移除

先重新下載同一版 ZIP，在解壓縮出來的資料夾跑：

```
python install.py ~/碩論筆記 --uninstall
```

加 `--dry-run` 可以先看它會做什麼。移除時會做這些事，刪或改之前都先備份到 `.claude/backup/`：

- settings.json 拿掉這個 template 的 hook。拿掉後跟安裝前的備份內容一樣，就把那份原樣放回（排版不變）；安裝時才新建、拿掉後是空的，就刪掉。`permissions.deny` 的保護規則不會拿掉，原始資料繼續受保護，不需要的話自己從 settings.json 刪。
- 刪掉 `.claude/` 裡它裝的檔案和 hook 的狀態檔，裝過 `--todo` 的話，`.claude/todo/` 和那兩個 hook 也一起拿掉（`todo.config.json` 在設定資料夾，不會動）。之前的備份裡如果有同路徑的舊檔（可能是你安裝前就有的同名檔），結尾會列出位置，要放回去自己複製。
- CLAUDE.md 拿掉標記的那一段。`CLAUDE.md`、`session_log.md`、`TODO.md` 還是安裝時建的範本、你沒改過的話，直接刪掉；改過的是你的內容，不會刪。
- `.gitignore` 拿掉 hook 狀態檔那幾行。`.claude/backup/` 那行會留著，免得備份被 `git add .` 收進去；備份資料夾確定不要了，連同那行一起刪掉。
