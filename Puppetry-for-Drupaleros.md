## Introduction

This instructions are indicated for people that don't have the time or the need to learn Puppet, but wants to benefit from the facilities provided by this repo to install and manage several versions of Drush system-wide.

All instructions below are intended to be run as root user.

## Install Puppet

First we need to install Puppet. Packages provided by distros are outdated, but Puppet folks provide their own repositories.

### Debian family

Choose your release and proceed with the following instructions.

```bash
RELEASE=jessie # Change to squeeze, lucid, precise, trusty ...
wget https://apt.puppetlabs.com/puppetlabs-release-$RELEASE.deb
dpkg -i puppetlabs-release-$RELEASE.deb
apt-get update
apt-get install puppet
```

### RedHat family

Choose your release and proceed with the following instructions.

```bash
RELEASE=el-7 # Change to el-5, el-7, fedora-19, fedora-20...
rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-$RELEASE.noarch.rpm
yum install puppet
```

You can find more information at [PuppetLabs Install Guide](https://docs.puppetlabs.com/guides/install_puppet/pre_install.html#next-install-puppet).


## Install Puppet modules

Once Puppet is installed, we need to download PHP and Drush modules. PHP module is responsible of Composer installation.

```bash
puppet module install mayflower/php
puppet module install jonhattan/drush
```

## Install Drush

### Basic setup

The most basic thing is to just include the classes. It will install latest stable release of Drush 7.

```bash
puppet apply -e "include [php, drush]"
```

As a side effect it will install php5-fpm because of [Mayflower/php](https://github.com/Mayflower/puppet-php/blob/master/manifests/init.pp#L39) module defaults.

### Advanced setup

You may want to tweak the module defaults or provide it with extra data. This information can be passed inline to `puppet apply` but it's preferable to create a manifest file for clarity.

Below is example of a manifest. Tweak to your needs and once you're done save it to `drush.pp` (or whatever) and run `puppet apply drush.pp`.

See [manifests/init.pp](https://github.com/jonhattan/puppet-drush/blob/master/manifests/init.pp) and [manifests/alias.pp](https://github.com/jonhattan/puppet-drush/blob/master/manifests/alias.pp) for more detail on options accepted by `drush` class and the aliases definitions.

```ruby
class { 'php':
  manage_repos => false,
  fpm          => false,
  dev          => false,
  pear         => false,
}
class { 'drush':
  require               => Class['php'],
  versions              => ['7', 'master'],
  default_version       => 'master',
  autoupdate            => true,
  ensure_extra_packages => true,
  extensions            => ['registry_rebuild', 'drush_extras', 'settingsphp'],
}

drush::alias { 'foo':
  root => '/var/www/foo/htdocs',
  uri  => 'foo.local',
}

drush::alias { 'bar':
  root => '/var/www/bar/htdocs',
  uri  => 'bar.local',
}
```

You can run it again to update Drush when a new release is available.
