# dsh-claim-verify Screenshot Storyboard

Purpose: Guide real-environment UI captures for the DSH Plugin Market listing (`docs/MARKET-zh.md`, `docs/MARKET-en.md`) without fabricating tool results.

## Existing Verified Assets (Retained)

- `docs/assets/dsh-claim-verify-tool-card-2026-12-13.png` — Real DSH Web UI tool-result card
- `docs/assets/dsh-claim-verify-flow-v5-light.svg` — Deterministic 5-check verification pipeline diagram
- `docs/social-preview.png` — Repository social preview banner

## Planned Real-Environment Shots (1440×900, Sanitized)

1. **Shot 1 — Labelled-Value Contradiction (`claim_check`)**
   - **Scene**: Run `claim_check` on claim `"effect size was d = 0.80"` vs. source `"the observed effect was d = 0.45"`, highlighting `disproven` verdict and side-by-side span diff.
2. **Shot 2 — Polarity & Hedging Escalation (`claim_check`)**
   - **Scene**: Show `contradicted` on a causal overstatement (`"proves"` vs. `"may be associated"`) and `insufficient` on a non-verbatim paraphrase.
3. **Shot 3 — REP Binding & SARIF Export (`claim_bind` + `claim_report`)**
   - **Scene**: Display bound REP v1 evidence ID alongside rendered Markdown summary table and SARIF 2.1.0 output.
   - **Sanitization checklist**: Use only synthetic or public excerpts; no unpublished drafts, local usernames, or tokens visible.
