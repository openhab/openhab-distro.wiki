## New and Noteworthy

The openHAB 2.2 release contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons.
You can find the most relevant ones listed in detail below.
Besides many interesting [new bindings](#addons) (e.g. integration to Loxone, LG TVs and iCloud), there are many exciting tools around setup and administration: The new [Home Builder interface](https://docs.openhab.org/configuration/homebuilder.html) enables newbies to easily generate initial item and sitemap files to start from. All textual configuration is as comfortable as never before through the [VS Code Extension](https://docs.openhab.org/configuration/editors.html#openhab-vscode), which now supports syntax checking, content assist and a lot more and which is now the official replacement of the previous "Designer".
Last but not least, there are now backup, restore and update scripts available for Linux, MacOS and Windows likewise.

##### Quick links:

* Notes about the [Core runtime](#core-runtime)
* Notes about the [Add-ons](#addons)
* Upgrade Process for [openHABian](#openhabian), [APT](#package-based-installations), [RPM](#rpm), [Manual Installations](#manual-installations)
* [Breaking Changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade) that require manual interaction after the upgrade.

## Relevant Changes

<a name="core-runtime">

### Core Runtime

##### Enhancements
 - [#220](https://www.github.com/openhab/openhab-core/issues/220) - Updated to new openHAB logo
 - [#609](https://www.github.com/openhab/openhab-distro/issues/609) - Added home builder to standard package
 - [#507](https://www.github.com/openhab/openhab-distro/issues/507) - Backup and restore scripts for Linux/MacOS
 - [#512](https://www.github.com/openhab/openhab-distro/issues/512) - Backup script for Windows
 - [#593](https://www.github.com/openhab/openhab-distro/issues/593) - Formatted the demo / example files
 - [#594](https://www.github.com/openhab/openhab-distro/issues/594) - Increased thread pool sizes
 - [#608](https://www.github.com/openhab/openhab-distro/issues/608) - Reduced scan frequency of FileInstall and increased its start level
 - [#473](https://www.github.com/openhab/openhab-distro/issues/473) - Upgrade script for Windows
 - [#570](https://www.github.com/openhab/openhab-distro/issues/570) - Upgrade to Karaf 4.1.3 and Jetty 9.3.22
 - [#185](https://www.github.com/openhab/openhab-core/issues/185) - Added support for dashboard links to external services.
 - [#217](https://www.github.com/openhab/openhab-core/issues/217) - Dashboard internationalization
 - [#256](https://www.github.com/openhab/openhab-core/issues/256) - Improved the feature installation logic
 - [#4291](https://www.github.com/eclipse/smarthome/issues/4291) - Charts Enhancements: Themes, DPI, legend hiding
 - [#1854](https://www.github.com/eclipse/smarthome/issues/1854) - Added sumSince method in scripts/rules
 - [#4462](https://www.github.com/eclipse/smarthome/issues/4462) - Enhanced rule interpretation error messages
 - [#4148](https://www.github.com/eclipse/smarthome/issues/4148) - Exposed a Language Server
 - [#3930](https://www.github.com/eclipse/smarthome/issues/3930) - Implemented option to choose default network interface
 - [#4439](https://www.github.com/eclipse/smarthome/issues/4439) - Improved scale transformation service
 - [#4379](https://www.github.com/eclipse/smarthome/issues/4379) - JsonPath transformation service now complies with the contract
 - [#3001](https://www.github.com/eclipse/smarthome/issues/3001) - Provided a trigger for thing Online/Offline status in rules.
 - [#4414](https://www.github.com/eclipse/smarthome/issues/4414) - Redesigned volume icon
 - [#4197](https://www.github.com/eclipse/smarthome/issues/4197) - TTS voice selection now done using locale matching based on RFC 4647
##### Bug Fixes
 - [#4380](https://www.github.com/eclipse/smarthome/issues/4380) - Charts: Explicitly close the image output-stream to avoid resource leaks
 - [#3752](https://www.github.com/eclipse/smarthome/issues/3752) - Added Composite Jobs for range events if scheduled at same instant
 - [#4051](https://www.github.com/eclipse/smarthome/issues/4051) - Added support for URIs with user info but no password for the ProxyServlet
 - [#3855](https://www.github.com/eclipse/smarthome/issues/3855) - Allow JSR223 scripts with same name in different directories
 - [#2080](https://www.github.com/eclipse/smarthome/issues/2080) - avoid NPE if default TTS cannot be found
 - [#3795](https://www.github.com/eclipse/smarthome/issues/3795) - Break circle dependencies in GroupItem members
 - [#4524](https://www.github.com/eclipse/smarthome/issues/4524) - Improved error handling in ChartServlet
 - [#3832](https://www.github.com/eclipse/smarthome/issues/3832) - Script/rules now gracefully handle null return values
 - [#1846](https://www.github.com/eclipse/smarthome/issues/1846) - Set correct percent value for Rollershutter item

<a name="addons">

### Add-ons 

The following add-ons are newly introduced with the 2.2 release:

* [Pushbullet Action](https://docs.openhab.org/addons/actions/pushbullet/readme.html)
* [cm11a Binding](https://docs.openhab.org/addons/bindings/cm11a/readme.html)
* [DMX Binding](https://docs.openhab.org/addons/bindings/dmx/readme.html)
* [Feican Binding](https://docs.openhab.org/addons/bindings/feican/readme.html)
* [iCloud Binding](https://docs.openhab.org/addons/bindings/icloud/readme.html)
* [Jeelink Binding](https://docs.openhab.org/addons/bindings/jeelink/readme.html)
* [LG webOS Binding](https://docs.openhab.org/addons/bindings/lgwebos/readme.html)
* [LIRC Binding](https://docs.openhab.org/addons/bindings/lirc/readme.html)
* [Loxone Binding](https://docs.openhab.org/addons/bindings/loxone/readme.html)
* [Nest Binding](https://docs.openhab.org/addons/bindings/nest/readme.html)
* [Plugwise Binding](https://docs.openhab.org/addons/bindings/plugwise/readme.html)
* [RegoHeatPump Binding](https://docs.openhab.org/addons/bindings/regoheatpump/readme.html)
* [RotelRa1x Binding](https://docs.openhab.org/addons/bindings/rotelra1x/readme.html)
* [Serial Button Binding](https://docs.openhab.org/addons/bindings/serialbutton/readme.html)
* [TP-Link Smart Home Binding](https://docs.openhab.org/addons/bindings/tplinksmarthome/readme.html)
* [WeatherUnderground Binding](https://docs.openhab.org/addons/bindings/weatherunderground/readme.html)
* [Home Builder](https://docs.openhab.org/configuration/homebuilder.html)

The following changes were done on existing 2.x add-ons:

#### Paper UI

##### Enhancements
- [#3782](https://www.github.com/eclipse/smarthome/issues/3782) - Reworked bindings list view & binding detail view
- [#3755](https://www.github.com/eclipse/smarthome/issues/3755) - Added options for language & regional settings
- [#4256](https://www.github.com/eclipse/smarthome/issues/4256) - Added time zone configuration option
- [#4568](https://www.github.com/eclipse/smarthome/issues/4568) - Introduced config option provider for serial ports
##### Bug Fixes
- [#3731](https://www.github.com/eclipse/smarthome/issues/3731) - Performance improvements on control page
- [#4340](https://www.github.com/eclipse/smarthome/issues/4340) - Added rollershutter group type
- [#4120](https://www.github.com/eclipse/smarthome/issues/4120) - Allow negative integer input for parameters with default pattern
- [#3968](https://www.github.com/eclipse/smarthome/issues/3968) - Prevent duplicate things during digest cycle

#### Basic UI

##### Enhancements
- [#4336](https://www.github.com/eclipse/smarthome/issues/4336) -  Use chart themes in UI themes
 - [#4338](https://www.github.com/eclipse/smarthome/issues/4338) - Internationalization support
 - [#4386](https://www.github.com/eclipse/smarthome/issues/4386) - Support for HTTP live streams
##### Bug Fixes
 - [#3749](https://www.github.com/eclipse/smarthome/issues/3749) - Escape HTML characters
 - [#4534](https://www.github.com/eclipse/smarthome/issues/4534) - Fixed refresh of hidden/visible image/chart
 - [#3958](https://www.github.com/eclipse/smarthome/issues/3958) - Set widget value regardless of whether or not visibility has changed
 - [#3846](https://www.github.com/eclipse/smarthome/issues/3846) - Reload page if sitemap has been changed

#### HABPanel

##### Enhancements
- [#225](https://github.com/openhab/org.openhab.ui.habpanel/pull/225) - Community widget gallery
- [#210](https://github.com/openhab/org.openhab.ui.habpanel/pull/210) - New Selection widget
- [#202](https://github.com/openhab/org.openhab.ui.habpanel/pull/202) - Import widgets from a GitHub repository
- [#233](https://github.com/openhab/org.openhab.ui.habpanel/pull/233) - New openHAB logo and meta tags for iOS Safari
- [#215](https://github.com/openhab/org.openhab.ui.habpanel/pull/215) - Add header & drawer display options
- [#251](https://github.com/openhab/org.openhab.ui.habpanel/pull/251) - Include all data in raw local panel configuration editor
- [#207](https://github.com/openhab/org.openhab.ui.habpanel/pull/207) - Item picker: icons for item types
- [#197](https://github.com/openhab/org.openhab.ui.habpanel/pull/197) - Icon picker: allow custom icons or custom URLs
- [#204](https://github.com/openhab/org.openhab.ui.habpanel/pull/204) - Experimental: custom widgets for main menu tile
- [#216](https://github.com/openhab/org.openhab.ui.habpanel/pull/216) - Experimental: custom widgets for drawer and headers
- [#250](https://github.com/openhab/org.openhab.ui.habpanel/pull/250) - Experimental: option to hide dashboard from side drawer menu
- [#199](https://github.com/openhab/org.openhab.ui.habpanel/pull/199) - Experimental: new dashboard options - mobile mode, row height
- [#226](https://github.com/openhab/org.openhab.ui.habpanel/pull/226) - Chart widget: send "Theme" parameter for "default" charts
- [#229](https://github.com/openhab/org.openhab.ui.habpanel/pull/229) - Chart widget: add "Show legend" option for "default" charts
- [#205](https://github.com/openhab/org.openhab.ui.habpanel/pull/205) - Frame widget: refresh option
- [#208](https://github.com/openhab/org.openhab.ui.habpanel/pull/208) - Image widget: accept Image items
- [#228](https://github.com/openhab/org.openhab.ui.habpanel/pull/228) - Image widget: make the background color configurable
- [#206](https://github.com/openhab/org.openhab.ui.habpanel/pull/206) - Timeline widget: refresh automatically
##### Bug Fixes
- [#214](https://github.com/openhab/org.openhab.ui.habpanel/pull/214) - Improve the initial rendering of several widgets
- [#250](https://github.com/openhab/org.openhab.ui.habpanel/pull/250) - Improve the dashboard settings saving mechanism
- [#217](https://github.com/openhab/org.openhab.ui.habpanel/pull/217) - Don't wrap long dates in drawer
- [#195](https://github.com/openhab/org.openhab.ui.habpanel/pull/195) - Dummy widget: use raw state for icon
- [#227](https://github.com/openhab/org.openhab.ui.habpanel/pull/227) - Frame widget: fix for query strings
- [#239](https://github.com/openhab/org.openhab.ui.habpanel/pull/239) - Image/frame widgets: autorefresh fixes, optional cache busting
- [#213](https://github.com/openhab/org.openhab.ui.habpanel/pull/213) - Knob widget: fix options initialization and improve labels
- [#249](https://github.com/openhab/org.openhab.ui.habpanel/pull/249) - Knob widget: fix range settings and default text color
- [#220](https://github.com/openhab/org.openhab.ui.habpanel/pull/220) - Selection widget: display label of selected choice if provided
- [#218](https://github.com/openhab/org.openhab.ui.habpanel/pull/218) - Slider widget: display slider even if it has an invalid value
- [#248](https://github.com/openhab/org.openhab.ui.habpanel/pull/248) - Template widget: refresh upon modal rendered
- [#203](https://github.com/openhab/org.openhab.ui.habpanel/pull/203) - Timeline widget: fill last partition & better tick format for 2M/4M periods
- [#194](https://github.com/openhab/org.openhab.ui.habpanel/pull/194) - Timeline widget: auto scale tick format

### 2.x Addons

#### AllPlay Binding

##### Enhancements

 - [#2688](https://github.com/openhab/openhab2-addons/pull/2688) -  Added support for zone (multiroom) creation and deletion

#### Astro Binding

##### Enhancements

 - [#3725](https://www.github.com/eclipse/smarthome/issues/3725) - Background discovery for location changes

##### Bug Fixes
 - [#3807](https://www.github.com/eclipse/smarthome/issues/3807) -  Fixed invalid event creation
 - [#3811](https://www.github.com/eclipse/smarthome/issues/3811) -  Tidied up set of scheduled futures
 - [#4061](https://www.github.com/eclipse/smarthome/issues/4061) - Fixed applying earliest and latest config on channel
 - [#4131](https://www.github.com/eclipse/smarthome/issues/4131) - Schedule Jobs 30sec after midnight to ensure to be on the next…
 - [#4158](https://www.github.com/eclipse/smarthome/issues/4158) - Fixed sun phase calculation 
 - [#4437](https://www.github.com/eclipse/smarthome/issues/4437) - Use float formatting instead of int for distances on channels
 - [#3746](https://www.github.com/eclipse/smarthome/issues/3746) - Synchronous execution of Astro Startup Jobs

#### AVM FRITZ! Binding

##### Enhancements

 - [#2774](https://github.com/openhab/openhab2-addons/pull/2774) -  Added support for new FRITZ!DECT 301 device

#### Chromecast Binding

##### Enhancements

 - [#2097](https://github.com/openhab/openhab2-addons/pull/2097) -  Expose metadata from media status

#### CometVisu UI

##### Enhancements

 - [#2536](https://github.com/openhab/openhab2-addons/pull/2536) -  Added feature to Auto-install CometVisu-Client

#### CoolMasterNet Binding

##### Bug Fixes

 - [#2790](https://github.com/openhab/openhab2-addons/pull/2790) -  fixed binding startup error

#### Gardena Binding

##### Enhancements

 - [#2494](https://github.com/openhab/openhab2-addons/pull/2494) -  Added support for Smart Pressure Pump

#### Harmony Hub Binding

##### Enhancements

 - [#2678](https://github.com/openhab/openhab2-addons/pull/2678) -  Added trigger channels for activity starting and activity started events from the hub

#### HD PowerView Binding

##### Bug Fixes

 - [#2521](https://github.com/openhab/openhab2-addons/pull/2521) -  Fix configuration to use String for id

#### Homematic Binding

##### Enhancements

 - [#2554](https://github.com/openhab/openhab2-addons/pull/2554) -  Added support for Homematic IP blind actuator

##### Bug Fixes

 - [#2932](https://github.com/openhab/openhab2-addons/pull/2932) -  Don't cache data points of reconfigurable channels
 - [#2785](https://github.com/openhab/openhab2-addons/pull/2785) -  Fixed connection tracker timeout for CCU1

#### Hue-emulation

##### Enhancements

 - [#2145](https://github.com/openhab/openhab2-addons/pull/2145) -  Added support for Google Home

#### Keba Binding

As of 2.2 the Keba binding supports all P20 and P30 variations of the Keba EV Charging stations. In doing so the supported Thing type changed from "kecontactp20" to "kecontact", and users should therefore alter their .things definition files.

#### Kodi Binding

##### Enhancements

 - [#2304](https://github.com/openhab/openhab2-addons/pull/2304) -  Add channels for fan art and thumbnail

#### LIFX Binding

##### Enhancements

- [#4231](https://www.github.com/eclipse/smarthome/issues/4231) - Added optional host configuration parameter
- [#4448](https://www.github.com/eclipse/smarthome/issues/4448) - Updated supported products
- [#3816](https://www.github.com/eclipse/smarthome/issues/3816) - Update ThingStatus at most once a second
- [#3324](https://www.github.com/eclipse/smarthome/issues/3324) - Added further LIFX properties

##### Bug Fixes

- [#3772](https://www.github.com/eclipse/smarthome/issues/3772) - Fixed powerOnBrightness is ignored when empty in the things file

#### Lutron Binding

##### Enhancements

 - [#2846](https://github.com/openhab/openhab2-addons/pull/2846) -  Adding RadioRA Classic support

#### MiHome Binding

##### Enhancements

 - [#2704](https://github.com/openhab/openhab2-addons/pull/2704) -  add new channel for smoke sensor
 - [#2487](https://github.com/openhab/openhab2-addons/pull/2487) -  Added support for Aqara Door/Window & Aqara Temperature, Humidity and Pressure sensors
 - [#2528](https://github.com/openhab/openhab2-addons/pull/2528) -  Added support for Aqara Switch
 - [#2657](https://github.com/openhab/openhab2-addons/pull/2657) -  Xiaomi Water Leak sensor and Aqara motion sensor support.

#### Netatmo Binding

##### Enhancements

 - [#2561](https://github.com/openhab/openhab2-addons/pull/2561) -  Added new channels for NAModule4

The binding has been largely updated and enhanced with the support of new devices like the Welcome camera.
You will have to update your thing definition (or re-create them if you are using Paper UI) because few parameters have been renamed like for example "equipmentId" renamed into "id".

##### Bug Fixes

 - [#2682](https://github.com/openhab/openhab2-addons/pull/2682) -  Global review of Binding to integrate Welcome Camera

#### Network Binding

The binding has been enhanced with many new features like
ARP ping, an iOS specific presence detection and correct access rights for DHCP.
The former "device" Thing has been split into "pingdevice" and
"servicedevice". The following configuration is now a binding configuration:

* use_system_ping: It is not recommended to change this configuration, but rather rely on the auto-detection.

#### Onkyo Binding

##### Enhancements

 - [#2762](https://github.com/openhab/openhab2-addons/pull/2762) -  Added support for TX-NR737

#### PioneerAvr Binding

##### Enhancements

 - [#2540](https://github.com/openhab/openhab2-addons/pull/2540) -  Zone2 / Zone3 / HDZone Volume Control

#### RFXCOM Binding

##### Enhancements

 - [#2511](https://github.com/openhab/openhab2-addons/pull/2511) -  Added support for BBQ temperature sensors
 - [#2689](https://github.com/openhab/openhab2-addons/pull/2689) -  Allow Rfy things to send on venetian blind channels.

##### Bug Fixes

 - [#2433](https://github.com/openhab/openhab2-addons/pull/2433) -  Corrected timeout bug for TCP connected bridges
 - [#2507](https://github.com/openhab/openhab2-addons/pull/2507) -  Added missing temperature and chill temperature for Wind devices

#### SamsungTV Binding

##### Enhancements

 - [#2357](https://github.com/openhab/openhab2-addons/pull/2357) -  Added support for manual configured tv

#### Silvercrest Binding

##### Enhancements

 - [#1954](https://github.com/openhab/openhab2-addons/pull/1954) -  Added support for Easy Home

#### Sonos Binding

##### Enhancements

 - [#4429](https://www.github.com/eclipse/smarthome/issues/4429) - Added support for Sonos One player
 - [#3740](https://www.github.com/eclipse/smarthome/issues/3740) - Added new channel clearqueue
 - [#3800](https://www.github.com/eclipse/smarthome/issues/3800) - Added state description on few channels
 - [#3940](https://www.github.com/eclipse/smarthome/issues/3940) - Handle Google Play Music radio
 - [#4229](https://www.github.com/eclipse/smarthome/issues/4229) - Play TuneIn by a station id
 - [#3964](https://www.github.com/eclipse/smarthome/issues/3964) - Added further properties

##### Bug Fixes

 - [#3883](https://www.github.com/eclipse/smarthome/issues/3883) - Fixed bug with notification timeout handling
 - [#4415](https://www.github.com/eclipse/smarthome/issues/4415) - Fixed discovery for old Sonos ZP80 and ZP100
 - [#4500](https://www.github.com/eclipse/smarthome/issues/4500) - Optimized cover art download
 - [#3808](https://www.github.com/eclipse/smarthome/issues/3808) - Improved notification timeout handling

#### Squeezebox Binding

##### Enhancements

 - [#2479](https://github.com/openhab/openhab2-addons/pull/2479) -  Add support for LMS authentication

#### TRADFRI Binding

##### Enhancements

 - [#4271](https://www.github.com/eclipse/smarthome/issues/4271) -  Added support for RGB bulbs
 - [#4366](https://www.github.com/eclipse/smarthome/issues/4366) -  Added FLOALT panels
 - [#4373](https://www.github.com/eclipse/smarthome/issues/4373) -  Added support for remote controller and motion sensor devices

##### Bug Fixes

 - [#3895](https://www.github.com/eclipse/smarthome/issues/3895) -  Avoid NPE while handling INCREASE/DECREASE commands
 - [#4351](https://www.github.com/eclipse/smarthome/issues/4351) -  Fixed bug in color space conversion
 - [#4344](https://www.github.com/eclipse/smarthome/issues/4344) -  Fixed color light bug when brightness is less than 2%
 - [#4530](https://www.github.com/eclipse/smarthome/issues/4530) - various lifecycle improvements and fixes

#### WiFiLED Binding

##### Bug Fixes

 - [#2493](https://github.com/openhab/openhab2-addons/pull/2493) -  Fix HIGH CPU during fading during transitions

#### Zigbee Binding

##### Enhancements

 - [#35](https://github.com/openhab/org.openhab.binding.zigbee/pull/35) - Add Ember dongle firmware update support
 - [#56](https://github.com/openhab/org.openhab.binding.zigbee/pull/56) - Add IAS Sensors and Occupancy Sensor
 - [#21](https://github.com/openhab/org.openhab.binding.zigbee/pull/21) - Add option to configure Ember baud rate
 - [#40](https://github.com/openhab/org.openhab.binding.zigbee/pull/40) - Add OTA Firmware update to ZigBee thing
 - [#28](https://github.com/openhab/org.openhab.binding.zigbee/pull/28) - Add Telegesis dongle and Telegesis firmware update
 - [#52](https://github.com/openhab/org.openhab.binding.zigbee/pull/52) - Add Telegesis support for IAS cluster and update temperature converter
 - [#51](https://github.com/openhab/org.openhab.binding.zigbee/pull/51) - Adds refactoring to avoid duplicate nodes when the network address changes

#### ZWave Binding

##### Enhancements

 - [#738](https://github.com/openhab/org.openhab.binding.zwave/pull/738) - Add ThermostatMode BOOST
 - [#747](https://github.com/openhab/org.openhab.binding.zwave/pull/747) - Added serial-port context to config parameter

##### Bug Fixes

 - [#758](https://github.com/openhab/org.openhab.binding.zwave/pull/758) - Avoid NPE during Thing update

The following changes were done on existing openHAB 1.x add-ons:

#### Anel Binding

##### Enhancements

 - [#5264](https://github.com/openhab/openhab1-addons/pull/5264) -  Compatibility with Anel Firmware 6.1.

#### Bticino Binding

##### Enhancements

 - [#5352](https://github.com/openhab/openhab1-addons/pull/5352) -  Added support to OpenWebNet password to bticino binding.

#### CalDav Binding

##### Bug Fixes

 - [#5274](https://github.com/openhab/openhab1-addons/pull/5274) -  Fix problem with resource paths containing curly braces.

#### Cardio 2é Binding

##### Enhancements

 - [#5151](https://github.com/openhab/openhab1-addons/pull/5151) -  Added config file and registered in POM.xml

#### Denon Binding

##### Enhancements

 - [#5342](https://github.com/openhab/openhab1-addons/pull/5342) -  Send commands over telnet connection + several other improvements

##### Bug Fixes

 - [#5258](https://github.com/openhab/openhab1-addons/pull/5258) -  Protect against null values in secondary zone information.

#### DynamoDB Persistance

##### Enhancements

 - [#5333](https://github.com/openhab/openhab1-addons/pull/5333) -  DynamoDB SDK update 1.11.213

#### eBUS Binding

##### Bug Fixes

 - [#5271](https://github.com/openhab/openhab1-addons/pull/5271) -  Fix escaping issue if slave CRC is 0xAA

#### Epson Projector Binding

##### Enhancements

 - [#5307](https://github.com/openhab/openhab1-addons/pull/5307) -  Add additional ColorMode and AspectRatio values (from 5030UB projector)
 - [#5339](https://github.com/openhab/openhab1-addons/pull/5339) -  Fixed logging

#### Fritzbox TR064 Binding 

##### Enhancements

 - [#5295](https://github.com/openhab/openhab1-addons/pull/5295) -  add items for dsl/wan statistics (#5221)
 - [#5296](https://github.com/openhab/openhab1-addons/pull/5296) -  get wan ip from external router (#5283)
 - [#5385](https://github.com/openhab/openhab1-addons/pull/5385) -  reduced logging level as we already log success/failure anyhow

#### HTTP Binding

##### Enhancements

 - [#5270](https://github.com/openhab/openhab1-addons/pull/5270) -  Don't log an error when the "format" configuration setting is found

##### Bug Fixes

 - [#5297](https://github.com/openhab/openhab1-addons/pull/5297) -  Add transformation support for POST

#### InfluxDB Persistance

##### Bug Fixes

 - [#5239](https://github.com/openhab/openhab1-addons/pull/5239) -  fix state type calculation of group items

#### JDBC Persistence

##### Enhancements

 - [#5301](https://github.com/openhab/openhab1-addons/pull/5301) -  Decreased logging level

#### KNX Binding

##### Bug Fixes

 - [#5384](https://github.com/openhab/openhab1-addons/pull/5384) -  avoid NPE and applied code formatter

#### LightwaveRF Binding

##### Bug Fixes

 - [#5232](https://github.com/openhab/openhab1-addons/pull/5232) -  Don't let the energy monitor crash OH

#### mapDB Persistance

##### Bug Fixes

 - [#5315](https://github.com/openhab/openhab1-addons/pull/5315) -  Avoid NPE if null is passed to writeUTF() method

#### Novelan Heatpump Binding

##### Bug Fixes

 - [#5383](https://github.com/openhab/openhab1-addons/pull/5383) -  Prevent null pointer exceptions during disconnect.

#### OneWire Binding

##### Enhancements

 - [#5321](https://github.com/openhab/openhab1-addons/pull/5321) -  Fix typo in onewire configuration

#### Satel Binding

##### Bug Fixes

 - [#5207](https://github.com/openhab/openhab1-addons/pull/5207) -  Binding deactivation fix

#### Swegon Binding

##### Enhancements

 - [#5299](https://github.com/openhab/openhab1-addons/pull/5299) -  Support for RAW PDUs

#### TCP Binding

##### Enhancements

 - [#5367](https://github.com/openhab/openhab1-addons/pull/5367) -  Prevent null pointer exceptions during shutdown

#### Telegram Action

##### Enhancements

 - [#5265](https://github.com/openhab/openhab1-addons/pull/5265) -  Distinguish between "no image retrieved" and "unrecognized image" errors
 - [#5337](https://github.com/openhab/openhab1-addons/pull/5337) -  sendTelegramPhoto has now configurable timeout and retry

#### Weather Binding

##### Enhancements

 - [#5280](https://github.com/openhab/openhab1-addons/pull/5280) -  Added mapping for OpenWeatherMap for channel 'gust'
 - [#5349](https://github.com/openhab/openhab1-addons/pull/5349) -  Fixed parsing of rain value in forecast data
 - [#5294](https://github.com/openhab/openhab1-addons/pull/5294) -  Replaced org.apache.commons.httpclient dependency with ESH HttpUtil

##### Bug Fixes

 - [#5348](https://github.com/openhab/openhab1-addons/pull/5348) -  Added NPE safe-guard if HTTP request fails
 
<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](http://docs.openhab.org/installation/openhabian.html) setup, the upgrade is quite easy. Regardless of if you are currently using the openHAB 2.1 stable release or one of the latest 2.2 SNAPSHOT builds, switching to openHAB 2.2.0 stable is done in just a few steps:

1. Connect to the SSH command line and execute: `sudo openhabian-config`
2. Select the "Update" option
3. Wait for the openHABian update to finish, reenter the openHABian configuration tool
4. Select the "openHAB 2.2.0 stable" option

<a name="package-based-installations">

### Package-based Installations

For package based installations, you may be asked to replace some configuration files in `/var/lib/openhab2`. For best results **select yes at each of these prompts**. Old configurations can be found in the same place, but with `dpkg-old` appended to it.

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

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](http://docs.openhab.org/installation/linux.html#package-repository-installation).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 2.2.0 and its optional addons with:

```sh
sudo yum install openhab2-2.2.0

## optional addons for offline installation ##
sudo yum install openhab2-addons-2.2.0
sudo yum install openhab2-addons-legacy-2.2.0
```

### Manual Installations

Offical update scripts are available that let you update your 2.1 installation to version 2.2:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab2`)

2. If you are upgrading from a version after and including 2.1.0, then simply run the command:

  ```
  sudo ./runtime/bin/update 2.2.0
  ```

3. If you are upgrading from a version before 2.1.0, you can download and run the update script in one command using:

  ```
  sh -c "$(curl -fsSL https://raw.githubusercontent.com/openhab/openhab-distro/2.2.0/distributions/openhab/src/main/resources/bin/update)" -- 2.2.0
  ```

#### Windows

This is the first stable version with a Windows update script, therefore you will need to download the one packaged with 2.2.0 to upgrade. To do this, make sure to download [`update.ps1`](https://raw.githubusercontent.com/openhab/openhab-distro/master/distributions/openhab/src/main/resources/bin/update.ps1) and [`backup.ps1`](https://raw.githubusercontent.com/openhab/openhab-distro/master/distributions/openhab/src/main/resources/bin/backup.ps1) from the github repository (right-click the page then "Save-As") then save it to the `runtime/bin` folder of openHAB. To start the update process, run PowerShell as an administrator and use the following commands. Assuming you have openHAB saved in `C:\openHAB`:

```text
cd C:\openHAB
. .\runtime\bin\update.ps1
Update-openHAB 2.2.0 -OHDirectory .
```

Now that openHAB has updated, you only need to run the above commands again for future versions.

### Breaking Changes that Require Manual Interaction after the Upgrade

#### General Changes

- The logging framework has been upgraded to log4j2, which results in a different format of the logger configuration. So in case you have done changes to the `org.ops4j.pax.logging.cfg` file, please re-apply those to the new version in the log4j2 format. For an example configuration, see [this community post](https://community.openhab.org/t/log4j2-sample-config/33284).
- The configuration for the Inbox auto-approval (within `services/runtime.cfg`) has changed from `autoapprove:enabled` to `org.eclipse.smarthome.inbox:autoApprove`.

##### Rules

- *.rules file are now validated upon startup. Warnings are logged, but won't have any other impact, while files with errors will from now on be ignored by the runtime.
- `DateTimeType.getCalender()` has been deprecated. The new `DataTimeType.getZonedDateTime()` should be used instead. In rules, `(riseStart.state as DateTimeType).calendar.timeInMillis` can be replaced with `(riseStart.state as DateTimeType).zonedDateTime.toInstant.toEpochMilli` to avoid the validation warning.

#### Running openhab using docker

There are small changes for running openHAB using docker. For both docker and docker-compose you have to pass a parameter to inform docker that it should 'allocate a pseudo-TTY'. The examples have been updated but the short explanation is that `docker run` needs either the `-t` or `--tty` parameter and docker-compose needs configuration format 2.1 and `tty: true`.
