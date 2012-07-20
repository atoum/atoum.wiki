Les "asserters" d'atoum sont très facilement utilisables hors de vos tests unitaires classiques.
Il vous suffit d'importer la classe `mageekguy\atoum\asserter` en n'oubliant pas d'assurer le chargement des classes nécessaires (atoum fournit une classe d'autoload disponible dans `classes/autoloader.php`).

L'exemple suivant illustre cette utilisation des asserters atoum à l'intérieur de vos _steps_ Behat.

## Installation

Installez simplement atoum et Behat dans votre projet via pear, git clone, zip...
Exemple avec le gestionnaire de dépendances Composer:
```
"require-dev": {
        "behat/behat": "2.4@stable",
        "mageekguy/atoum": "dev-master",
}
```

Il est évidemment nécessaire de remettre à jour vos dépendances composer en lançant la commande
```bash
$ php composer.phar update --dev
```
## Configuration

Comme mentionné en introduction, il suffit d'importer la classe d'asserter et d'assurer le chargement des classes d'atoum. 

Pour Behat, la configuration des asserters s'effectue dans votre classe FeatureContext.php (située par défaut dans le répertoire `/RACINE DE VOTRE PROJET/features/bootstrap/`).
```php
<?php

use Behat\Behat\Context\ClosuredContextInterface,
    Behat\Behat\Context\TranslatedContextInterface,
    Behat\Behat\Context\BehatContext,
    Behat\Behat\Exception\PendingException,
    Behat\Behat\Context\Step;
use Behat\Gherkin\Node\PyStringNode,
    Behat\Gherkin\Node\TableNode;

use mageekguy\atoum\asserter; # <- atoum asserter

require_once __DIR__ . '/../../vendor/mageekguy/atoum/classes/autoloader.php'; # <- autoload

class FeatureContext extends BehatContext
{
    private $assert;

    public function __construct(array $parameters)
    {
        $this->assert = new asserter\generator();
    }
}
```

## Utilisation

Après ces 2 étapes particulièrement triviales, vos _steps_ peuvent s'enrichir des asserters atoum:
```php
<?php

// ...

class FeatureContext extends BehatContext
{ //...

    /**
     * @Then /^I should get a good response using my favorite "([^"]*)"$/
     */
    public function goodResponse($contentType)
    {
        $this->assert
            ->integer($response->getStatusCode())
                ->isIdenticalTo(200)
            ->string($response->getHeader('Content-Type'))
                ->isIdenticalTo($contentType);
    }
}
```

Encore une fois, ceci n'est qu'un exemple spécifique à Behat mais il reste valable pour tous les besoins d'utilisation des asserters d'atoum hors contexte initial.