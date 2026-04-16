# Claude Code Skills — n8n Expert

Ressources de la vidéo YouTube : **"J'ai forcé Claude Code à créer des skills parfaits (100% vs 29%)"**

## Ce que contient ce repo

| Dossier | Contenu |
|---------|---------|
| `skill/SKILL.md` | Le skill n8n Expert à installer dans Claude Code |
| `evals/evals.json` | Les 5 tests utilisés pour mesurer la qualité du skill |
| `results/` | Benchmarks des 2 itérations (iteration-1 : 4 tests, iteration-2 : 1 test) |

## Résultats

| Itération | Avec le skill | Sans le skill |
|-----------|--------------|---------------|
| Iteration 1 (4 tests) | **100%** (19/19) | 29% (6/19) |
| Iteration 2 (1 test) | **100%** (8/8) | 37% (3/8) |

## Installation du skill

1. Copier le contenu de `skill/SKILL.md`
2. Dans Claude Code : `Paramètres > Skills > Nouveau skill`
3. Coller le contenu et sauvegarder

Le skill se déclenche automatiquement sur tous les mots-clés n8n : `workflow`, `node`, `automation`, `webhook`, `trigger`, `AI agent`...

## Les 4 règles appliquées par le skill

1. **Pas de Code nodes inutiles** — utiliser les nœuds natifs n8n (Filter, IF, etc.)
2. **Pas de HTTP Requests quand un nœud natif existe** — Slack, Google Sheets, Notion, Supabase...
3. **Agents bien configurés** — `promptType: define`, system prompt explicite, outils connectés
4. **Pas de Split In Batches abusif** — justifier chaque usage

## Lancer les tests

```bash
claude /skill-creator
# Puis : "run evals on n8n-expert using evals/evals.json"
```

---

Chaîne YouTube : [@FrancoisALA](https://youtube.com/@FrancoisALA)
