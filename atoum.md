# Utiliser atoum avec Symfony 2

L'intégration d'*atoum* au sein d'un projet *Symfony 2* se fait très simplement en quelques étapes.  

## Étape 1 : Installez *atoum* au sein de *Symfony 2*

Il suffit pour cela que vous téléchargiez [son archive PHAR](http://downloads.atoum.org/nightly/mageekguy.atoum.phar) et la stockiez dans le répertoire `vendor/` de *Symfony 2*.  

## Étape 2 : Créez le répertoire qui contiendra vos tests unitaires

Vos tests unitaires étant certainement en relation avec un *Bundle*, il est logique de créer dans le répertoire de *Symfony 2* les répertoires `src\*Bundle\Tests\Units`.

## Étape 3 : Créer votre classe de test unitaire de base

Par défaut, *atoum* demande que vos classes de tests unitaires soient dans un espace de noms contenant `tests\units`, afin de pouvoir déduire le nom de la classe testée.  
Or, suivant les conventions de nommage de *Symfony 2*, vos classes de tests unitaires devraient se trouver dans un espace de noms contenant `Tests\Units`.  
Il faut donc dériver la classe de test unitaire de base d'*atoum* afin de suivre cette règle.  
De plus, il est nécessaire de mettre en place l'auto-chargement de classes de *Symfony 2* afin que vous n'ayez pas besoin d'inclure manuellement les fichiers contenant les classes testées.
Pour faire cela, il suffit de créer dans le repértoire `src\*Bundle\Tests\Units` un  fichier nommé `Test.php` contenant le code suivant :

  <?php

  namespace Pmsipilot\ReferentielsBundle\Tests\Units;

  require_once __DIR__ . '/../../../../../vendor/symfony/src/Symfony/Component/ClassLoader/UniversalClassLoader.php';

  $loader = new \Symfony\Component\ClassLoader\UniversalClassLoader();

  $loader->registerNamespaces(
     array(
      'Symfony' => __DIR__.'/../../../../../vendor/symfony/src',
      'Pmsipilot\ReferentielsBundle' => __DIR__ . '/../../../../../src'
    )
  );

  $loader->register();

  use mageekguy\atoum;

  require_once __DIR__ . '/../../../../../vendor/mageekguy.atoum.phar';

  abstract class Test extends atoum\test
  {
    public function __construct(score $score = null, locale $locale = null, adapter $adapter = null)
    {
      $this->setTestsSubNamespace('Tests\Units');

      parent::__construct($score, $locale, $adapter);
    }
  }

  ?>




