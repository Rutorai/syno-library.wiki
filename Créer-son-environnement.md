# Créer son environnement

La première chose à faire était de créer mon environnement. J'ai donc lu, maintes et maintes fois, la documentation gratieusement mise à disposition par Synology Inc. Et oui plusieurs fois, car j'avais parfois l'impression d'avoir raté un truc, mais en fait je pense que ce truc avait été oublié lors de la rédaction :-(

Vous pouvez trouver cette documentation [ici](https://global.download.synology.com/download/Document/DeveloperGuide/DSM_Developer_Guide_6.0.pdf)
Il s'agit de la version pour DSM 6.0, c'est la dernière disponible sur le site de Synology au moment où j'écris ces quelques lignes (Si vous avez un lien vers une version plus à jour n'hésitez pas à me l'envoyer, un grand merci d'avance).

Je ne travaille que sous Linux. Donc dans la suite de ce wiki, toutes les commandes seront supposées être exécutées sur un système Linux. Vous avez uniquement besoin de votre distrib Linux préférée, du temps et de la patience. Je me suis basé sur l'environnement de base dont l'installation est "expliquée" dans la documentation officielle. J'aurai pu utiliser l'environnement mis en place par la communauté, mais je ne l'ai vu que trop tard.  
 
Ce qu'il faut savoir dans un premier temps c'est qu'il faut avoir les accès "root" ou sudo, bien que cela ne soit pas utile en théorie pour cette application. Malheureusement, en supposant qu'on ait le choix, je n'ai pas encore trouvé, ni cherché d'ailleurs, comment faire sans.

1. Premièrement on doit définir où placer le SDK de synology, personnellement j'ai choisi de le placer dans /opt/toolkit

        mkdir -p /opt/toolkit

2. Bon maintenant il faut le télécharger ce fameux toolkit. Depuis la version 6.0, le repository de ce toolkit a changé (j'utilise un fork dans l'espoir d'ajouter des fonctionnalités) :

        $cd /opt/toolkit
        $git clone https://github.com/Rutorai/pkgscripts-ng
        Cloning into 'pkgscripts-ng'...
        remote: Counting objects: 195, done.
        remote: Total 195 (delta 0), reused 0 (delta 0), pack-reused 195
        Receiving objects: 100% (195/195), 97.93 KiB | 486.00 KiB/s, done.
        Resolving deltas: 100% (113/113), done.

3. A partir de là, on peut créer notre environnement de développement.

Comme je tiens à mes données sur mon p'tit NAS adoré, j'ai préféré faire mes tests sur VirtualBox en installant Xpenology, il faut donc un environnement DSM "6.1" pour une plateforme "bromolow". Je vérifie si cette platefome est bien disponible et tant qu'on y est si mon NAS, le vrai, lui aussi.

Pour connaître la plateforme cible il suffit d'exécuter la commande suivante sur le NAS 

        $uname -a
        Linux ... x86_64 GNU/Linux synology_bromolow_...

Et pour créer notre environnement, en local

        $cd /opt/toolkit
        $./pkgscripts-ng/EnvDeploy -v 6.1 --list
        Available platforms: 6281 alpine alpine4k armada370 armada375 armada38x armadaxp avoton braswell broadwell bromolow cedarview comcerto2k dockerx64 evansport grantley hi3535 kvmx64 monaco qoriq x64 rtd1296 denverton apollolake
        
        $./pkgscripts-ng/EnvDeploy -v 6.1 -p bromolow
        Download... https://sourceforge.net/projects/dsgpl/files/toolkit/DSM6.1/base_env-6.1.txz
        Download destination: /opt/toolkit/toolkit_tarballs/base_env-6.1.txz
        Download... https://sourceforge.net/projects/dsgpl/files/toolkit/DSM6.1/ds.bromolow-6.1.env.txz
        Download destination: /opt/toolkit/toolkit_tarballs/ds.bromolow-6.1.env.txz
        Download... https://sourceforge.net/projects/dsgpl/files/toolkit/DSM6.1/ds.bromolow-6.1.dev.txz
        Download destination: /opt/toolkit/toolkit_tarballs/ds.bromolow-6.1.dev.txz
        tar -xhf /opt/toolkit/toolkit_tarballs/base_env-6.1.txz -C /opt/toolkit/build_env/ds.bromolow-6.1
        tar -xhf /opt/toolkit/toolkit_tarballs/ds.bromolow-6.1.env.txz -C /opt/toolkit/build_env/ds.bromolow-6.1
        tar -xhf /opt/toolkit/toolkit_tarballs/ds.bromolow-6.1.dev.txz -C /opt/toolkit/build_env/ds.bromolow-6.1
        All task finished.

Faut être un peu patient, ça prend du temps ...

Voilà notre environnement est prêt. Il ne reste plus qu'à développer notre application.