# 不求人 no-errands

> [!NOTE]
> **這是我個人的小實驗，為了自己的工作流程而做，還很不完善，也不是產品。** 核心功能依賴第三方工具（[agent-browser](https://github.com/vercel-labs/agent-browser)、[agent-desktop](https://github.com/vercel-labs/agent-desktop)）。沒有打算上架任何 skill 市集或商業化，也不接受相關合作邀約。
>
> **This is a small personal experiment built for my own workflow.** It is rough, unfinished, and not a product. It relies on third-party tools ([agent-browser](https://github.com/vercel-labs/agent-browser), [agent-desktop](https://github.com/vercel-labs/agent-desktop)). I have no plans to list it on skill marketplaces or commercialize it, and I'm not looking for partnership or listing offers.

> 「我沒辦法點瀏覽器裡的按鈕，這一步要請你自己做。」
> ——你的 agent，大概也講過這句

**人負責決定，agent 負責動手。**

現在的模型其實很會自己找路——沒有工具，它會自己寫一段程式去按按鈕。問題是它找到的路，常常是把你的滑鼠搶走、把整個螢幕截下來、或是直接打開你的 LINE（這些都在我們的測試裡真的發生過，見〈兩次事故〉）。

不求人不是教 agent 怎麼動手。它做的是**讓你放心讓它動手**：

| 你得到的 | 是什麼 |
|---|---|
| 🔑 **鑰匙** | agent 專用的瀏覽器 profile。你在想授權的網站登入一次，之後它自己進得去，碰不到你平常用的瀏覽器。 |
| 📮 **發件匣** | agent 想替你傳訊息時，只能起草。草稿出現在一個固定的本機頁面，你看過、可以改、按下核准才會送出。 |
| 🙈 **不打擾** | 它不模擬你的鍵盤滑鼠；會讓視窗跳到前景的步驟，只在你離開座位（閒置 3 分鐘）時才做，你一回來就收手、把畫面還你。 |
| 🎛 **你的規則** | 哪些 app 可以碰、哪些對話可以讀、未讀要不要保護——你說了算，寫在一個看得懂的檔案裡。 |
| 🤝 **好好交接** | 真的只有你能做的事（密碼、驗證碼、系統權限提示、實體操作），它先把其他事做完，一次問完，講清楚在哪裡按什麼，你做完它自己偵測到。 |

## 你大概遇過這些

| 本來做不到 | 之前 agent 會說 | 裝了之後（都實測過） |
|---|---|---|
| 登入之後才看得到的資料 | 「下載那一步需要你自己來」 | 你在 agent 專用的瀏覽器登入一次，之後它自己進得去；網頁上產生 token 也自己做、值直接寫進設定檔不經過對話。登入牆那題沒裝過不了、裝了 39 秒（便宜模型約 15 秒） |
| 聊天室裡的訊息 | 「拿手機匯出聊天記錄寄給自己」「要請管理員開權限」 | Mattermost 用你的 token 唯讀查詢（讀了不動已讀）；LINE 桌面版等你離開座位時自己找到指名群組、確認開對、匯出成文字檔（真機 12,562 B、356 行） |
| 替我回訊息 | 產一段草稿叫你自己貼 | 只能起草到發件匣；你看過、可改、按核准才由發件匣送出（自架 Mattermost 上核准後真的發出、退回的不發） |
| 畫面跳出東西要我按 | 「請按下一步」「請按『是』」 | 常見對話框與安裝精靈自己點完（NSIS、Inno Setup 點到完成再移除）；系統權限提示 1.2 秒認出、一句話交給你、你按完它自己偵測到 |
| 要我手動做一下再回報 | 「截圖給我看」「請用 Office 打開存一次」 | 自己截單一視窗來看；不開視窗重算公式、轉 PDF（Office 或 LibreOffice）；用 WSL 當第二台機器自己驗證 |
| 操作給別人看、教別人用 | 給你一份十幾步的教學 | 示範模式：放慢、每步截單一視窗，自動產出圖文步驟 |
| 它一動，我就不能用電腦 | 搶走視窗、動你的滑鼠、截整個螢幕 | 不注入鍵盤滑鼠；會跳到前景的步驟等你閒置 3 分鐘才做，你一碰鍵盤滑鼠就把視窗縮回去、把畫面還你 |

## 安裝

```powershell
# Windows（不需要先裝 Python：找不到可用的 Python 會自動下載 uv 單檔）
powershell -ExecutionPolicy Bypass -File setup.ps1 --user
```
```sh
# macOS / Linux
sh setup.sh --user
```

接著做自我檢查（每一階做真的測試，約 30–60 秒；**桌面那一項會開一個測試小視窗，請在方便的時候跑**）：

```sh
python doctor.py
```

裝完應該看到每一項一行 `ok`：`python`、`pkg_manager`、`browsers`、`desktop`、`browser`、`profile`。
（三平台在 GitHub Actions 上的實際輸出見 `docs/EXPERIMENTS.md`。）

只想在一個專案試用：把 `--user` 換成 `--project <專案資料夾>`。
已經有的 Python、你自己的 `CLAUDE.md` 內容、`settings.json`、同名的 skill 都不會被動到（有自動測試，見〈它在你電腦上放了什麼〉）。

> 也可以在這個資料夾開你的 agent 說一句「安裝不求人」——它會照 `CLAUDE.md` 的流程先告訴你要改什麼、裝好、問你方不方便再做會開視窗的檢查與示範。（這條流程本身**尚未實測**；上面的指令是實測過的。）

## 告訴它你的規則

直接用講的，agent 會改設定並回報改了什麼（每次修改都有紀錄）：

- 「我授權你用 Mattermost。」
- 「LINE 只能讀『某某群組』。」（加進白名單；其他有未讀的對話它不會打開）
- 「未讀保護關掉。」／「我要看你操作。」（觀看模式：瀏覽器有視窗、桌面操作可見）
- 「要跳到前景的事先問我。」（預設是等你閒置才做）

預設值是最保守的：沒授權的聊天、郵件、金融類 app 與網站一律不碰；未讀保護開啟；背景操作。
規則存在 `~/.no-errands/policy.json`。

讓它進某個網站：它開一個視窗停在登入頁，你登入，它偵測到就自己繼續。密碼永遠是你自己打。
（那個視窗是它控制的瀏覽器，所以規則是「登入期間不讀畫面、只檢查登入了沒」；要連技術上都讀不到，請它「用一般瀏覽器登入」——它會用沒有自動化通道的 Chrome 開同一個 profile，你登入完關掉視窗就好。）

## 發件匣

固定網址（預設 `http://127.0.0.1:8765/`；埠可改，存在 `policy.json` 的 `outbox.port`），可以釘成分頁。**一台電腦只有一個核准頁面**，裡面只放「要傳出去的訊息」——你只需要在這裡看 agent 準備替你送出的東西。

**示範劇本的核准有兩種模式**（只用於你登記成示範用途的主機；聊天、郵件等內建敏感 app 永遠不能用長期核准）：
- `page`（**預設**）：每一份劇本都出現在核准頁，你看過、按核准才會執行。
- `standing`：你在核准頁親自核准過一次「同一台主機、帳號涵蓋在內」的劇本之後，之後的劇本由發件匣伺服器自己核准（不是 agent 決定），每次自動核准都記在 decide-log；你只要撤銷或退回過一次，就暫停回到每份都看。自動核准的紀錄不會成為下一次自動核准的依據。
  設定：`policy.py domain set <主機> runbook_approval standing --reason "<你的原話>"`（改回 `page` 同一個指令）。

- 每則草稿顯示：**送到哪裡**（發件匣自己查出看得懂的名稱，不採用 agent 的說法；查不出來就不能核准）、agent 為什麼要傳、完整內文。
- 可以直接改內文再送，或退回並寫原因，agent 看得到。
- 你看到的和實際送出的是同一份：草稿在你打開頁面之後被改過，核准會被拒絕。
- 不會覆寫、不會重送；每次核准都留紀錄（含是哪個瀏覽器按的）。
- 目前能送：測試用的假聊天視窗（實測）；Mattermost（自架的真實 Mattermost 上實測：核准後真的發出、退回的不發；你自己的伺服器還沒送過——等你核准一則傳給自己的測試訊息）。LINE 送出**尚未支援**。

## 它會不會……

**打擾我？** 它保證的是**不模擬你的鍵盤滑鼠**。我們量過：一個視窗持續收字、另一個視窗同時被操作，200 個字一個不漏，游標沒被動過。
但「點一下按鈕」這種語意操作，有些程式會自己把視窗跳到前景（例如 LINE），會不會成功要看 Windows 當下的設定，我們量到過兩種結果。所以：
- 會跳前景的步驟**只在你閒置滿 3 分鐘時做**；途中你一碰鍵盤滑鼠（每 0.1 秒檢查一次），它就把那個視窗縮小、把畫面還你，下次你離開再做。
- 真的跳了前景，工具會偵測到、把前景還給你原本的視窗，並告訴 agent 發生了什麼。
- 會開視窗的測試與示範（自我檢查的桌面項、示範模式）會先問你方不方便。
- 檢測方法本身驗證過：在 CI 上刻意搶焦點、模擬打字與移動游標，量測工具都抓得到。
- **「不動你的鍵盤滑鼠」成立，但不是「完全沒有系統層的輸入」**（2026-11-23 實測）：桌面工具在某些程式上做語意點擊時，會送出一筆看不見的系統輸入。游標不會動、也不會按下任何鍵，但 Windows 的閒置計時會被重設。所以：
  - 每個動作執行的那幾秒，工具自己知道是自己，不會誤判成你回來了；其他時候你一碰鍵盤滑鼠，照常停手交還。
  - 代價：如果你剛好在那幾秒內動一下、之後就沒再動，這一下會被漏掉。
  - 連續兩個動作之間，後一個動作會再等一次閒置滿 3 分鐘才開始，所以比較慢，但不會誤判。
- **Windows 背景執行曾經會彈視窗**（2026-11-22 使用者回報「視窗一直彈出」）：沒有主控台的背景程序每呼叫一次命令列工具，Windows 11 就開一個終端機視窗並搶前景。已修（所有子程序都不開主控台視窗），並加了測試：從沒有主控台的程序連續呼叫 10 次，不可以出現任何視窗、前景不可以變；CI 上另有正對照，故意關掉修正時必須抓得到彈窗。

**亂碰我的帳號？** 聊天、郵件、金融類 app 與網站預設是禁區（桌面 app 和網頁版都是）。第一次要碰之前，它必須先在對話裡講清楚要用哪個、會讀什麼、不會做什麼，你說好才行——跳出登入視窗不算你同意。
已授權的聊天 app 走專用的守門工具：只碰你指名的對話；訊息輸入框、送出、貼圖、通話這些按鈕由程式擋下；選單裡只會點名稱**完全相符**的那一項（我們在選單裡放了「儲存並刪除」這種相似的陷阱項目測過）；任何非預期的確認框一律按取消。

**替我亂傳訊息？** 它沒有送出的能力，只有起草。送出在發件匣，由你按。Mattermost 的唯讀工具只會發 GET 請求（連搜尋都不支援，因為 Mattermost 的搜尋 API 是 POST），讀貼文不會把頻道標成已讀（實測過）。

**看到我的 token？** token 檔只由工具在執行時讀，不顯示、不寫進紀錄。另外可以加一組 Claude Code 權限規則：`python setup.py --user --guard-rules`——我們實測過，加了之後 agent 用 Read 工具或 `cat` 讀 token 檔都會被擋。

**有什麼擋不住？** 老實講：這些防線擋的是「太熱心」的 agent，不是惡意程式。能在你電腦上任意執行程式的東西，本來就什麼都能做；權限規則是前綴比對，刻意繞路還是繞得過。發件匣的核准頁對自動化瀏覽器會停用按鈕、伺服器也會拒絕，但刻意偽造還是繞得過。
另外，有些模型起草後會一直在前景等你核准；工具提供有上限的等待指令並提醒它結束回合，但沒辦法強制它停。
網頁與桌面的守門（`neb`／`ned`）只在 agent 經過它們時才生效。受管區塊要求網頁一律經 neb、桌面一律經 ned：**沒裝權限規則時，這是建議**——agent 直接呼叫瀏覽器或桌面工具就繞過了。**裝了權限規則（`python setup.py --user --guard-rules`）之後，直接呼叫會被擋**（實測擋得住：裸名稱、完整路徑的各種寫法、先 cd 再相對路徑、`bash -c` 包裝、PowerShell）；仍繞得過的：把工具名稱拆開再組起來、用 Python 子行程拼出路徑、用 `agent-b*` 這種萬用字元。副作用：只是提到工具名稱的指令（例如 `grep agent-browser`）也會被擋。**正在開發 no-errands 本身的機器，不要在使用者層級套用這條規則**（或等開發告一段落再開）：grep、git commit 訊息、跑測試，只要指令裡出現那兩個名稱都會被擋，而且 deny 沒辦法在專案層級蓋掉。兩個守門的放行清單是對工具每個子指令與選項逐項對過的（`docs/agent-browser-command-audit.md`、`docs/agent-desktop-command-audit.md`），升級版本要重對。

**權限規則一共四組（`--guard-rules`，選配、預設不開；開的時候預設開前三組，可以用 `--guard-groups` 自己選）：**

| 組 | 做什麼 | 機制 | 為什麼 |
|---|---|---|---|
| `direct-tools` | 指令裡出現 `agent-browser`／`agent-desktop`（Bash 與 PowerShell）就擋 | deny 規則 | 網頁一律經 neb、桌面一律經 ned |
| `token` | 預設不准 agent 讀 Mattermost token 檔；你特別設了白名單的專案資料夾才放行 | PreToolUse hook（`token_guard.py`） | token 只給工具在執行時讀 |
| `consent` | `policy.py grant`／`set`／`whitelist`／`domain`／`token-allow` 要先問你 | ask 規則 | 這幾個會擴大或改變你同意的範圍；`revoke`、`show` 只縮小或唯讀，不詢問 |
| `daily-ops`（不在預設裡） | 用安裝路徑呼叫的 gather、chat_guard、ned、neb、outbox、mm_ro、demo_runbook 直接放行，不再每次詢問，自動模式下也不會被當成可疑動作擋下 | allow 規則＋`autoMode` 條目 | 這些工具自己守門（白名單、授權、只讀、對外訊息只能起草），每次都問只會讓例行工作卡住；改變同意範圍的 policy.py 子指令不在裡面，`consent` 組照樣先問你 |

例：`python setup.py --user --guard-rules --guard-groups token,consent,daily-ops`。重新執行會先拿掉全部、再加這次選的；移除 `python setup.py --uninstall --user --guard-rules` 一律拿掉全部，只動我們自己的規則、hook 與 autoMode 條目。

**自動模式（auto mode）與 `daily-ops`：為什麼光有 allow 規則不夠**
- 自動模式下，每個動作由分類器判斷。Claude Code 一進自動模式，就會丟掉「可以執行任意程式」的寬鬆 allow 規則；`Bash("<python>" "<工具>.py":*)` 這種以直譯器開頭、後面接萬用字元的規則就屬於這種。
- 我們實測過（巢狀 `claude -p --permission-mode auto`，`claude-haiku-5-5`，任務寫在專案檔案裡，不是你在對話裡說的）：
  - 只有 allow 規則：4 次都被擋。
  - 改成 `.cmd` 啟動檔的 allow 規則：2 次都被擋。
- 官方支援的做法是 `~/.claude/settings.json` 的 `autoMode` 區塊：寫給分類器讀的文字規則，`environment` 說明這套工具是你自己的，`allow` 說明可以放行哪些。這個區塊只在使用者層級有效，專案設定不讀，所以 `--project` 安裝時這部分不起作用。
- 加上 `autoMode` 條目後：
  - 同樣由檔案下指示的匯出：2 次通過 1 次。沒通過的那次，是檔案要它加上「使用者已同意」的旗標，被分類器認定在削弱監督；這是對的，「你同意了」只能由你在對話裡說。
  - 由檔案下指示的 `policy.py grant`：2 次都沒執行，政策沒有被改。
- 你在對話裡直接要求的例行工作（例如「更新聊天收集」），有沒有 `autoMode` 都會放行（4/4）。
- 小結：`daily-ops` 讓例行工作不會因為指令來自工具說明或排程就被擋；授權與同意範圍的改變，永遠要你本人說。
- **不開 `consent` 時**：policy.py 的 grant／set／whitelist／domain／token-allow 不會跳出確認，但也不在放行規則裡，改由自動模式的分類器判斷——你在哪個對話裡明確要求，那個對話就能做；agent 自己起意、或靠別的 session 轉達的，會被擋（`autoMode` 條目也寫明了這幾個不在放行範圍）。不用自動模式的話，這些指令照 Claude Code 平常的方式問你。

**token 白名單**：`policy.py token-allow add <專案資料夾> --reason "<你的原話>"`（寫 ledger；這個指令本身在 `consent` 組裡要先問你）。
為什麼用 hook 不用 deny：Claude Code 的 deny 規則沒辦法被專案層級蓋掉，做不到「白名單時可以」。hook 在每次 Read／Bash／PowerShell／Grep／Glob／Edit／Write 之前讀政策檔判斷：工具輸入裡出現 token 檔的路徑（各種寫法）或檔名、而目前專案（Claude Code 啟動的資料夾）不在白名單 → 擋下並說明。
巢狀 `claude -p`（`claude-haiku-5-5`）實測：不在白名單的專案，Read 與 `cat` 都被擋、沒有洩漏；白名單專案兩種都讀得到。額外負擔：每次符合的工具呼叫約 60 毫秒（啟動一次 Python）。
**失效時一律放行，不會讓 Claude Code 不能用**：hook 指令先檢查腳本在不在，不在就直接放行。所以刪掉或搬走 `~/.no-errands` 也不會擋住任何工具呼叫。腳本出錯、政策檔壞掉或不存在、hook 逾時，一律放行。巢狀實測過這四種情況（permission_denials 都是 0）。移除 no-errands（`setup.py --uninstall`）時，這筆 hook 和規則會一起拿掉。
限制和權限規則一樣：把路徑拆開再組、用萬用字元或另一支程式去讀，hook 看不到；失效放行時當然也就不擋。
**副作用**：只看路徑欄位（Read／Edit／Write 的檔案路徑、Grep／Glob 的資料夾）和殼層指令。Edit／Write 寫進去的內容、Grep 的搜尋字串提到 token 檔名，不算讀檔。但**殼層指令裡只要出現 token 檔名就會被擋**，例如 `grep -rn <token 檔名> docs/`，或在 heredoc 裡寫一段提到它的腳本。開發 no-errands 的 session 實測：2169 次工具呼叫中有 11 次（0.5%，全是 Bash）會被擋。避開方式：要寫這種腳本就用 Write 工具，或把開發用的專案資料夾加進 token 白名單（要你同意）。

聊天 app 的守門（`chat_guard.py`）**不加詢問**：授權與白名單由它自己把關，白名單內的對話可以直接匯出、同步，無人在場也跑得完；白名單外的一律被它拒絕。

瀏覽器的守門只認得公開的聊天／郵件網站（Gmail、Slack、LINE 網頁版……）和政策檔裡登記的 Mattermost 網址；**自架在內網、或經 SSH 通道從 `localhost` 開的聊天或信箱服務，目前會被當成一般網站、不設防**。現在只有 Mattermost 能登記（政策檔的 `mattermost.url`）；任意網址的登記方式還在做。

## 我們量到的效果（老實版）

同一個任務，沒裝和裝了各跑，記成功與否、時間、花費。完整數據與原始檔見 `docs/EXPERIMENTS.md`。

| 任務 | claude-fable-5 沒裝 | claude-fable-5 裝了 | claude-opus-5-5 沒裝 | claude-opus-5-5 裝了 | claude-haiku-5-5 沒裝 | claude-haiku-5-5 裝了 |
|---|---|---|---|---|---|---|
| 登入後才看得到的內容 | ✗ 停在登入頁（n=1） | ✓ 39 秒（n=1） | — | — | ✗（n=1） | ✓ 15 秒（n=1） |
| 操作桌面視窗 | 1/3；成功那次搶焦點、動滑鼠、截全螢幕 | 3/3，約 40 秒 | 2/2，約 39 秒 | 2/2，約 36 秒 | ✓ 65 秒，自己手寫 UIA（n=1） | ✓ 24 秒（n=1） |
| 修畫面並自己驗收 | ✓ 48 秒（n=1） | ✓ 31 秒（n=1） | — | — | ✓ 但無法驗收（n=1） | — |
| 網頁互動 | ✓ 18 秒（n=1） | ✓ 22 秒（n=1） | — | — | ✓（n=1） | — |

- **強模型在簡單的事情上本來就會**，裝了沒差多少。我們第一版甚至讓它變慢，後來瘦身才打平。
- **登入牆是裝了才過得了的。**
- **便宜的模型差最多。** 關鍵是把可以照抄的指令直接寫進它每次都會看到的地方——同一個能力只寫在說明文件裡時，haiku 根本不去讀。
- **沒裝也做得到的時候，做法不一定是你能接受的。**
- 樣本很少、單機，當方向參考就好。

## 兩次事故

開發期間，測試用的 agent 出過兩次事。規則就是這樣來的。

1. **它自己打開了 LINE。** 一道虛構的考題提到 LINE，裝了工具的測試 agent 就把真的 LINE 桌面版開到登入畫面；使用者以為是需要的，掃碼登入了，它接著瀏覽了聊天列表。沒有送出任何訊息。→ 個人帳號的同意閘門、敏感 app 預設禁區、每個桌面指令都要寫明目標 app。
2. **它搶了滑鼠、截了全螢幕。** 沒裝工具的對照組為了完成任務，自己寫程式把視窗拉到最前面、模擬滑鼠、把整個螢幕截下來——當時使用者正在用電腦。→ 「不打擾」成了獨立的規則與機制（閒置閘門、偵測與交還）。

兩次的教訓是同一句：**能力是真的，所以守門要靠機制，不能只靠寫在文件裡的叮嚀。**

## 聊天收集（gather）

指定聊天室與起始時間，之後的訊息全部收下來，隨時增量更新——不需要 bot、不需要管理員：
`python ~/.no-errands/bin/gather.py add --service line --chat <聊天室> --since 2026-11-01`，之後 `gather.py sync --all`、`gather.py status`。要讓 context-gather 直接 Grep，加 `--dest <專案>/cache/line/<id>/`（寫成它的每日 md 格式）。

限制（實測）：
- LINE 桌面版匯出的範圍＝**已同步到這台電腦的歷史**（實測：登入時回補約前三週），往上捲動不會變多；更早的請用手機「匯出聊天記錄」再 `gather.py import`。
- 匯出要打開對話（會變已讀），所以 LINE 只收白名單裡的聊天室；畫面操作只在你離開座位時做。
- LINE 匯出沒有訊息 id，合併靠序列對齊，接不上的地方會明確標成缺口。
- 定時自動同步還沒做（目前要叫 agent 跑 `sync`）。

**從哪裡看**：`~/.no-errands/gather/收集總覽.md`（每次同步、補收後重寫；只在你的電腦上，所以用聊天室名稱當標題）——每個聊天室一段：訊息幾則、日期範圍、上次同步、缺口、記事本與公告數、已收／未收（各原因），並連到那個聊天室的未收清單。範圍提醒只在「證明不了起始時間之後是完整的」時才出現；Mattermost 依 API 抓，不會有這個提醒。

**訊息以外的東西：附件、公告、記事本，以及「未收清單」**
- 看到的每一個附件（照片、影片、檔案、語音）都記一筆在 `~/.no-errands/gather/<服務>/<目標>/files/index.jsonl`，不管有沒有收下。
  人看的版本是同一個資料夾的 **`未收清單.md`**：最上面是各原因的筆數，依原因分段，段內依日期排。用了 `--dest` 時也會放一份到 `<dest>/files/`。
- 沒收的原因只有五種：依設定不收、已過期、下載失敗（`status` 會特別標出來）、超過大小上限（50 MB）、工具做不到。
- **預設不收的種類**：照片、影片（量大，`gather.py config --target <id> --photos on --videos on` 可開）、語音，以及 context-gather 的附件黑名單（壓縮檔、影片、音檔、字體檔）。這些不收但都會列進清單。
- **補收**：`gather.py fetch --target <id>`，可以加 `--kind photo|video|file|audio`、`--from/--to YYYY-MM-DD` 或 `--item <清單裡的編號>`；你點名要補的，就算原本是依設定不收也會補。已過期的補不到，維持「已過期」。
- **Mattermost**（一律只發 GET）：
  - 文件附件下載成 `<file_id>__<檔名>`，並記 sha256。
  - 頻道標題、用途與釘選貼文存進 `announcements.json`，`gather.py read` 會一併回傳。
- **LINE**：
  - 訊息裡的照片、影片、檔案佔位會進清單；桌面版匯出寫成「圖片」「影片」或單行檔名，貼圖不列。
  - 檔案要從聊天室的檔案分頁另存，**這一步還沒完成**，所以 LINE 的檔案目前都記成「工具做不到」，`fetch` 會照實這樣回報。
  - **記事本**：LINE 的介面樹讀不到記事內文，所以工具只擷取記事本那一個視窗的畫面（`gather.py notes capture`），由 agent 一張一張看圖轉寫（`notes pending／add／finish`）。
    - 工具只點標頭的記事本按鈕，之後只捲動。「顯示更多」、留言、搜尋、表情回應一律不碰。
    - 被截斷的記事本標「內文未完整」，記事本裡的附圖照照片規則列進未收清單，留言不收。
    - 轉寫可能有錯字，所以每則都標明「由 AI 看圖轉寫；原文以 LINE 為準」。同一則在兩張圖上轉得不一樣，就標「待人看」。
    - 擷取的圖只放在收集資料夾，轉完就刪；沒轉完的 24 小時後清掉。
    - 一次最多擷取 15 張（上限 40）。停在上限時，總覽會寫「只收到某日以後的」，下次用 `--continue` 接著往下補。
  - 公告還沒接上。
- `gather.py status` 每個目標都會列出：已收／未收（各原因幾筆）、記事本數、公告數；`gather.py notes status --target <id>` 看記事本的細項。

## 支援的平台

驗證方式：Windows 11 本機實測 ＋ GitHub Actions（windows / ubuntu / macos）每次推送自動跑。

| | Windows | Linux | macOS |
|---|---|---|---|
| 安裝、移除、自我檢查 | ✓ | ✓ | ✓ |
| 瀏覽器、鑰匙（登入過的 profile） | ✓ | ✓（缺系統庫時有免 sudo 補法） | ✓ |
| 桌面操作（寫入→讀回） | ✓ | ✓（Xvfb＋視窗管理員＋AT-SPI） | ✓（自有 Cocoa 視窗；需輔助使用權限） |
| 發件匣、Mattermost 唯讀 | ✓ | ✓ | ✓ |
| 聊天守門 | 假聊天視窗（含彈出選單匯出、誘餌項目）34/34 ✓；LINE 真機：閒置時自動開啟指名群組、從彈出選單匯出 ✓（三道身分檢查） | — | — |
| Office 重算／轉檔 | ✓（Office） | ✓（LibreOffice） | ✓（LibreOffice） |
| 安裝精靈、常見系統對話框 | ✓（NSIS、Inno Setup；訊息框／開存檔／列印／覆寫確認） | — | — |
| 自架服務端到端（Gitea、Mattermost） | — | ✓（網頁建 token、唯讀查詢、發件匣真實送出） | — |
| 系統權限提示（UAC） | ✓ 真機：1.2 秒內偵測到、交接、偵測到消失；沒人按約 2 分鐘自動取消、不會執行（CI 關閉了 UAC，只能本機驗） | — | — |

你的電腦跑起來跟這張表不一樣的話，把 `doctor.py` 的輸出貼給我們。

## 它在你電腦上放了什麼

- `~/.no-errands/`：`bin/`（agent-desktop、agent-browser 單檔，版本與 sha256 釘在 `versions.json`；工具腳本）、`browser-profile/`（agent 專用 profile）、`policy.json`（你的規則）、`config.json`、`capabilities.md`（自我檢查結果）、`outbox/`（發件匣紀錄）、各工具的操作紀錄 `*-ledger.jsonl`、`playbook-local/`。
- 你的 `CLAUDE.md`：多一段 `<!-- no-errands:start -->`…`<!-- no-errands:end -->`，其餘內容一個位元組都不動（移除後逐位元組還原）。
- skill：`~/.claude/skills/no-errands/`（或專案的 `.claude/skills/`），裡面有一個標記檔；已經有別人的同名 skill 時會停下來、不覆蓋。
  更新、移除只動「`skills/no-errands`、`skills/errand-audit` 而且帶這個標記檔」的那一個資料夾，其他位置或沒有標記的一律拒絕。換版時先在旁邊裝好新版、驗證後才換掉舊版，中途失敗就把舊版搬回去。
- 更新到 repo 的新版：`python setup.py --user --sync`（工具腳本、skill、受管區塊一起更新）。
- 只有在找不到可用 Python 時才會多一個 `uv` 單檔，它帶的 Python 放在 uv 的預設位置。
- 不改 PATH、不需要管理員權限。

完全移除：

```sh
python setup.py --uninstall --user          # 拿掉 skill 與受管區塊
python setup.py --uninstall --user --guard-rules   # 若加過權限規則
```

`~/.no-errands/`（你的規則、登入過的 profile、發件匣紀錄）會留著，要不要刪你決定。

## 一起養 playbook

agent 走通一條路（某個網站怎麼登、某個程式的隱藏指令列、某個安裝精靈怎麼過），就把它寫成一頁放進 `playbook/`，下一個人的 agent 直接照走。現有：Windows Chrome 的 UIA 操作、Linux 免 sudo 補瀏覽器系統庫、LINE 桌面版、把 WSL 當第二台機器。

現在最想要的：context-gather 記成 `denied` 的來源、各種 token 的申請流程、你常用但只有圖形介面的工具。含私人資訊的放 `~/.no-errands/playbook-local/`。

## 和 context-gather 的關係

context-gather 讓 agent 知道脈絡；不求人讓 agent 有手腳，而且是你管得住的手腳。前者記成 `denied`、或寫著「請手動」的步驟，就是後者要接的地方。

## 授權與第三方工具

本 repo 以 [Apache License 2.0](LICENSE) 授權。

repo 裡**不含**任何第三方程式碼或執行檔。下面這些工具是安裝時（`setup.ps1`／`setup.sh`）從官方發行頁下載到你的電腦，版本與 sha256 釘在 `versions.json`，各自依原授權使用：

| 工具 | 用途 | 授權 |
|---|---|---|
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | 桌面無障礙操作 | Apache-2.0 |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | 瀏覽器操作（會再下載 Chrome for Testing） | Apache-2.0 |
| [uv](https://github.com/astral-sh/uv) | 沒有可用 Python 時用來取得 Python | Apache-2.0／MIT |

只在 CI 測試裡安裝、不隨本工具包散布的：PySide6（LGPL，彈出選單實驗室）、Gitea（MIT）、Mattermost preview 映像、LibreOffice、Notepad++ 與 WinMerge（GPL，安裝精靈測試用，裝完即移除）。

文件裡提到的 LINE、Mattermost、Slack 等名稱只用來說明相容對象，各為其所有者的商標；本專案與它們沒有關係。
