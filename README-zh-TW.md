# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**逐位元組、確定性核對來源原文是否支撐論點：檢查逐字片段、數字字面量、帶標籤數值、否定極性與限定強度。**

- **相容性**：DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（已適配 `0.4.1-alpha.1` PTC 預設模式）· Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0

![dsh-claim-verify 工具卡片](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## 概覽

`dsh-claim-verify` 不依賴機率式 LLM 推測，直接以確定性規則檢查引用原文是否支撐論文論點，每項判定皆可由原文完全重算。

缺乏逐字依據的轉述一律標記為 `insufficient`；若數字、帶標籤統計量、否定極性或因果強度與原文衝突，則附精確片段回報 `disproven` 或 `contradicted`。

## 快速開始

安裝至 DeepSeek Harness 設定檔：

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

使用 `claim_check` 核對論點與來源摘錄，以 `claim_bind` 綁定 `dsh-doc-anchor` 或 `dsh-cite-verify` 產生的 REP 證據，並以 `claim_report` 匯出 Markdown 與 SARIF 2.1.0 報告。

## 核心能力

- **逐字片段核對**：正規化空白與 Unicode 後，檢查論點中所有引號片段是否逐字出現於原文。
- **數字字面量核對**：確認論點中的每個數字皆出現於原文，並容許格式差異（如 `2.50` 匹配 `2.5`）。
- **帶標籤數值衝突偵測**：辨識帶標籤量值不一致（如 `d = 0.80` 對比 `d = 0.45`），標記為 `disproven` 並並列雙方數值。
- **否定極性檢查**：偵測從原文否定句（如 `"not significant"`）擷取的肯定論點，標記為 `contradicted`。
- **限定語氣與因果強度檢查**：偵測將關聯或保留性表述（`"may be associated"`、`"preliminary"`）誇大為因果證明（`"proves"`、`"demonstrates"`）並標記為 `contradicted`。

## 工作原理

![dsh-claim-verify 確定性核驗流程圖](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check` 針對論點與原文執行五項確定性核對（逐字片段、數字、帶標籤數值、否定極性、限定強度）。
2. `claim_bind` 在掛載 `dsh-research-core` 時將結果綁定至 `dsh-doc-anchor` 或 `dsh-cite-verify` 的 REP v1 證據 ID。
3. `claim_report` 將所有核對結果彙整為 Markdown 表格與 SARIF 2.1.0 報告。

## 命令、工具與介面

| 工具 | 用途 |
| :--- | :--- |
| `claim_check` | 確定性檢查逐字片段、數字、帶標籤數值、否定極性與限定強度 |
| `claim_bind` | 將論點核對結果綁定至既有 `doc_anchor` 或 `cite_verify` 的 REP v1 證據 |
| `claim_report` | 匯出結構化 Markdown 與 SARIF 2.1.0 論點核對報告 |

## 設定

工具參數結構、正規化門檻與 REP 整合選項詳見 [docs/configuration.md](docs/configuration.md)。

## 安全邊界、權限與已知限制

- **純離線確定性**：完全在本機運算，零網路請求、零 LLM 呼叫。
- **嚴格證據門檻**：不含逐字片段或確切數值的語意轉述一律標記為 `insufficient`，不升級為 `supported`。
- **核對範圍**：僅檢驗論點與所附原文之一致性，不評斷原文研究本身的科學正確性。

## 相容性

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（已適配 `0.4.1-alpha.1` PTC 預設模式）· Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0。

## 擴充與進階用法

- **端對端證據鏈**：搭配 `dsh-doc-anchor`（定位原文錨點）、`dsh-cite-verify`（核對書目）與 `claim_bind` + `claim_report`，產出可稽核的 SARIF 審稿門禁。

## 常見問題

- **為何合理的摘要仍回傳 `insufficient`？** `claim_check` 採逐位元組確定性設計，缺乏逐字片段或精確數值的轉述交由人工複核。
- **未安裝 `dsh-research-core` 能否使用 `claim_check`？** 可以；獨立運作即可核對，掛載 `dsh-research-core` 後支援 REP v1 綁定與封存。

## 生態與互通

收錄於 `dsh-research-pack`，原生整合 `dsh-doc-anchor`、`dsh-cite-verify` 與 `dsh-research-core`。完整家族見 [docs/family.md](docs/family.md)。

## 開發與授權

```bash
pnpm install
pnpm test
pnpm build
```

採用 [Apache-2.0 授權條款](LICENSE)。社群外掛，與 DeepSeek 無官方隸屬關係。
