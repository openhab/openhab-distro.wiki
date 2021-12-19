This is the official release of openHAB 3.2.0.

The binaries are [available on Artifactory](https://openhab.jfrog.io/artifactory/libs-release-local/org/openhab/distro/openhab/3.2.0/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/3.2.0).

## New and Noteworthy

The openHAB 3.2 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

openHAB 3.2 is fully backward compatibility to openHAB 3.1 setups - there are only a few exceptions where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade).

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

The following add-ons are newly introduced with the 3.2 release:

| Add-on | Type | Issue |
|-|-|-|
| [**amplipi**](https://www.openhab.org/addons/bindings/amplipi/) | Binding | [#10983](https://github.com/openhab/openhab-addons/pull/10983) |
| [**anel**](https://www.openhab.org/addons/bindings/anel/) | Binding | [#10952](https://github.com/openhab/openhab-addons/pull/10952) |
| [**dbquery**](https://www.openhab.org/addons/bindings/dbquery/) | Binding | [#8780](https://github.com/openhab/openhab-addons/pull/8780) |
| [**deutschebahn**](https://www.openhab.org/addons/bindings/deutschebahn/) | Binding | [#11384](https://github.com/openhab/openhab-addons/pull/11384) |
| [**dominoswiss**](https://www.openhab.org/addons/bindings/dominoswiss/) | Binding | [#11585](https://github.com/openhab/openhab-addons/pull/11585) |
| [**ekey**](https://www.openhab.org/addons/bindings/ekey/) | Binding | [#10996](https://github.com/openhab/openhab-addons/pull/10996) |
| [**ipobserver**](https://www.openhab.org/addons/bindings/ipobserver/) | Binding | [#10567](https://github.com/openhab/openhab-addons/pull/10567) |
| [**mikrotik**](https://www.openhab.org/addons/bindings/mikrotik/) | Binding | [#10014](https://github.com/openhab/openhab-addons/pull/10014) |
| [**orbitbhyve**](https://www.openhab.org/addons/bindings/orbitbhyve/) | Binding | [#10426](https://github.com/openhab/openhab-addons/pull/10426) |
| [**proteusecometer**](https://www.openhab.org/addons/bindings/proteusecometer/) | Binding | [#11333](https://github.com/openhab/openhab-addons/pull/11333) |
| [**pushsafer**](https://www.openhab.org/addons/bindings/pushsafer/) | Binding | [#10790](https://github.com/openhab/openhab-addons/pull/10790) |
| [**renault**](https://www.openhab.org/addons/bindings/renault/) | Binding | [#11467](https://github.com/openhab/openhab-addons/pull/11467) |
| [**SNCF**](https://www.openhab.org/addons/bindings/SNCF/) | Binding | [#11607](https://github.com/openhab/openhab-addons/pull/11607) |
| [**souliss**](https://www.openhab.org/addons/bindings/souliss/) | Binding | [#11083](https://github.com/openhab/openhab-addons/pull/11083) |
| [**Tapocontrol**](https://www.openhab.org/addons/bindings/Tapocontrol/) | Binding | [#11111](https://github.com/openhab/openhab-addons/pull/11111) |
| [**Twitter**](https://www.openhab.org/addons/bindings/Twitter/) | Binding | [#10241](https://github.com/openhab/openhab-addons/pull/10241) |
| [**wolfsmartset**](https://www.openhab.org/addons/bindings/wolfsmartset/) | Binding | [#10751](https://github.com/openhab/openhab-addons/pull/10751) |
| [**jrubyscripting**](https://www.openhab.org/addons/automations/jrubyscripting/) | Automation | [#11538](https://github.com/openhab/openhab-addons/pull/11538) |

<a name="core-runtime">

The following improvements were made:

### Runtime

| Type | Issue | Change |
|-|-|-|
| | | |
| *Enhancements* | [2405](https://github.com/openhab/openhab-core/pull/2405) | Community Marketplace Add-on Service |
|  | [2428](https://github.com/openhab/openhab-core/pull/2428) | Add semantics to default system channel types |
|  | [2437](https://github.com/openhab/openhab-core/pull/2437) | Consistent ordering of entries in jsondb |
|  | [2456](https://github.com/openhab/openhab-core/pull/2456) |  Make ScriptLibraryWatcher accessible for other languages than JS |
|  | [2459](https://github.com/openhab/openhab-core/pull/2459) | Implement a listener for ScriptEngineFactory changes |
|  | [2477](https://github.com/openhab/openhab-core/pull/2477) | Refine Rest Auth config parameters |
|  | [2502](https://github.com/openhab/openhab-core/pull/2502) | ChartServlet bug fixes and improvements |
|  | [2519](https://github.com/openhab/openhab-core/pull/2519) | Add ser2net mDNS USB serial discovery |
|  | [2531](https://github.com/openhab/openhab-core/pull/2531) | Prevent shutdown of shared thread pool |
|  | [2533](https://github.com/openhab/openhab-core/pull/2533) | Align item endpoint with items endpoint |
|  | [2540](https://github.com/openhab/openhab-core/pull/2540) |  Log item name in warnings of ItemStateConditionHandler |
|  | [2547](https://github.com/openhab/openhab-core/pull/2547) | mDNS / UPnP discovery internationalization |
|  | [2549](https://github.com/openhab/openhab-core/pull/2549) | New exception class that incorporates support for internationalization |
|  | [2567](https://github.com/openhab/openhab-core/pull/2567) |  Add variable 'triggeringChannel' to DSL rules |
|  | [2570](https://github.com/openhab/openhab-core/pull/2570) | Add Timer.isCancelled() method |
|  | [2587](https://github.com/openhab/openhab-core/pull/2587) |  Add basic time-related classes for usage in script and rules |
| *Bug Fixes* | [2435](https://github.com/openhab/openhab-core/pull/2435) |  Allow UoM in 'ItemStateCondition' |
|  | [2470](https://github.com/openhab/openhab-core/pull/2470) |  Handle IP v6 in X-Forwarded-Host header |
|  | [2486](https://github.com/openhab/openhab-core/pull/2486) | Metrics improvements and fixes |
|  | [2493](https://github.com/openhab/openhab-core/pull/2493) | Prevent NSEE when there is no AddonService |
|  | [2508](https://github.com/openhab/openhab-core/pull/2508) | Fix add-on type inconsistencies |
|  | [2563](https://github.com/openhab/openhab-core/pull/2563) | Fix NPE in WatchQueueReader |
|  | [2577](https://github.com/openhab/openhab-core/pull/2577) | Fix IllegalStateException in IconServlet |
|  | [2579](https://github.com/openhab/openhab-core/pull/2579) | Fix ConcurrentModificationException in ExpiringUserSecurityContextCache |
|  | [2602](https://github.com/openhab/openhab-core/pull/2602) | Use Accept-Language header for locale in ConfigurableServiceResource |

<a name="uis">

### User Interfaces


<a name="addons">

### Add-ons


<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](https://www.openhab.org/docs/installation/openhabian.html) setup, the upgrade is quite easy. Regardless of if you are currently using the openHAB 2.5 or 3.x stable release or one of the latest 3.2.0 SNAPSHOT or milestone builds, switching to openHAB 3.2.0 stable is done in just a few steps:

1. Connect to the SSH command line and execute: `sudo openhabian-config`
2. When being asked, answer that you want to update.
3. Select the menu entry"03 - Install openHAB" option.

<a name="package-based-installations">

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 3.2.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=3.2.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=3.2.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 3.2.0 and its optional add-ons with:

```sh
sudo yum install openhab-3.2.0-1

## optional addons for offline installation ##
sudo yum install openhab-addons-3.2.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 3.x installation to version 3.2:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 3.2.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as an administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 3.2.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Air Quality Binding
Full refactoring of things and channels. Please read the updated documentation and start with new things.

#### DanfossAirUnit Binding
The channel 'manual_fan_speed' has been deprecated and replaced by channel 'manual_fan_step'. Items should be relinked to the new channel.

#### EnOcean Binding
The RockerSwitch channels do not longer react if two buttons of a rocker switch are pressed simultaneously. If needed, the new channel RockerSwitchAction can be used instead.

#### Homematic Binding
The DOUBLE_PRESSED trigger event was removed from the BUTTON channel. If needed, it can be replaced by a rule triggered by the SHORT_PRESSED event which employs a timer to check for double presses. 

#### Hunter Douglas (Luxaflex) PowerView Binding
Channel groups have been introduced for the PowerView Hub thing. Scene channels should be relinked to the new channels for channel group 'Scenes'.

#### IpCamera Binding
The URLs that serve the files have changed to now be on port 8080 and the serverPort config is no longer needed. Update any widget and rules if you have hard coded the URLs into them. 

#### LG webOS Binding
The type of the channels 'power', 'mute', 'volume' and 'mediaPlayer' was updated. You may need to remove and create again your things in case your things were previously created using UI and you want to use one of these channels.

#### Miele Binding
The temperature channels have been converted from Number to Number:Temperature.

The channels 'state', 'program' and 'phase' are improved with better and possibly localized texts. Rules should use the new channels 'rawState', 'rawProgram' and 'rawPhase' for reliability. Please see the binding documentation for details.

#### RFXCOM Binding
Lighting4 default command ids are deprecated and will be removed in a future version. You must specify command ids in the thing configuration for Lighting4 devices.

#### Sager Weathercaster Binding
The type of the channels 'pressure', 'temperature' and 'wind-angle' was updated. You may need to remove and create again your things in case your things were previously created using UI and you want to use one of these channels.

#### Sony Projector Binding
The type of the channel 'power' was updated. You may need to remove and create again your things in case your things were previously created using UI and you want to use this channel.
