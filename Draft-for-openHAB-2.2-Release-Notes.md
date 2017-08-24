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

#### Network binding
We have added a lot of features to this binding lately, like
ARP ping, an iOS specific presence detection and tackled the issue with missing
access rights for the DHCP part.
The former design was unfortunately not good
enough and we had to split the former "device" Thing into "pingdevice" and
"servicedevice". The following configuration went from Things to the binding configuration:

* use_system_ping: We actually do not recommend to change this new binding configuration.
  We auto-detect what your system is capable of.

#### General Changes

#### [Keba Binding](http://docs.openhab.org/addons/bindings/keba/readme.html)

t.b.d.
