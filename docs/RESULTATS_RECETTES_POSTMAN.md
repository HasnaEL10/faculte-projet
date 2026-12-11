# Résultats des recettes Postman — exécution utilisateur

**Réalisé par :** Hasna Elhassani  
**Encadré par :** Pr. Mohammed ACHKARI BEGDOURI

**Projet :** Gestion de faculté — microservices, Kafka et JWT  
**Périmètre :** tests manuels observés dans Postman sur la nouvelle copie du projet.  
**Référence des captures :** [`docs/captures/recettes-utilisateur/`](captures/recettes-utilisateur/)

## Synthèse des résultats

| Test | Scénario | Résultat observé | Verdict |
|---|---|---:|---|
| T01 | Connexion ADMIN | 200 | Conforme |
| T02 | Connexion avec mauvais mot de passe | 401 | Conforme |
| T03 | GET filière sans authentification | 401 | Conforme |
| T04 | Connexion USER | 200 | Conforme |
| T04 | GET filière avec USER | 200 | Conforme |
| T05 | GET liste des filières avec USER | 403 | Conforme |
| T06 | POST filière avec USER | 403 | Conforme |
| T07 | Création filière DCC | 201, ID 3 | Conforme |
| Supplémentaire | Création filière TEST | 201, ID 4 | Hors séquence principale |
| T08 | Création d’un code DCC dupliqué | 409 | Conforme |
| Création préparatoire | Création étudiant lié à DCC | 201, étudiant ID 3 | Conforme |
| T09 | GET étudiant ID 3, avec filière projetée | 200 | Conforme |
| T10 | Modification DCC, libellé `Cloud & DevOps` | 200 | Conforme |
| T11 | Suppression DCC ID 3 et propagation Kafka | Log `DELETED id=3`; projection étudiant `active: false` | Effet confirmé |
| T12 | Création étudiant avec filière inactive | 409 | Conforme |
| T13 | GET étudiant inexistant ID 99999 | 404 | Conforme |
| T14 | Refresh token présenté à une API métier | 401 | Conforme |
| T15 | Renouvellement avec refresh token valide | 200 | Conforme |
| T16 | Access token altéré présenté à une API métier | 401 | Conforme |

## Précisions sur les preuves

- Le statut HTTP **204** du DELETE de la filière DCC ID 3 n’a pas été capturé dans cette série. La propagation de la suppression est établie par le log Kafka `DELETED id=3` et la lecture Étudiant montrant `active: false`.
- Une capture de DELETE `/api/filieres/1` renvoyant 204 existe, mais elle est explicitement hors T11 : elle ne prouve pas la suppression de la filière DCC ID 3.
- Une capture de GET filière a été renommée comme telle : ce n’était pas une capture de PUT. Le PUT T10 est attesté par sa capture distincte.
- La capture `image-88.png` n’était pas présente dans les fichiers téléversés disponibles ; elle n’est donc pas incluse.

## Captures originales

Les fichiers de `docs/captures/recettes-utilisateur/` sont des copies renommées des captures Postman envoyées, sans retouche graphique. Certaines captures de login/refresh affichent des jetons. **Ces jetons sont des secrets : ne pas les publier, les remettre à un tiers ou les réutiliser ; les renouveler avant toute nouvelle utilisation.**

## Modifications apportées à la copie de travail

- Ajout de `compose.yaml` pour démarrer MySQL 8.4 et Kafka 3.9.1 avec des volumes et contrôles de santé.
- Configuration des URL/identifiants DB et de l’adresse Kafka par variables d’environnement, en gardant des valeurs par défaut locales compatibles avec les recettes.
- Adaptation de l’utilisateur MySQL de développement à une connexion depuis le service hôte (`faculte`@`%`) pour permettre la connexion aux ports publiés Docker.
- Ajout d’un workflow GitHub Actions sur JDK 21 exécutant `./mvnw clean verify`.

## Vérification dans l’environnement de préparation

La commande `./mvnw -q test` n’a pas pu compiler : Maven a signalé `release version 21 not supported`. Java 21 est disponible comme runtime, mais le `javac` actif est en version 11. `docker compose config` n’a pas pu être exécuté car Docker n’est pas installé dans cet environnement. Le workflow CI et Compose sont donc ajoutés mais restent à vérifier après le push, dans un environnement équipé de JDK 21 complet et Docker. Ces limites ne permettent pas de conclure à un défaut du code ; contrôler le statut GitHub Actions et lancer `docker compose up -d` sur la machine de développement.
