# Front-End évolué

Dans cette troisième version de notre package, nous allons faire évoluer la partie interface graphique pour y ajouter différents composants graphiques.
Les choses se corse un peu : parce que s'il y a une erreur quelque part ben ça ne nous dit pas où, notre magnifique fenêtre ne s'ouvre tout simplement pas ... Quelle déception ;-(
La seule solution pour le moment que j'ai trouvé, ben j'en ai pas je galère à chaque fois (j'utilise cependant jslink pour au moins éviter les erreurs syntaxiques, et elles sont nombreuses)

ExtJs est un framework javascript développé par Sencha. Bien qu'il soit possible d'utiliser les composants graphiques développés par cette société, j'ai pu en utiliser un certains nombres, je ne peux garantir qu'ils soient tous exploitables. Il est donc préférable d'utiliser les composants spécifiques à Synology, cela est d'autant plus vrai en ce qui concerne la charte graphique.

Là, le premier problème se pose: il n'y a pas, ou je ne sais pas où, d'API !!!
Donc la première chose à faire est de trouver ces informations. J'ai donc dans un premier temps récupéré tous les fichiers ".js" de mon NAS. Etant donné qu'ils sont minifiés, la lecture, pour le pauvre petit être humain que je suis, n'en est pas aisée. J'ai donc ensuite utilisé js-beautify pour les mettre en forme. La lecture qui s'en suivit fut d'un plaisir innavouable:-).

Après ... ben travail de fourmi ... dès que j'ai besoin d'un composant j'effecture une recherche dans tous ces fichiers. Pour me facilité la vie sur le long terme, j'essaie (pour le moment c'est pas glorieux) de rajouter les annotations qui vont bien pour utiliser JsDuck.

Voilà, maintenant que vous connaissez le cheminement suivi, nous allons pouvoir faire évoluer notre interface. L'objectif est celui-ci:

![app-screen-shot](https://github.com/Rutorai/syno-library/blob/master/wiki/images/target-app.png)

Il va nous falloir deux fichiers JSON pour alimenter nos tableaux :

    $mkdir /opt/toolkit/source/syno-library/package/ui/data/
    $cd /opt/toolkit/source/syno-library/package/ui/data/
    $cat << __EOF__ > magazines.json
    {
        "result": [{
            "identifier": 0,
            "title": "Magasine n°1",
            "description": "Magasine n°1"
        }, {
            "identifier": 1,
            "title": "Magasine n°2",
            "description": "Magasine n°2"
        }, {
            "identifier": 2,
            "title": "Magasine n°3",
            "description": "Magasine n°3"
        }, {
            "identifier": 3,
            "title": "Magasine n°4",
            "description": "Magasine n°4"
        }, {
            "identifier": 4,
            "title": "Magasine n°5",
            "description": "Magasine n°5"
        }],
        "success": true,
        "total": 5
    }
    __EOF__
    
    $cat << __EOF__ > recipes.json
    {
        "result": [{
            "identifier": 0,
            "title": "Recette n°1",
            "description": "Recette n°1"
        }, {
            "identifier": 1,
            "title": "Recette n°2",
            "description": "Recette n°2"
        }, {
            "identifier": 2,
            "title": "Recette n°3",
            "description": "Recette n°3"
        }, {
            "identifier": 3,
            "title": "Recette n°4",
            "description": "Recette n°4"
        }, {
            "identifier": 4,
            "title": "Recette n°5",
            "description": "Recette n°5"
        }],
        "success": true,
        "total": 5
    }
    __EOF__

Nous avons également besoin d'ajouter quelques traductions:

    $cd /opt/toolkit/source/syno-library/package/ui/texts
    
    $echo "magazine=Magazine" >> ./enu/strings
    $echo "recipe=Recipe" >> ./enu/strings
    $echo "search=Search" >> ./enu/strings
    $echo "identifier=Identifier" >> ./enu/strings
    $echo "title=Title" >> ./enu/strings
    $echo "description=Description" >> ./enu/strings
    
    $echo "magazine=Magasine" >> ./fre/strings
    $echo "recipe=Recette" >> ./fre/strings
    $echo "search=Chercher" >> ./fre/strings
    $echo "identifier=Identifiant" >> ./fre/strings
    $echo "title=Titre" >> ./fre/strings
    $echo "description=Description" >> ./fre/strings
    
Pour bien faire, il faudrait enlever la clé ***"hw"*** précédemment utilisé pour le libellé "Hello World" mais cela n'est pas dérrangeant en soi. 
    
Précédemment j'avais expliqué que pour avoir le libellé traduit il fallait utiliser la fonction "_TT", or vous l'aurez peut être remaqué, mais dans le fichier syno-library.js parfois j'utilise la fonction "_T" qui a une signature différente. En effet pour utiliser les fichiers de traductions présent dans DSM cette méthode est à privilégier.

Finalement, nous devons modifier le "syno-library.js" qui contient la définition de l'écran:

    // Namespace definition
    Ext.ns("SYNOCOMMUNITY.sl");

    // Application definition
    Ext.define("SYNOCOMMUNITY.sl.AppInstance", {
        extend : "SYNO.SDS.AppInstance",
        appWindowName : "SYNOCOMMUNITY.sl.AppWindow",
        constructor : function() {
            this.callParent(arguments)
        }
    });

    // Window definition
    Ext.define("SYNOCOMMUNITY.sl.AppWindow", {
        extend : "SYNO.SDS.AppWindow",
        
        // Nombre de lignes maximum dans les tableaux (pour la pagination)
        maxItem: 20,
        
        // Liste des onglets
        tabs: null,
        
        // Tableau contenant les recettes
        recipes: null,
        
        //Tableau contenant les magasines
        magazines: null,
        
        constructor : function(config) {
            var me = this;
                
            me.recipes = me.createGrid("recipes");
            me.magazines = me.createGrid("magazines");
            
            me.tabs = (function () {
                var allTabs = [];

                // Liste des magazines
                allTabs.push({
                    title: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "magazine"),
                    layout: "fit",
                    items: me.magazines
                });
                
                // Liste des recettes
                allTabs.push({
                    title: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "recipe"),
                    layout: "fit",
                    items: me.recipes
                });

                return allTabs;
            }).call(me);
            
            config = Ext.apply({
                resizable : true,
                maximizable : true,
                minimizable : true,
                width : 700,
                height : 350,
                layout: "fit",
                items : [ {
                    xtype: "syno_tabpanel",
                    activeTab: 0,
                    plain: true,
                    items: me.tabs,
                    deferredRender: true
                } ],
                buttons: [{
                    xtype: "syno_button",
                    text: _T("common", "close"),
                    scope: me,
                    handler: function () {
                        me.close();
                    }
                }]
            }, config);

            this.callParent([ config ]);
        },
        
        createFilter: function (gridStore) {
            var me = this;

            var searchField = new SYNO.ux.TextFilter({
                emptyText: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "search"),
                store: gridStore,
                pageSize: me.maxItem,
                width: 300
            });

            var toolbar = new SYNO.ux.Toolbar({
                items: [ searchField ]
            });

            return toolbar;
        },
        
        createPaging: function (gridStore) {
            var me = this;

            var toolbar = new SYNO.ux.PagingToolbar({
                store: gridStore,
                displayInfo: true,
                pageSize: me.maxItem,
                refreshText: _T("log", "log_reload")
            });

            return toolbar;
        },
        
        createGrid: function(dataSrc) {
            var me = this;
            var localUrl = this.jsConfig.jsBaseURL + "/data/" + dataSrc + '.json';

            // Définition du store pour récupérer l'ensemble des éléments
            var gridStore = new SYNO.API.JsonStore({
                autoDestroy: true,
                url : this.jsConfig.jsBaseURL + "/data/" + dataSrc + '.json',
                restful: true,
                root: 'result',
                idProperty: 'identifier',
                fields: [{
                    name: 'identifier',
                    type: 'int'
                }, {
                    name: 'title',
                    type: 'string'
                }, {
                    name: 'description',
                    type: 'int'
                }]
            });

            var paging = me.createPaging(gridStore);

            var c = {
                store: gridStore,
                colModel: new Ext.grid.ColumnModel({
                    defaults: {
                        sortable: true,
                        menuDisabled: true,
                        width: 100,
                        height: 20
                    },
                    columns: [{
                        header: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "identifier"),
                        width: 75,
                        dataIndex: "identifier"
                    }, {
                        header: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "title"),
                        width: 100,
                        dataIndex: "title"
                    }, {
                        header: _TT("SYNOCOMMUNITY.sl.AppInstance", "body", "description"),
                        width: 75,
                        dataIndex: "description"
                    }]
                }),
                viewConfig: {
                    forceFit: true,
                    onLoad: Ext.emptyFn,
                    listeners: {
                        beforerefresh: function (f) {
                            f.scrollTop = f.scroller.dom.scrollTop;
                        },
                        refresh: function (f) {
                            f.scroller.dom.scrollTop = f.scrollTop;
                        }
                    }
                },
                columnLines: true,
                frame: false,
                tbar: me.createFilter(gridStore),
                bbar: paging,
                cls: "resource-monitor-performance",
                refresh: paging.doRefresh.createDelegate(paging),
                listeners: {
                    scope: me,
                    render: function (grid) {
                        grid.getStore().load({
                            params: {
                                offset: 0,
                                limit: me.maxItem
                            }
                        });
                    }
                }
            };

            return new SYNO.ux.GridPanel(c);
        }
    });
