# 🏨 Agence Hôtelière – Backend | DS1

API REST de gestion et de réservation hôtelière développée avec **Spring Boot**, permettant de centraliser la gestion des hôtels, des chambres, des clients, des réservations et des paiements.

L'application intègre un système d'authentification sécurisé basé sur Spring Security et JWT, ainsi qu'une architecture multicouche facilitant la maintenance et l'évolution du projet.

---

## 📋 Fonctionnalités

- **Hôtels** : création, consultation, modification et suppression des établissements.
- **Chambres** : gestion des chambres par hôtel, numéro, type, prix par nuit, capacité et disponibilité.
- **Clients** : gestion des informations personnelles, email unique et date d'inscription automatique.
- **Réservations** : gestion des séjours, vérification des disponibilités, calcul automatique du montant et suivi des statuts.
- **Services hôteliers** : consultation des prestations supplémentaires associées aux réservations.
- **Paiements** : enregistrement et suivi des paiements.
- **Avis** : publication et consultation des notes et commentaires.
- **Authentification** : inscription et connexion sécurisées avec JWT.
- **Gestion des rôles** : administrateur et client.
- **Statistiques** : indicateurs de suivi pour l'administration.
- **Upload d'images** : gestion des images des hôtels et des chambres.
- **Validation** : contrôle des données avec Jakarta Validation.
- **Gestion des erreurs** : exceptions personnalisées et codes HTTP.

---

## 🛠️ Technologies

| Technologie | Rôle |
|---|---|
| Java 17 | Langage de programmation |
| Spring Boot 4.1.2 | Framework backend |
| Spring Data JPA | Accès aux données |
| Hibernate | Mapping objet-relationnel (ORM) |
| Spring Security | Sécurité et contrôle des accès |
| JWT / JJWT | Authentification par token |
| BCrypt | Hachage des mots de passe |
| Jakarta Validation | Validation des données |
| MySQL | Base de données relationnelle |
| Lombok | Réduction du code répétitif |
| Maven | Gestion des dépendances |
| Postman | Tests des API REST |
| Git & GitHub | Gestion des versions |

---

## 🏗️ Architecture du projet

Le backend repose sur une architecture multicouche :

```text
Client / Postman
       ↕
    API REST
       ↕
   Controller
       ↕
     Service
       ↕
   Repository
       ↕
 JPA / Hibernate
       ↕
      MySQL
```

Cette architecture assure une séparation entre la réception des requêtes HTTP, la logique métier et l'accès aux données.

---

## 🗂️ Modèle de données

L'application contient huit entités principales.

| Entité | Description |
|---|---|
| Hotel | Informations sur les hôtels |
| Chambre | Gestion des chambres |
| Client | Informations personnelles des clients |
| Reservation | Gestion des réservations |
| ServiceHotel | Services supplémentaires |
| Paiement | Suivi des paiements |
| Avis | Notes et commentaires |
| Utilisateur | Comptes et authentification |

### Relations principales

```text
Hotel       1 ───── N Chambre
Hotel       1 ───── N Avis
Client      1 ───── N Reservation
Client      1 ───── N Avis
Chambre     1 ───── N Reservation
Reservation N ───── N ServiceHotel
Reservation 1 ───── N Paiement
Utilisateur 1 ───── 1 Client
```

### Énumérations

- `TypeChambre` : SIMPLE, DOUBLE, FAMILIALE, SUITE.
- `StatutReservation` : EN_ATTENTE, CONFIRMEE, ANNULEE, TERMINEE.
- `ModePaiement` : modes de paiement autorisés.
- `Role` : ADMIN, CLIENT.

### Requêtes personnalisées

Spring Data JPA permet d'implémenter plusieurs requêtes métier :

- Recherche des chambres disponibles.
- Vérification des chevauchements de réservations.
- Calcul de la note moyenne d'un hôtel.
- Calcul du chiffre d'affaires.
- Calcul du montant total payé pour une réservation.

---

## 📁 Structure du projet

