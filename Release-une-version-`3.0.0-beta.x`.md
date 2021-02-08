Voici la procédure pour déployer une version `beta` de Kitten : 

- Se rendre sur la branche `v3-dev` : `git checkout v3-dev`
- Vérifier que votre branche est à jour : `git pull`
- Faire un merge avec `master` : `git merge master`
- Gérer les éventuels conflits
- Mettre à jour la version de la beta dans les fichiers suivant : `package.json`, `package-lock.json` et `CHANGELOG.md`
- Lancer `bin/release 3.0.0-beta.x` (`x` étant la version ajoutée dans la tâche précédente)
- Ouvrir la PR sur GitHub en choisissant `v3-dev` comme branche de référence (/!\ important pour ne pas merge dans `master`)
- Une fois la PR validée, faire un `squash & merge` (un petit coup d'oeil à la branche de référence)
- Se rendre sur la branche `v3-dev` en lancant `git checkout v3-dev`
- Récupérer la dernière version avec `git pull`
- Lancer `bin/publish`