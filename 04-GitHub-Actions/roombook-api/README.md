# RoomBook API

Gestion des réservations des salles de l'école (Java 17, JUnit 5, Maven).

- `mvn clean verify` : compile, teste, produit le JAR et le rapport JaCoCo
- `java -jar target/roombook-api-1.0.0-SNAPSHOT.jar` : lance la démonstration

Intégration continue : GitHub Actions (.github/workflows/ci.yml).

Pipeline : build (matrice) -> package -> deploy-recette (main uniquement).
