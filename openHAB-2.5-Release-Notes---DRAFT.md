## New and Noteworthy

The openHAB 2.5 release contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons.
You can find the most relevant ones listed in detail below.

t.b.d.

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Scripted Automation (JSR223)

All Java classes in the `org.eclipse.smarthome.automation` package have been moved to the `org.openhab.core.automation` package.
When scripted automation has imports referencing these packages, they need to be updated.
The latest helper libraries have been updated to check which libraries are available, so that they are also backwards compatible with previous openHAB versions.

#### Next Generation Rule Engine

Rules created through Paper UI, REST API and directly in JSON files will be have the DTO modified by the upgrate script. If the upgrate script is not used, OH will need to be shutdown and all references to org.eclipse.smarthome.automation.dto.RuleDTO need to be changed to org.openhab.core.automation.dto.RuleDTO in $OPENHAB_USERDATA/jsondb/automation_rules.json, $OPENHAB_USERDATA/jsondb/automation_rules_disabled.json, and in any backups of these files in $OPENHAB_USERDATA/jsondb/backup/.

#### Legacy add-ons

The following openHAB 1.x add-ons have been replaced by openHAB 2.x add-ons and are now part of the legacy add-ons:

* Denon Binding
* IHC Binding
* KM200 Binding
* Mail Action
* Neohub Binding
* Network UPS Tools Binding
* Pushbullet Action
* SNMP Binding

To continue using legacy add-ons, enable "Include Legacy 1.x Bindings" in the UI system configuration.
When using file based configuration add `legacy = true` to `addons.cfg`.

#### OneWire Binding

The thing types `ms-th` and `ms-tv` have been marked deprecated and will be updated to `ms-tx` automatically. 
The thing types `counter2`, `digitalio`, `digitalio2`, `digitalio8`, `ibutton`, `temperature` have been marked deprecated and will be updated to `basic` automatically. 

Please note that auto-upgraded things keep their thing UID _including the deprecated thing type_.

Manually (via textual configuration) defined things need to be changed to `ms-tx` or `basic` respectively. 

Deprecated thing types will be removed with the next official release.

#### Sen.se Persistence Service

The Sen.se service has been discontinued, therefore there is no longer any use of this openHAB persistence service. It has thus be removed from the distribution.