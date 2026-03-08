# UI Style Guide / Design System (Version Initiale) - Plateforme "Rythmons"

**Version:** 0.1
**Date:** 2024-07-26
**Basé sur :** Vision Document, Personas, Wireframes

## 1. Introduction & Philosophie

Ce document établit les lignes directrices initiales pour l'identité visuelle et l'interface utilisateur (UI) de "Rythmons". L'objectif est de créer une expérience **claire, intuitive, professionnelle et digne de confiance**, tout en reflétant subtilement le dynamisme du secteur musical.

**Principes Directeurs :**

*   **Clarté avant tout :** L'interface doit être facile à comprendre et à utiliser, réduisant la charge cognitive pour les utilisateurs souvent occupés (Alex, Chloé).
*   **Cohérence :** Les éléments d'interface et les interactions doivent être prévisibles et cohérents sur l'ensemble de la plateforme.
*   **Efficacité :** L'UI doit faciliter l'accomplissement des tâches clés (recherche, proposition, confirmation) de manière rapide et fluide.
*   **Accessibilité :** Viser une bonne lisibilité et des contrastes suffisants (sera affiné avec les couleurs finales).
*   **Modernité & Professionnalisme :** Utiliser un design épuré, inspirant confiance, adapté à une application SaaS.

## 2. Palette de Couleurs

