This page is meant for all openHAB contributors to aggregate all relevant information for the next official release.
The official release notes will then take the content of this page as the main input.

Note that the structure isn't yet defined, any suggestions on what sections we should have here are welcome.

## New and Noteworthy

t.b.d.: What are the major changes in comparison to 2.1, etc.

### New Add-ons 

The following add-ons are newly introduced with the 2.2 release:

## Upgrade Process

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

### Breaking Changes that Require Manual Interaction after the Upgrade

#### General Changes

#### [Vitotronic Binding](http://docs.openhab.org/addons/bindings/vitotronic/readme.html)

Additional features for Vitodens 300-W (Vscot01/KM protocol) [were added](https://github.com/openhab/openhab2-addons/pull/2016).
For this the new thing `gasburner` was added and some housekeeping on the channel names was done:
* `outsite_temp` -> `outside_temp` (typo corrected)
* `pelletburner:power` -> `pelletburner:powerlevel` (for consitent naming with other energy source´s powerlevel)
* `party_temp` -> `party_temp_setpoint` (to make clear this channel is rw to set a target temp)
* `save_temp` -> `save_temp_setpoint` (to make clear this channel is rw to set a target temp)

Please consider the changed channel names in your installation when upgrading.
