# [Placeholder for release notes for release 3.1]

## New and Noteworthy

The openHAB 3.1 release contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons.
You can find the most relevant ones listed in detail below.

##### Quick links:

* Notes about new [add-ons](#newaddons)
* Notes about the [core runtime](#core-runtime)
* Notes about the [add-ons](#addons)
* [Breaking Changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade) that require manual interaction after the upgrade.

## Relevant Changes

<a name="newaddons">

### New Add-ons

The following add-ons are newly introduced with the 3.1 release:

| Add-on | Type | Issue |
|-|-|-|
| | | |

<a name="core-runtime">

### Runtime

| Type | Issue | Change |
|-|-|-|
| | | |


<a name="addons">

### 3.x Add-ons

| Add-on | Type | Issue | Change |
|-|-|-|-|
| | | | |

<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

<a name="package-based-installations">

### Package-based Installations

For package based installations, you may be asked to replace some configuration files in `/var/lib/openhab`. For best results **select yes at each of these prompts**. Old configurations can be found in the same place, but with `dpkg-old` appended to it.

#### APT

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 3.1.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=3.1.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=3.1.0-1
```

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 3.1.0 and its optional add-ons with:

```sh
sudo yum install openhab-3.1.0

## optional addons for offline installation ##
sudo yum install openhab-addons-3.1.0
```

### Manual Installations

Official update scripts are available that let you update your 3.0 installation to version 3.1:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)

2. Now simply run the command:

  ```
  sudo ./runtime/bin/update 3.1.0
  ```

### Breaking Changes that Require Manual Interaction after the Upgrade



#### Breaking Changes in Add-ons

##### Xiaomi miio binding

With 3.1 release many channels have been converted from Number to a quanityType number. e.g. temperature channels have been changed from Number to Number:Temperature. You need to update your item definition to the new definitions. Please see the binding readme for the item details for your device.

##### Keba Binding

Units of Measurements were introduced for the relevant channels.
The channel 'pwmpilotcurrent' was replaced by 'maxpilotcurrentdutycyle'. 
Items must be adapted and things created through the UI must be recreated.