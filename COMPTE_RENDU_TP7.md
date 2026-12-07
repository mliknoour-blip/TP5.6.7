# Compte Rendu — TP7 Spring AI : Microservices « Calculatrice » agentiques avec MCP et Groq

- **Filière :** MPSRCC1 — Architecture MicroServices
- **Projet :** `calculatrice-spring-cloud` (Spring Boot `4.0.9`, Spring Cloud `2025.1.2`, Spring gRPC `1.0.3`, Spring AI `2.0.0`, Java `17`)
- **Dépôt de configuration :** `calculatrice-config-repo` (archivé dans `calculatrice-config-repo.zip` avec `.git`)

---

## 1. Architecture réalisée

| Programme | Port(s) | Rôle dans le TP7 |
| :--- | :--- | :--- |
| `eureka-service` | `8761` | Annuaire Eureka |
| `config-service` | `9999` | Serveur de configuration Git (`calculatrice-config-repo`) |
| `calcul-service` (×2) | `8081`/`9091` et `8083`/`9093` | REST + gRPC + Serveur MCP `POST /mcp` (`CalculTools`, 4 outils) |
| `historique-service` | `8082` | REST + client gRPC (`CalculGrpcClient`) + Serveur MCP `POST /mcp` (`HistoriqueTools`, 3 outils) |
| `gateway-service` | `8888` | Passerelle dynamique + Swagger UI unifié + routage MCP |
| `assistant-service` | `8090` | **Agent IA** (`CalculatriceAgent`, `AssistantController`), client MCP + client OpenAI pointant sur Groq (`openai/gpt-oss-120b`) |

---

## 2. Réponses aux questions du TP

### Partie A.4 — Questions de conception

1. **Conséquence d'une description vide ou trompeuse sur l'outil `division` :**
   Le LLM ne voit ni le code Java ni l'implémentation interne de l'outil ; il ne dispose que du nom, de la description et du schéma des paramètres. Si la description est vide ou trompeuse (par exemple « additionne deux nombres »), le LLM choisira le mauvais outil ou passera des arguments erronés lorsqu'on lui demandera une division ou une addition.

2. **Pourquoi le prompt système interdit-il au LLM de calculer lui-même ?**
   - **Fiabilité :** un LLM est un modèle probabiliste de langage et non une calculatrice exacte ; il peut commettre des erreurs arithmétiques (surtout sur de grands nombres ou des calculs enchaînés).
   - **Rôle des microservices :** la logique métier et les règles de validation (telles que `calcul.max-operande`) appartiennent exclusivement à `calcul-service` ; déléguer au microservice garantit l'unicité des règles et la traçabilité.

3. **Les clients existants sont-ils affectés par l'ajout du serveur MCP ? Pourquoi est-ce un avantage des microservices ?**
   Non, Swagger UI (REST) et `historique-service` (gRPC) ne sont pas affectés : `calcul-service` conserve intactes ses interfaces REST et gRPC et ajoute simplement le point d'entrée `POST /mcp` qui délègue à la même classe `Calculatrice`. C'est un avantage clé des microservices : on peut exposer un nouveau protocole pour des agents IA sans casser ni modifier les consommateurs existants.

4. **Dans l'étape 3 du cheminement A.2, qui appelle `calcul-service` et avec quel mécanisme ? Que resterait-il sans Groq ?**
   C'est **`historique-service`** (via `HistoriqueTools.enregistrerOperation`) qui appelle `calcul-service`, en utilisant le **client gRPC** du TP6 (`CalculGrpcClient` avec découverte Eureka et métadonnée `grpc.port`). Si l'on retirait Groq, il ne resterait de l'agent qu'une coquille technique (`AssistantController`, client MCP `ToolCallbackProvider`, mémoire `ChatMemory`), incapable de comprendre le langage naturel ou de décider quel outil appeler.

