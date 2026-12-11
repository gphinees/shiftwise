---
name: autopilot
description: Installe et explique sw, le pilote automatique qui change lui-même le modèle et l'effort de la session principale à chaque demande (sans /model ni /effort). À utiliser quand l'utilisateur veut que le choix du modèle soit entièrement automatique ou demande comment activer le pilote automatique.
allowed-tools: Bash(python3 "${CLAUDE_PLUGIN_ROOT}/scripts/shiftwise.py" install-launcher), Bash(python "${CLAUDE_PLUGIN_ROOT}/scripts/shiftwise.py" install-launcher)
---

# Pilote automatique (sw)

## Installation du lanceur

!`python3 "${CLAUDE_PLUGIN_ROOT}/scripts/shiftwise.py" install-launcher || python "${CLAUDE_PLUGIN_ROOT}/scripts/shiftwise.py" install-launcher`

Le lanceur se place dans un dossier déjà présent dans le PATH. S'il n'en trouve aucun, il ajoute lui-même son dossier au PATH de l'utilisateur. **Ne demande pas à l'utilisateur de modifier son PATH.** Transmets seulement le message ci-dessus : soit « utilisable tout de suite », soit « ouvre un nouveau terminal ».

## À expliquer à l'utilisateur (court)

- **`sw` se lance dans un terminal**, à la racine du projet. Avant chaque demande, il choisit lui-même le modèle et l'effort de la session. Il commence par le modèle le moins cher. Après chaque modification, il lance les tests du projet, et il ne passe à un modèle plus puissant que s'ils échouent.
- **Sans terminal** (scripts, CI) : `sw -p "demande" --json`, ou `sw --prompt-file LOT.md --summary-file rapport.json`.
- **Dans l'application de bureau ou `claude` classique**, `sw` ne s'applique pas. Le plugin ne peut pas changer le modèle de la conversation principale, et ce n'est pas un bug : Claude Code ne le permet pas. Pour économiser malgré tout, il faut **choisir soi-même un modèle moins cher dans le sélecteur de modèle** (Sonnet, ou Haiku pour le travail simple). Le plugin confie ensuite automatiquement les tâches exigeantes à un sous-agent du bon niveau, sur un modèle plus puissant. Rester sur Opus revient à payer le prix d'Opus pour tout.
- Options de `sw` : `--yes-edits` (Edit et Write sans confirmation), `--allow-all` (aucune confirmation, à réserver à un environnement isolé), `--model` et `--effort` (épingler un modèle et un effort). Après `--`, les options sont transmises à `claude`. Dans la session : `/cost`, `/status`, `/pin`, `/auto`, `/quit`.
