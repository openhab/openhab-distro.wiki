This is the official release of openHAB 3.4.0.

The binaries are [available on our download page][(https://openhab.jfrog.io/artifactory/libs-release-local/org/openhab/distro/openhab/3.3.0/)](https://www.openhab.org/download/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/3.4.0).

## New and Noteworthy

The openHAB 3.4 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

openHAB 3.4 is fully backward compatible to openHAB 3.3 setups - there are only a few exceptions in certain bindings where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade).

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
|-|-|-|
| [**Bond Home**](https://www.openhab.org/addons/bindings/bondhome/) | Binding | [#13459](https://github.com/openhab/openhab-addons/pull/13459) |
| [**Easee**](https://www.openhab.org/addons/bindings/Easee/) | Binding | [#12954](https://github.com/openhab/openhab-addons/pull/12954) |
| [**EchonetLite**](https://www.openhab.org/addons/bindings/echonetlite/) | Binding | [#11999](https://github.com/openhab/openhab-addons/pull/11999) |
| [**Ecowatt**](https://www.openhab.org/addons/bindings/ecowatt/) | Binding | [#13404](https://github.com/openhab/openhab-addons/pull/13404) |
| [**JuiceNet**](https://www.openhab.org/addons/bindings/juicenet/) | Binding | [#10768](https://github.com/openhab/openhab-addons/pull/10768) |
| [**MCD**](https://www.openhab.org/addons/bindings/mcd/) | Binding | [#13051](https://github.com/openhab/openhab-addons/pull/13051) |
| [**MEATER**](https://www.openhab.org/addons/bindings/meater/) | Binding | [#13400](https://github.com/openhab/openhab-addons/pull/13400) |
| [**MercedesMe**](https://www.openhab.org/addons/bindings/mercedesme/) | Binding | [#13044](https://github.com/openhab/openhab-addons/pull/13044) |
| [**Mimic Text-to-Speech**](https://www.openhab.org/addons/voice/mimictts/) | Voice | [#13045](https://github.com/openhab/openhab-addons/pull/13045) |
| [**NoboHub**](https://www.openhab.org/addons/bindings/nobohub/) | Binding | [#12937](https://github.com/openhab/openhab-addons/pull/12937) |
| [**Philips Somneo**](https://www.openhab.org/addons/bindings/somneo/) | Binding | [#12321](https://github.com/openhab/openhab-addons/pull/12321) |
| [**Qolsys IQ**](https://www.openhab.org/addons/bindings/qolsysiq/) | Binding | [#13699](https://github.com/openhab/openhab-addons/pull/13699) |
| [**SMSModem**](https://www.openhab.org/addons/bindings/smsmodem/) | Binding | [#12250](https://github.com/openhab/openhab-addons/pull/12250) |
| [**SolarMax**](https://www.openhab.org/addons/bindings/solarmax/) | Binding | [#10414](https://github.com/openhab/openhab-addons/pull/10414) |
| [**tplinkrouter**](https://www.openhab.org/addons/bindings/tplinkrouter/) | Binding | [#13369](https://github.com/openhab/openhab-addons/pull/13369) |
| [**Vizio**](https://www.openhab.org/addons/bindings/vizio/) | Binding | [#13309](https://github.com/openhab/openhab-addons/pull/13309) |
| [**WebexTeams**](https://www.openhab.org/addons/bindings/webexteams/) | Binding | [#13492](https://github.com/openhab/openhab-addons/pull/13492) |

<a name="core-runtime">

The following improvements were made:

### Runtime

| Type | Issue | Change |
|-|-|-|
| | | |
| *Enhancements* | [2887](https://github.com/openhab/openhab-core/pull/2887) | Add an access-tracking cache to be used in rules |
|  | [2891](https://github.com/openhab/openhab-core/pull/2891) | Add WebSocket for receiving events |
|  | [2970](https://github.com/openhab/openhab-core/pull/2970) | Add REST support for deleting links and removing orphaned links |
|  | [2981](https://github.com/openhab/openhab-core/pull/2981) | Wait for thing-type available in PersistentInbox |
|  | [2984](https://github.com/openhab/openhab-core/pull/2984) | Allow bulk deletion of metadata |
|  | [2985](https://github.com/openhab/openhab-core/pull/2985) | Add semantics query endpoint  to item resource |
|  | [3007](https://github.com/openhab/openhab-core/pull/3007) | Log a warning when item for trigger/condition is missing or removed |
|  | [3022](https://github.com/openhab/openhab-core/pull/3022) | Improve UID error message |
|  | [3024](https://github.com/openhab/openhab-core/pull/3024) | Normalize thing configuration before initialization |
|  | [3027](https://github.com/openhab/openhab-core/pull/3027) | Add missing & refactor existing button toggle profiles |
|  | [3036](https://github.com/openhab/openhab-core/pull/3036) | Enhance transformation configuration |
|  | [3045](https://github.com/openhab/openhab-core/pull/3045) | Enrich distribution add-on with configDescriptionURI |
|  | [3051](https://github.com/openhab/openhab-core/pull/3051) | Add "time only"-Option for DateTimeTrigger in rules |
|  | [3068](https://github.com/openhab/openhab-core/pull/3068) | Add additional `MqttBrokerConnectionConfig` options |
|  | [3075](https://github.com/openhab/openhab-core/pull/3075) | Add visibility and color parameters to UI sitemap provider |
|  | [3078](https://github.com/openhab/openhab-core/pull/3078) | Rethrow 'IOException' instead of swallowing it |
|  | [3079](https://github.com/openhab/openhab-core/pull/3079) | Add default channel types for electrical energy |
|  | [3085](https://github.com/openhab/openhab-core/pull/3085) | Upgrade Californium to 2.7.3 |
|  | [3086](https://github.com/openhab/openhab-core/pull/3086) | Support sending a keepalive packet to SSE item state connections |
|  | [3100](https://github.com/openhab/openhab-core/pull/3100) | Allow stop single dialogs and start dialog on an existing processor |
|  | [3106](https://github.com/openhab/openhab-core/pull/3106) | Grant implicit user role by network |
|  | [3108](https://github.com/openhab/openhab-core/pull/3108) | Support mired units |
|  | [3111](https://github.com/openhab/openhab-core/pull/3111) | Implement command completion in console for openhab command |
|  | [3113](https://github.com/openhab/openhab-core/pull/3113) | Add more basic time-related classes for usage in script and rules |
|  | [3115](https://github.com/openhab/openhab-core/pull/3115) | Allow sending QuantityType to NumberItem |
|  | [3116](https://github.com/openhab/openhab-core/pull/3116) | Allow sending IncreaseDecreaseType directly to DimmerItem |
|  | [3129](https://github.com/openhab/openhab-core/pull/3129) | Update system.color-temperature-abs channel type to be a Number:Temperature |
|  | [3138](https://github.com/openhab/openhab-core/pull/3138) | Add DateTime handling to ItemStateConditionHandler |
|  | [3139](https://github.com/openhab/openhab-core/pull/3139) | Add actions/commands to synthesize melodies and add configurable melody to the dialog processor |
|  | [3145](https://github.com/openhab/openhab-core/pull/3145) | Add countSince/countBetween to persistence extensions |
|  | [3147](https://github.com/openhab/openhab-core/pull/3147) | Upgrade Californium to 2.7.4 |
|  | [3151](https://github.com/openhab/openhab-core/pull/3151) | Allow profiles to access the entire context of the link they're applied to |
|  | [3155](https://github.com/openhab/openhab-core/pull/3155) | Refactor ScriptExecution to plain Java ScriptExtension |
|  | [3156](https://github.com/openhab/openhab-core/pull/3156) | Add unmanaged scripts to rule registry |
|  | [3160](https://github.com/openhab/openhab-core/pull/3160) | Allow running rules with context |
|  | [3165](https://github.com/openhab/openhab-core/pull/3165) | Add hsb/rgb format rendering for HSBType |
|  | [3170](https://github.com/openhab/openhab-core/pull/3170) | Tweak ScriptedRuleProvider slightly |
|  | [3176](https://github.com/openhab/openhab-core/pull/3176) | Log full exception information when calling JSR223 scripts |
|  | [3177](https://github.com/openhab/openhab-core/pull/3177) | Add QuantityType.toUnitRelative |
|  | [3187](https://github.com/openhab/openhab-core/pull/3187) | DSL support for sharedCache/privateCache |
|  | [3201](https://github.com/openhab/openhab-core/pull/3201) | Improve UoM handling |
|  | [3211](https://github.com/openhab/openhab-core/pull/3211) | Add countStateChangesSince/countStateChangesBetween to persistence extensions |
| *Bug Fixes* | [2958](https://github.com/openhab/openhab-core/pull/2958) | Normalize Metadata configuration from managed provider |
|  | [3023](https://github.com/openhab/openhab-core/pull/3023) | Fix symlinks not followed |
|  | [3042](https://github.com/openhab/openhab-core/pull/3042) | Fix marketplace add-on uninstall |
|  | [3049](https://github.com/openhab/openhab-core/pull/3049) | Improve FeatureInstaller |
|  | [3053](https://github.com/openhab/openhab-core/pull/3053) | Prevent crash on invalid entry in ManagedThingProvider |
|  | [3060](https://github.com/openhab/openhab-core/pull/3060) | Adjust to system timezone |
|  | [3066](https://github.com/openhab/openhab-core/pull/3066) | Migrate usage of LocalDateTime to Instant |
|  | [3069](https://github.com/openhab/openhab-core/pull/3069) | Use configured locale for SSE displayState |
|  | [3072](https://github.com/openhab/openhab-core/pull/3072) | Fix missing initial thing status event |
|  | [3080](https://github.com/openhab/openhab-core/pull/3080) | Check for an existing thing handler before updating config |
|  | [3083](https://github.com/openhab/openhab-core/pull/3083) | Fix access token serialization/deserialization |
|  | [3092](https://github.com/openhab/openhab-core/pull/3092) | Fix StartLevelService "hanging" if config is changed. |
|  | [3094](https://github.com/openhab/openhab-core/pull/3094) | Add swp to ignored extensions in FileTransformationProvider |
|  | [3095](https://github.com/openhab/openhab-core/pull/3095) | Use identifier when rescheduling the timer |
|  | [3099](https://github.com/openhab/openhab-core/pull/3099) | Sort JSR223 scripts by start level before filename |
|  | [3110](https://github.com/openhab/openhab-core/pull/3110) | Fix AuthFilter crash if trusted network not configured |
|  | [3124](https://github.com/openhab/openhab-core/pull/3124) | Properly process retained messages |
|  | [3134](https://github.com/openhab/openhab-core/pull/3134) | Fix invertible unit conversions when sent via a binding |
|  | [3136](https://github.com/openhab/openhab-core/pull/3136) | Fix ItemStateCondition for PercentType values |
|  | [3137](https://github.com/openhab/openhab-core/pull/3137) | Avoid parallel streams with common thread pool to avoid deadlocks |
|  | [3143](https://github.com/openhab/openhab-core/pull/3143) | Add default units for all dimensions |
|  | [3144](https://github.com/openhab/openhab-core/pull/3144) | Fix missing stateDescriptionProvider in Group items |
|  | [3153](https://github.com/openhab/openhab-core/pull/3153) | Strip unit if NumberItem has no dimension |
|  | [3154](https://github.com/openhab/openhab-core/pull/3154) | Fix wrong parameter on AuthorizePageServlet |
|  | [3157](https://github.com/openhab/openhab-core/pull/3157) | Fix config normalization in ThingUpdatedEvent |
|  | [3162](https://github.com/openhab/openhab-core/pull/3162) | Fix bug in migrateThingType to not call managed thing provider directly |
|  | [3168](https://github.com/openhab/openhab-core/pull/3168) | Refactor script dependency tracking |
|  | [3172](https://github.com/openhab/openhab-core/pull/3172) | Fix createTimer for DSL rules |
|  | [3178](https://github.com/openhab/openhab-core/pull/3178) | Fix transformRaw validation errors in DSL rules |
|  | [3182](https://github.com/openhab/openhab-core/pull/3182) | Return the precise scheduled execution time for timers |
|  | [3185](https://github.com/openhab/openhab-core/pull/3185) | Fix ScriptFileWatcher for entire directories |
|  | [3188](https://github.com/openhab/openhab-core/pull/3188) | Fix CME when creating SCRIPT transformations |
|  | [3190](https://github.com/openhab/openhab-core/pull/3190) | Fix start dialog with non default voice (broken recently) |
|  | [3197](https://github.com/openhab/openhab-core/pull/3197) | Fix DSL action classes regression |
|  | [3202](https://github.com/openhab/openhab-core/pull/3202) | Fix AVG calculation in GroupFunction |
|  | [3204](https://github.com/openhab/openhab-core/pull/3204) | Fix timer cancellation in automation cache |
|  | [3208](https://github.com/openhab/openhab-core/pull/3208) | Fix DataAmount dimension units |
|  | [3215](https://github.com/openhab/openhab-core/pull/3215) | Fix NPE in PersistentInbox |
|  | [3216](https://github.com/openhab/openhab-core/pull/3216) | Fix AbstractScriptFileWatcher missing deletes on Windows |
|  | [3219](https://github.com/openhab/openhab-core/pull/3219) | Fix BasicAuthentication for websockets |
|  | [3223](https://github.com/openhab/openhab-core/pull/3223) | Fix wrong websocket topics |

<a name="uis">

### User Interfaces

| UI | Type | Issue | Change |
|-|-|-|-|
| **Basic UI** | *Bug Fixes* | [1547](https://github.com/openhab/openhab-webui/pull/1547) | Consider item state for the color picker |
|  |  | [1548](https://github.com/openhab/openhab-webui/pull/1548) | Fix the color picker |
| | | | |
| **CometVisu** | *Bug Fixes* | [1535](https://github.com/openhab/openhab-webui/pull/1535) | Various fixes for the CometVisu-manager backend |
| | | | |
| **HABot** | *Enhancements* | [1445](https://github.com/openhab/openhab-webui/pull/1445) |  Add default translations for WebPushNotificationAction |
| | | | |
| **HABPanel** | *Enhancements* | [1572](https://github.com/openhab/openhab-webui/pull/1572) | New Crowdin updates |
| | | | |
| **Main UI** | *Enhancements* | [1444](https://github.com/openhab/openhab-webui/pull/1444) | Item expire metadata: clarify ignore state update reset rules |
|  |  | [1450](https://github.com/openhab/openhab-webui/pull/1450) | Allow loading file-based ruby scripts in rule editor |
|  |  | [1453](https://github.com/openhab/openhab-webui/pull/1453) | New SIP client component & widget |
|  |  | [1454](https://github.com/openhab/openhab-webui/pull/1454) | Use the new foregroundService for the image widget |
|  |  | [1469](https://github.com/openhab/openhab-webui/pull/1469) | adds poster image option to video widget |
|  |  | [1470](https://github.com/openhab/openhab-webui/pull/1470) | Use concurrent lazy loading for images |
|  |  | [1474](https://github.com/openhab/openhab-webui/pull/1474) | Refactor ring & ring back tone to catch exception in sip-client |
|  |  | [1487](https://github.com/openhab/openhab-webui/pull/1487) | Add missing sitemap attributes |
|  |  | [1489](https://github.com/openhab/openhab-webui/pull/1489) | Readd alexa camera stream basic auth parameters |
|  |  | [1495](https://github.com/openhab/openhab-webui/pull/1495) | Fix date comparison |
|  |  | [1496](https://github.com/openhab/openhab-webui/pull/1496) | Finally the right implementation for parsing date formats |
|  |  | [1498](https://github.com/openhab/openhab-webui/pull/1498) | Thing "actions" config param handling made generic |
|  |  | [1499](https://github.com/openhab/openhab-webui/pull/1499) | Monitor SSE Connection Health |
|  |  | [1510](https://github.com/openhab/openhab-webui/pull/1510) | Access screen info in expressions context |
|  |  | [1519](https://github.com/openhab/openhab-webui/pull/1519) | Evaluate expressions in configuration Arrays & Update `actionPhotos` docs |
|  |  | [1521](https://github.com/openhab/openhab-webui/pull/1521) | Use a custom servlet for serving files to support caching of files |
|  |  | [1522](https://github.com/openhab/openhab-webui/pull/1522) | Update widget expression capabilities |
|  |  | [1524](https://github.com/openhab/openhab-webui/pull/1524) | put boxes arround addons cards for better seperation |
|  |  | [1539](https://github.com/openhab/openhab-webui/pull/1539) | Update GA metadata to current state |
|  |  | [1540](https://github.com/openhab/openhab-webui/pull/1540) | Filter rules/scripts by id and rule status |
|  |  | [1543](https://github.com/openhab/openhab-webui/pull/1543) | add support for further HomeKit parameters |
|  |  | [1544](https://github.com/openhab/openhab-webui/pull/1544) | Update alexa camera stream basic auth parameters |
|  |  | [1545](https://github.com/openhab/openhab-webui/pull/1545) | New sub-component for oh-cards footers to allow several text layouts |
|  |  | [1549](https://github.com/openhab/openhab-webui/pull/1549) |  Add new list, item, persistence, text blocks |
|  |  | [1554](https://github.com/openhab/openhab-webui/pull/1554) | Fix canvas layout display in full screen. |
|  |  | [1556](https://github.com/openhab/openhab-webui/pull/1556) |  Add possibility to edit JSON variable keys in widgets |
|  |  | [1557](https://github.com/openhab/openhab-webui/pull/1557) |  Add robots.txt to disallow search crawler |
|  |  | [1558](https://github.com/openhab/openhab-webui/pull/1558) |  Extend default standalone/item/cell widget selection |
|  |  | [1582](https://github.com/openhab/openhab-webui/pull/1582) | Add context parameter to rule action |
|  | *Bug Fixes* | [1435](https://github.com/openhab/openhab-webui/pull/1435) | Hide 'NULL' group labels in oh-label-item, second take. |
|  |  | [1436](https://github.com/openhab/openhab-webui/pull/1436) | Revert equipment accordion link styling. |
|  |  | [1447](https://github.com/openhab/openhab-webui/pull/1447) | Fix running the dev server |
|  |  | [1458](https://github.com/openhab/openhab-webui/pull/1458) | Fix identification of ruby scripts in editor |
|  |  | [1459](https://github.com/openhab/openhab-webui/pull/1459) | Fix foreground service with modal pop-ups |
|  |  | [1462](https://github.com/openhab/openhab-webui/pull/1462) | Fix the stepper from making phantom commands when a value is outside of the min/max |
|  |  | [1472](https://github.com/openhab/openhab-webui/pull/1472) | Fix z-index of oh-masonry component (#1466) |
|  |  | [1490](https://github.com/openhab/openhab-webui/pull/1490) | Allow overview page to be a fixed layout page (unsupported feature) (#1338) |
|  |  | [1501](https://github.com/openhab/openhab-webui/pull/1501) | Fix config sheet & parameter group padding |
|  |  | [1525](https://github.com/openhab/openhab-webui/pull/1525) | Input elements fix datetime-local and add datepicker time |
|  |  | [1527](https://github.com/openhab/openhab-webui/pull/1527) | Temporarily remove state options check in analyzer |
|  |  | [1530](https://github.com/openhab/openhab-webui/pull/1530) | Improve sitemap validation |
|  |  | [1531](https://github.com/openhab/openhab-webui/pull/1531) | Fix evaluating arrays - cached expressions can be overwritten |
|  |  | [1559](https://github.com/openhab/openhab-webui/pull/1559) | Fix items disappear from model if stateDescription is added |
|  |  | [1564](https://github.com/openhab/openhab-webui/pull/1564) | Fix oh-trend sampling property |
|  |  | [1574](https://github.com/openhab/openhab-webui/pull/1574) | Improve sitemap handling |
|  |  | [1575](https://github.com/openhab/openhab-webui/pull/1575) | oh-sipclient: Fix microphone access stays active when foreground is left on iOS |
|  |  | [1578](https://github.com/openhab/openhab-webui/pull/1578) | Normalize channel label before suggesting it as item name |
|  |  | [1583](https://github.com/openhab/openhab-webui/pull/1583) | Fix inconsistent cell max-width |

<a name="addons">

### Add-ons

| Add-on | Type | Issue | Change |
|-|-|-|-|
| | | | |
| **ahawastecollection** | *Enhancements* | [13342](https://github.com/openhab/openhab-addons/pull/13342) |  Upgrade jsoup from 1.14.3 to 1.15.3 |
| | | | |
| **amazonechocontrol** | *Enhancements* | [13067](https://github.com/openhab/openhab-addons/pull/13067) |  Add channels to thermostatController |
| | | | |
| **androiddebugbridge** | *Enhancements* | [13462](https://github.com/openhab/openhab-addons/pull/13462) |  Add mDNS discovery for android tv |
|  | *Bug Fixes* | [13390](https://github.com/openhab/openhab-addons/pull/13390) |  Fix get current package and get MAC address. |
|  |  | [13828](https://github.com/openhab/openhab-addons/pull/13828) |  Fix volume channel for android 11/12 |
| | | | |
| **astro** | *Bug Fixes* | [13884](https://github.com/openhab/openhab-addons/pull/13884) |  Fix IllegalArgumentException in debug message |
| | | | |
| **atlona** | *Bug Fixes* | [13215](https://github.com/openhab/openhab-addons/pull/13215) |  Fix NPE on shutdown when Thing disabled |
| | | | |
| **automower** | *Bug Fixes* | [13263](https://github.com/openhab/openhab-addons/pull/13263) |  Adapt login due to Husqvarna API change |
| | | | |
| **avmfritz** | *Enhancements* | [13672](https://github.com/openhab/openhab-addons/pull/13672) |  Decode alarm state for blinds |
|  | *Bug Fixes* | [13317](https://github.com/openhab/openhab-addons/pull/13317) |  Allow to set every userdefined color |
| | | | |
| **awattar** | *Bug Fixes* | [13730](https://github.com/openhab/openhab-addons/pull/13730) |  Fix that allows bridge to be added via UI. |
| | | | |
| **benqprojector** | *Bug Fixes* | [13549](https://github.com/openhab/openhab-addons/pull/13549) |  Log invalid number when expecting numeric response from projector |
| | | | |
| **bluetooth** | *Enhancements* | [10278](https://github.com/openhab/openhab-addons/pull/10278) |  Add support for service data |
| | | | |
| **bluetooth.ruuvitag** | *Bug Fixes* | [13279](https://github.com/openhab/openhab-addons/pull/13279) |  Correctly parse NA temperature & acceleration |
| | | | |
| **boschindego** | *Enhancements* | [12989](https://github.com/openhab/openhab-addons/pull/12989) |  Add channels for last/next cutting time |
|  |  | [13034](https://github.com/openhab/openhab-addons/pull/13034) |  Add support for new status codes |
|  |  | [13040](https://github.com/openhab/openhab-addons/pull/13040) |  Add battery and garden channels (including map) |
|  |  | [13058](https://github.com/openhab/openhab-addons/pull/13058) |  Add missing specialized text for unreachable device |
|  |  | [13065](https://github.com/openhab/openhab-addons/pull/13065) |  Add support for SpotMow status code |
|  |  | [13081](https://github.com/openhab/openhab-addons/pull/13081) |  Optimize coexistence with mobile app/other clients |
|  |  | [13179](https://github.com/openhab/openhab-addons/pull/13179) |  Plot location on map |
|  |  | [13192](https://github.com/openhab/openhab-addons/pull/13192) |  Provide faster channel updates |
|  | *Bug Fixes* | [13086](https://github.com/openhab/openhab-addons/pull/13086) |  Fix duplicated calls during initialization |
| | | | |
| **boschshc** | *Enhancements* | [13533](https://github.com/openhab/openhab-addons/pull/13533) |  Support for Compact Smart Plugs |
|  |  | [13631](https://github.com/openhab/openhab-addons/pull/13631) |  Support obtaining battery states |
|  |  | [13725](https://github.com/openhab/openhab-addons/pull/13725) |  Support smart light bulbs |
|  |  | [13760](https://github.com/openhab/openhab-addons/pull/13760) |  Support smoke detector |
| | | | |
| **broadlinkthermostat** | *Enhancements* | [13412](https://github.com/openhab/openhab-addons/pull/13412) |  Aesthetic rename and add RM Mini  |
| | | | |
| **caddx** | *Bug Fixes* | [13521](https://github.com/openhab/openhab-addons/pull/13521) |  Correct status initialization of the things after a restart |
| | | | |
| **daikin** | *Bug Fixes* | [13206](https://github.com/openhab/openhab-addons/pull/13206) |  Fix switching specialmode to NORMAL |
| | | | |
| **dali** | *Enhancements* | [12955](https://github.com/openhab/openhab-addons/pull/12955) |  Implement DT8 (single-channel RGB & color temperature) device type |
| | | | |
| **dsmr** | *Enhancements* | [13359](https://github.com/openhab/openhab-addons/pull/13359) |  Made additional key for smarty meter an option |
|  | *Bug Fixes* | [13076](https://github.com/openhab/openhab-addons/pull/13076) |  Fix incorrect deriving of sub channel names when updating channels |
| | | | |
| **easee** | *Bug Fixes* | [13527](https://github.com/openhab/openhab-addons/pull/13527) |  Fix number conversion error |
|  |  | [13654](https://github.com/openhab/openhab-addons/pull/13654) |  Adopt date parser due to changes in easeeAPI |
| | | | |
| **ecobee** | *Enhancements* | [13705](https://github.com/openhab/openhab-addons/pull/13705) |  Add air quality channels for Ecobee Smart Thermostat Premium |
| | | | |
| **ecowatt** | *Enhancements* | [13823](https://github.com/openhab/openhab-addons/pull/13823) |  Add channels for Day+2 and Day+3 |
| | | | |
| **enocean** | *Bug Fixes* | [13792](https://github.com/openhab/openhab-addons/pull/13792) |  Fix messages with MSC RORG |
| | | | |
| **epsonprojector** | *Bug Fixes* | [13550](https://github.com/openhab/openhab-addons/pull/13550) |  Log invalid number when expecting numeric response from projector |
| | | | |
| **evcc** | *Enhancements* | [13795](https://github.com/openhab/openhab-addons/pull/13795) |  Extend accepted types for commands & Handle quantity types of commands |
|  | *Bug Fixes* | [13710](https://github.com/openhab/openhab-addons/pull/13710) |  Fix data type issues in DTO |
| | | | |
| **fineoffsetweatherstation** | *Enhancements* | [13138](https://github.com/openhab/openhab-addons/pull/13138) |  Add support for ELV protocol |
|  |  | [13283](https://github.com/openhab/openhab-addons/pull/13283) |  Add support for the new GW2001 weather station |
|  |  | [13284](https://github.com/openhab/openhab-addons/pull/13284) |  Add channel for the sensors battery voltage |
|  | *Bug Fixes* | [13139](https://github.com/openhab/openhab-addons/pull/13139) |  Fix conversion of pressure |
|  |  | [13381](https://github.com/openhab/openhab-addons/pull/13381) |  Fix measurands |
| | | | |
| **freebox** | *Enhancements* | [13591](https://github.com/openhab/openhab-addons/pull/13591) |  Console command completion |
| | | | |
| **ftpupload** | *Enhancements* | [12693](https://github.com/openhab/openhab-addons/pull/12693) |  Upgrade dependencies |
| | | | |
| **gardena** | *Enhancements* | [13016](https://github.com/openhab/openhab-addons/pull/13016) |  Improve API rate limit handling |
|  |  | [13050](https://github.com/openhab/openhab-addons/pull/13050) |  Adapt the login for API version 1.1 |
|  | *Bug Fixes* | [13238](https://github.com/openhab/openhab-addons/pull/13238) |  Eliminate frequent web service re-starting |
| | | | |
| **gce** | *Bug Fixes* | [13526](https://github.com/openhab/openhab-addons/pull/13526) |  Avoid conflicts with things file defined |
|  |  | [13545](https://github.com/openhab/openhab-addons/pull/13545) |  File based items are not updated |
| | | | |
| **goecharger** | *Enhancements* | [13105](https://github.com/openhab/openhab-addons/pull/13105) |  Add transaction API key |
|  | *Bug Fixes* | [13052](https://github.com/openhab/openhab-addons/pull/13052) |  Fix data type for energy (nrg) |
|  |  | [13927](https://github.com/openhab/openhab-addons/pull/13927) |  Consider correct channel ID (maxCurrentTemp) |
| | | | |
| **googlestt** | *Enhancements* | [13491](https://github.com/openhab/openhab-addons/pull/13491) |  Upgrade protobuf-java from 3.19.2 to 3.19.6 |
|  | *Bug Fixes* | [13043](https://github.com/openhab/openhab-addons/pull/13043) |  Fix authorization from returning null refresh token |
| | | | |
| **googletts** | *Bug Fixes* | [13042](https://github.com/openhab/openhab-addons/pull/13042) |  Fix authorization from returning null refresh token |
| | | | |
| **groheondus** | *Enhancements* | [11955](https://github.com/openhab/openhab-addons/pull/11955) |  Fix missing automatic refresh ++ |
|  |  | [13665](https://github.com/openhab/openhab-addons/pull/13665) |  Upgrade dependencies |
| | | | |
| **groovyscripting** | *Enhancements* | [13822](https://github.com/openhab/openhab-addons/pull/13822) |  Update Groovy to 3.0.13 |
| | | | |
| **groupepsa** | *Enhancements* | [13386](https://github.com/openhab/openhab-addons/pull/13386) |  Consider TimeZoneProvider to build states for time-stamp channels |
|  | *Bug Fixes* | [13083](https://github.com/openhab/openhab-addons/pull/13083) |  Handle 'JsonSyntaxException' when parsing error messages |
| | | | |
| **harmonyhub** | *Bug Fixes* | [13702](https://github.com/openhab/openhab-addons/pull/13702) |  Fix reliability issues |
| | | | |
| **haywardomnilogic** | *Enhancements* | [13164](https://github.com/openhab/openhab-addons/pull/13164) |  Add http timeout retry |
|  | *Bug Fixes* | [13146](https://github.com/openhab/openhab-addons/pull/13146) |  Empty XML Response Handling |
| | | | |
| **hccrubbishcollection** | *Bug Fixes* | [13306](https://github.com/openhab/openhab-addons/pull/13306) |  Update API URL |
| | | | |
| **hdpowerview** | *Enhancements* | [13096](https://github.com/openhab/openhab-addons/pull/13096) |  Add shade RF RSSI channels for hub/repeater |
|  |  | [13110](https://github.com/openhab/openhab-addons/pull/13110) |  Add support for Vignette and Duette Architella |
|  |  | [13174](https://github.com/openhab/openhab-addons/pull/13174) |  Add additional hub properties |
|  |  | [13275](https://github.com/openhab/openhab-addons/pull/13275) |  Channels are visible depending on shade capabilities |
|  |  | [13324](https://github.com/openhab/openhab-addons/pull/13324) |  Battery channels visible only when required |
|  |  | [13330](https://github.com/openhab/openhab-addons/pull/13330) |  Correct shade capabilities information |
|  |  | [13571](https://github.com/openhab/openhab-addons/pull/13571) |  Add support for Skyline Panels |
|  |  | [13574](https://github.com/openhab/openhab-addons/pull/13574) |  Add support for Duette and Applause Skylift shades |
|  |  | [13615](https://github.com/openhab/openhab-addons/pull/13615) |  Add console extension for showing IDs |
|  | *Bug Fixes* | [13031](https://github.com/openhab/openhab-addons/pull/13031) |  Fix missing shade capabilities on v1 hubs |
|  |  | [13155](https://github.com/openhab/openhab-addons/pull/13155) |  Fix excessive firmware version updates |
|  |  | [13169](https://github.com/openhab/openhab-addons/pull/13169) |  Fix tilt support for vertical slats |
| | | | |
| **homeconnect** | *Bug Fixes* | [13653](https://github.com/openhab/openhab-addons/pull/13653) |  Fix login for simulator environment |
| | | | |
| **homekit** | *Enhancements* | [12985](https://github.com/openhab/openhab-addons/pull/12985) |  Target Fan state - add support for Switch Item  |
|  |  | [13226](https://github.com/openhab/openhab-addons/pull/13226) |  Allow multiple bridge instances to break the 150 limit |
|  |  | [13228](https://github.com/openhab/openhab-addons/pull/13228) |  Support actual booleans in metadata config |
|  |  | [13236](https://github.com/openhab/openhab-addons/pull/13236) |  Allow group items of the correct type anywhere that type is needed |
|  |  | [13449](https://github.com/openhab/openhab-addons/pull/13449) |  Allow NumberItems for BatteryLowStatus |
|  |  | [13484](https://github.com/openhab/openhab-addons/pull/13484) |  Persist all known accessories, to prevent loss of homekit information |
|  |  | [13504](https://github.com/openhab/openhab-addons/pull/13504) |  Allow RelativeHumidity as an optional characteristic on Thermostat |
|  |  | [13507](https://github.com/openhab/openhab-addons/pull/13507) |  Fix BooleanItemReader to work with DimmerItems |
|  |  | [13508](https://github.com/openhab/openhab-addons/pull/13508) |  Allow configuring maxValue on VOCDensity |
|  |  | [13509](https://github.com/openhab/openhab-addons/pull/13509) |  Allow Long type in configuration for numbers |
|  |  | [13510](https://github.com/openhab/openhab-addons/pull/13510) |  Get min/max/step values from state description if possible |
|  |  | [13538](https://github.com/openhab/openhab-addons/pull/13538) |  Increase flexibility of ColorTemperature |
|  |  | [13564](https://github.com/openhab/openhab-addons/pull/13564) |  Add BasicFan accessory |
|  |  | [13566](https://github.com/openhab/openhab-addons/pull/13566) |  Improve bundle deactivation time |
|  |  | [13569](https://github.com/openhab/openhab-addons/pull/13569) |  Improve output of console's `homekit show` command |
|  |  | [13741](https://github.com/openhab/openhab-addons/pull/13741) |  Simplify settings page, resize doc images |
|  |  | [13788](https://github.com/openhab/openhab-addons/pull/13788) |  Support stop for blinds |
|  |  | [13878](https://github.com/openhab/openhab-addons/pull/13878) |  Implement basic command completion |
|  | *Bug Fixes* | [13122](https://github.com/openhab/openhab-addons/pull/13122) |  Fix potential null pointer exceptions |
|  |  | [13232](https://github.com/openhab/openhab-addons/pull/13232) |  Fix window coverings based on groups of  rollershutters |
|  |  | [13233](https://github.com/openhab/openhab-addons/pull/13233) |  Fix collecting characteristics that don't belong to a complex accessory |
| | | | |
| **homematic** | *Bug Fixes* | [13168](https://github.com/openhab/openhab-addons/pull/13168) |  Allow default value that is less than allowed minimum |
|  |  | [13626](https://github.com/openhab/openhab-addons/pull/13626) |  Some HM devices are using relative humidity (% rH/rF) as units |
|  |  | [13821](https://github.com/openhab/openhab-addons/pull/13821) |  Fix min/max values for rollershutters |
| | | | |
| **http** | *Bug Fixes* | [13191](https://github.com/openhab/openhab-addons/pull/13191) |  Fix rollershutter return as position always undef |
| | | | |
| **hue** | *Enhancements* | [11842](https://github.com/openhab/openhab-addons/pull/11842) |  Change discovery to mDNS; added HTTPS handling; refactor HTTPClient to use jetty shared client |
|  |  | [13597](https://github.com/openhab/openhab-addons/pull/13597) |  Console command completion |
| | | | |
| **Hydrawise** | *Bug Fixes* | [13268](https://github.com/openhab/openhab-addons/pull/13268) | Fix concurrent error |
|  |  | [13965](https://github.com/openhab/openhab-addons/pull/13965) |  Fix null pointer error for some sprinkler controllers |
| | | | |
| **iaqualink** | *Bug Fixes* | [13073](https://github.com/openhab/openhab-addons/pull/13073) |  Fix to work with recent API changes to the iAqualink cloud service |
| | | | |
| **icloud** | *Bug Fixes* | [13117](https://github.com/openhab/openhab-addons/pull/13117) |  Fix COMMUNICATION_ERROR iCloud response invalid: null (Jul… |
|  |  | [13691](https://github.com/openhab/openhab-addons/pull/13691) |  Rework authentication to reflect changes in iCloud API |
| | | | |
| **insteon** | *Bug Fixes* | [13030](https://github.com/openhab/openhab-addons/pull/13030) |  Set network to ONLINE after driver is initialized |
| | | | |
| **intesis** | *Enhancements* | [13244](https://github.com/openhab/openhab-addons/pull/13244) |  Add Wi-Fi signal strength channel to intesisHome and fix some NPEs |
| | | | |
| **ipcamera** | *Enhancements* | [13446](https://github.com/openhab/openhab-addons/pull/13446) |  FFmpeg based alarms now auto restart if stopped |
|  |  | [13773](https://github.com/openhab/openhab-addons/pull/13773) |  Improve support for newer 2k+ Instar cameras |
|  |  | [13805](https://github.com/openhab/openhab-addons/pull/13805) |  Instar API updates for new 2k+ range |
|  | *Bug Fixes* | [13035](https://github.com/openhab/openhab-addons/pull/13035) |  Add URL encoding fix for passwords that contains special characters. |
|  |  | [13396](https://github.com/openhab/openhab-addons/pull/13396) |  Fix ONVIF fails to reconnect |
|  |  | [13502](https://github.com/openhab/openhab-addons/pull/13502) |  Fix ipcamera.mjpeg won't open multiples when port not 80 |
|  |  | [13606](https://github.com/openhab/openhab-addons/pull/13606) |  Fix multiple WARNs when HIK camera does not support alarm inputs |
|  |  | [13896](https://github.com/openhab/openhab-addons/pull/13896) |  Add a check to see if FFmpeg is frozen for mjpeg creation |
| | | | |
| **ipobserver** | *Enhancements* | [13343](https://github.com/openhab/openhab-addons/pull/13343) |  Upgrade jsoup from 1.14.3 to 1.15.3 |
| | | | |
| **jablotron** | *Enhancements* | [13361](https://github.com/openhab/openhab-addons/pull/13361) |  Add thermometers support for JA100F alarms |
| | | | |
| **jdbc** | *Enhancements* | [13038](https://github.com/openhab/openhab-addons/pull/13038) |  Upgrade derby from 10.12.1.1 to 10.14.2.0 |
|  |  | [13221](https://github.com/openhab/openhab-addons/pull/13221) |  Update PostgreSQL JDBC driver to 42.4.1 |
|  |  | [13242](https://github.com/openhab/openhab-addons/pull/13242) |  Upgrade MySQL JDBC driver to 8.0.30 |
|  |  | [13429](https://github.com/openhab/openhab-addons/pull/13429) |  Fix warnings and apply null annotations |
|  |  | [13483](https://github.com/openhab/openhab-addons/pull/13483) |  Consolidate and optimize datetime conversions |
|  |  | [13544](https://github.com/openhab/openhab-addons/pull/13544) |  Add support for case sensitive table names reflecting item names 1:1 |
|  |  | [13659](https://github.com/openhab/openhab-addons/pull/13659) |  Upgrade MariaDB JDBC driver to 3.0.8 |
|  |  | [13662](https://github.com/openhab/openhab-addons/pull/13662) |  Add console maintenance commands |
|  |  | [13726](https://github.com/openhab/openhab-addons/pull/13726) |  Improve error handling safety |
|  |  | [13733](https://github.com/openhab/openhab-addons/pull/13733) |  Add console command for reloading index/schema |
|  |  | [13737](https://github.com/openhab/openhab-addons/pull/13737) |  Make itemsManageTable configurable |
|  |  | [13765](https://github.com/openhab/openhab-addons/pull/13765) |  Add console command for checking/repairing schema integrity |
|  |  | [13770](https://github.com/openhab/openhab-addons/pull/13770) |  Update PostgreSQL JDBC driver to 42.4.3 |
|  |  | [13797](https://github.com/openhab/openhab-addons/pull/13797) |  Add safety valve for suspicious migrations |
|  | *Bug Fixes* | [13382](https://github.com/openhab/openhab-addons/pull/13382) |  Fix date cast exception |
|  |  | [13660](https://github.com/openhab/openhab-addons/pull/13660) |  Fix MySQL deprecation notice on startup |
|  |  | [13728](https://github.com/openhab/openhab-addons/pull/13728) |  Fix possible index corruption when uninitialized |
|  |  | [13734](https://github.com/openhab/openhab-addons/pull/13734) |  Fix date filter to be inclusive |
|  |  | [13745](https://github.com/openhab/openhab-addons/pull/13745) |  Fix PostgreSQL query for storing timestamps |
|  |  | [13817](https://github.com/openhab/openhab-addons/pull/13817) |  Fix Derby/H2/HSQLDB/SQLite queries for storing timestamps |
|  |  | [13843](https://github.com/openhab/openhab-addons/pull/13843) |  Fix date filter to be inclusive (PostgreSQL) |
|  |  | [13850](https://github.com/openhab/openhab-addons/pull/13850) |  Fix date filter to be inclusive (Derby) |
|  |  | [13916](https://github.com/openhab/openhab-addons/pull/13916) |  Fix console command 'tables clean' |
| | | | |
| **jellyfin** | *Enhancements* | [13389](https://github.com/openhab/openhab-addons/pull/13389) |  Add play by id channels and update sdk |
|  |  | [13436](https://github.com/openhab/openhab-addons/pull/13436) |  Add URL path support |
|  | *Bug Fixes* | [13572](https://github.com/openhab/openhab-addons/pull/13572) |  Upgrade sdk, fixes json parse error |
| | | | |
| **jinja** | *Enhancements* | [13344](https://github.com/openhab/openhab-addons/pull/13344) |  Upgrade jsoup from 1.14.3 to 1.15.3 |
| | | | |
| **jpa** | *Enhancements* | [13516](https://github.com/openhab/openhab-addons/pull/13516) |  Add dynamic import, upgrade dependencies, add UI config |
|  | *Bug Fixes* | [13532](https://github.com/openhab/openhab-addons/pull/13532) |  Fix Derby driver no longer included |
| | | | |
| **jrubyscripting** | *Enhancements* | [13151](https://github.com/openhab/openhab-addons/pull/13151) |  Check if gems are installed before installing them |
|  |  | [13280](https://github.com/openhab/openhab-addons/pull/13280) |  Update to jruby 9.3.7.0 to fix BootstrapMethodError |
|  |  | [13548](https://github.com/openhab/openhab-addons/pull/13548) |  Don't manually filter presets. |
|  |  | [13778](https://github.com/openhab/openhab-addons/pull/13778) |  Log Ruby stacktrace on exception from JRuby |
|  |  | [13779](https://github.com/openhab/openhab-addons/pull/13779) |  Allow multiple version specifiers for gems |
|  |  | [13810](https://github.com/openhab/openhab-addons/pull/13810) |  Implement dependency tracking |
|  | *Bug Fixes* | [13328](https://github.com/openhab/openhab-addons/pull/13328) | Avoid polluting environment when auto-installing gems |
| | | | |
| **jsscripting** | *Enhancements* | [13576](https://github.com/openhab/openhab-addons/pull/13576) |  Name timers created by polyfills |
|  |  | [13623](https://github.com/openhab/openhab-addons/pull/13623) |  Reimplement timer polyfills to conform standard JS |
|  |  | [13695](https://github.com/openhab/openhab-addons/pull/13695) |  Reimplement timer creation method of `ScriptExecution` |
|  |  | [13844](https://github.com/openhab/openhab-addons/pull/13844) |  Refactor log formatting & Respect toString polyfills |
|  |  | [13851](https://github.com/openhab/openhab-addons/pull/13851) |  Add an alternative MIME type/alias |
|  |  | [13908](https://github.com/openhab/openhab-addons/pull/13908) |  Upgrade openhab-js & Remove SharedCache |
|  | *Bug Fixes* | [13565](https://github.com/openhab/openhab-addons/pull/13565) |  Upgrade openhab-js to 2.0.4 |
|  |  | [13582](https://github.com/openhab/openhab-addons/pull/13582) |  Fix multi-thread access |
|  |  | [13714](https://github.com/openhab/openhab-addons/pull/13714) |  Fix failure on some platforms & JDKs |
|  |  | [13749](https://github.com/openhab/openhab-addons/pull/13749) |  Fix the `console.trace` polyfill to log a stack trace & Stringify JS `Error` |
|  |  | [13756](https://github.com/openhab/openhab-addons/pull/13756) |  Refactor dependency tracking |
|  |  | [13824](https://github.com/openhab/openhab-addons/pull/13824) |  Fix memory leak that crashes openHAB |
|  |  | [13924](https://github.com/openhab/openhab-addons/pull/13924) |  Extend synchronization to common ScriptEngine methods |
| | | | |
| **km200** | *Bug Fixes* | [13152](https://github.com/openhab/openhab-addons/pull/13152) |  Fix for KM100 with Firmware 04.08.02 |
| | | | |
| **knx** | *Enhancements* | [12709](https://github.com/openhab/openhab-addons/pull/12709) |  Add support for KNX IP Secure |
|  |  | [13293](https://github.com/openhab/openhab-addons/pull/13293) |  Improve localization |
|  | *Bug Fixes* | [13897](https://github.com/openhab/openhab-addons/pull/13897) |  Improve handling of serial gateways |
| | | | |
| **kodi** | *Bug Fixes* | [13669](https://github.com/openhab/openhab-addons/pull/13669) |  Fix bridge initialization when parameter `group` is not configured |
| | | | |
| **konnected** | *Enhancements* | [13180](https://github.com/openhab/openhab-addons/pull/13180) |  Add support for Konnected Pro |
|  |  | [13251](https://github.com/openhab/openhab-addons/pull/13251) |  Add base URL to config to allow for manually adding thing |
|  |  | [13295](https://github.com/openhab/openhab-addons/pull/13295) |  Set auto discovered callback URL in configuration |
|  | *Bug Fixes* | [13329](https://github.com/openhab/openhab-addons/pull/13329) |  Fix null pointer exception on state update with missing state |
|  |  | [13333](https://github.com/openhab/openhab-addons/pull/13333) |  Remove defaults for zone configuration parameter from the channels |
|  |  | [13354](https://github.com/openhab/openhab-addons/pull/13354) |  Use default onvalue if configured is null |
|  |  | [13360](https://github.com/openhab/openhab-addons/pull/13360) |  Take configured onValue into account when sending status to actuator |
|  |  | [13380](https://github.com/openhab/openhab-addons/pull/13380) |  Configure zone on panel even if the channel is not yet linked |
| | | | |
| **kostalinverter** | *Enhancements* | [13490](https://github.com/openhab/openhab-addons/pull/13490) |  Fix for the Kostal inverter binding to work with different firmware releases regarded to PIKO 10-20 V. 221004 |
| | | | |
| **KVV** | *Bug Fixes* | [13186](https://github.com/openhab/openhab-addons/pull/13186) |  Replace underlying API |
| | | | |
| **lcn** | *Enhancements* | [13056](https://github.com/openhab/openhab-addons/pull/13056) |  Add shutter positioning/angle, operating hours counters, tunable white, regulator mode, beeping |
|  |  | [13460](https://github.com/openhab/openhab-addons/pull/13460) |  Improve logging |
|  | *Bug Fixes* | [13690](https://github.com/openhab/openhab-addons/pull/13690) |  Fix setting of variables |
| | | | |
| **lgwebos** | *Enhancements* | [13590](https://github.com/openhab/openhab-addons/pull/13590) |  Console command completion |
|  |  | [13618](https://github.com/openhab/openhab-addons/pull/13618) |  Add actions sendButton updated, sendRCButton removed, sendKeyboard |
| | | | |
| **lifx** | *Bug Fixes* | [13744](https://github.com/openhab/openhab-addons/pull/13744) |  Set tagged flag accordingly for unicast and broadcast messages |
| | | | |
| **linky** | *Enhancements* | [13589](https://github.com/openhab/openhab-addons/pull/13589) |  Console command completion |
|  | *Bug Fixes* | [13482](https://github.com/openhab/openhab-addons/pull/13482) |  Avoid internal server error (getting power peak early in the … |
| | | | |
| **linuxinput** | *Bug Fixes* | [13632](https://github.com/openhab/openhab-addons/pull/13632) |  Handle keys not known by libevdev |
| | | | |
| **lutron** | *Enhancements* | [13299](https://github.com/openhab/openhab-addons/pull/13299) |  Add mDNS discovery for RadioRA 3 processor |
| | | | |
| **LuxtronikHeatpump** | *Enhancements* | [11907](https://github.com/openhab/openhab-addons/pull/11907) |  Add discovery service |
| | | | |
| **mail** | *Bug Fixes* | [13108](https://github.com/openhab/openhab-addons/pull/13108) |  Fix sending HTML/Multipart mails |
| | | | |
| **MAP** | *Enhancements* | [13560](https://github.com/openhab/openhab-addons/pull/13560) |  Add fallback to original value when input not found |
| | | | |
| **meater** | *Enhancements* | [13601](https://github.com/openhab/openhab-addons/pull/13601) |  Add console extension for showing IDs |
| | | | |
| **mercedesme** | *Bug Fixes* | [13670](https://github.com/openhab/openhab-addons/pull/13670) |  New API Migration |
| | | | |
| **miele** | *Enhancements* | [13071](https://github.com/openhab/openhab-addons/pull/13071) |  Fix auto-update for stop channel and synchronize switch channel with appliance state |
|  |  | [13147](https://github.com/openhab/openhab-addons/pull/13147) |  Allow hostname as gateway network address |
|  |  | [13393](https://github.com/openhab/openhab-addons/pull/13393) |  Migrate start channel to full DateTime channel and add end channel |
|  |  | [13841](https://github.com/openhab/openhab-addons/pull/13841) |  Migrate time channels from DateTime to Number:Time |
|  | *Bug Fixes* | [13930](https://github.com/openhab/openhab-addons/pull/13930) |  Fix dimension for powerConsumption channel |
| | | | |
| **mielecloud** | *Bug Fixes* | [13613](https://github.com/openhab/openhab-addons/pull/13613) |  Fix missing web resource unregistration |
| | | | |
| **miio** | *Enhancements* | [12723](https://github.com/openhab/openhab-addons/pull/12723) |  Add support for Xiaomi Vacuum Mop 2S |
|  |  | [12803](https://github.com/openhab/openhab-addons/pull/12803) |  Add support for Dreame L10 Pro vacuum cleaner (p2029) |
|  |  | [13717](https://github.com/openhab/openhab-addons/pull/13717) |  add support Xiaomi Smart Air Purifier 4 (modelId: zhimi.airp.mb5) |
|  |  | [13806](https://github.com/openhab/openhab-addons/pull/13806) |  Add support Xiaomi Smart Air Purifier 4 Compact |
|  | *Bug Fixes* | [13111](https://github.com/openhab/openhab-addons/pull/13111) |  Fix warning messages and discovery on newer robots |
|  |  | [13262](https://github.com/openhab/openhab-addons/pull/13262) |  Fix Qingping Air Monitor (cgllc.airmonitor.s1) support |
|  |  | [13554](https://github.com/openhab/openhab-addons/pull/13554) |  Correct channel ambientBrightness to type Dimmer for Yeelight Screen Light Bar |
|  |  | [13715](https://github.com/openhab/openhab-addons/pull/13715) |  Improve cloud login issues |
|  |  | [13724](https://github.com/openhab/openhab-addons/pull/13724) |  Fix dimming channels for several yeelights |
| | | | |
| **mimictts** | *Enhancements* | [13239](https://github.com/openhab/openhab-addons/pull/13239) |  Use http method POST instead of GET |
| | | | |
| **misc** | *Enhancements* | [13407](https://github.com/openhab/openhab-addons/pull/13407) | Update Shelly and Tradfri bindings for upgrade to Californium 2.7.3 |
| | | | |
| **mqtt** | *Enhancements* | [13303](https://github.com/openhab/openhab-addons/pull/13303) |  Add missing broker connection configuration parameters |
|  |  | [13575](https://github.com/openhab/openhab-addons/pull/13575) |  Support mired<->Kelvin unit conversion |
|  |  | [13604](https://github.com/openhab/openhab-addons/pull/13604) |  Set the proper unit in the state description |
|  | *Bug Fixes* | [13621](https://github.com/openhab/openhab-addons/pull/13621) |  Avoid parallel streams with common thread pool to avoid deadlocks |
| | | | |
| **mqtt.espmilight** | *Enhancements* | [13578](https://github.com/openhab/openhab-addons/pull/13578) | Automatically convert color values to color temp |
| | | | |
| **mqtt.generic** | *Bug Fixes* | [13426](https://github.com/openhab/openhab-addons/pull/13426) |  Fix range of RGB values |
| | | | |
| **mqtt.homeassistant** | *Enhancements* | [13397](https://github.com/openhab/openhab-addons/pull/13397) | Support availability_templates |
|  |  | [13401](https://github.com/openhab/openhab-addons/pull/13401) |  Stable jsondb discovery result |
|  |  | [13402](https://github.com/openhab/openhab-addons/pull/13402) |  More readable label for discovered things |
|  |  | [13413](https://github.com/openhab/openhab-addons/pull/13413) |  Support non-RGB lights |
|  | *Bug Fixes* | [13398](https://github.com/openhab/openhab-addons/pull/13398) |  Sensors with a state_class are numeric |
|  |  | [13466](https://github.com/openhab/openhab-addons/pull/13466) |  Ensure availability topics get subscribed |
|  |  | [13518](https://github.com/openhab/openhab-addons/pull/13518) |  Fix binding crash when home assistant discovery topics update with content |
| | | | |
| **mybmw** | *Enhancements* | [13093](https://github.com/openhab/openhab-addons/pull/13093) |  Add home-distance channel |
| | | | |
| **myq** | *Bug Fixes* | [13189](https://github.com/openhab/openhab-addons/pull/13189) |  Catch json parsing errors when getting login token. |
| | | | |
| **myStrom** | *Enhancements* | [13201](https://github.com/openhab/openhab-addons/pull/13201) |  Add motion sensor and API token |
| | | | |
| **Nanoleaf** | *Enhancements* | [13552](https://github.com/openhab/openhab-addons/pull/13552) |  Add channel for visualizing layout |
|  |  | [13746](https://github.com/openhab/openhab-addons/pull/13746) |  Add new channel: State |
|  |  | [13865](https://github.com/openhab/openhab-addons/pull/13865) |  Add LONG_PRESSED tap detection |
|  |  | [13881](https://github.com/openhab/openhab-addons/pull/13881) |  Support lines in visualization |
|  |  | [13893](https://github.com/openhab/openhab-addons/pull/13893) |  More color for less network calls |
|  | *Bug Fixes* | [13951](https://github.com/openhab/openhab-addons/pull/13951) |  Fix HANDLER_INITIALIZING_ERROR |
| | | | |
| **neohub** | *Enhancements* | [12915](https://github.com/openhab/openhab-addons/pull/12915) |  Add support for WebSocket connection to hub |
| | | | |
| **netatmo** | *Enhancements* | [13489](https://github.com/openhab/openhab-addons/pull/13489) |  Buffer last event requests per child modules |
|  |  | [13494](https://github.com/openhab/openhab-addons/pull/13494) |  Add a request counter |
|  |  | [13503](https://github.com/openhab/openhab-addons/pull/13503) |  Add Door/Window sensor |
|  |  | [13555](https://github.com/openhab/openhab-addons/pull/13555) |  Add console command to show all devices/modules ids |
|  |  | [13587](https://github.com/openhab/openhab-addons/pull/13587) |  Console command completion |
|  | *Bug Fixes* | [13257](https://github.com/openhab/openhab-addons/pull/13257) |  Support one decimal for pressure values |
|  |  | [13467](https://github.com/openhab/openhab-addons/pull/13467) |  Room-Thing offline after restart |
|  |  | [13487](https://github.com/openhab/openhab-addons/pull/13487) |  Handle camera ping timeouts |
|  |  | [13500](https://github.com/openhab/openhab-addons/pull/13500) |  Handle properly UNKNOWN module types in discovery |
|  |  | [13620](https://github.com/openhab/openhab-addons/pull/13620) |  No restriction on max value for rain quantity |
|  |  | [13636](https://github.com/openhab/openhab-addons/pull/13636) |  Fix potential loss of events when more than 1 home |
|  |  | [13854](https://github.com/openhab/openhab-addons/pull/13854) |  Improve bridge status messages in case of service outage |
| | | | |
| **network** | *Bug Fixes* | [13519](https://github.com/openhab/openhab-addons/pull/13519) |  Fix wake-on-lan functions in DSL rules |
| | | | |
| **networkupstools** | *Enhancements* | [13729](https://github.com/openhab/openhab-addons/pull/13729) |  Add missing status |
| | | | |
| **nibeheatpump** | *Enhancements* | [13125](https://github.com/openhab/openhab-addons/pull/13125) |  Add new channels for F1x45 heat pumps |
|  |  | [13190](https://github.com/openhab/openhab-addons/pull/13190) |  Add PRODINo ESP32 Ethernet v1 board support |
|  | *Bug Fixes* | [13752](https://github.com/openhab/openhab-addons/pull/13752) |  Support 16-bit addressing |
| | | | |
| **nobohub** | *Enhancements* | [13326](https://github.com/openhab/openhab-addons/pull/13326) |  Add more component types with serial numbers. |
| | | | |
| **nuki** | *Enhancements* | [13331](https://github.com/openhab/openhab-addons/pull/13331) |  Disabled warning for things created from textual config |
|  | *Bug Fixes* | [13470](https://github.com/openhab/openhab-addons/pull/13470) |  Fix nukiId migration for devices with shorter nukiId (#13088) |
| | | | |
| **nuvo** | *Enhancements* | [12042](https://github.com/openhab/openhab-addons/pull/12042) |  Add NuvoNet source communication capabilities |
|  |  | [13498](https://github.com/openhab/openhab-addons/pull/13498) |  Add Image channel for album art |
|  |  | [13658](https://github.com/openhab/openhab-addons/pull/13658) |  Add zone actions for rules |
|  | *Bug Fixes* | [13345](https://github.com/openhab/openhab-addons/pull/13345) |  Fix MPS4 flag and online status reporting |
|  |  | [13535](https://github.com/openhab/openhab-addons/pull/13535) |  Ignore NuvoNet events for sources not managed by openHAB |
| | | | |
| **onkyo** | *Enhancements* | [13006](https://github.com/openhab/openhab-addons/pull/13006) |  Add support for TX-NR807 |
|  |  | [13082](https://github.com/openhab/openhab-addons/pull/13082) |  Add support for HT-RC440 |
| | | | |
| **openhabcloud** | *Enhancements* | [12430](https://github.com/openhab/openhab-addons/pull/12430) | Improve logging for troubleshooting purposes |
|  |  | [13559](https://github.com/openhab/openhab-addons/pull/13559) |  Remove content encoding when proxing. |
|  | *Bug Fixes* | [13421](https://github.com/openhab/openhab-addons/pull/13421) |  Fix sleepSocketIO(long delay) halts entire io.socket thread |
| | | | |
| **openuv** | *Enhancements* | [13130](https://github.com/openhab/openhab-addons/pull/13130) |  Add scheduled reconnection on timeout |
| | | | |
| **openweathermap** | *Enhancements* | [13414](https://github.com/openhab/openhab-addons/pull/13414) |  onecall api version - property for setting API version to use. |
| | | | |
| **openwebnet** | *Enhancements* | [13473](https://github.com/openhab/openhab-addons/pull/13473) |  Add support for basic Scenarios (WHO=0) |
|  |  | [13694](https://github.com/openhab/openhab-addons/pull/13694) |  Add support for Alarm (WHO=5) |
|  | *Bug Fixes* | [13803](https://github.com/openhab/openhab-addons/pull/13803) |  Thermo: zone/CU address set correctly during discovery |
| | | | |
| **paradoxalarm** | *Bug Fixes* | [13629](https://github.com/openhab/openhab-addons/pull/13629) |  Fix issue that the config of paradox bridge handler gets overwritten when there are more than one bridge |
|  |  | [13641](https://github.com/openhab/openhab-addons/pull/13641) |  Handle multiple panels |
| | | | |
| **pidcontroller** | *Enhancements* | [13003](https://github.com/openhab/openhab-addons/pull/13003) |  Implement previous state recovery on startup |
| | | | |
| **plugwiseha** | *Enhancements* | [13833](https://github.com/openhab/openhab-addons/pull/13833) |  Add channel return temp |
|  | *Bug Fixes* | [13832](https://github.com/openhab/openhab-addons/pull/13832) |  Fix set the scene for a zone |
| | | | |
| **powermax** | *Enhancements* | [13588](https://github.com/openhab/openhab-addons/pull/13588) |  Console command completion |
| | | | |
| **pulseaudio** | *Bug Fixes* | [13338](https://github.com/openhab/openhab-addons/pull/13338) |  Apply real disconnection when needed |
| | | | |
| **pwm** | *Enhancements* | [13755](https://github.com/openhab/openhab-addons/pull/13755) |  Fix NPE when disabling and improve logging |
|  | *Bug Fixes* | [12197](https://github.com/openhab/openhab-addons/pull/12197) |  Fix handling of "maxDutyCycle" parameter value |
| | | | |
| **radiothermostat** | *Bug Fixes* | [13394](https://github.com/openhab/openhab-addons/pull/13394) |  Ignore updates if thermostat data is invalid |
| | | | |
| **regoheatpump** | *Bug Fixes* | [13685](https://github.com/openhab/openhab-addons/pull/13685) |  Fix polling stops problem if there is an unhandled runtime exception |
| | | | |
| **remoteopenhab** | *Enhancements* | [13008](https://github.com/openhab/openhab-addons/pull/13008) |  Avoid unexpected log for ALIVE SSE message |
|  |  | [13432](https://github.com/openhab/openhab-addons/pull/13432) |  Optimize filtering of ALIVE events |
|  | *Bug Fixes* | [13349](https://github.com/openhab/openhab-addons/pull/13349) |  Fix the pattern to parse DateTime |
|  |  | [13350](https://github.com/openhab/openhab-addons/pull/13350) |  Handle REFRESH command as any command |
| | | | |
| **resol** | *Bug Fixes* | [13753](https://github.com/openhab/openhab-addons/pull/13753) |  Fix handling of WeekTime fields on vbus |
| | | | |
| **rotel** | *Enhancements* | [13060](https://github.com/openhab/openhab-addons/pull/13060) |  Add support for models M8 and S5 (Michi) |
|  |  | [13136](https://github.com/openhab/openhab-addons/pull/13136) |  Add support of multiple zones (models C8 and C8+) |
|  |  | [13165](https://github.com/openhab/openhab-addons/pull/13165) |  Add new channels to control random mode and repeat mode (CD players) |
|  |  | [13183](https://github.com/openhab/openhab-addons/pull/13183) |  New channel for other commands provided by the API |
|  |  | [13197](https://github.com/openhab/openhab-addons/pull/13197) |  Add missed command to switch between ProLogic modes |
|  |  | [13203](https://github.com/openhab/openhab-addons/pull/13203) |  Add new command to toggle between stereo and bypass |
|  |  | [13223](https://github.com/openhab/openhab-addons/pull/13223) |  Add other commands for RSP-1576, RSP-1582, RAP-1580, RDD-1580, RA-1592, RC-1590 |
|  |  | [13240](https://github.com/openhab/openhab-addons/pull/13240) |  Set model and firmware properties |
|  |  | [13285](https://github.com/openhab/openhab-addons/pull/13285) |  Add new channel to select FM/DAB/iRadio preset |
|  | *Bug Fixes* | [13133](https://github.com/openhab/openhab-addons/pull/13133) |  Fix handling of balance command feedback |
|  |  | [13148](https://github.com/openhab/openhab-addons/pull/13148) |  Fix request of play status and track number |
| | | | |
| **rrd4j** | *Bug Fixes* | [13332](https://github.com/openhab/openhab-addons/pull/13332) |  Use RrdDbPool to prevent ClosedByInterruptException |
|  |  | [13955](https://github.com/openhab/openhab-addons/pull/13955) |  Error handling for broken rrd4j files |
| | | | |
| **serial** | *Bug Fixes* | [13265](https://github.com/openhab/openhab-addons/pull/13265) |  Allow custom baudrate and add option 2400 |
| | | | |
| **shelly** | *Enhancements* | [13066](https://github.com/openhab/openhab-addons/pull/13066) |  Auto-numbering for channel labels & bugfixes |
|  |  | [13227](https://github.com/openhab/openhab-addons/pull/13227) |  Improve TRV profile support (selectable list) |
|  |  | [13439](https://github.com/openhab/openhab-addons/pull/13439) |  Add Plus/Pro support, some bugfixes |
|  |  | [13520](https://github.com/openhab/openhab-addons/pull/13520) |  Plus 1/1PM Add-On support; fix roller pos on open/close state |
| | | | |
| **siemensrds** | *Bug Fixes* | [13888](https://github.com/openhab/openhab-addons/pull/13888) |  Binding no longer fails if thermostat does not use optional features |
| | | | |
| **somfytahoma** | *Enhancements* | [13411](https://github.com/openhab/openhab-addons/pull/13411) |  Add support for the control over the LAN (local mode) |
|  |  | [13598](https://github.com/openhab/openhab-addons/pull/13598) |  Console command completion |
| | | | |
| **sonos** | *Enhancements* | [13235](https://github.com/openhab/openhab-addons/pull/13235) |  Add support for RadioApp music service |
|  |  | [13551](https://github.com/openhab/openhab-addons/pull/13551) |  New codec id 61 for Dolby Atmos |
|  | *Bug Fixes* | [13241](https://github.com/openhab/openhab-addons/pull/13241) |  Ignore TRANSITIONING device state when updating channels |
| | | | |
| **squeezebox** | *Bug Fixes* | [13667](https://github.com/openhab/openhab-addons/pull/13667) |  Fix bridge initialization when parameter `quoteList` is not configured |
| | | | |
| **SunSpec** | *Enhancements* | [13480](https://github.com/openhab/openhab-addons/pull/13480) |  Add missing Inverter Status, Add Channel for Vendor-Specific Status |
| | | | |
| **systeminfo** | *Enhancements* | [13292](https://github.com/openhab/openhab-addons/pull/13292) |  Add CPU load channel, update dependencies |
|  |  | [13562](https://github.com/openhab/openhab-addons/pull/13562) |  Add dynamic channels |
|  |  | [13804](https://github.com/openhab/openhab-addons/pull/13804) |  QuantityTypes and state descriptions cleanup |
| | | | |
| **tado** | *Enhancements* | [13301](https://github.com/openhab/openhab-addons/pull/13301) |  Channels are visible depending on device type and capabilities |
|  | *Bug Fixes* | [13272](https://github.com/openhab/openhab-addons/pull/13272) |  Fix AC target temperature reading and writing bugs |
| | | | |
| **tapocontrol** | *Enhancements* | [13225](https://github.com/openhab/openhab-addons/pull/13225) |  Add support for P115 smart-socket |
|  |  | [13814](https://github.com/openhab/openhab-addons/pull/13814) |  Add support for L610, L630 and L930 |
|  | *Bug Fixes* | [13468](https://github.com/openhab/openhab-addons/pull/13468) |  Fix API Rate limit exceeded error |
|  |  | [13677](https://github.com/openhab/openhab-addons/pull/13677) |  Fix configuration error |
| | | | |
| **Telegram** | *Bug Fixes* | [13758](https://github.com/openhab/openhab-addons/pull/13758) |  Can't send message with underscore character |
| | | | |
| **tellstick** | *Bug Fixes* | [13479](https://github.com/openhab/openhab-addons/pull/13479) |  Avoid updates duplication after communication errors |
| | | | |
| **Tesla** | *Enhancements* | [13116](https://github.com/openhab/openhab-addons/pull/13116) |  Add event stream & handling post new authentication process |
|  |  | [13337](https://github.com/openhab/openhab-addons/pull/13337) |  Add options to control polling frequency and sleep |
|  |  | [13704](https://github.com/openhab/openhab-addons/pull/13704) |  Add steering wheel heater command support for Model 3/Y |
| | | | |
| **tibber** | *Enhancements* | [13416](https://github.com/openhab/openhab-addons/pull/13416) |  Add channel for tomorrows prices and timestamps as JSON array |
|  | *Bug Fixes* | [13537](https://github.com/openhab/openhab-addons/pull/13537) |  Fix Websocket reconnect after server failure |
|  |  | [13680](https://github.com/openhab/openhab-addons/pull/13680) |  Updates for breaking API changes |
| | | | |
| **touchwand** | *Enhancements* | [13440](https://github.com/openhab/openhab-addons/pull/13440) |  Add port configuration to websocket |
|  | *Bug Fixes* | [13427](https://github.com/openhab/openhab-addons/pull/13427) |  Fix thermostat target temperature command  |
| | | | |
| **tplinksmarthome** | *Enhancements* | [13818](https://github.com/openhab/openhab-addons/pull/13818) |  Add support for TP-Link KP401 Smart WiFi Outdoor Plug |
| | | | |
| **TR064** | *Bug Fixes* | [13894](https://github.com/openhab/openhab-addons/pull/13894) |  Fix pattern excluding some valid ip-addresses |
| | | | |
| **unifi** | *Enhancements* | [13827](https://github.com/openhab/openhab-addons/pull/13827) |  Migrate uptime channels to Number:Time |
|  | *Bug Fixes* | [13362](https://github.com/openhab/openhab-addons/pull/13362) |  Fix portoverride to not remove any other data |
|  |  | [13455](https://github.com/openhab/openhab-addons/pull/13455) |  Detect all PoE ports, and set PoE thing offline if no data could be found |
|  |  | [13539](https://github.com/openhab/openhab-addons/pull/13539) |  Fix PoE port mode for 24V |
| | | | |
| **velux** | *Enhancements* | [12618](https://github.com/openhab/openhab-addons/pull/12618) |  Add support for vane/slat position |
|  |  | [13199](https://github.com/openhab/openhab-addons/pull/13199) |  Add an action to simultaneously set main and vane positions |
|  |  | [13212](https://github.com/openhab/openhab-addons/pull/13212) |  Implement new API, and log critical device errors |
|  |  | [13271](https://github.com/openhab/openhab-addons/pull/13271) |  Vane position channel is visible when required |
|  |  | [13406](https://github.com/openhab/openhab-addons/pull/13406) |  Bridge status shows offline when communication fails |
| | | | |
| **venstarthermostat** | *Bug Fixes* | [13046](https://github.com/openhab/openhab-addons/pull/13046) |  Split away and schedule settings calls (resolves bug exiting away mode) |
| | | | |
| **verisure** | *Bug Fixes* | [13652](https://github.com/openhab/openhab-addons/pull/13652) |  Avoid updates duplication after communication errors |
| | | | |
| **vitotronic** | *Enhancements* | [13739](https://github.com/openhab/openhab-addons/pull/13739) |  Add channel "currentmode" to thing "circuit" |
|  |  | [13898](https://github.com/openhab/openhab-addons/pull/13898) |  Fix few thing/channel labels/descriptions |
| | | | |
| **vosk** | *Enhancements* | [13391](https://github.com/openhab/openhab-addons/pull/13391) |  Upgrade sdk and handle UnsatisfiedLinkError exceptions |
| | | | |
| **voskstt** | *Bug Fixes* | [13536](https://github.com/openhab/openhab-addons/pull/13536) |  Fix sdk update and disable internal info logs |
|  |  | [13556](https://github.com/openhab/openhab-addons/pull/13556) |  Fix load on linux arm |
| | | | |
| **wemo** | *Enhancements* | [13319](https://github.com/openhab/openhab-addons/pull/13319) |  Add Wemo Outdoor plug |
| | | | |
| **wled** | *Bug Fixes* | [13543](https://github.com/openhab/openhab-addons/pull/13543) |  Fix presets and playlists won't load the correct position. |
| | | | |
| **wundergroundupdatereceiver** | *Bug Fixes* | [13327](https://github.com/openhab/openhab-addons/pull/13327) |  Regenerate trigger channel with proper type and more metadata and normalize channel names |
| | | | |
| **Zigbee** | *Enhancements* | [767](https://github.com/openhab/org.openhab.binding.zigbee/pull/767) | Add ZigBee firmware provider backed by GitHub repository |

<a name="upgrade-process">

## Upgrade Process

<a name="openhabian">

### openHABian

If you are working with an [openHABian](https://www.openhab.org/docs/installation/openhabian.html) setup, switching to openHAB 3.4.0 stable depends on what version you’re upgrading from:

1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If needed check which version you run via menu option 00.
1. a) If you have been running a snapshot or milestone release of 3.4, select the first of the three entries menu entry 41 (“Release”).
  b) If you have been running a 3.x release version, select menu entry 02 “Upgrade System”.
  c) If you are still on openHAB 2.x, please pay extra attention to all release notes from your version up to these.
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

Alternatively, you can force apt to install 3.4.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=3.4.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=3.4.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 3.4.0 and its optional add-ons with:

```sh
sudo yum install openhab-3.4.0-1

## optional addons for offline installation ##
sudo yum install openhab-addons-3.4.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 3.x installation to version 3.4:

#### Linux/MacOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 3.4.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as an administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 3.4.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

#### CORE
Default units have been added for all dimensions. A state description defining the unit should be added to each item that uses a different unit.

#### Automower Binding
Due to Husqvarna Authentication API change, bridge now requires application secret instead of username and password. Delete any existing bridge and re-add it, please make sure to update all automower things to use the newly added bridge.

#### JavaScript Scripting Automation
- 'setTimeout' and 'setInterval' return a timerId (a positive integer value) as in standard JS instead of an openHAB Timer.
- ItemHistory min/max between/since returns now a number instead of a string.
- openHAB JavaScript library versions < 3.1.2 are not fully compatible anymore. If you have manually installed the JS library, please upgrade to a version >= 3.1.2.

#### JRuby Scripting Automation
The default `RUBYLIB` directory has changed to OPENHAB_CONF/automation/ruby/lib. Either explicitly configure the add-on to use the previous value, or move any files to the new location.

#### Konnected Binding
Things needs to be recreated because of added Konnected Pro panel support and manual configuration of things.

#### LG webOS Binding
The undocumented action "sendRCButton" was removed while it is possible to achieve the same action with "sendButton"; in case you were using "sendButton" with ENTER or DELETE as parameter, you should now use the new action "sendKeyboard".

#### Miele@home Binding
- The channel 'start' now contains date and time for start of scheduled program. Previously it was counting down duration until the program would start.
- The channels 'duration', 'elapsed' and 'finish' are now Number:Time. You may need to remove and create your things again in case your things were previously created using UI and you want to use these channels. Linked items need to be recreated.

#### Resol Binding
Item Type of solar controllers channels using time and weekday format changed from Date to String. Items need to be adjusted accordingly.

#### Systeminfo Binding
Multiple Number channels now have a dimension added. You may need to remove and create your things again in case your things were previously created using UI and you want to use these channels. Linked items need to be recreated.

#### Systeminfo Binding
The default state description for DataAmount channels is now MiB. If you relied on MB, you may need to adjust.

#### Velux Binding
On window things the semantic category of the position channel has been corrected from 'blinds' to 'window'. Window things with such channels that had been created via the UI will need to be deleted and re-created.

#### Xiaomi Wifi devices (Mi IO) Binding
Channel Type change for some yeelights. The brightness channels with the Number type now have the Dimmer type. This affects only nightlight and ambilight channels for some models.
