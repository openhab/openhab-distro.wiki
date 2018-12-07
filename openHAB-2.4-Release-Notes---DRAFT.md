## New and Noteworthy

The openHAB 2.4 release contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons.
You can find the most relevant ones listed in detail below.

##### Quick links:

* Notes about the [Core runtime](#core-runtime)
* Notes about the [Add-ons](#addons)
* Upgrade Process for [openHABian](#openhabian), [APT](#package-based-installations), [RPM](#rpm), [Manual Installations](#manual-installations)
* [Breaking Changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade) that require manual interaction after the upgrade.

## Relevant Changes

<a name="core-runtime">

### Core Runtime

##### Enhancements

##### Bug Fixes

<a name="addons">

### Add-ons 

The following add-ons are newly introduced with the 2.4 release:

t.b.d.

The following changes were done on existing openHAB 1.x add-ons:

t.b.d.
 
<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](http://docs.openhab.org/installation/openhabian.html) setup, the upgrade is quite easy. Regardless of if you are currently using the openHAB 2.4 stable release or one of the latest 2.4 SNAPSHOT builds, switching to openHAB 2.4.0 stable is done in just a few steps:

1. Connect to the SSH command line and execute: `sudo openhabian-config`
2. Select the "Update" option
3. Wait for the openHABian update to finish, reenter the openHABian configuration tool
4. Select the "openHAB 2.4.0 stable" option

<a name="package-based-installations">

### Package-based Installations

For package based installations, you may be asked to replace some configuration files in `/var/lib/openhab2`. For best results **select yes at each of these prompts**. Old configurations can be found in the same place, but with `dpkg-old` appended to it.

#### APT

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 2.4.0 and its optional add-ons with:

```sh
sudo apt-get install openhab2=2.4.0-1

## optional addons for offline installation ##
sudo apt-get install openhab2-addons=2.4.0-1
sudo apt-get install openhab2-addons-legacy=2.4.0-1
```

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 2.4.0 and its optional addons with:

```sh
sudo yum install openhab2-2.4.0

## optional addons for offline installation ##
sudo yum install openhab2-addons-2.4.0
sudo yum install openhab2-addons-legacy-2.4.0
```

### Manual Installations

Offical update scripts are available that let you update your 2.3 installation to version 2.4:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab2`)

2. If you are upgrading from a version after and including 2.2.0, then simply run the command:

  ```
  sudo ./runtime/bin/update 2.4.0
  ```

3. If you are upgrading from a version before 2.1.0, you can download and run the update script in one command using:

  ```
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/openhab/openhab-distro/2.2.0/distributions/openhab/src/main/resources/bin/update)" -- 2.4.0
  ```

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Astro Binding

The 'kilometer' and 'miles' channels have been replaced by a new 'distance' channel

#### Jeelink Binding

The 'currentWatt' and 'maxWatt' channels have been replaced with 'currentPower' and 'maxPower' channels

#### Milight Binding

* The various available bulb types do not appear in the Paper UI Inbox anymore.
  The correct bulb need to be added manually.
* The bulb "zone" is now a configuration. Bulb Things need to be recreated to apply this change.

#### WeatherUnderground Binding

A bridge has been added on top of the current things, you need to add a bridge containing your api-key.

#### ZWave Binding

Major changes have been merged to support features such as security. All things must be deleted and re-added. Refer to https://community.openhab.org/t/zwave-binding-updates/51080 for further information.

#### Synop Binding

This binding is now using UoM. 'wind-speed-ms' and 'wind-speed-knots' channels have been replaced by a single 'wind-speed' channel.

### Amazonechocontrol Binding (Not yet merged in the snapshotbuild. Pending [Pull Request](https://github.com/openhab/openhab2-addons/pull/4177)).

The account thing does not have settings anymore. The new version will not longer store your amazon credentials. You have to login at amazon once again through the proxy server http(s)://<YourOpenHAB>/amazonechocontrol. This will create a refresh token which is internal stored for the authentication. Furthermore is the polling replaced through a web socket connection.  