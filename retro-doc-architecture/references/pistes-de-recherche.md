# Pistes de recherche par sujet

`git grep` fonctionne à l'identique sous Windows, macOS et Linux et ignore les fichiers non versionnés. Avec PowerShell et bash, garder les motifs entre guillemets simples ; dans `cmd.exe`, utiliser des guillemets doubles.

Adapter les motifs à la stack repérée à l'étape 1. Une recherche vide ne prouve pas l'absence : essayer une autre formulation avant d'écrire « Non trouvé dans le dépôt ».

## API exposées

```
git grep -nE '@(Rest)?Controller|@(Get|Post|Put|Delete|Patch|Request)Mapping|@Path\('
git grep -nE '(app|router)\.(get|post|put|delete|patch)\('
git grep -nE '@(app|router)\.(get|post|put|delete|patch|route)\('
git ls-files '*openapi*' '*swagger*' '*.proto' '*.wsdl' '*.graphql'
```

## API et services consommés

```
git grep -nE 'RestTemplate|WebClient|RestClient|FeignClient|HttpClient|axios|fetch\(|requests\.(get|post|put)'
git grep -nIE 'https?://' -- '*.yml' '*.yaml' '*.properties' '*.json' '*.env*'
```

## Messages (Kafka, JMS, RabbitMQ)

```
git grep -nE '@KafkaListener|KafkaTemplate|KafkaProducer|KafkaConsumer|StreamsBuilder|@JmsListener|@RabbitListener'
git grep -niE 'topic|group[.-]?id|bootstrap' -- '*.yml' '*.yaml' '*.properties'
git ls-files '*.avsc'
```

Relever pour chaque topic : sens, clé, format, groupe de consommation, gestion des rejets.

## Données

```
git grep -nE '@Entity|@Document|@Table|@Collection|CrudRepository|JpaRepository|CouchbaseRepository|MongoRepository'
git grep -niE 'datasource|jdbc:|couchbase|mongodb|redis|elasticsearch' -- '*.yml' '*.yaml' '*.properties' '*.xml'
git ls-files '*.sql' '*migration*' '*changelog*' '*.n1ql'
```

Ces résultats peuvent afficher des identifiants de connexion : ne pas les recopier.

## Traitements planifiés

```
git grep -nE '@Scheduled|@EnableBatchProcessing|CronJob|cron'
```

## Déploiement et configuration

```
git ls-files '*.gitlab-ci.yml' '*Dockerfile*' '*docker-compose*' '*Chart.yaml' '*values*.yaml' '*kustomization*' '*.tf'
git grep -nE '^kind:' -- '*.yml' '*.yaml'
git grep -nE 'include:|stages:|environment:' -- '*.gitlab-ci.yml'
git grep -nE 'replicas|resources:|livenessProbe|readinessProbe|limits:' -- '*.yml' '*.yaml'
```

Un `include:` GitLab qui pointe vers un autre projet cache une partie de la CI : le noter comme question ouverte.

## Transverse

```
git grep -niE 'SecurityFilterChain|@PreAuthorize|@Secured|oauth2|jwt|keycloak'
git grep -niE '@Retry|@CircuitBreaker|resilience4j|DeadLetter|\.DLT|dlq'
git grep -niE 'actuator|micrometer|prometheus|opentelemetry|dynatrace|logback|log4j'
git grep -nE 'TODO|FIXME|HACK|@Deprecated'
```

## Historique

```
git log --since='12 months ago' --name-only --pretty=format:
git shortlog -sn --no-merges HEAD
```

La première commande montre les zones qui bougent le plus. La seconde sert à savoir à qui poser les questions ; ne pas publier de classement de personnes dans le dossier.
