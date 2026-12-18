OpenCode est parfaitement calibré pour ce besoin, car ce workflow (spécification → implémentation → tests unitaires → lint/typage/optimisation) correspond exactement à son architecture native d'agents et de permissions.
Plutôt que d'un seul agent qui fait tout d'un coup, la meilleure façon de « cadrer » ce processus est de découper votre harness en 3 modes/agents spécialisés avec des permissions progressives, pilotés par des fichiers de règles et des vérificateurs Python déterministes (pytest, ruff, mypy/pyright).

1. Structure du projet

Voici l'arborescence à placer à la racine de votre dépôt Python :

mon-projet/
├── AGENTS.md                        # Règles globales du projet (chargé automatiquement)
├── opencode.json                    # Permissions, outils autorisés et configuration MCP
├── pyproject.toml                   # Configuration stricte de ruff, pytest, mypy
├── specs/
│   └── template.md                  # Gabarit de spec (objectifs, critères d'acceptation, edge cases)
└── .opencode/
		├── agents/
		│   ├── spec-architect.md        # Agent 1 : lecture seule, rédige/affine la spec
		│   ├── tdd-builder.md           # Agent 2 : écrit les tests puis le code, lance pytest
		│   └── quality-reviewer.md      # Agent 3 : audit bonnes pratiques, perf et couverture
		└── commands/
				└── run-spec.md              # Commande slash `/run-spec` pour enchaîner le workflow


2. Configuration des garde-fous (opencode.json)

Ce fichier empêche l'agent d'exécuter des commandes dangereuses tout en autorisant automatiquement les outils de vérification Python :
```json
{
	"$schema": "https://opencode.ai",
	"permission": {
		"edit": "ask",
		"bash": {
			"*": "ask",
			"pytest *": "allow",
			"ruff check *": "allow",
			"ruff format --check *": "allow",
			"mypy *": "allow",
			"git status": "allow",
			"git diff *": "allow",
			"git push *": "deny"
		}
	}
}
```

Note : Chaque sous-agent ci-dessous peut surcharger edit à "allow" ou "deny" selon son rôle.

3. Le contrat de contexte (AGENTS.md)

Ce fichier sert de « constitution » permanente pour tous les agents :
markdown
# Règles de développement Python

## Workflow obligatoire
1. Toute évolution part d'un fichier dans `specs/`. Ne jamais coder sans critères d'acceptation explicites.
2. Approche TDD stricte : rédiger d'abord les tests unitaires dans `tests/` (cas nominaux + cas limites) et vérifier qu'ils échouent avant d'implémenter.
3. Une tâche n'est terminée que si ces trois commandes passent avec un code retour `0` :
	- `ruff check .`
	- `mypy src/`
	- `pytest -q`

## Bonnes pratiques & Optimisation
- Typage statique complet (Python 3.11+, annotations explicites sur toutes les fonctions publiques).
- Privilégier les structures natives efficaces (`set`/`dict` pour les recherches en O(1), générateurs pour les flux volumineux, éviter les copies inutiles).
- Fonctions courtes (< 30 lignes), responsabilité unique, pas de duplication.
- Toujours expliquer brièvement les compromis mémoire/CPU en cas d'optimisation.
Utilisez le code avec précaution.

### Les 3 sous-agents de cadrage (.opencode/agents/)


#### spec-architect.md (Cadrage & Spec — Lecture seule)

```markdown
---
description: Analyse le code existant et rédige ou améliore une spécification technique sans toucher au code.
mode: primary
permission:
	edit: deny
	bash:
		"*": deny
		"git status": allow
		"git diff *": allow
---
Tu es architecte logiciel Python. Ton rôle unique est de transformer un besoin en spécification exploitable dans `specs/`.
- Explore le code existant pour identifier les impacts et contraintes.
- Structure chaque spec avec : Contexte, Entrées/Sorties attendues, Critères d'acceptation testables, Cas limites (edge cases), et Hors-périmètre.
- Pose des questions si une ambiguïté bloque l'implémentation. Ne modifie jamais `src/` ni `tests/`.
Utilisez le code avec précaution.
```

