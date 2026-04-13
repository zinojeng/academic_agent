---
name: medical-literature-review
description: 撰寫醫學文獻回顧（literature review）時使用。執行「三層外部知識管線 + 第二輪 PDF 深挖」流程：外部搜尋 → 全文落地 → 程式化比對，並在第一輪 PDF 閱讀完後追加第二輪參考文獻搜尋與下載。LLM 僅做改寫，所有事實必須能被 grep 驗回外部來源。觸發詞：「文獻回顧」「literature review」「整理 paper」「寫 review article」「醫學寫作」「PubMed/OpenEvidence/Consensus 整合」。
version: 1.0.0
---

# 醫學文獻回顧：三層外部知識管線 + 第二輪深挖

## 核心原則：**不信任 LLM 的內部知識**

LLM 對醫學細節（作者、期刊、年份、DOI、數字、樣本數）會產生**看似合理但錯誤的輸出**——這就是幻覺。臨床寫作一旦幻覺，代價是決策失誤。本流程從頭到尾守一條硬規則：

> **LLM 只做組織、改寫、語氣處理；所有事實性內容必須有外部來源可追溯，且能被 `grep` 驗回本地全文。**

LLM 不是知識來源，而是編輯。真相來自 PubMed、OpenEvidence、Consensus、本地 PDF。

---

## 流程總覽

```
[1] 第一層：外部搜尋與真實性驗證
        ↓
[2] 第二層：全文取得（PDF → Markdown）
        ↓
[3] ★ 第二輪深挖：讀完 PDF → 抓內文 references → 重做第一層 + 第二層
        ↓
[4] 第三層：幻覺校正（DOI / metadata / 數字 grep）
        ↓
[5] 交稿：標記 📄（本地全文驗證）/ 📌（僅 abstract）
```

---

## 第一層｜來源搜尋與真實性驗證（不下載全文，先篩）

| 工具（MCP） | 角色 |
|---|---|
| **mcp__claude_ai_PubMed__** | 最權威生醫索引；確認論文真實存在、作者/期刊/年份正確；用 `search_articles`、`get_article_metadata`、`find_related_articles`、`lookup_article_by_citation` |
| **mcp__google-scholar__** / **mcp__claude_ai_Scholar_Gateway__semanticSearch** | 補捉 PubMed 未收錄、抓引用圖譜 |
| **mcp__openevidence__oe_ask** | 臨床問答專家系統，回傳必附 citation；快速建立觀點地圖 |
| **mcp__claude_ai_Consensus__** | 跨論文立場統整（贊成/反對某結論的研究比例） |
| **mcp__tavily__tavily_search / tavily_research** | 廣域 web 搜尋（guideline、學會聲明） |

**這層輸出**：一份「值得納入引用」的論文清單（含 PMID / DOI）。LLM 之後只能在這份清單內作文，不得自創引用。

---

## 第二層｜全文取得（拿到 PDF → 轉 Markdown → 本地可 Grep）

| 管道 | 適用情境 |
|---|---|
| **mcp__research_hub__download_paper / download_papers_batch** | Unpaywall / PMC / 期刊 OA 官網（首選） |
| **Europe PMC 直連** `https://europepmc.org/articles/PMC{id}?pdf=render` | research_hub 失敗但有 PMC ID |
| **mcp__scihub__find_pdf / download_pdf**（Playwright bypass DDoS-Guard） | 前兩者都失敗時的合法灰色地帶 fallback |
| **使用者手動上傳** | 機構訂閱才拿得到的付費牆 |

拿到 PDF 後用 **mcp__llamaparse__parse_pdf_to_markdown**（agentic tier）轉成 Markdown，存到 `原始PDF/*.md`。此時本地有「可程式全文檢索」的底本。

**驗收**：每個下載的 PDF 必須打開檢查內容語言 / 標題 / 作者是否與 metadata 一致（防 sci-hub 映射錯誤導致的資料污染型幻覺）。

---

## ★ 第二輪深挖（這是新增的關鍵步驟）

> **第一輪只是入門票。第一批 PDF 內文的 References 才是真正的核心文獻來源。**

讀完第一輪 PDF 後執行：

### Step 1：從本地 MD 抽 references
- 用 Grep 搜尋每篇 MD 的 References / Bibliography 段落
- 對每篇 PDF 內容做摘要時，請 LLM **明確列出該文最關鍵的 5–10 個 cited references**（含 DOI / PMID / 作者年份）
- 特別關注：
  - 被多篇 review 共同引用的 seminal paper
  - 第一輪論文用來支撐核心論斷的 primary study
  - 內文出現 "landmark trial"、"first to show"、"largest cohort" 等字眼附近的引用