5. **Parmi les nouvelles propriétés, lesquelles vont dans le dépôt Git et laquelle ne doit jamais y figurer ?**
   - **Dans `calculatrice-config-repo` :** nom du serveur MCP (`spring.ai.mcp.server.name`), URL/endpoints des serveurs MCP (`spring.ai.mcp.client.streamable-http.connections.*`), nom du modèle (`spring.ai.openai.chat.model`), adresse de l'API Groq (`spring.ai.openai.base-url`) et température (`spring.ai.openai.chat.temperature`).
   - **Jamais dans le dépôt :** la **clé d'API Groq** (`GROQ_API_KEY`), car le dépôt Git et les points `/actuator/env` / Config Server sont lisibles en clair par toute personne atteignant le service ou la passerelle.

---

### Partie B — `calcul-service` devient un serveur MCP

- **Question B.1 (Points communs, différences entre `CalculController`, `CalculGrpcService` et `CalculTools`, et séparation `@McpTool`) :**
  - *Points communs :* ce sont trois adaptateurs d'entrée Spring qui appliquent la limite `calcul.max-operande` et délèguent le calcul métier à l'unique service `Calculatrice`.
  - *Différences :* `CalculController` expose du HTTP/REST (`/calcul/...` sur `8081`), `CalculGrpcService` expose du gRPC/Protobuf (`calcul.Calcul/Calculer` sur `9091`), et `CalculTools` expose des outils MCP JSON-RPC (`POST /mcp` sur `8081`).
  - *Pourquoi ne pas mettre `@McpTool` sur `CalculController` :* le contrôleur manipule des types HTTP (`ResponseEntity<String>`), des annotations web (`@RequestParam`) et porte `@RefreshScope` (dont le proxy dynamique perturbe la détection des `@McpTool`), alors que les outils MCP nécessitent `@McpTool`/`@McpToolParam` avec des descriptions rédigées pour le LLM.

- **Question B.2 (Pourquoi transformer `ArithmeticException` en exception avec message en clair plutôt que retourner `-1` ou `0` ?) :**
  C'est le **LLM** qui reçoit le retour de l'outil. S'il recevait `-1` ou `0`, il l'interpréterait comme le quotient mathématique et répondrait une valeur fausse ; en levant une exception avec un message explicite (`"Erreur : Division par 0 impossible"`), Spring AI renvoie un résultat d'outil en erreur que le LLM lit et explique fidèlement à l'utilisateur.

- **Question B.3 (Relèvement de `calcul.max-operande` à `5000`, `POST /actuator/refresh` sur `8081`, et factorisation) :**
  Après commit dans `calculatrice-config-repo` et `POST /actuator/refresh` sur l'instance `8081` uniquement, REST (`GET /calcul/somme`), gRPC (`localhost:9091`) et MCP (`somme` sur `8081`) acceptent tous `3000 + 1` sans redémarrage (`CalculController` utilise `@RefreshScope`, tandis que `CalculGrpcService` et `CalculTools` relisent `Environment` à chaque appel).
  Pour n'écrire la règle de limite qu'une seule fois, on peut soit créer une classe `@ConfigurationProperties(prefix = "calcul")` partagée (comme `HistoriqueParams`), soit déplacer la vérification `verifierLimite(a, b)` directement dans `Calculatrice` (ou un composant métier dédié).

---

### Partie C — `historique-service` devient un serveur MCP

- **Question C.1 (Lignes communes entre `HistoriqueTools.enregistrerOperation` et `OperationController.creer` et factorisation) :**
  Les deux méthodes vérifient que l'opérateur appartient à `OPERATEURS`, appellent `calculGrpcClient.calculer(operateur, a, b)`, capturent `StatusRuntimeException` (`INVALID_ARGUMENT` vs indisponibilité) et `IllegalStateException`, puis enregistrent l'opération via `operationService.ajouter(...)`.
  Pour éviter cette duplication, on peut déplacer la séquence « valider l'opérateur + appeler `calculGrpcClient` + enregistrer dans `OperationService` » dans une méthode métier de `OperationService`, qui retourne l'`Operation` ou lève une exception métier traduite ensuite en `ResponseEntity` côté REST et en phrase texte côté `HistoriqueTools`.

