This is the official release of openHAB 5.2.0.

The binaries are [available on our download page](https://www.openhab.org/download/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/5.2.0).

## New and Noteworthy

The openHAB 5.2 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

Please also note [our release blog post](https://openhab.org/blog), which describes the major new features in depth.

openHAB 5.2 is backward compatible to openHAB 5.x setups, though there are a few exceptions where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade). It is especially important to know that openHAB 5.x requires Java 21, so in case you are coming from a 4.x installation and haven't yet upgraded, this is mandatory.

### Quick links:

* Notes about new [add-ons](#newaddons)
* Notes about the [core runtime](#core-runtime)
* Notes about the [UIs](#uis)
* Notes about the [add-ons](#addons)
* [Upgrade Process](#upgrade-process) for [openHABian](#openhabian), [APT](#package-based-installations), [RPM](#rpm), [Manual Installations](#manual-installations)
* [Breaking Changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade) that require manual interaction after the upgrade.

## Relevant Changes

<a name="newaddons">

### New Add-ons

The following add-ons are newly introduced:



<a name="core-runtime">

### Runtime

The following improvements were made to the core and the distro:


<a name="uis">

### User Interfaces


<a name="addons">

### Add-ons


<a name="upgrade-process">

## Upgrade Process

<a name="backup">

### Backup your configuration

If you are on [openHABian](https://www.openhab.org/docs/installation/openhabian.html), `sudo openhabian-config` menu option 50 will do for you,
else use `sudo openhab-cli backup`. Get the resulting file from `$OPENHAB_USERDATA/backups`, `$OPENHAB_USERDATA` is accessible as a Samba share. Using SSH it is `/var/lib/openhab/` on your system.

If you run a Raspberry, get another SD card (an "Endurance" labelled one) and create a mirror copy.
`openhabian-config` menu option 54 will do for you on the live system, else there's tools such as `dd` or WinDiskImager. 
Should you ever need to revert to your old openHAB system or to redo the upgrade process, simply change SD cards and start over from where you had started.

<a name="openhabian">

### openHABian

If you are working with an [openHABian](https://www.openhab.org/docs/installation/openhabian.html) setup,

<a name="openhabian-compatibility">

#### check for compatibility</a>
openHABian will refuse to install or upgrade to openHAB 5.2 when it detects a 32 bit operating system.
This is because openHAB needs Java 21 but as of today, there is no JVM 21 package available known to work on 32 bit ARM platforms.
Note: this is not about the processor type but about 32/64 bitness of the operating system.
There have been both types of openHABian images for Raspberries and many of you users will still be on the 32 bit OS.
Check the output of `getconf LONG_BIT` to see what you're on.

If you are on 64 bit, proceed to

<a name="openhabian-upgrade">

#### upgrade</a>
1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If on Raspberry, it's optional but recommended to create an image copy of your SD card using menu option 54.
1. Switching to openHAB 5.2.0 release depends on what version you’re upgrading from:<br>
   a) If you have been running a 4.x or 5.x release version, select menu entry 03 “Install or upgrade to latest openHAB” option.<br>
   b) If you have been running a snapshot or milestone release of 5.x, select the first entry in menu option 41 (“Release”).

If you are still on 32 bit OS, you can stay with your current openHAB 4 setup or do the upgrade to 64 bit as described in the [openHAB 5.0.0 Release Notes](https://github.com/openhab/openhab-distro/releases/tag/5.0.0).

<a name="package-based-installations">

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 5.2.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=5.2.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=5.2.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 5.2.0 and its optional add-ons with:

```sh
sudo yum install openhab-5.2.0-1

## optional add-ons for offline installation ##
sudo yum install openhab-addons-5.2.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 5.x installation to version 5.2:

#### Linux/macOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 5.2.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 5.2.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Changes in Core

- Persistence extensions with QuantityType as input now return results in the item unit or logically derived unit instead of the system unit. This may require changes to rules if you relied on the return values to be in the system unit.

#### Changes in Main UI

- oh-canvas-items now use 100% of the height their bounding box and center vertically in that bounding box. While this fixes incorrect behaviour, it might change the appearance of your oh-canvas-layout pages. In that case, you need to adjust the bounding boxes through their resize handles.
- oh-category-axis startOnSunday parameter has been removed. For chartType = week, the chart will either start on Sunday or on Monday depending on your locale. For chartType = isoWeek, the chart will always start on Monday. 

#### Changes in Add-ons

##### AhaWasteCollection Binding
- A typo was corrected in the lightweight channel id, you may need to correct your configuration.

##### AirParif Binding
- Due to API evolutions pollens related information have been removed. They are now provided by Atmo France Binding.

##### Corona Stats Binding
- Due to EOL of the website, this add-on has been removed.

##### Matter Binding
- Contact sensors have now a contact-statevalue (mapping to Contact items) instead of the previous booleanstate-statevalue (mapping to Switch items).

##### Xiaomi Wifi devices (Mi IO) Binding
- Cloud login details have been depreciated at binding level. Add a new Cloud Connector Thing to to login with QR or userId.

##### MongoDB Persistence
- Support for database 3.6.x has been dropped. The add-on requires database version 4.0 or later.

##### MyBMW Binding
- Due to BMW security changes, this add-on does not work anymore and has been removed.

##### Piper TTS Voice
- Voice UIDs now contain the model quality. You need to setup your default voice again and adjust your rules & scripts for the changed voice UIDs.

##### Teleinfo Binding
- This binding has been rewritten to support the D2L ERL dongle. As a result, channels and channel types have changed, so you may need to recreate your Things and update your configuration.
