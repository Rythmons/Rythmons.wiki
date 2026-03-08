# Product Backlog Initial (MVP) - Plateforme "Rythmons"

**Version:** 0.1
**Date:** 2024-07-26
**Basé sur :** Vision Document v0.1, User Personas v0.1, User Journey Maps v0.1, CDFC.md (Focus Booking)

## Introduction

Ce document constitue le Product Backlog initial pour le Minimum Viable Product (MVP) de la plateforme "Rythmons". Il recense les fonctionnalités essentielles à développer, exprimées sous forme d'Epics et de User Stories priorisées, pour livrer la proposition de valeur principale : l'optimisation du workflow de booking live. Ce backlog n'est pas figé et sera affiné et détaillé au fur et à mesure des sprints.

**Priorité :** Les éléments sont listés par ordre de priorité indicative pour le MVP. P1 = Essentiel absolu, P2 = Important pour le MVP, P3 = Souhaitable si le temps permet.

---

## Epic 1 : Gestion des Comptes & Profils Utilisateurs

*Objectif : Permettre aux utilisateurs de s'inscrire, se connecter et gérer un profil adapté à leur rôle (Artiste ou Organisateur) contenant les informations clés pour le booking.*

| ID   | User Story                                                                                                | Persona        | Priorité | Notes / Critères d'Acceptation Clés                                                                 |
| :--- | :-------------------------------------------------------------------------------------------------------- | :------------- | :------- | :-------------------------------------------------------------------------------------------------- |
| US01 | En tant qu'utilisateur (artiste OU organisateur), je veux pouvoir m'inscrire via email/mot de passe        | Alex / Chloé   | P1       | Champs : Nom, Prénom, Email, MDP, Type de compte (Artiste/Organisateur). Validation email.          |
| US02 | En tant qu'utilisateur inscrit, je veux pouvoir me connecter à mon compte via email/mot de passe           | Alex / Chloé   | P1       | Gestion des erreurs (MDP incorrect, email inconnu). Option "Mot de passe oublié".                 |
| US03 | En tant qu'**Artiste** (Alex), je veux pouvoir créer et modifier mon profil public                          | Alex           | P1       | Nom d'artiste, Bio courte, Genre(s) musicaux (liste prédéfinie + libre), Localisation, Photo/Logo. |
| US04 | En tant qu'**Artiste** (Alex), je veux pouvoir ajouter des liens vers ma musique (Spotify, BC, YT, SC)      | Alex           | P1       | Champs URL dédiés, affichage cliquable sur le profil.                                               |
| US05 | En tant qu'**Artiste** (Alex), je veux pouvoir définir mes besoins techniques de base (fiche technique simplifiée) | Alex           | P2       | Champ texte libre ou checklist basique (Son, Lumières, Backline...).                                |
| US06 | En tant qu'**Artiste** (Alex), je veux pouvoir indiquer ma fourchette de cachet indicative                  | Alex           | P2       | Champ numérique (ou fourchette prédéfinie). Option "Négociable".                                   |
| US07 | En tant qu'**Organisateur** (Chloé), je veux pouvoir créer et modifier le profil public de mon lieu/structure | Chloé          | P1       | Nom du lieu, Adresse/Localisation, Type de lieu, Capacité, Description, Photo/Logo.              |
| US08 | En tant qu'**Organisateur** (Chloé), je veux pouvoir indiquer les genres musicaux habituellement programmés   | Chloé          | P1       | Sélection multiple dans une liste prédéfinie.                                                       |
| US09 | En tant qu'**Organisateur** (Chloé), je veux pouvoir spécifier le type de rémunération habituellement proposé | Chloé          | P2       | Options : Cachet fixe, % Entrées, Au chapeau, Négociable. Fourchette budgétaire indicative.         |
| US10 | En tant qu'**Organisateur** (Chloé), je veux pouvoir décrire l'équipement technique mis à disposition        | Chloé          | P2       | Champ texte libre ou checklist basique (Sono, Lumières, Scène...).                                 |

---

## Epic 2 : Recherche & Découverte (Matching)

*Objectif : Permettre aux utilisateurs de trouver des contreparties pertinentes (artistes pour les organisateurs, lieux pour les artistes) en fonction de critères clés.* 

