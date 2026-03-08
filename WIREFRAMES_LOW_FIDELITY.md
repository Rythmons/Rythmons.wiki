# Wireframes (Maquettes Filaires - Basse Fidélité) - Plateforme "Rythmons" (MVP)

**Version:** 0.1
**Date:** 2024-07-26
**Basé sur :** Product Backlog MVP v0.1, User Journey Maps v0.1

## Introduction

Ce document décrit la structure et l'agencement (wireframes) des écrans principaux pour le MVP de "Rythmons". Ces maquettes sont en basse fidélité : elles se concentrent sur la hiérarchie de l'information, les zones fonctionnelles, les composants clés (boutons, formulaires, listes) et la navigation, sans se préoccuper de l'esthétique visuelle (couleurs, typographie, images finales). Elles servent de "plan" pour l'interface utilisateur, validant le flux et la disposition avant la conception détaillée dans Figma.

**Convention :**
*   `[Bloc]` représente une zone fonctionnelle.
*   `{Élément}` représente un composant interactif ou informatif spécifique.
*   `-> Lien vers [Écran]` indique une action de navigation.

---

## 1. Écrans d'Authentification

### 1.1. Écran d'Inscription (US01)

*   **Objectif :** Permettre à un nouvel utilisateur de créer un compte.
*   **Structure :**
    *   `[Header Simple]` {Logo Rythmons}
    *   `[Formulaire Central]`
        *   {Titre : Créer votre compte}
        *   {Champ : Nom}
        *   {Champ : Prénom}
        *   {Champ : Email}
        *   {Champ : Mot de passe}
        *   {Champ : Confirmer Mot de passe}
        *   {Sélection : Type de compte (Artiste / Organisateur)}
        *   {Case à cocher : Accepter les CGU} -> Lien vers [Page CGU]
        *   {Bouton : S'inscrire} -> Redirection vers [Dashboard] (après validation email ? TBD)
    *   `[Lien Bas de Page]` {Déjà un compte ? Connectez-vous} -> Lien vers [Écran Connexion]

### 1.2. Écran de Connexion (US02)

*   **Objectif :** Permettre à un utilisateur existant d'accéder à son compte.
*   **Structure :**
    *   `[Header Simple]` {Logo Rythmons}
    *   `[Formulaire Central]`
        *   {Titre : Connexion}
        *   {Champ : Email}
        *   {Champ : Mot de passe}
        *   {Lien : Mot de passe oublié ?} -> Lien vers [Procédure MDP Oublié]
        *   {Bouton : Se Connecter} -> Lien vers [Dashboard]
    *   `[Lien Bas de Page]` {Pas encore de compte ? Inscrivez-vous} -> Lien vers [Écran Inscription]

---

## 2. Navigation Principale & Dashboard

*   **Hypothèse :** Une barre de navigation latérale persistante sur Desktop, ou un menu burger/tab bar sur mobile.

### 2.1. Barre de Navigation (Layout Général)

*   **Objectif :** Fournir un accès constant aux sections clés.
*   **Structure (Exemple Latéral Desktop) :**
    *   {Logo Rythmons}
    *   {Lien : Dashboard} -> Lien vers [Dashboard]
    *   {Lien : Rechercher (Lieux/Artistes)} -> Lien vers [Page Recherche]
    *   {Lien : Mes Bookings / Propositions} -> Lien vers [Liste Bookings]
    *   {Lien : Mon Calendrier} -> Lien vers [Page Calendrier]
    *   {Lien : Messagerie} {Badge Non Lus} -> Lien vers [Page Messagerie]
    *   --- (Séparateur)
    *   {Lien : Mon Profil} -> Lien vers [Page Profil Public]
    *   {Lien : Paramètres / Modifier Profil} -> Lien vers [Page Édition Profil]
    *   {Lien : Déconnexion}

### 2.2. Dashboard (Vue Artiste - Alex) (US25, US39)

*   **Objectif :** Fournir une vue d'ensemble rapide des informations pertinentes pour l'artiste.
*   **Structure :**
    *   `[Header Principal]` {Titre : Bienvenue Alex !} {Icône Notifications} {Icône Profil/Déconnexion}
    *   `[Contenu Principal]`
        *   `[Section : Prochains Concerts Confirmés]` (Basé sur US39)
            *   {Liste : Concert 1 (Lieu, Date, Heure)} -> Lien vers [Détail Booking Confirmé]
            *   {Liste : Concert 2 ...}
            *   {Lien : Voir tout le calendrier} -> Lien vers [Page Calendrier]
        *   `[Section : Propositions de Booking en Attente]` (Basé sur US25)
            *   {Liste : Proposition 1 (Lieu, Date Proposée, Statut)} -> Lien vers [Détail Booking/Conversation]
            *   {Liste : Proposition 2 ...}
            *   {Lien : Voir toutes les propositions} -> Lien vers [Liste Bookings]
        *   `[Section : Messages Récents Non Lus]` (Basé sur US35)
            *   {Liste : Message 1 (Expéditeur, Sujet/Booking lié)} -> Lien vers [Détail Booking/Conversation]
            *   {Lien : Voir toute la messagerie} -> Lien vers [Page Messagerie]
        *   `(Optionnel MVP)` `[Section : Suggestions de Lieux]`
            *   {Carte Lieu 1} {Carte Lieu 2} ...

### 2.3. Dashboard (Vue Organisateur - Chloé) (US25, US38)

*   **Objectif :** Fournir une vue d'ensemble rapide des informations pertinentes pour l'organisateur.
*   **Structure :**
    *   `[Header Principal]` {Titre : Bienvenue Chloé !} {Icône Notifications} {Icône Profil/Déconnexion}
    *   `[Contenu Principal]`
        *   `[Section : Prochaines Dates à Programmer]` (Basé sur US38)
            *   {Widget Calendrier Simplifié} ou {Liste : Date 1, Date 2...} -> Lien vers [Page Calendrier]
        *   `[Section : Propositions de Booking Reçues]` (Basé sur US25)
            *   {Liste : Proposition 1 (Artiste, Date Proposée, Statut)} -> Lien vers [Détail Booking/Conversation]
            *   {Liste : Proposition 2 ...}
            *   {Lien : Voir toutes les propositions} -> Lien vers [Liste Bookings]
        *   `[Section : Bookings Confirmés Récemment]`
            *   {Liste : Booking 1 (Artiste, Date)} -> Lien vers [Détail Booking Confirmé]
        *   `[Section : Messages Récents Non Lus]` (Basé sur US35)
            *   {Liste : Message 1 (Expéditeur, Sujet/Booking lié)} -> Lien vers [Détail Booking/Conversation]
            *   {Lien : Voir toute la messagerie} -> Lien vers [Page Messagerie]

---

## 3. Recherche & Profils

### 3.1. Page de Recherche (Vue Artiste) (US11-16)

*   **Objectif :** Permettre à Alex de rechercher et filtrer des lieux.
*   **Structure :**
    *   `[Header Principal]` {Titre : Rechercher un Lieu}
    *   `[Zone Filtres]`
        *   {Champ : Localisation (Ville/CP/Rayon)}
        *   {Sélecteur : Date / Période}
        *   {Sélecteur : Genre(s) musicaux}
        *   {Sélecteur : Type de lieu}
        *   {Bouton : Appliquer Filtres}
    *   `[Zone Résultats]`
        *   `(Optionnel)` `[Carte Interactive]` {Marqueurs des lieux}
        *   `[Liste des Résultats]`
            *   `{Carte Résultat Lieu 1}` {Photo} {Nom Lieu} {Ville} {Genres} {Lien : Voir Profil} -> Lien vers [Profil Lieu]
            *   `{Carte Résultat Lieu 2}` ...
        *   {Pagination} (si nécessaire)

### 3.2. Page de Recherche (Vue Organisateur) (US17-22)

*   **Objectif :** Permettre à Chloé de rechercher et filtrer des artistes.
*   **Structure :** Similaire à 3.1 mais avec filtres adaptés :
    *   `[Zone Filtres]` {Localisation Artiste}, {Date/Période Disponibilité}, {Genre(s)}, {Fourchette Cachet}
    *   `[Zone Résultats]` -> Liste de `{Carte Résultat Artiste}` {Photo} {Nom Artiste} {Ville} {Genres} {Extrait Audio?} {Lien : Voir Profil} -> Lien vers [Profil Artiste]

### 3.3. Page Profil Lieu (Public) (US07-10, US15)

*   **Objectif :** Afficher les informations d'un lieu pour un artiste.
*   **Structure :**
    *   `[Header Profil]` {Photo/Logo Lieu} {Nom Lieu} {Type} {Localisation}
    *   `[Boutons d'Action]` {Bouton : Proposer un Booking} -> Ouvre [Modal/Form Proposition Booking]
    *   `[Contenu Principal - Tabs ou Sections]`
        *   `{Section : À Propos}` {Description} {Genres programmés} {Capacité} {Équipement Technique}
        *   `{Section : Calendrier}` {Widget Calendrier} (Affichant jours disponibles/programmés/fermés)
        *   `{Section : Photos / Vidéos}` (Optionnel MVP)
        *   `{Section : Avis}` (Post-MVP)

### 3.4. Page Profil Artiste (Public) (US03-06)

*   **Objectif :** Afficher les informations d'un artiste pour un organisateur.
*   **Structure :** Similaire à 3.3 mais avec infos artiste :
    *   `[Header Profil]` {Photo Artiste} {Nom Artiste} {Genre(s)} {Localisation}
    *   `[Boutons d'Action]` {Bouton : Proposer un Booking} -> Ouvre [Modal/Form Proposition Booking]
    *   `[Contenu Principal - Tabs ou Sections]`
        *   `{Section : À Propos}` {Bio} {Liens Musique (Spotify, etc.) avec Player intégré si possible}
        *   `{Section : Calendrier}` {Widget Calendrier} (Affichant jours disponibles/indisponibles)
        *   `{Section : Technique}` {Fiche Technique Simplifiée} {Cachet Indicatif}
        *   `{Section : Photos / Vidéos}` (Liens YT/Vimeo, etc.)

### 3.5. Page Édition Profil (Artiste/Lieu)

*   **Objectif :** Permettre aux utilisateurs de modifier leurs informations.
*   **Structure :**
    *   `[Formulaire Édition]` Reprenant les champs définis dans les US03-10 avec les valeurs actuelles.
    *   {Bouton : Enregistrer les modifications}

---

## 4. Workflow de Booking

### 4.1. Modal/Formulaire Proposition Booking (US23, US24)

*   **Objectif :** Permettre d'initier une proposition de manière structurée.
*   **Structure (Exemple Artiste -> Lieu) :**
    *   {Titre : Proposer un booking à [Nom Lieu]}
    *   {Sélecteur : Date souhaitée} (Pré-filtré sur dispos ?)
    *   {Champ : Message personnalisé}
    *   {Récapitulatif : Votre profil sera joint}
    *   {Bouton : Envoyer la proposition}
*   **Structure (Exemple Organisateur -> Artiste) :**
    *   {Titre : Proposer un booking à [Nom Artiste]}
    *   {Sélecteur : Date proposée}
    *   {Champ : Cachet proposé (€)}
    *   {Champ : Message personnalisé}
    *   {Bouton : Envoyer la proposition}

### 4.2. Liste des Bookings / Propositions (US25)

*   **Objectif :** Voir l'historique et le statut de toutes les propositions.
*   **Structure :**
    *   `[Header]` {Titre : Mes Bookings / Propositions}
    *   `[Filtres/Tabs]` {Tout} {En attente} {Confirmés} {Refusés/Annulés}
    *   `[Liste]`
        *   `{Ligne Proposition 1}` {Artiste/Lieu} {Date proposée} {Statut} {Date dernière action} -> Lien vers [Détail Booking/Conversation]
        *   `{Ligne Proposition 2}` ...
    *   {Pagination}

### 4.3. Page Détail Booking / Conversation (US26-33)

*   **Objectif :** Consulter une proposition spécifique, communiquer et agir (Accepter, Refuser, Contre-proposer).
*   **Structure :**
    *   `[Header]` {Titre : Proposition de Booking - [Artiste] chez [Lieu] - [Date]}
    *   `[Zone Statut]` {Statut Actuel : Ex: En attente de votre réponse}
    *   `[Zone Récap Proposition Initiale]` {Qui a proposé} {Date} {Cachet proposé} {Message initial}
    *   `[Zone Actions]` (Visible selon statut et utilisateur)
        *   {Bouton : Accepter la proposition}
        *   {Bouton : Refuser la proposition}
        *   `(Alternative)` {Bouton : Contre-proposer / Discuter} -> Focus sur la messagerie
    *   `[Zone Messagerie]` (Fil de discussion - US32, US33)
        *   {Messages précédents}
        *   {Champ : Votre message...}
        *   {Bouton : Envoyer}
    *   `(Si Confirmé - US31)` `[Zone Détails Finaux]` {Récapitulatif des termes finaux}

---

## 5. Calendrier & Notifications

### 5.1. Page Calendrier (US37-40)

*   **Objectif :** Gérer les disponibilités et visualiser les bookings.
*   **Structure :**
    *   `[Header]` {Titre : Mon Calendrier}
    *   `[Widget Calendrier Interactif]` (Vue Mensuelle par défaut)
        *   {Jours cliquables pour marquer indisponible/disponible (artiste) ou ouvert/fermé (lieu)}
        *   {Affichage visuel des bookings confirmés (ex: couleur différente)}
        *   {Navigation : Mois précédent / Mois suivant}
    *   `(Optionnel)` `[Légende]` {Expliquant les couleurs/marquages}
    *   `(Optionnel)` `[Liste des prochains bookings]`

### 5.2. Centre de Notifications (Dropdown ou Page) (US34, US35)

*   **Objectif :** Lister les notifications récentes.
*   **Structure (Exemple Dropdown) :**
    *   {Titre : Notifications}
    *   `[Liste Notifications]`
        *   {Notification 1} {Texte court: Ex: Chloé Martin a accepté votre proposition pour le Bar XYZ} {Date/Heure} {Indicateur Non Lu} -> Lien vers [Détail Booking/Conversation]
        *   {Notification 2} ...
    *   {Lien : Voir toutes les notifications} (Si page dédiée existe)

---

## Prochaines Étapes

Ces descriptions de wireframes servent de guide pour la création des maquettes visuelles haute fidélité dans Figma. Elles permettent à l'équipe (Design, Produit, Technique) de s'accorder sur la structure fondamentale et les interactions clés avant d'investir du temps dans le design détaillé et le développement frontend. 