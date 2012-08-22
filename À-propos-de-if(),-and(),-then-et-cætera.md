Il est possible d'écrire des tests unitaires avec *atoum* de plusieurs manières, et l'une d'elle est d'utiliser des mots-clefs tels que `if`, `and` ou bien encore `then`, `when` ou `assert`, de la manière suivante :
```php
$this
   ->if($computer = new computer()))
   ->and($computer->setFirstOperand(2))
   ->and($computer->setSecondOperand(2))
   ->then
      ->object($computer->add())->isIdenticalTo($computer)
      ->integer($computer->getResult())->isEqualTo(4)
;
```
Il est important de noter que la plupart des ces mots-clefs n'apporte rien techniquement ou fonctionnellement parlant, car ils n'ont pas d'autres but que de faciliter la compréhension du test et donc sa maintenance en y ajoutant de la sémantique compréhensible facilement par l'Humain et plus particulièrement un développeur.  
Ainsi, `if` et `and` permettent de définir les pré-conditions nécessaires pour que les assertions qui suivent le mot-clef `then` passent avec succès.  
Cependant, il n'y a pas de grammaire régissant l'ordre d'utilisation de ces mots-clefs et aucune vérification syntaxique n'est effectuée par *atoum*.  
En conséquence, il est de la responsabilité du développeur de les utiliser de façon à ce que le test soit signifiant, même s'il est par exemple tout à fait possible d'écrire le test de la manière suivante :
```php
$this
   ->and($computer = new computer()))
   ->and($computer->setFirstOperand(2))
   ->if($computer->setSecondOperand(2))
   ->then
      ->object($computer->add())->isIdenticalTo($computer)
      ->integer($computer->getResult())->isEqualTo(4)
;
```
Pour les mêmes raisons, l'utilisation de `then` est facultative.  
Il est également important de noter qu'il est tout à fait possible d'écrire le même test en n'utilisant aucun mot-clef :
```php
$computer = new computer();
$computer->setFirstOperand(2);
$computer->setSecondOperand(2);

$this
   ->object($computer->add())->isIdenticalTo($computer)
   ->integer($computer->getResult())->isEqualTo(4)
;
```
Le test ne sera pas plus lent ou plus rapide à exécuter et il n'y a aucun avantage à utiliser une notation plutôt qu'une autre, l'important étant d'en choisir une et de s'y tenir pour faciliter la maintenance des tests (la problématique est exactement la même que celle des conventions de codage).  
En plus de `if`, `and` et `then` , il existe également d'autres mots-clefs.  
L'un d'entre eux est `when` et qui dispose d'une fonctionnalité spécifique introduite pour contourner le fait qu'il est illégale d'écrire en PHP le code suivant :
```
$this
   ->if($object = new object($valueAtKey0 = uniqid()))
   ->and(unset($array[0])
   ->then
      ->sizeOf($object)->isZero()
;
```
Le langage génère en effet dans ce cas l'erreur fatale `Parse error: syntax error, unexpected 'unset' (T_UNSET), expecting ')'` car il n'est pas possible d'utiliser `unset()` comme argument d'une fonction.    
Pour résoudre ce problème, le mot-clef `when` est capable d'interpréter l'éventuelle fonction anonyme qui lui est passée en argument, ce qui permet d'écrire le test précédent de la manière suivante :
```
$this
   ->if($object = new object($valueAtKey0 = uniqid()))
   ->when(function() use ($object) { unset($object[0]); })
   ->then
      ->sizeOf($object)->isZero()
;
```
Bien évidemment, si `when` ne reçoit pas de fonction anonyme en argument, il se comporte exactement comme `if`, `and` et `then`, à savoir qu'il ne fait absolument rien fonctionnellement parlant.  
Enfin, il existe le mot-clef `assert` qui a également un fonctionnement un peu particulier.  
Pour illustrer son fonctionnement, le test suivant va être utilisé :
``` php
$this
   ->if($foo = new \mock\foo())
   ->and($bar = new bar($foo))
   ->and($bar->doSomething())
   ->then
      ->mock($foo)->call('doOtherThing')->once()
   ->if($bar->setValue(uniqid())
   ->then
       ->mock($foo)->call('doOtherThing')->exactly(2)
;
```
Le test précédent présente un inconvénient en terme de maintenance, car si le développeur a besoin d'intercaler un ou plusieurs nouveaux appels à `bar::doSomething()` entre les deux appels déjà effectués, il sera obligé de mettre à jour en conséquence la valeur de l'argument passé à `exactly()`.  
Pour remédier à ce problème, il est possible de recourir à la méthode `resetCalls()` du contrôleur du bouchon de la manière suivante :
```php
$this
   ->if($foo = new \mock\foo())
   ->and($bar = new bar($foo))
   ->and($bar->doSomething())
   ->then
      ->mock($foo)->call('doOtherThing')->once()
   ->if($foo->getMockController()->resetCalls())
   ->and($bar->setValue(uniqid())
   ->then
       ->mock($foo)->call('doOtherThing')->once()
;
```
En effet, la méthode `resetCalls()` efface la mémoire du contrôleur et il est donc possible d'écrire l'assertion suivante comme si le bouchon n'avait jamais été utilisé.  
Le mot-clef `assert` permet de se passer de l'appel explicite à `resetCalls()` et de plus il provoque l'effacement de la mémoire de l'ensemble des adaptateurs et des contrôleurs de bouchon définis au moment de son utilisation.  
Grâce à lui, il est donc possible d'écrire le test précédent d'une façon plus simple et plus lisible, d'autant qu'il est possible de passer une chaîne de caractère à `assert` afin d'expliquer le rôle des assertions suivantes :
``` php
$this
   ->assert('Foo is empty')
      ->if($foo = new \mock\foo())
      ->and($bar = new bar($foo))
      ->and($bar->doSomething())
      ->then
         ->mock($foo)->call('doOtherThing')->once()
   ->assert('Foo has a value')
      ->if($bar->setValue(uniqid())
      ->then
         ->mock($foo)->call('doOtherThing')->once()
;
```
La chaîne de caractères sera de plus reprise dans les messages générés par *atoum* si l'une des assertions ne passent pas avec succès.