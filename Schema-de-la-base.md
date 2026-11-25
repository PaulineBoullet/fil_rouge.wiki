# Schéma de la base

La base PostgreSQL contient huit tables métier. Les tables `solid_queue_*`, `solid_cache_*` et `solid_cable_*`, créées par Rails pour les jobs, le cache et les WebSockets, ne figurent pas sur le schéma.

```mermaid
erDiagram
    prompts ||--o{ companies : "sert à résumer"
    companies |o--o{ contacts : "regroupe"
    companies ||--o{ company_summaries : "a pour synthèses"
    contacts ||--o{ contact_summaries : "a pour synthèses"
    contacts ||--o{ emails : "échange"
    employees ||--o{ emails : "échange"

    users {
        bigint id PK
        string email UK "obligatoire"
        string encrypted_password "obligatoire"
        string reset_password_token UK
        datetime reset_password_sent_at
        datetime remember_created_at
    }
    employees {
        bigint id PK
        string email UK "obligatoire"
        string first_name "obligatoire"
        string last_name "obligatoire"
    }
    prompts {
        bigint id PK
        string name "obligatoire"
        text content "obligatoire"
    }
    companies {
        bigint id PK
        bigint prompt_id FK "facultatif"
        string name "obligatoire"
        string domain UK "obligatoire"
    }
    contacts {
        bigint id PK
        bigint company_id FK "facultatif"
        string email UK "obligatoire"
        string first_name "obligatoire"
        string last_name "obligatoire"
    }
    emails {
        bigint id PK
        bigint contact_id FK "obligatoire"
        bigint employee_id FK "obligatoire"
        string message_id UK
        string subject
        text content
        text summary
        datetime sent_at "indexé"
    }
    company_summaries {
        bigint id PK
        bigint company_id FK "obligatoire"
        text summary
        datetime generated_at
    }
    contact_summaries {
        bigint id PK
        bigint contact_id FK "obligatoire"
        text summary
        datetime generated_at
    }
```

Toutes les tables ont aussi les colonnes `created_at` et `updated_at`, omises sur le schéma.

## Rôle des tables

| Table | Contenu | Alimentée par |
|---|---|---|
| `users` | Comptes qui se connectent à l'application | Devise (inscription, connexion) |
| `employees` | Collaborateurs de l'organisation, reconnus par leur adresse mail | Saisie dans les paramètres |
| `prompts` | Consignes données à l'IA pour rédiger les synthèses | Saisie dans les paramètres |
| `companies` | Entreprises clientes, reconnues par leur domaine de messagerie | Saisie dans les paramètres |
| `contacts` | Interlocuteurs chez les clients | Saisie dans les paramètres |
| `emails` | Mails échangés entre un collaborateur et un contact | Import des mails |
| `company_summaries` | Synthèse des échanges avec une entreprise, à une date | Job de synthèse IA |
| `contact_summaries` | Synthèse des échanges avec un contact, à une date | Job de synthèse IA |

La table `users` n'a aucun lien avec les autres : un utilisateur connecté voit les échanges de tous les collaborateurs. Les collaborateurs (`employees`) ne se connectent pas, ils servent seulement à rattacher les mails.

## Relations et suppressions

| Relation | Obligatoire | Si le parent est supprimé |
|---|---|---|
| Une entreprise utilise un prompt | Non | Les entreprises perdent leur prompt (`nullify`) |
| Un contact appartient à une entreprise | Non | Les contacts restent, sans entreprise (`nullify`) |
| Un mail concerne un contact | Oui | Les mails du contact sont supprimés |
| Un mail concerne un collaborateur | Oui | Les mails du collaborateur sont supprimés |
| Une synthèse d'entreprise concerne une entreprise | Oui | Les synthèses sont supprimées |
| Une synthèse de contact concerne un contact | Oui | Les synthèses sont supprimées |

Un contact peut rester sans entreprise, par exemple quand il écrit depuis une messagerie générique comme gmail.com : rattacher ce domaine à une entreprise y mettrait tous les clients qui l'utilisent.

## Index

- **Index uniques** : `users.email`, `users.reset_password_token`, `employees.email`, `companies.domain`, `contacts.email` et `emails.message_id`. Le `message_id` est l'identifiant que porte chaque mail ; son unicité empêche d'importer deux fois le même message.
- **Index simples** : toutes les clés étrangères, et `emails.sent_at`, parce que les pages filtrent les mails par date.

## Validations des modèles

Les validations strictes portent sur les tables saisies à la main. Les tables alimentées par l'import et par le job restent plus souples, puisque leur fonctionnement était encore à définir au moment de la création de la base.

| Modèle | Validations |
|---|---|
| `Employee` | Prénom, nom et adresse obligatoires ; adresse unique et au bon format ; adresse mise en minuscules avant l'enregistrement |
| `Contact` | Mêmes règles que `Employee` |
| `Company` | Nom et domaine obligatoires ; domaine unique, en minuscules, au format `exemple.fr` |
| `Prompt` | Nom et contenu obligatoires |
| `Email` | `message_id` obligatoire et unique |
| `CompanySummary`, `ContactSummary` | Texte de la synthèse et date de génération obligatoires |

Le format des adresses est contrôlé avec `URI::MailTo::EMAIL_REGEXP`, l'expression fournie par Ruby. Celui des domaines l'est avec `/\A[a-z0-9-]+(\.[a-z0-9-]+)+\z/`.
