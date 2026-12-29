# DevOps-AppGestionDesProjets

Ce dépôt contient un projet **Spring Boot** (backend) et **Angular** (frontend) utilisé dans le cadre du module **DevOps**.  
Il sert de support pratique pour mettre en œuvre un pipeline Jenkins basé sur l'intégration continue (CI) et la livraison continue (CD).

L'objectif principal est de permettre aux étudiants de :
- Configurer un pipeline **SCM** (Source Code Management) avec Jenkins
- Automatiser le **build** du projet (Maven + npm)
- Exécuter des **tests unitaires** (si disponibles)
- Générer un **livrable** déployable

---

## 📁 Structure du projet

```
DevOps-AppGestionDesProjets/
├── backend/          # API REST Spring Boot (Java 17, Maven)
│   ├── src/
│   │   └── main/java/tn/esprit/backend/
│   │       ├── entity/
│   │       ��── repository/
│   │       ├── service/
│   │       └── controller/
│   └── pom.xml
├── frontend/         # Application Angular 22 (Node.js, npm)
│   ├── src/
│   │   └── app/
│   │       ��── models/
│   │       ├── services/
│   │       ├── components/
│   │       └── pages/
│   └── package.json
└── README.md
```

---

## 🧩 Modèle de données

Le projet simule une application de gestion de projets pour une organisation composée d'entreprises, d'équipes et de projets.

| Entité | Description |
|---|---|
| `Entreprise` | Possède un nom et une adresse, regroupe plusieurs équipes |
| `Equipe` | Appartient à une entreprise, a un nom et une spécialité, travaille sur plusieurs projets |
| `Projet` | Sujet de travail partagé entre plusieurs équipes |
| `ProjetDetaille` | Détails techniques d'un projet : technologie, coût provisoire, date de début |

---

## ⚙️ Prérequis

Avant de lancer le projet, vérifier que les outils suivants sont installés :

| Outil | Version minimale | Vérification |
|---|---|---|
| Java JDK | 17 | `java -version` |
| Maven | 3.8+ | `mvn -version` |
| Node.js | 18+ | `node -v` |
| npm | 9+ | `npm -v` |
| Angular CLI | 22+ | `ng version` |
| MySQL | 8.0+ | `mysql --version` |
| Docker Engine et Compose | Compose v2 | `docker compose version` |

---

## 🗄️ Configuration de la base de données

Le backend se connecte à une base de données **MySQL**.  
Les paramètres de connexion se trouvent dans `backend/src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/test_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
```

> La base de données `test_db` est créée automatiquement au premier démarrage.  
> Modifier `username` et `password` selon votre configuration MySQL locale.

---

## 🚀 Lancer le projet

### 1. Backend — Spring Boot

```bash
cd backend

# Compiler et lancer
mvn spring-boot:run
```

Le backend démarre sur **http://localhost:8080**

Pour vérifier : ouvrir `http://localhost:8080/entreprise/all` → doit retourner `[]`

### 2. Frontend — Angular

> Ouvrir un **second terminal** sans fermer celui du backend.

```bash
cd frontend

# Installer les dépendances (première fois uniquement)
npm install

# Lancer le serveur de développement
ng serve -o
```

L'application s'ouvre automatiquement sur **http://localhost:4200**

---

## 🔌 Endpoints REST disponibles

### Entreprise — `/entreprise`
| Méthode | URL | Description |
|---|---|---|
| GET | `/entreprise/all` | Lister toutes les entreprises |
| GET | `/entreprise/get/{id}` | Obtenir une entreprise par ID |
| POST | `/entreprise/add` | Ajouter une entreprise |
| PUT | `/entreprise/update` | Modifier une entreprise |
| DELETE | `/entreprise/delete/{id}` | Supprimer une entreprise |

### Equipe — `/equipe`
| Méthode | URL | Description |
|---|---|---|
| GET | `/equipe/all` | Lister toutes les équipes |
| GET | `/equipe/get/{id}` | Obtenir une équipe par ID |
| POST | `/equipe/add` | Ajouter une équipe |
| PUT | `/equipe/update` | Modifier une équipe |
| DELETE | `/equipe/delete/{id}` | Supprimer une équipe |
| PUT | `/equipe/assign-entreprise/{equipeId}/{entrepriseId}` | Affecter une équipe à une entreprise |
| PUT | `/equipe/assign-projet/{equipeId}/{projetId}` | Affecter une équipe à un projet |

