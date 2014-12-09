## Before tagging

Update the `CHANGELOG` to “close” the `dev-master` title. Typically, we just have to add a title with the tag name just below the `# dev-master` title.

## Create and push a tag

```sh
$ bin/atoum --test-it

$ php atoum/scripts/git/pusher.php     # To push a patch release from the current branch
$ php atoum/scripts/git/pusher.php -mr # To push a minor release from the current branch
$ php atoum/scripts/git/pusher.php -MR # To push a major release from the current branch
```

## Build the phar

```sh
$ php -dphar.readonly=Off scripts/phar/generator.php -d /tmp
$ php /tmp/mageekguy.atoum.phar -v
atoum version DEVELOPMENT-1.0.0 by Frédéric Hardy (phar:///private/tmp/mageekguy.atoum.phar)

$ php /tmp/mageekguy.atoum.phar --test-it
```

**Attach the Phar to the github release as atoum.phar**

## Generate stubs

```sh
$ git clone https://github.com/atoum/atoum-stub-generator
$ cd atoum-stub-generator
$ composer install
$ bin/generate
$ zip -r stubs stubs
```

**Attach the zip to the github release as atoum.stubs.zip**