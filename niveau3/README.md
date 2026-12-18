# Niveau 3 – Docker Compose

## Objectif
Automatiser le déploiement de WordPress, MySQL et phpMyAdmin avec Docker Compose.

## Services
- WordPress : port 3000, image personnalisée du niveau 2.
- MySQL : version 8.0.
- phpMyAdmin : port 8081.

## Configuration
Les identifiants sont stockés dans un fichier .env exclu du dépôt Git.
Un fichier .env.example est fourni comme modèle.

## Prérequis
- Docker et Docker Compose.
- Image wordpress-custom:latest construite au niveau 2.
- Réseau externe wordpress-net.
- Volumes externes mysql-data et wordpress-data.

## Déploiement
Copier le fichier .env.example vers .env et personnaliser les identifiants pour une nouvelle installation.

```bash
sudo docker compose up -d
sudo docker compose ps
```

## Accès aux services
- WordPress : http://localhost:3000
- phpMyAdmin : http://localhost:8081

## Test de persistance

```bash
sudo docker compose down
sudo docker volume ls
sudo docker compose up -d
```

Après la recréation des conteneurs, l'article « Découvrir Docker » est toujours présent.

## Sécurité
Les mots de passe ne sont pas publiés sur GitHub.
La politique de redémarrage automatique always est appliquée aux trois services.

## Résultat
Les trois services sont opérationnels et la persistance des données est validée.
