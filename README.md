# TP5 Spring Cloud : Configuration centralisée de la « Calculatrice »

**Matière :** Architecture MicroServices · **Filière :** MPSRCC1 · **Faculté des Sciences de Sfax** (2026-2027)
**Étudiant(e) :** Hanen Akermi 

---

## Sommaire

1. [Présentation et architecture](#1-présentation-et-architecture)
2. [Partie A : Questions de conception](#2-partie-a--questions-de-conception)
3. [Partie B : Dépôt Git de configuration](#3-partie-b--dépôt-git-de-configuration)
4. [Partie C : Serveur de configuration](#4-partie-c--serveur-de-configuration-config-service)
5. [Partie D : Les clients](#5-partie-d--les-clients-calcul-service-et-historique-service)
6. [Partie E : Modifier la configuration à chaud](#6-partie-e--modifier-la-configuration-sans-redémarrer)
7. [Partie F : Profils dev et prod](#7-partie-f--profils-dev-et-prod)
8. [Problèmes rencontrés et solutions](#8-problèmes-rencontrés-et-solutions)
9. [Questions de synthèse](#9-questions-de-synthèse)
10. [Commandes de lancement](#10-annexe--lancement-sans-intellij)

---

## 1. Présentation et architecture

Dans ce TP, l'architecture du TP4 (annuaire, passerelle, deux instances de `calcul-service`, `historique-service`) est complétée par un **serveur de configuration** (`config-service`) qui lit un **dépôt Git** et sert les propriétés aux microservices par une API REST.

| Programme | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire des services |
| config-service | 9999 | Serveur de configuration (lit le dépôt Git) |
| gateway-service | 8888 | Passerelle |
| calcul-service (instance 1) | **8084** | Client de config, profil dev |
| calcul-service (instance 2) | 8083 | Client de config, profil prod |
| historique-service | 8082 | Client de config, profil dev |

> **Remarque :** le port 8081 prévu dans l'énoncé étant occupé sur mon poste, l'instance 1 de `calcul-service` a été lancée sur le port **8084**. Les URL et captures de ce rapport utilisent donc 8084 à la place de 8081.

**Structure du projet :**

```
IdeaProjects/
├── calculatrice-spring-cloud/      <- projet Maven (5 modules)
│   ├── eureka-service
│   ├── config-service
│   ├── calcul-service
│   ├── historique-service
│   └── gateway-service
└── calculatrice-config-repo/       <- dépôt Git de configuration
    ├── application.properties
    ├── calcul-service(.properties | -dev | -prod)
    └── historique-service(.properties | -dev | -prod)
```

**Ordre de lancement :** eureka-service → config-service → calcul-service → historique-service → gateway-service.

---

## 2. Partie A : Questions de conception

**1. Pourquoi `historique-service` ne peut-il pas obtenir l'adresse du serveur de configuration auprès de l'annuaire ?**
Parce que la configuration est lue *au tout début* du démarrage, avant la création des beans et avant l'inscription dans Eureka. Les réglages du client Eureka (`eureka.instance.*`) viennent justement du serveur de configuration : il y a donc une dépendance circulaire. L'adresse du serveur de configuration doit être connue d'avance, dans le fichier local (`spring.config.import`).

**2. Le serveur de configuration tombe en panne.**
- Les calculs **continuent** de fonctionner : les microservices en marche ont déjà chargé leur configuration en mémoire, ils n'interrogent pas le serveur à chaque requête.
- Si l'on **relance** `calcul-service` pendant la panne : avec `optional:` le démarrage continue sans configuration distante, mais `@Value("${calcul.max-operande}")` ne trouve plus sa valeur et le démarrage échoue (`Could not resolve placeholder`), ce que confirme l'expérience D.2 (capture ci-dessous).

**3. Refresh envoyé à une seule instance.**
Via la passerelle, les réponses de `GET /calcul/config` alternent : l'instance rafraîchie renvoie la nouvelle valeur, l'autre l'ancienne. Le problème : deux instances du même service donnent des réponses différentes à la même requête (incohérence).

---

## 3. Partie B : Dépôt Git de configuration

Le dépôt `calculatrice-config-repo` est créé à côté du projet (et non dedans) pour avoir deux historiques Git indépendants.

<img width="1002" height="460" alt="Capture d&#39;écran 2026-11-21 212542" src="https://github.com/user-attachments/assets/6e6beb89-af03-4b66-b8e5-86a3369a9f2e" />


Fichiers créés : `application.properties`, `calcul-service.properties`, `calcul-service-dev.properties`, `calcul-service-prod.properties`, `historique-service.properties`, `historique-service-dev.properties`, `historique-service-prod.properties`.

```bash
git init
git add .
git commit -m "Configuration initiale de la calculatrice"
git log --oneline
```



**Question B.1 : identifiants déclarés à l'annuaire.**
`eureka.instance.instance-id=${spring.application.name}:${server.port}` donne `calcul-service:8084` pour l'instance 1 et `calcul-service:8083` pour l'instance 2. Chaque instance substitue les `${...}` **elle-même**, avec les valeurs de son propre environnement local : `spring.application.name` vient de son `application.properties` local et `server.port` du fichier local ou de la ligne de commande (`--server.port=8083`). Le serveur de configuration ne remplace pas les `${...}`.

---

## 4. Partie C : Serveur de configuration (`config-service`)

Module Spring Boot avec les dépendances `spring-cloud-config-server`, `eureka-client` et `actuator`. La classe principale porte l'annotation `@EnableConfigServer`. Configuration :

```properties
spring.application.name=config-service
server.port=9999
spring.cloud.config.server.git.uri=file:///C:/Users/User/IdeaProjects/calculatrice-config-repo
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
eureka.instance.instance-id=${spring.application.name}:${server.port}
eureka.instance.prefer-ip-address=true
management.endpoints.web.exposure.include=health
```

### C.5 : Lancement et interrogation de l'API

Le serveur s'inscrit dans Eureka sous le nom `CONFIG-SERVICE` (statut **UP**, `config-service:9999`) :

<img width="1913" height="981" alt="Capture d&#39;écran 2026-11-21 213137" src="https://github.com/user-attachments/assets/8a02778b-e65b-4385-9bab-4976e7e17fa5" />


`GET http://localhost:9999/calcul-service/default` : deux sources (`calcul-service.properties` puis `application.properties`), `calcul.max-operande = 1000`, et `version` = identifiant du commit servi :
<img width="1917" height="686" alt="Capture d&#39;écran 2026-11-21 213156" src="https://github.com/user-attachments/assets/d5da6665-16dd-4716-97e7-c5744b108c1d" />


| N° | URL (préfixe `http://localhost:9999`) | Résultat |
|---|---|---|
| 1 | `/calcul-service/default` | OK, voir capture ci-dessus |
| 2 | `/calcul-service/dev` | ![calcul-service/dev](images/16-config-calcul-dev.png) |
| 3 | `/calcul-service/prod` | ![calcul-service/prod](images/17-config-calcul-prod.png) |
| 4 | `/historique-service/dev` | ![historique-service/dev](images/18-config-historique-dev.png) |
| 5 | `/application/default` | ![application/default](images/19-config-application-default.png) |
| 6 | `/inconnu-service/default` | ![inconnu-service/default](images/20-config-inconnu-service.png) |
| 7 | `/calcul-service-dev.properties` | ![format properties](images/21-config-calcul-dev-properties.png) |
| 8 | `/calcul-service/default/master` | ![label master](images/22-config-calcul-default-master.png) |

**Question C.1.** Le client retient **100** (source `calcul-service-dev.properties`). Le client parcourt `propertySources` dans l'ordre et prend la première définition : c'est la règle n°2 du tableau A.2 (fichier *service + profil*) qui l'emporte sur la n°3 (fichier *service*).

**Question C.2.** C'est à la fois un avantage et un inconvénient. Avantage : un nouveau service reçoit directement les propriétés communes sans configuration préalable. Inconvénient : si `spring.application.name` est mal orthographié, le service ne reçoit que les propriétés communes, sans erreur, et ne reçoit pas ses propres propriétés. Le problème n'est détecté qu'ensuite (valeur manquante ou valeur par défaut inattendue), ce qui rend le diagnostic plus difficile.

---

## 5. Partie D : Les clients `calcul-service` et `historique-service`

### D.1 / D.2 : calcul-service client de configuration

- Dépendances ajoutées : `spring-cloud-starter-config` et `spring-boot-starter-actuator`.
- `application.properties` local réduit à : nom, port, `spring.config.import=optional:configserver:http://localhost:9999`, adresse Eureka, exposition Actuator (`health,env,refresh`), `management.endpoint.env.show-values=always`, `springdoc.show-actuator=true`.
- `ConfigController` (`@RefreshScope`, `@Value`) expose `GET /calcul/config`.
- `CalculController` (`@RefreshScope`) applique la limite `calcul.max-operande` via `verifierLimite`.

Swagger UI de `calcul-service` avec la rubrique **Actuator** (`/actuator/refresh`, `/actuator/env`, `/actuator/health`) :

<img width="1377" height="962" alt="Capture d&#39;écran 2026-11-21 225218" src="https://github.com/user-attachments/assets/3c1b7662-2b70-44b8-a62c-8c727d230d90" />


**Question D.1.** Pour `server.port` et `spring.application.name`, `/actuator/env/...` indiquerait une source **locale** (`application.properties` du module ou ligne de commande), et non `configserver:...`, car ces propriétés ne viennent pas du dépôt (cf. A.2).

**Question D.2 : expérience (config-service arrêté, relance de calcul-service).**
Dans IntelliJ, `ConfigServiceApplication` est arrêté et les instances `calcul-service` (8083 et 8084) et `historique-service` sont en erreur (`PlaceholderResolutionException`, *Could not resolve placeholder*) :



Avec `optional:`, le serveur injoignable n'est pas bloquant au début, mais l'erreur survient plus loin, lors de la création des beans, quand `@Value("${calcul.max-operande}")` ne trouve pas sa valeur. Sans `optional:`, le microservice refuse de démarrer immédiatement avec un message explicite (serveur de configuration injoignable), plus clair. **Conclusion :** un microservice dépend fortement de son serveur de configuration au démarrage ; `optional:` ne suffit pas si des propriétés obligatoires n'ont pas de valeur de repli (`${propriete:valeur}`).

### D.5 : historique-service

- Même ajout de dépendances et même `application.properties` allégé.
- Classe `HistoriqueParams` (`@ConfigurationProperties(prefix = "historique")`, Lombok `@Getter @Setter`) enregistrée avec `@EnableConfigurationProperties`.
- `HistoriqueConfigController` expose `GET /operations/config`, et `OperationController` refuse `POST /operations` avec un statut **409** quand l'historique est plein.

<img width="1817" height="965" alt="Capture d&#39;écran 2026-11-24 143742" src="https://github.com/user-attachments/assets/82bcd525-4ddd-4cf4-ae05-e03c0c6f80ab" />


| N° | Requête | Statut attendu | Capture |
|---|---|---|---|
| 1 | `GET /operations/config` | 200 | ![GET /operations/config](images/23-historique-config.png) |
| 2 | `POST /operations` somme 8+2 | 201 | ![POST somme](images/24-historique-post-somme.png) |
| 3 | `POST /operations` produit 5000×2 | 400 (limite 1000) | ![POST produit 400](images/25-historique-post-limite-400.png) |
| 4 | `POST /operations` division 7/0 | 400 | ![POST division 0](images/26-historique-division-zero.png) |
| 5 | `GET /operations` | 200 | ![GET /operations](images/27-historique-get-operations.png) |

### D.6 : Vérification à travers la passerelle

Le tableau de bord Eureka affiche bien les quatre services : `CALCUL-SERVICE` (2 instances : 8084 et 8083), `CONFIG-SERVICE`, `GATEWAY-SERVICE` et `HISTORIQUE-SERVICE`, tous **UP** :
<img width="1898" height="966" alt="Capture d&#39;écran 2026-11-22 161909" src="https://github.com/user-attachments/assets/308ededa-a130-4a29-9195-c88f1a6e4ad7" />


Swagger UI de la passerelle (`http://localhost:8888/swagger-ui/index.html`) avec les contrôleurs de `calcul-service` :

<img width="1863" height="1016" alt="Capture d&#39;écran 2026-11-24 143855" src="https://github.com/user-attachments/assets/07b4c6bd-7563-40b6-8b2c-95f3a0a84d71" />


**Question D.3.** Deux moyens d'empêcher n'importe quel client de lire la configuration via la passerelle :
1. **Au niveau de la passerelle :** ne pas exposer `config-service` (exclure ce service du *discovery locator* ou ne définir que des routes explicites vers `calcul-service` et `historique-service`), ou protéger la route (authentification).
2. **Au niveau de Spring Cloud Config :** chiffrer les valeurs sensibles (`{cipher}...`, `/encrypt`) pour qu'aucun secret n'apparaisse en clair dans le dépôt, et sécuriser le serveur (Spring Security, accès réservé au réseau interne).

---

## 6. Partie E : Modifier la configuration sans redémarrer

### E.1 : Modification du dépôt

`calcul-service.properties` modifié puis validé :

```properties
calcul.max-operande=2000
calcul.message=Limite relevee a 2000 (modification E.1)
```

```bash
git add .
git commit -m "Limite de calcul-service relevee a 2000"
```


Le serveur voit la modification immédiatement : `calcul.max-operande = 2000`, avec un nouveau `version` (nouveau commit) et la propriété `calculatrice.equipe` modifiée (E.3) :

<img width="1878" height="305" alt="Capture d&#39;écran 2026-11-22 165744" src="https://github.com/user-attachments/assets/50bc036b-fce4-4a28-911f-3fe06d6129ea" />


**Avant le refresh :** le microservice n'a pas été prévenu, la limite reste 1000. `GET /calcul/somme?a=1500&b=1` sur le port 8084 renvoie une erreur :

<img width="1188" height="610" alt="Capture d&#39;écran 2026-11-22 163021" src="https://github.com/user-attachments/assets/e26b8492-5cf1-4f19-ad8a-09acdb517641" />


### E.2 : `POST /actuator/refresh`



Après `POST /actuator/refresh` sur l'instance 8084, la même requête renvoie **1501** :

<img width="1847" height="647" alt="Capture d&#39;écran 2026-11-22 163315" src="https://github.com/user-attachments/assets/ed51eada-9e77-4479-afb0-136100f3f3b9" />


Après refresh de l'instance 8083 également, elle répond elle aussi 1501 (chaque instance doit être rafraîchie séparément) :
<img width="1300" height="522" alt="Capture d&#39;écran 2026-11-22 163328" src="https://github.com/user-attachments/assets/8d9aa610-59a4-4d40-bfb5-f81c875d99aa" />


`GET /calcul/config` sur 8084 après refresh : `maxOperande` = 2000, nouveaux `message` et `equipe` (`@RefreshScope`) :


**Question E.1.** Le refresh concerne le **client** : c'est lui qui conserve les propriétés en mémoire. Le serveur de configuration est sans état : il relit le dépôt Git à chaque requête et ne garde rien en mémoire, donc il n'a rien à recharger.

### E.3 : `@ConfigurationProperties` contre `@Value`

Modification du dépôt (`historique.max-operations=2`, `calculatrice.equipe` modifié) puis refresh d'`historique-service`. Résultats attendus : `maxOperations = 2` (bean `@ConfigurationProperties` re-rempli), mais `equipe` garde l'ancienne valeur (`@Value` dans un bean sans `@RefreshScope`). 

**Question E.2 : ce qui est relu après un refresh.**

| Cas | Relu après refresh ? |
|---|---|
| `@Value` dans un bean `@RefreshScope` | **Oui** : le bean est détruit et recréé à la prochaine utilisation |
| `@Value` dans un bean ordinaire | **Non** : garde la valeur du démarrage |
| Attribut d'un bean `@ConfigurationProperties` | **Oui** : les setters sont rappelés sur le même objet |

**Règle de conception :** pour une configuration modifiable à chaud, regrouper les propriétés dans un bean `@ConfigurationProperties` (setters) ou placer `@RefreshScope` sur les beans qui lisent des `@Value`. Éviter les `@Value` dans les beans ordinaires.

**Question E.3 : modification non validée.**
Le serveur sert la version **validée** (commit) du dépôt : sans `git commit`, la nouvelle valeur n'apparaît pas, `version` ne change pas et le refresh ne modifie rien. Après le commit, la valeur et la `version` changent et le refresh la transmet. Le commit est donc ce qui « publie » la configuration. Un serveur qui clone un dépôt distant (`https://...`) se comporte de la même façon, et il faut en plus un `git push` pour que la modification arrive sur le dépôt distant lu par le serveur.

---

## 7. Partie F : Profils dev et prod

Lancement :
- Instance 8084 : `--spring.profiles.active=dev`
- Instance 8083 : `--server.port=8083 --spring.profiles.active=prod`
- historique-service : `--spring.profiles.active=dev`

| Test | Résultat attendu | Capture |
|---|---|---|
| F.1 : `GET /calcul/config` (dev) | `profil: dev`, `maxOperande: 100` | ![config dev](images/31-calcul-config-dev.png) |
| F.1 : somme 150+1 | 400, limite 100 | ![limite 100](images/32-calcul-somme-limite-100.png) |
| F.2 : `GET :8888/calcul-service/calcul/config` (2 réponses) | alternance dev (100) / prod (1 000 000) | ![gateway dev](images/33-gateway-config-dev.png) ![gateway prod](images/34-gateway-config-prod.png) |
| F.3 : historique en dev | `maxOperations: 3`, 409 à la 4ᵉ opération | ![historique dev](images/35-historique-dev-config.png) ![409 historique plein](images/36-historique-dev-409.png) |

**Question F.1.** Pour l'instance prod, `calculatrice.equipe` et les réglages `eureka.instance.*` viennent de `application.properties` du dépôt (fichier commun servi à tous), le serveur fusionnant tous les fichiers applicables. Il ne fallait **pas** les recopier dans `calcul-service-prod.properties` : cela dupliquerait les valeurs et irait contre l'objectif de centralisation.

**Question F.2.** Créer dans le dépôt le fichier `application-prod.properties` avec :
```properties
eureka.instance.lease-renewal-interval-in-seconds=30
```
Il n'est servi qu'aux services lancés en profil `prod`, et il l'emporte sur `application.properties` pour ce profil. Les autres profils ne sont pas touchés.

---

## 8. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Port 8081 occupé | Un autre programme utilisait le port | Instance 1 de `calcul-service` lancée sur le **8084** |
| Swagger UI d'`historique-service` : `Failed to fetch` (CORS) | Avec `eureka.instance.prefer-ip-address=true`, l'adresse publiée est l'IP `192.168.115.1` : Swagger envoie ses requêtes vers cette IP depuis une page ouverte sur `localhost`, d'où l'erreur CORS | Dans `application.properties` du dépôt : `eureka.instance.prefer-ip-address=false` et `eureka.instance.hostname=localhost`, puis commit et refresh (voir la capture 15, où la valeur `false` et `localhost` sont servies) |
| Démarrage en erreur quand `config-service` est arrêté | `@Value` sans valeur de repli, alors que `optional:` laisse le démarrage continuer | Toujours démarrer `config-service` avant les clients (expérience D.2) |


---

## 9. Questions de synthèse

**1. Tableau A.3 : étape où la différence est observée.**

| Aspect | Étape |
|---|---|
| Nombre de programmes | C.5 (config-service dans Eureka), D.6 (quatre services) |
| Dépendances Maven | C.2, D.1, D.5 |
| Emplacement des propriétés | B.1, D.2 |
| Réglages communs | B.1 (`application.properties`), D.4 requête 6 |
| Changer une valeur | E.1 et E.2 |
| Environnements | F.1, F.2, F.3 |
| Historique des modifications | B.2, `git log` et champ `version` (C.5, E.1) |
| Lecture d'une propriété en Java | D.3 (`@Value`), D.5 (`@ConfigurationProperties`) |
| Points Actuator | D.1, D.4, E.2 |
| Ordre de lancement | Prérequis, partie C |

**2. Trajet de démarrage d'`historique-service` en profil dev.**
1. Lecture du `application.properties` local : nom `historique-service`, port 8082, `spring.config.import`, adresse Eureka.
2. Profil actif `dev` (ligne de commande).
3. Requête HTTP vers `config-service` : `GET http://localhost:9999/historique-service/dev`.
4. `config-service` lit dans Git : `historique-service-dev.properties`, `historique-service.properties`, `application.properties`, et renvoie le JSON.
5. Ajout de ces sources à l'environnement, devant le fichier local.
6. Inscription dans Eureka (`POST` vers `http://localhost:8761/eureka`), démarrage de Tomcat sur 8082.
- Valeur obtenue pour `historique.max-operations` : **3** (fichier `-dev`, qui l'emporte sur 50 de `historique-service.properties`).

**3. Propriétés qui restent dans le fichier local.**
- `spring.application.name` : c'est le `{nom}` envoyé au serveur pour demander la configuration.
- `spring.config.import` : l'adresse du serveur doit être connue avant de pouvoir le contacter.
- `server.port` : deux instances du même service ont le même nom mais des ports différents (la ligne de commande suffit).

**4. `optional:`.** Avantage : le microservice démarre même si le serveur est injoignable (résilience, utile en développement). Inconvénient : l'erreur est reportée et plus difficile à comprendre (voir D.2), et le service peut tourner avec une mauvaise configuration. En **production**, je choisirais **sans** `optional:` (*fail fast*) pour ne jamais démarrer avec une configuration incomplète.

**5. Spring Cloud Bus.** Il introduit un **bus de messages** (broker RabbitMQ ou Kafka) auquel tous les microservices sont connectés. Un seul `POST /actuator/busrefresh` sur une instance diffuse l'ordre de rafraîchissement à toutes les instances, et remplace donc `/actuator/refresh`.

**6. `@Value` + `@RefreshScope` contre `@ConfigurationProperties`.**

| Critère | `@Value` + `@RefreshScope` | `@ConfigurationProperties` |
|---|---|---|
| Écriture | Une annotation par propriété | Une classe pour un groupe (préfixe) |
| Conversion | Automatique, par propriété | Automatique, *relaxed binding* (tirets, camelCase) |
| Au refresh | Bean recréé à la prochaine utilisation | Setters rappelés sur le même objet, sans `@RefreshScope` |
| Préférable pour | Une ou deux valeurs isolées | Groupes de propriétés, configuration structurée |

**7. Chiffrement.** Une valeur s'écrit `{cipher}...` dans le dépôt (obtenue via `POST /encrypt`). La **clé** (symétrique `encrypt.key` ou keystore) est détenue par le **serveur de configuration**, qui déchiffre la valeur (`/decrypt`) avant de l'envoyer au client (par défaut). Le dépôt Git ne contient jamais le secret en clair.

**8. Passerelle cliente du serveur de configuration.** Ajouter `spring-cloud-starter-config` (et Actuator), mettre `spring.application.name=gateway-service` et `spring.config.import=optional:configserver:http://localhost:9999` dans le fichier local, et créer `gateway-service.properties` dans le dépôt. On gagne la centralisation et l'historique Git de la configuration de la passerelle, et son rechargement à chaud. L'annuaire pourrait l'être aussi techniquement, mais cela casse l'ordre de lancement (l'annuaire démarre en premier) et crée une dépendance circulaire avec `config-service` qui s'inscrit dans l'annuaire : on ne le fait pas.

**9. Retour à la configuration précédente.** `git revert <commit>` dans le dépôt de configuration (un nouveau commit annule le précédent), puis un `POST /actuator/refresh` sur **chaque** instance (ou un seul `busrefresh` avec Spring Cloud Bus). Aucun redémarrage n'est nécessaire.

**10. Mode `native`.** On perd l'historique, l'audit (qui a changé quoi), les branches/tags (labels) et le retour arrière avec `git revert`. Il suffit pour des tests locaux ou un développement sur un seul poste.

**11. Commandes : voir l'annexe ci-dessous.**

---

## 10. Annexe : lancement sans IntelliJ

```bash
# Construction des cinq modules (à la racine de calculatrice-spring-cloud)
mvn clean package -DskipTests

# 1. Annuaire
java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar

# 2. Serveur de configuration
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar

# 3. calcul-service : instance 1 (dev) et instance 2 (prod)
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8084 --spring.profiles.active=dev
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod

# 4. historique-service (dev)
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev

# 5. Passerelle
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```


