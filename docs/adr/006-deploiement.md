# ADR 006 : déployer MaintAI depuis une image publiée par la CI

Date : 30/11/2026 · Auteurs : [noms du groupe]

## Contexte
MaintAI doit tourner sur un PC de déploiement qui n'a ni Python, ni le code source, seulement Docker.
Il faut savoir quelle version tourne, la mettre à jour sans reconstruire sur place et revenir en arrière vite si une version est mauvaise.

## Options étudiées
1. **Copier le code et lancer `docker compose up --build` sur le PC de déploiement** : simple, mais il faut le code source et l'accès à PyPI sur la machine. Rien ne garantit que l'image construite là-bas est celle testée par la CI. Le retour arrière demande de reconstruire une ancienne version.
2. **Image publiée par la CI sur ghcr.io, modèle passé à part (retenue)** : la CI construit l'image après des tests verts et la publie pour chaque tag `v*`. Le PC de déploiement ne fait que la télécharger. Il faut un registre et un tag par version.
3. **Mettre le modèle dans l'image** : un seul objet à déployer, mais réentraîner oblige à refaire l'image. L'image devient lourde et on ne peut plus changer de modèle sans changer de code.

## Décision
Option 2. L'image `ghcr.io/<compte>/maintai:<tag>` n'est publiée que par le job `image` de la CI, sur un tag `v*`, après le job `test`.
Sur le PC de déploiement, `deploy/compose.yaml` télécharge l'image indiquée par `MAINTAI_IMAGE` dans `.env`, sans `build`.
Le modèle (`models/`) et les données de référence (`data/`) viennent de l'artefact `maintai-modele` du run de CI et sont montés en volumes (`models` en lecture seule).
La clé API reste dans `.env`, qui n'est jamais versionné.

**Retour arrière :** remettre l'ancien tag dans `MAINTAI_IMAGE`, puis `docker compose up -d`. L'ancienne image est déjà dans le registre (et souvent en cache local), donc le retour prend quelques secondes.

## Conséquences
- Ce qui tourne en production est exactement ce que la CI a testé. La version se lit dans `.env` et dans `/docs`.
- Le PC de déploiement n'a besoin que de Docker, de `compose.yaml`, de `.env`, de `models/` et de `data/`. Il n'a ni code, ni Python, ni secret dans Git.
- Image et modèle évoluent séparément. Il faut donc noter quelle version de modèle va avec quelle image : un modèle entraîné avec d'autres versions de bibliothèques peut ne plus se charger.
- Le paquet ghcr.io doit être public, sinon le PC de déploiement doit faire `docker login ghcr.io`.
- À surveiller : `/health` (service), `docker compose logs api` et `/stats` (requêtes), `python -m maintai.drift` (données). Les compteurs de `/stats` repartent à zéro à chaque redémarrage.
