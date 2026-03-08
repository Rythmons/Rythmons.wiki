# User Stories / Use Cases Détaillés - Plateforme "Rythmons" (MVP - Priorité 1)

**Version:** 0.1
**Date:** 2024-07-26
**Basé sur :** Product Backlog MVP v0.1, Wireframes v0.1, Personas v0.1

## 1. Introduction

Ce document détaille les User Stories prioritaires (P1) pour le MVP de "Rythmons", en y ajoutant des Critères d'Acceptation (AC) spécifiques. L'objectif est de fournir une compréhension claire et non ambiguë de chaque fonctionnalité essentielle à l'équipe de développement et de test, afin de guider l'implémentation et la validation.

Chaque User Story P1 du Product Backlog est reprise ici avec ses AC correspondants.

---

## Epic 1 : Gestion des Comptes & Profils Utilisateurs

**US01: En tant qu'utilisateur (artiste OU organisateur), je veux pouvoir m'inscrire via email/mot de passe**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur l'écran d'inscription,
        **Quand** je remplis les champs Nom, Email (format valide), Mot de passe (avec confirmation correspondante),
        **Et que** je coche l'acceptation des CGU,
        **Alors** le bouton "S'inscrire" devient actif.
    2.  **Vu que** j'ai rempli le formulaire d'inscription correctement,
        **Quand** je clique sur "S'inscrire",
        **Alors** un compte utilisateur est créé dans la base de données avec les informations fournies et un statut "en attente de validation email".
    3.  **Et alors** un email de validation est envoyé à l'adresse email fournie contenant un lien unique.
    4.  **Et alors** je suis redirigé vers une page m'indiquant de vérifier mes emails pour valider mon compte.
    5.  **Vu que** je fournis une adresse email déjà utilisée,
        **Quand** je tente de m'inscrire,
        **Alors** un message d'erreur clair m'indique que l'email existe déjà.
    6.  **Vu que** les mots de passe saisis dans les champs "Mot de passe" et "Confirmer Mot de passe" ne correspondent pas,
        **Quand** je quitte le champ de confirmation,
        **Alors** un message d'erreur clair apparaît sous le champ.

**US02: En tant qu'utilisateur inscrit, je veux pouvoir me connecter à mon compte via email/mot de passe**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur l'écran de connexion,
        **Quand** je saisis mon email et mon mot de passe corrects,
        **Et que** mon compte a été validé par email,
        **Et que** je clique sur "Se Connecter",
        **Alors** je suis authentifié et redirigé vers mon Dashboard personnel.
    2.  **Vu que** je saisis un email ou un mot de passe incorrect,
        **Quand** je clique sur "Se Connecter",
        **Alors** un message d'erreur générique ("Email ou mot de passe incorrect") s'affiche.
    3.  **Vu que** je saisis les identifiants d'un compte non encore validé par email,
        **Quand** je clique sur "Se Connecter",
        **Alors** un message d'erreur m'indique de valider mon email d'abord (avec option de renvoyer l'email ? TBD).
    4.  **Vu que** je clique sur le lien "Mot de passe oublié ?",
        **Alors** je suis redirigé vers une page/procédure de réinitialisation de mot de passe (Détails TBD - potentiellement hors MVP initial strict mais sécurité importante).

