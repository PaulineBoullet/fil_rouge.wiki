# User stories et routes

Cette page reprend l'onglet *User Stories* du tableau « User stories template (AI Week) », à jour au 25 novembre 2026.

**Objectif de l'application** : avoir un résumé des échanges entre collaborateurs et clients au sein d'une organisation.

## Vue d'ensemble

| # | User story | Tables utilisées | Routes |
|---|---|---|---|
| 1 | En tant qu'utilisateur, je peux me connecter avec mon email et mon mot de passe | `users` | 3 |
| 2 | En tant qu'utilisateur, je peux consulter la synthèse des échanges avec chaque entreprise | `companies`, `contacts`, `emails`, `company_summaries` | 1 |
| 3 | En tant qu'utilisateur, je peux consulter la synthèse des échanges avec chaque contact d'une entreprise | `companies`, `contacts`, `contact_summaries` | 1 |
| 4 | En tant qu'utilisateur, je peux consulter les mails échangés avec un contact | `employees`, `contacts`, `emails` | 1 |
| 5 | En tant qu'utilisateur, je peux créer, modifier et supprimer une entreprise de l'annuaire | `prompts`, `companies` | 6 |
| 6 | En tant qu'utilisateur, je peux créer, modifier et supprimer un contact de l'annuaire | `companies`, `contacts` | 6 |
| 7 | En tant qu'utilisateur, je peux créer, modifier et supprimer un collaborateur de mon organisation | `employees` | 6 |
| 8 | En tant qu'utilisateur, je peux créer, modifier et supprimer un prompt | `prompts` | 6 |

Les user stories 2 à 4 correspondent aux trois niveaux de consultation : le dashboard présente les entreprises, la page d'une entreprise présente ses contacts, la page d'un contact présente ses mails. Ces trois pages affichent les mails et les synthèses d'une seule date, choisie dans la barre de dates (voir [Fonctionnement de l'application](Fonctionnement-de-l-application)).

## Détail par user story

### 1. Se connecter

**Pour que** l'utilisateur accède à l'interface principale, qui donne accès aux échanges de tous les collaborateurs de l'organisation.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/users/sign_in` | `devise/sessions#new` |
| POST | `/users/sign_in` | `devise/sessions#create` |
| DELETE | `/users/sign_out` | `devise/sessions#destroy` |

Ces routes sont créées par `devise_for :users`. Devise ajoute aussi celles de l'inscription (`/users/sign_up`, `/users/edit`) et de la réinitialisation du mot de passe (`/users/password/...`), qui ne font pas l'objet d'une user story. Toutes les autres pages exigent d'être connecté (`before_action :authenticate_user!` dans `ApplicationController`).

### 2. Consulter la synthèse des échanges avec chaque entreprise

**Pour que**, niveau 1, l'utilisateur visualise sur le dashboard du jour une carte par entreprise avec laquelle il y a eu un échange, avec la dernière synthèse générée à partir des mails échangés avec ses contacts.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/` | `pages#dashboard` |

### 3. Consulter la synthèse des échanges avec chaque contact d'une entreprise

**Pour que**, niveau 2, l'utilisateur visualise une carte par contact de l'entreprise choisie, avec la dernière synthèse générée à partir des mails échangés avec ce contact.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/companies/:id` | `companies#show` |

### 4. Consulter les mails échangés avec un contact

**Pour que**, niveau 3, l'utilisateur visualise la liste des mails du contact choisi, avec pour chacun le collaborateur concerné, la date d'envoi, le résumé et le contenu.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/contacts/:id` | `contacts#show` |

### 5. Gérer les entreprises

**Pour que** l'utilisateur renseigne le nom de l'entreprise, son domaine de messagerie (qui sert à y rattacher les contacts) et le prompt utilisé pour générer sa synthèse.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/companies` | `companies#index` |
| GET | `/companies/new` | `companies#new` |
| POST | `/companies` | `companies#create` |
| GET | `/companies/:id/edit` | `companies#edit` |
| PATCH | `/companies/:id` | `companies#update` |
| DELETE | `/companies/:id` | `companies#destroy` |

### 6. Gérer les contacts

**Pour que** l'utilisateur renseigne le prénom, le nom et l'adresse mail du contact, et puisse le rattacher à une entreprise.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/contacts` | `contacts#index` |
| GET | `/contacts/new` | `contacts#new` |
| POST | `/contacts` | `contacts#create` |
| GET | `/contacts/:id/edit` | `contacts#edit` |
| PATCH | `/contacts/:id` | `contacts#update` |
| DELETE | `/contacts/:id` | `contacts#destroy` |

### 7. Gérer les collaborateurs

**Pour que** l'utilisateur renseigne le prénom, le nom et l'adresse mail du collaborateur, qui sert à lui rattacher les mails qu'il envoie et reçoit.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/employees` | `employees#index` |
| GET | `/employees/new` | `employees#new` |
| POST | `/employees` | `employees#create` |
| GET | `/employees/:id/edit` | `employees#edit` |
| PATCH | `/employees/:id` | `employees#update` |
| DELETE | `/employees/:id` | `employees#destroy` |

### 8. Gérer les prompts

**Pour que** l'utilisateur gère les modèles de prompt qu'il associe ensuite aux entreprises pour générer leurs synthèses.

| Verbe | Chemin | Contrôleur#action |
|---|---|---|
| GET | `/prompts` | `prompts#index` |
| GET | `/prompts/new` | `prompts#new` |
| POST | `/prompts` | `prompts#create` |
| GET | `/prompts/:id/edit` | `prompts#edit` |
| PATCH | `/prompts/:id` | `prompts#update` |
| DELETE | `/prompts/:id` | `prompts#destroy` |

## Remarques

- **Pas d'action `show` pour les collaborateurs et les prompts** : `resources :employees, except: :show` et `resources :prompts, except: :show`. Leur liste suffit, et les formulaires s'ouvrent dans une fenêtre modale.
- **Deux pages pour les entreprises** : `companies#index` sert à gérer l'annuaire depuis les paramètres, alors que le dashboard du jour est servi par `pages#dashboard`.
- **Routes `PUT`** : `resources` crée aussi, pour `update`, une route `PUT` identique à la route `PATCH`. Elle n'est pas reprise dans le tableau.
