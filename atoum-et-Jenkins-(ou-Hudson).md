Il est très simple d'intégrer les résultats de tests *atoum* à [Jenkins](http://jenkins-ci.org/) (ou [Hudson](http://hudson-ci.org/)) en tant que résultats xUnit.


## Étape 1 : Ajout d'un rapport de type xUnit dans la configuration *atoum*

Si le fichier de configuration n'existe pas encore, prenez celui se trouvant dans `atoum/ressources/configurations/runner` et se nommant `cli.php.dist` (il vous faudra certainement extraire les fichiers de *atoum* avec _-e_ ou _--extract_).

Renommez le comme bon vous semble et éditez le :
``` php
<?php

/*
Sample atoum configuration file.
Do "php path/to/test/file -c path/to/this/file" or "php path/to/atoum/scripts/runner.php -c path/to/this/file -f path/to/test/file" to use it.
*/

use \mageekguy\atoum;

/*
Write all on stdout.
*/
$stdOutWriter = new atoum\writers\std\out();

/*
Generate a CLI report.
*/
$cliReport = new atoum\reports\realtime\cli();
$cliReport->addWriter($stdOutWriter);

atoum\scripts\runner::getAutorunner()->getRunner()->addReport($cliReport);

?>
```

Il faut maintenant ajouter : 

+ le rapport `xUnit` ;

+ un `writer` de type file au rapport ;


``` php
<?php

/*
Sample atoum configuration file.
Do "php path/to/test/file -c path/to/this/file" or "php path/to/atoum/scripts/runner.php -c path/to/this/file -f path/to/test/file" to use it.
*/

use \mageekguy\atoum;

/*
Write all on stdout.
*/
$stdOutWriter = new atoum\writers\std\out();

/*
Generate a CLI report.
*/
$cliReport = new atoum\reports\realtime\cli();
$cliReport->addWriter($stdOutWriter);

/*
 * Xunit report
 */
$writer = new atoum\writers\file('/path/to/the/file/you/will/generate/atoum.xml');
$xunit = new atoum\reports\asynchronous\xunit();
$xunit->addWriter($writer);

atoum\scripts\runner::getAutorunner()->getRunner()->addReport($cliReport)->addReport($xunit);

?>
```

Si auparavant vos tests étaient lancés comme ceci : 

    # php  mageekguy.atoum.phar -d /path/to/test/folder

Il faut maintenant les lancer comme ceci : 

    # php  mageekguy.atoum.phar -d /path/to/test/folder -c /path/to/atoumConfig.php

## Étape 2 : Lancement des tests via [Jenkins](http://jenkins-ci.org/) (ou [Hudson](http://hudson-ci.org/))

Il existe pour cela plusieurs possibilités selon votre type de build : 

### Lancer directement des commandes shell
Dans ce cas là, il faut juste mettre la commande précédente

### Utiliser un build [ant](http://ant.apache.org/)
Il suffit de rajouter une task de type exec à votre fichier de build :

``` xml
<target name="unitTests">
	<exec executable="/usr/bin/php" failonerror="yes" failifexecutionfails="yes">
		<arg line="/path/to/mageekguy.atoum.phar -p /usr/bin/php -d /path/to/test/folder -c /path/to/atoumConfig.php" />
	</exec>
</target>
```

Vous noterez l'ajout du paramètre `-p /path/to/php` qui permet de préciser où se trouve l'executable de php.
Il semblerait que dans le cadre de l'exécution via [ant](http://ant.apache.org/), il soit nécessaire de le préciser pour que cela fonctionne bien.

## Étape 3 : Publier le rapport avec [Jenkins](http://jenkins-ci.org/) (ou [Hudson](http://hudson-ci.org/))

Il suffit tout simplement d'activer la publication de rapport JUnit ou xUnit (en fonction du plug-in utilisé) et de lui faire chercher le fichier généré par *atoum*.