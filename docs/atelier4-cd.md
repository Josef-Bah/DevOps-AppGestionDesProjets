# Atelier 4 — Automatisation du processus CD avec Jenkinsfile

## Pipeline

```text
Git → Jenkins → validation Compose → tests Maven
    → build backend-app:latest → push au registre privé
    → lancement/attente de MySQL → remplacement backend-app
    → docker ps → docker logs → contrôle HTTP
```

Le pipeline est exécuté sur l'agent Jenkins et utilise le Docker Engine de cet agent. Les tests utilisent une base MySQL temporaire ; le déploiement utilise un conteneur `mysql` et un volume persistant dédiés. Il publie le backend sur `http://localhost:8082`, sans arrêter le stack Compose de l'Atelier 3 (`localhost:4200` et `localhost:8081`).

## Préparation Jenkins

1. Vérifier les outils Jenkins globaux `JAVA_HOME` et `M2_HOME`, ainsi que l'accès Docker de l'agent.
2. Dans **Manage Jenkins → Credentials**, créer un credential **Username with password** avec l'ID `dockerhub-credentials`. Utiliser un jeton du registre comme mot de passe.
3. Dans le registre privé, créer le dépôt `backend-app` dans l'espace de noms voulu et autoriser ce credential à y publier et lire des images.
4. Lancer le pipeline SCM depuis la branche `main`, en définissant :
   - `REGISTRY_URL` : hôte du registre, sans `https://` (par défaut `docker.io`) ;
   - `REGISTRY_NAMESPACE` : espace de noms ou chemin de projet.

Les secrets restent dans Jenkins Credentials et ne sont pas écrits dans le dépôt. Les valeurs MySQL présentes dans le Jenkinsfile sont réservées à la démonstration ; les remplacer par des credentials avant tout déploiement réel.

## Commandes utilisées

### Tests et image

```bash
docker compose config --quiet
docker compose --profile ci run --build --rm backend-test
docker build --tag backend-app:latest --tag devops-appgestiondesprojets-backend:local ./backend
docker compose build frontend
docker tag backend-app:latest "$REGISTRY_URL/$REGISTRY_NAMESPACE/backend-app:latest"
docker push "$REGISTRY_URL/$REGISTRY_NAMESPACE/backend-app:latest"
```

Jenkins se connecte au registre avec `docker login --username "$REGISTRY_USER" --password-stdin`, dans un bloc `withCredentials`.

### MySQL et backend

Le pipeline crée un réseau Docker dédié et démarre MySQL seulement s'il n'existe pas déjà comme conteneur géré par cet atelier. MySQL n'expose pas son port à l'hôte ; le backend le joint par son alias réseau `mysql`.

```bash
docker run --detach --name mysql \
  --network atelier4-cd-network --network-alias mysql \
  --restart unless-stopped \
  --env MYSQL_DATABASE=test_db --env MYSQL_USER=app \
  --env MYSQL_PASSWORD=dev-app-change-me \
  --env MYSQL_ROOT_PASSWORD=dev-root-change-me \
  --volume atelier4-mysql-data:/var/lib/mysql \
  mysql:8.4

docker pull "$REGISTRY_URL/$REGISTRY_NAMESPACE/backend-app:latest"
docker rm --force backend-app   # seulement s'il existe et a été créé par ce pipeline
docker run --detach --name backend-app \
  --network atelier4-cd-network --restart unless-stopped \
  --publish 127.0.0.1:8082:8080 \
  --env SPRING_DATASOURCE_URL='jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true' \
  --env SPRING_DATASOURCE_USERNAME=app \
  --env SPRING_DATASOURCE_PASSWORD=dev-app-change-me \
  backend-app:latest

docker ps
docker logs backend-app
curl --fail http://127.0.0.1:8082/entreprise/all
```

Le Jenkinsfile attend que MySQL et le backend soient sains. Il protège les conteneurs portant les mêmes noms mais non gérés par l'atelier au lieu de les supprimer.

## Exécution et preuves

L'exécution Jenkins **Build #2** a terminé avec le statut **SUCCESS** sur le commit `d4950c7`. Elle a publié puis récupéré `docker.io/youb4h/backend-app:latest` dans le dépôt privé Docker Hub. Le digest publié est `sha256:8c56218b93a56894a9a8f6d6b63507bcb03421681a2679343e06f6edac57c4f6`. Les tests Maven ont réussi (1 test, 0 échec), les deux conteneurs de déploiement sont sains et le contrôle HTTP a renvoyé `[]`.

Les captures ci-dessous documentent cette exécution réelle. Les captures de terminal reprennent les sorties des commandes exécutées sur l'agent Docker ; aucun secret n'y figure.

### Pipeline Jenkins terminé avec SUCCESS

![Jenkins Build #2 avec le statut SUCCESS](captures/atelier4-jenkins-success.png)

### Conteneurs mysql et backend-app

![Sortie docker ps montrant les deux conteneurs sains](captures/atelier4-docker-ps.png)

### Démarrage du backend

![Logs confirmant le démarrage de Spring Boot et Tomcat](captures/atelier4-backend-logs.png)
