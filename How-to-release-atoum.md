## Before tagging

Update the `CHANGELOG` to “close” the `dev-master` title. Typically, we just have to add a title with the tag name just below the `# dev-master` title.

*No need to commit this file, it will done with the pusher script*

## Create and push a branch

**Only for major and minor version, not for patch**

## Create and push a tag

```sh
$ bin/atoum --test-it

$ php scripts/git/pusher.php     # To push a patch release from the current branch
$ php scripts/git/pusher.php -mr # To push a minor release from the current branch
$ php scripts/git/pusher.php -MR # To push a major release from the current branch
```

## Build the phar

:warning: You can skip this section. We keep it for history but this is automatically done by Travis now. Please, see https://github.com/atoum/atoum/pull/505.

```sh
$ php -dphar.readonly=Off scripts/phar/generator.php -d /tmp
$ php /tmp/atoum.phar -v
atoum version DEVELOPMENT-1.0.0 by Frédéric Hardy (phar:///private/tmp/atoum.phar)

$ php /tmp/atoum.phar --test-it
```

**Attach the Phar to the github release as atoum.phar**

## Generate stubs

:warning: You can skip this section.

```sh
$ git clone https://github.com/atoum/atoum-stub-generator
$ cd atoum-stub-generator
$ composer install
$ bin/generate
$ zip -r stubs stubs
```

**Attach the zip to the github release as atoum.stubs.zip**

## Milestone
Close the milestone corresponding to the released version and create a new milestone for the next planned release.

Check if it keep any issues/PRs open for the closed milestone, and affect it to the new milestone

## Create a new release

Go [here](https://github.com/atoum/atoum/releases/new) and create a new release