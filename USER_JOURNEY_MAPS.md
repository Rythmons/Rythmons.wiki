# User Journey Maps - Plateforme "Rythmons"

**Version:** 0.1
**Date:** 2024-07-26
**Basé sur :** Vision Document v0.1, User Personas v0.1

## Introduction

Ce document détaille les parcours utilisateurs (User Journeys) pour nos personas clés, Alex Dubois (Artiste Émergent) et Chloé Martin (Programmateur de Proximité), lorsqu'ils interagissent avec la plateforme "Rythmons". Ces cartes nous aident à visualiser l'expérience utilisateur étape par étape, à identifier les points de contact cruciaux, les émotions potentielles, et surtout, les opportunités pour "Rythmons" de résoudre leurs problèmes et de répondre à leurs besoins.

Nous nous concentrons ici sur le "Happy Path" du MVP : la recherche et la confirmation réussie d'un booking.

---

## Journey Map 1 : Alex Dubois (Artiste) - Trouver et Confirmer un Concert via Rythmons

**Persona :** Alex Dubois, Musicien/Auteur-Compositeur Indépendant
**Objectif :** Trouver un lieu adapté à son style et à ses disponibilités, et confirmer une date de concert rémunérée.
**Scénario :** Alex se connecte à Rythmons pour chercher des opportunités de concert pour le mois prochain.

| Phase         | Actions Utilisateur (Alex)                                    | Touchpoints (Rythmons)      | Pensées / Sentiments (Alex)                                  | Pain Points (Sans Rythmons)          | Opportunités (Rythmons)                                                                 |
| :------------ | :------------------------------------------------------------ | :-------------------------- | :----------------------------------------------------------- | :----------------------------------- | :-------------------------------------------------------------------------------------- |
| **Découverte** | 1. Se connecte à son compte Rythmons.                         | Dashboard / Page d'accueil | "Ok, voyons voir ce qu'il y a de nouveau."                   | Recherche manuelle fastidieuse       | Afficher directement des suggestions pertinentes ou nouvelles opportunités sur le dashboard. |
|               | 2. Accède à la section "Rechercher des Lieux/Opportunités". | Moteur de recherche         | "J'ai besoin de jouer à Lyon, plutôt en fin de semaine prochaine." | Incertitude sur les lieux ouverts    | Interface de recherche claire avec filtres pertinents (lieu, date, genre, budget).     |
|               | 3. Applique des filtres : localisation (Lyon), dates (semaine prochaine), genre (Folk/Pop), type de lieu (Café-concert/Petite Salle). | Filtres de recherche        | "J'espère trouver quelque chose qui paie au moins un peu."       | Informations dispersées/obsolètes  | Afficher clairement le budget indicatif ou type de rémunération proposé par le lieu.    |
| **Évaluation** | 4. Parcourt la liste des lieux correspondants.                 | Résultats de recherche      | "Celui-ci a l'air sympa, bonne localisation. Voyons le profil." | Manque d'infos fiables             | Résultats clairs avec photo, nom, localisation, genre principal, note (si future feature). |
|               | 5. Clique sur un profil de lieu qui l'intéresse.              | Page Profil Lieu            | "Ok, ils programment du Folk, leur calendrier a des trous. Parfait !" | Contact difficile à trouver      | Profil Lieu détaillé : photos, description, genres habituels, calendrier, contact via Rythmons. |
|               | 6. Vérifie les disponibilités sur le calendrier du lieu et ses propres disponibilités. | Calendrier Intégré          | "Le vendredi 16 semble libre pour eux et pour moi."           | Multiples échanges pour dates    | Affichage clair des créneaux disponibles/indisponibles.                                 |
| **Proposition** | 7. Clique sur "Proposer un Booking" / "Contacter".           | Bouton d'action (CTA)       | "Allez, je me lance. Simple et direct."                       | Email / Message sans structure   | Formulaire de proposition standardisé : date souhaitée, message perso, lien profil Rythmons. |
|               | 8. Rédige un court message personnalisé, confirme la date souhaitée et envoie la proposition via la plateforme. | Formulaire / Messagerie     | "J'espère qu'ils vont répondre vite."                          | Pas de suivi / relances manuelles | Confirmation d'envoi + statut visible de la proposition ("Envoyée").                 |
| **Négociation** | 9. Reçoit une notification : le lieu a répondu.              | Notifications / Messagerie  | "Super ! Ils sont intéressés mais proposent le samedi 17."     | Échanges emails désordonnés    | Messagerie intégrée et contextualisée au booking.                                      |
|               | 10. Consulte la proposition du lieu (date, cachet proposé, conditions). | Messagerie / Offre          | "Le cachet est correct, le samedi ça me va aussi."           | Négociation longue et floue      | Interface claire pour accepter/refuser/contre-proposer les termes (date, cachet, etc.). |
|               | 11. Accepte les termes proposés par le lieu via la plateforme. | Bouton "Accepter"         | "C'est parti !"                                            | Oubli de détails importants      | Récapitulatif clair des termes acceptés.                                                |
| **Confirmation** | 12. Reçoit une confirmation finale du booking via la plateforme. | Notification / Statut Booking | "Concert confirmé ! Facile."                                 | Pas de confirmation formelle     | Statut du booking mis à jour ("Confirmé").                                            |
|               | 13. Le concert s'ajoute automatiquement à son calendrier Rythmons. | Calendrier Intégré          | "Bien, tout est centralisé."                               | Gestion manuelle calendrier    | Synchronisation automatique ou facile avec calendrier externe (potentiel futur).          |

