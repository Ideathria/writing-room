# Writing Room — Guide d'utilisation

Writing Room est né du processus de révision réel d'une autrice de fiction longue. Il réunit le récit, les notes de recherche, les propositions de révision et l'historique des versions, tout en laissant à l'auteur ou à l'autrice la décision finale.

## Premiers pas

Installez Node.js 22.13 ou une version ultérieure, extrayez l'archive du code source, exécutez `npm start` dans son dossier et ouvrez `http://127.0.0.1:8787`. Créez une œuvre.

## Travailler avec un assistant (exemple fictif)

1. Sélectionnez une œuvre. Accédez à sa dernière mise à jour et lisez le chapitre révisé dans son contexte.
2. Dites ou écrivez à votre assistant IA de confiance : « Chapitre 3, paragraphe 12 : le capitaine ne connaît l'enfant que depuis un jour. Rendez sa réaction plus retenue. »
3. L'assistant propose précisément cette modification. Une intégration locale de révision de confiance, configurée séparément, peut soumettre une proposition en attente de validation ; sinon, copiez manuellement la suggestion et utilisez les notes pour en assurer le suivi.
4. Lisez le texte le plus récent à son emplacement d'origine. Dépliez l'ancien texte pour le comparer si nécessaire et annotez ce qui pose encore problème. Validez chaque paragraphe proposé à l'aide de la coche ; laissez les autres en attente.
5. Attendez la fin de l'enregistrement. À votre retour, accédez à la dernière mise à jour ou changez d'œuvre. Les brouillons, les notes et les versions restent indépendants.

La version publique n'inclut ni Dot, ni IA intégrée, ni reconnaissance vocale, ni synchronisation entre appareils. La base de données par défaut est locale, à l'emplacement `data/writing-room.sqlite`. Arrêtez l'application avant de sauvegarder l'intégralité du dossier `data`. N'exposez jamais la base de données. Envoyez vos questions et vos signalements d'erreur via [Issues](https://github.com/yszwf69rmc-blip/writing-room/issues), sans information privée.

## Thèmes d’apparence

Sept thèmes sont disponibles (le dernier est celui par défaut) :

- Rétro japonais
- Violet et jaune
- Invention à contre-jour
- Noir, blanc et gris
- Noir et gris de minuit
- Macaron
- **Cour du vent**

Le thème sélectionné est conservé s’il reste disponible. Les thèmes retirés sont remplacés par Cour du vent. Les manuscrits, notes, versions et autres préférences restent inchangés.

## Largeur de lecture sur ordinateur

L’espace de travail s’agrandit avec la fenêtre. La barre de lecture propose Large (par défaut) ou Confortable ; la préférence est enregistrée par œuvre. L’interface mobile ne change pas.