**US03: En tant qu'Artiste (Alex), je veux pouvoir créer et modifier mon profil public**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté en tant qu'Artiste,
        **Quand** j'accède à la page "Modifier mon Profil",
        **Alors** je vois des champs pour : Nom d'artiste, Bio, Genre(s) (sélection multiple + champ libre?), Localisation (Ville/CP), Photo/Logo (upload).
    2.  **Vu que** j'ai modifié des informations dans le formulaire,
        **Quand** je clique sur "Enregistrer",
        **Alors** les informations de mon profil artiste sont mises à jour dans la base de données.
    3.  **Et alors** les modifications sont visibles sur ma page de profil publique.
    4.  **Vu que** je n'ai pas encore de profil,
        **Quand** je me connecte pour la première fois (après validation), ou via un CTA spécifique,
        **Alors** je suis guidé pour remplir ces informations initiales (Wizard d'onboarding simple ou formulaire direct).

**US04: En tant qu'Artiste (Alex), je veux pouvoir ajouter des liens vers ma musique (Spotify, BC, YT, SC)**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur la page "Modifier mon Profil" artiste,
        **Alors** je vois des champs dédiés pour saisir les URLs de mes profils Spotify, Bandcamp, YouTube, SoundCloud.
    2.  **Vu que** j'ai saisi des URLs valides,
        **Quand** j'enregistre mon profil,
        **Alors** ces liens sont stockés et associés à mon profil.
    3.  **Vu que** un organisateur consulte mon profil public,
        **Alors** il voit des icônes/liens cliquables correspondant aux plateformes renseignées, redirigeant vers mes pages externes.

**US07: En tant qu'Organisateur (Chloé), je veux pouvoir créer et modifier le profil public de mon lieu/structure**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connectée en tant qu'Organisateur,
        **Quand** j'accède à la page "Modifier le Profil du Lieu",
        **Alors** je vois des champs pour : Nom du lieu, Adresse complète, Type de lieu (liste déroulante), Capacité (numérique), Description (texte riche simple?), Photo/Logo (upload).
    2.  **(Similaire à US03)** Enregistrement et visibilité des modifications sur le profil public du lieu.
    3.  **(Similaire à US03)** Guidage pour la création initiale du profil lieu.

**US08: En tant qu'Organisateur (Chloé), je veux pouvoir indiquer les genres musicaux habituellement programmés**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur la page "Modifier le Profil du Lieu",
        **Alors** je vois une section "Genres Musicaux" avec une liste de genres communs (ex: Pop, Rock, Folk, Jazz, Electro, Hip-Hop...) sous forme de cases à cocher ou sélection multiple.
    2.  **Vu que** j'ai sélectionné un ou plusieurs genres,
        **Quand** j'enregistre le profil,
        **Alors** ces genres sont associés à mon lieu.
    3.  **Vu que** un artiste consulte le profil public de mon lieu,
        **Alors** il voit la liste des genres programmés (sous forme de tags/badges par exemple).

---

## Epic 2 : Recherche & Découverte (Matching)

**US11: En tant qu'Artiste (Alex), je veux pouvoir rechercher des lieux/organisateurs**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté en tant qu'Artiste,
        **Quand** je clique sur le lien "Rechercher des Lieux" dans la navigation,
        **Alors** j'accède à la page de recherche de lieux (cf. Wireframe 3.1).

**US12: En tant qu'Artiste (Alex), je veux pouvoir filtrer ma recherche de lieux par : Localisation (ville/rayon)**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur la page de recherche de lieux,
        **Alors** je vois un champ de saisie pour la localisation (ex: "Ville ou Code Postal").
    2.  **(Optionnel MVP)** **Et alors** je vois une option pour définir un rayon de recherche (ex: slider ou dropdown +10km, +50km).
    3.  **Quand** je saisis une localisation et applique les filtres,
        **Alors** seuls les lieux situés dans cette zone géographique sont affichés dans les résultats.

**US13: En tant qu'Artiste (Alex), je veux pouvoir filtrer ma recherche de lieux par : Genre(s) musicaux**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur la page de recherche de lieux,
        **Alors** je vois une option pour sélectionner un ou plusieurs genres musicaux (basée sur la même liste que US08).
    2.  **Quand** je sélectionne des genres et applique les filtres,
        **Alors** seuls les lieux ayant déclaré programmer au moins un de ces genres sont affichés.

**US15: En tant qu'Artiste (Alex), je veux pouvoir filtrer ma recherche de lieux par : Disponibilité (Date/Période)**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis sur la page de recherche de lieux,
        **Alors** je vois une option pour sélectionner une date spécifique ou une période (début/fin).
    2.  **Quand** je sélectionne une date/période et applique les filtres,
        **Alors** seuls les lieux ayant indiqué des disponibilités (ou n'étant pas marqués comme complets/fermés) pour cette date/période dans leur calendrier (cf US38) sont affichés.

**US16: En tant qu'Artiste (Alex), je veux voir les résultats de recherche sous forme de liste claire**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** j'ai effectué une recherche de lieux,
        **Alors** les résultats s'affichent sous forme de liste de cartes (cf. Wireframe 3.1).
    2.  **Alors** chaque carte affiche au minimum : Photo/Logo du lieu, Nom du lieu, Ville, Genres principaux.
    3.  **Alors** chaque carte contient un lien/bouton clair ("Voir Profil") qui mène à la page détaillée du profil du lieu.
    4.  **Vu que** aucun résultat ne correspond aux filtres,
        **Alors** un message clair indique "Aucun lieu trouvé pour ces critères".

**US17: En tant qu'Organisateur (Chloé), je veux pouvoir rechercher des artistes**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté en tant qu'Organisateur,
        **Quand** je clique sur le lien "Rechercher des Artistes" dans la navigation,
        **Alors** j'accède à la page de recherche d'artistes (cf. Wireframe 3.2).

**US18: En tant qu'Organisateur (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Genre(s) musicaux**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:** (Similaire à US13, mais basé sur les genres des artistes)
    1.  Filtre par genre(s) disponible.
    2.  Affiche les artistes correspondant aux genres sélectionnés.

**US19: En tant qu'Organisateur (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Localisation**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:** (Similaire à US12, mais basé sur la localisation déclarée des artistes)
    1.  Filtre par localisation (Ville/CP/Rayon) disponible.
    2.  Affiche les artistes basés dans la zone sélectionnée.

**US20: En tant qu'Organisateur (Chloé), je veux pouvoir filtrer ma recherche d'artistes par : Disponibilité (Date/Période)**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:** (Similaire à US15, mais basé sur le calendrier artiste - US37)
    1.  Filtre par date/période disponible.
    2.  Affiche les artistes ayant indiqué être disponibles (ou non indisponibles) pour cette date/période.

**US22: En tant qu'Organisateur (Chloé), je veux voir les résultats de recherche sous forme de liste claire**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:** (Similaire à US16, mais pour les artistes)
    1.  Résultats sous forme de liste de cartes artiste (cf. Wireframe 3.2).
    2.  Chaque carte affiche : Photo artiste, Nom artiste, Ville, Genres.
    3.  **(Optionnel MVP)** Chaque carte affiche un mini-player ou lien rapide vers un extrait musical.
    4.  Chaque carte a un lien clair vers le profil détaillé de l'artiste.
    5.  Message si aucun résultat.

---

## Epic 3 : Workflow de Booking (Proposition, Négociation, Confirmation)

**US23: En tant qu'Artiste (Alex), depuis un profil Lieu, je veux pouvoir initier une proposition de booking pour une date**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je consulte le profil public d'un lieu,
        **Alors** je vois un bouton "Proposer un Booking".
    2.  **Quand** je clique sur ce bouton,
        **Alors** un formulaire/modal s'ouvre (cf. Wireframe 4.1).
    3.  **Alors** le formulaire me permet de sélectionner une date (idéalement via un datepicker qui pourrait griser les dates non-dispos du lieu).
    4.  **Alors** le formulaire contient un champ pour un message personnalisé.
    5.  **Quand** je remplis la date et le message et clique sur "Envoyer la proposition",
        **Alors** une proposition de booking est créée avec le statut "Envoyée", liée à moi, au lieu, et à la date/message.
    6.  **Et alors** je reçois une confirmation visuelle de l'envoi.
    7.  **Et alors** l'organisateur du lieu reçoit une notification.

**US24: En tant qu'Organisateur (Chloé), depuis un profil Artiste, je veux pouvoir initier une proposition de booking pour une date**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je consulte le profil public d'un artiste,
        **Alors** je vois un bouton "Proposer un Booking".
    2.  **Quand** je clique sur ce bouton,
        **Alors** un formulaire/modal s'ouvre (cf. Wireframe 4.1).
    3.  **Alors** le formulaire me permet de sélectionner une date.
    4.  **Alors** le formulaire contient un champ pour proposer un cachet initial (numérique).
    5.  **Alors** le formulaire contient un champ pour un message personnalisé.
    6.  **Quand** je remplis les champs et clique sur "Envoyer la proposition",
        **Alors** une proposition de booking est créée avec le statut "Envoyée", liée à moi, à l'artiste, date, cachet proposé, message.
    7.  **Et alors** je reçois une confirmation visuelle.
    8.  **Et alors** l'artiste reçoit une notification.

**US25: En tant qu'utilisateur (Alex/Chloé), je veux voir les propositions envoyées/reçues dans un espace dédié (dashboard/liste)**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté,
        **Quand** j'accède à la section "Mes Bookings / Propositions",
        **Alors** je vois une liste de toutes les propositions me concernant (envoyées et reçues).
    2.  **Alors** chaque ligne de la liste affiche au minimum : Nom de l'autre partie (Artiste/Lieu), Date proposée, Statut actuel (Envoyée, Lue, Répondu, Acceptée, Refusée, Annulée).
    3.  **Alors** la liste est triée par défaut par date de dernière modification (la plus récente en haut).
    4.  **Alors** je peux filtrer la liste par statut (Tabs: Tout, En attente, Confirmés, Refusés/Annulés).
    5.  **Alors** chaque ligne est cliquable et mène à la page de détail de la proposition/conversation.

**US26: En tant qu'utilisateur (Alex/Chloé), je veux pouvoir consulter les détails d'une proposition reçue**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** j'ai cliqué sur une proposition dans ma liste,
        **Alors** j'accède à la page de détail (cf. Wireframe 4.3).
    2.  **Alors** la page affiche clairement : Qui a initié, la date proposée, le cachet proposé (si applicable), le message initial.
    3.  **Alors** la page affiche le statut actuel de la proposition.
    4.  **Alors** la page contient un lien vers le profil public de l'autre partie.

**US27: En tant qu'utilisateur (Alex/Chloé), je veux pouvoir Accepter une proposition de booking telle quelle**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je consulte une proposition reçue qui est en attente de ma réponse,
        **Alors** je vois un bouton "Accepter".
    2.  **Quand** je clique sur "Accepter",
        **Alors** le statut de la proposition passe à "Confirmé".
    3.  **Et alors** l'autre partie reçoit une notification de confirmation.
    4.  **Et alors** l'événement est ajouté aux calendriers Rythmons des deux parties.
    5.  **Et alors** les boutons d'action (Accepter/Refuser) disparaissent de cette proposition.

**US28: En tant qu'utilisateur (Alex/Chloé), je veux pouvoir Refuser une proposition de booking (avec motif optionnel)**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je consulte une proposition reçue qui est en attente de ma réponse,
        **Alors** je vois un bouton "Refuser".
    2.  **Quand** je clique sur "Refuser",
        **Alors** (Optionnel) un champ simple apparaît pour donner une raison.
    3.  **Et que** je confirme le refus,
        **Alors** le statut de la proposition passe à "Refusé".
    4.  **Et alors** l'autre partie reçoit une notification de refus (avec le motif si fourni).
    5.  **Et alors** les boutons d'action (Accepter/Refuser) disparaissent.

**US29: En tant qu'utilisateur (Alex/Chloé), je veux pouvoir Contre-Proposer des termes (date, cachet) via la messagerie**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je consulte une proposition reçue ou envoyée (non finalisée),
        **Alors** je vois une zone de messagerie associée (cf. Wireframe 4.3 / US32).
    2.  **Quand** j'écris un message dans cette zone (ex: "Le cachet est un peu bas, possible 150€ ?" ou "Le 16 n'est plus possible, mais le 17 oui ?"),
        **Et que** je l'envoie,
        **Alors** le message apparaît dans le fil de discussion et l'autre partie est notifiée.
    3.  **Alors** le statut de la proposition peut passer à "Répondu" ou "En négociation" (TBD : Gestion fine des statuts de négo).
    4.  **(Note)** Le MVP se concentre sur la discussion via messagerie. L'acceptation formelle (US27) se fait sur la base de la dernière offre implicite ou explicite comprise par les utilisateurs via les messages.

**US31: En tant qu'utilisateur (Alex/Chloé), une fois un booking "Confirmé", je veux y accéder facilement (détails finaux)**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** une proposition a le statut "Confirmé" dans ma liste,
        **Quand** je clique dessus,
        **Alors** j'accède à une vue de détail du booking confirmé.
    2.  **Alors** cette vue récapitule clairement : Nom Artiste, Nom Lieu, Date et Heure (Heure à ajouter ?), Cachet convenu, Contact de l'autre partie (email/tél si partagé).
    3.  **Alors** la Fiche Technique simplifiée de l'artiste est accessible depuis cette vue.
    4.  **Alors** le fil de discussion reste consultable (historique).

---

## Epic 4 : Messagerie & Notifications

**US32: En tant qu'utilisateur (Alex/Chloé), je veux avoir un système de messagerie interne lié à chaque proposition/booking**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** j'accède à la page de détail d'une proposition (cf. Wireframe 4.3),
        **Alors** une section de messagerie est visible, affichant les messages échangés concernant *uniquement* cette proposition.
    2.  **Alors** les messages sont affichés chronologiquement (le plus récent en bas).
    3.  **Alors** chaque message indique l'expéditeur (Moi / Nom de l'autre partie) et l'heure d'envoi.

**US33: En tant qu'utilisateur (Alex/Chloé), je veux pouvoir envoyer et recevoir des messages texte simples**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis dans la section messagerie d'une proposition,
        **Alors** je vois un champ de saisie de texte et un bouton "Envoyer".
    2.  **Quand** je tape un message et clique sur "Envoyer",
        **Alors** le message est ajouté au fil de discussion et stocké en base de données.
    3.  **Et alors** l'autre partie reçoit une notification (US34).

**US34: En tant qu'utilisateur (Alex/Chloé), je veux recevoir une notification (dans l'app) lorsqu'une action importante survient**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** une action listée ci-dessous se produit me concernant,
        **Alors** je reçois une notification visible dans l'interface (ex: centre de notifications / badge).
    2.  **Actions déclenchant une notification :**
        *   Nouvelle proposition de booking reçue.
        *   Nouveau message reçu dans une conversation de booking.
        *   Une proposition que j'ai envoyée est Acceptée.
        *   Une proposition que j'ai envoyée est Refusée.
        *   Une proposition que j'ai envoyée est Annulée par l'autre partie.
        *   Une proposition que j'ai reçue est Annulée par l'autre partie.

