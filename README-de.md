# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Deterministische Prüfung von Behauptungen auf Byte-Ebene gegen den Quelltext — wörtliche Zitate, Zahlen, benannte Messwerte, Polarität und Abschwächungen.**

- **Kompatibilität**: DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (angepasst an den PTC-Standardmodus von `0.4.1-alpha.1`) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0

![dsh-claim-verify Tool-Karte](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## Überblick

`dsh-claim-verify` prüft ohne probabilistische LLM-Schätzung, ob eine zitierte Textstelle eine Behauptung tatsächlich stützt. Jedes Urteil ist deterministisch und allein aus dem Quelltext reproduzierbar.

Paraphrasen ohne passende wörtliche Textstellen oder Literale werden als `insufficient` statt `supported` markiert; widersprüchliche Zahlen, benannte Kennwerte, Negationen oder Kausalübertreibungen liefern `disproven` oder `contradicted` samt exakten Fundstellen.

## Schnellstart

In dein DeepSeek-Harness-Profil installieren:

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

Nutze `claim_check` zur Prüfung einer Behauptung gegen einen Textauszug, `claim_bind` zur Verknüpfung mit `dsh-doc-anchor`- oder `dsh-cite-verify`-REP-Nachweisen und `claim_report` für Markdown- und SARIF-2.1.0-Ausgaben.

## Kernfunktionen

- **Wörtliche Zitatprüfung**: Prüft nach Leerzeichen- und Unicode-Normalisierung, ob jeder zitierte Abschnitt wörtlich im Quelltext vorkommt.
- **Zahlenliteral-Prüfung**: Bestätigt jede Zahl der Behauptung im Quelltext inklusive Formatierungstoleranz (z. B. `2.50` entspricht `2.5`).
- **Widerspruchserkennung bei benannten Werten**: Meldet Abweichungen (z. B. `d = 0.80` vs. `d = 0.45`) als `disproven` mit beiden Werten.
- **Negationspolaritäts-Prüfung**: Markiert bejahende Aussagen aus verneinten Quellsätzen (z. B. `"not significant"`) als `contradicted`.
- **Hedging- & Kausalstärke-Prüfung**: Markiert vorsichtige Befunde (`"may be associated"`, `"preliminary"`), die als Beweis (`"proves"`, `"demonstrates"`) umformuliert wurden, als `contradicted`.

## Funktionsweise

![dsh-claim-verify deterministischer Prüfablauf](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check` führt fünf deterministische Prüfungen auf Behauptung und Quelltext aus.
2. `claim_bind` verknüpft Ergebnisse mit REP-v1-IDs von `dsh-doc-anchor` oder `dsh-cite-verify`, sofern `dsh-research-core` aktiv ist.
3. `claim_report` erstellt eine Markdown-Übersicht und einen SARIF-2.1.0-Bericht.

## Befehle, Tools & UI

| Tool | Zweck |
| :--- | :--- |
| `claim_check` | Deterministische Prüfung wörtlicher Spannen, Zahlen, benannter Werte, Polarität und Hedging-Stärke |
| `claim_bind` | Verknüpft Prüfergebnisse mit vorhandenen `doc_anchor`- oder `cite_verify`-REP-v1-Nachweisen |
| `claim_report` | Exportiert strukturierte Markdown- und SARIF-2.1.0-Berichte |

## Konfiguration

Parameter-Schemas, Normalisierungsschwellen und REP-Optionen stehen in [docs/configuration.md](docs/configuration.md).

## Sicherheitsgrenzen, Berechtigungen & bekannte Einschränkungen

- **Offline & deterministisch**: Läuft rein lokal ohne Netzwerkanfragen und ohne LLM-Aufrufe.
- **Strenge Belegschwelle**: Semantische Paraphrasen ohne wörtliche Übereinstimmung werden absichtlich als `insufficient` gemeldet.
- **Geltungsbereich**: Prüft die Treue zum vorgelegten Quelltext, nicht die wissenschaftliche Gültigkeit der Quelle selbst.

## Kompatibilität

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (angepasst an den PTC-Standardmodus von `0.4.1-alpha.1`) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0.

## Erweiterungen & fortgeschrittene Nutzung

- **Durchgängige Belegkette**: Kombiniere `dsh-doc-anchor`, `dsh-cite-verify` und `claim_bind` + `claim_report` zu einem prüfbaren SARIF-Gate für Manuskript-Reviews.

## Häufige Fragen (FAQ)

- **Warum liefert eine sinnvolle Zusammenfassung `insufficient`?** Paraphrasen ohne wörtliche Spannen oder exakte Zahlen lassen sich mechanisch nicht beweisen und werden zur menschlichen Prüfung markiert.
- **Läuft `claim_check` ohne `dsh-research-core`?** Ja, eigenständig; `dsh-research-core` aktiviert REP-v1-Bindung und Versiegelung.

## Ökosystem & Interoperabilität

Teil von `dsh-research-pack` mit nativer Integration zu `dsh-doc-anchor`, `dsh-cite-verify` und `dsh-research-core`. Siehe [docs/family.md](docs/family.md).

## Entwicklung & Lizenz

```bash
pnpm install
pnpm test
pnpm build
```

Lizenziert unter [Apache-2.0](LICENSE). Community-Plugin, nicht mit DeepSeek verbunden.
