This is the official release of openHAB 5.0.0.

The binaries are [available on our download page](https://www.openhab.org/download/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/5.0.0).

## New and Noteworthy

The openHAB 5.0 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

Please also note [our release blog post](https://openhab.org/blog), which describes the major new features in depth.

openHAB 5.0 is backward compatible to openHAB 4.x setups - there are only a few exceptions where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade).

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

| Add-on | Type | Issue |
|-|-|-|
| [**AirParif**](https://next.openhab.org/addons/bindings/airparif/) | Binding | [#17625](https://github.com/openhab/openhab-addons/pull/17625) |
| [**BambuLab**](https://next.openhab.org/addons/bindings/bambulab/) | Binding | [#18369](https://github.com/openhab/openhab-addons/pull/18369) |
| [**CasoKitchen**](https://next.openhab.org/addons/bindings/casokitchen/) | Binding | [#18243](https://github.com/openhab/openhab-addons/pull/18243) |
| [**DIRIGERA**](https://next.openhab.org/addons/bindings/dirigera/) | Binding | [#17719](https://github.com/openhab/openhab-addons/pull/17719) |
| [**EcoFlow**](https://next.openhab.org/addons/bindings/ecoflow/) | Binding | [#18525](https://github.com/openhab/openhab-addons/pull/18525) |
| [**Emby**](https://next.openhab.org/addons/bindings/emby/) | Binding | [#18607](https://github.com/openhab/openhab-addons/pull/18607) |
| [**Fronius Wattpilot**](https://next.openhab.org/addons/bindings/froniuswattpilot/) | Binding | [#18471](https://github.com/openhab/openhab-addons/pull/18471) |
| [**LG ThinQ**](https://next.openhab.org/addons/bindings/lgthinq/) | Binding | [#12149](https://github.com/openhab/openhab-addons/pull/12149) |
| [**Listener**](https://next.openhab.org/addons/bindings/bluetooth.listener/) | Binding | [#18733](https://github.com/openhab/openhab-addons/pull/18733) |
| [**Matter**](https://next.openhab.org/addons/bindings/matter/) | Binding | [#18486](https://github.com/openhab/openhab-addons/pull/18486) |
| [**Meross**](https://next.openhab.org/addons/bindings/meross/) | Binding | [#18564](https://github.com/openhab/openhab-addons/pull/18564) |
| [**mqtt.awtrix3**](https://next.openhab.org/addons/bindings/mqtt.awtrix3/) | Binding | [#18242](https://github.com/openhab/openhab-addons/pull/18242) |
| [**Ondilo**](https://next.openhab.org/addons/bindings/ondilo/) | Binding | [#18914](https://github.com/openhab/openhab-addons/pull/18914) |
| [**OpenAI Text-to-Speech**](https://next.openhab.org/addons/voice/openaitts/) | Voice | [#17733](https://github.com/openhab/openhab-addons/pull/17733) |
| [**pythonscripting**](https://next.openhab.org/addons/automations/pythonscripting/) | Automation | [#18499](https://github.com/openhab/openhab-addons/pull/18499) |
| [**Ring**](https://next.openhab.org/addons/bindings/ring/) | Binding | [#18668](https://github.com/openhab/openhab-addons/pull/18668) |
| [**Sbus**](https://next.openhab.org/addons/bindings/sbus/) | Binding | [#18019](https://github.com/openhab/openhab-addons/pull/18019) |
| [**SenseEnergy**](https://next.openhab.org/addons/bindings/senseenergy/) | Binding | [#18244](https://github.com/openhab/openhab-addons/pull/18244) |
| [**Tuya**](https://next.openhab.org/addons/bindings/tuya/) | Binding | [#17937](https://github.com/openhab/openhab-addons/pull/17937) |
| [**Z-Wave JS**](https://next.openhab.org/addons/bindings/zwavejs/) | Binding | [#18694](https://github.com/openhab/openhab-addons/pull/18694) |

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

1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If needed check which version you run via menu option 00.
1. If on Raspberry, create an image copy of your SD card using menu option 54.
1. Switching to openHAB 5.0.0 release depends on what version you’re upgrading from:<br>
   a) If you have been running a 4.x release version, select menu entry 03 “Install or upgrade to latest openHAB” option.<br>
   b) If you have been running a snapshot or milestone release of 5.0, select the first entry in menu option 41 (“Release”).

<a name="package-based-installations">

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 5.0.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=5.0.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=5.0.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 5.0.0 and its optional add-ons with:

```sh
sudo yum install openhab-5.0.0-1

## optional add-ons for offline installation ##
sudo yum install openhab-addons-5.0.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 4.x installation to version 5.0:

#### Linux/macOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 5.0.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 5.0.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Changes in Core
- Persistence alias functionality has been improved, allowing defining aliases across strategies and filter criteria for a persistence service. Previous persistence configurations using aliases need to be reconfigured.
- Semantic Tags: Some Point tags reclassified as Properties; list of Point / Property / Equipment tags increased (so custom tags may now be semantic); tag validation is stricter. You may see validation warnings in the log, Items moved to another place in the UI, or other unexpected behavior.

#### Changes in Add-ons

##### ElectroluxAir Binding
- The binding has been removed since the Electrolux Delta API has been discontinued.

##### Automower Binding
- Implementation of complete automower API causes several channels to be removed, changed or added. New channels will need to be linked, existing items need to be adjusted.

##### Guntamatic Binding
- The Binding now uses channel groups and the dynamic status channels now have an index prefix to allow multiple channels with the same description. Existing Items will need to be adjusted.

##### Juicenet Binding
- The Binding has been removed due to removal of public API. Suggested alternative is to use https://github.com/JuiceRescue/juicepassproxy with the mqtt.homeasssistent binding.

##### Jython Automation 
- Transformation service name is renamed from "PY" to "JYTHONPY". "PY" is now used for transformations of the new Python Automation add-on.

##### Linky Binding
- The Linky binding was refactored to add new functionalities. You now need a bridge device for the Linky binding to work. See Readme.md for detailed upgrade instructions.

##### MQTT Binding (Home Assistant)
- Thing types and channel IDs for things created prior to 4.3.0 have been significantly restructured and simplified. Items will need to be re-linked. Delete and re-create your Things to also have a simplified Thing Type ID in your Thing IDs.
- All scene components on a device are now exposed as a single String channel, with the scene name or object ID as its value. Existing Items and rules will need to be re-worked.
- Devices that use custom payloads or states now have that abstracted, so users should only use the default payloads. Rules and UIs may need to be updated for some devices.

##### Shelly Binding
- Thing type shellypro2-relay was renamed to shellypro2. Delete the existing thing and re-discover the device.

##### Teslascope Binding
- The Teslascope binding was refactored in order to support discovery. You now need a bridge device for the Teslascope binding to work.

##### Tibber Binding
- All channels have been renamed and restructured into groups. All items will need to be relinked to the new channel IDs.
