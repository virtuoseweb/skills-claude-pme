# Skills Claude pour PME

Trois skills Claude prêts à adapter, tirés du pack de Waimia : un brouillon de devis, un compte rendu de réunion et une relance de facture impayée. Chaque skill rend un brouillon : une personne de l'entreprise relit et envoie.

Page source et pack complet (8 skills et mode d'emploi) : https://waimia.com/ressources/outils/pack-skills-claude-pme

## Contenu

| Skill | Ce qu'il fait | Fichier à compléter |
|---|---|---|
| `devis-commercial` | brouillon de devis à partir d'une demande client, prix tirés de votre grille | `grille-tarifaire.md`, `modele-devis.md` |
| `compte-rendu-reunion` | compte rendu : décisions, actions avec responsable et échéance, points ouverts | aucun |
| `relance-facture-impayee` | relance graduée (rappel, relance, mise en demeure à valider) | `modeles-relance.md` |

## Installer

1. Remplacez chaque `[À COMPLÉTER]` dans les fichiers du skill.
2. Claude Code : copiez le dossier du skill dans `~/.claude/skills/` (ou `.claude/skills/` d'un projet).
3. claude.ai : compressez le dossier du skill en `.zip`, puis téléversez-le dans Paramètres, Capacités, Skills.

Le skill se déclenche quand votre demande correspond à sa description (« prépare un devis pour… », « fais le compte rendu de… », « relance la facture… »).

## Licence

MIT. Version du 5 octobre 2026, publiée par [Waimia](https://waimia.com).
