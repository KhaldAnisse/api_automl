# TP : une API de suivi pour vos simulations AutoML

Cette API enregistre et expose toutes les informations d'un projet AutoML :

| Ressource | Contenu |
|---|---|
| `databases` | Sources de données utilisées (type, URI, dimensions, cible) |
| `simulations` | Une recherche AutoML : tâche, métrique, moteur, statut |
| `runs` | Un essai : algorithme, hyperparamètres, métriques, durée |
| `models` | Un modèle ONNX issu d'un run : staging, production ou archivé |

`GET /summary` donne la vue d'ensemble et `GET /system/database` l'état de la base interne.

Les simulations tournent en local (`simulate.py`). L'API reste légère et tient dans une offre gratuite.

## Lancer en local avec Docker Desktop

Démarrez Docker Desktop, puis ouvrez un terminal dans ce dossier. Les commandes sont les mêmes sous Windows, macOS et Linux.

```bash
docker compose up -d --build             # API + PostgreSQL
docker compose run --rm simulation       # 20 essais AutoML
docker compose run --rm tests            # tests
```

Documentation interactive : http://localhost:8000/docs. Cliquez sur « Authorize » et saisissez la clé `cle-locale`.

| Besoin | Commande |
|---|---|
| Changer le nombre d'essais | `docker compose run --rm simulation python simulate.py --trials 50` |
| Voir les erreurs de l'API | `docker compose logs -f api` |
| Arrêter en gardant les données | `docker compose down` |
| Repartir d'une base vide | `docker compose down -v` |

L'API redémarre seule quand vous modifiez un fichier de `app/`. Si le port 8000 est pris, créez un fichier `.env` contenant `API_PORT=8080`.

## Déployer gratuitement (Neon + Render)

1. **Neon** : créez un projet et copiez la chaîne de connexion `postgresql://...`.
2. **GitHub** : poussez ce dossier à la racine d'un dépôt. N'y mettez jamais la chaîne de connexion.
3. **Render** : New > Blueprint, choisissez le dépôt. `render.yaml` est détecté. Collez l'URL Neon dans `DATABASE_URL`.
4. Récupérez la valeur générée de `API_KEY` dans l'onglet Environment.
5. Testez `https://VOTRE-SERVICE.onrender.com/health`. Le premier appel après une veille prend environ une minute.

## Envoyer les simulations locales vers l'API en ligne

```bash
docker compose run --rm --no-deps -e API_URL=https://VOTRE-SERVICE.onrender.com -e API_KEY=VOTRE_CLE simulation
```

## Déployer la même API sur Cloud Run (carte bancaire exigée)

```bash
gcloud run deploy automl-api --source . --region europe-west1 \
  --allow-unauthenticated --max-instances 1 \
  --set-env-vars "API_KEY=...,DATABASE_URL=..."
gcloud run services delete automl-api --region europe-west1   # après le TP
```

En production, utilisez Secret Manager plutôt que `--set-env-vars`.

## Limites assumées

- La lecture et la prédiction sont publiques, l'écriture exige la clé `X-API-Key`. N'enregistrez pas de données sensibles.
- Une seule clé pour tous : la gestion des utilisateurs est une extension possible.
- Les tables sont créées au démarrage. Pour faire évoluer le schéma, ajoutez Alembic.
- Le modèle est limité à 10 Mo et stocké en base, car le disque d'un service Render gratuit est effacé à chaque redémarrage.