### Step 2：把這些 references 餵回第一層
- 對每筆候選 reference 跑 `mcp__claude_ai_PubMed__lookup_article_by_citation` 或 `get_article_metadata` 驗證真實性
- 若是被高頻共引（≥2 篇第一輪論文都引到），直接列為「必拿全文」

### Step 3：跑第二層全文下載
- 對「必拿全文」清單重跑 research_hub → Europe PMC → scihub 三段 fallback
- LlamaParse 轉 MD，加入本地語料庫

### Step 4：可選的第三輪
- 若第二輪論文又出現新的 seminal references 且該文本身極關鍵 → 再做一輪
- 多數 topic 兩輪就足夠（第三輪以後通常邊際效益遞減）

**輸出**：本地 `原始PDF/` 內含第一輪 + 第二輪（必要時第三輪）的全文 MD。

---

## 第三層｜幻覺校正（逐一比對，寧缺勿濫）

寫作階段 LLM 只能引用第二層已落地的本地 MD。交稿後做三路稽核：

1. **DOI 存活檢查**：每個 DOI 用 `https://doi.org/{doi}` resolve，404 標記移除
2. **內容匹配檢查**：論文 metadata（title / 作者 / 期刊 / 年份）必須與 DOI resolve 結果一致
3. **數字 / 論斷 Grep**：文中所有百分比、樣本數、OR/HR 值、引號內字串，必須能在對應的本地 MD 中 Grep 到——Grep 不到就降級為「待確認」或移除

---

## 幻覺類型清單（稽核時逐項檢查）

| # | 類型 | 範例 | 線索 |
|---|---|---|---|
| 1 | Fabricated citation | 論文根本不存在 | DOI 404、PubMed 查無 |
| 2 | DOI mismatch | DOI 可解析但指向別篇 | DOI 的 title/journal ≠ 文中所寫 |
| 3 | Author attribution error | 對的論文、錯的作者 | Crossref metadata 比對 |
| 4 | Journal/year shift | 期刊或年份誤植 | metadata 比對 |
| 5 | Fabricated statistic | 「GADA 陽性 87%」原文寫 78% | 本地 MD 全文 Grep 不到 |
| 6 | Claim misattribution | 引 [3] 但論點實際出自 [7] | 原文未出現該論斷 |
| 7 | Synthesis overreach | 「A 證明 X，故 Y」—A 只證到 X 前提 | 邏輯鏈審查 |
| 8 | Quote fabrication | 把改寫硬放引號 | 引號內字串 Grep 不到 |
| 9 | Temporal anachronism | 引 2026 年寫 2024 年事件 | 時序不合 |
| 10 | Confabulated detail | RCT 變 cohort、n 從 133 變 1330 | 對照原文 Methods |
| 11 | Ghost consensus | 「多數研究顯示…」但只有 1–2 篇 | 要求回溯來源 |
| 12 | Dead link to self | 引 [25] 但參考列表只到 [24] | range check |
| 13 | **Polluted PDF**（新增） | sci-hub 映射錯誤回傳完全不相干的 PDF | 開檔檢查內容語言 / 標題 |

---

## 真實案例（前車之鑑）

### 案例 1：DOI 期刊寫錯（T1DM vs LADA, 2026-04）
LLM 初稿引用 Noble 2024 為 *Diabetologia* DOI——404。實為 *Frontiers in Immunology*。**期刊完全寫錯**，靠 DOI 存活檢查攔下。

### 案例 2：sci-hub 映射錯誤（資料污染）
sci-hub 根據 DOI `10.1016/j.dsx.2021.102197` 回傳的 PDF 內容竟是 2005 年葡萄牙文哲學論文。**檔名對、內容錯**。若不打開驗證，LlamaParse 會把它轉成「看似正常」的 MD，再被 LLM 當成研究結論引用——典型的「資料污染型幻覺」。

---

## 標準輸出格式（Notion / Markdown 共用）

每個引用後加符號：
- 📄 = **本地全文驗證**（第二層 / 第二輪都拿到 PDF + Grep 通過）
- 📌 = **僅 abstract / metadata**（付費牆未過，禁止對其內容做任何具體斷言）

每個 topic 資料夾結構建議：
```
{topic}/
├── {topic}.md                  # 主文
├── 撰寫方法論.md                # 本流程的當次套用紀錄
├── MISSING_FULLTEXT.md         # 標記未拿到全文的 DOI 與原因
└── 原始PDF/
    ├── {author}_{year}.pdf
    └── {author}_{year}.md      # LlamaParse 轉檔
```

---

## 可重用資產

- **scihub-mcp**（<https://github.com/zinojeng/sci-hub>）：Playwright headless Chromium 繞 DDoS-Guard
- **llamaparse-mcp/auto_convert.py**：掃 `WATCH_DIRS` 中尚未轉檔的 PDF，先 call scihub 補缺，再 LlamaParse 轉 MD
- **MISSING_FULLTEXT.md 協定**：每個專案 `原始PDF/` 旁放一份，auto_convert.py 自動讀取表格中的 DOI

