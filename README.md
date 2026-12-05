# Gestion de stock et de clientèle

Application web réalisée à l’INPT pour gérer les clients et l’inventaire d’un commerce. Express traite les requêtes, MongoDB conserve les données et EJS affiche les pages.

## Getting started

Installer Node.js, npm et MongoDB, puis démarrer MongoDB en local sur le port 27017. Le dépôt fournit le fichier de verrouillage npm. La première commande Node ci-dessous en extrait le manifeste pour cette copie locale.

```sh
git clone https://github.com/Mount1ssir/Project-weeb.git
cd Project-weeb
node -e "const fs=require('node:fs');const p=require('./package-lock.json').packages[''];fs.writeFileSync('package.json',JSON.stringify(p,null,2),{flag:'wx'})"
npm ci
node app.js
```

Ouvrir http://localhost:3001/. L’application utilise la base `MydataBase`.

[Consulter le rapport technique](Web%20Project%20Report.pdf.pdf)
