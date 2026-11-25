# Fonctionnement de l'application

## Les pages

L'application a deux parties, que l'on retrouve dans la barre latérale.

**Consultation**, en trois niveaux :

| Niveau | Page | Contenu |
|---|---|---|
| 1 | Dashboard (`/`) | Une carte par entreprise ayant échangé à la date choisie, avec sa synthèse, le nombre de mails et le nombre de contacts |
| 2 | Entreprise (`/companies/:id`) | La synthèse de l'entreprise, puis une carte par contact ayant échangé à cette date, avec sa synthèse |
| 3 | Contact (`/contacts/:id`) | La synthèse du contact, puis ses mails de la date, avec pour chacun le collaborateur, la date et l'heure d'envoi, le résumé et le contenu |

**Paramètres**, pour tenir l'annuaire à jour : entreprises, contacts, collaborateurs et prompts. Chaque liste a un champ de recherche, et les formulaires de création et de modification s'ouvrent dans une fenêtre modale. Une suppression demande une confirmation.

## La date affichée

Les trois pages de consultation montrent les mails et les synthèses d'une seule date. La date est lue dans l'adresse (`?date=2026-11-24`) et transmise dans les liens, si bien qu'on reste sur le même jour en passant d'une entreprise à ses contacts.

Sans date dans l'adresse, ou avec une date invalide, l'application prend la dernière date pour laquelle une synthèse d'entreprise existe. S'il n'y a encore aucune synthèse, elle prend la date du jour. Le bouton « Aujourd'hui » de la barre de dates ramène à cette même date par défaut.

Ce choix est fait dans `ApplicationController#set_date`.

## Le traitement des mails

Deux traitements, en cours de développement, alimentent la base :

1. **L'import des mails** crée les lignes de la table `emails`. Il rattache chaque mail à un collaborateur et à un contact d'après les adresses de l'expéditeur et des destinataires. Le `message_id` évite d'importer deux fois le même mail.
2. **Le job de synthèse IA** remplit `emails.summary`, puis crée les synthèses de la journée dans `contact_summaries` et `company_summaries`. Pour une entreprise, il utilise le prompt qui lui est associé.

Les jobs passent par Solid Queue, qui stocke sa file d'attente dans la même base PostgreSQL.

## Choix techniques

- **Rails 8.1** avec le gabarit minimal du Wagon : Bootstrap 5.3, Simple Form, Font Awesome, Sprockets et importmap.
- **Devise** pour l'authentification. Toutes les pages, sauf celles de Devise, demandent d'être connecté.
- **Turbo et Stimulus** pour la fenêtre modale (`modal_controller.js`) et la fenêtre de confirmation de suppression (`confirm_controller.js`), qui remplace la boîte de dialogue du navigateur.
- **Français par défaut**, avec la gem `rails-i18n` : messages d'erreur, noms des mois, noms des modèles et des attributs (`config/locales/fr.yml`). Le fuseau horaire est celui de Paris.
- **Recherche** avec `ILIKE`, insensible à la casse : sur le nom, le prénom et l'adresse des contacts et des collaborateurs, sur le nom et le domaine des entreprises, sur le nom et le contenu des prompts.
