# Mini-projet de gestion de faculté

## Microservices, Kafka et sécurité JWT

**Réalisé par :** Hasna Elhassani  
**Encadré par :** Pr. Mohammed ACHKARI BEGDOURI

---

## Présentation

Ce projet met en œuvre une application de gestion de faculté composée de trois microservices Spring Boot :

- **Auth** (`9000`) : authentification, émission et renouvellement des jetons JWT.
- **Filière** (`8081`) : gestion des filières et publication des événements métier.
- **Étudiant** (`8082`) : gestion des étudiants et lecture de la projection locale des filières.
- **Kafka** (`9092`) : propagation asynchrone des événements de filière.
- **MySQL** (`3306`) : persistance des données.

Les captures de preuve présentées dans ce dépôt sont uniquement celles de la session Postman, rangées dans [`docs/captures/recettes-utilisateur/`](docs/captures/recettes-utilisateur/). Aucune autre série de captures n’est utilisée comme preuve des résultats ci-dessous.

## Prérequis

- JDK 21 complet (JDK, avec `javac`)
- Docker Desktop ou Docker Engine
- Maven Wrapper inclus (`mvnw` / `mvnw.cmd`)
- Postman, pour reproduire les recettes

## Démarrage local reproductible

### 1. Dépendances MySQL et Kafka

Si MySQL et Kafka ne sont pas déjà lancés, démarre-les à la racine du projet :

```bash
docker compose up -d
```

Le fichier `compose.yaml` démarre MySQL 8.4 et Kafka 3.9.1. MySQL initialise les bases et l’utilisateur de développement au premier démarrage via `sql/01_initialisation.sql`. Les ports sont publiés uniquement sur la machine locale. Si tes conteneurs MySQL/Kafka du projet sont déjà actifs, ne lance pas une deuxième instance Compose en parallèle : les ports `3306` et `9092` sont déjà utilisés. Utilise les conteneurs en cours ou arrête-les avant de démarrer Compose.

Pour vérifier l’état :

```bash
docker compose ps
```

Pour arrêter les conteneurs sans supprimer les données :

```bash
docker compose down
```

Pour réinitialiser les bases locales (cela supprime les données du volume MySQL) :

```bash
docker compose down -v
docker compose up -d
```

### 2. Compiler

Il faut un **JDK 21 complet**, y compris `javac`. Depuis la racine :

```bash
./mvnw clean verify
```

Sous Windows :

```bat
mvnw.cmd clean verify
```

### 3. Générer les clés et lancer les services

Dans IntelliJ IDEA, importer le projet Maven, puis lancer une fois la configuration `.run/Generer cles RSA.run.xml`. Elle crée les clés locales dans `auth-service/keys/` (elles sont exclues de Git). Ensuite, lancer les configurations Auth, Filière et Étudiant, ou démarrer chaque application avec les configurations d’exécution IntelliJ fournies.

Les services utilisent par défaut MySQL `localhost:3306`, Kafka `localhost:9092`, et les ports HTTP Auth `9000`, Filière `8081`, Étudiant `8082`. Les paramètres DB/Kafka peuvent être remplacés par variables d’environnement `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` et `KAFKA_BOOTSTRAP_SERVERS`.

> Les identifiants intégrés sont uniquement des identifiants pédagogiques locaux. Ne pas utiliser ces valeurs en production ni committer de secrets réels.

## Résultats des recettes Postman

Les résultats détaillés et les limites de preuve sont documentés dans [`docs/RESULTATS_RECETTES_POSTMAN.md`](docs/RESULTATS_RECETTES_POSTMAN.md).

| Test | Scénario | Statut observé |
|---|---|---:|
| T01 | Login ADMIN | 200 |
| T02 | Login avec mauvais mot de passe | 401 |
| T03 | GET filière sans authentification | 401 |
| T04 | Login USER | 200 |
| T04 | GET filière avec USER | 200 |
| T05 | GET liste des filières avec USER | 403 |
| T06 | POST filière avec USER | 403 |
| T07 | Création de la filière DCC, ID 3 | 201 |
| T08 | Code DCC dupliqué | 409 |
| T09 | GET étudiant ID 3 avec filière projetée | 200 |
| T10 | Modification de la filière DCC | 200 |
| T11 | Suppression propagée par Kafka ; projection `active: false` | Effet confirmé |
| T12 | Création étudiant avec filière inactive | 409 |
| T13 | GET étudiant inexistant | 404 |
| T14 | Refresh token présenté à une API métier | 401 |
| T15 | Refresh token valide | 200 |
| T16 | Access token altéré | 401 |

La session inclut aussi des requêtes préparatoires/supplémentaires, répertoriées dans le rapport. Le statut HTTP 204 de suppression de la filière DCC ID 3 n’est pas capturé ; T11 est attesté par le log Kafka `DELETED id=3` et la projection inactive côté Étudiant.

## Vérification et CI

Le workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) lance `./mvnw clean verify` sur JDK 21 à chaque push et pull request.

Dans l’environnement où cette copie a été préparée, `./mvnw -q test` n’a pas pu compiler : Maven a signalé `release version 21 not supported`, car le compilateur `javac` disponible était en version 11 malgré la présence d’un runtime Java 21. Docker n’était pas installé ici non plus ; le fichier Compose n’a donc pas pu être démarré et validé dans cet environnement. Ces limites ne confirment ni n’infirment la compilation ou le démarrage sur une installation JDK 21 et Docker fonctionnels. Après le premier push, vérifier l’onglet **Actions** sur GitHub pour connaître le résultat réel du workflow.

## Captures Postman

Les captures d’origine de la session, renommées sans retouche graphique, se trouvent uniquement dans `docs/captures/recettes-utilisateur/`. Certaines affichent des JWT. Ces jetons doivent être considérés comme exposés : les renouveler, et ne pas redistribuer les captures contenant des secrets.
