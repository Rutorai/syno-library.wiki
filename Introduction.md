# Introduction

Un peu plus sérieusement je vais détailler ici les étapes que j'ai suivies pour réaliser cette application.

Il s'agit donc dans cet exemple d'une application permettant de retrouver des articles dans une bases de données.
Le front est en ExtJS 3.4 (Synology of course): une fenêtre avec plusieurs onglets, des tableaux et des filtres, j'utilise la base de données PostgreSQL et le serveur web de synology. 

Je vous l'accorde ça pourrait être plus impressionnant, mais pour commencer c'était déjà pas mal. Et vu le temps qu'il m'a fallu pour trouver bon nombre d'information, il m'en manque toujours d'ailleurs, et ben j'en suis quand même fier.

Je suis preneur de tout commentaire utile et constructif.

Je vais essayer de détailler chaque étape des différentes versions.
Chaque version présentera un certain nombre d'évoluton par rapport à la précédente.

J'ai créé un script "create.sh" qui permet de créer, à partir d'asbolument rien, un package de base pouvant être déployé ... mais qui ne fait rien bien sûr. Ce script se trouve dans le projet git syno-library.

J'ai passé un certain nombre de semaines pour comprendre comment créer cette première application (les informations se font tout de même rares), donc j'espère que ce qui suit vous aidera. Tout n'est pas parfait, et je ne prétends pas y arriver, mais je ferai de mon mieux.

La license est une license GLP3 standard (disponible dans le code source).