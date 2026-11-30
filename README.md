# Level UP Bot

Bot Discord développé sur mesure pour la communauté gaming **Level UP** : modération, vérification des nouveaux membres, système de niveaux, jeu de cartes à collectionner, mini-jeux, tickets, tournois et événements.

> **À propos de ce dépôt**
> Le code complet du bot est privé. Ce dépôt en présente un **extrait** représentatif (point d'entrée, quelques commandes et événements) pour illustrer l'architecture et le style de code. Il n'est pas exécutable seul : les modules `database/`, `utils/` et `handlers/` ne sont pas publiés.

## Fonctionnalités

| Domaine | Ce que fait le bot |
| --- | --- |
| **Modération** | Avertissements, mutes, kicks, bans et bans temporaires, historique des sanctions par membre, nettoyage de salons par date ou par plage de messages |
| **Automod** | Détection du spam, du flood, des liens et des mentions abusives, avec sanctions automatiques |
| **Vérification** | Captcha à l'arrivée sur le serveur ; le rôle « vérifié » n'est attribué qu'après validation |
| **Niveaux** | XP gagnée par les messages et le temps passé en vocal, niveaux, classements, bonus quotidien |
| **Jeu de cartes (TCG)** | Ouverture de packs, collection, cartes générées en image côté serveur |
| **Mini-jeux** | Puissance 4, morpion, pierre-feuille-ciseaux : parties en duel, mode classé, statistiques et classements |
| **Communauté** | Tickets de support, tournois avec inscriptions par boutons, événements, anniversaires automatiques, salons vocaux temporaires, rôles par boutons |
| **Journalisation** | Historique des actions de modération et des événements du serveur dans un salon dédié |

Au total, plus de **80 commandes slash**.

## Stack technique

- **Node.js** et **[discord.js](https://discord.js.org) v14** (commandes slash, boutons, modales, menus déroulants)
- **MySQL** via `mysql2` (requêtes préparées, transactions)
- **@napi-rs/canvas** pour générer les images des cartes et des collections
- **node:test** pour les tests automatisés
- Exécution en production avec **pm2**

## Architecture

Le bot est organisé en couches, chaque domaine (modération, XP, TCG, tournois…) ayant ses propres dossiers :

```
index.js          Point d'entrée : client Discord, chargement des modules, tâches planifiées
commands/         Commandes slash, une par fichier, regroupées par domaine
events/           Écouteurs d'événements Discord (arrivée d'un membre, messages, vocal…)
handlers/         Traitement des interactions (boutons, modales, menus)
systems/          Logique métier de chaque domaine, indépendante de Discord autant que possible
database/         Connexion MySQL, migrations, transactions
config/           Identifiants du serveur et vérification de la configuration au démarrage
tests/            Tests automatisés
```

### Points clés

- **Chargement dynamique** : `index.js` lit les dossiers `commands/` et `events/` au démarrage. Un fichier mal formé est ignoré avec un avertissement au lieu de faire planter le bot.
- **Déploiement automatique des commandes** : les commandes slash sont enregistrées auprès de l'API Discord à chaque démarrage.
- **Tâches planifiées** : levée automatique des mutes et bans temporaires (toutes les minutes), expiration des avertissements, synchronisation des membres, annonces d'anniversaires à minuit.
- **Robustesse** : chaque commande et chaque événement est isolé dans un `try/catch`. Une erreur est journalisée et l'utilisateur reçoit un message clair, sans affecter le reste du bot.
- **Sécurité** : toutes les requêtes SQL sont paramétrées, les commandes sensibles sont réservées au staff via les permissions Discord et une vérification côté bot, et la configuration est vérifiée au démarrage.

## Contenu de cet extrait

| Fichier | Rôle |
| --- | --- |
| `index.js` | Point d'entrée : chargement des commandes et événements, routage des interactions, captcha, tâches planifiées |
| `commands/clear.js` | Suppression d'une ou de toutes les sanctions d'un membre |
| `commands/clearchannel.js` | Nettoyage d'un salon par nombre de jours, plage de dates ou plage de messages |
| `commands/help.js` | Aide paginée, adaptée selon que l'utilisateur est membre du staff ou non |
| `commands/set-user-birthday.js` | Enregistrement de l'anniversaire d'un membre (staff) |
| `commands/tournoicreate.js` | Création d'un tournoi solo ou en équipe avec message d'inscription |
| `commands/tournoidelete.js` | Suppression d'un tournoi et de son message d'inscription |
| `events/guildMemberAdd.js` | Arrivée d'un membre : enregistrement en base et envoi du captcha |
| `events/guildMemberRemove.js` | Départ d'un membre : nettoyage du captcha en attente |

## Configuration (projet complet)

Le bot lit sa configuration dans un fichier `.env` à la racine (jamais commité) :

| Variable | Rôle |
| --- | --- |
| `DISCORD_TOKEN` | Jeton du bot (portail développeur Discord) |
| `GUILD_ID` | Identifiant du serveur Discord |
| `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Connexion MySQL |

```bash
npm install
npm start          # lance le bot
npm run test:tcg   # tests du jeu de cartes
```

## Auteur

**Benjamin Beaujeau**, développeur full-stack
[Portfolio](https://portfolio.lvllevelup.com) · [LinkedIn](https://www.linkedin.com/in/benjamin-beaujeau-813674244/)
