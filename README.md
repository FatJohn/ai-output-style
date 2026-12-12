# ai-output-style

讀者：想讓 Claude Code 換一種回覆方式的工程師
型別：入口

> **In English:** A custom [output style](https://code.claude.com/docs/en/output-styles) for Claude Code, written for engineers who can read code and diffs. Replies lead with the conclusion, explain unfamiliar terms in one sentence, give a reason with every recommendation, and label finished work as verified, waiting on CI, or not verified. The style file is in English and tells Claude to reply in Traditional Chinese (Taiwan); edit that line to get another language.

這個 repo 放的是 Claude Code 的自訂 output style。output style 是一份 Markdown 指令檔，決定 Claude 在整個 session 裡用什麼語氣和格式回覆。收錄的 style 有一份：[`engineer.md`](output-styles/engineer.md)，名稱是 `Engineer`。

Engineer 寫給看得懂 code 和 diff 的工程師：想先看到結論、不想讀過程，但遇到不熟的名詞、代號或決定時，希望當場就有一句說明。

開了之後，Claude Code 的回覆會有這些不同：

- **結論在最前面**：先講結論，再講為什麼；過程和走過的死路等你問才講。
- **版面是平的**：用短段落，一段只講一件事，不靠巢狀清單和粗體堆層次。
- **陌生的東西當場說明**：不熟領域的名詞第一次出現時，用一句話說它是什麼、在這裡為什麼有關係；票號、PR 號、文件章節後面也跟一句它是什麼。
- **建議附理由，決策題好回答**：每個建議都有一句為什麼；要你決定時最多兩個選項，並說出你缺哪個資訊、它會選哪個，要你回答的問題編號放在最後。
- **「好了」有分級**：跑過的附上指令與輸出關鍵行，等 CI 的說等 CI，沒跑過就說沒跑過；不確定的地方會標出來，不拿推測填空。

## 前後對照

情境是貼上這週的票和 PR，問「先做哪個」。兩段都是示意，不是逐字的實際輸出；票號與內容是虛構的。

沒開 Engineer：

```markdown
## 現況

| 項目 | 狀態 | 卡在哪 |
|---|---|---|
| #420 | To Do | 還沒人動 |
| #412 | PR #88，CI 綠 | 只差 merge |
| #398 | PR #91，CI 紅 | 測試失敗 |

## 建議順序

1. **Merge #88**
2. **處理 #420**
   - **client 帶上 idempotency key**：§4.2 規定必須帶
   - **確認 server 會去重**
3. **修 #91 的 `image_cache_test`**：可能要調整 origin 設定
```

開了 Engineer：

```markdown
先做 #420（結帳頁按返回鍵會重送訂單的 bug），因為已經有 3 位客人被重複扣款，其他項目都沒有正在造成損失。

修法我建議由 client 帶 idempotency key，因為 docs/checkout.md §4.2（下單 API 的規格）已經要求帶，client 卻沒帶。

PR #88（離線時購物車數量歸零的修正）可以直接 merge，因為 CI 已過，也有人 approve。

PR #91（更換圖片 CDN 的 origin）排在後面，因為 CI 還沒過。origin 是 CDN 沒有快取時回頭拿圖的來源伺服器，換錯會影響全站圖片。測試為什麼失敗我不確定，手上沒有 log。

要你回答的：

1. server 會用 idempotency key 擋掉重複訂單嗎？會的話只改 client，不會的話 server 要一起改。你缺的是 server 端的實作狀況；確認之前，我會選兩邊一起改。
```

## 和內建 style 的差別

Engineer 補的是 Concise 和 Explanatory 之間的空隙。作者用 Concise 約兩個月後粗略回顧自己的追問，集中在「為什麼這樣決定」「這個代號指什麼」「這個名詞是什麼」，很少是要求整體寫長一點。Explanatory 的 `Insight` 區塊會解釋程式碼為什麼這樣寫，但不負責說明代號、名詞，以及寫程式以外的決定。

內建 style 就夠用的情況：

| 內建 style | 回覆的特色 | 什麼時候用它就好 |
|---|---|---|
| Default | Claude Code 的標準指令，不加 style | 對回覆方式沒有不滿意 |
| Concise | 先講結果，省略開場、過程敘述與結尾回顧 | 只嫌回覆太長，名詞和代號都看得懂 |
| Explanatory | 加上 `Insight` 區塊，解釋程式碼背後的選擇 | 正在熟悉一份 codebase |
| Learning | 同樣有 `Insight`，並留一小段程式碼給你寫 | 想邊做邊練習 |
| Proactive | 直接動手，例行決定自己做合理假設 | 想讓它少問、多做，方向錯了再糾正 |

## 安裝（macOS）

1. 把 repo clone 到固定的位置：

   ```sh
   git clone https://github.com/FatJohn/ai-output-style.git ~/ai-output-style
   ```

2. 把整個目錄 symlink 進 Claude Code 的使用者層目錄，這樣新增 style 檔不用重裝：

   ```sh
   ln -s ~/ai-output-style/output-styles ~/.claude/output-styles
   ```

   `~/.claude/output-styles` 已經存在時不要跑這一行，連結會建到那個目錄裡面；改成複製單一檔案：`cp ~/ai-output-style/output-styles/engineer.md ~/.claude/output-styles/`。

3. 依自己的情況改 `engineer.md`（用 `cp` 安裝的改 `~/.claude/output-styles/engineer.md`，改 clone 裡的那份不會生效）。回覆語言（繁體中文台灣用語）、熟的領域（Flutter、.NET、前端）與不熟的領域（K8s／infra、CDN、OIDC／OAuth、手機原生開發、資料庫）寫的都是作者的狀況。
4. 重開 Claude Code，執行 `/output-style engineer`。這個指令需要 v2.1.269 以上，也可以從 `/config` 的 **Output style** 選。

選擇會存進該專案的 `.claude/settings.local.json`。要讓所有專案都預設用它，在 `~/.claude/settings.json` 加上 `"outputStyle": "Engineer"`。這裡的大小寫要和 style 名稱一致，而且專案自己的設定會蓋過這個值。

切換 style 從下一則訊息起生效（需要 v2.1.251 以上）。修改 style 檔的內容則要重開 Claude Code，因為檔案只在啟動時讀取。

## 寫這些檔的時候記得

- **body 越短越好**。style 的內容每次 request 都會送出，寫得越多，最重要的那兩三條越容易被稀釋。
- **只放「輸出長什麼樣」**。專案慣例與程式碼庫脈絡屬於 CLAUDE.md；可重用流程與長規格（例如 ASD-STE100 的全套寫作規則與字典）做成 skill，需要時才載入。
- **保留 `keep-coding-instructions: true`**。這裡要改的只是溝通方式，這個欄位讓 Claude Code 保留內建的軟體工程指令（如何界定改動範圍、怎麼驗證）。它只在完整版 system prompt 有作用；較新的模型預設用精簡版，裡面沒有那一段，設不設都一樣。
- **只作用於主對話**。subagent 跑自己的 system prompt，不受這份 style 影響，所以回報格式要寫在 agent 定義或派工 prompt 裡。fork 是例外，它繼承主對話的 system prompt。
- **它是指令，不是保證**。每次都必須發生的事（例如改檔後自動排版）要用 hook。
- **其他工具的 style 各開子目錄**（例如 `codex/`），Claude Code 的留在最上層的 `output-styles/`。

事實來源：[Output styles](https://code.claude.com/docs/en/output-styles)、[Environment variables](https://code.claude.com/docs/en/env-vars)（哪些模型預設用精簡版 system prompt）。2026-12-12 核對，Claude Code 2.1.346。

## 授權

採用 [MIT License](LICENSE)，可以自由使用、修改與散布，保留著作權與授權聲明即可。
