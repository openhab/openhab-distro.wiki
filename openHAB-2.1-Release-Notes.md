This page is meant for all openHAB contributors to aggregate all relevant information for the next official release.
The official release notes will then take the content of this page as the main input.

Note that the structure isn't yet defined, any suggestions on what sections we should have here are welcome.

## New and Noteworthy

t.b.d.: What are the major changes in comparison to 2.0, etc.

### New Add-ons 

The following add-ons are newly introduced with the 2.1 release:

* [#3653](https://github.com/eclipse/smarthome/pull/3653) - IKEA Trådfri Binding
* [#2134](https://github.com/openhab/openhab2-addons/pull/2134) - BigAss Fan Binding
* [#2085](https://github.com/openhab/openhab2-addons/pull/2085) - OneBusAway Binding
* [#2035](https://github.com/openhab/openhab2-addons/pull/2035) - D-Link Smart Home Binding
* [#2009](https://github.com/openhab/openhab2-addons/pull/2009) - SleepIQ Binding
* [#1812](https://github.com/openhab/openhab2-addons/pull/1812) - ZoneMinder Binding
* [#1738](https://github.com/openhab/openhab2-addons/pull/1738) - AirQuality Binding
* [#1703](https://github.com/openhab/openhab2-addons/pull/1703) - Tankerkönig Binding
* [#1589](https://github.com/openhab/openhab2-addons/pull/1589) - Niko Home Control Binding
* [#1573](https://github.com/openhab/openhab2-addons/pull/1573) - Synop Message Analyzer Binding
* [#1543](https://github.com/openhab/openhab2-addons/pull/1543) - SenseBox Binding
* [#1535](https://github.com/openhab/openhab2-addons/pull/1535) - Windcentrale Binding
* [#1367](https://github.com/openhab/openhab2-addons/pull/1367) - Gardena Binding
* [#1329](https://github.com/openhab/openhab2-addons/pull/1329) - Folding@home Binding
* [#1252](https://github.com/openhab/openhab2-addons/pull/1252) - Atlona PRO3 Binding
* [#1242](https://github.com/openhab/openhab2-addons/pull/1242) - LG TVs serial Binding
* [#1202](https://github.com/openhab/openhab2-addons/pull/1202) - Bosch Indego Connect Binding
* [#1202](https://github.com/openhab/openhab2-addons/pull/1202) - Bosch Indego Connect Binding
* [zigbee#1](https://github.com/openhab/org.openhab.binding.zigbee/pull/1) - ZigBee Binding

### Enhancements:
* [#2330](https://github.com/openhab/openhab2-addons/pull/2330) - [RFXCOM] Add support for UV sensors (@mjagdis)
* [#2329](https://github.com/openhab/openhab2-addons/pull/2329) - [RFXCOM] Support all data from wind sensors (@mjagdis)
* [#2328](https://github.com/openhab/openhab2-addons/pull/2328) - [RFXCOM] Enhance Somfy RTS support (@mjagdis)
* [#2311](https://github.com/openhab/openhab2-addons/pull/2311) - [globalcache] Implement bi-directional support for serial devices (@mhilbush)
* [#2307](https://github.com/openhab/openhab2-addons/pull/2307) - Tesla : Move Event Stream to a separate Thread to speed up processing… (@kgoderis)
* [#2260](https://github.com/openhab/openhab2-addons/pull/2260) - [RFXCOM] Add chime devices (@mjagdis)
* [#2211](https://github.com/openhab/openhab2-addons/pull/2211) - Z-Way: Update Z-Way library and add new device types (@pathec)
* [#2189](https://github.com/openhab/openhab2-addons/pull/2189) - VoiceRSS TTS: add support for AAC format (@lolodomo)
* [#2181](https://github.com/openhab/openhab2-addons/pull/2181) - Update ImperiHome binding (@pdegeus)
* [#2171](https://github.com/openhab/openhab2-addons/pull/2171) - VoiceRSS TTS: add support for OGG format (@lolodomo)
* [#2164](https://github.com/openhab/openhab2-addons/pull/2164) - Freebox binding: add audio sink for AirPlay devices (@lolodomo)
* [#2135](https://github.com/openhab/openhab2-addons/pull/2135) - 1974 Russound Discovery (@tmrobert8)
* [#2130](https://github.com/openhab/openhab2-addons/pull/2130) - [squeezebox] Add duration channel for now playing track (@mhilbush)
* [#2112](https://github.com/openhab/openhab2-addons/pull/2112) - Freebox binding: hotfix for compatibility with firmware 3.4.0 (@lolodomo)
* [#2084](https://github.com/openhab/openhab2-addons/pull/2084) - [kodi] Added channels for opening PVR TV or Radio streams (@cweitkamp)
* [#2070](https://github.com/openhab/openhab2-addons/pull/2070) - Harmony Binding improvements (@wborn)
* [#2063](https://github.com/openhab/openhab2-addons/pull/2063) - [Tesla] Support for not persisting Tesla credentials (@ngrodum)

### Bugfixes:

* [#2385](https://github.com/openhab/openhab2-addons/pull/2385) - [Milight] Prevent listing non Milight bridge devices in the discovery. (@davidgraeff)
* [#2362](https://github.com/openhab/openhab2-addons/pull/2362) - [RFXCOM] Fix chill temperature (@mjagdis)
* [#2338](https://github.com/openhab/openhab2-addons/pull/2338) - [milight] Fix brightness and colour temperature for V3 white bulbs (@MikeJMajor)
* [#2326](https://github.com/openhab/openhab2-addons/pull/2326) - [RFXCOM] Corrected the discovery of new devices (@martinvw)
* [#2313](https://github.com/openhab/openhab2-addons/pull/2313) - [DSCAlarm] Various Fixes and Enhancements (@RSStephens)
* [#2303](https://github.com/openhab/openhab2-addons/pull/2303) - [Kodi] Fix audio sink (#2301) (@andreasreinhardt)
* [#2221](https://github.com/openhab/openhab2-addons/pull/2221) - Homematic: NPE if a system variable is present in homegear (fixes #1437) (@falkena)

## Upgrade Process

### Package-based Installations

#### APT

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs].(http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 2.1.0 and it's optional addons with:

```sh
sudo apt-get install openhab2=2.1.0-1

## optional addons for offline installation ##
sudo apt-get install openhab2-addons=2.1.0-1
sudo apt-get install openhab2-addons-legacy=2.1.0-1
```

#### RPM

openHAB is also now distributed in RPM packages for systems that use *systemd* service manager. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 2.1.0 and it's optional addons with:

```sh
sudo yum install openhab2-2.1.0

## optional addons for offline installation ##
sudo yum install openhab2-addons-2.1.0
sudo yum install openhab2-addons-legacy-2.1.0
```

### Manual Installations

There are scripts available that let you update your 2.0 installation to version 2.1.
t.b.c.

### Breaking Changes that Require Manual Interaction after the Upgrade

#### General Changes

* Group Items without a base type no longer receive state updates. If you rely on such events (e.g. because you react on it in rules), you will need to add a type information, i.e. instead of `Group MyLights`, you should define `Group:Switch MyLights`. [Here](https://github.com/eclipse/smarthome/issues/3622) is some more technical background about it.

#### [Astro Binding](http://docs.openhab.org/addons/bindings/astro/readme.html)

The `altitude` configuration parameter [has been removed](https://github.com/eclipse/smarthome/issues/3710) as the altitude can now be specified as a third segment in the `geolocation` parameter. If you have specified your sun and moon through things-files, please update them accordingly.

#### [Vitotronic Binding](http://docs.openhab.org/addons/bindings/vitotronic/readme.html)

Additional features for Vitodens 300-W (Vscot01/KM protocol) [were added](https://github.com/openhab/openhab2-addons/pull/2016).
For this the new thing `gasburner` was added and some housekeeping on the channel names was done:
* `outsite_temp` -> `outside_temp` (typo corrected)
* `pelletburner:power` -> `pelletburner:powerlevel` (for consitent naming with other energy source´s powerlevel)
* `party_temp` -> `party_temp_setpoint` (to make clear this channel is rw to set a target temp)
* `save_temp` -> `save_temp_setpoint` (to make clear this channel is rw to set a target temp)

Please consider the changed channel names in your installation when upgrading from 2.0.
