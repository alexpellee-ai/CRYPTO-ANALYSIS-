ALTCOIN SEASON TERMINAL — VERSION IPHONE (PWA)

Important : cette version est une application Web progressive mobile. Elle fonctionne dans Safari et peut être ajoutée à l'écran d'accueil.

Pour l'ouvrir depuis un iPhone, les fichiers doivent être servis par une URL HTTPS. Un fichier ZIP ne peut pas, à lui seul, être installé comme application sur l'iPhone.

Mise en ligne la plus simple depuis iPhone :
1. Décompresse le ZIP dans l'app Fichiers.
2. Crée un compte GitHub si nécessaire.
3. Crée un dépôt public nommé altcoin-terminal.
4. Ajoute index.html, manifest.webmanifest et sw.js à la racine du dépôt via Safari/GitHub.
5. Dans Settings > Pages, active le déploiement depuis la branche main / root.
6. Ouvre l'URL GitHub Pages générée.
7. Dans Safari : bouton Partager > Sur l'écran d'accueil.

Utilisation :
- Colle ta clé CoinGecko Demo dans le champ.
- Lance l'analyse.
- L'analyse complète peut prendre plusieurs minutes : l'API gratuite impose des quotas.
- Les mises à jour horaires se font pendant que la page reste ouverte au premier plan.
- L'historique est stocké dans le stockage local Safari de cet appareil.

Sécurité :
La clé API est gardée en sessionStorage du navigateur, mais les appels CoinGecko sont effectués depuis le navigateur. Elle n'est pas envoyée à un serveur applicatif tiers, mais reste visible à un utilisateur ayant accès à la session et aux outils de développement du navigateur. Utilise une clé Demo dédiée et ne la partage pas.

Limites :
- Les exclusions de catégories ne sont pas toutes appliquées par catégories dans cette version mobile ; les exclusions par nom sont appliquées. Le classement peut donc contenir certains tokens enveloppés ou stakés mal catégorisés.
- Les alertes restent dans l'application ; aucune notification push n'est envoyée si Safari est fermé.
- La V2 iPhone est une version web/PWA, pas une application native publiée sur l'App Store.
