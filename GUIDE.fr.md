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

## v0.3 : première configuration, personnages et importation

- Au premier démarrage, choisissez la langue, vérifiez le dossier local, puis créez ou importez une œuvre. Si vous avez déjà des œuvres, vous accédez directement à leur gestion. Le cloud n'est pas connecté ; aucune synchronisation ni connexion externe n'est disponible. Fermez normalement l'application avant de copier le dossier de données entier en sauvegarde manuelle ; ne partagez jamais une base active entre plusieurs ordinateurs.
- L'onglet Personnages se trouve à côté du manuscrit et des notes. Chaque œuvre possède ses propres noms, profils et notes, pour 200 personnages maximum. Sélectionnez une image JPG/PNG/WebP (8 Mo et 12 mégapixels maximum) : seule une miniature JPEG locale (côté le plus long de 512 px, 350 Kio maximum) est conservée. Vous pouvez la remplacer ou la supprimer ; l'image originale n'est pas conservée.
- Dans Œuvres, importez un TXT/Markdown UTF-8 (800 Ko maximum) ou collez du texte. L'original et le texte normalisé sont limités à 200 000 unités de code UTF-16 chacun. Prévisualisez l'intégralité du manuscrit et les chapitres ; conservez les lignes vides ou créez un paragraphe par ligne non vide. Aucun titre n'est inventé. La confirmation crée une nouvelle œuvre ; le texte original, archivé séparément, reste téléchargeable. Annuler avant confirmation n'écrit rien et n'écrase aucune œuvre.
- Cliquez sur le crayon à côté d'un paragraphe de travail pour le modifier sur place ou ajoutez un paragraphe en fin de chapitre. Enregistrez ou annulez explicitement. La version précédente est automatiquement conservée ; les révisions en attente et les conflits empêchent l'écrasement et préservent votre saisie.
- Avec le focus sur les onglets, utilisez les flèches ; Alt+1/2/3 ouvre Manuscrit/Notes/Personnages. En lecture, Space/Shift+Space défile vers le bas/haut sans interférer avec les champs de saisie, l'IME ou les dialogues. L'en-tête affiche l'heure locale de l'appareil sur 24 heures.

## Installation sous Windows

[ZIP d'installation en ligne](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-online.zip) · [ZIP hors connexion x64](https://github.com/yszwf69rmc-blip/writing-room/releases/download/v0.3.0-preview/writing-room-windows-setup-offline-x64.zip)

Décompressez le ZIP puis double-cliquez sur `Install.cmd`. La version hors connexion comprend l'environnement d'exécution officiel ; la version en ligne demande confirmation avant de le télécharger s'il manque. Il s'agit d'un aperçu ZIP, pas d'un EXE/MSI signé ; l'installation native sous Windows reste à valider.
