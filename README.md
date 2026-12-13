# Cap marathon

Application web de préparation au marathon, en français, dans un seul fichier (`index.html`) : plan d'entraînement progressif, suivi du poids, du sommeil, de l'énergie et des douleurs, calendrier avec export vers l'agenda, allures, nutrition de course et bilans.

## Voir l'application

- **En ligne** : si GitHub Pages est activé, l'appli est à l'adresse https://hipzbin2-source.github.io/cap-marathon/.
- **Sur ton ordinateur** : télécharge `index.html` et ouvre-le dans ton navigateur (double-clic). Aucune installation n'est nécessaire.
- **Sur ton téléphone** : ouvre le lien en ligne, puis « Sur l'écran d'accueil » (Safari sur iPhone) ou « Ajouter à l'écran d'accueil » (Chrome sur Android).

## Où sont mes données ?

Tout ce que tu saisis est enregistré **dans ton navigateur** (localStorage), sur l'appareil que tu utilises. Rien n'est envoyé dans ce dépôt GitHub.

- Si tu changes de téléphone ou de navigateur, tes données ne suivent pas toutes seules : va dans **Outils → Réglages et sauvegarde → Exporter**, copie le texte, puis colle-le sur l'autre appareil et touche **Importer**.
- Vider les données du navigateur efface ton suivi. Une copie de secours est faite chaque semaine, dans ce même navigateur.

## Ce qui ne marche que dans Claude

L'appli a été créée comme artifact Claude. Quand elle est ouverte en dehors de Claude (GitHub Pages ou fichier local), ces fonctions affichent « L'analyse n'est pas disponible ici » :

- l'analyse des repas par message ou photo ;
- le bilan de la semaine et le rapport du mois rédigés par Claude ;
- l'enregistrement et l'analyse des photos d'évolution ;
- la synchronisation automatique avec ton compte Claude.

Tout le reste fonctionne normalement : plan, séances, suivi, santé, calendrier, export `.ics`, allures, nutrition, chaussures, journal de douleur, sauvegarde.

## Modifier l'application

Tout le code est dans `index.html` (HTML, CSS et JavaScript, sans dépendance ni étape de construction). Modifie le fichier, enregistre, puis recharge la page. Si GitHub Pages est activé, chaque modification poussée sur la branche `main` est en ligne au bout d'une minute environ.

> Ce plan ne remplace pas l'avis d'un médecin ou d'un kiné.
