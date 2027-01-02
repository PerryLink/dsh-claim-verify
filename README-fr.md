# dsh-claim-verify

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**Vérification déterministe au niveau des octets des assertions par rapport au texte source — citations littérales, nombres, valeurs étiquetées, polarité et atténuation.**

- **Compatibilité** : DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (adapté au mode par défaut PTC de `0.4.1-alpha.1`) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0

![Carte outil dsh-claim-verify](docs/assets/dsh-claim-verify-tool-card-2026-12-13.png)

## Vue d'ensemble

`dsh-claim-verify` vérifie de manière déterministe si un passage source cité étaye réellement une assertion, sans recourir à l'estimation probabiliste d'un LLM. Chaque verdict est recalculable à partir du seul texte source.

Les paraphrases sans correspondance littérale sont classées `insufficient` plutôt que `supported` ; les contradictions sur les nombres, grandeurs étiquetées, négations ou formulations causales renvoient `disproven` ou `contradicted` avec les extraits exacts.

## Démarrage rapide

Installez le plugin dans votre profil DeepSeek Harness :

```bash
dsh plugin --profile <name> add dsh-claim-verify
```

Utilisez `claim_check` pour vérifier une assertion face à un extrait source, `claim_bind` pour la lier aux preuves REP de `dsh-doc-anchor` ou `dsh-cite-verify`, et `claim_report` pour exporter en Markdown et SARIF 2.1.0.

## Capacités principales

- **Contrôle des citations littérales** : Vérifie que chaque passage cité apparaît à l'identique dans la source après normalisation Unicode et des espaces.
- **Contrôle des nombres** : Confirme la présence de chaque nombre avec tolérance de formatage (ex. `2.50` correspond à `2.5`).
- **Détection des valeurs étiquetées contradictoires** : Signale les écarts (comme `d = 0.80` contre `d = 0.45`) en `disproven` en affichant les deux valeurs.
- **Contrôle de polarité négative** : Signale comme `contradicted` une assertion affirmative tirée d'une phrase négative (ex. `"not significant"`).
- **Contrôle d'atténuation et de causalité** : Signale comme `contradicted` la transformation d'un résultat prudent (`"may be associated"`, `"preliminary"`) en preuve causale (`"proves"`, `"demonstrates"`).

## Fonctionnement

![Flux de vérification déterministe dsh-claim-verify](docs/assets/dsh-claim-verify-flow-v5-light.svg)

1. `claim_check` exécute cinq vérifications déterministes (citations littérales, nombres, valeurs étiquetées, polarité et atténuation).
2. `claim_bind` rattache le résultat aux identifiants REP v1 issus de `dsh-doc-anchor` ou `dsh-cite-verify` lorsque `dsh-research-core` est monté.
3. `claim_report` synthétise les résultats en tableau Markdown et en rapport SARIF 2.1.0.

## Commandes, outils et interface

| Outil | Rôle |
| :--- | :--- |
| `claim_check` | Contrôle de manière déterministe citations littérales, nombres, valeurs étiquetées, polarité et atténuation |
| `claim_bind` | Lie les résultats aux preuves REP v1 de `doc_anchor` ou `cite_verify` |
| `claim_report` | Exporte des rapports structurés Markdown et SARIF 2.1.0 |

## Configuration

Les schémas de paramètres, seuils de normalisation et options REP figurent dans [docs/configuration.md](docs/configuration.md).

## Limites de sécurité, permissions et limitations connues

- **Hors ligne et déterministe** : Exécution purement locale, zéro requête réseau, zéro appel LLM.
- **Exigence probatoire stricte** : Les paraphrases sans correspondance littérale sont volontairement signalées `insufficient`.
- **Périmètre** : Évalue la fidélité entre une assertion et son extrait source, non la validité scientifique de la source elle-même.

## Compatibilité

DeepSeek Harness `>=0.4.0-rc.1 <0.5.0-0` (adapté au mode par défaut PTC de `0.4.1-alpha.1`) · Node.js `^24.22.3 || >=26.13.1` · Windows / macOS / Linux · Apache-2.0.

## Extensions et utilisation avancée

- **Chaîne de preuves complète** : Associez `dsh-doc-anchor`, `dsh-cite-verify` et `claim_bind` + `claim_report` pour produire un contrôle SARIF auditable.

## FAQ

- **Pourquoi un résumé raisonnable renvoie-t-il `insufficient` ?** Parce qu'une paraphrase sans extrait littéral ni valeur exacte ne peut être prouvée mécaniquement et requiert une revue humaine.
- **`claim_check` fonctionne-t-il sans `dsh-research-core` ?** Oui, en mode autonome ; `dsh-research-core` ajoute la liaison et le scellement REP v1.

## Écosystème et interopérabilité

Inclus dans `dsh-research-pack` avec intégration native à `dsh-doc-anchor`, `dsh-cite-verify` et `dsh-research-core`. Voir [docs/family.md](docs/family.md).

## Développement et licence

```bash
pnpm install
pnpm test
pnpm build
```

Licence [Apache-2.0](LICENSE). Plugin communautaire, non affilié à DeepSeek.
