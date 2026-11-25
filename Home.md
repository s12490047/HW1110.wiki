# Global Game Success Analysis Wiki

年度最佳 ≠ 市場第一？全球遊戲獎項、玩家表現與市場成功分析。

研究期間 **2021–2025** ｜ 資料擷取日 **2026-11-25** ｜ 18 款案例 ｜ 22 個來源 ｜ 133 條資料邊

這是知識庫本體：從研究設計、來源 Ingest、案例知識庫、資料分析、知識圖譜，
到 HTML 規格、Loop／Graph 執行紀錄與反思。內容與 `wiki/*.md` 同步。

## 交付物

| 頁面 | 原始檔 | 內容 |
|---|---|---|
| [D1 研究計畫](D1-Research-Blueprint) | `00-research-blueprint.md` | 研究緣起、核心問題、四個成功維度、取樣與 rubric 的設計理由。 |
| [D2 來源 Ingest](D2-Ingest-Report) | `01-ingest-report.md` | 22 個來源的 Source ID、URL、發布日、擷取日與限制。 |
| [D3 遊戲知識庫](D3-Knowledge-Base) | `02-knowledge-base.md` | 31 欄位 schema、18 款案例、缺值一律 N/A 的規則。 |
| [D4 資料分析](D4-Data-Analysis) | `03-data-analysis.md` | Award Index 偏態、Tier 錯位、類型平均與缺值結構。 |
| [D5 知識圖譜](D5-Knowledge-Graph) | `04-knowledge-graph.md` | 72 節點／145 邊的索引圖，六種實體與邊的語意。 |
| [D6 HTML 規劃](D6-HTML-Spec) | `05-html-spec.md` | 為何先 Wiki 後 HTML、12 章結構、build 流程。 |
| [Loop／Graph 紀錄](Loop-and-Graph) | `06-loop-graph.md` | 九節點循環、重複步驟、檢查點與實際修正紀錄。 |
| [反思](Reflection) | `07-reflection.md` | 最常出錯的節點、檢查如何前移、workflow 是否修改。 |

## 結構化資料

- [`data/games.json`](https://github.com/s12490047/HW1110/blob/main/data/games.json) — 18 款案例 × 31 欄位：獎項拆解、Award Index、Tier、銷量／CCU、商業模式。
- [`data/sources.json`](https://github.com/s12490047/HW1110/blob/main/data/sources.json) — 22 張來源卡：Source ID、URL、發布日、擷取日、type、status 與限制。
- [`data/awards.json`](https://github.com/s12490047/HW1110/blob/main/data/awards.json) — TGA 2021–2025 五屆典禮的獎項名單與入圍。
- [`data/edges.json`](https://github.com/s12490047/HW1110/blob/main/data/edges.json) — 133 條資料邊（build 產生）：遊戲 ↔ 類型、平台、獎項、來源。

## 兩個出口

- **教學簡報（GitHub Pages）**：[https://s12490047.github.io/HW1110](https://s12490047.github.io/HW1110) — 單一 HTML、可離線、12 章互動。
- **Wiki 目錄頁（Pages）**：[https://s12490047.github.io/HW1110/wiki/](https://s12490047.github.io/HW1110/wiki/) — 卡片式入口。
- **原始碼**：[github.com/s12490047/HW1110](https://github.com/s12490047/HW1110)

## 資料流

```
取得資料 → 來源卡／claim → 正規化 → schema 檢查 → data/*.json → tools/build.py → index.html
```

Wiki 是可驗證的知識層，簡報是它的投影。畫面上不出現資料檔裡沒有的數字；
缺失值在資料層就是 `null`，畫面顯示 N/A。
