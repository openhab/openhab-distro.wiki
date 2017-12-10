This page is meant for all openHAB contributors to aggregate all relevant information for the next official release.
The official release notes will then take the content of this page as the main input.

Note that the structure isn't yet defined, any suggestions on what sections we should have here are welcome.

## New and Noteworthy

t.b.d.: What are the major changes in comparison to 2.1, etc.
Internationalization of some UIs and bindings.

### Backup Restore scripts for MacOS / Linux

t.b.d.

### CLI for package based installations (apt/yum)

t.b.d.

### New Add-ons 

The following add-ons are newly introduced with the 2.2 release:

#### 2.x Add-ons

* [Pushbullet Action](http://docs.openhab.org/addons/actions/pushbullet/readme.html)
* [cm11a Binding](http://docs.openhab.org/addons/bindings/cm11a/readme.html)
* [DMX Binding](http://docs.openhab.org/addons/bindings/dmx/readme.html)
* [Jeelink Binding](http://docs.openhab.org/addons/bindings/jeelink/readme.html)
* [LG webOS Binding](http://docs.openhab.org/addons/bindings/lgwebos/readme.html)
* [LIRC Binding](http://docs.openhab.org/addons/bindings/lirc/readme.html)
* [Loxone Binding](http://docs.openhab.org/addons/bindings/loxone/readme.html)
* [Nest Binding](http://docs.openhab.org/addons/bindings/nest/readme.html)
* [Plugwise Binding](http://docs.openhab.org/addons/bindings/plugwise/readme.html)
* [RegoHeatPump Binding](http://docs.openhab.org/addons/bindings/regoheatpump/readme.html)
* [RotelRa1x Binding](http://docs.openhab.org/addons/bindings/rotelra1x/readme.html)
* [Serial Button Binding](http://docs.openhab.org/addons/bindings/serialbutton/readme.html)
* [WeatherUnderground Binding](http://docs.openhab.org/addons/bindings/weatherunderground/readme.html)
* Home Builder

<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](http://docs.openhab.org/installation/openhabian.html) setup, the upgrade is quite easy. Regardless of if you are currently using the openHAB 2.1 stable release or one of the latest 2.2 SNAPSHOT builds, switching to openHAB 2.2.0 stable is done in just a few steps:

1. Connect to the SSH command line and execute: `sudo openhabian-config`
2. Select the "Update" option
3. Wait for the openHABian update to finish, reenter the openHABian configuration tool
4. Select the "openHAB 2.2.0 stable" option

<a name="package-based-installations">

### Package-based Installations

#### APT

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 2.2.0 and it's optional addons with:

```sh
sudo apt-get install openhab2=2.2.0-1

## optional addons for offline installation ##
sudo apt-get install openhab2-addons=2.2.0-1
sudo apt-get install openhab2-addons-legacy=2.2.0-1
```

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 2.2.0 and it's optional addons with:

```sh
sudo yum install openhab2-2.2.0

## optional addons for offline installation ##
sudo yum install openhab2-addons-2.2.0
sudo yum install openhab2-addons-legacy-2.2.0
```

### Manual Installations

### Breaking Changes that Require Manual Interaction after the Upgrade

#### General Changes

- The configuration for the Inbox auto-approval (within `services/runtime.cfg`) has changed from `autoapprove:enabled` to `org.eclipse.smarthome.inbox:autoApprove`.

##### Rules

- *.rules file are now validated upon startup. Warnings are logged, but won't have any other impact, while files with errors will from now on be ignored by the runtime.
- `DateTimeType.getCalender()` has been deprecated (still available but pending removal) and a validation issue will be reported. The new `DataTimeType.getZonedDateTime()` should be used instead. For example, `(riseStart.state as DateTimeType).calendar.timeInMillis` can be replaced with `(riseStart.state as DateTimeType).getZonedDateTime.toEpochSecond * 1000`.

#### Running openhab using docker

There are small changes for running openHAB using docker. For both docker and docker-compose you have to pass a parameter to inform docker that it should 'allocate a pseudo-TTY'. The examples have been updated but the short explanation is that `docker run` needs either the `-t` or `--tty` parameter and docker-compose needs configuration format 2.1 and `tty: true`.

#### Network Binding

The binding has been enhanced with many new features like
ARP ping, an iOS specific presence detection and correct access rights for DHCP.
The former "device" Thing has been split into "pingdevice" and
"servicedevice". The following configuration is now a binding configuration:

* use_system_ping: It is not recommended to change this configuration, but rather rely on the auto-detection.

#### Homematic Binding

... Things configuration changed ...

#### Keba Binding

As of 2.2 the Keba binding supports all P20 and P30 variations of the Keba EV Charging stations. In doing so the supported Thing type changed from "kecontactp20" to "kecontact", and users should therefore alter their .things definition files