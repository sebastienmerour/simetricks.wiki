# Bienvenue sur la documentation technique de Simetricks !

## Instructions JQuery
### Fichier tab.js
Ce fichier permet d'ouvrir directement le bon onglet "Identifiant" lorsqu'on souhaite le modifier, dans la rubrique "Mon compte".
 >> A noter : l'indication $(window) a été remplacée par $("div.tabedit")
Ceci est fait pour éviter qu'un scroll se fasse automatiquement sur l'ensemble du site 
lors de la présence d'un #

### Admin - Page Création d'une Extended Card
Fonction JQuery permettant d'ajouter dynamiquement des champs "Nouveau Lien"
lors de la création d'une Extended Card

### Footer de la page Admin
-L'instruction $('#uploadimage').on('change',function() a pour objectif
de renommer le terme "Choose a file" par une phrase en français.

-Le paramètre data-toggle="tooltip" permet d'afficher une Toolip dans la page "Liens"

### Footer de la page Front
-L'instruction $('#uploadimage').on('change',function() a pour objectif
de renommer le terme "Choose a file" par une phrase en français.