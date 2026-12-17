# Modèles des documents

Les valeurs ci-dessous sont des exemples fictifs : ne rien en reprendre dans le dossier.

Style : phrases courtes, tableaux pour les inventaires, un schéma par idée, 12 éléments au plus par schéma (au-delà, découper). Dans Mermaid, mettre entre guillemets les libellés contenant des espaces, accents, parenthèses ou barres obliques.

## 00-synthese.md

Une à deux pages, compréhensibles sans ouvrir le code.

````markdown
# Nom de l'application - Synthèse

| | |
|---|---|
| Dépôt | groupe/projet |
| Branche et commit analysés | main, a1b2c3d |
| Date d'analyse | AAAA-MM-JJ |
| Statut | Généré depuis le code, à relire par l'équipe |

## À quoi sert l'application
Trois à cinq phrases en langage métier.

## Contexte

```mermaid
flowchart LR
  portail["Portail client"] -->|"REST"| app["Service commandes"]
  app -->|"topic commandes-v1"| kafka[("Kafka")]
  app --> bdd[("Couchbase")]
```

## Dépendances
| Système | Sens | Moyen | Si indisponible | Source |
|---|---|---|---|---|

## Points d'attention
Cinq au plus, avec leur conséquence concrète pour un projet.

## Aller plus loin
Liens vers les documents 01 à 07.
````

## 01-architecture.md

- Schéma des composants internes (`flowchart`)
- Composants : `| Composant | Responsabilité | Dépend de | Source |`
- Stack : `| Technologie | Version | Usage | Source |`
- Choix structurants : constat, conséquence, source. La raison d'un choix est rarement dans le code : sans trace écrite, la mettre en question ouverte.

## 02-interfaces.md

- API exposées : `| Méthode | Chemin | Rôle | Authentification | Source |`
- API consommées : `| Système | Opération | Timeout / reprise | Source |`
- Messages : `| Topic ou file | Sens | Clé | Format | Groupe | Rejets | Source |`
- Fichiers échangés, s'il y en a

## 03-donnees.md

- Stockages : `| Stockage | Type | Contenu | Source |`
- Entités principales en `erDiagram` (champs structurants seulement)
- Cycle de vie : création, mise à jour, expiration, purge
- Données personnelles repérées : nom du champ et emplacement

## 04-flux.md

Pour chaque flux : déclencheur, résultat, diagramme, cas d'erreur, sources.

````markdown
## Flux 1 - Création d'une commande

**Déclencheur :** `POST /commandes`
**Résultat :** commande enregistrée et événement publié

```mermaid
sequenceDiagram
  participant P as Portail
  participant S as Service commandes
  participant C as Couchbase
  participant K as Kafka
  P->>S: POST /commandes
  S->>C: Enregistre la commande
  S->>K: Publie commandes-v1
  S-->>P: 201
```

| Étape | Source |
|---|---|
| Réception | `src/.../CommandeController.java:42` |

**En cas d'erreur :** si la publication échoue, la commande reste enregistrée sans événement (source : `src/.../CommandeService.java:67`).
````

## 05-deploiement.md

- Chaîne CI/CD : `| Étape | Job | Déclenchement | Source |`
- Ressources déployées : `| Ressource | Type | Réplicas | CPU / mémoire | Sondes | Source |`
- Configuration : `| Variable | Rôle | Secret (oui/non) | Source |`, sans valeur pour les secrets
- Différences entre environnements

## 06-transverse.md

- Sécurité : authentification, autorisations, chiffrement
- Erreurs : reprises, timeouts, rejets, idempotence
- Observabilité : journaux, métriques, traces, sondes

## 07-questions-ouvertes.md

- Questions : `| N° | Question | Pourquoi c'est important | Indice | À qui | Réponse |`, de la plus bloquante à la moins bloquante
- Écarts entre la documentation existante et le code
- Dette constatée : fait, source, conséquence
- Périmètre non analysé
