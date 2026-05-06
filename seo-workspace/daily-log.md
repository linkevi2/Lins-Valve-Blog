# LINS Valve — Daily SEO Work Log

> 每天記錄工作內容、學習心得、反省與改進計劃。
> Claude 每次開啟新對話時，先讀這份文件回顧過往經驗。

---

## Day 1 — 2026/03/22

### 今天完成了什麼
- ✅ 完成第 1 篇文章：Industrial Ball Valve Guide: Types, Selection & Applications
- ✅ 建立網站 SEO 文章框架（HTML 模板、header/footer 整合）
- ✅ 更新 information.html 文章列表頁
- ✅ 刪除舊的假文章，替換為真實 SEO 內容
- ✅ 建立 CLAUDE.md 工作流程
- ✅ 建立 seo-workspace/ 工作目錄

### 使用的關鍵字
- 主要：industrial ball valve, ball valve types, ball valve selection guide
- 次要：ball valve vs gate valve, floating vs trunnion, full port vs reduced port
- 長尾：stainless steel ball valve, pneumatic ball valve, electric ball valve

### 學到了什麼
- GEO 優化重點：前 200 字要直接回答問題，AI 搜尋引擎優先抓取開頭
- 比較表格是 AI 引用的「磁鐵」— 每篇文章至少放一個
- FAQ Schema.org 可以觸發 Google 的「People Also Ask」精選摘要
- H2 用問句格式比陳述格式更容易被 AI 搜尋匹配

### 反省 & 改進
- 第一篇文章沒有產品圖片（用了預設的球閥產品圖），未來文章如果有更相關的圖片會更好
- 可以增加更多內部連結（連到產品頁面的具體產品）
- 下一篇可以嘗試加入更多 LINS Valve 的具體案例和數據

### 明天計劃
- 寫第 2 篇：2-Piece vs 3-Piece Ball Valve
- 研究競爭對手同主題文章，找出他們沒有覆蓋的角度

---

## Day 2 — 2026/03/22

### 今天完成了什麼
- ✅ 完成第 2 篇文章：2-Piece vs 3-Piece Ball Valve: Design Differences & When to Use Each
- ✅ 加入 LINS Valve 產品圖片（2PC 和 3PC 球閥）— Day 1 反省改進
- ✅ 增加內部連結（連到第 1 篇文章 + 產品頁 + ODM 頁）— Day 1 反省改進
- ✅ 增加 "Related Articles" 區塊，建立文章間的連結網路
- ✅ 加入 LINS Valve 具體產品 tip（帶產品連結的建議框）— Day 1 反省改進
- ✅ 更新 information.html（新文章排在最上面）

### 使用的關鍵字
- 主要：2-piece vs 3-piece ball valve, 2PC ball valve, 3PC ball valve
- 次要：ball valve construction, ball valve maintenance, in-line maintenance
- 長尾：SS316 2-piece ball valve, 3-piece ball valve data center cooling, ball valve repairability
- 新增覆蓋：1-piece ball valve（附帶比較）

### 學到了什麼
- 2PC vs 3PC 是 LINS Valve 的核心產品差異化，這篇文章能直接帶動產品頁流量
- 競爭對手（Dombor、Gemini、Tameson）的同主題文章缺少「數據中心液冷」的應用場景 — 這是我們的獨特角度
- 「dead leg」是 3PC 球閥的一個技術細節（競爭對手很少提到），加入這個增加了技術深度
- Thread galling 是 2PC 球閥不可維修的關鍵原因 — 這個具體解釋比「不可維修」更有說服力

### 反省 & 改進（比 Day 1 進步了什麼）
- ✅ 加了產品圖片（Day 1 沒有）
- ✅ 加了 3 個內部連結（Day 1 只有 CTA）
- ✅ 加了 LINS Valve 具體產品建議框（Day 1 沒有品牌露出）
- ✅ 加了 "Related Articles" 區塊
- 可以再改進：下一篇可以加入更多外部數據/統計來增加 GEO 引用機會
- 可以再改進：考慮在第 1 篇文章反向加入連結到第 2 篇（雙向連結）

### 明天計劃
- 寫第 3 篇：Full Port vs Reduced Port Ball Valve
- 在第 1 篇文章中加入連到第 2 篇的內部連結（雙向連結）

---

## Day 19 — 2026/04/09

