# Exercice : dockeriser une application complète

## Objectif
Vous recevez une petite application de **boutique en ligne** déjà développée, en trois parties :

| Service | Technologie | Rôle |
|---|---|---|
| `db` | PostgreSQL 15 | stocke la table `produits` |
| `backend` | Python + FastAPI | API qui lit et écrit dans la base (`/api/produits`, `/api/health`) |
| `frontend` | React + TypeScript, servi par nginx | page web qui affiche les produits et permet d'en ajouter |

**Vous n'avez pas à écrire de code applicatif.** Votre travail porte uniquement sur Docker :
- **Exercice 1** : écrire les 3 `Dockerfile`, construire les images et lancer les containers « à la main » avec `docker run` ;
- **Exercice 2** : remplacer toutes ces commandes par un seul fichier `docker-compose.yml`.

```
  Navigateur
      │  http://localhost:8080
      ▼
┌──────────────┐  /api/...   ┌──────────────┐   SQL    ┌──────────────┐
│   frontend   │ ──────────► │   backend    │ ───────► │      db      │
│ nginx :80    │             │ uvicorn :8000│          │ postgres:5432│
└──────────────┘             └──────────────┘          └──────────────┘
        └──────────── même réseau Docker ───────────────────┘
```

Le navigateur ne parle qu'au frontend. C'est nginx, **à l'intérieur** du container frontend, qui transmet les requêtes `/api/...` au container `backend`, qui lui-même interroge le container `db`.

---

## Contenu du dossier

```
boutique/
├── db/
│   ├── init/01_init.sql      # fourni : création et remplissage de la table produits
│   └── Dockerfile            # À COMPLÉTER
├── backend/
│   ├── main.py               # fourni : l'API FastAPI
│   ├── requirements.txt      # fourni : dépendances Python
│   └── Dockerfile            # À COMPLÉTER
├── frontend/
│   ├── src/ ...              # fourni : l'application React
│   ├── package.json          # fourni : dépendances Node
│   ├── nginx.conf            # fourni : configuration du serveur web
│   └── Dockerfile            # À COMPLÉTER
└── docker-compose.yml        # À COMPLÉTER (exercice 2)
```

Chaque fichier à compléter contient des commentaires `TODO` qui indiquent quelle instruction écrire. Le tableau des mots-clefs du Dockerfile se trouve dans le chapitre [6. Créer une image](../06_image_build.md).

Avant de commencer, placez-vous dans le dossier de l'application :
```bash
cd docker_virtualisation/exercice/boutique
```

---

# Exercice 1 : trois Dockerfiles, trois containers

## Étape 0 : créer un réseau Docker
Les trois containers doivent pouvoir se joindre **par leur nom**. Sur le réseau par défaut, ce n'est pas possible ; on crée donc un réseau dédié :

```bash
docker network create boutique_net
```

---

## Étape 1 : la base de données

### 1.1 Compléter `db/Dockerfile`
Trois instructions suffisent : l'image de base, une variable d'environnement, une copie de fichiers.

<details>
<summary>Indice : où copier le script SQL ?</summary>

L'image officielle `postgres` exécute automatiquement, au **premier** démarrage, tous les fichiers `.sql` présents dans `/docker-entrypoint-initdb.d/`. C'est ce mécanisme qu'utilise déjà le `docker-compose.yml` du dossier `postgresql/` (avec un volume, au lieu d'une copie dans l'image).
</details>

### 1.2 Construire et lancer
```bash
docker build -t boutique-db ./db

docker run -d --name db --network boutique_net \
  -e POSTGRES_PASSWORD=postgres \
  boutique-db
```

### 1.3 Vérifier
```bash
docker logs db
docker exec -it db psql -U postgres -d boutique -c "SELECT * FROM produits;"
```
Vous devez voir 8 produits.

**Questions**
1. Pourquoi le mot de passe est-il passé avec `-e` au lancement plutôt qu'écrit dans le Dockerfile ?
2. On n'a pas utilisé `-p 5432:5432`. Le backend pourra-t-il quand même joindre la base ? Et vous, depuis le terminal du Codespace, avec `psql -h localhost` ?

---

## Étape 2 : le backend

### 2.1 Compléter `backend/Dockerfile`
Suivez l'ordre des `TODO`. L'API se configure avec les variables d'environnement suivantes (voir le début de `main.py`) :

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `DB_HOST` | adresse du serveur PostgreSQL | `localhost` |
| `DB_PORT` | port | `5432` |
| `DB_USER` | utilisateur | `postgres` |
| `DB_PASSWORD` | mot de passe | `postgres` |
| `DB_NAME` | nom de la base | `boutique` |

