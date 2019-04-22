# Back-End Python

Dans cette dernière partie, je parlerai de la connexion de notre Application à un back-end un peu plus dynamique qu'un fichier JSON.
Nous pourrons alors vérifier que la pagination fonctionne correctement, que le filtre fonctionne également, etc.

Pour commencer, établissons ce que nous voulons:

1. Un gestionnaire de base de données. Personnellement je préfère PostgreSQL. Comme cette base de données est installée par défaut sur un Synology (en tout cas de ce que j'ai pu en vérifier), nous allons l'utiliser ;
1. Une base de donnée, peut-être un user (pas besoin de password) ;
1. Python (j'aimerai faire une API comme on en trouve pour les packages officiel, je devrais avoir quelques chose de similaire) ;
1. Un serveur Web, supportant l'interface CGI ;
1. Et pour finir, le plus important, ben notre back-end. Il sera en python. Je ne le détaillerai pas, il s'agit d'un rapide back-end et je profite de cette mise à jour de mon projet pour découvrir un peu python. Si vous préférez vous pouvez développer votre propre back-end dans un autre langage.

Normalement PostgreSQL est installé et démarré par défaut. Mais si tel n'était pas le cas ? Ben ça serait la fin du monde !!!
Donc pour éviter cela, nous allons vérifier que les différents packages et services requis sont bien pré-installés et démarrés.

Pour cela nous devons modifier le fichier INFO.sh pour ajouter les lignes suivantes:

    install_dep_services="nginx pgsql"
    install_dep_packages="PythonModule"
    start_dep_services="nginx pgsql"
    
Le service "nginx" a été ajouté pour être plus propre, mais s'il n'était pas démarré ben nous n'aurions jamais pu démarrer le Front-End dans l'étape précédente.

Premièrement, nous allons déclarer notre "webapi" pour que celle-ci soit déployée et accessible.
Pour cela on doit créer le fichier "resource", dans le même répertoire "conf", comme ci-dessous :

    mkdir -p /opt/toolkit/source/syno-library/conf
    cd /opt/toolkit/source/syno-library
    
    cat << __EOF__ > ./conf/resource
    {
        "webapi-desc": {
            "apis": [{
                "type": "cgi",
                "lib": ["webapi/SynoLibrary.api"],
                "api-dir": "webapi",
                "link-name": "syno-library"
            }]
        }
    }
    __EOF__

Grâce à cette configuration, l'API développée sera accessible à partir de l'url "host:port/webapi/syno-library/syno-library.cgi?list=xxx" (Alors ça ne correspond pas vraiment au formalisme Synology mais bon on s'en rapproche et je ne désespère pas encore de trouver comment ils font. Dans tous les cas je vais peaufiner).
Le fichier définissant l'API est le suivant :

    {
        "SYNOCOMMUNITY.sl.SynoLibraryAPI": {
            "path": "syno-library/syno-library.cgi",
            "minVersion": 1,
            "maxVersion": 1
        }
    }

On y définit une "API". Ca ressemble globalement à ce qui est fait. Ensuite nous devrons créer le corps de cette API (syno-library.cgi), mais ça ne sera pas détaillé ici.

Ensuite nous aurons besoin d'une base de données, il nous faut donc la créer. Pour s'y connecter nous aurons aussi besoin d'un utilisateur. Initialement j'avais utilisé des connections à la base de données de type TCP/IP. Malheureusement, à chaque update de DSM, le fichier est écrasé et c'est lassant de devoir refaire les modifications manuellement. Tout d'abord pour créer un nouvel utilisateur, et le groupe correspondant, on doit créer le fichier "privilege" dans le répertoire "conf" comme ci-dessous :

    cd /opt/toolkit/source/syno-library
    
    cat << __EOF__ > ./conf/privilege
    {
        "username": "synolibrary",
        "groupname": "synolibrary",
        "ctrl-script":[{ 
            "action": "postinst", 
            "run-as": "root"    
        }, { 
            "action": "postuninst", 
            "run-as": "root" 
        }]
    }
    __EOF__

Ensuite nous pouvons créer la base de données. Pour cela on doit enrichir le fichier "resource", dans le même répertoire que précédemment, comme ci-dessous :

    cd /opt/toolkit/source/syno-library
    
    cat << __EOF__ > ./conf/resource
    {
        "webapi-desc": {
            "apis": [{
                "type": "cgi",
                "lib": ["webapi/SynoLibrary.api"],
                "api-dir": "webapi",
                "link-name": "syno-library"
            }]
        },
        "pgsql-db": {
            "create-user": true,
            "create-database": [{
                "db-name": "synolibrary",
                "db-owner": "synolibrary",
                "db-encoding": "UTF8",
                "db-collision": "skip",
                "db-enable-lang-c": true
            }],
            "drop-db-uninst": true,
            "drop-user-uninst": true
        }
    }
    __EOF__

Il s'agit là de prérequis pour pouvoir ensuite créer les tables, etc. utilisées par l'application.

Nous devons également définir les tables à créer. Pour faire simple il s'agit de deux tables identiques avec trois colonnes: l'identifiant, un titre et une description.

    mkdir -p /opt/toolkit/source/syno-library/package/scripts/sql/
    cd /opt/toolkit/source/syno-library/package/scripts/sql/
    
    cat << __EOF__ > ./create.sql
    BEGIN ;
    
    CREATE TABLE IF NOT EXISTS t_recipe (
        "identifier"    BIGINT			PRIMARY KEY,
        "title"	    CHARACTER VARYING(128)	NOT NULL,
        "description"   CHARACTER VARYING(512)
    );
    
    CREATE TABLE IF NOT EXISTS t_magazine (
        "identifier"    BIGINT			PRIMARY KEY,
        "title"	    CHARACTER VARYING(128)	NOT NULL,
        "description"   CHARACTER VARYING(512)
    );
    
    COMMIT ;
    __EOF__
    
Pour bien faire, nous allons aussi insérer un certain nombre de données. Pour faire simple nous créons de nouveau un script qui génèrera plusieurs lignes de code SQL permettant d'insérer des données :

    cd /opt/toolkit/source/syno-library/package/scripts/sql/
    
    cat << __EOF__ > ./generate-data.sh
    #!/bin/bash
    
    echo "" > ./insert.sql
    
    # Ajout de 50 recettes
    for i in {1..50}
    do
        echo "insert into t_recipe values (\$i, 'Recette n\$i', 'Description de cette merveilleuse recette n\$i');" >> ./insert.sql
    done
    
    # Ajout de 15 magazines
    for i in {1..15}
    do
        echo "insert into t_magazine values (\$i, 'Magasine n\$i', 'Description de ce merveilleux magasine n\$i');" >> ./insert.sql
    done
    __EOF__
    
Ce fichier doit être exécutable et sera lancé avant la génération du package.

    cd /opt/toolkit/source/syno-library/package/scripts/sql/
    
    chmod +x ./generate-data.sh
    
Maintenant que nous avons toutes ces données, nous pouvons mettre à jour le script shell "postinst". La DB étant déjà créée, ce script créera uniquement les tables et insèrera les quelques données de tests.

    cd /opt/toolkit/source/syno-library/scripts/
    
    cat << __EOF__ > postinst
    #!/bin/sh
    
    DB_USER="synolibrary"
    DB_NAME="synolibrary"
    
    PSQL_BIN="/usr/bin/psql"
    
    $PSQL_BIN -U $DB_USER -f $SYNOPKG_PKGDEST/scripts/sql/create.sql $DB_NAME
    $PSQL_BIN -U $DB_USER -f $SYNOPKG_PKGDEST/scripts/sql/insert.sql $DB_NAME
    
    exit 0
    __EOF__

A contrario, lorsque l'application sera désinstallée il faudrait bien évidemment faire le ménage et supprimer cette base de données. Heureusement cela se fait automatiquement grâce à la configuration définie dans le ficier "resource".

Précedemment nous utilisions de simples fichiers JSON. Désormais nous allons utiliser les "webservices" exposés par le backend Python. Nous devons donc adapter les "Store" ExtJs qui alimentent les tableaux de notre Front-End.

Voilà, tout y est normalement. Il ne reste plus qu'à générer notre package Synology.

    cd /opt/toolkit
    
    ./pkgscripts-ng/PkgCreate.py -x0 -S -c syno-library