---

## Agent Team 擴展（v2.1.32+，嚴格稽核時啟用）

> 文獻回顧本質上是「研究 + 並行敵對審查」——這正是 agent team 的核心優勢場景（見官方 docs/agent-teams：research and review、competing hypotheses）。

### 啟用前置

在 `~/.claude/settings.json` 加入：
```json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
```
需 Claude Code v2.1.32+。建議 macOS 用 `tmux -CC` 進 iTerm2 取得 split panes。

### 為什麼用 agent team 而不是 subagent？
- **Subagent**：單向 spawn → 回報，無法互相辯論
- **Agent team**：每個 teammate 獨立 context，**互相發訊息 + 共享 task list**，可跑「敵對稽核」（adversarial peer review）——這正是攔下幻覺需要的結構

### 兩階段團隊設計

#### Phase A｜Writing Pipeline（多半串行，少量並行）

| 角色 | 任務 | 模型建議 |
|---|---|---|
| **outline-architect** | 讀使用者指令 + 已有 PDF 摘要，產出章節 outline 與每章「必須回答的問題」 | sonnet |
| **literature-scout** | 跑第一層四件套（PubMed / Scholar / OpenEvidence / Consensus），產出引用清單 + 為每筆找 PMID/DOI | sonnet |
| **fulltext-fetcher** | 跑第二層三段 fallback（research_hub → Europe PMC → scihub）+ LlamaParse 轉 MD；**並打開 PDF 肉眼驗證內容**（防案例 2） | sonnet |
| **deep-dive-scout** | ★ 第二輪：從第一輪本地 MD 抽 references → 高頻共引者重跑 scout + fetcher | sonnet |
| **drafter** | 只引用本地 MD，寫初稿；每個論斷後加 `[本地MD檔名]` 註記供後續 Grep | opus |
| **counter-advocate** | 對 drafter 的每個論斷找反例文獻；存在反證者標 ⚠️ 並要求 drafter 改寫 | opus |
| **style-editor** | 統一語氣、收斂冗詞、確認 📄/📌 標記 | sonnet |

Lead 的 spawn 順序：架構師先單獨跑 → scout + fetcher 並行 → drafter 等兩者完成 → counter-advocate 與 drafter 通訊辯論 → style-editor 收尾。

#### Phase B｜Audit Pipeline（**完全並行的敵對稽核**）

> 仿 docs 的 "competing hypotheses" 模式：三個稽核員分別從不同維度攻擊草稿，arbitrator 收斂結論。

| 角色 | 任務 | 通過標準 |
|---|---|---|
| **citation-verifier** | 對每個 DOI 做 `https://doi.org/{doi}` resolve；用 PubMed `lookup_article_by_citation` 比對 metadata | DOI 200 + title/作者/期刊/年份全對 |
| **claim-auditor** | 文中每個百分比、樣本數、OR/HR、引號字串，到對應本地 MD 跑 Grep | Grep 命中率 100%；未命中者列出供 drafter 處理 |
| **cross-referencer** | 對「[5] 顯示…」這類句子，驗證參考列表 [5] 真的支撐該論斷；檢查序號 range、ghost consensus、claim misattribution | 12 類幻覺逐項過 |
| **arbitrator** | 收三人報告，分級為「必修 / 待議 / 通過」；對「必修」逐條呼叫 drafter 修改並回跑稽核 | 全部歸零 |

三個稽核員 spawn 時用 broadcast 一次發任務，獨立跑、互相挑戰彼此漏看的點，arbitrator 收斂後 lead 才能交稿。

### Lead 的 spawn 樣板（可直接複製）

**啟動 Phase A**：
```
建立 agent team 撰寫「{topic}」文獻回顧。共 7 個 teammate：
outline-architect、literature-scout、fulltext-fetcher、deep-dive-scout、drafter、counter-advocate、style-editor
（皆使用對應的 subagent 定義）。流程依 SKILL.md Phase A 順序。
所有 teammate 都必須遵守 medical-literature-review skill 的硬規則：
LLM 只做改寫，事實必須能 grep 驗回 原始PDF/*.md。
工作目錄：{topic 資料夾絕對路徑}
```

**啟動 Phase B（草稿完成後）**：
```
草稿在 {topic}.md。spawn 4 個 teammate 做敵對稽核：
citation-verifier、claim-auditor、cross-referencer 並行；arbitrator 收斂。
require plan approval：arbitrator 在分級「必修」時必須先提交修正計畫給我審。
全部 issue 歸零前不得 cleanup team。
```

### Hooks 強化（可選）

