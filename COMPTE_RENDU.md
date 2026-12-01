# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** G2  ·  **Membres :** Oussama Banani  ·  **Date :** 30/11/2026

**Dépôt de test :** https://github.com/bananioussama/tp7

> Les parties marquées **[à compléter]** demandent GitHub (runs, liens, tag) ou le second PC du groupe.
> Le reste a été exécuté et les sorties collées ci-dessous sont réelles.

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la **racine du dépôt** et non dans `TP/TP7/.github/workflows/`. Dans le dépôt du groupe, le projet reste dans `TP/TP7` : c'est pour cela que le workflow y fixe `defaults.run.working-directory: TP/TP7`.

Dans le dépôt de test https://github.com/bananioussama/tp7, le contenu de `TP7` est directement à la racine. Le workflow utilise donc `working-directory: .`, et les chemins `TP/TP7/...` deviennent `requirements.txt`, `models/` et `data/sensors.csv`. `tests/test_ci.py` accepte les deux cas.

Dernière ligne de `python -m pytest` après la mise en place :

```
======================= 50 passed, 4 warnings in 44.02s =======================
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: requirements.txt
      - run: pip install -r requirements.txt && pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset && python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            models/
            data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run dans le dépôt de test :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/bananioussama/tp7/actions/runs/46402907347 (run #1, déclenché par le push sur `main`, commit `ddff2e1`) |
| durée | 2 min 29 s au total : `test` 1 min 25 s, puis `image` 56 s |
| résultat dans le dépôt de test | **vert**. Le code poussé contenait déjà le sprint 2, donc aucun test n'échoue. Les lignes ci-dessous décrivent le run rouge attendu avant le sprint 2. |
| étape en échec | `python -m pytest` (avant le sprint 2, `mean_shift` renvoie 0 et le middleware n'écrit rien) |
| étapes et job « skipped » | le job `image` en entier (`needs: test` ; si `test` est rouge, `image` ne démarre pas), ainsi que l'upload de l'artefact après l'échec de pytest |
| tests en échec (journal de l'étape rouge) | `test_monitoring.py` : journal des requêtes, compteurs `/stats`, journal des prédictions, dérive (`test_hotter_machines_drift_on_temperature_only`, `test_drift_command_exit_code`) |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

Rien : aucun workflow, aucun run. GitHub ne cherche les workflows que dans `.github/workflows/` à la racine du dépôt. Un dossier `.github` placé dans un sous-dossier est un dossier ordinaire et GitHub l'ignore. `tests/test_ci.py` le détecte : il cherche `ci.yml` à côté du `.git`.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Une CI rouge prouve qu'il y a au moins un problème : le code ne passe pas le lint, ne s'entraîne pas, casse un test ou l'image ne se construit plus. Fusionner fait entrer ce problème dans `main`, la branche dont partent tous les autres et à partir de laquelle on publie. Tout le monde hérite de l'erreur et le prochain tag `v*` peut publier une image cassée. La CI ne sert que si une PR rouge reste bloquée.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
api-1  | 2026-11-30 10:30:35,088 INFO GET /health 200 2.4 ms
api-1  | 2026-11-30 10:30:35,191 INFO GET /health 200 2.2 ms
api-1  | 2026-11-30 10:30:37,404 INFO POST /v1/predict 200 23.3 ms
```

Réponse de `GET /stats` après vos essais (`docker compose up -d`, 2 `/health` + 100 prédictions) :

```
{"requests":102,"errors":0,"mean_latency_ms":56.6,"by_status":{"200":102}}
```

Les tableaux de dérive ci-dessous sont issus de `docker compose exec api python -m maintai.drift`. On obtient les mêmes valeurs qu'avec l'API lancée par uvicorn sur le PC.

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | 50 relevés : temperature_c 0.02, vibration_mm_s 0.06, load_pct 0.02, runtime_hours 0.12, « Pas de dérive. » | 0 |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | 100 relevés : **temperature_c 0.76 DÉRIVE**, vibration_mm_s 0.03, load_pct 0.04, runtime_hours 0.13 | 1 |

