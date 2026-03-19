# 🎓 Student API

> API REST complète de gestion des étudiants avec **Spring Boot 3**, **Spring Data JPA**, **MySQL** et **Swagger UI**.

![Java](https://img.shields.io/badge/Java-17+-orange?style=flat-square&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen?style=flat-square&logo=springboot)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue?style=flat-square&logo=mysql)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI%203.0-green?style=flat-square&logo=swagger)
![Maven](https://img.shields.io/badge/Maven-3.x-red?style=flat-square)

---

## 📋 Description

**Student API** est une application backend REST permettant de gérer des étudiants dans une base MySQL.  
Elle suit une architecture **MVC en couches** avec séparation claire des responsabilités :
entité, repository, service, contrôleur, DTO et mapper.

---
## Resultat et Apperçu des API

**Test de POST**
<img width="1919" height="928" alt="Capture d&#39;écran 2026-03-19 165307" src="https://github.com/user-attachments/assets/9f5acf7d-0ec8-4a45-9930-a18679342a05" />

**Test de GET (id=1)**
<img width="1919" height="928" alt="Capture d&#39;écran 2026-03-19 165322" src="https://github.com/user-attachments/assets/871eef36-ea7a-48c5-9f03-f1882ddf3b2f" />

**Test de DELETE**
<img width="1919" height="931" alt="Capture d&#39;écran 2026-03-19 165416" src="https://github.com/user-attachments/assets/8d8337f4-7063-4709-95fc-6e6d668aa3b4" />

**Test de GET après suppression**
<img width="1919" height="926" alt="Capture d&#39;écran 2026-03-19 165455" src="https://github.com/user-attachments/assets/6b30f0f3-0639-4560-bf9c-0a0823652915" />

---

## ✨ Fonctionnalités

- ➕ Ajouter un étudiant
- 📋 Lister tous les étudiants
- 🔍 Rechercher un étudiant par ID
- ✏️ Modifier un étudiant
- 🗑️ Supprimer un étudiant
- ⚠️ Gestion des erreurs (404, 400, 500)
- 📖 Documentation interactive avec Swagger UI

---

## 🏗️ Architecture du projet
```
src/main/java/ma/fst/studentapi/
│
├── controller/
│   └── StudentController.java       # Endpoints REST
├── dto/
│   ├── StudentRequestDTO.java       # Données reçues (POST/PUT)
│   └── StudentResponseDTO.java      # Données renvoyées au client
├── entity/
│   └── Student.java                 # Entité JPA → table MySQL
├── exception/
│   ├── ResourceNotFoundException.java
│   └── GlobalExceptionHandler.java  # Gestion globale des erreurs
├── mapper/
│   └── StudentMapper.java           # Conversion entité ↔ DTO
├── repository/
│   └── StudentRepository.java       # Accès base de données
├── service/
│   └── StudentService.java          # Logique métier
└── StudentApiApplication.java       # Point d'entrée
```

---

## 🛠️ Technologies utilisées

| Technologie | Version | Rôle |
|---|---|---|
| Java | 17+ | Langage principal |
| Spring Boot | 3.2.5 | Framework principal |
| Spring Web | 6.x | Endpoints REST |
| Spring Data JPA | 3.x | Persistance des données |
| Hibernate | 6.4 | ORM |
| MySQL | 8.0 | Base de données |
| Springdoc OpenAPI | 2.3.0 | Swagger UI |
| Maven | 3.x | Gestion des dépendances |

---

## ⚙️ Prérequis

- ✅ **JDK 17 ou supérieur**
- ✅ **MySQL 8.x** installé et démarré
- ✅ **Maven 3.x**
- ✅ **IntelliJ IDEA**

---

## 🚀 Installation & Lancement

### 1. Cloner le projet
```bash
git clone https://github.com/ton-username/studentapi.git
cd studentapi
```

### 2. Créer la base de données MySQL
```sql
CREATE DATABASE student_db;
```

### 3. Configurer application.properties
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=ton_mot_de_passe
```

### 4. Lancer l'application
Dans IntelliJ, ouvre `StudentApiApplication.java` et clique sur **▶ Run**

Ou avec Maven :
```bash
mvn spring-boot:run
```

### 5. Accéder à Swagger UI
```
http://localhost:8081/swagger-ui/index.html
```

---

## 📡 Endpoints disponibles

| Méthode | URL | Description | Code |
|---|---|---|---|
| `POST` | `/api/students` | Ajouter un étudiant | 201 |
| `GET` | `/api/students` | Lister tous les étudiants | 200 |
| `GET` | `/api/students/{id}` | Trouver par ID | 200 |
| `PUT` | `/api/students/{id}` | Modifier un étudiant | 200 |
| `DELETE` | `/api/students/{id}` | Supprimer un étudiant | 204 |

---

## 📝 Exemples JSON

### POST /api/students
```json
{
  "firstName": "Youssef",
  "lastName": "Alaoui",
  "email": "youssef.alaoui@example.com",
  "major": "Mathématiques",
  "age": 20
}
```

### PUT /api/students/{id}
```json
{
  "firstName": "Youssef",
  "lastName": "Alaoui",
  "email": "youssef.new@example.com",
  "major": "Data Science",
  "age": 21
}
```

---

## ⚠️ Gestion des erreurs

| Erreur | Code HTTP | Description |
|---|---|---|
| Étudiant introuvable | `404` | L'ID n'existe pas en base |
| Données invalides | `400` | Champ manquant ou format incorrect |
| Erreur serveur | `500` | Erreur interne inattendue |

Exemple de réponse 404 :
```json
{
  "title": "Ressource introuvable",
  "status": 404,
  "detail": "Étudiant introuvable avec l'id : 5"
}
```

---

## 🧩 Pattern DTO + Record
```java
// DTO de requête avec validation
public record StudentRequestDTO(
    @NotBlank String firstName,
    @NotBlank String lastName,
    @Email String email,
    @NotBlank String major,
    @Min(17) @Max(100) Integer age
) {}

// DTO de réponse
public record StudentResponseDTO(
    Long id,
    String firstName,
    String lastName,
    String email,
    String major,
    Integer age
) {}
```

---

## 👨‍💻 Auteur

**Ayoub**  
Projet réalisé dans le cadre d'un TP Spring Boot — API REST — JPA — Swagger

---

> 💡 La table `students` est créée automatiquement par Hibernate au premier démarrage grâce à `ddl-auto=update`.
