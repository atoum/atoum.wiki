Lorsqu'il exécute les méthodes de test d'une classe, *atoum* suit le processus suivant :

1. Il exécute la méthode `setUp()` de la classe de test ;
2. Il lance un sous-processus PHP pour exécuter chaque méthode de test ;
3. Dans le sous-processus PHP, avant d'exécuter la méthode de test, il exécute la méthode `beforeTestMethod()`  de la classe de test ;
4. Dans le sous-processus PHP, il exécute la méthode de test ;
5. Dans le sous-processus PHP, il exécute la méthode `afterTestMethod()` de la classe de test ;
6. Une fois le sous-processus PHP terminé, il exécute la méthode `tearDown()`de la classe de test ;

La méthode `setUp()`permet donc d'initialiser un environnement de test valable pour l'ensemble des méthodes de test de la classe exécutée, à la différence des méthodes `beforeTestMethod()`et `afterTestMethod()`.  
Ces deux méthodes permettent en effet d'initialiser l'environnement d'exécution des tests individuellement pour chacune des méthodes de test de la classe, puisqu'elles sont exécutées dans le même sous-processus, au contraire de `setUp()` et `tearDown()`.  
C'est d'ailleurs la raison pour laquelle les méthodes `beforeTestMethod()`et `afterTestMethod()` accepte comme argument le nom de la méthode de test exécutée, afin de pouvoir ajuster les traitements en conséquence.

Par défaut, les méthodes `setUp()`, `beforeTestMethod()`, 'afterTestMethod()` et `tearDown()` ne font absolument rien.  
Il est donc de la responsabilité du programmeur de les surcharger lorsque c'est nécessaire dans les classes de test concernées.  
 