Le nombre d'alertes passe de 10 à 19 pour 50 relevés : le modèle réagit aux machines plus chaudes, mais seul le journal des prédictions montre que les **entrées** ont changé.

Le run après le sprint 2 : https://github.com/bananioussama/tp7/actions/runs/46412200160 (run #2, push sur `main`), 2 min 28 s, **vert**. Les jobs `test` et `image` sont réussis, et « Publier l'image » est *skipped* parce qu'il n'y a pas de tag. En local aussi, `ruff check` donne « All checks passed! » et `pytest` donne 50 passed.

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») **[à compléter après `git tag v0.5.0 && git push origin v0.5.0`]** :

```
ghcr.io/<compte-en-minuscules>/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` **[à compléter]** :

```
(collez ici)
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | attendu : `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://<IP>:8501` | … |
| `simulate --url ... --hotter 15` | `http://<IP>:8000` | … |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement **[à compléter]** :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Au sprint 2, le journal mélangeait 50 relevés normaux et 50 relevés plus chauds : la moyenne n'augmentait que d'environ 7,5 °C, d'où un écart de 0,76 σ. Sur le PC de déploiement, le journal `logs/` part de zéro et ne contient que des relevés à +15 °C. La moyenne monte donc de 15 °C, soit environ 1,5 σ (σ ≈ 10 °C). L'écart mesure la moyenne de **tout** le journal : il dépend de la part de relevés dérivés, pas seulement de leur intensité.

