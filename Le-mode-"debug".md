Parfois, un test ne passe pas et il est difficile d'en découvrir la raison.  
Dans ce cas, l'une des techniques possibles pour remédier au problème est de tracer le comportement du code concerné, soit directement au cœur de la classe testée à l'aide de fonctions du type de `var_dump()` ou `printr()`, soit au niveau du test unitaire.  
Et il se trouve que *atoum* dispose d'un certain nombre d'outils pour faciliter la tâche du développeur dans ce dernier contexte.  
Ces outils ne sont cependant actif que lorsque *atoum* est exécuté à l'aide de l'argument `--debug`, afin que l'exécution des tests unitaires ne soit pas perturbée par les éventuelles instructions relatives au déboggage hors de ce contexte.
Lorsque l'argument `--debug` est utilisé, trois méthodes peuvent être activée :

* `dump()` qui permet de connaître le contenu d'une variable ;  
* `stop()` qui permet d'arrêter l'exécution d'un test ;  
* `executeOnFailure()` qui permet de définir une fonction anonyme ou une fermeture lexicale qui ne sera exécutée qu'en cas d'échec d'une assertion ;

Ces trois méthodes s'intègrent parfaitement dans l'interface fluide qui caractérise *atoum*.  
La méthode `dump()` peut par exemple s'utiliser de la manière suivante :
``` php
$this
   ->if($foo = new foo())
   ->then
      ->object($foo->setBar($bar = new bar()))->isIdenticalTo($foo)
      ->dump($foo->getBar())
;
```
Lors de l'exécution du test, le retour de la méthode `foo::getBar()` sera affiché sur la sortie standard.  
Il est également possible de passer plusieurs arguments à `dump()`, de la manière suivante :
``` php
$this
   ->if($foo = new foo())
   ->then
      ->object($foo->setBar($bar = new bar()))->isIdenticalTo($foo)
      ->dump($foo->getBar(), $bar)
;
```
L'utilisation de la méthode `stop()` est également très simple :

``` php
$this
   ->if($foo = new foo())
   ->then
      ->object($foo->setBar($bar = new bar()))->isIdenticalTo($foo)
      ->stop() // le test s'arrêtera ici si --debug est utilisé
      ->object($foo->getBar())->isIdenticalTo($bar)
;
```
La méthode `executeOnFailure()` est quand à elle très puissante mais tout aussi simple à utiliser.  
Elle prend en effet en argument une fonction anonyme qui sera exécutée si et seulement si l'une des assertions composant le test n'est pas vérifiée.
Elle s'utilise de la manière suivante :
``` php
$this
   ->if($foo = new foo())
   ->executeOnFailure(function() use ($foo) { var_dump($foo); }) 
   ->then
      ->object($foo->setBar($bar = new bar()))->isIdenticalTo($foo)
      ->object($foo->getBar())->isIdenticalTo($bar)
;
```
Dans l'exemple précédent, contrairement à `dump()` qui provoque systématiquement l'affichage sur la sortie standard le contenu des variables qui lui sont passées en argument, la fonction anonyme passée en argument ne provoquera l'affichage du contenu de la variable `foo` que si l'une des assertions suivantes est en échec.  
Bien évidement, il est possible de faire appel plusieurs fois à `executeOnFailure()` dans une même méthode de test pour définir plusieurs fonctions anonymes différentes devant être exécutées en cas d'échec du test.