#### tdd-builder.md (Tests unitaires & Implémentation)

```markdown
---
description: Implémente une spec validée en TDD (tests unitaires puis code) jusqu'au passage de pytest, ruff et mypy.
mode: primary
permission:
	edit: allow
---
Tu implémentes strictement la spécification fournie :
1. Écris les tests unitaires correspondant à chaque critère d'acceptation et cas limite.
2. Lance `pytest` pour confirmer que les nouveaux tests échouent.
3. Écris le code minimal et propre pour faire passer les tests.
4. Exécute `ruff check .`, `mypy src/` et `pytest`. Corrige jusqu'à ce que tout soit au vert.
```

#### quality-reviewer.md (Bonnes pratiques & Optimisation)

```markdown
---
description: Audite le diff sur les bonnes pratiques Python, la complexité algorithmique et la couverture de tests.
mode: subagent
permission:
	edit: ask
---
Tu es relecteur senior Python orienté qualité et performance :
- Inspecte `git diff` et les fichiers modifiés.
- Signale les goulots d'étranglement (boucles imbriquées O(n²), requêtes N+1, allocations inutiles), les failles de typage et les cas limites non testés.
- Propose des refactorings ciblés et vérifie que les tests restent verts après chaque optimisation.
```

### Boucle d'automatisation Python (optionnel, mode Headless)

Si vous souhaitez automatiser le passage d'une spec de bout en bout (ou l'intégrer à votre CI) via le SDK Python opencode-ai :

```python
from opencode_ai import Opencode

client = Opencode(base_url="http://127.0.0.1:4096")  # après `opencode serve`

session = client.session.create(extra_body={"title": "Implémentation spec auth"})

# Étape 1 : Implémentation TDD
client.session.chat(
		id=session.id,
		agent="tdd-builder",
		parts=[{"type": "text", "text": "Implémente specs/feat-auth.md en suivant AGENTS.md."}],
)

# Étape 2 : Revue qualité & optimisation
review = client.session.chat(
		id=session.id,
		agent="quality-reviewer",
		parts=[{"type": "text", "text": "Audite le diff produit, optimise si nécessaire et relance pytest."}],
)
print(review)
```

Si vous voulez que j'adapte cette base à votre environnement exact, indiquez-moi :
* Votre gestionnaire d'environnement Python (uv, poetry, venv/pip) pour préfixer les commandes (uv run pytest, etc.)
* Vos outils de qualité actuels (ex. pytest-cov avec seuil de couverture minimal, pyright au lieu de mypy, bandit pour la sécurité)
* Le modèle que vous comptez utiliser (Claude, OpenAI, ou un modèle local via Ollama)


---

Pour maintenir le suivi sans perdre le fil entre plusieurs sessions d'agents, la méthode la plus robuste consiste à stocker l'état directement dans le dépôt Git sous forme de fichiers texte versionnés (frontmatter YAML dans vos specs + un registre central ou une boucle type Ralph), afin que chaque nouvelle session démarre sur une source de vérité déterministe plutôt que sur l'historique du chat.
Voici comment structurer ce suivi à trois niveaux, du plus léger au plus automatisé.

1. Le suivi au niveau de chaque spec (Frontmatter YAML + Checkboxes)

Chaque fichier dans specs/ porte son propre état en en-tête et ses critères d'acceptation cochables.