*(Hypothèse : Palette moderne et sobre avec une touche d'énergie. Les codes hexadécimaux sont des exemples et devront être affinés dans Figma.)*

*   **Primaire (Branding, Actions principales) :**
    *   `Bleu Profond (#1E3A8A)` : Inspire confiance, sérieux, stabilité. Utilisé pour les boutons principaux, liens importants, éléments de navigation actifs.
*   **Secondaire (Complément, Accents) :**
    *   `Turquoise Vif (#06B6D4)` : Apporte une touche d'énergie et de créativité liée à la musique. Utilisé pour des accents, illustrations, ou états spécifiques.
*   **Neutres (Fonds, Texte, Bordures) :**
    *   `Blanc (#FFFFFF)` : Fond principal pour la clarté.
    *   `Gris Très Clair (#F9FAFB)` : Pour les fonds légèrement distincts (ex: cartes).
    *   `Gris Clair (#E5E7EB)` : Bordures, séparateurs.
    *   `Gris Moyen (#6B7280)` : Texte secondaire, placeholders.
    *   `Gris Foncé (#1F2937)` : Texte principal pour une bonne lisibilité.
*   **Sémantiques (Statuts, Notifications) :**
    *   `Succès (Vert - #10B981)` : Confirmation, actions réussies.
    *   `Avertissement (Orange - #F59E0B)` : Actions nécessitant attention.
    *   `Erreur (Rouge - #EF4444)` : Problèmes, actions destructrices.
    *   `Information (Bleu Clair - #3B82F6)` : Messages informatifs.

**Utilisation :** Limiter l'usage des couleurs vives aux éléments importants (CTAs, notifications) pour ne pas surcharger l'interface. Les neutres doivent dominer pour assurer la clarté.

## 3. Typographie

*(Hypothèse : Utilisation d'une police sans-serif moderne et lisible, disponible via Google Fonts ou incluse par défaut, pour une bonne compatibilité web.)*

*   **Police Principale (Titres & Corps) :** `Inter` (ou `Poppins`, `Manrope` - à valider)
    *   **Justification :** Excellente lisibilité à différentes tailles, large jeu de graisses, look moderne et neutre adapté au SaaS.
*   **Hiérarchie & Tailles (Exemples basés sur TailwindCSS defaults - à ajuster) :**
    *   `H1 / Titre Page (text-2xl ou 3xl, font-bold)` : Pour les titres principaux d'écran.
    *   `H2 / Titre Section (text-xl ou 2xl, font-semibold)` : Pour les titres de sections majeures.
    *   `H3 / Sous-titre (text-lg ou xl, font-medium)` : Pour les sous-sections.
    *   `Corps de Texte (text-base, font-normal)` : Texte principal, descriptions.
    *   `Texte Secondaire / Labels (text-sm, font-normal)` : Labels de formulaires, métadonnées.
    *   `Texte Petit / Légendes (text-xs, font-normal)` : Notes, informations discrètes.
*   **Graisses :** Utiliser `Normal (400)`, `Medium (500)`, `Semibold (600)`, `Bold (700)` pour créer une hiérarchie claire sans abuser des variations.
*   **Hauteur de Ligne (Leading) :** Utiliser des hauteurs de ligne généreuses (ex: `leading-relaxed`) pour améliorer la lisibilité des paragraphes.

## 4. Layout & Espacement

*   **Système de Grille :** Utiliser une grille standard (ex: 12 colonnes pour les layouts larges) pour aligner les éléments et assurer la cohérence structurelle.
*   **Espacement :** Se baser sur une échelle d'espacement cohérente (ex: multiple de 4px ou 8px, aligné avec les `space-*` de TailwindCSS) pour les marges (`margin`) et le remplissage (`padding`) des éléments et des sections. Cela crée un rythme visuel harmonieux.
    *   Ex: `space-y-4` pour l'espacement vertical entre éléments d'un formulaire, `p-6` pour le padding interne d'une carte.
*   **Respirabilité :** Privilégier les interfaces aérées. Ne pas surcharger les écrans d'information. Utiliser l'espace blanc de manière stratégique pour guider l'œil et améliorer la clarté.

## 5. Composants UI Clés (Style de Base)

*(Ces descriptions guideront la création des composants réutilisables dans Figma/Code.)*

*   **Boutons :**
    *   *Primaire (Bleu Profond)* : Fond plein, texte blanc, coins légèrement arrondis. Effet `hover`/`focus` subtil (assombrissement léger).
    *   *Secondaire (Contour)* : Bordure (ex: Gris Clair ou Bleu Profond), fond transparent/blanc, texte (ex: Bleu Profond ou Gris Foncé). Effet `hover` avec fond léger.
    *   *Tertiaire/Texte :* Pas de bordure ni fond, juste le texte coloré (ex: Bleu Profond). Effet `hover` avec soulignement léger.
    *   *Destructeur (Rouge)* : Fond rouge, texte blanc (pour actions comme Refuser/Annuler).
*   **Champs de Formulaire (Inputs, Textareas, Selects) :**
    *   Bordure simple (Gris Clair).
    *   Fond blanc/Gris Très Clair.
    *   Coins légèrement arrondis.
    *   Labels clairs au-dessus (`text-sm`).
    *   Placeholder (Gris Moyen).
    *   État `focus` clair (ex: bordure Bleue Profonde).
    *   Affichage des erreurs explicite (texte rouge en dessous, bordure rouge).
*   **Cartes (Cards) :**
    *   Fond blanc ou Gris Très Clair.
    *   Coins arrondis.
    *   Ombre portée subtile (`shadow-sm` ou `shadow-md`) pour délimiter.
    *   Padding interne cohérent (ex: `p-4` ou `p-6`).
    *   Structure claire du contenu à l'intérieur (titre, description, actions).
*   **Badges / Tags :**
    *   Petits éléments avec fond coloré (utilisant les couleurs sémantiques ou secondaires) et texte contrasté.
    *   Coins arrondis (voire `pill`).
    *   Utilisés pour indiquer des statuts (Confirmé, En attente), des genres musicaux, etc.
*   **Notifications / Toasts :**
    *   Bandeaux discrets (souvent en haut ou bas de l'écran).
    *   Fond coloré selon le type (Succès, Erreur, Info) avec icône correspondante.
    *   Texte clair et concis.
    *   Option pour fermer.

## 6. Iconographie

*(Hypothèse : Utilisation d'une bibliothèque d'icônes SVG cohérente et moderne.)*

*   **Bibliothèque :** `Heroicons` (par les créateurs de Tailwind) ou `Feather Icons`.
    *   **Justification :** Styles épurés (outline/solid), large choix, bonne intégration avec Tailwind/React.
*   **Style :** Utiliser principalement le style "outline" pour la légèreté, et "solid" pour les éléments actifs ou importants si nécessaire.
*   **Taille & Couleur :** Utiliser les tailles et couleurs de manière cohérente avec la typographie et la palette.

## 7. Imagerie & Illustrations

*   **Photos de Profil :** Permettre aux utilisateurs d'uploader leurs propres photos. Prévoir un placeholder neutre et professionnel par défaut.
*   **Illustrations :** (Si utilisées, potentiellement post-MVP) Opter pour un style moderne, épuré, peut-être avec des touches de la couleur secondaire (Turquoise Vif), pour les pages vides, les succès, ou l'onboarding. Éviter les illustrations trop complexes ou chargées.

## 8. Prochaines Étapes

Ce guide initial doit être utilisé comme référence pour la création des maquettes haute fidélité dans Figma. Il sera enrichi et détaillé au fur et à mesure de la conception, notamment avec :
*   Des exemples visuels concrets de chaque composant.
*   Des règles d'accessibilité plus précises (contrastes validés).
*   Des patterns d'interaction spécifiques.
*   La définition des composants pour mobile. 