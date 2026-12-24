# TP DevOps

Travaux pratiques du module DevOps. Chaque dossier contient les fichiers du TP et un rapport PDF avec les captures d'écran.

| Dossier | TP | Rapport |
|---|---|---|
| `01-Docker-DockerHub` | Docker et Docker Hub | [Rapport_TP_Docker_DockerHub.pdf](01-Docker-DockerHub/Rapport_TP_Docker_DockerHub.pdf) |
| `02-Dockerfile` | Dockerfile | [Rapport_TP_Dockerfile.pdf](02-Dockerfile/Rapport_TP_Dockerfile.pdf) |
| `03-Docker-Compose` | Docker Compose | [Rapport_TP_Docker_Compose.pdf](03-Docker-Compose/Rapport_TP_Docker_Compose.pdf) |
| `04-GitHub-Actions` | GitHub Actions | [Rapport_TP_GitHub_Actions.pdf](04-GitHub-Actions/Rapport_TP_GitHub_Actions.pdf) |

## Images publiées sur Docker Hub

- `aymenme/nginx-perso:1.0` (TP Docker / Docker Hub)
- `aymenme/roombook-api:1.0` (TP Docker Compose)

## Remarque

Le workflow du TP GitHub Actions se trouve dans `04-GitHub-Actions/roombook-api/.github/workflows/ci.yml`. Il a été exécuté dans le dépôt https://github.com/AymenMe/roombook-api, car GitHub ne lance que les workflows placés à la racine d'un dépôt. Le projet du TP Docker Compose a son propre dépôt, avec la branche feature/conteneurs : https://github.com/AymenMe/roombook.
