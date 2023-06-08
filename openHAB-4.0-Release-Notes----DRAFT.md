This is the official release of openHAB 4.0.0.

The binaries are [available on our download page](https://www.openhab.org/download/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/4.0.0).

## New and Noteworthy

The openHAB 4.0 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

openHAB 4.0 is backward compatible to openHAB 3.x setups - there are only a few exceptions where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade).

### Quick links:

* Notes about new [add-ons](#newaddons)
* Notes about the [core runtime](#core-runtime)
* Notes about the [uis](#uis)
* Notes about the [add-ons](#addons)
* Upgrade Process for [openHABian](#openhabian), [APT](#package-based-installations), [RPM](#rpm), [Manual Installations](#manual-installations)
* [Breaking Changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade) that require manual interaction after the upgrade.

## Relevant Changes

<a name="newaddons">

### New Add-ons

The following add-ons are newly introduced:

| Add-on | Type | Issue |

<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](https://www.openhab.org/docs/installation/openhabian.html) setup, switching to openHAB 4.0.0 stable depends on what version you’re upgrading from:

1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If needed check which version you run via menu option 00.
1. a) If you have been running a snapshot or milestone release of 4.0, select the first of the three entries menu entry 41 (“Release”).
  b) If you have been running a 3.x release version, select menu entry 02 “Upgrade System”.
  You also need to upgrade openHABian: select menu entry 03 “Install openHAB” option.

<a name="package-based-installations">

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 4.0.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=4.0.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=4.0.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 4.0.0 and its optional add-ons with:

```sh
sudo yum install openhab-4.0.0-1

## optional addons for offline installation ##
sudo yum install openhab-addons-4.0.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 3.x installation to version 4.0:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 4.0.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as an administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 4.0.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

**Please read the following information carefully BEFORE starting the upgrade, since you might have to do some manual steps upfront.**

#### Changes in Units of Measurement (UoM)

Units of Measurement is used for handling values with units attached (like `23 °C`). 
It has been refactored in openHAB 4 and needs some special attention when upgrading.
Since the introduction of UoM in openHAB 2.3 some limitations have been discovered.
One of these issues is inconsistent handling of units when no state description for the item is defined.
With openHAB 3.4 we already introduced a "default unit" that is used as the item's unit when no other units has been set.
Unfortunately this still has issues, e.g. it invalidates your persisted data when you change the unit that is used for displaying.

##### The new concept

The new concept follow these priniples:

1. A `Number` item never shows a unit. 
Linking thing channels to such an item results in the unit being dropped (i.e. if the thing sends `23 °C`), the item state will be `23`. 

2. An item with dimension (`Number:Power`) has a unit (e.g. `kW` that is used within openHAB that is independent from the unit that is used for displaying. 
A value that has no unit attached will be considered to be in that unit (i.e. `5` will result in the item state changing to `5 kW`).
Values with units will be converted to that unit (i.e. `500 W` will result in an item state of `0.5 kW`).
Incompatible values (e.g. sending `5 Hz` to a `Number:Temperature` channel) are discarded.

3. The unit of the item is used internally, in events and also for persistence.

4. The DISPLAY of the item is controlled by the state description.
A unit set in the state description MUST be compatible to the unit of the item.
The state description does not affect anything except displaying the values.

As a result your configuration might need some adjustments.
It is strongly recommended to check if something needs to be done BEFORE upgrading.

##### Upgrading

###### Textual configuration

For textual configuration (`.items` files), you should check all `Number:....` items:

- If you see a unit in MainUI that is the same as the system default (https://next.openhab.org/docs/concepts/units-of-measurement.html#quantitytype), technically no change is needed.
However it is strongly recommended to set unit metadata (see below).
- If you have set a state description and the unit is different from the system default (please be aware that this can also be the result of an automatic state description from a linked channel) you are required to set unit metadata.
Failing to do so, will result in corrupted data in your persisted data.

Example:

```
Number:Energy Electrical_Consumption "Electrical Consumption [%.0f Wh]" { channel="myenergybinding:meterthing:totalmeter" }
```

needs adjustment, because the system default for `Number:Energy` is different (`kWh`).
Set the `unit` metadata to `Wh`.

```
Number:Energy Electrical_Consumption "Electrical Consumption [%.0f Wh]" { unit="Wh", channel="myenergybinding:meterthing:totalmeter" }
```

###### Managed configuration (UI)

An upgradetool was added to the update scripts.
This tool re-writes the item database and copies the state description units to the required metadata. 
State descriptions from system-channel types are also automatically converted.
Have a close look at the output of the script during the upgrade process and check if you need to adjust some items manually. 

###### Upgrading from openHAB versions <3.4

Older openHAB versions (before 3.4) had no system default unit for a lot of dimensions.
If you upgrade from such a version, it is recommended to set the `unit` metadata to those that you see in UI.

