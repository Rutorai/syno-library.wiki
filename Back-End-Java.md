# Java Back-End

Dans cette dernière partie, je parlerai de la connexion de notre Application à un back-end un peu plus dynamique qu'un fichier JSON.
Nous pourrons alors vérifier que la pagination fonctionne correctement, que le filtre fonctionne également, etc.

Pour commencer établissons ce que nous voulons:

1. Un gestionnaire de base de données. Personnellement je préfère PostgreSQL. Comme cette base de données est installée par défaut sur un Synology (en tout cas de ce que j'ai pu en vérifier), nous allons l'utiliser.
1. Un user/password et une base de donnée.
1. Java bien sûr
1. Tomcat7, en effet le back-end sera simplement déployé sur tomcat
1. Et pour finir le plus important, ben notre back-end. Il sera en Java avec Hibernate, Spring, Maven, etc. Je ne le détail pas, il s'agit d'un rapide back-end. Si vous préférez vous pouvez développer votre propre back-end dans un autre langage.

Normalement PostgreSQL est installé et démarré par défaut. Mais si tel n'était pas le cas ? Ben ça serait la fin du monde !!!
Donc pour éviter cela, nous allons vérifier que les différents packages et services requis sont bien pinstallés et démarrés.

Pour cela nous devons modifier le fichier INFO.sh pour ajouter les lignes suivantes:

    install_dep_services="apache-web pgsql Tomcat7"
    install_dep_packages="Tomcat7"
    start_dep_services="apache-web pgsql"
    
Le service "apache-web" a été ajouté pour être plus propre, mais s'il nétait pas démarré ben nous n'aurions jamais pu démarrer le Front-End dans l'étape précédante.

Premièrement nous avons besoin d'une base de données, il nous faut donc la créer. Nous utiliserons donc les informations suivantes:

    login: sl_owner
    password: change_me
    db name: sl_db

Nous devons également définir les tables à créer. Pour faire simple il s'agit de deux tables identiques avec trois colonnes: l'identifiant, un titre et une description

    $mkdir /opt/toolkit/source/syno-library/package/sql/
    $cd /opt/toolkit/source/syno-library/package/sql/
    
    $cat << __EOF__ > ./create.sql
    CREATE TABLE IF NOT EXISTS t_recipe (
        "identifier"    BIGINT			PRIMARY KEY,
        "title"	    CHARACTER VARYING(128)	NOT NULL,
        "description"   CHARACTER VARYING(512)
    );
    
    CREATE TABLE IF NOT EXISTS t_magazine (
        "identifier"    BIGINT			PRIMARY KEY,
        "title"	    CHARACTER VARYING(255)	NOT NULL,
        "description"   CHARACTER VARYING(512)
    );
    __EOF__
    
    
Nous allons aussi insérer un certains nombre de données. Pour faire simple nous créons un script qui génèrera plusieurs lignes à insérer:

    $cd /opt/toolkit/source/syno-library/package/sql/
    $cat << __EOF__ > ./generate-data.sh
    #!/bin/bash
    
    # Ajout de 50 recettes
    for i in {1..50};
    do
        echo "insert into t_recipe values ($$i, \"Recette n$$i\", \"Description de cette merveilleuse recette n$$i\");" >> insert.sql
    done
    
    # Ajout de 15 magazines
    for i in {1..15};
    do
        echo "insert into t_magazine values ($$i, \"Magasine n$$i\", \"Description de ce merveilleux magasine n$$i\");" >> insert.sql
    done
    __EOF__
    
Ce fichier doit être exécutable et sera lancé lors de la génération du package (comme pour INFO.sh)

    $chmod +x ./generate-data.sh
    
