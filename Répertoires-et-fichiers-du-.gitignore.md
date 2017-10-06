Vous pouvez trouvez la listes des fichiers/dossiers non présent sur le git ici: https://github.com/fabrice126/wasabi_project/blob/master/.gitignore  :
1. `mongo/backup_mongo/*` : contient les dumps de la base de données wasabi
2. `mongo/deezer/*` : fichier csv contenant le matching de nos musiques avec les musiques de Deezer (fichier généré par Deezer)
3. `mongo/animux/*` : arborescence contenant les informations permettant d'aligner l'audio avec les lyrics
4. `mongo/discogs/*` : fichiers XML contenant la base de données Discogs. A télécharger ici : http://data.discogs.com/ 
5. `public/my_components/MT5/multitrack/*` : environ 70 go de pistes audio démixées
6. `public/download/*` : environ 70 go de pistes audio démixées en .zip
7. `public/AmpSim3/*` : application AmpSim3 de Michel Buffa
8. `public/AmpSimFA/*` : application AmpSimFa de Michel Buffa
9. `node_modules/*` : contient les modules Node-JS. Vous devez lancer la commande `npm install` dans le dossier wasabi pour récupérer les modules du projet (dépendances du fichier package.json)
10. `cert_https/*` : contient les certificats HTTPS de l'application
11. `routes/conf/login.json` : contient le login/password permettant d'accéder à certaines APIs
12. `routes/conf/confJwt.json` : contient la clé permettant de hasher le token JWT