```text
agence_hoteliere_BackEnd/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/agence_hoteliere/agence_hoteliere_backend/
│   │   │       ├── config/
│   │   │       ├── controller/
│   │   │       ├── dto/
│   │   │       ├── exception/
│   │   │       ├── models/
│   │   │       ├── repository/
│   │   │       ├── security/
│   │   │       ├── services/
│   │   │       └── AgenceHoteliereBackEndApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .gitignore
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

| Package | Responsabilité |
|---|---|
| `config` | Configuration et initialisation |
| `controller` | Exposition des API REST |
| `dto` | Transfert des données |
| `exception` | Gestion des erreurs |
| `models` | Entités JPA et énumérations |
| `repository` | Accès à la base de données |
| `security` | Authentification JWT et autorisations |
| `services` | Logique métier |

---

## ⚙️ Installation et lancement

### Prérequis

- JDK 17 ou supérieur.
- Maven ou Maven Wrapper.
- Serveur MySQL.
- IntelliJ IDEA, Spring Tools ou Visual Studio Code.
- Postman.

### 1. Cloner le projet

```bash
git clone https://github.com/Asma256/agence_hoteliere_BackEnd.git
cd agence_hoteliere_BackEnd
```

### 2. Configurer la base de données

Démarrer le serveur MySQL.

Le fichier de configuration se trouve dans :

```text
src/main/resources/application.properties
```

Principales propriétés :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/agence_hoteliere?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD:}
spring.jpa.hibernate.ddl-auto=update
server.port=8088

jwt.secret=${JWT_SECRET}
jwt.expiration-ms=86400000

admin.email=${ADMIN_EMAIL:admin@agence.com}
admin.password=${ADMIN_PASSWORD}
```

La base de données `agence_hoteliere` est créée automatiquement si elle n'existe pas et si l'utilisateur MySQL dispose des autorisations nécessaires.

Hibernate assure la création et la mise à jour des tables.

### 3. Configurer les variables d'environnement

Les informations confidentielles sont externalisées afin de protéger les données sensibles.

| Variable | Description |
|---|---|
| `DB_PASSWORD` | Mot de passe MySQL |
| `JWT_SECRET` | Clé secrète JWT aléatoire d'au moins 32 octets |
| `ADMIN_EMAIL` | Adresse email de l'administrateur |
| `ADMIN_PASSWORD` | Mot de passe administrateur |

Dans IntelliJ IDEA :

```text
Run → Edit Configurations → Environment variables
```

Configurer les variables avant le lancement de l'application.

Le mot de passe administrateur et la clé secrète JWT doivent être définis localement et ne doivent jamais être publiés dans GitHub.

Le compte administrateur est créé automatiquement au démarrage s'il n'existe pas déjà.

### 4. Lancer l'application

Sous Linux ou macOS :

```bash
./mvnw spring-boot:run
```

Sous Windows PowerShell :

```powershell
.\mvnw.cmd spring-boot:run
```

Il est également possible de lancer directement la classe principale :

```text
AgenceHoteliereBackEndApplication.java
```

L'API est accessible sur :

```text
http://localhost:8088
```

---

## 🔗 Endpoints principaux

### Authentification

| Méthode | URL | Description |
|---|---|---|
| POST | `/api/auth/register` | Inscription |
| POST | `/api/auth/login` | Connexion |
| GET | `/api/auth/me` | Profil connecté |

### Hôtels

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/hotels` | Lister les hôtels |
| POST | `/api/hotels` | Créer un hôtel |
| GET | `/api/hotels/{id}` | Consulter un hôtel |
| PUT | `/api/hotels/{id}` | Modifier un hôtel |
| DELETE | `/api/hotels/{id}` | Supprimer un hôtel |
| GET | `/api/hotels/ville/{ville}` | Rechercher par ville |
| GET | `/api/hotels/{id}/note-moyenne` | Calculer la note moyenne |
| GET | `/api/hotels/{id}/chiffre-affaires` | Consulter le chiffre d'affaires |
| GET | `/api/hotels/{id}/chambres-disponibles` | Consulter les chambres disponibles |

### Chambres

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/chambres` | Lister les chambres |
| POST | `/api/chambres` | Créer une chambre |
| GET | `/api/chambres/{id}` | Consulter une chambre |
| PUT | `/api/chambres/{id}` | Modifier une chambre |
| DELETE | `/api/chambres/{id}` | Supprimer une chambre |
| GET | `/api/chambres/hotel/{hotelId}` | Chambres d'un hôtel |
| GET | `/api/chambres/budget` | Rechercher selon le budget |
| GET | `/api/chambres/hotel/{hotelId}/disponibles` | Rechercher les disponibilités |

### Clients

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/clients` | Lister les clients |
| POST | `/api/clients` | Créer un client |
| GET | `/api/clients/{id}` | Consulter un client |
| PUT | `/api/clients/{id}` | Modifier un client |
| DELETE | `/api/clients/{id}` | Supprimer un client |
| GET | `/api/clients/recherche` | Rechercher des clients |
| GET | `/api/clients/{id}/reservations` | Réservations du client |

### Réservations

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/reservations` | Lister les réservations |
| POST | `/api/reservations` | Créer une réservation |
| GET | `/api/reservations/{id}` | Consulter une réservation |
| DELETE | `/api/reservations/{id}` | Supprimer une réservation |
| GET | `/api/reservations/mes-reservations` | Réservations personnelles |
| GET | `/api/reservations/client/{clientId}` | Réservations d'un client |
| GET | `/api/reservations/statut/{statut}` | Filtrer par statut |
| PATCH | `/api/reservations/{id}/confirmer` | Confirmer |
| PATCH | `/api/reservations/{id}/annuler` | Annuler |
| PATCH | `/api/reservations/{id}/terminer` | Terminer |

