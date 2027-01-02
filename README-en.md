# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Deterministic, byte-level claim verification against source text — checking verbatim spans, numbers, labelled values, polarity, and hedging.**

- **Compatibility**: DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (adapted for `0.4.1-alpha.1` PTC default mode) · Node.js `^24.22.3 || >=26.13.1` · OS: Windows / macOS / Linux · License: Apache-2.0

![dsh-claim-verify real tool-result card in DeepSeek Harness Web UI](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## Overview

`dsh-claim-verify` checks whether a cited source passage actually supports a written claim without relying on probabilistic LLM guessing. Every verdict is deterministic and recomputable from the source text alone.

Paraphrases without matching verbatim spans or literals are reported as `insufficient` rather than `supported`; contradictory numbers, labelled statistics, negation polarity, or causal overstatements return `disproven` or `contradicted` with exact spans.

## Quick Start

Install into your DeepSeek Harness profile:

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

Use `claim_check` to verify a claim against a source excerpt, `claim_bind` to link existing `dsh-doc-anchor` or `dsh-cite-verify` REP evidence, and `claim_report` to export Markdown and SARIF 2.1.0 diagnostics.

## Core Capabilities

- **Verbatim Span Check**: Verifies that every quoted span in the claim appears verbatim in the source after whitespace and Unicode normalization.
- **Numeric Literal Check**: Confirms that every number in the claim appears in the source with formatting tolerance (e.g., `2.50` matches `2.5`).
- **Labelled-Value Contradiction Detection**: Flags mismatched labelled quantities (such as `d = 0.80` vs. `d = 0.45`) as `disproven` with both values shown.
- **Negation Polarity Check**: Flags affirmative claims extracted from negated source sentences (e.g., `"not significant"`) as `contradicted`.
- **Hedging & Causal Strength Check**: Flags associational or hedged findings (`"may be associated"`, `"preliminary"`) restated as causal proof (`"proves"`, `"demonstrates"`) as `contradicted`.

## How It Works

![dsh-claim-verify deterministic verification flow](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check` runs five deterministic checks (verbatim spans, numbers, labelled values, polarity, and hedging strength) on the claim and source text.
2. `claim_bind` links check results to REP v1 evidence IDs produced by `dsh-doc-anchor` or `dsh-cite-verify` when `dsh-research-core` is mounted.
3. `claim_report` renders checked claims as a Markdown summary table and a SARIF 2.1.0 report.

## Commands, Tools & UI

| Tool | Purpose |
| :--- | :--- |
| `claim_check` | Deterministically checks verbatim spans, numbers, labelled values, negation polarity, and hedging strength |
| `claim_bind` | Binds claim verification results to existing `doc_anchor` or `cite_verify` REP v1 evidence items |
| `claim_report` | Exports structured Markdown and SARIF 2.1.0 claim-verification reports |

## Configuration

Tool parameter schemas, normalization thresholds, and REP integration options are documented in [docs/configuration.md](docs/configuration.md).

## Security Boundaries, Permissions & Known Limitations

- **Offline & deterministic**: Runs purely locally with zero network requests and zero LLM calls.
- **Strict evidence bar**: Semantic paraphrases without matching verbatim spans or literals are intentionally reported as `insufficient`, never upgraded to `supported`.
- **Scope**: Verifies fidelity between a claim and its provided source passage; it does not evaluate whether the source itself is scientifically valid.

## Compatibility

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (adapted for `0.4.1-alpha.1` PTC default mode) · Node.js `^24.22.3 || >=26.13.1` · OS: Windows / macOS / Linux · License: Apache-2.0.

## Extensions & Advanced Usage

- **End-to-end evidence chain**: Combine `dsh-doc-anchor` (anchored spans), `dsh-cite-verify` (bibliographic verification), and `claim_bind` + `claim_report` to produce an auditable SARIF gate for manuscript review.

## FAQ

- **Why did a reasonable summary return `insufficient`?** `claim_check` is intentionally deterministic and byte-level; paraphrases lacking verbatim spans or exact values are flagged `insufficient` for human review.
- **Can `claim_check` run without `dsh-research-core`?** Yes. `claim_check` works standalone; mounting `dsh-research-core` enables REP v1 evidence binding and sealing.

## Ecosystem & Interoperability

`dsh-claim-verify` is included in `dsh-research-pack` and integrates natively with `dsh-doc-anchor`, `dsh-cite-verify`, and `dsh-research-core`. See [docs/family.md](docs/family.md) for all plugins.

## Development & License

```bash
pnpm install
pnpm test
pnpm build
```

Licensed under the [Apache-2.0 License](LICENSE). Community plugin, not affiliated with DeepSeek.
