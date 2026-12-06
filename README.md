# TaskFlow — Application Web multi-conteneurs

## 1. Objectif

Développer et déployer une application de gestion des tâches à l'aide de Docker et Docker Compose, en séparant le frontend, le backend et la base de données.

## 2. Technologies utilisées

- HTML, CSS et JavaScript
- Nginx
- Python 3.12 et Flask
- MySQL 8.0
- Docker et Docker Compose

## 3. Architecture

L'application repose sur trois services :

- **Frontend :** serveur Nginx distribuant les fichiers statiques et assurant le reverse proxy.
- **Backend :** API REST Flask implémentant les opérations CRUD.
- **Database :** serveur MySQL assurant le stockage des tâches.

Les services communiquent à travers le réseau bridge créé automatiquement par Docker Compose.

Un volume nommé `mysql-data` assure la persistance des données.

## 4. Structure du projet

```
projet1-taskflow/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── nginx.conf
│   └── Dockerfile
├── database/
│   └── init.sql
├── compose.yaml
└── README.md
```

## 5. Déploiement

Construire et démarrer les services :

```bash
docker compose up -d --build
```

Vérifier leur état :

```bash
docker compose ps
```

Accéder à l'application :

http://localhost:8080

## 6. API REST

| Méthode | Endpoint | Fonction |
|---|---|---|
| GET | /api/tasks | Consulter les tâches |
| POST | /api/tasks | Ajouter une tâche |
| PUT | /api/tasks/id | Modifier une tâche |
| DELETE | /api/tasks/id | Supprimer une tâche |

## 7. Inspection Docker

```bash
docker compose logs
docker compose ps
docker network ls
docker network inspect projet1-taskflow_default
docker volume ls
docker volume inspect projet1-taskflow_mysql-data
```

## 8. Persistance des données

La commande `docker compose down` supprime les conteneurs et leur réseau sans supprimer le volume MySQL.

Après exécution de `docker compose up -d`, les modifications précédemment effectuées sont conservées.

La commande `docker compose down -v` supprime également le volume. Au démarrage suivant, MySQL recrée la base et exécute le script `init.sql`.

Cette seconde opération entraîne la perte des données précédemment enregistrées.

## 9. Incidents rencontrés et solutions

### Résolution DNS Nginx

Une erreur de résolution du nom du service backend empêchait le démarrage de Nginx.

La configuration a été adaptée pour utiliser le résolveur DNS interne de Docker à l'adresse `127.0.0.11` et effectuer une résolution dynamique.

### Conflit de port

Le port 8080 était déjà réservé par un autre service. Après résolution du conflit, le conteneur frontend a pu démarrer correctement.

## 10. Résultats

Les quatre opérations CRUD ont été testées avec succès. Les échanges entre les conteneurs, le réseau Docker et la persistance des données ont également été vérifiés.

Les captures des principaux tests sont présentées dans le support PowerPoint associé au projet.

## 11. Limites

Ce projet est une démonstration pédagogique locale. Le serveur de développement Flask et les identifiants de démonstration ne constituent pas une configuration adaptée à un environnement de production.

## Conclusion

Ce projet a permis de mettre en pratique la conteneurisation, l'orchestration des services, la communication réseau, les volumes persistants et le diagnostic des incidents Docker.