| ID   | User Story                                                                                                  | Persona        | Priorité | Notes / Critères d'Acceptation Clés                                                                      |
| :--- | :---------------------------------------------------------------------------------------------------------- | :------------- | :------- | :------------------------------------------------------------------------------------------------------- |
| US11 | En tant qu'**Artiste** (Alex), je veux pouvoir rechercher des lieux/organisateurs                             | Alex           | P1       | Page de recherche dédiée.                                                                                 |
| US12 | En tant qu'**Artiste** (Alex), je veux pouvoir filtrer ma recherche de lieux par : Localisation (ville/rayon) | Alex           | P1       | Intégration carte basique (si possible MVP) ou recherche par nom de ville/code postal. Rayon KM.           |
| US13 | En tant qu'**Artiste** (Alex), je veux pouvoir filtrer ma recherche de lieux par : Genre(s) musicaux          | Alex           | P1       | Basé sur les genres déclarés par les lieux.                                                              |
| US14 | En tant qu'**Artiste** (Alex), je veux pouvoir filtrer ma recherche de lieux par : Type de lieu               | Alex           | P2       | Bar, Salle de concert, Festival, etc.                                                                    |
| US15 | En tant qu'**Artiste** (Alex), je veux pouvoir filtrer ma recherche de lieux par : Disponibilité (Date/Période) | Alex           | P1       | Croise avec le calendrier des disponibilités des lieux (voir Epic Calendrier).                            |
| US16 | En tant qu'**Artiste** (Alex), je veux voir les résultats de recherche sous forme de liste claire             | Alex           | P1       | Affichage carte (miniature) + infos clés : Nom, Ville, Genres, Photo. Lien vers profil complet.         |
| US17 | En tant qu'**Organisateur** (Chloé), je veux pouvoir rechercher des artistes                                  | Chloé          | P1       | Page de recherche dédiée.                                                                                 |
| US18 | En tant qu'**Organisateur** (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Genre(s) musicaux  | Chloé          | P1       | Basé sur les genres déclarés par les artistes.                                                           |
| US19 | En tant qu'**Organisateur** (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Localisation       | Chloé          | P1       | Artistes basés dans une certaine zone.                                                                   |
| US20 | En tant qu'**Organisateur** (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Disponibilité (Date/Période) | Chloé          | P1       | Croise avec le calendrier des disponibilités des artistes (voir Epic Calendrier).                           |
| US21 | En tant qu'**Organisateur** (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Fourchette de cachet | Chloé          | P2       | Basé sur le cachet indicatif renseigné par l'artiste.                                                    |
| US22 | En tant qu'**Organisateur** (Chloé), je veux voir les résultats de recherche sous forme de liste claire       | Chloé          | P1       | Affichage : Nom artiste, Ville, Genres, Photo, Extrait audio rapide (si possible MVP). Lien vers profil. |

---

## Epic 3 : Workflow de Booking (Proposition, Négociation, Confirmation)

*Objectif : Fournir un processus structuré pour initier, négocier et confirmer un booking entre un artiste et un organisateur.*

| ID   | User Story                                                                                                             | Persona        | Priorité | Notes / Critères d'Acceptation Clés                                                                                               |
| :--- | :--------------------------------------------------------------------------------------------------------------------- | :------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| US23 | En tant qu'**Artiste** (Alex), depuis un profil Lieu, je veux pouvoir initier une proposition de booking pour une date   | Alex           | P1       | Bouton "Proposer Booking". Sélection date (basée sur dispo lieu/artiste si possible). Champ message.                                |
| US24 | En tant qu'**Organisateur** (Chloé), depuis un profil Artiste, je veux pouvoir initier une proposition de booking pour une date | Chloé          | P1       | Bouton "Proposer Booking". Sélection date (basée sur dispo lieu/artiste si possible). Proposition cachet initial. Champ message. |
| US25 | En tant qu'utilisateur (Alex/Chloé), je veux voir les propositions envoyées/reçues dans un espace dédié (dashboard/liste) | Alex / Chloé   | P1       | Statut clair : Envoyée, Lue, Répondu, Acceptée, Refusée, Annulée.                                                               |
| US26 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir consulter les détails d'une proposition reçue                       | Alex / Chloé   | P1       | Qui, Quand (date prop.), Quoi (message, cachet prop.). Lien vers profil de l'autre partie.                                        |
| US27 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir **Accepter** une proposition de booking telle quelle               | Alex / Chloé   | P1       | Met à jour le statut en "Confirmé". Notifie l'autre partie. Ajoute au calendrier.                                               |
| US28 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir **Refuser** une proposition de booking (avec motif optionnel)       | Alex / Chloé   | P1       | Met à jour le statut en "Refusé". Notifie l'autre partie.                                                                      |
| US29 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir **Contre-Proposer** des termes (date, cachet) via la messagerie    | Alex / Chloé   | P1       | Intégration avec la messagerie (Epic 4). Permet d'échanger sur les termes avant d'Accepter/Refuser.                             |
| US30 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir **Annuler** une proposition que j'ai envoyée (si pas encore acceptée) | Alex / Chloé   | P2       | Met à jour le statut en "Annulé". Notifie l'autre partie.                                                                      |
| US31 | En tant qu'utilisateur (Alex/Chloé), une fois un booking "Confirmé", je veux y accéder facilement (détails finaux)    | Alex / Chloé   | P1       | Récapitulatif : Artiste, Lieu, Date, Heure (à ajouter ?), Cachet final, Contact, Fiche tech simplifiée.                         |

