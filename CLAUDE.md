# home.rocket

Infrastructure GitOps du Raspberry Pi 5 « rocket » (une stack Docker Compose par dossier `*-stack`).
Voir le `README.md` pour la liste des stacks, les ports et les secrets.

## Accès au Pi

- Depuis le PC d'Olivier : `ssh rocket` (alias dans `~/.ssh/config`, via Tailscale, utilisateur `rocket`).
- Le dépôt est cloné sur le Pi dans `/home/rocket/projects/home.rocket` (chemin absolu utilisé par plusieurs fichiers Compose, ne pas le changer).
- D'autres conteneurs tournent sur le Pi hors de ce dépôt (par exemple `financerocket-*`) : ne pas y toucher.

## Déploiement

- Un push sur `main` déclenche `.github/workflows/deploy.yml` : `git pull --ff-only` sur le Pi, puis `docker compose pull` et `up -d` pour `homepage-stack`, `jellyfin-stack` et `media-stack` uniquement.
- Les autres stacks ne sont pas relancées automatiquement : le `git pull` met à jour leurs fichiers, mais leurs conteneurs se redéploient à la main ou via Portainer.
- Si une stack est ajoutée au déploiement automatique, mettre à jour le workflow ET le tableau du `README.md`.

## Règles de travail

- Lecture seule sur le Pi par défaut (`docker ps`, `docker logs`, `df`, `git status`). Toute action qui modifie le Pi (redémarrage, `docker compose up/down`, suppression, édition de fichiers) demande une confirmation d'Olivier avant d'être exécutée.
- Ne jamais committer de secrets : les fichiers `.env` sont ignorés par git, seuls les `.env.example` sont versionnés.
- Modifier les fichiers dans ce dépôt (PC), les faire déployer par push, plutôt que d'éditer directement sur le Pi.

## Conventions

- Messages de commit en français, avec préfixe : `feat(stack):`, `fix(stack):`, `docs:`, `ci:`, `chore:`.
- Documentation et réponses en français.
