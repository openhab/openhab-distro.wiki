This page is meant for all openHAB contributors to aggregate all relevant information for the next official release.
The official release notes will then take the content of this page as the main input.

Note that the structure isn't yet defined, any suggestions on what sections we should have here are welcome.

## New and Noteworthy

t.b.d.: What are the major changes in comparison to 2.0, etc.

### New Add-ons 

list of all new bindings and other addons that didn't exist in 2.0

## Upgrade Process

### Breaking Changes that require manual interaction after upgrade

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
