# Plan de projet — Appetit resto | Design System

**Status**: Approved
**Created**: 2026-12-17  
**Mode**: Standard

## 1. Project Overview

**Nom**: Appetit resto (orthographe conservée telle que fournie; confirmer avant publication si souhaité).  
**Type**: Site vitrine public, composé d'une page d'accueil et de trois pages de carte, sans authentification.  
**Localisation**: Abidjan, quartier Cocody (la saisie initiale était « cocdy »; Cocody est retenu sous réserve de confirmation). L'adresse précise reste à fournir.  
**Positionnement**: Cadre propre, cuisine variée, prix annoncés à partir de 5 000 FCFA.  
**Objectif**: Présenter clairement l'établissement et sa proposition culinaire, puis orienter les visiteurs vers les coordonnées et les actions de réservation ou de commande lorsqu'elles seront configurées.

## 2. Goals & Requirements

- Réaliser un site responsive en français pour mobile et ordinateur, avec une page d'accueil et une page dédiée à chacune des trois cuisines.
- Utiliser exclusivement HTML, CSS et JavaScript vanilla; aucun framework JavaScript ni backend applicatif.
- Présenter les cuisines africaine, européenne et asiatique sur des pages séparées. L'utilisateur a approuvé une sélection de cinq mets et leurs prix pour chaque page; afficher uniquement les noms et prix, sans descriptions.
- Inclure un menu, les horaires, le contact/localisation, une galerie, une section événements/actualités et des appels à l'action de réservation et de commande.
- Afficher les horaires confirmés : lundi-samedi, 10 h à 3 h du matin. Ne pas déduire les horaires du dimanche.
- Afficher les prix en FCFA (XOF), selon la devise confirmée par l'utilisateur.
- Aucun logo n'est prévu.
- Les CTA de réservation et de commande sont des éléments d'interface à configurer plus tard. Tant qu'aucun numéro, lien ou service de réservation/commande n'est fourni, ils ne doivent pas laisser croire qu'une action est opérationnelle; les afficher comme « bientôt » ou non actifs.
- Respecter strictement les exclusions visuelles : aucun dégradé et aucun cliché graphique.
- Les animations restent subtiles, éditoriales et non nécessaires à la compréhension; respecter `prefers-reduced-motion`.

## 3. Architecture

- **Site**: pages statiques en HTML sémantique, CSS écrit pour le projet et JavaScript vanilla pour la navigation, les interactions légères et les animations.
- **Hébergement**: hors périmètre de cette première version. Aucun service cloud, serveur applicatif ni API métier n'est demandé.
- **Données**: contenus éditoriaux statiques maintenus dans les fichiers du site jusqu'à décision ultérieure d'ajouter un système de gestion.
- **Authentification**: aucune.
- **Limite fonctionnelle**: une page statique ne peut pas enregistrer, confirmer ni traiter une réservation ou une commande. Leur activation nécessitera un lien externe ou un service/backend dédié, ainsi que les coordonnées et le parcours métier correspondants.

## 4. Données & intégrations

- **Base de données**: aucune prévue.
- **Réservation/commande**: aucune intégration définie. Les boutons restent des emplacements d'interface jusqu'à réception des liens ou au choix d'un service.
- **Contact et localisation**: numéro, adresse exacte, liens sociaux et destination des boutons à fournir; ne pas fabriquer ces valeurs.
- **Images temporaires**: rechercher des photographies de plats et d'ambiance sur des sources web dont les conditions autorisent l'usage prévu. Vérifier les licences et obligations d'attribution image par image, conserver les URL de source et les preuves/conditions applicables, éviter le hotlinking lorsque les conditions ou la stabilité ne le permettent pas, puis remplacer les images temporaires par des photos propres au restaurant avant publication finale.

## 5. API Design & Functional Flows

