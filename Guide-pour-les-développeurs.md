# Guide développeur – Projet_GL02  
Maintenance, organisation du programme et pistes d’évolution à moyen terme

**1. Objectif du projet**

Ce projet permet de gérer l’emploi du temps des salles de travail universitaires à partir de fichiers CRU (.cru). Il fournit une application en ligne de commande permettant de parser un ou plusieurs fichiers .cru, d’interroger les capacités des salles, de calculer des disponibilités, et de générer des exports (HTML, iCalendar).  
Le programme est pensé comme une application interactive : on lance la CLI, on charge des données, puis on exécute des commandes sur l’état courant.

**2. Organisation du programme**

**2.1 Arborescence (vue logique)**  
Les répertoires principaux sont :

- `Parseur/` : contient la CLI interactive (caporalCli.js) et le parseur CRU (CRUParser.js, etc.).
- `fonction/` : contient les fonctionnalités métier : capacité, recherche, disponibilités, classement, exports.

Principe de maintenance : Parseur/ reste centré sur la lecture/validation des fichiers et l’interface CLI ; fonction/ reste centré sur les calculs métier à partir des données parsées.

**2.2 Flux de données (pipeline)**

1) L’utilisateur lance l’application : `node Parseur/caporalCli.js start`  
2) L’utilisateur charge des données : `parseFile <chemin_fichier.cru>` (ou une commande équivalente selon le mode choisi)  
3) Le parseur lit et valide le fichier puis produit une structure de données interne.  
4) Les fonctions métier exploitent cette structure pour répondre aux requêtes (capacité, disponibilités, exports).

L’application repose donc sur un état interne (données chargées). De nombreuses améliorations portent sur la fiabilisation et l’homogénéisation de cet état.

**3. Modules principaux et responsabilités**

**3.1 Parseur/caporalCli.js (CLI / interface)**  
Responsabilités : définition des commandes Caporal, validation et normalisation des arguments, appels aux fonctions métier, affichage des résultats et des erreurs.  
Bonne pratique : garder la CLI la plus fine possible (aucune logique métier complexe). Centraliser la gestion d’erreurs et uniformiser les messages.

**3.2 Parseur/CRUParser.js (parsing / validation)**  
Responsabilités : lecture de la syntaxe CRU, validation de cohérence, construction de la représentation interne (cours, salles, créneaux).  
Bonne pratique : éviter toute dépendance de CRUParser vers les modules métier ; le parseur doit rester testable de manière indépendante.

**3.3 fonction/ (cœur métier)**  
Responsabilités : calculs de capacités, recherche de salles, calcul de disponibilités, détection de recouvrements, génération d’exports (HTML, iCalendar).  
Recommandation : éviter un fichier unique trop volumineux ; découper en sous-modules (capacite.js, disponibilite.js, overlaps.js, exportIcal.js, utils/time.js).

**4. Problèmes identifiés et recommandations (basées sur les issues)**

**4.1 Génération iCalendar : date de début supérieure à la date de fin (Issue #10)**  
Problème : la commande icalendar accepte une date de début postérieure à la date de fin et génère un fichier .ics syntaxiquement correct mais incohérent et inutilisable.  
Reproduction : `icalendar 2026-01-01 2025-01-01 LE03`  
Recommandations :
- Valider les dates avant génération : si startDate > endDate, refuser la commande avec un message explicite.
- Ajouter des tests unitaires sur la validation et des tests d’intégration CLI.
- Afficher un exemple de commande correcte en cas d’erreur.

**4.2 Parse d’un fichier .cru inexistant : crash Node.js (Issue #4)**  
Problème : parseFile sur un chemin inexistant déclenche une erreur (TypeError) et fait planter le programme.  
Reproduction : `parseFile SujetA_data/UV/edt.cru` (fichier absent)  
Recommandations :
- Vérifier l’existence du fichier avant lecture (fs.existsSync / fs.access).
- Gérer les erreurs fs.readFile et retourner un message clair sans stacktrace.
- Ne pas appeler le parseur si la lecture du fichier échoue.

**4.3 Import de fichiers : recouvrements détectés et parsing refusé (Issue #2)**  
Problème : certains fichiers .cru contiennent des recouvrements (overlaps). Le parseur s’arrête et refuse d’ajouter les données, ce qui empêche l’utilisation des fichiers pourtant annoncés comme fonctionnels selon les jeux de données.  
Recommandations :
- Décider de la politique : (a) refuser les recouvrements (strict) ou (b) importer malgré tout avec avertissements (tolérant).
- Si politique tolérante : importer toutes les données et marquer les conflits pour affichage à l’utilisateur.
- Ajouter un mode CLI : --strict-overlaps / --allow-overlaps.
- Améliorer le message d’erreur : inclure le nombre total de conflits et un résumé.

**4.4 iCalendar : absence de --output provoque un freeze (Issue #1)**  
Problème : la commande icalendar peut bloquer le CMD si l’option --output n’est pas fournie, alors que la sortie devrait être optionnelle.  
Recommandations :
- Définir un nom de fichier par défaut (ex. schedule_export.ics) quand --output est absent.
- S’assurer que la commande retourne toujours au prompt (pas de blocage sur une promesse ou un flux).
- Ajouter un test d’intégration : exécuter icalendar sans --output et vérifier la terminaison.

**4.5 Le parseur ne parse pas toutes les données / multi-fichiers (Issue #11)**  
Problème : le parseur lit un seul fichier à la fois ; le besoin exprimé est de parser un ensemble de fichiers .cru (de AB à ST) et fusionner les données.  
Recommandations :
- Ajouter une commande parseDir <dossier> ou parseAll <pattern> pour charger plusieurs fichiers.
- Gérer la fusion des données (déduplication des salles/cours, gestion des conflits).
- Optimiser le pipeline (parsing asynchrone, progression, gestion des erreurs fichier par fichier).

**4.6 Autocomplétion des commandes (proposition d’amélioration mentionnée)**  
Problème : en mode interactif, l’absence d’autocomplétion réduit l’efficacité d’utilisation.  
Recommandations :
- Activer l’autocomplétion via readline (complétion des commandes et éventuellement des IDs salle/UE).
- Documenter la fonctionnalité et ajouter une option pour la désactiver si besoin.

**5. Pistes d’évolution à moyen terme**

Les améliorations ci-dessous priorisent la fiabilité, la cohérence de l’interface et la testabilité.
- Uniformiser les commandes (toutes acceptent -f <fichier> ou toutes utilisent l’état chargé).
- Ajouter des validateurs d’arguments (jour, heure, dates) avec normalisation et messages d’erreur explicites.
- Découper fonction.js en modules, isoler les utilitaires temps/date et la logique de recouvrement.
- Mettre en place une suite de tests (unitaires + intégration CLI) et une CI (npm test).
- Ajouter le parsing multi-fichiers (parseDir/parseAll) et une stratégie de fusion des données.
- Fiabiliser l’export iCalendar (validation, valeurs par défaut, gestion d’erreurs).

**6. Procédures de maintenance et tests**

**6.1 Debug rapide**
- Lancer : `node Parseur/caporalCli.js start`
- Charger : `parseFile Parseur/valideEdt.cru`
- Vérifier : `showData`
- Tester : `capaciteMax S104`

**6.2 Exemple de test d’intégration CLI (piping)**  
`printf "parseFile Parseur/valideEdt.cru\ncapaciteMax S104\nexit\n" | node Parseur/caporalCli.js start`