### Projet — `/projet`
| Méthode | URL | Description |
|---|---|---|
| GET | `/projet/all` | Lister tous les projets |
| GET | `/projet/get/{id}` | Obtenir un projet par ID |
| POST | `/projet/add` | Ajouter un projet |
| PUT | `/projet/update` | Modifier un projet |
| DELETE | `/projet/delete/{id}` | Supprimer un projet |

### Projet Détaillé — `/projet-detaille`
| Méthode | URL | Description |
|---|---|---|
| GET | `/projet-detaille/all` | Lister tous les projets détaillés |
| GET | `/projet-detaille/get/{id}` | Obtenir un projet d��taillé par ID |
| POST | `/projet-detaille/add` | Ajouter un projet détaillé |
| PUT | `/projet-detaille/update` | Modifier un projet détaillé |
| DELETE | `/projet-detaille/delete/{id}` | Supprimer un projet détaillé |
| PUT | `/projet-detaille/assign-projet/{pdId}/{projetId}` | Affecter à un projet |

---

## 🐳 Docker et livraison continue

Le fichier `compose.yaml` démarre MySQL, l'API Spring Boot et le frontend Angular sur un réseau Docker dédié. MySQL reste privé dans le réseau et utilise le volume persistant `mysql-data`; Compose attend que MySQL puis l'API soient en bonne santé avant de démarrer le service dépendant.

Dans Ubuntu WSL, à la racine du projet :

```bash
cp .env.example .env
# Pour un usage autre que local, remplacer les mots de passe d'exemple dans .env.
docker compose up --build -d
docker compose ps
```

Le frontend est accessible sur **http://localhost:4200** et l'API sur **http://localhost:8081/entreprise/all**. Le port 8081 évite le conflit avec Jenkins, qui écoute déjà sur 8080 dans cette configuration WSL. Le frontend transmet les appels API au backend via le réseau Compose. Les ports publiés sont limités à l'ordinateur local. Les valeurs d'identifiants de `.env.example` sont destinées uniquement à la démonstration locale.

```bash
docker compose logs -f
docker compose down
```

`docker compose down` conserve les données MySQL. Pour supprimer aussi la base persistée, utiliser `docker compose down --volumes` (cela efface les données).

### Pipeline Jenkins

Le `Jenkinsfile` valide Compose, lance les tests backend dans un conteneur Maven relié à une base temporaire, construit les images, publie `backend-app:latest` dans un registre privé, puis déploie MySQL et le backend sur le Docker Engine de l'agent Jenkins. Le backend déployé écoute sur `http://localhost:8082`; le stack Compose habituel sur les ports 4200/8081 reste inchangé. Dans Jenkins, créer un pipeline associé au dépôt qui contient ces fichiers et vérifier les outils globaux `JAVA_HOME` et `M2_HOME`.

Pour l'exécuter dans Jenkins, enregistrer le projet dans un dépôt Git puis créer un pipeline « Pipeline script from SCM » qui pointe sur le `Jenkinsfile` à la racine. Créer dans Jenkins un credential de type « Username with password » nommé `dockerhub-credentials` avec un jeton du registre, puis lancer le pipeline avec `REGISTRY_URL` (par défaut `docker.io`) et `REGISTRY_NAMESPACE` définis. Le dépôt `backend-app` du registre doit être privé et accessible par ce credential. Le pipeline n'enregistre aucun secret dans le dépôt.

Le déploiement conserve les données MySQL dans le volume Docker `atelier4-mysql-data` et refuse de supprimer un conteneur `mysql` ou `backend-app` qui n'a pas été créé par ce pipeline. Les conteneurs de déploiement sont séparés du stack Compose d'Atelier 3. Les valeurs MySQL du Jenkinsfile sont des valeurs de démonstration ; remplacez-les par des credentials avant toute utilisation hors atelier.

Le guide détaillé de l'Atelier 4 et ses éléments de preuve sont décrits dans [`docs/atelier4-cd.md`](docs/atelier4-cd.md).

---

## 🛠️ Stack technique

| Couche | Technologie |
|---|---|
| Backend | Spring Boot 4.1.0, Spring Data JPA, Spring Web MVC |
| Base de données | MySQL 8.0 |
| ORM | Hibernate |
| Utilitaires | Lombok |
| Frontend | Angular 22 (Standalone Components) |
| HTTP Client | Angular HttpClient |
| Build backend | Apache Maven |
| Build frontend | npm / Angular CLI |
| CI/CD | Jenkins |
| Conteneurisation | Docker Engine, Docker Compose |

---

## 👤 Auteur

**ESPRIT — UP ASI**  