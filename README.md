# Welcome — dépôt réservé

Ce dépôt contient actuellement uniquement ce fichier README et ne comprend pas de code d’application à lancer.

## Recommandation
- Conserver ce dépôt tant que son rôle n’a pas été confirmé.
- Ne pas le publier comme site fini dans son état actuel.
- Si ce dépôt était un essai ou un doublon, comparer son historique avec les autres dépôts avant de l’archiver.

Ce dépôt est distinct de `Welcom` (sans le « e » final) : ne pas les confondre ni les supprimer automatiquement.

## Programme de revue qualité

Le dépôt possède maintenant un contrôle statique commun, exécuté à chaque pull request, sur les commits de `main` et chaque semaine. Lance `python tools/review_errors.py --json quality-report.json` pour produire un rapport. Voir [QUALITY_REVIEW.md](QUALITY_REVIEW.md) pour les contrôles et leurs limites.