<details>
<summary>Indice : la commande de démarrage</summary>

En ligne de commande, on lancerait l'API ainsi :
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```
Dans un Dockerfile, on l'écrit sous forme de liste avec `CMD ["programme", "argument1", "argument2", ...]`.
</details>

### 2.2 Construire et lancer
```bash
docker build -t boutique-backend ./backend

docker run -d --name backend --network boutique_net \
  -e DB_HOST=db \
  -p 8000:8000 \
  boutique-backend
```

### 2.3 Vérifier
```bash
curl http://localhost:8000/api/health
curl http://localhost:8000/api/produits
```
`/api/health` doit répondre `"base_de_donnees":"ok"`. Vous pouvez aussi ouvrir le port 8000 dans l'onglet **Ports** du Codespace et ajouter `/docs` à l'URL : FastAPI génère une page pour tester l'API.

### 2.4 Expériences
1. **Mauvaise adresse de base** : supprimez le container (`docker rm -f backend`), relancez-le avec `-e DB_HOST=localhost`, puis appelez `/api/health`. Que se passe-t-il ? Pourquoi `localhost` ne désigne-t-il pas la base ? Relancez ensuite avec `DB_HOST=db`.
2. **Le cache des couches** : ajoutez un commentaire dans `main.py`, puis reconstruisez l'image. Quelles étapes affichent `CACHED` ? Pourquoi a-t-on copié `requirements.txt` **avant** `main.py` ?

**Questions**
3. Pourquoi uvicorn doit-il écouter sur `0.0.0.0` et non sur `127.0.0.1` dans un container ?
4. Comment le container `backend` trouve-t-il l'adresse IP du container `db` ?

---

## Étape 3 : le frontend

Une application React doit d'abord être **compilée** (avec Node), puis les fichiers produits (HTML, JS, CSS) sont **servis** par un serveur web (nginx). Node n'est plus utile une fois la compilation terminée.

On utilise donc un **build multi-étapes** (multi-stage build) : un seul Dockerfile avec deux `FROM`.

```dockerfile
FROM image_de_compilation AS build     # étape 1 : on compile
...
FROM image_finale                      # étape 2 : on repart d'une image propre
COPY --from=build /chemin/des/fichiers/compilés /destination
```
Seule la **dernière** étape constitue l'image finale : tout ce qui a été installé dans l'étape `build` (Node, `node_modules`...) est abandonné.

### 3.1 Créer `frontend/.dockerignore`
Comme un `.gitignore`, ce fichier liste ce que `COPY` doit ignorer. Créez-le avec :
```
node_modules
dist
```
Ainsi, si quelqu'un a lancé `npm install` sur sa machine, ses fichiers ne seront pas copiés dans l'image (ils seraient lourds et parfois incompatibles avec Linux Alpine).

### 3.2 Compléter `frontend/Dockerfile`
Suivez les `TODO`. Lisez aussi les commentaires de `nginx.conf` : ils expliquent où ce fichier doit être copié et pourquoi le container du backend doit s'appeler `backend`.

### 3.3 Construire et lancer
```bash
docker build -t boutique-frontend ./frontend

docker run -d --name frontend --network boutique_net \
  -p 8080:80 \
  boutique-frontend
