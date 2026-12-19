# Stonks Valley

Jeu de plateau économique sur le thème de la tech, jouable à plusieurs dans le navigateur : on achète des parts d'entreprises tech parodiques, on encaisse les redevances quand les autres tombent sur ses villes, on force des enchères et on ruine ses amis.

En ligne sur [jeu.tortuebox.fr](https://jeu.tortuebox.fr).

![Plateau en cours de partie](docs/images/plateau.jpg)

## Le jeu

- **3 façons de jouer** : en ligne avec ses amis (chacun sur son appareil, avec un code de salon), à plusieurs sur le même écran, ou en solo contre 1 à 5 bots.
- **Plateau 3D de 80 cases en spirale** : un anneau extérieur de 6 régions du monde (48 cases), puis un anneau intérieur surélevé de hubs tech (32 cases), et la Tour de la Bourse au centre.
- **16 entreprises parodiques** (Nvidio, Appel, Macrosoft, Gogol, Tesler...) vendues en pourcentages : chaque ville a son stock, on en achète jusqu'à 30 % par tour.
- **Redevances** : chaque ville porte le logo d'une entreprise tiré au hasard en début de partie. Le visiteur paie le plus gros détenteur de cette entreprise, et le bâtiment de la ville grandit avec son pourcentage (5 paliers, jusqu'au monopole à 100 %).
- **Enchères forcées, cartes Atout, Actu Tech, Krach, prêts, alliances et chat** (public, privé, groupes).
- **Deux modes de victoire** : Classique (dernier joueur en jeu) ou Chrono (plus gros patrimoine à la fin du temps).

Les règles complètes sont dans [docs/02-game-design.md](docs/02-game-design.md).

### Accueil

On choisit son mode de jeu, et on peut se connecter pour garder ses points et ses objets d'une partie à l'autre.

![Écran d'accueil](docs/images/accueil.jpg)

### Acheter des parts

Sur une ville, le joueur actif voit le stock de la case, le prix et ce que chaque entreprise rapporte à chaque passage, puis choisit ses pourcentages au curseur.

![Panneau d'achat de parts](docs/images/achat.jpg)

### Les bâtiments

Chaque ville affiche le logo de son entreprise de redevance, et son bâtiment grandit avec le pourcentage du plus gros détenteur : gratte-ciel pour les villes, campus pour les hubs.

![Bâtiments sur le plateau](docs/images/batiments.jpg)

### Enchères

Sur une case Enchères, le joueur met jusqu'à 5 % d'une action d'un adversaire aux enchères. Tout le monde (sauf le vendeur) enchérit pendant 30 secondes ; sans offre, la banque rachète.

![Écran des enchères](docs/images/encheres.jpg)

### Tour de la Bourse

Les 16 entreprises sont réparties en 4 marchés dont les tendances (de -30 à +30 %) changent à chaque tour du plateau et font varier les redevances. Les pertes du Krach et des cartes Actu remplissent la cagnotte du centre.

![Bandeau de la Bourse](docs/images/bourse.jpg)

### Mon pion

Les points gagnés en ligne s'échangent contre des objets pour habiller son pion (chapeau, tête, corps, jambes).

<p>
  <img src="docs/images/garage.jpg" alt="Personnalisation du pion" width="68%">
  <img src="docs/images/mobile.jpg" alt="Le jeu sur téléphone" width="28%">
</p>

Le jeu s'installe aussi comme une application (PWA) et se joue sur téléphone, avec le panneau de jeu en tiroir sous le plateau.

## Architecture

Monorepo pnpm en TypeScript.

```mermaid
flowchart LR
  subgraph Navigateur
    C["apps/client<br/>React + three.js"]
  end
  subgraph Serveur["Serveur Node"]
    S["apps/server<br/>Socket.IO, salons,<br/>comptes, sauvegardes"]
  end
  E["packages/engine<br/>règles du jeu, bots"]
  SH["packages/shared<br/>protocole, cosmétiques"]
  C -- "solo / même écran" --> E
  C <-- "en ligne (Socket.IO)" --> S
  S --> E
  C -.-> SH
  S -.-> SH
  S --> D[("DATA_DIR<br/>profiles.json<br/>games.json")]
```

| Dossier | Rôle |
|---|---|
| `packages/engine` | Règles pures et déterministes (`applyAction`), hasard seedé, bot, données d'équilibrage (`src/data/*.json`) |
| `packages/shared` | Types du protocole Socket.IO, chat, cosmétiques |
| `apps/server` | Serveur Node + Socket.IO : salons, minuteurs, comptes, sauvegarde des parties ; sert aussi le client construit |
| `apps/client` | Interface React 18 + zustand, plateau 3D three.js, sons et musique synthétisés, PWA |

En solo et sur le même écran, le moteur tourne directement dans le navigateur ; en ligne, le serveur applique les actions et gère le temps.

## Développement

```sh
corepack enable
pnpm install
pnpm test        # tests du moteur, du protocole et du serveur
pnpm typecheck
```

Pour jouer en local avec rechargement à chaud :

```sh
pnpm --filter @stonks/server dev   # serveur sur :3000
pnpm dev                           # client Vite (proxy /socket.io vers :3000)
```

Pour servir la version construite :

```sh
pnpm build
pnpm --filter @stonks/server start   # http://localhost:3000
```

Documentation de conception dans [docs/](docs/README.md) : recherche, game design, plan d'action et déploiement.

## Déploiement sur le NAS

Guide pas à pas : [docs/04-deploiement.md](docs/04-deploiement.md).

Chaque merge sur `main` publie l'image `ghcr.io/rycrem/stonks-valley:latest` (amd64 et arm64). Au démarrage, le conteneur récupère aussi la dernière version de `main` depuis GitHub et la construit (`AUTO_UPDATE=1`, voir `scripts/start.sh`) : un `docker compose restart stonks-valley` suffit pour mettre à jour.

### Variables d'environnement

| Variable | Rôle |
|---|---|
| `ADMIN_PASSWORD` | Mot de passe du compte admin. Le pseudo admin (`ADMIN_USER`, par défaut `Rycrem`) ne peut être créé qu'avec ce mot de passe. Sans cette variable, le pseudo reste réservé. |
| `PUBLIC_URL` | Adresse du site, utilisée dans les liens de réinitialisation (`https://jeu.tortuebox.fr`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | Envoi des e-mails "mot de passe oublié". Facultatif : sans SMTP, l'admin réinitialise les mots de passe à la main. |
| `AUTO_UPDATE` | `1` (défaut) : mise à jour depuis git au démarrage ; `0` : version de l'image |
| `SAVE_GAMES` | `1` (défaut) : les parties en cours sont sauvegardées dans `DATA_DIR/games.json` et reprennent après un redémarrage ou une pause (24 h max) ; `0` : désactivé |
| `GIT_REPO`, `GIT_BRANCH` | Source de la mise à jour (défaut : ce dépôt, `main`) |
| `DATA_DIR` | Dossier des profils et des parties sauvegardées (`/data` dans l'image) |

Les captures d'écran de ce README sont dans `docs/images/`.
