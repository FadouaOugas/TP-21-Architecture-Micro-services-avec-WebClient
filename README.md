# Architecture Microservices avec Eureka et WebClient

Projet refactorisé et personnalisé présentant une architecture microservices utilisant Spring Cloud Eureka pour la découverte de services et WebClient pour la communication inter-services.

## Description

Ce projet implémente une architecture microservices composée de trois services principaux :
- **Eureka Server** : Serveur de découverte de services
- **Service Car** : Microservice de gestion des voitures
- **Service Client** : Microservice de gestion des clients

Les services communiquent entre eux via WebClient et s'enregistrent auprès du serveur Eureka pour la découverte automatique.

## Stack Technique

- **Java** : 17
- **Spring Boot** : 3.2.0
- **Spring Cloud** : 2023.0.0
- **Eureka Server** : Service discovery
- **Spring Data JPA** : Persistance des données
- **MySQL** : Base de données
- **WebClient** : Communication HTTP réactive entre services
- **Maven** : Gestion des dépendances

## Structure du Projet

```
tp-21/
├── eureka-server/      # Serveur de découverte de services
├── service-car/        # Microservice de gestion des voitures
└── service-client/     # Microservice de gestion des clients
```

## Installation

### Prérequis

- Java 17 ou supérieur
- Maven 3.6 ou supérieur
- MySQL 8.0 ou supérieur

### Configuration

1. Créer les bases de données MySQL pour chaque service
2. Configurer les fichiers `application.yml` de chaque service avec les paramètres de connexion à la base de données

### Démarrage

Démarrer les services dans l'ordre suivant :

1. **Eureka Server** (port 8761)
   ```bash
   cd eureka-server
   mvn spring-boot:run
   ```

2. **Service Client** (port 8081)
   ```bash
   cd service-client
   mvn spring-boot:run
   ```

3. **Service Car** (port 8082)
   ```bash
   cd service-car
   mvn spring-boot:run
   ```

## Utilisation

Une fois tous les services démarrés :

- Accéder à l'interface Eureka : http://localhost:8761
- Les services s'enregistrent automatiquement auprès d'Eureka
- Les services peuvent communiquer entre eux via WebClient en utilisant les noms de services enregistrés

### Exemple de test API

Capture d'écran montrant un test de l'endpoint GET `/api/cars` du service-car avec Postman. La réponse montre la liste des voitures avec leurs informations client enrichies, démontrant la communication inter-services via WebClient.

![Test API avec Postman](preuve.png)

## Auteur

**Fadoua Ougas**