Mise à jour puis retour arrière **[à compléter]** :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/<compte>/maintai:v0.5.0` | 0.5.0 | |
| version 2 | `ghcr.io/<compte>/maintai:v0.5.1` | 0.5.1 | |
| retour arrière | `ghcr.io/<compte>/maintai:v0.5.0` | 0.5.0 | quelques secondes (image déjà en cache) |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, `compose.yaml` (celui de `deploy/`), un `.env` (`MAINTAI_IMAGE`, `MAINTAI_API_KEY`), `models/` et `data/` (l'artefact `maintai-modele` de la CI), et l'accès réseau à ghcr.io.
Il n'y a **pas** de Python, de code source, de dépôt Git, de `requirements.txt`, d'étape de build ni de secret GitHub. La clé API n'est que dans `.env`, jamais dans l'image.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | Nos PC, les runners GitHub, n'importe quelle machine avec Docker | Un cluster Kubernetes (sur site ou dans le cloud) | Le cloud Azure (calcul et stockage managés) |
| Ce qu'il faut installer ou payer | Outils gratuits et open source. Minutes Actions gratuites pour un dépôt public, ghcr.io | Un cluster Kubernetes, l'installation et la maintenance de Kubeflow : beaucoup de travail d'exploitation | Un abonnement Azure, payé à l'usage (calcul, stockage, endpoints). Rien à installer |
| Suivi des expériences | MLflow (runs, paramètres, métriques, modèles), DVC pour les données | Kubeflow Pipelines (artefacts, métadonnées), Katib pour les hyperparamètres. MLflow peut s'y brancher | Jobs et expériences intégrés (compatibles MLflow), registre de modèles et de données |
| Pipeline d'entraînement planifié | À faire soi-même : workflow `schedule:` dans Actions ou cron, limité par les runners | Natif : pipelines en DAG, exécutions récurrentes, chaque étape dans un conteneur | Natif : pipelines Azure ML, planifications, déclencheurs |
| Mise en service du modèle | Image Docker + `docker compose` sur une machine. Mise à jour et retour arrière en changeant le tag | KServe : autoscaling, canary, plusieurs modèles | Managed online endpoints : autoscaling, déploiement bleu/vert, authentification |
| Surveillance | Fait main : logs, `/stats`, `drift.py`, `/health` | Prometheus/Grafana à brancher, détection de dérive à ajouter | Azure Monitor / Application Insights, surveillance de la dérive des données intégrée |
| Quand ça vaut la complexité | Petite équipe, un modèle, une ou deux machines, budget nul | Plusieurs équipes et modèles, besoin de passer à l'échelle, Kubernetes déjà en place, refus du cloud imposé | Entreprise déjà sur Azure, besoin de scalabilité, de conformité et de services managés sans équipe d'exploitation |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Notre chaîne. Un seul modèle léger, peu de requêtes, une seule machine de déploiement : elle couvre tout (suivi, reproductibilité, tests, image testée, retour arrière en une ligne) sans coût ni cluster à maintenir.
Je changerais d'avis si MaintAI devait servir des dizaines de sites ou de modèles (un par type de machine), réentraîner automatiquement sur des données qui arrivent en continu, ou garantir une disponibilité et une montée en charge que `docker compose` sur un seul PC ne peut pas offrir.
Le choix serait alors Azure ML si l'entreprise est déjà sur Azure et sans équipe Kubernetes, et Kubeflow si elle a déjà un cluster et veut rester indépendante d'un fournisseur.

## 6. Décision : l'ADR 006

Voir `docs/adr/006-deploiement.md`. En deux phrases :

La CI publie l'image `ghcr.io/<compte>/maintai:<tag>` pour chaque tag `v*`, seulement après des tests verts. Le PC de déploiement la télécharge via `deploy/compose.yaml`, et le modèle et les données arrivent à part (artefact de la CI, montés en volumes) avec la clé dans `.env`.
Pour revenir en arrière, on remet l'ancien tag dans `MAINTAI_IMAGE` puis on lance `docker compose up -d`. L'ancienne image est toujours sur ghcr.io, donc rien n'est reconstruit.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   À chaque push et PR, sur une machine neuve, elle vérifie que les dépendances s'installent, que le code passe `ruff`, que les données se génèrent et que le modèle s'entraîne, que les tests passent et que l'image Docker se construit.
   Elle ne vérifie pas ce que les tests ne couvrent pas. Elle ne dit rien de la qualité du modèle sur les vraies données ni de la dérive en production. Elle ne teste ni le déploiement réel (réseau, `.env`, volumes du PC cible) ni la tenue en charge.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Une image publiée est une version que l'on peut déployer : elle doit être volontaire, nommée et stable (`v0.5.0`), pour savoir exactement ce qui tourne et pouvoir y revenir. Publier à chaque push remplirait le registre d'images intermédiaires sans nom lisible et pourrait mettre en ligne du code non relu.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   De `secrets.GITHUB_TOKEN`, un jeton que GitHub crée automatiquement pour chaque run et qui expire à la fin du job. Ses droits sont ceux déclarés dans `permissions:` (`packages: write` pour pousser sur ghcr.io). GitHub le masque dans les journaux.
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le troisième, le modèle : le journal des prédictions (`logs/predictions.jsonl`) analysé par `python -m maintai.drift`. Il compare les entrées reçues aux données d'entraînement. Le service (`/health`) et les requêtes (codes, durées, `/stats`) restent normaux quand le modèle se trompe. Il faudrait aussi comparer, plus tard, les prédictions aux pannes réellement observées.

## 8. Le rendu Git **[à compléter]**

- Dépôt de test : https://github.com/bananioussama/tp7 (le projet est à la racine du dépôt, donc `working-directory: .` dans `ci.yml`)
- Run de la CI sur `main` : https://github.com/bananioussama/tp7/actions/runs/46402907347 (vert, environ 2 min 30 s). Le job `test` (ruff, entraînement, pytest, artefact) et le job `image` (`docker build`) sont réussis. La publication de l'image est « skipped » : pas de tag `v*`.
- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? non : ils sont tous dans `.gitignore` (ainsi que `.venv/`, `mlflow.db`, `mlruns/`).

## 9. Ce qui reste flou

…