---

## Journey Map 2 : Chloé Martin (Programmateur) - Trouver et Confirmer un Artiste via Rythmons

**Persona :** Chloé Martin, Gérante / Programmatrice de Proximité
**Objectif :** Trouver un artiste fiable et adapté pour une date spécifique dans son calendrier de programmation.
**Scénario :** Chloé a une annulation pour un vendredi soir dans 3 semaines et cherche un remplaçant rapidement via Rythmons.

| Phase          | Actions Utilisateur (Chloé)                                      | Touchpoints (Rythmons)       | Pensées / Sentiments (Chloé)                                       | Pain Points (Sans Rythmons)               | Opportunités (Rythmons)                                                                   |
| :------------- | :--------------------------------------------------------------- | :--------------------------- | :----------------------------------------------------------------- | :---------------------------------------- | :---------------------------------------------------------------------------------------- |
| **Besoin**     | 1. Se connecte à son compte Rythmons.                            | Dashboard / Page d'accueil  | "Bon, il faut que je trouve quelqu'un pour le 16."                  | Gestion calendrier éparpillée           | Dashboard affichant le calendrier de programmation et les créneaux vides.                 |
|                | 2. Identifie le créneau vide dans son calendrier Rythmons.         | Calendrier Programmation     | "Ok, vendredi 16 août."                                            | Oubli / Désorganisation                 | Visibilité claire des dates à pourvoir.                                                   |
| **Recherche**  | 3. Accède à la section "Rechercher des Artistes".                 | Moteur de recherche          | "Voyons qui est dispo et correspond."                              | Submergée par les démos non pertinentes | Interface de recherche avec filtres (date, genre, localisation, budget max, etc.).        |
|                | 4. Filtre par date (16/08), genre (Acoustique/Folk/Pop), localisation (proche), disponibilité confirmée. | Filtres de recherche         | "Pas trop cher si possible."                                       | Perte de temps à trier                 | Option pour filtrer par fourchette de cachet demandé ou artistes ayant déjà joué chez elle. |
| **Évaluation** | 5. Parcourt la liste des artistes correspondants et disponibles.  | Résultats de recherche       | "Alex Dubois ? Je ne connais pas, mais ça colle au style."           | Difficile d'évaluer rapidement           | Résultats clairs : photo, nom, genre, extrait audio/vidéo court, note (si future feature). |
|                | 6. Clique sur le profil d'Alex Dubois.                           | Page Profil Artiste          | "Bons morceaux, fiche technique simple, ça a l'air pro."            | Infos incomplètes / liens morts       | Profil Artiste standardisé : bio, musique (liens/player), vidéo live, fiche tech, cachet. |
|                | 7. Vérifie ses liens d'écoute et regarde une vidéo live.            | Liens / Lecteur Média        | "Ça passe bien pour l'ambiance du vendredi soir."                  | Qualité variable des infos             | Facilité d'accès à des contenus pertinents pour l'évaluation.                             |
| **Proposition**| 8. Clique sur "Proposer un Booking" / "Contacter".              | Bouton d'action (CTA)        | "Ok, je lui propose la date."                                      | Rédaction emails répétitive           | Formulaire pré-rempli avec la date, proposition de cachet standard du lieu.            |
|                | 9. Ajuste le cachet proposé et envoie l'offre à Alex via Rythmons. | Formulaire / Messagerie      | "J'espère qu'il est réactif."                                      | Manque de suivi centralisé              | Confirmation d'envoi + statut "Offre Envoyée" dans son dashboard/calendrier.         |
| **Négociation**| 10. Reçoit une notification : Alex a accepté l'offre.              | Notifications / Messagerie   | "Parfait ! C'était rapide."                                       | Longs délais de réponse / relances      | Notifications claires et rapides des réponses artistes.                                   |
|                | 11. (Optionnel si négociation) Reçoit une contre-proposition d'Alex, l'évalue et l'accepte via la messagerie. | Messagerie / Offre           | "(Si besoin) Ok pour +20€, il a l'air sérieux."                     | Négociations confuses par email        | Workflow de négociation intégré et tracé.                                                  |
| **Confirmation**| 12. Le statut du booking passe à "Confirmé" dans son calendrier. | Calendrier / Statut Booking  | "Super, un problème de moins à gérer."                             | Risque d'erreur / double booking       | Mise à jour automatique du calendrier de programmation.                                    |
|                | 13. (Optionnel) Accède aux informations finales (contact, rappel fiche tech) via la page du booking confirmé. | Page Booking Confirmé        | "J'ai toutes les infos au même endroit pour le jour J."            | Infos éparpillées avant le concert   | Centralisation des informations clés post-confirmation.                                  |

---

## Analyse et Prochaines Étapes

Ces parcours mettent en évidence comment "Rythmons" peut simplifier drastiquement le processus de booking pour les deux parties en centralisant l'information, en standardisant la communication et en guidant les utilisateurs à travers un workflow clair. 

Les prochaines étapes consisteront à traduire ces parcours et les besoins identifiés dans les personas en :
1.  Un **Product Backlog** initial (ou CDFC détaillé) listant les fonctionnalités spécifiques du MVP.
2.  Des **Wireframes** esquissant la structure et la navigation des écrans clés mentionnés dans les touchpoints. 