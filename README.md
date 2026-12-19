# TP Docker — WordPress et MySQL

**Khawla Janati — Bachelor 3 ASRBD, EPSI Balma — 2026-2027**

Ce TP porte sur le déploiement d'une application WordPress avec MySQL, la personnalisation d'une image Docker et l'orchestration avec Docker Compose.

## Organisation du rendu

| Partie | Documentation et fichiers |
| --- | --- |
| Niveau 1 — Novice | [README du niveau 1](niveau1/README.md) |
| Niveau 2 — Engineer | [README du niveau 2](niveau2/README.md) · [Dockerfile](niveau2/Dockerfile) |
| Niveau 3 — Architect | [README du niveau 3](niveau3/README.md) · [Docker Compose](niveau3/docker-compose.yml) · [Variables d'exemple](niveau3/.env.example) |

**[Consulter le compte rendu complet avec les captures et les erreurs rencontrées (PDF)](Compte_rendu_TP_Docker_Khawla_Janati_complet.pdf)**

## Résultats des trois niveaux

- **Niveau 1 :** réseau dédié, déploiement WordPress et MySQL en CLI, volumes persistants, installation du site et création de l'article « Découvrir Docker ». L'article reste présent après recréation des conteneurs.
- **Niveau 2 :** image WordPress personnalisée, Healthcheck, redémarrage automatique, limite mémoire de 512 Mio et inspection du réseau. Les identifiants sont stockés localement dans un fichier `.env` exclu de Git.
- **Niveau 3 :** déploiement des trois services par Compose, volumes externes réutilisés, phpMyAdmin sur le port 8081, MySQL non publié sur l'hôte. La limite mémoire de WordPress est intégrée à Compose.

## Lancer le niveau 3 sur un environnement neuf

Prérequis : Docker et Docker Compose V2. Depuis la racine du dépôt, construire l'image personnalisée, créer les ressources externes si elles n'existent pas puis préparer les variables :

```bash
docker build -t wordpress-custom:latest niveau2
docker network create wordpress-net
docker volume create mysql-data
docker volume create wordpress-data
cd niveau3
cp .env.example .env
nano .env
```

Remplacer les valeurs fictives par des identifiants locaux avant le démarrage (ne jamais publier le fichier `.env`). Sur un environnement contenant déjà les données du TP, conserver les identifiants et volumes existants.

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
docker stats --no-stream
docker network inspect wordpress-net
```

- WordPress : http://localhost:3000
- phpMyAdmin : http://localhost:8081
- MySQL : accessible sur le réseau interne à l'adresse `mysql:3306`.

Pour arrêter la stack sans supprimer les volumes :

```bash
docker compose down
```

## Difficultés rencontrées

Pendant le TP, j'ai rencontré un système de fichiers WSL en lecture seule, une erreur de configuration Git, un problème de résolution DNS, l'absence de Docker Compose V2, une erreur de connexion à phpMyAdmin et une erreur liée au swap lors de la limitation de la mémoire. Les corrections et leurs preuves sont présentées dans le compte rendu.

## Vérification finale

Le site WordPress est fonctionnel et l'article est toujours disponible après la recréation du conteneur. La limite mémoire de 512 Mio est conservée. L'historique des commits permet de retrouver les différentes étapes du TP.
