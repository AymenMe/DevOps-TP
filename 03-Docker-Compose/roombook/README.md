# RoomBook

API de reservation de salles : proxy nginx -> API Flask -> PostgreSQL + Redis.

## Lancer le projet en trois commandes

    git clone <url-du-depot> && cd roombook
    cp .env.example .env      # puis renseigner les vraies valeurs
    docker compose up -d --build

L'API repond sur http://localhost:8000/salles (port PROXY_PORT du .env).
Adminer (profil outils) : docker compose --profile outils up -d