```

### 3.4 Vérifier
Ouvrez le port **8080** dans l'onglet **Ports** du Codespace (*Open in Browser*), comme pour pgAdmin au chapitre [7](../07_docker_compose.md). Vous devez voir les deux pastilles vertes « API connectée » et « Base de données connectée », la liste des produits, et pouvoir ajouter un produit.

**Questions**
5. Comparez les tailles avec `docker images` : `boutique-frontend` et `node:20-alpine`. Que contient (et ne contient pas) l'image finale ?
6. Le navigateur appelle `/api/produits` sur le port 8080, pas sur le port 8000. Qui transmet la requête au backend ?

---

## Nettoyage de l'exercice 1
```bash
docker rm -f frontend backend db
docker network rm boutique_net
```
Relancez maintenant `docker ps` : plus rien ne tourne. Vous avez tapé une dizaine de commandes pour démarrer l'application, et il faudrait toutes les retaper la prochaine fois... C'est le problème que résout Docker Compose.

---

# Exercice 2 : tout lancer avec Docker Compose

## 2.1 Compléter `docker-compose.yml`
Le fichier contient déjà les trois services et des `TODO`. Traduisez les options des commandes `docker run` de l'exercice 1 en YAML :

| Commande `docker run` | Équivalent dans `docker-compose.yml` |
|---|---|
| `docker build ./db` | `build: ./db` |
| `-e VARIABLE=valeur` | `environment:` |
| `-p 8080:80` | `ports:` |
| `-v volume:/chemin` | `volumes:` |
| `--name db` | le **nom du service** (`db:`) |
| `docker network create ...` | rien : Compose crée un réseau commun automatiquement |
| lancer `db` avant `backend` | `depends_on:` |

Pour la syntaxe, reprenez le `docker-compose.yml` du chapitre [7. Docker Compose](../07_docker_compose.md).

> Contrairement au chapitre 7, ne mettez pas de ligne `version:` en haut du fichier : elle est obsolète avec les versions récentes de Docker Compose (elle provoque seulement un avertissement).

## 2.2 Lancer l'application
```bash
docker compose up -d --build
```
- `-d` : en arrière-plan ;
- `--build` : reconstruire les images si un Dockerfile ou le code a changé.

> `docker compose` (avec un espace) est la syntaxe actuelle. L'ancienne commande `docker-compose` (avec un tiret), utilisée au chapitre 7, fonctionne aussi.

## 2.3 Vérifier
```bash
docker compose ps          # état des 3 services
docker compose logs backend
docker compose logs -f     # suivre tous les logs en direct (Ctrl + C pour quitter)
```
Puis ouvrez le port 8080 comme à l'étape 3.4 et **ajoutez un produit**.

## 2.4 Tester la persistance
```bash
docker compose down        # arrête et supprime les containers
docker compose up -d       # les recrée
```
Le produit ajouté est-il toujours là ? Recommencez avec :
```bash
docker compose down -v
docker compose up -d
```
Que s'est-il passé ? Le script `01_init.sql` a-t-il été réexécuté ?

**Questions**
7. Dans `docker-compose.yml`, pourquoi `DB_HOST` vaut-il `db` ?
8. Pourquoi le service `db` n'a-t-il pas de section `ports` ? Quel est l'intérêt pour la sécurité ?
9. `depends_on` garantit que le container `db` est **démarré** avant le backend. Garantit-il que PostgreSQL est **prêt** à accepter des connexions ? (Regardez `docker compose logs db` juste après un `up`.)

---

## Bonus

### Bonus 1 : attendre que la base soit vraiment prête
Ajoutez un `healthcheck` au service `db`, qui utilise la commande `pg_isready -U postgres -d boutique`, puis faites dépendre le backend de l'état **healthy** de la base :
```yaml
depends_on:
  db:
    condition: service_healthy
```
Vérifiez avec `docker compose ps` : la colonne STATUS affiche `(healthy)`.

### Bonus 2 : sortir les mots de passe du fichier
Créez un fichier `.env` à côté de `docker-compose.yml` :
```
POSTGRES_PASSWORD=un_mot_de_passe_solide
```
puis utilisez `${POSTGRES_PASSWORD}` dans `docker-compose.yml` (pour `db` **et** pour `backend`). Pourquoi ne faut-il pas commiter ce fichier `.env` dans Git ?

---

## Dépannage

| Symptôme | Piste |
|---|---|
| `Bind for 0.0.0.0:8000 failed: port is already allocated` | Un autre container utilise déjà ce port : `docker ps`, puis `docker rm -f <nom>` ou `docker compose down`. |
| `Conflict. The container name "/db" is already in use` | Le container de l'essai précédent existe encore : `docker rm -f db`. |
| Le frontend s'arrête aussitôt, `docker logs frontend` affiche `host not found in upstream "backend"` | nginx ne trouve pas le backend : il doit être lancé **avant**, s'appeler `backend` et être sur le même réseau. |
| `/api/health` affiche une base injoignable | Vérifier `DB_HOST`, que `db` tourne (`docker ps`) et que les deux containers sont sur le même réseau. |
| `relation "produits" does not exist` | Le script d'init n'a pas été exécuté : il ne tourne qu'avec un volume **vide**. `docker compose down -v` puis `up`. |
| La page s'affiche mais l'ancienne version reste | Oubli de `--build` : `docker compose up -d --build`. |

---

## Correction
Une correction est disponible dans le dossier [correction/](correction/) : les trois `Dockerfile`, le `.dockerignore` du frontend et le `docker-compose.yml` (avec le bonus 1). Pour l'utiliser, copiez ces fichiers aux mêmes emplacements dans `boutique/`.
