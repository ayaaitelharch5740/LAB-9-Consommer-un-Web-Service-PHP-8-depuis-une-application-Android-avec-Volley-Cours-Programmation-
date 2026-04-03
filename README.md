# Lab — Application Android avec Web Service PHP & MySQL


---

## Objectifs

- Créer une base de données MySQL pour gérer les étudiants
- Développer un Web Service PHP capable d'ajouter et de renvoyer des données en JSON
- Construire une application Android qui consomme ce service via Volley
- Utiliser Gson pour parser la réponse JSON et afficher les résultats

---

## Stack technique

| Couche | Technologie |
|---|---|
| Base de données | MySQL (XAMPP) |
| Back-end | PHP 8 + PDO |
| Format d'échange | JSON |
| Application mobile | Android (Java, API 26+) |
| Requêtes HTTP | Volley 1.2.1 |
| Parsing JSON | Gson 2.10.1 |

---

## Structure du projet PHP

```
projet/                          ← C:\xampp\htdocs\projet\
├── classes/
│   └── Etudiant.php
├── connexion/
│   └── Connexion.php
├── dao/
│   └── IDao.php
├── service/
│   └── EtudiantService.php
└── ws/
    ├── createEtudiant.php
    └── loadEtudiant.php
```

## Structure du projet Android

```
projetws/
└── app/src/main/
    ├── java/com/example/projetws/
    │   ├── AddEtudiant.java
    │   └── beans/
    │       └── Etudiant.java
    ├── res/
    │   ├── layout/
    │   │   └── activity_add_etudiant.xml
    │   ├── values/
    │   │   └── strings.xml
    │   └── xml/
    │       └── network_security_config.xml
    └── AndroidManifest.xml
```

---

## Partie 1 — Base de données MySQL

1. Lancer **XAMPP Control Panel** et activer Apache et MySQL
2. Ouvrir `http://localhost/phpmyadmin`
3. Créer la base de données `school1`
4. Créer la table `Etudiant` avec les colonnes : `id`, `nom`, `prenom`, `ville`, `sexe`
5. Insérer des enregistrements de test

---

## Partie 2 — Web Service PHP

### Fichiers à créer

| Fichier | Rôle |
|---|---|
| `connexion/Connexion.php` | Connexion PDO à la base MySQL |
| `classes/Etudiant.php` | Classe métier avec getters |
| `dao/IDao.php` | Interface avec les méthodes CRUD |
| `service/EtudiantService.php` | Implémentation de IDao + requêtes SQL |
| `ws/createEtudiant.php` | Web service POST — ajouter un étudiant |
| `ws/loadEtudiant.php` | Web service GET — lister tous les étudiants |

### Test avec Postman / ARC

| Méthode | URL |
|---|---|
| GET | `http://localhost/projet/ws/loadEtudiant.php` |
| POST | `http://localhost/projet/ws/createEtudiant.php` |

Le corps de la requête POST doit être en `x-www-form-urlencoded` avec les champs : `nom`, `prenom`, `ville`, `sexe`.

La réponse attendue est un tableau JSON contenant la liste complète des étudiants.

---

## Partie 3 — Application Android

### Étapes de création

1. Créer un nouveau projet Android Studio nommé `projetws` (Empty Activity, Java, API 26+)
2. Ajouter la permission Internet dans `AndroidManifest.xml`
3. Ajouter les dépendances **Volley** et **Gson** dans `build.gradle` puis synchroniser
4. Créer le fichier `res/xml/network_security_config.xml` pour autoriser le trafic HTTP vers `10.0.2.2`
5. Déclarer la config réseau dans `AndroidManifest.xml`
6. Créer le layout `activity_add_etudiant.xml` avec les champs : nom, prénom, ville (Spinner), sexe (RadioButton), bouton Ajouter
7. Ajouter le tableau de villes dans `res/values/strings.xml`
8. Créer la classe `beans/Etudiant.java`
9. Créer la classe `AddEtudiant.java` qui envoie les données via Volley et parse la réponse avec Gson
10. Déclarer `AddEtudiant` dans `AndroidManifest.xml` comme activité principale

### Points importants

- Utiliser `10.0.2.2` à la place de `localhost` dans l'URL depuis l'émulateur
- Android 9+ bloque le trafic HTTP par défaut — le fichier `network_security_config.xml` est obligatoire
- Vérifier les résultats dans **Logcat** avec les filtres `RESPONSE` et `ETUDIANT`

---

## Vérification finale

| Étape | À vérifier |
|---|---|
| Apache + MySQL démarrés | XAMPP Control Panel |
| Base `school` créée | phpMyAdmin |
| Services testés | Postman / ARC avant Android |
| URL dans Android | `10.0.2.2` et non `localhost` |
| Permission Internet | `AndroidManifest.xml` |
| Cleartext traffic | `network_security_config.xml` déclaré |
| Gradle synchronisé | Après ajout de Volley et Gson |

---

## Résultat attendu

Après avoir saisi un étudiant et cliqué sur Ajouter, le Logcat doit afficher la liste complète des étudiants parsée depuis la réponse JSON du serveur PHP.

---