---

## Epic 4 : Messagerie & Notifications

*Objectif : Permettre la communication contextuelle liée aux propositions de booking et informer les utilisateurs des événements importants.*

| ID   | User Story                                                                                                        | Persona        | Priorité | Notes / Critères d'Acceptation Clés                                                                            |
| :--- | :---------------------------------------------------------------------------------------------------------------- | :------------- | :------- | :------------------------------------------------------------------------------------------------------------- |
| US32 | En tant qu'utilisateur (Alex/Chloé), je veux avoir un système de messagerie interne lié à chaque proposition/booking | Alex / Chloé   | P1       | Fil de discussion par proposition. Accessible depuis la liste des propositions ou le détail d'un booking.        |
| US33 | En tant qu'utilisateur (Alex/Chloé), je veux pouvoir envoyer et recevoir des messages texte simples                 | Alex / Chloé   | P1       | Interface de chat basique.                                                                                     |
| US34 | En tant qu'utilisateur (Alex/Chloé), je veux recevoir une **notification** (dans l'app) lorsqu'une action importante survient | Alex / Chloé   | P1       | Nouvelle proposition reçue, Nouveau message reçu, Proposition acceptée/refusée/annulée, Booking confirmé. |
| US35 | En tant qu'utilisateur (Alex/Chloé), je veux voir un indicateur de messages/notifications non lus                    | Alex / Chloé   | P1       | Badge sur l'icône de messagerie/notifications.                                                                 |
| US36 | En tant qu'utilisateur (Alex/Chloé), je veux recevoir une **notification par email** (optionnel) pour les actions importantes | Alex / Chloé   | P2       | Paramétrable dans les préférences du compte. Pour les utilisateurs moins connectés à l'app.                      |

---

## Epic 5 : Calendrier

*Objectif : Permettre aux utilisateurs de gérer leurs disponibilités et de visualiser leurs bookings confirmés.*

| ID   | User Story                                                                                                      | Persona        | Priorité | Notes / Critères d'Acceptation Clés                                                                      |
| :--- | :-------------------------------------------------------------------------------------------------------------- | :------------- | :------- | :------------------------------------------------------------------------------------------------------- |
| US37 | En tant qu'**Artiste** (Alex), je veux pouvoir indiquer mes périodes d'indisponibilité dans un calendrier        | Alex           | P1       | Interface calendrier simple (vue mensuelle). Cliquer pour marquer jours/périodes comme indisponible.        |
| US38 | En tant qu'**Organisateur** (Chloé), je veux pouvoir indiquer les créneaux ouverts/fermés à la programmation dans mon calendrier | Chloé          | P1       | Interface calendrier simple. Marquer les jours où un concert est possible / déjà booké / pas de concert. |
| US39 | En tant qu'utilisateur (Alex/Chloé), je veux que mes bookings confirmés sur Rythmons apparaissent dans mon calendrier | Alex / Chloé   | P1       | Ajout automatique lors de la confirmation (Statut "Confirmé"). Visualisation claire.                     |
| US40 | En tant qu'utilisateur (Alex/Chloé), je veux que le système utilise mon calendrier pour filtrer les recherches   | Alex / Chloé   | P1       | La recherche (Epic 2) ne doit proposer que des dates où les deux parties sont potentiellement disponibles. |

---

## Prochaines Étapes

Ce backlog initial servira de base pour la planification du premier sprint. Chaque User Story P1 devra être détaillée avec des critères d'acceptation plus précis avant d'être prise en charge par l'équipe de développement. La priorisation pourra être revue en fonction des retours et des contraintes techniques. 