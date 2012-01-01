Pour installer *atoum* avec [composer](https://github.com/composer/composer), il suffit d'ajouter dans le répertoire de votre projet le fichier `composer.json` contenant le code suivant :

```
{
    "require": {
        "mageekguy/atoum": "master-dev"
    }
}
```

Si vous utilisez déjà [composer](https://github.com/composer/composer), il vous suffit de compléter la section `require` de votre fichier `composer.json` la référence `"mageekguy/atoum": "master-dev"`.  
Une fois cela effectué, il n'y a plus qu'à récupérer au besoin [l'archive PHAR](http://getcomposer.org/composer.phar) de [composer](https://github.com/composer/composer) et de l'exécuter avec la cible `install` :

```
# wget http://getcomposer.org/composer.phar
# php composer.phar install
```

À l'issue du processus d'installation, *atoum* sera disponible dans le répertoire `vendor/mageekguy/atoum`.