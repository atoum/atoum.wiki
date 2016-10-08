## Before tagging

Checkout the branch you want to tag and run the unit test suite: 

```sh
bin/atoum --test-it
```

## Tagging the release

### Beta release

If the last tagged release was a stable one, run one of the following commands depending on the type of release you want to tag:

```sh
php scripts/git/pusher.php -B     # To push a beta patch release from the current branch
php scripts/git/pusher.php -B -mr # To push a beta minor release from the current branch
php scripts/git/pusher.php -B -MR # To push a beta major release from the current branch
```

If the last tagged release was a beta one, run the following command to increment the beta number:

```sh
php scripts/git/pusher.php -B
```

### Stable release

If the last tagged release was a stable one, run one of the following commands depending on the type of release you want to tag:

```sh
php scripts/git/pusher.php     # To push a patch release from the current branch
php scripts/git/pusher.php -mr # To push a minor release from the current branch
php scripts/git/pusher.php -MR # To push a major release from the current branch
```

If the last tagged release was a beta one, run the following command to increment the beta number:

```sh
php scripts/git/pusher.php
```

## Create and push a branch

**Only for major and minor version, not for patch**

If you just tagged a minor release (e.g the `2.9.0`):

```sh
git checkout -b 2.9.x origin/2.9.0
```

If you just tagged a major release (e.g the `3.0.0`):

```sh
git checkout -b 3.x origin/3.0.0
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

## Milestone

Close the milestone corresponding to the released version and create a new milestone for the next planned release.

Check if there are any issues/PRs open for the closed milestone, and affect it to the new milestone

## Create a new release

Go [here](https://github.com/atoum/atoum/releases/new) and create a new release