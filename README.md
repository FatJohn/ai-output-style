# ai-output-style

保留自用的 AI output style。目前只有 Claude Code；其他工具日後各開子目錄（`codex/` 等），Claude 的維持在 top level，與 `agents-guideline` 的慣例一致。

| 檔案 | 用途 |
|------|------|
| `output-styles/engineer.md` | 平常寫程式用。結論先講、證據分級、細節等問。 |

## 安裝（macOS）

目錄 symlink，之後新增 style 檔不用重裝：

```sh
ln -s ~/Projects/FatJohn/ai-output-style/output-styles ~/.claude/output-styles
```

選用：`/config` → **Output style** → `Engineer`。選擇會寫進當前專案的 `.claude/settings.local.json`；要全域生效就自己在 `~/.claude/settings.json` 加 `"outputStyle": "Engineer"`。

`/output-style` 指令已於 v2.1.91 移除，只能走 `/config` 或直接改 settings。output style 是 system prompt 的一部分，Claude Code 只在 session 開場讀一次，改完要 `/clear` 或開新 session 才生效。

## 寫這些檔的時候記得

- **body 越短越有效**。output style 會被 append 到 system prompt 尾端，並在對話中反覆觸發 adherence reminder；行數一多，注意力就被均攤，最重要的那兩三條反而被稀釋。
- **只放「輸出長什麼樣」**。專案慣例、程式碼庫脈絡屬於 CLAUDE.md；可重用流程屬於 skill。長規格（例如 ASD-STE100 全套 53 條 writing rules ＋ 約 900 字 approved dictionary）一律不進 output style，要用就做成 skill 按需載入。
- **`keep-coding-instructions: true` 不能省**。省掉等於丟掉 Claude Code 內建的軟體工程指令（如何界定改動範圍、怎麼驗證），這裡要改的只是講話方式。
- **只作用於主對話**。subagent 跑自己的 system prompt，不吃這份 style（fork 例外，它繼承 parent 的完整 system prompt）；subagent 的回報格式要寫在 agent 定義或派工 prompt 裡。

事實來源：<https://code.claude.com/docs/en/output-styles>（2026-08-12 核對，Claude Code 2.1.228）。
