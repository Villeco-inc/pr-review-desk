# Tray macOS pour PR Review Desk — conception

Date : 2026-11-12 · Branche : `feat/tray-mac`

## Intention

Le Desk tourne dans Docker (`./start.sh`, http://localhost:37703). Aujourd'hui, personne ne sait si le serveur tourne : on recharge l'onglet, la page ne répond pas, et il faut relire le README ou le code pour retrouver la commande qui le relance. Le but est qu'on n'ait plus jamais à y penser : une petite app dans la barre de menus du Mac démarre le Desk avec la session, montre son état d'un coup d'œil, l'ouvre en un clic, et propose une mise à jour quand `main` avance.

L'outil est pour **toute l'équipe** (le Desk est surtout utilisé sur Mac), pas seulement pour un poste.

Succès : on ouvre le Desk depuis la barre de menus, la page s'affiche tout de suite, et on ne tape plus jamais `./start.sh` sauf pour la première installation.

## Objectifs

1. **Démarrage avec le Mac** : à l'ouverture de session, le tray se lance et démarre le Desk Docker, pour que « Ouvrir le Desk » affiche la page sans attente.
2. **État visible** : l'icône et le menu disent si le Desk tourne, démarre, est arrêté ou en erreur, et pourquoi.
3. **Actions sans commande** : Ouvrir le Desk, Redémarrer, Arrêter, Voir les journaux, Lancer au démarrage du Mac (case à cocher), Quitter.
4. **Mises à jour** : de temps en temps, le tray vérifie si `origin/main` a de nouveaux commits. Si oui, l'icône porte une pastille et le menu propose « Mettre à jour et redémarrer » et « Voir les changements… ». Il n'agit **que sur clic**.
5. **Mode dev repéré** : le tray détecte un serveur de dev (`npm run dev`, client :5173, serveur :3100) et propose de l'ouvrir. Il ne le démarre ni ne l'arrête jamais.
6. **Dev et prod distincts dans le navigateur** : en mode dev, le titre d'onglet est `[DEV] PR Review Desk`, un bandeau rayé orange affiche « MODE DEV · branche <branche> · serveur :3100 », et une pastille DEV suit le titre dans l'en-tête. La prod ne change pas.
7. **Installation par `start.sh`** : une étape optionnelle, marquée « recommandée », avec une ligne d'explication, installe le tray.
8. **`start.sh` ne demande que ce qui manque** : chaque étape déjà faite est sautée (c'est déjà vrai pour Docker, gh, connexion GitHub, token Claude ; la nouvelle étape suit la même règle).
9. **`CLAUDE.md`** à la racine du dépôt, avec la règle : on ne modifie jamais `main` dans le clone qui sert le Desk ; tout changement se fait dans un worktree ou une autre branche.

## Non-objectifs

- Piloter le mode dev (le démarrer, l'arrêter, le relancer).
- Installer **ou démarrer** Docker (quel que soit le client : OrbStack, Docker Desktop, Colima… fournissent tous le CLI `docker`), ou remplacer la première installation interactive de `start.sh` (token Claude, connexion GitHub, installation de `gh`/`claude`).
- Mettre à jour automatiquement sans clic.
- Distribuer une app signée/notarisée par Apple, ou la publier hors du dépôt.
- Linux et Windows.
- La page Settings du Desk.
- Migrer les données existantes de `data/` vers le nouveau dossier du dev : le dev part d'une base vide.

## Anti-objectifs (échec même si « ça marche »)

- Le tray fait un `git pull` qui écrase ou mélange du travail local, ou produit un conflit dans le clone.
- Le tray démarre le Desk en reposant une question interactive qu'il ne peut pas voir (blocage silencieux).
- Une vérification de mise à jour qui grille le quota GitHub de l'utilisateur.
- Un tray qui laisse croire que le Desk tourne alors qu'il ne répond pas (l'état doit venir d'une vraie réponse HTTP, pas seulement de l'état du conteneur).
- Une marque DEV qui apparaîtrait en prod, ou une prod qui ressemblerait au dev.

## Décisions de l'utilisateur

- Le tray gère le **mode Docker** ; le mode dev est seulement détecté et ouvrable.
- Au démarrage du Mac, le tray **démarre aussi le serveur**.
- Il vérifie périodiquement les nouveaux commits de `main` et **signale** la mise à jour par l'icône ; la mise à jour se fait sur clic.
- Le menu suit les maquettes A/B/C validées (détail ci-dessous).
- L'icône part du **favicon** du Desk (`public/favicon.svg`).
- `start.sh` installe le tray dans une étape optionnelle « recommandée » avec description. Si l'utilisateur refuse, `start.sh` **s'en souvient et ne redemande plus** ; une **option** de `start.sh` repose la question / installe le tray.
- `main` ne doit jamais avoir de changements non commités dans le clone du Desk : la mise à jour refuse de tourner si le clone n'est pas propre et sur `main`.
- **Dev et Desk côte à côte** : le mode dev utilise son propre dossier de données (ex. `data-dev/`, ignoré par git) au lieu de `./data`, pour que le Desk Docker et le dev tournent en même temps sans partager la base SQLite ni les dossiers de sessions. Le README (ligne « stop one before starting the other ») est corrigé en conséquence.
- **Docker n'est pas notre responsabilité** (décision du 2026-11-18) : ni `start.sh` ni le tray n'ouvrent l'application Docker. Ils peuvent seulement vérifier qu'il répond (`docker info`). Quand il ne répond pas, ils demandent à l'utilisateur de le démarrer lui-même et lui donnent un moyen de vérifier à nouveau. Quand le tray constate que Docker répond de nouveau, il démarre le Desk s'il ne tourne pas.
- **Dépôt de référence** : `Villeco-inc/pr-review-desk`. Le README fait cloner ce dépôt (il pointe aujourd'hui vers le fork `davidrlarochelle/pr-review-desk`). Le tray signale dans le menu un clone dont `origin` pointe ailleurs (« Ce clone suit un autre dépôt que Villeco-inc/pr-review-desk »), sans bloquer le démarrage du Desk.

## Menu validé

```
PR REVIEW DESK
● Desk en marche                      :37703
  Version a1b2c3d · à jour
  ── ou, s'il y a du neuf ──
  Nouvelle version              [3 commits]
  Mettre à jour et redémarrer
  Voir les changements…
─────────────
Ouvrir le Desk                           ⌘O
Redémarrer
Arrêter
─────────────
MODE DEV
● Dev en marche                       :5173     (ou « ○ Dev arrêté », grisé)
Ouvrir le Dev                                  (absent si le dev est arrêté)
─────────────
Voir les journaux…
Lancer au démarrage du Mac               ✓
Quitter
```

Situation « problème » : point rouge, la cause en clair sous l'état (ex. « Docker n'est pas démarré »), et la seule action utile en gras (ex. « Vérifier si Docker est démarré ») ; « Ouvrir le Desk » grisé. Si une mise à jour est bloquée : « ⚠ Mise à jour bloquée : le clone n'est pas propre sur main » (ou la cause réelle).

États de l'icône : en marche (normale) · démarre / met à jour (atténuée, avec un badge de flèches circulaires en bas à droite) · nouvelle version (pastille bleue) · arrêté / erreur (rouge).

**Action en cours** (décision de l'utilisateur, 2026-11-19) : pendant Mettre à jour, Redémarrer, Démarrer, Reconstruire ou Arrêter, une ligne sous « PR REVIEW DESK » nomme l'action (« Mise à jour en cours… », « Redémarrage en cours… », « Démarrage en cours… », « Reconstruction en cours… », « Arrêt en cours… ») et donne l'étape en détail : « récupération des changements », « construction de l'image ███░░░░░░░ 3/17 · 17 % », « démarrage du Desk », « reconstruction de l'app ». L'avancement de la construction vient des compteurs BuildKit écrits par `start.sh` dans `.desk/start.log` ; le total est compté d'avance dans le `Dockerfile` (instructions FROM, RUN, COPY, ADD, WORKDIR), pour que la barre n'aille jamais en arrière quand un nouveau stage commence. *(détails : choix de Claude)*

**Docker arrêté ou absent** (décision de l'utilisateur, 2026-11-19) : aucun message ne nomme de client Docker comme s'il était le seul pris en charge. Le tray affiche « Docker n'est pas démarré » sans détail ; `start.sh` dit « Docker ne tourne pas. Démarre-le, puis reviens ici. » ; quand Docker est absent, il cite des exemples (« Installe un client Docker (OrbStack, Docker Desktop, Colima…) »).

**Icône de l'app** (décision de l'utilisateur, 2026-11-19) : `~/Applications/PR Review Desk.app` porte le favicon du Desk (`public/favicon.svg`), dans la grille des icônes macOS (dessin sur 824 px d'un carré de 1024, marge transparente). `tray/Resources/AppIcon.icns` est committé et se régénère avec `tray/Resources/make-app-icon.sh`.

## Review depuis le presse-papier

Idée de l'utilisateur : copier le lien d'une PR GitHub, ouvrir le menu du tray, et lancer la review en un clic.

- **Détection** : à l'ouverture du menu (et seulement à ce moment, pas de surveillance continue du presse-papier), le tray lit le presse-papier et reconnaît un lien de PR `https://github.com/<owner>/<repo>/pull/<numéro>`, y compris avec un suffixe (`/files`, `/commits`, `#…`, `?…`). Tout autre contenu est ignoré. *(choix de Claude)*
- **Accès** : le tray interroge le Desk (`GET /api/prs/<owner>/<repo>/<numéro>`, qui utilise le compte GitHub du Desk). Réponse OK → une section apparaît en haut du menu :
  ```
  LIEN EN PRESSE-PAPIER
  Lancer la review de Villeco-inc/linea-web#123
    <titre de la PR>
  ```
  PR inaccessible ou introuvable → ligne grisée « PR inaccessible : <owner>/<repo>#<numéro> », et rien d'autre (en particulier, aucune proposition de suivre le dépôt). Desk arrêté → entrée grisée.
- **Lancement par la route de l'accueil « New »** (décision du 2026-11-18) : le tray lance la review par `POST /api/reviews/paste` `{repo, number, model: "sonnet", effort: "standard"}`, la même route que l'écran « New » du Desk, pour ne pas en reproduire la logique. Cette route refuse un dépôt non suivi (409 `not-followed`) sauf avec `follow: true`, et ne relance rien si une review tourne déjà (`reason: "running"`) ou si la dernière review porte déjà sur le même commit (`reason: "unchanged"`).
- **Dépôt non suivi** (décision de l'utilisateur, 2026-11-18) : le tray compare le dépôt à la sélection (`GET /api/repos`, sans tenir compte de la casse). S'il n'y est pas, il propose « Suivre <owner>/<repo> et lancer la review » **seulement après avoir vérifié en arrière-plan que le dépôt est suivable**, c'est-à-dire que la PR se lit avec le compte GitHub du Desk (`GET /api/prs/…` ci-dessus, lecture seule, qui ne suit rien). C'est le même critère que `/reviews/paste`, qui lit la PR avant de suivre. Le clic envoie `follow: true`. Tant que la vérification n'a pas répondu, aucune entrée n'est proposée.
- **Review déjà en cours** pour cette PR (décision de l'utilisateur) : l'entrée devient « Ouvrir la review en cours de … » et le clic ouvre seulement la page de la PR, sans lancer de nouvelle review. L'état vient de la réponse de `GET /api/prs/…` (champ `review`).
- **L'entrée reflète l'état de la review** (décision de l'utilisateur, 2026-11-19 ; le tray ne vide jamais le presse-papier, qui appartient à l'utilisateur) : `GET /api/prs/…` renvoie `reviewedHeadSha`, le commit lu par le dernier run publié (la même fonction que `/reviews/paste` et la review de suivi), que le tray compare à `snapshot.headRefOid`. Revue au commit courant → « Ouvrir la review de … », détail « review à jour » sous le titre, même si le dépôt n'est pas suivi ; nouveaux commits depuis → « Relancer la review de … » (ou « Suivre … et lancer la review »), détail « nouveaux commits depuis la review ». Sans l'un des deux commits, la PR se présente comme jamais revue. Menu ouvert, la section se réévalue quand le Desk démarre ou s'arrête.
- **Sinon** : le clic appelle `/reviews/paste` avec la configuration par défaut de l'app (`LAUNCH_DEFAULTS` de `client/src/lib/storage.ts` : modèle `sonnet`, effort `standard`, sans skills), puis ouvre un onglet sur `/prs/<owner>/<repo>/<numéro>`. Réponse `started: true` → la review avance dans cet onglet. `reason: "running"` (lancée entre-temps) → même onglet. `reason: "unchanged"` → même onglet, sur la review existante, avec une notification macOS « Aucun nouveau commit depuis la dernière review ». C'est le tray qui lance la review, pas la page : recharger l'onglet ne relance rien. *(choix de Claude, sauf la route)*
- **Plus tard** : ces valeurs par défaut viendront de la page Settings (travail futur, hors de ce chantier). Le serveur devrait alors être la source de ces défauts, pour que le tray et le client lisent les mêmes.
- En cas d'échec du lancement (502 ou 409 du Desk), le tray affiche l'erreur dans une notification macOS et n'ouvre pas d'onglet.

## Contraintes et faits du projet

- `docker-compose.yml` publie `127.0.0.1:${HOST_PORT:-37703}:3100` et le conteneur a `restart: unless-stopped` : quand Docker démarre, il relance déjà le conteneur s'il tournait avant. Le tray vérifie donc que Docker répond, puis que le Desk répond, et ne relance `docker compose up` qu'au besoin. Le poste peut faire tourner Docker avec n'importe quel client (plusieurs peuvent même être installés) : le tray ne passe que par le CLI `docker`, qui parle au moteur du contexte actif.
- `start.sh` lit le token GitHub depuis `gh` à chaque démarrage et le passe au conteneur (`GH_TOKEN`), sans jamais l'écrire dans un fichier. Le tray doit respecter ça : il obtient le token de `gh` au moment de démarrer, il ne le stocke pas.
- `start.sh` est interactif à la première installation (questions « [O/n] », saisie masquée du token Claude). Le tray ne peut pas répondre à ces questions.
- `HOST_PORT` peut être changé dans `.env` : le tray lit le port réel, pas 37703 en dur.
- Plusieurs clones du Desk peuvent exister sur un poste ; `start.sh` identifie déjà le propriétaire du port par le dossier du projet Compose. Le tray est lié à **un** clone : celui depuis lequel `start.sh` l'a installé.
- Ports dev : serveur `PORT` (3100 par défaut), client Vite 5173.
- Le dépôt est privé (`Villeco-inc/pr-review-desk`) ; `origin` est en SSH chez l'utilisateur. Construire Swift demande les Command Line Tools de Xcode.
- Langue : l'interface du tray et les messages de `start.sh` sont en français québécois, comme le reste de `start.sh`.

## Construction du tray (décision de l'utilisateur, 2026-11-12)

- Le tray est **construit sur le poste** à partir du dépôt, pas fourni déjà construit. Option écartée : un build fourni (release GitHub), qui demanderait un runner macOS en CI, un binaire universel, une signature et une notarisation Apple pour un téléchargement par navigateur, et une release à chaque changement de `tray/`.
- **Command Line Tools** : `start.sh` les détecte (`xcode-select -p` et `swift` disponibles) avant l'étape du tray. S'ils manquent : une explication (à quoi ils servent, la fenêtre d'Apple qui va s'ouvrir), puis « Installer les Command Line Tools ? [O/n] » ; oui lance `xcode-select --install` (fenêtre d'Apple), puis `start.sh` attend la fin (sonde `xcode-select -p`) et continue sans être relancé. Non saute le tray pour ce lancement (sans le mémoriser comme refus du tray). `--no-prompt` : étape sautée. S'ils sont trop anciens (`swift --version` < 6), `start.sh` dit de les mettre à jour (Réglages Système > Mise à jour de logiciels) et saute le tray pour ce lancement. L'étape du tray vient après le démarrage du Desk : un tray neuf qui trouverait le Desk arrêté lancerait son propre `start.sh` pendant la construction de l'image ; seul le refus de `--tray` hors du clone principal est vérifié avant.
- **Reconstruction automatique** : l'installation enregistre l'empreinte git de `tray/` (`git rev-parse HEAD:tray`) dans la configuration du tray. À chaque lancement, si le tray est installé et que l'empreinte du code a changé, `start.sh` le reconstruit et le relance sans question. `--tray` reconstruit toujours. Après « Mettre à jour », « Démarrer » ou « Reconstruire » depuis son menu, le tray applique la même règle.

## Expérience de start.sh (décision du 2026-11-18)

Après un premier essai sur une installation neuve (navigateur ouvert sans explication par `claude setup-token`, fin abrupte après le tray, texte blanc uniforme), l'utilisateur a choisi la maquette « B » : un assistant en étapes.

- **En-tête** : à un premier lancement, un encadré « PR Review Desk  installation » et le parcours « Docker → GitHub → Claude → Desk → Barre de menus » (sans la barre de menus hors macOS ou hors du clone principal).
- **Étapes** : une liste ● fait (vert), ◐ en cours (jaune), ○ à faire (atténué), – sautée, mise à jour en place tant que rien d'autre n'a été affiché dessous, réaffichée sinon. Chaque étape faite montre son résultat : « OrbStack répond » (ou « Docker Desktop répond », ou « répond »), le login GitHub (lu dans la config de `gh`, sans réseau), « token enregistré », l'adresse du Desk, « démarrée · au démarrage du Mac ».
- **Expliquer avant d'agir** : avant tout ce qui installe quelque chose ou ouvre un navigateur (installer `gh` ou `claude`, `gh auth login --web`, `claude setup-token`, Command Line Tools, l'icône), un encadré dit à quoi ça sert, ce qui va s'ouvrir et où c'est gardé, puis une question. Les étapes recommandées ou nécessaires répondent oui par défaut : « [O/n] », Entrée = oui ; une entrée fermée (pas de terminal) vaut non. Un non finit sur une ligne ✗ qui dit quoi faire. « Rattacher le tray à ce clone-ci ? » reste « [o/N] » : c'est une prise de contrôle, pas une étape recommandée.
- **Construction du Desk** : `docker compose up -d --build` écrit dans `.desk/start.log` (refait à chaque lancement, `BUILDKIT_PROGRESS=plain`). Le terminal montre une seule ligne animée : roue, étape en cours, temps écoulé, et une barre « ██████░░░ x/y » quand le nombre d'étapes est connu (lignes `#N [étape n/m]` de BuildKit, additionnées sur les étapes vues ; `[n/m]` de SwiftPM pour l'icône). En cas d'échec : les 15 dernières lignes du journal, son chemin, puis la ligne ✗ habituelle.
- **Icône** : l'explication (« une icône près de l'horloge : elle démarre le Desk avec le Mac, montre s'il tourne, l'ouvre et le met à jour en un clic, et lance une review depuis un lien de PR copié »), « Installer l'icône près de l'horloge ? [O/n] », la compilation avec la même ligne animée (`tray/install.sh <clone> --build-only`, sortie dans le journal), puis, à la première installation seulement, « La lancer au démarrage du Mac ? [O/n] », et l'installation avec `--login` ou `--no-login`. Une réinstallation garde le choix en place. « démarrée » n'est affiché qu'une fois le processus de l'app vu (`pgrep`, 10 s au plus) ; sinon un ⚠ dit d'ouvrir l'app dans `~/Applications` ou de relancer `./start.sh --tray`.
- **Fin** : un encadré vert « ✨ C'est prêt » avec l'adresse du Desk ; après une première installation de l'icône, « Ou clique l'icône en haut à droite », l'astuce « copie un lien de PR, puis ouvre le menu », et que le lancement au démarrage se change dans ce menu (« Lancer au démarrage du Mac »).
- **Lancements suivants** (rien à installer) : une ligne d'en-tête, une ligne « ✓ Docker · ✓ GitHub · ✓ Claude » (et « · ✓ Barre de menus » si l'icône est installée), la ligne animée de construction et un court encadré « C'est prêt ». Des questions seulement pour ce qui manque vraiment.
- **Modes de sortie** (choix de Claude) : bash pur, sans dépendance ajoutée. Couleurs, encadrés et animation seulement quand la sortie est un terminal, sans `NO_COLOR`, avec `TERM` différent de `dumb` et sans `--no-prompt` ; sinon les mêmes mots en texte simple, sans code ANSI (une ligne « Construction du Desk… », puis le résultat). `--no-prompt` ne change pas : il ne lit jamais l'entrée, et tout échec finit sur une seule ligne ✗ sur stderr, code 1. `DESK_UI=rich` force le mode terminal pour les tests.
- **Ordre retenu pour la question du démarrage** : `install.sh` compile d'abord (`--build-only`), la question vient après la compilation, puis l'installation recompile (incrémental) et installe avec la réponse.

## Choix faits par Claude (contestables)

- **Techno** : app native macOS en Swift (barre de menus, sans fenêtre ni icône dans le Dock), sources dans le dépôt (ex. `tray/`), **construite localement** par `start.sh` (`swiftc`/`swift build`) et installée dans `~/Applications/PR Review Desk.app`. Pas de téléchargement, donc pas de signature ni de notarisation Apple ; signature ad hoc locale suffisante.
- **Lancement à la session** : un LaunchAgent dans `~/Library/LaunchAgents/` (fiable sans signature), piloté par la case « Lancer au démarrage du Mac ».
- **Icône** : le dessin blanc du favicon (flèche + point), sans le carré bleu, en image « template » monochrome pour s'accorder à la barre de menus clair/sombre ; variantes pour les états.
- **État du Desk** : une requête HTTP sur une nouvelle route légère du serveur, `GET /api/health`, qui renvoie au moins `{ mode: "prod" | "dev", version: <commit court> }`. « En marche » = la route répond. Le même point sert au tray pour détecter le dev (sur :3100) et au client pour afficher la marque DEV. Le commit est injecté à la construction de l'image (argument de build) en prod, lu depuis git en dev.
- **Démarrage non interactif** : `start.sh` gagne un mode non interactif (ex. `--no-prompt`) que le tray utilise pour démarrer et mettre à jour : il saute toute question et **échoue avec un message** s'il manque quelque chose (token Claude, connexion gh, Docker). Le tray affiche ce message dans le menu (situation « problème ») et propose d'ouvrir un Terminal sur `./start.sh` pour régler ça.
- **Option pour le tray** : `./start.sh --tray` installe (ou réinstalle) le tray et efface le refus mémorisé. Le refus est mémorisé dans un fichier du clone ignoré par git (ex. `.desk/tray-declined`), pas dans `.env`.
- **Vérification des mises à jour** : `git fetch origin main` toutes les 30 min environ et au réveil du Mac, en comparant `HEAD` à `origin/main`. Pas d'appel à l'API GitHub (pas d'impact sur le quota).
- **Mise à jour** : seulement si le clone est sur `main`, sans modification (suivie ou non suivie hors fichiers ignorés), et en avance rapide possible (`git pull --ff-only`). Sinon, refus avec la raison dans le menu. Ensuite `start.sh --no-prompt` reconstruit et redémarre. Si le code du tray (`tray/`) a changé, le tray se reconstruit et se relance lui-même après la mise à jour.
- **Quitter** ferme le tray seulement ; le Desk continue de tourner. **Arrêter** fait `docker compose stop` et le Desk reste arrêté jusqu'à Démarrer/Redémarrer ou la prochaine session.
- **Voir les journaux…** ouvre un Terminal sur `docker compose logs -f app` dans le clone.
- **Docker arrêté** (voir la décision du 2026-11-18) : le tray n'ouvre pas Docker. Il affiche « Docker n'est pas démarré » (sans nommer de client : tout client Docker convient), et l'entrée « Vérifier si Docker est démarré » qui relance `docker info` sur-le-champ. Le sondage habituel continue aussi ; dès que Docker répond, le tray démarre le Desk s'il ne tourne pas, sauf si l'utilisateur l'a arrêté par « Arrêter ». Côté `start.sh` interactif : « Docker ne tourne pas. Démarre-le, puis reviens ici. » puis « Appuie sur Entrée pour vérifier à nouveau (Ctrl-C pour quitter). », en boucle jusqu'à ce que Docker réponde ; avec `--no-prompt`, échec « ✗ Docker n'est pas démarré ».
- **Marque DEV** : décidée côté client à partir de `/api/health` (ou du mode Vite), pour ne jamais apparaître en prod. La branche affichée vient du serveur de dev.

### Ajouts après relecture (choix de Claude)

- **Version affichée = version qui tourne** : la ligne « Version … » montre le commit renvoyé par `/api/health` du Desk en marche, pas `HEAD`. « À jour » veut dire : commit en marche = `origin/main`. Si `HEAD` est en avance sur le commit en marche (pull manuel, ou reconstruction ratée), le menu propose « Reconstruire » au lieu de dire « à jour ». Une reconstruction qui échoue après un pull réussi affiche l'erreur ; on ne revient pas en arrière. Le commit vient d'un argument de build passé par `start.sh` (`.dockerignore` exclut `.git`).
- **Compte GitHub** : `./start.sh --user <login>` mémorise le login (jamais le token) dans `.desk/`, et `--no-prompt` le réutilise, pour que le tray démarre toujours avec le même compte.
- **Vérification des mises à jour sans question** : le `git fetch` du tray tourne avec `GIT_TERMINAL_PROMPT=0` et SSH en `BatchMode=yes`, sur le remote tel qu'il est configuré. S'il échoue (clé SSH protégée, agent absent, identifiants HTTPS manquants), le menu affiche « Vérification des mises à jour impossible » avec la cause, sans rien bloquer d'autre.
- **Clone rattaché** : `./start.sh --tray` n'installe le tray que depuis un clone principal (pas un worktree) sur `main`. Sinon il refuse et dit pourquoi. Si un tray est déjà rattaché à un autre clone, `./start.sh` affiche ce clone et demande confirmation avant de le déplacer. Un non est retenu dans `.desk/tray-reattach-declined`, à part du refus de l'icône (`.desk/tray-declined`), et seul `--tray` repose la question. *(précisé après relecture, 2026-11-19)*
- **PATH sous launchd** : le tray résout lui-même `docker`, `gh` et `git` (chemins Homebrew, `/usr/local/bin`, `~/.local/bin`) au lieu de compter sur le PATH du shell.

## Laissé au constructeur

- Structure exacte du projet Swift (SwiftPM ou `swiftc` direct), AppKit `NSStatusItem` vs SwiftUI `MenuBarExtra`.
- Fréquence de sondage de l'état (quelques secondes quand le menu est ouvert, plus espacé sinon).
- Forme exacte de l'animation « démarre / met à jour ».
- Découpage en commits et en PR (le tray, `start.sh`, `/api/health` + marque DEV, `CLAUDE.md` peuvent être livrés séparément).
- Mise à jour du README (sections Install, Updating, Troubleshooting) pour décrire le tray et `--tray`.
