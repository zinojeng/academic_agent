# Academic Agent — 醫學文獻回顧的 Claude Code 工具集

> **外部搜尋 × 全文落地 × 程式化比對 — LLM 只負責改寫。**
>
> LLM 不是知識來源，而是編輯。真相來自 PubMed、OpenEvidence、Consensus、本地 PDF；LLM 的輸出必須能被 `grep` 驗回外部來源，才算數。

本 repo 是給 [Claude Code](https://code.claude.com) 使用的醫學文獻回顧工具集，內含：

- **1 個 skill**（`medical-literature-review`）— 三層外部知識管線 + 第二輪 PDF 深挖的標準流程
- **11 個可重用 subagent 定義** — 寫作管線 7 個 + 敵對稽核管線 4 個，可直接組成 [agent team](https://code.claude.com/docs/en/agent-teams)

## 起源

從一次真實的「T1DM vs LADA 文獻回顧」（25 篇引用、92% 本地全文驗證）萃取出來的方法論。流程在開發過程中實際攔下兩件 LLM 幻覺事故：

1. **DOI 期刊寫錯**：Noble 2024 被 LLM 寫成 *Diabetologia*，實為 *Frontiers in Immunology*
2. **sci-hub 映射錯誤**：DOI 對的 PDF 內容卻是 2005 年葡萄牙文哲學論文（資料污染型幻覺）

## 安裝

### 1. Skill

複製到使用者層級 skills 目錄：

```bash
mkdir -p ~/.claude/skills
cp -r skills/medical-literature-review ~/.claude/skills/
```

之後在 Claude Code 對話中說「做文獻回顧」「整理 paper」「寫 review」即會觸發。

### 2. Subagent definitions

複製到使用者層級 agents 目錄：

```bash
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/
```

### 3. 啟用 Agent Teams（v2.1.32+）

在 `~/.claude/settings.json`：

```json
{
  "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" }
}
```

macOS 建議用 `tmux -CC` 進 iTerm2 取得 split-pane 模式。

## 使用方式

### A. 最簡單：純 skill 模式（單一 session，不開 agent team）

skill 安裝完成後，**直接在 Claude Code 對話中說觸發詞**：

```
幫我做「{topic}」的文獻回顧
```

或

```
整理 {topic} 的 paper，用 medical-literature-review 流程
```

Claude 會自動：
1. 在指定資料夾下開 topic 子目錄
2. 跑第一層搜尋 → 第二層下載 PDF + LlamaParse → ★ 第二輪深挖
3. 寫初稿 → 第三層幻覺校正 → 標 📄 / 📌 交稿

### B. 嚴格模式：啟用 Agent Team（建議大型 review 用）

確認已完成上面「3. 啟用 Agent Teams」設定後。

**啟動 Phase A（寫作）**：

```
建立 agent team 撰寫「{topic}」文獻回顧。
依 medical-literature-review skill 的 Phase A 流程，
spawn 7 個 teammate（outline-architect、literature-scout、
fulltext-fetcher、deep-dive-scout、drafter、counter-advocate、style-editor）。
工作目錄：{topic 資料夾絕對路徑}
```

**草稿完成後啟動 Phase B（敵對稽核）**：

```
spawn 4 個 teammate 做 Phase B 敵對稽核：
citation-verifier、claim-auditor、cross-referencer 並行；
arbitrator 收斂。全部 issue 歸零前不得 cleanup team。
```

**操作 teammate**：
- `Shift+Down` 切換 teammate
- `Enter` 看細節對話
- `Esc` 中斷該 teammate 當前任務
- `Ctrl+T` 切換 task list

### C. 快速試水溫建議

- 先用一個**小 topic**（5–10 篇引用）跑 A 模式驗證流程
- 確認必要 MCP server 都接好（最低需求：PubMed + research_hub + LlamaParse）
- 確認流程通了再對大 topic 啟動 B 模式（agent team 的 token 成本比單 session 高很多）

### D. 觸發詞速查

下列任一句都會喚起 skill：
- 「幫我做 XX 的文獻回顧」
- 「整理 XX 的 paper」
- 「寫一篇 XX 的 review」
- 「用 medical-literature-review 處理 XX」
- 在 `醫學/` 子目錄內整理 topic 時自動套用

## 必要的 MCP servers

本 skill 引用了下列 MCP 工具，使用前請先安裝對應 server：

| MCP server | 用途 |
|---|---|
| `pubmed` | 主要生醫索引（搜尋、metadata、related articles） |
| `google-scholar` / `scholar-gateway` | PubMed 漏網的補捉 |
| `openevidence` | 臨床問答（自帶 citation） |
| `consensus` | 跨論文立場統整 |
| `tavily` | 廣域 web 搜尋（guideline、學會聲明） |
| `research_hub` | 第一首選 PDF 下載（Unpaywall / PMC / OA） |
| [`scihub`](https://github.com/zinojeng/sci-hub) | Playwright bypass DDoS-Guard 的 fallback |
| `llamaparse` | PDF → Markdown（agentic tier） |

## 流程總覽

```
[1] 第一層：外部搜尋與真實性驗證（PubMed / Scholar / OpenEvidence / Consensus）
        ↓
[2] 第二層：全文取得（research_hub → Europe PMC → scihub → LlamaParse）
        ↓
[3] ★ 第二輪深挖：讀完 PDF → 抓內文 references → 重做第一層 + 第二層
        ↓
[4] 第三層：幻覺校正（DOI / metadata / 數字 grep）
        ↓
[5] 交稿：標記 📄（本地全文驗證）/ 📌（僅 abstract）
```

## Agent team 兩階段設計

### Phase A｜Writing Pipeline
`outline-architect` → `literature-scout` ‖ `fulltext-fetcher` → `deep-dive-scout` → `drafter` ⇄ `counter-advocate` → `style-editor`

### Phase B｜Audit Pipeline（並行敵對稽核）
`citation-verifier` ‖ `claim-auditor` ‖ `cross-referencer` → `arbitrator`

詳見 [`skills/medical-literature-review/SKILL.md`](skills/medical-literature-review/SKILL.md)。

## 13 類幻覺清單（稽核時逐項過）

1. Fabricated citation（論文不存在）
2. DOI mismatch（DOI 指向別篇）
3. Author attribution error
4. Journal/year shift
5. Fabricated statistic
6. Claim misattribution
7. Synthesis overreach
8. Quote fabrication
9. Temporal anachronism
10. Confabulated detail（n=133 變 n=1330）
11. Ghost consensus（「多數研究顯示」但只有 1–2 篇）
12. Dead link to self（引 [25] 但列表只到 [24]）
13. **Polluted PDF**（sci-hub 映射錯誤回傳完全不相干的 PDF）

## License

MIT
