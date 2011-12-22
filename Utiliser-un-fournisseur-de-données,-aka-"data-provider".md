Un fournisseur de données, aka "data provider", est une méthode d'une classe de test chargée de générer des arguments pour une méthode de test, arguments qui seront utilisées par ladite méthode pour valider des assertions.  
La définition du fournisseur de données qui doit être utilisé par une méthode de test se fait grâce à l'annotation `@dataProvider` appliquée à la méthode de test concernée, de la manière suivante :

```
<?php

namespace vendor\projects\tests\units;

require_once __DIR__ . '/mageekguy.atoum.phar';

use
   mageekguy\atoum,
   vendor\project
;

class calculator extends atoum\test
{
   /**
    * @dataProvider sumDataProvider
    */
   public function testSum($a, $b) // Attention à définir le bon nombre d'arguments.
   {
      $this->assert
         ->if($calculator = new project\calculator())
         ->then
            ->integer($calculator->sum($a, $b))->isEqualTo($a + $b)
      ; 
   }
}

?>
```

Évidemment, il ne faut pas oublier de définir, au niveau de la méthode de test, les arguments correspondant à ceux qui seront fournis par le fournisseur de données.  
Si ce n'est pas le cas, *atoum* générera une erreur lors de l'exécution des tests.
Une fois l'annotation définie, il n'y a plus qu'à créer la méthode correspondante :

```
<?php

namespace vendor\projects\tests\units;

...

class calculator extends atoum\test
{
   ...

   // Fournisseur de données qui sera utilisé par testSum().
   public function sumDataProvider()
   {
      return array(
         array(1, 1),
         array(1, 2),
         array(-1, 1),
         array(-1, 2)
      );
   }
}

?>
```

Lors de l'exécution des tests, *atoum* appelera la méthode de test `testSum()` successivement avec les arguments `(1, 1)`, `(1, 2)`, `(-1, 1)` et `(-1, 2)` renvoyés par la méthode `sumDataProvider()`.  
Attention, l'isolation des tests ne sera pas utilisée dans ce contexte, ce qui veut dire que chacun des appels successifs à la méthode `testSum()`sera réalisé dans le même processus PHP.  
De plus, un fournisseur de données peut au choix retourner un tableau ou bien un itérateur.
