# TP Docker — Capteurs de trafic Bay Area

Application web containerisée qui lit un CSV de 324 capteurs GPS (Bay Area), les stocke dans MongoDB, et les affiche sur une carte interactive via une API REST.

## Architecture

```
frontend (Nginx)  →  backend (Express/TS)  →  MongoDB
  :8080                   :3000                :27017
```

- **Frontend** : carte Leaflet.js servie par Nginx
- **Backend** : API Express en TypeScript, importe le CSV dans MongoDB au démarrage
- **MongoDB** : stocke les positions des capteurs

## Structure du projet

```
project/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── tsconfig.json
│   ├── data/
│   │   └── graph_sensor_locations_bay.csv
│   └── src/
│       ├── server.ts
│       └── import-data.ts
└── frontend/
    ├── Dockerfile
    ├── index.html
    ├── style.css
    └── app.js
```

## Lancer le projet

```bash
# 1. Construire et démarrer les 3 containers
docker compose up --build
```

> Le backend importe automatiquement le CSV dans MongoDB au démarrage.

```bash
# 2. Si besoin de relancer l'import manuellement
docker exec -e MONGO_URI=mongodb://mongodb:27017 backend node dist/import-data.js

# 3. Arrêter le projet
docker compose down
```

## Commandes utiles

```bash
# Voir les containers qui tournent
docker ps

# Voir les logs du backend
docker compose logs backend

# Accéder au shell du container backend
docker exec -it backend sh
```

## Accès

| Service | URL |
|---------|-----|
| Carte   | http://localhost:8080 |
| API     | http://localhost:3000/api/sensors |