### Services hôteliers

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/services` | Lister les services |
| GET | `/api/services/{id}` | Consulter un service |

### Paiements

| Méthode | URL | Description |
|---|---|---|
| POST | `/api/paiements` | Enregistrer un paiement |
| GET | `/api/paiements/reservation/{reservationId}` | Consulter les paiements |

### Avis

| Méthode | URL | Description |
|---|---|---|
| POST | `/api/avis` | Publier un avis |
| GET | `/api/avis/hotel/{hotelId}` | Consulter les avis d'un hôtel |

### Administration et images

| Méthode | URL | Description |
|---|---|---|
| GET | `/api/admin/stats` | Statistiques administratives |
| POST | `/api/upload` | Envoyer une image |

Certaines routes nécessitent une authentification et un rôle spécifique. Les endpoints de recherche peuvent également nécessiter des paramètres supplémentaires.

---

## 🧪 Exemples de requêtes Postman

Les données suivantes sont fictives et destinées aux tests.

### Créer un hôtel

`POST http://localhost:8088/api/hotels`

```json
{
  "nom": "Hotel Royal Demo",
  "adresse": "Avenue de la République",
  "ville": "Tunis",
  "etoiles": 5,
  "email": "hotel@example.com"
}
```

### Créer une chambre

`POST http://localhost:8088/api/chambres`

```json
{
  "numero": "204",
  "type": "DOUBLE",
  "prixParNuit": 320.50,
  "capacite": 2,
  "disponible": true,
  "hotelId": 1
}
```

### Créer un client

`POST http://localhost:8088/api/clients`

```json
{
  "nom": "Client",
  "prenom": "Demo",
  "email": "client@example.com"
}
```

### Créer une réservation

`POST http://localhost:8088/api/reservations`

```json
{
  "dateArrivee": "2027-06-21",
  "dateDepart": "2027-06-23",
  "nombrePersonnes": 2,
  "clientId": 1,
  "chambreId": 3,
  "serviceIds": []
}
```

Les identifiants doivent correspondre à des ressources existantes dans la base de données.

### Authentification des requêtes

Pour accéder aux endpoints protégés :

1. Se connecter via `/api/auth/login`.
2. Récupérer le token JWT.
3. Ouvrir l'onglet Authorization dans Postman.
4. Sélectionner Bearer Token.
5. Ajouter le token obtenu.

```http
Authorization: Bearer VOTRE_TOKEN_JWT
```

---

## 🔐 Sécurité

La sécurité de l'application repose sur :

- Spring Security.
- Authentification JWT.
- Hachage des mots de passe avec BCrypt.
- Gestion des rôles ADMIN et CLIENT.
- Contrôle des accès aux endpoints.
- Validation des données.
- Externalisation des informations confidentielles.

### Protection des fichiers locaux

Le fichier `.gitignore` contient notamment :

```gitignore
.env
.env.*
!.env.example
application-local.properties
.idea/
target/
uploads/
```

Aucune clé secrète, aucun mot de passe réel et aucune donnée personnelle de test ne doivent être publiés dans le repository.

---

## ⚠️ Gestion des erreurs

| Code HTTP | Signification |
|---|---|
| 200 | Opération réussie |
| 201 | Ressource créée |
| 204 | Suppression réussie |
| 400 | Données invalides |
| 401 | Authentification requise |
| 403 | Accès interdit |
| 404 | Ressource introuvable |
| 409 | Conflit métier |
| 500 | Erreur interne du serveur |

---

## 🌐 Compatibilité avec le frontend

Ce backend expose des API REST destinées à être consommées par une application frontend indépendante.

Adresse de base de l'API :

```text
http://localhost:8088/api
```

Le frontend Angular est développé séparément dans le cadre du DS2.

---

## 🎓 Contexte académique

Projet réalisé dans le cadre du module **Développement Web – DS1**.

- Établissement : ESPRIT School of Business.
- Formation : Licence en Informatique de Gestion (BIS).
- Année universitaire : 2026–2027.
- Domaine : Développement backend et API REST.

---

## 👩‍💻 Auteur

**Asma Boumaiza**

Étudiante en troisième année de Licence en Informatique de Gestion (BIS), ESPRIT School of Business.

- GitHub : [Asma256](https://github.com/Asma256)
- LinkedIn : [Asma Boumaiza](https://www.linkedin.com/in/asma-boumaiza-47bb03446)

---

⭐ Projet académique — Java, Spring Boot, REST API & MySQL.