**US35: En tant qu'utilisateur (Alex/Chloé), je veux voir un indicateur de messages/notifications non lus**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** j'ai des notifications ou des messages non lus,
        **Alors** un indicateur visuel (ex: badge numérique rouge) apparaît sur l'icône/lien "Notifications" et/ou "Messagerie" dans la navigation principale.
    2.  **Quand** je consulte les nouvelles notifications/messages,
        **Alors** l'indicateur est mis à jour (diminue ou disparaît).

---

## Epic 5 : Calendrier

**US37: En tant qu'Artiste (Alex), je veux pouvoir indiquer mes périodes d'indisponibilité dans un calendrier**
*   **Persona:** Alex
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté en tant qu'Artiste,
        **Quand** j'accède à la page "Mon Calendrier" (cf. Wireframe 5.1),
        **Alors** je vois une vue calendrier (ex: mensuelle).
    2.  **Quand** je clique sur un ou plusieurs jours dans le calendrier,
        **Alors** ces jours sont marqués comme "Indisponible" (avec un indicateur visuel clair).
    3.  **Quand** je reclique sur un jour marqué indisponible,
        **Alors** il redevient disponible.
    4.  **Alors** ces informations de disponibilité sont enregistrées et utilisées par le filtre de recherche (US20).

**US38: En tant qu'Organisateur (Chloé), je veux pouvoir indiquer les créneaux ouverts/fermés à la programmation dans mon calendrier**
*   **Persona:** Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** je suis connecté en tant qu'Organisateur,
        **Quand** j'accède à la page "Calendrier du Lieu",
        **Alors** je vois une vue calendrier.
    2.  **Quand** je clique sur un jour,
        **Alors** je peux le marquer comme "Ouvert à la programmation", "Fermé/Pas de concert", ou il est automatiquement marqué "Complet" si un booking est confirmé pour ce jour.
    3.  **Alors** ces informations sont enregistrées et utilisées par le filtre de recherche (US15).