設 `TaskCompleted` hook：當 drafter 把任務標 completed 前，自動跑 grep 腳本檢查所有 `[本地MD檔名]` 註記是否確實存在；不存在則 exit 2 擋下並回傳訊息。

### 何時不要用 agent team
- 單篇 case report、小範圍更新（token 成本不划算）
- 引用 < 10 篇的短文（單 session + 第三層手動稽核就夠）
- 機構付費牆檔案佔多數時（fetcher 大半會卡，不如先手動上傳完整 PDF 再啟動）

### 對應的 subagent 定義檔位置
本 skill 同時建立了 7 個可重用 subagent 定義在 `~/.claude/agents/`：
`outline-architect.md`、`literature-scout.md`、`fulltext-fetcher.md`、`deep-dive-scout.md`、`drafter.md`、`counter-advocate.md`、`citation-verifier.md`、`claim-auditor.md`、`cross-referencer.md`、`arbitrator.md`、`style-editor.md`。
Lead 用名稱引用即可，不必每次重寫 system prompt。

---

## 三向同步：本地 ↔ Notion ↔ Google Drive

完成主文後，產物要同步到三個目的端，**本地為 source of truth**：

### 目錄結構（鏡像式）
```
本地    Documents/Notion/醫學/{科別}/{topic 父}/{topic}/
Notion  {對應父 page} → 新建 child page「{topic}」
Drive   ~/Library/CloudStorage/GoogleDrive-*/我的雲端硬碟/醫學/{科別}/{topic 父}/{topic}/
```

三端的子結構固定為：
- `{topic}.md` — 主文
- `_citations_round{N}.md` — 各輪引用清單
- `MISSING_FULLTEXT.md` — Polluted PDF / paywall 紀錄
- `原始PDF/` — PDF + LlamaParse / pdftotext 轉的 MD
- `SYNC_LINKS.md` — 三端路徑索引

### 同步步驟
1. **Notion**：
   - `notion-search` 找父 page（例：`Hypothyroidism`、`T1DM`）
   - `notion-create-pages` 以 `parent.page_id` 建 child；content 用主文 markdown
   - 主文超過 API 單次限制 → 先建頁再用 `notion-update-page` 分段 append
2. **Google Drive**（macOS Drive for Desktop 已掛載時）：
   - `mkdir -p` 目標資料夾
   - `cp` 主文 + `_citations_*.md` + `MISSING_FULLTEXT.md` + 整個 `原始PDF/`
   - Drive 客戶端會自動上傳；不必另外呼叫 API
3. **建立 `SYNC_LINKS.md`**：本地與 Drive 各放一份，內含三端路徑與 Notion page URL

### 何時跳過某一端
- Notion 無對應父頁 → 先問使用者要建在哪
- Drive 未掛載 / 無對應帳號 → 改用 `rclone` 或寫 `SYNC_LINKS.md` 等使用者手動上傳

### 文末 footer 慣例
主文最後一行加：
```
*同步位置：本地 `{path}` ↔ Notion `{title}` ↔ Google Drive `{path}`*
```

---

## LlamaParse credit 用盡的 fallback

LlamaParse 是首選（agentic 解析品質佳），但有 credit 上限。若 batch 回 `Error 402: exceeded maximum number of credits`：
- 改用 `pdftotext -layout {file}.pdf {file}.md`（poppler，macOS `brew install poppler`）
- 品質次於 LlamaParse 但對 reference list / 表格仍可用；圖片 caption / 多欄複雜版型會劣化
- **不論用哪個轉換器，都要肉眼驗證 PDF 第一頁標題與 metadata 一致** — 防 Polluted PDF 不分轉換工具

---

## 套用 checklist（每個 topic 開工前過一次）

- [ ] 第一層：PubMed + Scholar + OpenEvidence + Consensus 都跑過，產出引用清單
- [ ] 第二層：清單上的論文嘗試 research_hub → Europe PMC → scihub，全 PDF 經 LlamaParse 轉 MD
- [ ] 開檔肉眼驗證：每個 PDF 的標題 / 語言 / 作者與 metadata 一致（防 Polluted PDF）
- [ ] **第二輪深挖**：每篇本地 MD 的 References 抽出，高頻共引者重跑第一層 + 第二層
- [ ] 寫作：LLM 只引用本地 MD 內的論文與數字；案例的**人口學資訊（年齡、性別、BMI）必須 grep 對齊原文**，不能想當然
- [ ] 第三層稽核：DOI resolve + metadata 比對 + 數字 Grep + 13 類幻覺逐項過
- [ ] 標記 📄 / 📌；未過全文者寫進 `MISSING_FULLTEXT.md`
- [ ] **三向同步**：本地 → Notion → Drive；建 `SYNC_LINKS.md`
- [ ] 在 topic 資料夾留一份 `撰寫方法論.md` 紀錄當次套用結果（成品 % / 攔下的幻覺案例）
