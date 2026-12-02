# Studio Déco 3D — ajouts décoration

Le fichier HTML fourni remplace `index.html` dans le dépôt Studio Déco 3D.

## Ajouts
- Objets 3D prédéfinis : miroirs (plusieurs styles), plante, lampe, canapé, bibliothèque, console et tapis.
- Ajout de tableaux et d’images importées dans la scène.
- Placement par glisser-déposer ou réglages X/Y/Z, rotation et taille.
- Réglage de couleur, suppression, sauvegarde locale et synchronisation de la pièce.
- Import de modèles `.glb` réellement volumétriques et export avec la scène.
- Import d’un dossier d’images avec découpe automatique des sujets sur fond clair.

## Limite de conversion
Les photos sont transformées en panneaux illustrés en relief; le code ne reconstruit pas leur géométrie complète. Pour cela, il faut convertir chaque sujet avec un service image-vers-3D, puis importer ses fichiers `.glb`. Le découpage automatique ne fonctionne que sur les fonds clairs et peut fusionner des objets qui se touchent.

Les images restent sur le navigateur de l’utilisateur jusqu’à ce qu’un objet soit ajouté. Les objets ajoutés sont inclus dans la synchronisation de la pièce.

La création de branche GitHub a été refusée par l’intégration (`403 Resource not accessible by integration`). Le dépôt et la version publiée n’ont pas été modifiés. Le code n’a pas été exécuté dans un navigateur ni vérifié par des tests.