```markdown
---
id: SPEC-014
title: Filtrage des factures par période
status: in_progress        # draft | ready | in_progress | review | done
priority: high
owner_agent: tdd-builder
tests: tests/test_invoices_filter.py
---

## Critères d'acceptation
- [x] Retourne uniquement les factures entre `start_date` et `end_date` incluses
- [x] Lève `ValueError` si `start_date > end_date`
- [ ] Gère les fuseaux horaires UTC sans décalage d'un jour

## Journal d'exécution
- 2026-12-18 : Implémentation initiale + 2 tests verts (`pytest`). Reste le cas limite timezone.
Utilisez le code avec précaution.
````

Dans AGENTS.md, vous ajoutez une règle simple : « Avant de clore une session, mets à jour les cases cochées, le champ status et ajoute une ligne au Journal d'exécution de la spec. »

2. La vue d'ensemble (specs/BACKLOG.md ou specs/status.json)

Pour savoir immédiatement où en est tout le projet sans ouvrir 20 fichiers, maintenez un registre central dans specs/.
* Version manuelle / assistée (specs/BACKLOG.md) : Un tableau Markdown que l'agent met à jour dès qu'une spec change de statut :markdown

| ID | Spec | Statut | Tests | Dernière vérif |
|---|---|---|---|---|
| SPEC-012 | Export CSV | `done` | `tests/test_export.py` | `pytest` + `ruff` OK |
| SPEC-014 | Filtre factures | `in_progress` | `tests/test_invoices.py` | 2/3 critères OK |
| SPEC-015 | Cache Redis | `ready` | — | À démarrer |

Utilisez le code avec précaution.
* Version pilotable par script (specs/backlog.json) : Si vous enchaînez les specs automatiquement en Python, un fichier JSON structuré est beaucoup plus fiable à parser que du Markdown :

```json
[
	{
		"id": "SPEC-014",
		"file": "specs/014-filtre-factures.md",
		"status": "ready",
		"passes": false
	}
]
```

Utilisez le code avec précaution.

3. Un script Python de contrôle et d'enchaînement (le « gardien » déterministe)

Plutôt que de faire confiance à l'agent pour se souvenir de tout, un petit script Python (scripts/spec_runner.py) lit l'état, lance une session OpenCode neuve par spec ready, vérifie réellement pytest/ruff/mypy côté Python, puis bascule la spec en done.

```python
import json
import subprocess
from pathlib import Path
from opencode_ai import Opencode

BACKLOG_PATH = Path("specs/backlog.json")
client = Opencode(base_url="http://127.0.0.1:4096")


def checks_pass() -> bool:
		for cmd in (["ruff", "check", "."], ["mypy", "src/"], ["pytest", "-q"]):
				if subprocess.run(cmd).returncode != 0:
						return False
		return True


backlog = json.loads(BACKLOG_PATH.read_text(encoding="utf-8"))

for item in backlog:
		if item["status"] != "ready":
				continue

		# 1. Session fraîche pour éviter la saturation du contexte
		session = client.session.create(extra_body={"title": item["id"]})
		client.session.chat(
				id=session.id,
				agent="tdd-builder",
				parts=[{"type": "text", "text": f"Implémente {item['file']} et coche les critères validés."}],
		)

		# 2. Vérification déterministe hors LLM
		if checks_pass():
				client.session.chat(
						id=session.id,
						agent="quality-reviewer",
						parts=[{"type": "text", "text": f"Audite et optimise le code de {item['file']}."}],
				)
				if checks_pass():
						item["status"] = "done"
						item["passes"] = True
						BACKLOG_PATH.write_text(json.dumps(backlog, indent=2), encoding="utf-8")
```

Pourquoi cette mécanique fonctionne dans la durée

* Zéro perte de mémoire : Chaque spec repart dans une session vierge avec uniquement AGENTS.md, backlog.json et le fichier specs/XXX.md ciblé.
* Historique Git propre : Chaque commit associe le code, ses tests unitaires et la spec passée à done (idéalement 1 commit = 1 spec validée).
* Validation objective : C'est le retour de pytest/ruff/mypy dans votre script Python — et non l'auto-évaluation du LLM — qui autorise le passage au statut done.
Souhaitez-vous que je vous aide à mettre en place :
* Un serveur MCP Python (FastMCP) qui expose directement des outils list_specs, get_next_spec et mark_spec_done aux agents OpenCode ?
* Une synchronisation avec un outil externe que vous utilisez déjà (GitHub Issues, Linear, Jira) ?
* Un template de commande slash /next-spec dans .opencode/commands/ pour piloter ce cycle manuellement depuis le terminal ?
