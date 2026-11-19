# ADR 0001 : Tray macOS construit sur le poste

Décidé le 2026-11-12 par le développeur senior qui porte pr-review-desk ; précisé le 2026-11-18 (Docker, review depuis le presse-papier).

## Contexte

En novembre 2026, pr-review-desk se lançait par `./start.sh`, qui démarrait l'app dans Docker sur http://localhost:37703. Rien n'indiquait si le serveur tournait : quand une page ne répondait plus, il fallait relire le README ou le code pour retrouver la commande qui le relançait. Toute l'équipe qui utilisait le Desk travaillait sur Mac.

À cette date :
- `start.sh` était interactif à la première installation. Il proposait d'installer `gh` et `claude`, lançait la connexion GitHub et demandait le token Claude.
- `start.sh` lisait le token GitHub depuis `gh` à chaque démarrage et le passait au conteneur sans l'écrire dans un fichier.
- Le conteneur était déclaré avec `restart: unless-stopped`.
- Le serveur n'exposait aucune route d'état.
- Le mode dev (`npm run dev`) utilisait le même dossier `./data` que le conteneur, et le README demandait d'arrêter l'un avant de lancer l'autre.
- Le README faisait cloner un fork personnel plutôt que `Villeco-inc/pr-review-desk`.

## Décision

pr-review-desk se dote d'une app native macOS en Swift, logée dans la barre de menus. Ses sources sont dans le dépôt (`tray/`). Elle est construite sur le poste de chaque utilisateur et installée par une étape optionnelle de `start.sh`, présentée comme recommandée.

Le tray se lance à l'ouverture de session et démarre le Desk Docker. Il montre l'état du Desk à partir d'une nouvelle route `GET /api/health`, l'ouvre dans le navigateur, et le démarre ou le met à jour par `start.sh --no-prompt`, un mode qui échoue au lieu de poser une question.

Quand `main` avance, il propose une mise à jour, appliquée seulement sur clic, et seulement si le clone principal est propre et sur `main`. Il détecte le mode dev sans jamais le piloter. Il lance une review depuis un lien de PR copié dans le presse-papier, par la même route que l'écran « New » du Desk (`POST /api/reviews/paste`). Pour un dépôt hors de la sélection, il propose de le suivre seulement après avoir vérifié que la PR se lit avec le compte GitHub du Desk.

Ni le tray ni `start.sh` n'ouvrent Docker, quel que soit le client Docker du poste. Ils vérifient seulement qu'il répond, demandent à l'utilisateur de le démarrer lui-même et offrent de vérifier à nouveau. Quand Docker répond de nouveau, le tray démarre le Desk s'il ne tourne pas, sauf si l'utilisateur l'a arrêté.

`start.sh` détecte les Command Line Tools de Xcode et en guide l'installation. Il reconstruit le tray quand l'empreinte git de `tray/` a changé.

Pour que le Desk et le mode dev tournent ensemble, le dev garde ses données dans `data-dev/`. `Villeco-inc/pr-review-desk` devient le dépôt de référence.

## Options écartées

- **Fournir un tray déjà construit (release GitHub)** : écarté sur la recommandation présentée au décideur, qui l'a retenue. Il fallait un runner macOS en CI, un binaire pour les puces Apple et Intel, une signature et une notarisation Apple pour une app téléchargée par navigateur, et une release à chaque changement de `tray/` pour que le tray suive le code du clone.
- Aucune autre technologie que Swift natif n'a été examinée. Le décideur a justifié le choix d'une app propre à macOS par le fait que toute l'équipe utilise un Mac.

## Conséquences

- Le Desk démarre avec la session. On voit d'un coup d'œil s'il tourne, et on l'ouvre, le redémarre ou le met à jour sans retenir de commande.
- Le Desk et le mode dev peuvent tourner en même temps. Le mode dev part d'une base vide dans `data-dev/`.
- Chaque poste doit avoir les Command Line Tools de Xcode pour construire le tray. `start.sh` les détecte et en guide l'installation.
- L'app n'est ni signée ni notarisée par Apple : elle n'existe que construite localement à partir du dépôt.
- L'outil ne fonctionne que sur macOS.
- Démarrer Docker reste à la charge de l'utilisateur : après l'ouverture de session, le Desk ne démarre que quand Docker répond.
- L'équipe maintient une app Swift en plus du code TypeScript, avec ses propres tests (`swift test`).
- Le tray refuse de mettre à jour un clone modifié ou qui n'est pas sur `main`. La règle de travail (« jamais de modification sur `main` dans le clone du Desk, toujours un worktree ou une branche ») est écrite dans `CLAUDE.md`.
