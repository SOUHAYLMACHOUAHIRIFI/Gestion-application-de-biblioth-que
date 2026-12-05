# Diagrammes UML — BiblioTech USMBA

Ce dossier contient les diagrammes de cas d'utilisation des **deux profils authentifiés réellement définis dans le code** de BiblioTech USMBA.

## Fichiers

| Fichier | Description |
|---|---|
| [01-cas-utilisation-etudiant.puml](./01-cas-utilisation-etudiant.puml) | Fonctions accessibles au profil Étudiant |
| [02-cas-utilisation-gestionnaire.puml](./02-cas-utilisation-gestionnaire.puml) | Fonctions accessibles au profil Gestionnaire / Bibliothécaire |

## Profils du système

Le type `Role` dans `src/types.ts` définit exactement deux rôles :
- `ETUDIANT`
- `GESTIONNAIRE`

Le visiteur non connecté n'est pas un troisième profil authentifié. Il accède à l'écran de connexion et peut ouvrir le formulaire d'inscription étudiant.

## Périmètre fonctionnel représenté

### Étudiant
- Connexion et inscription étudiant ;
- consultation du catalogue ;
- recherche par titre, auteur, ISBN ou cote ;
- filtrage par catégorie et consultation des détails/disponibilités ;
- consultation des emprunts enregistrés au guichet ;
- consultation des échéances et notifications ;
- marquage d'une notification comme lue.

**Règle métier importante :** l'étudiant ne réalise pas de réservation ou de prêt en ligne. Il repère l'ouvrage dans le catalogue puis se présente au guichet. Le Gestionnaire enregistre ensuite l'emprunt.

### Gestionnaire / Bibliothécaire
- consultation de l'inventaire et des indicateurs ;
- ajout, modification et suppression d'ouvrages ;
- lecture d'un ISBN/code-barres avec la caméra dans le formulaire d'ajout ;
- recherche et filtrage des emprunts ;
- enregistrement d'un prêt au guichet et calcul de l'échéance ;
- enregistrement du retour physique ;
- suivi des retards et création de notifications de rappel.

## Correspondance avec le code

- `src/types.ts` : rôles et modèles `User`, `Book`, `EmpruntLivre`, `NotificationRappel`.
- `src/context/AuthContext.tsx` : connexion, inscription, déconnexion et session.
- `src/App.tsx` : sélection de l'espace selon le rôle et orchestration des prêts, retours et notifications.
- `src/components/StudentCatalog.tsx` : catalogue, filtres, emprunts et notifications côté étudiant.
- `src/components/ManagerDashboard.tsx` : inventaire, emprunts, retours, retards et notifications côté gestionnaire.

## Générer les diagrammes

Les fichiers `.puml` sont des sources PlantUML. Pour produire des images PNG ou SVG :
1. Ouvrir [PlantUML](https://www.plantuml.com/plantuml/) ou utiliser l'extension PlantUML de VS Code.
2. Copier le contenu du fichier souhaité ou ouvrir directement le fichier avec l'extension.
3. Exporter en PNG ou SVG pour l'intégrer dans le rapport.

## Limites et fidélité au prototype

Ces diagrammes représentent les fonctionnalités observées dans le dépôt, et non une spécification théorique plus large. En particulier :
- la session, le catalogue et les emprunts sont sauvegardés dans le `localStorage` du navigateur ;
- le code de connexion détermine le rôle à partir de l'adresse e-mail ; le mot de passe n'est pas validé par un service d'authentification ;
- les notifications sont stockées dans l'application ; l'envoi effectif d'e-mails ou de SMS externes n'est pas implémenté/démontré ;
- les prêts et retours restent des opérations physiques au guichet, enregistrées ensuite par le Gestionnaire.

Ces limites doivent être prises en compte avant tout déploiement institutionnel.

---
Projet : **Gestion-application-de-bibliothèque — BiblioTech USMBA**