- **API**: aucune API dans le périmètre initial.
- **Navigation**: navigation responsive entre l'accueil et les trois pages de cuisine, avec état et focus clavier visibles.
- **Découverte du menu**: chacune des trois pages présente les cinq mets et les prix FCFA de la sélection approuvée par l'utilisateur, sans descriptions.
- **Événements/actualités**: présenter uniquement des informations réelles fournies par le restaurant; masquer la section ou indiquer qu'il n'y a pas d'actualité plutôt que d'inventer des événements.
- **CTA**: réservation et commande visibles comme intentions futures, mais non présentées comme fonctionnelles avant configuration de leur destination.
- **Horaires**: afficher les heures de fermeture après minuit sans ambiguïté (« jusqu'à 3 h du matin »); ne pas afficher de statut « ouvert maintenant » sans mécanisme fiable de fuseau horaire et de disponibilité.

## 6. Design System & UI

**Bibliothèques**: aucune. La structure, les styles et les interactions seront réalisés en HTML, CSS et JavaScript vanilla.

**Direction artistique**: éditoriale, chaleureuse et soignée, avec une hiérarchie typographique nette, de l'espace et une mise en page aérée. Éviter les motifs de décoration génériques et les codes visuels caricaturaux associés aux cuisines citées. Pas de logo.

**Palette de trois couleurs**:
- Ivoire `#F4F0E7` — fonds principaux et surfaces lumineuses.
- Vert profond `#193B33` — texte principal, navigation et zones de contraste.
- Terre cuite `#A84F32` — accents, liens et CTA.

Ne pas ajouter de dégradés; les superpositions éventuelles sur la photo héro utilisent une teinte unie, jamais un fondu. Vérifier le contraste des combinaisons dans les composants réels.

**Hero**: grande photographie de fond évocatrice, cadrage adapté aux petits écrans et texte lisible sur une surface/voile uni suffisamment contrasté. Le visuel doit représenter le lieu ou une assiette réellement pertinente, et non une image générique trompeuse.

**Motion design**: apparitions discrètes à l'entrée de sections, transitions courtes sur les interactions et effets de survol sobres. Pas de parallaxe forcée, de mouvement permanent ni d'animation bloquant l'accès au contenu. Désactiver/réduire les animations selon `prefers-reduced-motion`.

**Photographie**: banque d'images de transition uniquement après vérification des droits. Prévoir le remplacement simple des fichiers par des images originales de marque; optimiser dimensions, poids, formats et textes alternatifs.

## 7. Implementation Plan & Acceptance

**Fichiers attendus au scaffold**:
- `index.html` — page d'accueil et accès aux cartes par cuisine.
- `mets-africains.html` — catalogue de mets africains avec leurs prix.
- `mets-europeens.html` — catalogue de mets européens avec leurs prix.
- `mets-asiatiques.html` — catalogue de mets asiatiques avec leurs prix.
- `style.css` — mise en page responsive, palette, composants et animations.
- `app.js` — interactions limitées et non critiques; aucun faux traitement de réservation/commande.
- `assets/` — médias licenciés et leurs variantes, avec notes de source/licence utiles.
- `README.md` — instructions pour prévisualiser le site et remplacer les contenus et médias.

**Éléments déjà présents**: la page d'accueil, les trois pages de cuisine, les styles et le script sont implémentés.

**Critères d'acceptation**:
- rendu utilisable sur mobile et grand écran, navigation clavier et contenu lisible;
- chaque page de cuisine affiche les cinq mets et les prix FCFA approuvés par l'utilisateur, sans descriptions;
- horaires reproduits fidèlement, sans supposer les heures du dimanche;
- CTA de réservation/commande honnêtes et non opérationnels tant que leurs destinations ne sont pas configurées;
- aucune dépendance de framework, backend ou authentification;
- exactement trois couleurs de palette, aucun dégradé, aucun cliché visuel;
- animations discrètes, avec prise en compte de la préférence de réduction du mouvement;
- images de transition vérifiées quant à leurs droits, sources documentées et remplacement par des photos de marque prévu.

**Informations à confirmer avant publication**: orthographe définitive de « Appetit resto », adresse complète à Cocody, correspondance des mets et tarifs proposés avec l'offre réelle, numéro et liens de contact, destinations des CTA, horaires du dimanche si le restaurant souhaite les afficher, événements réels et choix définitif des photographies.
