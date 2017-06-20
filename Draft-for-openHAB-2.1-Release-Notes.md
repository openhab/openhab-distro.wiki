This page is meant for all openHAB contributors to aggregate all relevant information for the next official release.
The official release notes will then take the content of this page as the main input.

Note that the structure isn't yet defined, any suggestions on what sections we should have here are welcome.

## New and Noteworthy

t.b.d.: What are the major changes in comparison to 2.0, etc.

### New Add-ons 

list of all new bindings and other addons that didn't exist in 2.0

## Upgrade Process

### Breaking Changes that require manual interaction after upgrade

#### Vitotronic Binding

Additional features for Vitodens 300-W (Vscot01/KM protocol) were added.
For this the new thing `gasburner` was added and some housekeeping on the channel names was done:
* `outsite_temp` -> `outside_temp` (typo corrected)
* `pelletburner:power` -> `pelletburner:powerlevel` (for consitent naming with other energy source´s powerlevel)
* `party_temp` -> `party_temp_setpoint` (to make clear this channel is rw to set a target temp)
* `save_temp` -> `save_temp_setpoint` (to make clear this channel is rw to set a target temp)

Please consider the changed channel names in your installation when updrading from openhab 2.0 to 2.1.

see https://github.com/openhab/openhab2-addons/pull/2016