**US39: En tant qu'utilisateur (Alex/Chloé), je veux que mes bookings confirmés sur Rythmons apparaissent dans mon calendrier**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** un booking a été confirmé (statut "Confirmé"),
        **Quand** je consulte mon calendrier Rythmons,
        **Alors** je vois un événement clair indiquant ce booking à la date convenue.
    2.  **Alors** l'événement dans le calendrier est cliquable et mène au détail du booking confirmé (US31).

**US40: En tant qu'utilisateur (Alex/Chloé), je veux que le système utilise mon calendrier pour filtrer les recherches**
*   **Persona:** Alex / Chloé
*   **Priorité:** P1
*   **Critères d'Acceptation:**
    1.  **Vu que** Alex recherche des lieux pour une date où Chloé a marqué son lieu comme "Fermé" (US38),
        **Alors** le lieu de Chloé n'apparaît pas dans les résultats pour cette date.
    2.  **Vu que** Chloé recherche des artistes pour une date où Alex s'est marqué comme "Indisponible" (US37),
        **Alors** Alex n'apparaît pas dans les résultats pour cette date.
    3.  **Vu que** une date est déjà "Confirmée" dans le calendrier d'un lieu ou d'un artiste,
        **Alors** ils ne devraient pas apparaître comme disponibles pour cette date dans les recherches (sauf cas particulier de lieux pouvant accueillir plusieurs artistes ? À clarifier si besoin, mais simplification pour MVP).

---

## 2. Prochaines Étapes

Ces User Stories détaillées avec leurs Critères d'Acceptation doivent être intégrées dans l'outil de gestion de projet (Jira, Linear...). Elles serviront de base à la décomposition en tâches techniques lors de la planification des sprints et de référence pour les tests fonctionnels et l'assurance qualité. 