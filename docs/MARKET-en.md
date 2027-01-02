# dsh-claim-verify (Deterministic Claim Verification)

Offline, deterministic, byte-level claim verification against cited source text — checking verbatim quote spans, numeric literals, labelled values, negation polarity, and hedging strength, with **REP v1** and **SARIF 2.1.0** outputs.

![dsh-claim-verify tool card](assets/dsh-claim-verify-tool-card-2026-12-13.png)

## Who It Is For

- **Literature review & manuscript QA**: Catch misquoted numbers (`d = 0.80` vs. `d = 0.45`), flipped negations (`"not significant"`), and overstated causal claims (`"may be associated"` restated as `"proves"`).
- **Auditable evidence pipelines**: Bind checks to `dsh-doc-anchor` and `dsh-cite-verify` REP v1 records and export SARIF 2.1.0 diagnostics.

## Key Tools

- **`claim_check`**: Runs five deterministic checks (verbatim spans, numeric literals, labelled-value contradictions, negation polarity, hedging/causal strength); paraphrases without verbatim spans are honestly flagged `insufficient`.
- **`claim_bind`**: Binds verification results to existing `doc_anchor` or `cite_verify` REP v1 evidence items.
- **`claim_report`**: Exports Markdown summary tables and SARIF 2.1.0 reports.

## Workflow

![dsh-claim-verify deterministic verification flow](assets/dsh-claim-verify-flow-v5-light.svg)

## Installation & Configuration

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

See `docs/configuration.md` for tool schemas, normalization thresholds, and REP integration options.

## Security Boundary & Compatibility

- **Offline & zero LLM**: Pure local computation with zero network calls and zero probabilistic guessing.
- **Scope**: Checks fidelity between a claim and its cited source excerpt; does not assess the scientific validity of the underlying paper.
- **Compatibility**: DSH `>=0.4.0-rc.1 <0.5.0-0` (adapted for `0.4.1-alpha.1` PTC default mode) · Node `^24.22.3 || >=26.13.1` · Apache-2.0.
