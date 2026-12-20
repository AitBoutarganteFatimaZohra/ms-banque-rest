# TP – Micro-service bancaire REST avec Spring MVC (`@RestController`)

API CRUD de gestion de comptes bancaires, avec réponses **JSON et XML** et documentation **Swagger**.

**Stack** : Java 21 · Spring Boot 3.3 · Spring Web · Spring Data JPA · H2 (mémoire) · Lombok · DevTools · jackson-dataformat-xml · springdoc-openapi

## Structure

```
ms-banque-rest
├── pom.xml
├── tests.http                         # requêtes de test (IntelliJ / VS Code)
├── screenshots/
└── src/main
    ├── java/ma/rest/spring
    │   ├── MsBanqueApplication.java           # démarrage + CommandLineRunner (3 comptes)
    │   ├── entities/Compte.java               # entité JPA
    │   ├── entities/TypeCompte.java           # COURANT, EPARGNE
    │   ├── repositories/CompteRepository.java # JpaRepository
    │   └── controllers/CompteController.java  # endpoints REST JSON/XML
    └── resources/application.properties       # H2, port 8082
```

## Lancer l'application

Prérequis : JDK 21 et Maven (ou IntelliJ IDEA).

```bash
mvn spring-boot:run
```

L'application démarre sur **http://localhost:8082**. Au démarrage, 3 comptes aléatoires sont insérés et affichés dans la console.

## Console H2

http://localhost:8082/h2-console — JDBC URL : `jdbc:h2:mem:banque`, user : `sa`, mot de passe vide.

![Console H2 – table COMPTE](screenshots/h2-console.png)

## Documentation Swagger

http://localhost:8082/swagger-ui.html

![Swagger UI – compte-controller](screenshots/swagger-ui.png)

## Endpoints

| Méthode | URL                    | Description        | Succès | Erreur |
|---------|------------------------|--------------------|--------|--------|
| GET     | `/banque/comptes`      | Liste des comptes  | 200    | –      |
| GET     | `/banque/comptes/{id}` | Un compte          | 200    | 404    |
| POST    | `/banque/comptes`      | Création           | 201 + `Location` | – |
| PUT     | `/banque/comptes/{id}` | Mise à jour        | 200    | 404    |
| DELETE  | `/banque/comptes/{id}` | Suppression        | 200    | 404    |

Le format est choisi par le client : `Accept` pour la réponse, `Content-Type` pour le corps de la requête. Sans `Accept`, la réponse est en JSON.

## Tests

### Réponse JSON (SoapUI)

![Réponse JSON](screenshots/soapui-json.png)

### Réponse XML (SoapUI)

![Réponse XML](screenshots/soapui-xml.png)

### Avec curl

```bash
# GET JSON / XML
curl -X GET "http://localhost:8082/banque/comptes" -H "Accept: application/json"
curl -X GET "http://localhost:8082/banque/comptes" -H "Accept: application/xml"

# POST JSON / XML
curl -X POST "http://localhost:8082/banque/comptes" \
  -H "Content-Type: application/json" \
  -d '{"solde": 1500.0, "dateCreation": "2024-11-01", "type": "COURANT"}'

curl -X POST "http://localhost:8082/banque/comptes" \
  -H "Content-Type: application/xml" \
  -d '<compte><solde>1500.0</solde><dateCreation>2024-11-01</dateCreation><type>COURANT</type></compte>'

# PUT JSON / XML
curl -X PUT "http://localhost:8082/banque/comptes/1" \
  -H "Content-Type: application/json" \
  -d '{"solde": 2000.0, "dateCreation": "2024-11-01", "type": "EPARGNE"}'

curl -X PUT "http://localhost:8082/banque/comptes/1" \
  -H "Content-Type: application/xml" \
  -d '<compte><solde>2000.0</solde><dateCreation>2024-11-01</dateCreation><type>EPARGNE</type></compte>'

# DELETE
curl -X DELETE "http://localhost:8082/banque/comptes/1"
```

> Sous Windows (cmd), remplacez `\` par `^` en fin de ligne et utilisez des guillemets doubles échappés, ou utilisez Postman / `tests.http`.

## Remarques

- Spring Boot 3 utilise `jakarta.persistence` (et non `javax.persistence` comme dans l'énoncé).
- `EnumType.STRING` stocke `COURANT` / `EPARGNE` en toutes lettres dans la base.
- Le XML est produit automatiquement par `MappingJackson2XmlHttpMessageConverter` dès que `jackson-dataformat-xml` est dans le classpath ; la liste a pour racine `<List>` avec des `<item>`.
- Version de springdoc : 2.6.0, compatible avec Spring Boot 3.3 (la 2.1.0 de l'énoncé cible Spring Boot 3.1).
