# TruckFinder-web

TruckFinder-Java/
├── pom.xml
├── src/main/java/com/truckfinder/
│   ├── TruckFinderApplication.java
│   ├── config/
│   │   ├── SecurityConfig.java
│   │   └── JpaConfig.java
│   ├── controller/
│   │   ├── AdminController.java
│   │   ├── FoodtruckController.java
│   │   └── UtilisateurController.java
│   ├── model/
│   │   ├── Utilisateur.java
│   │   ├── Foodtruck.java
│   │   ├── Adresse.java
│   │   └── Demande.java
│   ├── repository/
│   │   ├── UtilisateurRepository.java
│   │   ├── FoodtruckRepository.java
│   │   ├── AdresseRepository.java
│   │   └── DemandeRepository.java
│   └── service/
│       ├── AdminService.java
│       ├── FoodtruckService.java
│       ├── UtilisateurService.java
│       └── AdresseService.java
└── src/main/resources/
    ├── application.properties
    ├── templates/
    │   ├── admin/
    │   │   ├── demandes.html
    │   │   ├── foodtrucks.html
    │   │   └── edit-foodtruck.html
    │   ├── auth/
    │   │   ├── login.html
    │   │   └── register.html
    │   └── foodtruck/
    │       └── dashboard.html
