# Empire Event Tracker
Site communautaire statique, en français. 38 sessions, 12 catégories (14 variantes), novembre 2026 à janvier 2027.

## GitHub Pages
1. Décompresser le ZIP.
2. Créer un dépôt GitHub et importer tous les fichiers à sa racine (index.html doit être à la racine).
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. Ouvrir l'adresse indiquée par GitHub Pages après déploiement.

Le site fonctionne également en ouvrant index.html directement. Aucune installation ni clé API.

## Données
Modifier data/events.json puis recopier son tableau dans js/data.js après `window.EVENTS=`. Les dates sont au format AAAA-MM-JJ. La fin est considérée exclusive à minuit, heure locale du navigateur, faute d'horaires officiels. Les statuts sont indicatifs. Les images sont chargées localement si présentes, sinon depuis les URL fournies, avec un symbole de remplacement en cas d'échec. Les illustrations appartiennent à Goodgame Studios. Ce projet n'est pas officiel.
