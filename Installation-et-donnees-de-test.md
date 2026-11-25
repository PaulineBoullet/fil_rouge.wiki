# Installation et données de test

## Prérequis

- Ruby 3.3.5 (voir `.ruby-version`)
- PostgreSQL, en local
- Bundler

## Installation

```bash
git clone https://github.com/PaulineBoullet/fil_rouge.git
cd fil_rouge
bundle install
bin/rails db:create db:migrate db:seed
bin/dev
```

L'application tourne alors sur http://localhost:3000. La base de développement s'appelle `fil_rouge_development`.

Après un `git pull`, pensez à relancer `bundle install` et `bin/rails db:migrate` si un coéquipier a ajouté une gem ou une migration.

## Compte de test

| Adresse | Mot de passe |
|---|---|
| `test@filrouge.fr` | `password` |

Le compte est créé par le seed. On peut aussi s'inscrire depuis la page de connexion.

## Données de test

Le seed (`db/seeds.rb`) part de deux jeux de mails fictifs, rangés en fichiers `.eml` dans `db/seeds/emails/` :

| Dossier | Contenu | Période |
|---|---|---|
| `luna_terra/` | 9 mails de clients d'un cabinet comptable, avec des pièces jointes difficiles à lire (scans, photos, fax) | du 18 au 24 novembre 2026 |
| `kelenn_conseil/` | 9 mails de clients d'un cabinet de conseil RH, et un fil de 8 mails avec la Clinique Vétérinaire des Pins | du 5 au 24 novembre 2026 |

Le seed crée le compte de test, 4 prompts, 4 collaborateurs, 9 entreprises et 11 contacts, puis lit chaque fichier `.eml` avec la gem `mail` :

- le collaborateur et le contact sont cherchés parmi l'expéditeur et les destinataires du mail ;
- si l'expéditeur est une adresse « no-reply », c'est l'adresse de `Reply-To` qui compte ;
- le champ `content` reçoit le fichier `.eml` complet : en-têtes, texte et pièces jointes encodées ;
- un mail sans `Message-ID` en reçoit un, construit à partir du nom du fichier ;
- les mails sans contact client sont ignorés : c'est le cas du mail interne et de la notification du CRM.

On obtient 24 mails.

**Le seed ne crée aucune synthèse.** Le champ `emails.summary` reste vide et les tables `company_summaries` et `contact_summaries` restent vides, pour qu'on puisse tester le job de synthèse IA sur des données neuves.

Pour repartir d'une base propre :

```bash
bin/rails db:seed:replant
```

## Voir les mails dans l'interface

Sans synthèse, le dashboard s'ouvre sur la date du jour, où il n'y a aucun mail. Il faut choisir une date entre le 5 et le 24 novembre 2026 dans la barre de dates, ou passer la date dans l'adresse, par exemple http://localhost:3000/?date=2026-11-24.

Deux contacts n'ont pas d'entreprise, parce qu'ils écrivent depuis une messagerie générique : Thomas Riou (`mail.example`) et Anne Le Goff (`gmail.com`). Ils apparaissent dans la liste des contacts mais pas sur le dashboard, qui regroupe les échanges par entreprise.

Toutes les personnes, entreprises et adresses des jeux de test sont fictives.
