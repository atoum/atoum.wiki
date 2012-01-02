L'archive [PHAR](http://www.php.net/phar) de *atoum* ne simplifie pas uniquement l'utilisation de *atoum* au niveau du code PHP.  
Elle permet en effet de mettre à jour *atoum* rapidement et facilement sans prendre le moindre risque.  
Seul bémol, pour profiter de cette fonctionnalité, il est nécessaire d'utiliser la [dernière version](http://downloads.atoum.org/nightly/mageekguy.atoum.phar) de l'archive.  
Une fois en possession de la dernière version de l'archive, il suffit, pour mettre à jour *atoum*, de lancer la commande suivante en ligne de commande :
```
# php -d phar.readonly=0 mageekguy.atoum.phar --update
```

Si une version plus récente existe, elle sera alors téléchargée automatiquement et installée au sein de l'archive, sans que la moindre intervention ne soit nécessaire de la part de l'utilisateur :
```

# php -d phar.readonly=0 mageekguy.atoum.phar --update
Checking if a new version is available... Done !
Update to version 'nightly-941-201201011548'... Done !
Enable version 'nightly-941-201201011548'... Done !
Atoum was updated to version 'nightly-941-201201011548' successfully !
```

Attention, la mise à jour de l'archive demande qu'il soit possible de modifier les archives PHAR au niveau de la configuration de PHP, ce qui n'est pas le cas par défaut dans le fichier `php.ini`, d'où l'utilisation de la directive `-d phar.readonly=0`.  
S'il n'y a pas de version plus récente disponible, *atoum* s'arrêtera immédiatement :
```
# php -d phar.readonly=0 mageekguy.atoum.phar --update
Checking if a new version is available... Done !
There is no new version available !
```

Il n'y a aucune autre manipulation à faire pour profiter de la nouvelle version.  
Les plus avertis auront remarqué que *atoum* ne demande aucune confirmation de la part de l'utilisateur pour réaliser la mise à jour.  
La raison en est simple : il est très facile de revenir à la version précédente car *atoum* conserve la ou les précédentes versions, jusqu'à ce que l'utilisateur en demande explicitement la suppression.  
Pour revenir à l'une des versions précédentes, il est nécessaire de connaître les versions actuellement présentes au sein de l'archive.  
Pour cela, il faut faire appel à l'argument `--list-available-versions`, ou `-lav` en version abrégée :
```
# php mageekguy.atoum.phar -lav
  DEVELOPMENT
* nightly-941-201201011548
```

La liste des versions présentes dans l'archive est alors affichée, la version actuellement active étant précédée de `*`.  
Pour activer une autre version, il suffit d'utiliser l'argument `--enable-version`, ou `-ev` en version abrégé, suivi du nom de la version à utiliser :
```
# php -d phar.readonly=0 mageekguy.atoum.phar -ev DEVELOPMENT
```

De manière transparente pour l'utilisateur, *atoum* activera alors la version demandée.  
Attention, comme l'activation d'une version demande une modification au niveau de la structure de l'archive et la directive `-d phar.readonly=0` doit donc être utilisée si la modification des archives n'est pas autorisée au niveau du fichier `php.ini`, ce qui est le cas par défaut.  
Au cours du temps, l'archive peut donc contenir plusieurs versions différentes de *atoum* qui ne sont plus utilisée, et leur suppression n'est donc pas un problème.  
Pour cela, il suffit d'utiliser l'argument `--delete-version`, ou `-dv` dans sa version abrégée, suivi du nom de la version à supprimer :
```
# php -d phar.readonly=0 mageekguy.atoum.phar -dv nightly-941-201201011548
```

La version est alors supprimée de manière transparente pour l'utilisateur.
Attention, il n'est évidemment pas possible de supprimer la version active.