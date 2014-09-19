## Introduction

This instructions are indicated for people that don't have the time or the need to learn Puppet but wants to benefit from the facilities provided by this repo to install and manage several versions of Drush system-wide.

All instructions below are intended to be run as root user.

## Install Puppet

First we need to install Puppet. Packages provided by distros are outdated, but Puppet folks provide their own repositories.

You can find more information at [PuppetLabs Install Guide](https://docs.puppetlabs.com/guides/install_puppet/pre_install.html#next-install-puppet).

### Debian family

Choose your release and proceed with the following instructions.

```bash
RELEASE=squeeze|wheezy|lucid|precise|trusty
wget https://apt.puppetlabs.com/puppetlabs-release-$RELEASE.deb
dpkg -i puppetlabs-release-precise.deb
apt-get update
apt-get install puppet
```

### RedHat family

Choose your release and proceed with the following instructions.

```bash
RELEASE=el-5|el-6|el-7|fedora-19|fedora-20
rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-$RELEASE.noarch.rpm
yum install puppet hiera
```

## Install Puppet modules

Once Puppet is installed, we will use itself to download Composer and Drush modules.

```bash
puppet module install tPl0ch/composer
puppet module install jonhattan/drush
```

## Install Drush

### Basic setup

The most basic instruction just installs latest stable release of Drush 6.

```bash
puppet apply -e "include drush"
```

### Advanced setup

You may want to tweak the module defaults or provide it with extra data. This information can be passed inline to `puppet apply` but it's preferable to create a manifest file.

Contents of the file are as follow:

```ruby
class { 'drush':
  versions   => [6, 'master'],
  extensions => ['registry_rebuild', 'drush_extras'],
  aliases    => {
    foo => {
      docroot => '/var/www/foo/htdocs',
      uri     => 'foo.local',
    },
    bar => {
      docroot => '/var/www/bar/htdocs',
      uri     => 'bar.local',
    },
  }
}
```

Save to `drush.pp` and run `puppet apply drush.pp`.

See [manifests/alias.pp](../blob/master/manifests/alias.pp) for more detail on allowed options in aliases definitions.