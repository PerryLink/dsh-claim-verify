# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**原文に対して決定論的・バイト単位で主張の根拠を検証します（逐語引用・数値・ラベル付き値・否定極性・ヘッジ強度）。**

- **互換性**: DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（`0.4.1-alpha.1` PTC デフォルトモード対応）· Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0

![dsh-claim-verify ツールカード](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## 概要

`dsh-claim-verify` は LLM の確率的推測に頼らず、引用元テキストが記述された主張を実際に裏付けているかを決定論的に検証します。すべての判定は原文のみから再現可能です。

逐語スパンやリテラル一致のない言い換えは `supported` ではなく `insufficient` として報告され、数値・ラベル付き統計量・否定極性・因果表現の矛盾は正確な該当箇所とともに `disproven` または `contradicted` を返します。

## クイックスタート

DeepSeek Harness プロファイルにインストールします：

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

`claim_check` で主張と原文抜粋を照合し、`claim_bind` で `dsh-doc-anchor` や `dsh-cite-verify` の REP 証跡と紐付け、`claim_report` で Markdown および SARIF 2.1.0 レポートを出力します。

## 主な機能

- **逐語スパン検査**: 空白および Unicode 正規化後に、引用符内の文字列が原文にそのまま存在するか検証します。
- **数値リテラル検査**: 主張内のすべての数値が書式差（例：`2.50` と `2.5`）を許容して原文に存在するか確認します。
- **ラベル付き値の矛盾検出**: `d = 0.80` 対 `d = 0.45` のようなラベル付き数値の不一致を双方の値付きで `disproven` として検出します。
- **否定極性検査**: `"not significant"` などの否定文から肯定主張を抽出した場合に `contradicted` として警告します。
- **ヘッジ・因果強度検査**: `"may be associated"` や `"preliminary"` などの慎重な表現を `"proves"` のように断定した場合に `contradicted` と判定します。

## 動作の仕組み

![dsh-claim-verify 決定論的検証フロー](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check` が 5 つの決定論的チェック（逐語スパン・数値・ラベル値・極性・ヘッジ強度）を実行します。
2. `dsh-research-core` 導入時は `claim_bind` で `dsh-doc-anchor` / `dsh-cite-verify` の REP v1 証跡 ID に紐付けます。
3. `claim_report` が Markdown サマリー表と SARIF 2.1.0 レポートを出力します。

## コマンド・ツール・UI

| ツール | 用途 |
| :--- | :--- |
| `claim_check` | 逐語スパン・数値・ラベル付き値・否定極性・ヘッジ強度を決定論的に検査 |
| `claim_bind` | 検査結果を既存の `doc_anchor` または `cite_verify` の REP v1 証跡へ紐付け |
| `claim_report` | 構造化 Markdown および SARIF 2.1.0 の検証レポートを出力 |

## 設定

ツールパラメータスキーマ、正規化閾値、REP 連携オプションは [docs/configuration.md](docs/configuration.md) を参照してください。

## セキュリティ境界・権限・既知の制限

- **完全オフライン・決定論的**: ネットワーク通信や LLM 呼び出しを一切行わずローカルで完結します。
- **厳格な根拠基準**: 逐語スパンやリテラル一致のない言い換えは意図的に `insufficient` として報告されます。
- **対象範囲**: 主張と提示された原文との忠実度のみを検証し、元論文自体の科学的妥当性は評価しません。

## 互換性

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0`（`0.4.1-alpha.1` PTC デフォルトモード対応）· Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0。

## 拡張と高度な使い方

- **エンドツーエンド証跡チェーン**: `dsh-doc-anchor`（アンカー抽出）・`dsh-cite-verify`（書誌検証）・`claim_bind` + `claim_report` を連携させ、査読向けの監査可能な SARIF ゲートを構築できます。

## よくある質問

- **妥当な要約が `insufficient` になるのはなぜですか？** 機械的に証明できない言い換えを人の確認に回すため、意図的にバイト単位の厳格な判定を採用しています。
- **`dsh-research-core` なしでも `claim_check` は動きますか？** はい。単体で動作し、`dsh-research-core` を併用すると REP v1 の紐付けと封印が有効になります。

## エコシステムと相互運用性

`dsh-research-pack` に含まれ、`dsh-doc-anchor`・`dsh-cite-verify`・`dsh-research-core` とネイティブ連携します。一覧は [docs/family.md](docs/family.md) を参照してください。

## 開発とライセンス

```bash
pnpm install
pnpm test
pnpm build
```

[Apache-2.0 ライセンス](LICENSE)で提供されます。コミュニティプラグインであり DeepSeek 公式ではありません。
