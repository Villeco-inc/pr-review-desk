# PR Review Desk

## Règle de travail

Ne jamais modifier `main` dans le clone qui sert le Desk (celui que `start.sh` et le tray utilisent). Travailler dans un worktree (ou un autre clone). Si tu changes de branche dans ce clone, reviens sur `main`, propre, avant de partir.

Pourquoi : le tray refuse de se mettre à jour si le clone est modifié ou n'est pas sur `main`. Un clone sali ou changé de branche bloque la mise à jour du Desk.

## Tests

- `npm test` : serveur et client.
- `swift test --package-path tray` : l'app de la barre de menus.