### 今天完成了什麼
- ✅ **發佈第 6 篇文章：Ball Valve Requirements for Data Center Liquid Cooling Systems**（LINS Valve 首篇直接打液冷戰略賽道的文章）
- ✅ 文章加入 information.html 新聞列表最上方
- ✅ 更新 keyword-tracker.md：`ball valve data center liquid cooling` + `ball valve CDU system` 標記為 ✅
- ✅ 解決流程問題：發現 subagent 重複造輪子（寫了一份較差的 33KB 版本），識別出 Mar 29 既有的 75KB 完整版本才是正解
- ✅ 本地 preview server 啟動（localhost:8080）

### 使用的關鍵字
- 主要：ball valve data center liquid cooling, ball valve CDU system
- 次要：SS316 ball valve liquid cooling, valve for data center cooling
- 長尾：stainless steel ball valve liquid cooling loop, CDU valve placement

### 學到了什麼
- **Dashboard daily board 的真正價值**：如果文章草稿沒有被列入今日待辦，Kevin 就會忘記它存在 — Mar 29 寫好的草稿放了 11 天沒人批准，直到 2026-04-09 daily-board 把它列為 t1 才被發現
- **Subagent 重複工作問題**：未來叫 subagent 寫文章前，必須強制它先用 Glob 檢查 `xyz008_new website 2.0/pages/` 是否已有同名檔案，避免浪費 token
- **seo-workspace 位置容易混淆**：seo-workspace 在 `xyz008_new website 2.0/`，不在 `AI Agents/`。Agent prompt 必須顯式寫絕對路徑

### 反省 & 改進
- publish 流程需要自動化檢查：「目標 pages/ 是否已有同名檔案」→ 若有，強制 diff 後決定
- daily-board prompt 應該掃描 `xyz008_new website 2.0/pages/` 找未發佈的草稿（比對 information.html），自動列為待審核項目

### 明天計劃
- 觀察液冷文章的初期 Google indexing 狀況
- 考慮寫 Option B（Ball vs Butterfly vs Globe for CDU）作為 follow-up content cluster
- 檢查既有 5 篇文章是否需要加上反向連結到新的液冷文章

---

## Day 20 — 2026/04/24

### 今天完成了什麼
- ✅ 完成第 7 篇文章：Flanged vs Threaded Ball Valve: Connection Type Selection Guide
- ✅ 建立獨立 SVG 封面圖（深色工業風格，法蘭 vs 螺紋截面示意）
- ✅ 文章內含 2 個原創 SVG 圖表（連接方式截面圖 + TCO 比較圖）
- ✅ 加入 information.html 新聞列表最上方
- ✅ 更新 content-calendar.md 和 keyword-tracker.md
- ✅ 建立 SEO 文章自動流程 hook（每次對話自動執行研究→提案→寫作流程）

### 使用的關鍵字
- 主要：flanged vs threaded ball valve, ball valve connection types
- 次要：NPT ball valve, flanged ball valve ANSI, ball valve end connection
- 長尾：flanged ball valve data center cooling, threaded ball valve size limit, NPT vs BSP ball valve

### 學到了什麼
- 昨天的競爭對手分析結果：SERP 被中國製造商佔領，最強文章（NSW Valve）也只有 ~1,300 字，沒有 FAQ Schema、P-T 表或 Cv 數據 — 這是一個容易拿下的關鍵字
- 2" (DN50) 是螺紋轉法蘭的業界標準分界點 — 這個具體數字是 AI 搜尋引擎最容易引用的
- NPT vs BSP 螺紋標準的比較是競爭對手幾乎沒有覆蓋的角度
- TCO（全生命週期成本）分析是 B2B 採購決策的關鍵 — 加入視覺化 SVG 圖表效果更好

### 反省 & 改進
- ✅ 新 SOP 流程有效：先檢查既有內容 → 研究關鍵字 → 再寫文章，避免了重複工作
- 封面圖改用 SVG 風格（非實體照片），符合用戶偏好
- 下一篇可以考慮 Ball Valve vs Butterfly Valve（Tier 2 高搜尋量）或 Ball Valve vs Gate Valve 的修復版已經做了

### 明天計劃
- 寫第 8 篇：Ball Valve vs Butterfly Valve（content-calendar #8）
- 考慮是否回頭給既有 5 篇文章加上指向 flanged-vs-threaded 的反向連結

---

## 模板（每天複製使用）

<!--
## Day X — 2026/MM/DD

### 今天完成了什麼
-

### 使用的關鍵字
- 主要：
- 次要：
- 長尾：

### 學到了什麼
-

### 反省 & 改進
-

### 明天計劃
-
-->
