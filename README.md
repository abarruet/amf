# Entraînement AMF

Ce projet est une application web interactive conçue pour aider les utilisateurs à s'entraîner à la certification AMF (Autorité des Marchés Financiers). L'application permet de réviser les questions, de tester ses connaissances via des examens blancs et de se concentrer sur les questions problématiques (le "Super-Bêtisier").

## Fonctionnalités Principales

- **Mode Apprentissage (Learning Mode) :** Révisez les questions par catégorie avec la possibilité de voir les réponses immédiatement.
- **Mode Examen (Exam Mode) :** Testez vos connaissances dans des conditions d'examen.
- **Super-Bêtisier :** Un mode spécial pour vous entraîner uniquement sur les questions où vous avez fait des erreurs précédemment.
- **Recherche Globale :** Une barre de recherche robuste qui permet de retrouver facilement une question, même si certaines données sont au format numérique ou contiennent des caractères spéciaux.
- **Support des fichiers Excel/CSV (Optionnel) :** La base de questions peut être importée ou modifiée. Les dépendances comme SheetJS (`xlsx`) sont incluses dans le code pour de potentielles manipulations de fichiers ou exports de données.
- **Sauvegarde Locale :** L'application utilise le `localStorage` de votre navigateur pour sauvegarder vos progrès, vos erreurs pour le Super-Bêtisier, ainsi que vos paramètres.

## Technologies Utilisées

- **HTML5 / CSS3 / JavaScript (Vanilla) :** Structure, style et logique de l'application. Aucune bibliothèque front-end complexe n'est utilisée (pas de React/Vue), ce qui garantit la légèreté de l'application.
- **Tailwind CSS :** Chargé via CDN pour le styling rapide et responsive de l'interface utilisateur.
- **FontAwesome :** Chargé via CDN pour les icônes de l'interface.
- **SheetJS (XLSX) & jQuery :** Chargés via CDN pour des fonctionnalités avancées potentielles (manipulation de données).

## Structure du Projet

- `Netlify/index.html` : Le point d'entrée principal de l'application. Contient la structure et l'ensemble des logiques JavaScript embarquées (gestion des modes, du bêtisier, de la recherche).
- `Netlify/questions.js` : La base de données locale des questions de la certification AMF, sous forme d'un tableau d'objets JavaScript.

## Améliorations Récentes

- **Correction de la Recherche :** Résolution d'un bug critique où la recherche échouait lors de l'analyse d'objets contenant des nombres au lieu de chaînes de caractères (ex. `0.3`).
- **Nettoyage et Stabilité :** Suppression des références à des éléments DOM inexistants (comme `setting-mode`) qui provoquaient des erreurs silencieuses et des comportements inattendus.
- **Super-Bêtisier :** Le bouton d'accès rapide aux erreurs (`startErrorQuiz()`) a été réparé et lié correctement à la fonction d'apprentissage des erreurs existante.

## Comment Utiliser l'Application

1. **Lancement :** Ouvrez le fichier `Netlify/index.html` dans n'importe quel navigateur web moderne.
2. **Choix du Mode :** Utilisez les boutons de l'interface pour basculer entre le mode apprentissage ou le mode examen.
3. **Recherche :** Tapez n'importe quel mot-clé dans la barre de recherche en mode apprentissage pour filtrer les questions.
4. **Bêtisier :** Cliquez sur "Super-Bêtisier" pour revoir uniquement les questions échouées.

## Contribuer

Pour contribuer au projet, assurez-vous de :
- Vérifier que toute modification dans le fichier HTML ne crée pas d'erreurs de syntaxe JavaScript dans les balises `<script>`.
- Tester la barre de recherche après toute modification du fichier `questions.js`.
- Ne pas laisser de fichiers de tests ou de dépendances `node_modules` dans le dépôt Git (voir `.gitignore`).