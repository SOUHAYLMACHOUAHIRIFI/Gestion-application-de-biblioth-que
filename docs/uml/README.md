# Diagrammes UML et d’activité — BiblioTech USMBA

Ce dossier contient les diagrammes des deux profils authentifiés réellement définis dans le code : **Étudiant** et **Gestionnaire / Bibliothécaire**.

## Diagrammes visuels (SVG)

Les diagrammes ci-dessous sont des fichiers SVG autonomes : GitHub les affiche directement dans ce README et ils peuvent être ouverts ou intégrés dans un rapport.

### 1. Activité — Étudiant

![Diagramme d’activité du profil Étudiant](./03-activite-etudiant.svg)

[Ouvrir le diagramme Étudiant en SVG](./03-activite-etudiant.svg)

### 2. Activité — Gestionnaire

![Diagramme d’activité du profil Gestionnaire](./04-activite-gestionnaire.svg)

[Ouvrir le diagramme Gestionnaire en SVG](./04-activite-gestionnaire.svg)

## Sources PlantUML — cas d’utilisation

- [01-cas-utilisation-etudiant.puml](./01-cas-utilisation-etudiant.puml)
- [02-cas-utilisation-gestionnaire.puml](./02-cas-utilisation-gestionnaire.puml)

## Profils du système

Le type `Role` dans `src/types.ts` définit exactement deux rôles :
- `ETUDIANT`
- `GESTIONNAIRE`

Le visiteur non connecté n'est pas un troisième profil authentifié. Il accède à l'écran de connexion et peut ouvrir le formulaire d'inscription étudiant.

## Périmètre fonctionnel représenté

### Étudiant
- Consultation et recherche du catalogue (titre, auteur, ISBN, cote) ;
- filtrage par catégorie et consultation des détails/disponibilités ;
- consultation des emprunts enregistrés au guichet, échéances et statuts ;
- lecture des notifications et marquage comme lues.

**Règle métier :** l’étudiant ne réalise pas de réservation ou de prêt en ligne. Il repère l’ouvrage puis se présente au guichet. Le Gestionnaire enregistre ensuite l’emprunt.

### Gestionnaire / Bibliothécaire
- consultation, recherche et gestion de l’inventaire ;
- ajout d’un ouvrage par scan ISBN/code-barres ou saisie manuelle ;
- modification et suppression d’ouvrages ;
- recherche et filtrage des emprunts ;
- enregistrement d’un prêt au guichet et calcul de l’échéance ;
- enregistrement du retour physique ;
- suivi des retards et création de notifications de rappel.

## Correspondance avec le code

- `src/types.ts` : rôles et modèles `User`, `Book`, `EmpruntLivre`, `NotificationRappel`.
- `src/context/AuthContext.tsx` : connexion, inscription, déconnexion et session.
- `src/App.tsx` : sélection de l’espace selon le rôle et orchestration des prêts, retours et notifications.
- `src/components/StudentCatalog.tsx` : catalogue, filtres, emprunts et notifications côté étudiant.
- `src/components/ManagerDashboard.tsx` : inventaire, emprunts, retours, retards et notifications côté gestionnaire.

## Limites et fidélité au prototype

Ces diagrammes représentent les fonctionnalités observées dans le dépôt, et non une spécification théorique plus large :
- la session, le catalogue et les emprunts sont sauvegardés dans le `localStorage` du navigateur ;
- le code de connexion détermine le rôle à partir de l’adresse e-mail ; le mot de passe n’est pas validé par un service d’authentification ;
- les notifications sont stockées dans l’application ; l’envoi effectif d’e-mails ou de SMS externes n’est pas implémenté/démontré ;
- les prêts et retours restent des opérations physiques au guichet, enregistrées ensuite par le Gestionnaire.

---
Projet : **Gestion-application-de-bibliothèque — BiblioTech USMBA**