- **Question C.2 (Pourquoi `historique-service` appelle `calcul-service` en gRPC au lieu de laisser l'agent appeler `calcul-service` puis enregistrer le résultat ?) :**
  C'est `historique-service` qui doit **garantir l'exactitude et l'intégrité** des opérations enregistrées : si l'agent calculait d'abord puis transmettait le résultat en paramètre, le LLM pourrait halluciner, arrondir ou modifier le nombre entre les deux appels (ou un client pourrait enregistrer un calcul faux). En passant par gRPC, seul un résultat authentifié par `calcul-service` est stocké.

---

### Partie D — L'agent `assistant-service`

- **Question D.1 (Trajet exact de la question 5 et nombre d'aller-retours Groq pour la question 6) :**

  ```text
  Swagger UI
    ──(HTTP GET /chat)──▶ assistant-service (8090)
    ──(HTTPS: prompt + 7 outils)──▶ Groq (openai/gpt-oss-120b)
    ◀──(demande outil: enregistrerOperation("somme", 8, 2))──
    ──(MCP POST /mcp tools/call)──▶ historique-service (8082)
                                       │
                                       ├──(lit copie locale Eureka + metadata grpc.port)
                                       ▼
                                    calcul-service (9091 ou 9093) [gRPC Calculer]
                                       │ (trace: gRPC somme 8,2)
                                       ▼
                                    historique-service (OperationService.ajouter -> n°1)
    ◀──(MCP résultat texte: "Operation n°1 enregistree...")── assistant-service
    ──(HTTPS: résultat outil)──▶ Groq
    ◀──(réponse finale en français)── assistant-service ──▶ Swagger UI
  ```

  Pour la **question 6** (« Enregistre aussi le produit de 6 par 7, puis la division de 7 par 2 »), `openai/gpt-oss-120b` n'appelant qu'un outil à la fois, il faut **3 aller-retours HTTPS vers Groq** :
  1. Question → demande d'appel `enregistrerOperation("produit", 6, 7)`.
  2. Résultat n° 2 → demande d'appel `enregistrerOperation("division", 7, 2)`.
  3. Résultat n° 3 → rédaction de la réponse finale.

- **Question D.2 (6× question 2 vs 6× question 5) :**
  - Avec l'URL directe de l'étape D.4 (`http://localhost:8081` dans `assistant-service.properties`), les 6 appels `MCP somme` (question 2) apparaissent **uniquement dans la console de `calcul-service:8081`** (l'instance `8083` est ignorée).
  - Pour les 6 questions 5 (`enregistrerOperation`), les traces `gRPC somme` **alternent entre `8081` (`9091`) et `8083` (`9093`)**, comme à l'étape D.4 du TP6, car `CalculGrpcClient` consulte Eureka (`DiscoveryClient`) et répartit les appels à tour de rôle.

- **Question D.3 (Question 9 avec `conversation = autre` et persistance de la mémoire) :**
  Avec `conversation=autre`, l'agent ne retrouve pas le `10` calculé précédemment (il indique ne pas connaître la première opération ou demande de préciser), car `ChatMemory` isole l'historique par `conversationId` et la conversation `"autre"` est vide.
  Pour que la mémoire survive à un redémarrage d'`assistant-service`, il faut utiliser un `ChatMemoryRepository` persistant (par exemple **JDBC** adossé à une base de données relationnelle, ou un stockage externe comme Redis).

- **Question D.4 (Retrait temporaire de « tu ne calcules jamais toi-même… ») :**
  Sans cette consigne stricte, sur une opération simple comme `8 + 2`, le LLM répond fréquemment directement `10` sans appeler d'outil, et aucune trace n'apparaît dans `calcul-service`.

---

### Partie E — Comprendre ce que voit le LLM

- **Question E.1 (Requêtes HTTP vers Groq pour Q2 et Q1, et contenu de la 2e requête de Q2) :**
  - **Question 2 (« Combien font 8 plus 2 ? ») :** **2 requêtes HTTP** vers Groq (1re : question → demande d'appel `somme(8, 2)` ; 2e : résultat `10` → réponse finale).
  - **Question 1 (« Bonjour, que sais-tu faire ? ») :** **1 requête HTTP** vers Groq (réponse directe sans appel d'outil).
  - **Contenu supplémentaire de la 2e requête de Q2 :** le message assistant contenant la demande d'appel (`tool_calls`: `somme`, `{"a":8,"b":2}`) suivi du message rôle `tool` contenant le résultat retourné par le serveur MCP (`10`).

- **Question E.2 (Inconvénient quand une architecture expose des centaines d'outils) :**
  Envoyer des centaines de schémas JSON d'outils à chaque question (même un simple « Bonjour ») :
  1. **Augmente fortement la taille du prompt** (jusqu'à risquer de dépasser la fenêtre de contexte) ;
  2. **Augmente la latence et le coût** (consommation massive de jetons / quotas) ;
  3. **Dégrade la qualité du choix du LLM**, qui risque de confondre des outils similaires.

---

### Partie F — L'agent derrière la passerelle

- **Question F.1 (Comparaison des URL MCP D.4 vs F.2 avec TP4, et composant équivalent) :**
  À l'étape D.4 (`http://localhost:8081`), l'adresse est écrite en dur comme la route statique `http://localhost:8081` (TP4, E.2). À l'étape F.2 (`http://localhost:8888/calcul-service` + endpoint `/calcul-service/mcp`), la passerelle résout dynamiquement `lb://CALCUL-SERVICE` via Eureka, comme la route dynamique du TP4 (E.3/E.5). C'est **`gateway-service` (avec Spring Cloud LoadBalancer)** qui joue pour MCP le rôle joué par `LoadBalancer` pour OpenFeign au TP4 et par `CalculGrpcClient` pour gRPC au TP6.

- **Question F.2 (Alternative à `STATELESS` en mode `STREAMABLE` et inconvénient) :**
  On pourrait configurer des **sessions persistantes (*sticky sessions* / affinité de session)** au niveau de la passerelle (routage selon un cookie ou l'en-tête `Mcp-Session-Id` vers toujours la même instance).
  *Inconvénient :* perte de tolérance aux pannes et déséquilibre de charge — si l'instance associée tombe ou redémarre, la session est perdue et les appels échouent.

- **Question F.3 (Règle sur ce qu'un `/actuator/refresh` peut et ne peut pas modifier) :**
  `/actuator/refresh` met à jour uniquement les réglages relus dynamiquement (`logging.level.*`, beans `@RefreshScope`, `@ConfigurationProperties`, lectures dans `Environment`). Il ne recrée pas les **beans et connexions initialisés une seule fois au démarrage** (serveurs MCP `STREAMABLE`/`STATELESS`, connexions clientes MCP `mcpSyncClients`, configuration statique du client OpenAI) : ceux-ci imposent un redémarrage.

---

### Questions de synthèse

1. **Correspondance du tableau A.3 avec les étapes du TP :**
   - *Client (humain vs agent IA)* : **D.8** (requêtes en français depuis Swagger UI).
   - *Programmes (6 → 7)* : **D.2–D.7** (`assistant-service` sur `8090`, routé par la passerelle en **F.1**).
   - *Dépendances Maven (BOM Spring AI)* : **B.1**, **C.1**, **D.2**.
   - *Configuration Git + clé hors dépôt* : **B.3**, **C.3**, **D.1/D.4**, **E.1**, **F.2**.
   - *API (`POST /mcp` en plus de REST/gRPC)* : **B.4**, **C.3**, **D.7**.
   - *Annotation `@McpTool` vs `@GetMapping`* : **B.2**, **C.2**.
   - *Appels entre microservices (gRPC + MCP)* : **C.2**, **D.8** (req. 5 et 6).
   - *Découverte des outils (`tools/list`)* : **D.7** (`GET /outils`), **E.1**.
   - *Décision d'appel par le LLM* : **D.8**, **E.1**.
   - *Mémoire `ChatMemory`* : **D.5**, **D.8** (req. 9), **D.3**.
   - *Erreurs en texte pour le LLM* : **B.2**, **C.2**, **D.8** (req. 4 et 7).
   - *Dépendance externe (Groq)* : **D.1**, **D.8**.

2. **Trajet complet de `GET :8888/assistant-service/chat?question=Enregistre la somme de 1 et 2` (mode F.2) :**

   ```text
   1. Swagger UI ──(HTTP REST GET :8888/assistant-service/chat?...)──▶ gateway-service (8888)
   2. gateway-service ──(consulte copie locale Eureka: ASSISTANT-SERVICE → 8090)──▶ assistant-service (8090)
   3. assistant-service ──(HTTPS OpenAI API: system + ChatMemory + question + 7 outils)──▶ Groq
   4. Groq ──(HTTPS: tool_call enregistrerOperation("somme", 1, 2))──▶ assistant-service
   5. assistant-service ──(MCP JSON-RPC POST :8888/historique-service/mcp)──▶ gateway-service
   6. gateway-service ──(consulte Eureka: HISTORIQUE-SERVICE → 8082)──▶ historique-service (8082)
   7. historique-service (CalculGrpcClient) ──(Eureka: CALCUL-SERVICE + grpc.port=9091/9093)
        ──(gRPC HTTP/2 Protobuf Calculer("somme", 1, 2))──▶ calcul-service (9091 ou 9093)
   8. calcul-service ──(gRPC resultat=3.0)──▶ historique-service (stocke op dans OperationService)
   9. historique-service ──(MCP résultat texte)──▶ gateway-service ──▶ assistant-service
  10. assistant-service ──(HTTPS: résultat outil)──▶ Groq ──(réponse rédigée)──▶ assistant-service ──▶ gateway-service ──▶ Swagger UI
   ```

3. **Les quatre façons d'exposer les calculs de `calcul-service` :**
   - **REST direct (TP3) :** client Swagger / navigateur / passerelle ; contrat HTTP/OpenAPI ; adresse en dur (`:8081`) ou dynamique via Eureka + passerelle (`:8888/calcul-service/...`).
   - **REST via OpenFeign (TP4) :** client `historique-service` ; contrat interface Java `@FeignClient` ; adresse `lb://CALCUL-SERVICE` résolue par Eureka + LoadBalancer.
   - **gRPC (TP6) :** client `historique-service` ; contrat Protobuf (`calcul.proto`) ; adresse IP + métadonnée `grpc.port` lues dans Eureka par `CalculGrpcClient`.
   - **MCP (TP7) :** client `assistant-service` ; contrat JSON Schema découvert dynamiquement par `tools/list` (`@McpTool`) ; adresse statique `localhost:8081` (D.4) puis passerelle `http://localhost:8888` + `/calcul-service/mcp` avec Eureka (F.2).

4. **`assistant-service` vs `historique-service`, et duplication derrière la passerelle :**
   - *Points communs :* Spring Boot 4, mêmes dépendances socles (`webmvc`, `eureka-client`, `spring-cloud-starter-config`, `actuator`, `springdoc`), configuration locale minimale + fichier dédié dans `calculatrice-config-repo`, inscription Eureka, route dynamique `/xxx-service/**` et exposition dans Swagger UI de la passerelle.
   - *Différences :* `assistant-service` ne contient ni logique métier, ni OpenFeign, ni gRPC, ni Lombok ; il embarque Spring AI (client OpenAI/Groq + client MCP + `ChatMemory`) et exige `GROQ_API_KEY`.
   - *Deux instances d'`assistant-service` :* la passerelle répartirait bien les appels `GET /chat`, mais comme `ChatMemory` est en mémoire vive locale, une conversation poursuivie sur l'autre instance perdrait son contexte. Il faut externaliser le stockage avec un **`ChatMemoryRepository` JDBC** (base partagée).

5. **Les trois leviers de prévisibilité et exemples d'erreurs :**
   - *Prompt système :* mal configuré (sans interdiction de calculer ou sans consigne `JE NE SAIS PAS`), le LLM calcule mentalement sans appeler `calcul-service` ou répond à des questions hors périmètre.
   - *Description des outils :* vide ou fausse, le LLM appelle le mauvais outil (ex. `somme` pour une division) ou inverse les paramètres.
   - *Température :* trop élevée (ex. `1.2`), les réponses et appels JSON deviennent erratiques (`tool_use_failed`, oubli d'outils).

6. **Erreurs impossibles vs erreurs possibles :**
   - *Impossibles :* erreur de calcul arithmétique (dès lors que l'outil est appelé), dépassement silencieux de `calcul.max-operande`, division par zéro non détectée, ou altération des opérations stockées par `OperationService`.
   - *Possibles :* le LLM oublie d'appeler l'outil, choisit le mauvais outil, inverse `a` et `b` (ex. `soustraction(5, 12)` pour « 12 moins 5 »), génère un JSON invalide, ou reformule mal le résultat dans sa réponse finale.

7. **Structure gRPC + MCP et nombre de protocoles :**
   `assistant-service` appelle `calcul-service` et `historique-service` en **MCP** (adresses fournies au client MCP, routées par la passerelle via Eureka), et `historique-service` appelle `calcul-service` en **gRPC** (`CalculGrpcClient` + Eureka). L'agent n'a besoin ni d'OpenFeign ni de gRPC car toute communication avec les microservices passe par `ToolCallbackProvider` en MCP.
   Une requête qui enregistre une opération traverse **4 protocoles différents** : **HTTP/REST** (client ↔ passerelle ↔ agent), **HTTPS** (agent ↔ Groq), **MCP JSON-RPC sur HTTP** (agent ↔ passerelle ↔ historique), et **gRPC / Protobuf sur HTTP/2** (historique ↔ calcul).

8. **Sécurité de `GROQ_API_KEY` :**
   - *Deux risques sur GitHub :* (1) vol et abus immédiat de la clé (épuisement des quotas / facturation) ; (2) persistance définitive de la clé dans l'historique Git même après suppression dans un commit ultérieur (et exposition via `/actuator/env` ou Config Server).
   - *En production :* Spring Cloud Config utilise le chiffrement `{cipher}...` déchiffré par Config Server ou l'intégration avec **HashiCorp Vault**. On ne l'a pas rangée dans `calculatrice-config-repo` car ce dépôt est servi en clair et accessible à tous.

9. **Ajout d'un nouveau canal (Telegram, Discord, interface web) :**
   La logique agentique est encapsulée dans `CalculatriceAgent.repondre(conversationId, question)`, indépendante du transport HTTP. Ajouter un bot Telegram revient à écrire un contrôleur/listener qui transmet l'ID du chat Telegram comme `conversationId` et la question à `CalculatriceAgent`, sans modifier ni `CalculatriceAgent`, ni les serveurs MCP, ni les microservices métiers.

10. **Commandes sans IntelliJ (build + lancement des 7 programmes dans l'ordre) :**
    ```powershell
    # Compilation depuis calculatrice-spring-cloud/
    mvn clean package -DskipTests
    ```
    Dans 7 terminaux distincts :
    ```powershell
    java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
    java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.grpc.server.port=9093
    java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar
    java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
    $env:GROQ_API_KEY="<VOTRE_CLE_GROQ>"
    java -jar assistant-service/target/assistant-service-0.0.1-SNAPSHOT.jar
    ```

11. **Propriétés ajoutées à `calculatrice-config-repo` et classement :**
    - `calcul-service.properties` : `spring.ai.mcp.server.name`, `version`, `protocol` (`STREAMABLE` → `STATELESS`), `type`, `annotation-scanner.enabled` → **nécessite un redémarrage**.
    - `historique-service.properties` : `spring.ai.mcp.server.name`, `version`, `protocol` (`STREAMABLE` → `STATELESS`), `type`, `annotation-scanner.enabled` → **nécessite un redémarrage**.
    - `assistant-service.properties` :
      - `spring.ai.openai.base-url`, `spring.ai.openai.chat.model`, `spring.ai.openai.chat.temperature` → **nécessite un redémarrage**.
      - `spring.ai.mcp.client.streamable-http.connections.calcul.url`, `.endpoint`, `.historique.url`, `.endpoint`, `spring.ai.mcp.client.type`, `spring.ai.mcp.client.toolcallback.enabled` → **nécessite un redémarrage**.
      - `logging.level.org.springframework.ai` (`DEBUG` / `INFO`) → **appliquée par `POST /actuator/refresh`**.
    - **Jamais dans le dépôt :** `GROQ_API_KEY` (variable d'environnement locale uniquement).

---

## 3. Tableau D.8 & Captures à compléter après exécution avec `GROQ_API_KEY`

| N° | Question (`conversation=tp7`) | Réponse obtenue (Swagger UI) | Traces consoles observées |
| :---: | :--- | :--- | :--- |
| 1 | `Bonjour, que sais-tu faire ?` | *(à exécuter avec `GROQ_API_KEY`)* | `assistant-service` seul |
| 2 | `Combien font 8 plus 2 ?` | *(à exécuter)* | `calcul-service`: `MCP somme 8+2` |
| 3 | `Multiplie 6 par 7` | *(à exécuter)* | `calcul-service`: `MCP produit 6*7` |
| 4 | `Divise 7 par 0` | *(à exécuter)* | `calcul-service`: `MCP division 7/0` |
| 5 | `Enregistre dans l'historique la somme de 8 et 2` | *(à exécuter)* | `historique-service`: `MCP enregistrerOperation` → `gRPC` → `calcul-service`: `gRPC somme 8,2` |
| 6 | `Enregistre aussi le produit de 6 par 7, puis la division de 7 par 2` | *(à exécuter)* | 2 appels `enregistrerOperation` + `gRPC` |
| 7 | `Enregistre la racine de 9` | *(à exécuter)* | `historique-service`: `MCP enregistrerOperation racine 9...` |
| 8 | `Quelles opérations ai-je enregistrées ?` | *(à exécuter)* | `historique-service`: `MCP listerOperations` |
| 9 | `Et maintenant, multiplie le résultat de la première par 3` | *(à exécuter)* | `calcul-service`: `MCP produit 10*3` |
| 10 | `Quelle est la capitale de la Tunisie ?` | *(à exécuter)* | Aucun outil (`JE NE SAIS PAS`) |

### Liste des captures exigées (pages 28–29)
- [ ] **7 consoles / fenêtre Services :** lignes `started on port` `8761`, `9999`, `8081`, `8083`, `8082`, `8090`, `8888`.
- [ ] **Tableau de bord Eureka (`http://localhost:8761`) :** 5 services (`CALCUL-SERVICE (2)`, `CONFIG-SERVICE (1)`, `ASSISTANT-SERVICE (1)`, `HISTORIQUE-SERVICE (1)`, `GATEWAY-SERVICE (1)`).
- [ ] **Config Server (`http://localhost:9999/assistant-service/default`) + `git log --oneline`**.
- [ ] **`GET /outils` :** les 7 outils MCP.
- [ ] **Tableau D.8 :** captures Swagger UI *Responses* + traces consoles pour Q1..Q10.
- [ ] **Étape E.1 (DEBUG) :** console `assistant-service` montrant le prompt, l'appel d'outil renvoyé par Groq et le résultat.
- [ ] **Étape F.2 (`STATELESS`) :** consoles `calcul-service:8081` et `calcul-service:8083` montrant l'alternance `MCP somme 8+2`.
