This is the official release of openHAB 5.2.0.

The binaries are [available on our download page](https://www.openhab.org/download/) and via "Stable" on our [APT repository](https://openhab.jfrog.io/artifactory/openhab-linuxpkg/pool/main/5.2.0).

## New and Noteworthy

The openHAB 5.2 release is a feature release that contains many new features, enhancements and bug fixes, both for the core runtime and for many add-ons. You can find the most relevant ones listed in detail below.

Please also note [our release blog post](https://openhab.org/blog), which describes the major new features in depth.

openHAB 5.2 is backward compatible to openHAB 5.x setups, though there are a few exceptions where manual action is required to adapt an existing setup, so please carefully check the [section on breaking changes](#breaking-changes-that-require-manual-interaction-after-the-upgrade). It is especially important to know that openHAB 5.x requires Java 21, so in case you are coming from a 4.x installation and haven't yet upgraded, this is mandatory.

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
| [**Atmo France**](https://www.openhab.org/addons/bindings/atmofrance/) | Binding | [#20365](https://github.com/openhab/openhab-addons/pull/20365) |
| [**Bluelink (Hyundai/Kia/Genesis)**](https://www.openhab.org/addons/bindings/bluelink/) | Binding | [#19823](https://github.com/openhab/openhab-addons/pull/19823) |
| [**DahuaDoor**](https://www.openhab.org/addons/bindings/dahuadoor/) | Binding | [#20172](https://github.com/openhab/openhab-addons/pull/20172) |
| [**DD-WRT**](https://www.openhab.org/addons/bindings/ddwrt/) | Binding | [#20505](https://github.com/openhab/openhab-addons/pull/20505) |
| [**Energy Forecast**](https://www.openhab.org/addons/bindings/energyforecast/) | Binding | [#20325](https://github.com/openhab/openhab-addons/pull/20325) |
| [**Geocoding Profile**](https://www.openhab.org/addons/transformations/geocoding/) | Transformation | [#19921](https://github.com/openhab/openhab-addons/pull/19921) |
| [**Google Gemini**](https://www.openhab.org/addons/bindings/gemini/) | Binding | [#20922](https://github.com/openhab/openhab-addons/pull/20922) |
| [**Home Connect Direct**](https://www.openhab.org/addons/bindings/homeconnectdirect/) | Binding | [#20653](https://github.com/openhab/openhab-addons/pull/20653) |
| [**LinkPlay**](https://www.openhab.org/addons/bindings/linkplay/) | Binding | [#19554](https://github.com/openhab/openhab-addons/pull/19554) |
| [**mcp**](https://www.openhab.org/addons/ios/mcp/) | Io | [#20636](https://github.com/openhab/openhab-addons/pull/20636) |
| [**Ntfy**](https://www.openhab.org/addons/bindings/ntfy/) | Binding | [#20560](https://github.com/openhab/openhab-addons/pull/20560) |
| [**Pirate Weather**](https://www.openhab.org/addons/bindings/pirateweather/) | Binding | [#18877](https://github.com/openhab/openhab-addons/pull/18877) |
| [**RemehaHeating**](https://www.openhab.org/addons/bindings/remehaheating/) | Binding | [#19494](https://github.com/openhab/openhab-addons/pull/19494) |
| [**TimescaleDB**](https://www.openhab.org/addons/persistence/timescaledb/) | Persistence | [#20412](https://github.com/openhab/openhab-addons/pull/20412) |
| [**transform.math**](https://www.openhab.org/addons/transformations/transform.math/) | Transformation | [#20164](https://github.com/openhab/openhab-addons/pull/20164) |
| [**Twilio**](https://www.openhab.org/addons/bindings/twilio/) | Binding | [#20487](https://github.com/openhab/openhab-addons/pull/20487) |
| [**unifiaccess**](https://www.openhab.org/addons/bindings/unifiaccess/) | Binding | [#19412](https://github.com/openhab/openhab-addons/pull/19412) |
| [**WorxLandroid**](https://www.openhab.org/addons/bindings/Worxlandroid/) | Binding | [#16893](https://github.com/openhab/openhab-addons/pull/16893) |
| [**yamlcomposer**](https://www.openhab.org/addons/ios/yamlcomposer/) | Io | [#20305](https://github.com/openhab/openhab-addons/pull/20305) |


<a name="core-runtime">

### Runtime

The following improvements were made to the core and the distro:


<a name="uis">

### User Interfaces

| UI | Type | Issue | Change |
|-|-|-|-|
| | | | |
| **Basic UI** | *Bug Fixes* | [3675](https://github.com/openhab/openhab-webui/pull/3675) |  Align handling of webaudio setting with Main UI |
| | | | |
| **Main UI** | *Enhancements* | [2285](https://github.com/openhab/openhab-webui/pull/2285) | Add voice dialog support |
|  |  | [3349](https://github.com/openhab/openhab-webui/pull/3349) | Adapt UI's to core sitemap registry implementation |
|  |  | [3575](https://github.com/openhab/openhab-webui/pull/3575) | Migrate API usage from TypeScript code to typesafe @hey-api |
|  |  | [3576](https://github.com/openhab/openhab-webui/pull/3576) | Log viewer: Handle heartbeat & Improve connection robustness |
|  |  | [3580](https://github.com/openhab/openhab-webui/pull/3580) | Refactor `$oh.auth` to TypeScript |
|  |  | [3638](https://github.com/openhab/openhab-webui/pull/3638) | Add persistence health check "duplicate configuration" |
|  |  | [3645](https://github.com/openhab/openhab-webui/pull/3645) | Keep model picker and sitemap editor visualisation toggle states across sessions |
|  |  | [3649](https://github.com/openhab/openhab-webui/pull/3649) | Upgrade Codemirror plugins |
|  |  | [3651](https://github.com/openhab/openhab-webui/pull/3651) | Upgrade Vite, TypeScript, ESLint & related build dependencies |
|  |  | [3657](https://github.com/openhab/openhab-webui/pull/3657) | Add a Matter / Thread Network Map |
|  |  | [3664](https://github.com/openhab/openhab-webui/pull/3664) | Developer search: Support search triggers, actions & conditions by type |
|  |  | [3674](https://github.com/openhab/openhab-webui/pull/3674) | Add types for codeEditorTypes in useUIOptionsStore |
|  |  | [3678](https://github.com/openhab/openhab-webui/pull/3678) | Hide nav bar background when nav bar is hidden |
|  |  | [3691](https://github.com/openhab/openhab-webui/pull/3691) | Map picker: Round lat/lng to 6 digits |
|  |  | [3708](https://github.com/openhab/openhab-webui/pull/3708) | oh-list-item: Merge component.slots.after[0] & $slots.after |
|  |  | [3710](https://github.com/openhab/openhab-webui/pull/3710) | Add failure handing to selected REST endpoints |
|  |  | [3713](https://github.com/openhab/openhab-webui/pull/3713) | Script editor: Enable ESLint rules to catch bugs  |
|  |  | [3715](https://github.com/openhab/openhab-webui/pull/3715) | Upgrade various dependencies |
|  |  | [3718](https://github.com/openhab/openhab-webui/pull/3718) | Upgrade `marked` to 17.0.1 |
|  |  | [3737](https://github.com/openhab/openhab-webui/pull/3737) | Setup wizard: Add persistence config |
|  |  | [3746](https://github.com/openhab/openhab-webui/pull/3746) | Group popup: Enable support for accordion list items |
|  |  | [3759](https://github.com/openhab/openhab-webui/pull/3759) | Widget editor: Support editing accordion list item widgets |
|  |  | [3763](https://github.com/openhab/openhab-webui/pull/3763) | Pinia stores: Make exported state & getters in readonly where appropiate |
|  |  | [3765](https://github.com/openhab/openhab-webui/pull/3765) | Item details: Display persistence status |
|  |  | [3785](https://github.com/openhab/openhab-webui/pull/3785) | thing-details: Add support for firmware updates |
|  |  | [3788](https://github.com/openhab/openhab-webui/pull/3788) | useUIOptionsStore: Make darkMode reactive |
|  |  | [3814](https://github.com/openhab/openhab-webui/pull/3814) | Add Items from DSL: Refactor to use core file-format API |
|  |  | [3819](https://github.com/openhab/openhab-webui/pull/3819) | Add Items from textual definition: Add support for YAML format |
|  |  | [3842](https://github.com/openhab/openhab-webui/pull/3842) | Widgets: Enhance <label> with stylesheet support of other components |
|  |  | [3843](https://github.com/openhab/openhab-webui/pull/3843) | useStatesStore: Switch to hey-api REST client |
|  |  | [3845](https://github.com/openhab/openhab-webui/pull/3845) | Setup wizard: Major enhancements |
|  |  | [3856](https://github.com/openhab/openhab-webui/pull/3856) | Add name to all markers in charts |
|  |  | [3859](https://github.com/openhab/openhab-webui/pull/3859) | oh-canvas-item: Make content use 100% height and align vertical centered |
|  |  | [3862](https://github.com/openhab/openhab-webui/pull/3862) | Refactor widget-mixin to TS composable |
|  |  | [3863](https://github.com/openhab/openhab-webui/pull/3863) | Add performance metrics |
|  |  | [3878](https://github.com/openhab/openhab-webui/pull/3878) | Support keywords in Add-on Store |
|  |  | [3884](https://github.com/openhab/openhab-webui/pull/3884) | Code editor: Migrate to TS & Add Vim keybindings support |
|  |  | [3886](https://github.com/openhab/openhab-webui/pull/3886) | Expand `list-subs` placeholders in Addon Store |
|  |  | [3892](https://github.com/openhab/openhab-webui/pull/3892) | Z-Wave network map: Use bidirectional edges for controller |
|  |  | [3896](https://github.com/openhab/openhab-webui/pull/3896) | oh-nav-content: Add always on menu icon for narrow screens |
|  |  | [3915](https://github.com/openhab/openhab-webui/pull/3915) | Items: EQUALITY aggregation function is default for Groups with type |
|  |  | [3918](https://github.com/openhab/openhab-webui/pull/3918) | Config sheet: Add support for missing context values |
|  |  | [3924](https://github.com/openhab/openhab-webui/pull/3924) | Make semantics not editable from metadata editor |
|  |  | [3962](https://github.com/openhab/openhab-webui/pull/3962) | Charts: Improve tooltip for markArea using Item's stateDescription & Hide markArea series from timeseries tooltip |
|  |  | [3963](https://github.com/openhab/openhab-webui/pull/3963) | useWidgetExpression: Add type param for value = return type |
|  |  | [3969](https://github.com/openhab/openhab-webui/pull/3969) | Dynamically import `oh-` components through a registry & Improve chunking |
|  |  | [3975](https://github.com/openhab/openhab-webui/pull/3975) | Reduce unwanted JavaScript editor autocompletion in comments and outside code expressions. |
|  |  | [3976](https://github.com/openhab/openhab-webui/pull/3976) | Display channel properties in channel-general-settings  |
|  |  | [3977](https://github.com/openhab/openhab-webui/pull/3977) | Charts: Refactor to TypeScript, Composable & Composition API |
|  |  | [3986](https://github.com/openhab/openhab-webui/pull/3986) | Enhance UI support for configuring persistence |
|  |  | [3991](https://github.com/openhab/openhab-webui/pull/3991) | cron-expression editor: Refactor to TS & Several bug fixes/enhancements |
|  |  | [4000](https://github.com/openhab/openhab-webui/pull/4000) | Script editor: Change color for match selection |
|  |  | [4001](https://github.com/openhab/openhab-webui/pull/4001) | UoM unit definitions: Refactor to TS & Add missing dimensions |
|  |  | [4002](https://github.com/openhab/openhab-webui/pull/4002) | useWidgetExpression: Don't declare null as return value |
|  |  | [4003](https://github.com/openhab/openhab-webui/pull/4003) | Analyzer: Hide permanent menu icon |
|  |  | [4006](https://github.com/openhab/openhab-webui/pull/4006) | Charts: Display time instead of null state in current time marker tooltip |
|  |  | [4008](https://github.com/openhab/openhab-webui/pull/4008) | oh-clock: Add timezone support & Convert to TS Composition API |
|  |  | [4011](https://github.com/openhab/openhab-webui/pull/4011) | Add persistent, resizable bottom Log Pane with keyboard toggles |
|  |  | [4024](https://github.com/openhab/openhab-webui/pull/4024) | Update Google Assistant Metadata Definition |
|  |  | [4035](https://github.com/openhab/openhab-webui/pull/4035) | oh-repeater: Fix various issues, improve runtime error handling & refactor to TS |
|  |  | [4039](https://github.com/openhab/openhab-webui/pull/4039) | Refactor page-view.vue to TS Composition API |
|  |  | [4046](https://github.com/openhab/openhab-webui/pull/4046) | oh-chart-tooltip: Add aggregate, calendar series support & Improve formatting for time series, mark area |
|  |  | [4048](https://github.com/openhab/openhab-webui/pull/4048) | Widget params: Support defining default values for multiple options param |
|  |  | [4049](https://github.com/openhab/openhab-webui/pull/4049) | Charts: Add UI configuration support for various options |
|  |  | [4050](https://github.com/openhab/openhab-webui/pull/4050) | WidgetContext: Improve definition of optional properties |
|  |  | [4051](https://github.com/openhab/openhab-webui/pull/4051) | Charts: Add fixed periods > one year & Aggregation dimension year |
|  |  | [4055](https://github.com/openhab/openhab-webui/pull/4055) | useChart: Use computedAsync from vueuse instead of shallowRef/watch workaround |
|  |  | [4065](https://github.com/openhab/openhab-webui/pull/4065) | oh-map-page & location picker: Make default map more colorful |
|  |  | [4069](https://github.com/openhab/openhab-webui/pull/4069) | Things list: Add dynamic blue dot to status badges if status detail is set |
|  |  | [4078](https://github.com/openhab/openhab-webui/pull/4078) | parameter-options: Increase label length limit for popover |
|  |  | [4090](https://github.com/openhab/openhab-webui/pull/4090) | f7.dialogs/toast: Implement global helper promise methods |
|  |  | [4093](https://github.com/openhab/openhab-webui/pull/4093) | Upgrade to @hey-api/openapi-ts 0.95.0 & Update OpenAPI spec |
|  |  | [4095](https://github.com/openhab/openhab-webui/pull/4095) | Update setup wizard images |
|  |  | [4103](https://github.com/openhab/openhab-webui/pull/4103) | Pages list: Separate sitemaps, Include unmanaged sitemaps & Copy file definition |
|  |  | [4111](https://github.com/openhab/openhab-webui/pull/4111) | Support invoking multiple widget actions |
|  |  | [4115](https://github.com/openhab/openhab-webui/pull/4115) | Add readonly mode for file-based pages and widgets |
|  |  | [4117](https://github.com/openhab/openhab-webui/pull/4117) | Sitemap editor: Various improvements & replace UI DSL parsing/generation with REST calls |
|  |  | [4119](https://github.com/openhab/openhab-webui/pull/4119) | Refactoring: DRY page type/icon handling |
|  |  | [4124](https://github.com/openhab/openhab-webui/pull/4124) | Refactor dirty-mixin to TS composable |
|  |  | [4136](https://github.com/openhab/openhab-webui/pull/4136) | Add Items from Textual Definition: Throttle parsing instead of debounce |
|  |  | [4139](https://github.com/openhab/openhab-webui/pull/4139) | Update OpenAPI REST client |
|  |  | [4144](https://github.com/openhab/openhab-webui/pull/4144) | Split Sitemaps and Pages into two different entries in the settings menu |
|  |  | [4162](https://github.com/openhab/openhab-webui/pull/4162) | useChart & useWidgetAction: Ensure composables are fully reactive to props |
|  |  | [4164](https://github.com/openhab/openhab-webui/pull/4164) | Upgrade to Vite 8 |
|  |  | [4166](https://github.com/openhab/openhab-webui/pull/4166) | Add support for pulling OpenAPI spec from URL & Regenerate REST client |
|  |  | [4169](https://github.com/openhab/openhab-webui/pull/4169) | Charts: Add option for showing display instead of raw state |
|  |  | [4171](https://github.com/openhab/openhab-webui/pull/4171) | Align rule UID validation with core |
|  |  | [4173](https://github.com/openhab/openhab-webui/pull/4173) | Channel list: Scroll to the bottom after "Select All" is clicked |
|  |  | [4174](https://github.com/openhab/openhab-webui/pull/4174) | Sidebar Menu: Enable expanding/collapsing menu sections without requiring item selection |
|  |  | [4176](https://github.com/openhab/openhab-webui/pull/4176) | Thing details: Add a link to the bridge when the bridge is offline |
|  |  | [4182](https://github.com/openhab/openhab-webui/pull/4182) | useComponentsStore: Update declared type for pages & widgets |
|  |  | [4183](https://github.com/openhab/openhab-webui/pull/4183) | Pages & Widgets list: Add list filters (editable/type/tags) |
|  |  | [4185](https://github.com/openhab/openhab-webui/pull/4185) | Log Viewer: Make table columns resizable |
|  |  | [4186](https://github.com/openhab/openhab-webui/pull/4186) | Code editor: Add Lezer-based syntax highlighting for Rules/Things/Items/Sitemap DSLs |
|  |  | [4197](https://github.com/openhab/openhab-webui/pull/4197) | Support using file-based home page configuration and overview page |
|  |  | [4202](https://github.com/openhab/openhab-webui/pull/4202) |  Rule and RuleTemplate file format conversion |
|  |  | [4208](https://github.com/openhab/openhab-webui/pull/4208) | Sitemaps list: Add editable filter |
|  |  | [4216](https://github.com/openhab/openhab-webui/pull/4216) | Add `µg/m³` unit hint for PM sensors |
|  |  | [4218](https://github.com/openhab/openhab-webui/pull/4218) | API Explorer: Enable tryItOutEnabled |
|  |  | [4231](https://github.com/openhab/openhab-webui/pull/4231) | Add a widget catalog for tools like agents |
|  |  | [4234](https://github.com/openhab/openhab-webui/pull/4234) | Semantic tag editor use conversion REST API |
|  |  | [4261](https://github.com/openhab/openhab-webui/pull/4261) | Support interactive SVGs in floor plans |
|  |  | [4272](https://github.com/openhab/openhab-webui/pull/4272) | Regenerate REST API client |
|  |  | [4278](https://github.com/openhab/openhab-webui/pull/4278) | Add a chat interface to Main UI |
|  |  | [4281](https://github.com/openhab/openhab-webui/pull/4281) | Add permission config to voiceSystem metadata editor |
|  |  | [4282](https://github.com/openhab/openhab-webui/pull/4282) | Regenerate REST API client |
|  |  | [4317](https://github.com/openhab/openhab-webui/pull/4317) | Chat page: Show a splash screen if no LLM-based HLI is available |
|  | *Bug Fixes* | [3626](https://github.com/openhab/openhab-webui/pull/3626) | Set options on cronstrue to treat 1 as sunday |
|  |  | [3627](https://github.com/openhab/openhab-webui/pull/3627) | Charts: Fix oh-time-axis doesn't adjust begin/end for series with offset |
|  |  | [3642](https://github.com/openhab/openhab-webui/pull/3642) | Fix groups not saved when adding points or equipment to model |
|  |  | [3647](https://github.com/openhab/openhab-webui/pull/3647) | Fix blank screen if simple navbar is enabled |
|  |  | [3650](https://github.com/openhab/openhab-webui/pull/3650) | Fix searchbar in binding selection when adding Thing |
|  |  | [3653](https://github.com/openhab/openhab-webui/pull/3653) | oh-swiper: Don't set swiper-slide width to 100% |
|  |  | [3654](https://github.com/openhab/openhab-webui/pull/3654) | Overview tab: Remove extraneous top space |
|  |  | [3656](https://github.com/openhab/openhab-webui/pull/3656) | Script editor: Allow return outside functions/global return |
|  |  | [3658](https://github.com/openhab/openhab-webui/pull/3658) | Fix sideffects in measurement/status badges |
|  |  | [3662](https://github.com/openhab/openhab-webui/pull/3662) | Fix Main UI load fails if implicit user role is disabled |
|  |  | [3663](https://github.com/openhab/openhab-webui/pull/3663) | Persistence health page: Fix invalid problem link |
|  |  | [3665](https://github.com/openhab/openhab-webui/pull/3665) | generic-widget-component: Only bind $attrs to parent element |
|  |  | [3673](https://github.com/openhab/openhab-webui/pull/3673) | Thing page: Fix Z-Wave network viewer action, thing action caching, action config groups |
|  |  | [3677](https://github.com/openhab/openhab-webui/pull/3677) | `oh-*-card` widgets: Fix style applied to both oh-card and child component |
|  |  | [3681](https://github.com/openhab/openhab-webui/pull/3681) | Charts/Analyzer: Fix rotation issue |
|  |  | [3684](https://github.com/openhab/openhab-webui/pull/3684) | Model: Fix JS error on Item selection |
|  |  | [3687](https://github.com/openhab/openhab-webui/pull/3687) | oh-map/oh-plan: Fix various Leaflet related issues |
|  |  | [3705](https://github.com/openhab/openhab-webui/pull/3705) | Transformation edit: Fix sheet not closed & Add tip for channel transformation |
|  |  | [3706](https://github.com/openhab/openhab-webui/pull/3706) |  Fix empty `plusNanos()` code generation |
|  |  | [3707](https://github.com/openhab/openhab-webui/pull/3707) | oh-knob: Fix circle not filled & Can't control Item with NULL/UNDEF state |
|  |  | [3709](https://github.com/openhab/openhab-webui/pull/3709) | oh-video: Fix video.js player loading lifecyle |
|  |  | [3719](https://github.com/openhab/openhab-webui/pull/3719) | oh-block/widget-mixin: Make code more robust to missing values |
|  |  | [3732](https://github.com/openhab/openhab-webui/pull/3732) | Model: Fix expansion state reset on returning into model |
|  |  | [3733](https://github.com/openhab/openhab-webui/pull/3733) | useModelStore: Ensure required elements are present when converting to ModelItem |
|  |  | [3741](https://github.com/openhab/openhab-webui/pull/3741) | oh-list: Fix various issues when editing |
|  |  | [3748](https://github.com/openhab/openhab-webui/pull/3748) | oh-colorpicker-item: Add missing space between colorpicker and toggle |
|  |  | [3749](https://github.com/openhab/openhab-webui/pull/3749) | Developer sidebar: Fix expression tester doesn't display falsy values |
|  |  | [3750](https://github.com/openhab/openhab-webui/pull/3750) | Fix stylesheet config not applied to oh-block, oh-grid-col, oh-grid-row |
|  |  | [3754](https://github.com/openhab/openhab-webui/pull/3754) | oh-input: Fix reference to getVariableScope method |
|  |  | [3760](https://github.com/openhab/openhab-webui/pull/3760) | oh-canvas-item: Fix 0 values for x, y, w, h config parameters ignored |
|  |  | [3761](https://github.com/openhab/openhab-webui/pull/3761) | f7-list-group css: Fix style regression from grouped list indentation fix |
|  |  | [3775](https://github.com/openhab/openhab-webui/pull/3775) | Prevent padding metadata value with space when value is missing |
|  |  | [3776](https://github.com/openhab/openhab-webui/pull/3776) | useThingEditStore: Fix firmware data no reset if not available |
|  |  | [3778](https://github.com/openhab/openhab-webui/pull/3778) |  Ensure directives are at the top |
|  |  | [3779](https://github.com/openhab/openhab-webui/pull/3779) | oh-canvas-item: Fix f7-swiper autoplay & Auto Size not working |
|  |  | [3780](https://github.com/openhab/openhab-webui/pull/3780) | oh-repeater: Manually bind attributes |
|  |  | [3781](https://github.com/openhab/openhab-webui/pull/3781) | widget-mixin: Fix JS error in childWidgetContext if widget not found |
|  |  | [3799](https://github.com/openhab/openhab-webui/pull/3799) | oh-swiper: Fix children cannot be added |
|  |  | [3809](https://github.com/openhab/openhab-webui/pull/3809) | Link details: Fix reactivity when invalid link removed |
|  |  | [3813](https://github.com/openhab/openhab-webui/pull/3813) | Health overview: Fix orphan links/semantic problems visible without entries |
|  |  | [3815](https://github.com/openhab/openhab-webui/pull/3815) | oh-plan/map-page: Fix stylesheets for leaflet pages |
|  |  | [3816](https://github.com/openhab/openhab-webui/pull/3816) | Thing details: Add checkbox to display EXPERT thing actions |
|  |  | [3817](https://github.com/openhab/openhab-webui/pull/3817) | oh-masonry: Fix style leak & Clean-up unused class from home |
|  |  | [3834](https://github.com/openhab/openhab-webui/pull/3834) | parameter-options: Fixed issue with parameter of type BOOLEAN that has specified options |
|  |  | [3838](https://github.com/openhab/openhab-webui/pull/3838) | Fix auto dark mode selection in Android app |
|  |  | [3860](https://github.com/openhab/openhab-webui/pull/3860) | oh-canvas-item: Fix f7-swiper autoplay not working on initial page rendering |
|  |  | [3868](https://github.com/openhab/openhab-webui/pull/3868) | Align x-axis and query to daysOfMonth for aggregated series |
|  |  | [3869](https://github.com/openhab/openhab-webui/pull/3869) | zwave: Fix zwave network map display in 5.1.x |
|  |  | [3889](https://github.com/openhab/openhab-webui/pull/3889) | item-state-preview: Fix toggle switch not being fully re-rendered on Item change |
|  |  | [3894](https://github.com/openhab/openhab-webui/pull/3894) | useStatesStore: Fix error in expression tester with =items formula |
|  |  | [3914](https://github.com/openhab/openhab-webui/pull/3914) | Item picker: Fix group list not updating when Item type filter changes |
|  |  | [3920](https://github.com/openhab/openhab-webui/pull/3920) | useStatesStore: Set `toString` override for ItemState & Fix overflow in developer sidebar |
|  |  | [3926](https://github.com/openhab/openhab-webui/pull/3926) | Fix screen.viewAreaWidth and screen.viewAreaHeight not available in widget editor |
|  |  | [3928](https://github.com/openhab/openhab-webui/pull/3928) | Fix Vue warns on semantic model pages |
|  |  | [3937](https://github.com/openhab/openhab-webui/pull/3937) | items-detail: Fix back navigation when deleting item |
|  |  | [3955](https://github.com/openhab/openhab-webui/pull/3955) | Fix duplicate page not working |
|  |  | [3958](https://github.com/openhab/openhab-webui/pull/3958) | Charts: Fix add/subtract period doesn't account for different month lenghts |
|  |  | [3964](https://github.com/openhab/openhab-webui/pull/3964) | widget-edit: Add missing horizontal padding to props dialog note |
|  |  | [3972](https://github.com/openhab/openhab-webui/pull/3972) | useStatesStore: Fix incorrect type definition for TrackedItems |
|  |  | [3978](https://github.com/openhab/openhab-webui/pull/3978) | oh-input: Fix value computation for variables |
|  |  | [3990](https://github.com/openhab/openhab-webui/pull/3990) | oh-masonry: Fix missing oh-placeholder-widget |
|  |  | [3992](https://github.com/openhab/openhab-webui/pull/3992) | Update OpenAPI REST client |
|  |  | [3995](https://github.com/openhab/openhab-webui/pull/3995) | Item details: Eliminate whitespace in item title |
|  |  | [3996](https://github.com/openhab/openhab-webui/pull/3996) | Fix framework7 menu pointer styling |
|  |  | [3998](https://github.com/openhab/openhab-webui/pull/3998) | Home edit: Fix formatting issues |
|  |  | [3999](https://github.com/openhab/openhab-webui/pull/3999) | oh-map-page: Update map on darkMode changes |
|  |  | [4005](https://github.com/openhab/openhab-webui/pull/4005) | Charts: Correct type def for future parameter |
|  |  | [4009](https://github.com/openhab/openhab-webui/pull/4009) | useWidgetContext: Fix issue where slots can be undefined |
|  |  | [4015](https://github.com/openhab/openhab-webui/pull/4015) | oh-plan-page: Fix leaflet-div-icon CSS overwrite & Refactor marker code |
|  |  | [4016](https://github.com/openhab/openhab-webui/pull/4016) | Thing inbox: Fix "Add as Thing" dialog width to adjust to button text size |
|  |  | [4017](https://github.com/openhab/openhab-webui/pull/4017) | oh-stepper: Fix `enableInput` always shows 0 & Refactor to TS |
|  |  | [4020](https://github.com/openhab/openhab-webui/pull/4020) | Charts: Don't enable boundary & itemState for forecast charts |
|  |  | [4023](https://github.com/openhab/openhab-webui/pull/4023) | Add Items from Thing: Fix expert mode code tab empty |
|  |  | [4026](https://github.com/openhab/openhab-webui/pull/4026) | API explorer: Add basic auth support |
|  |  | [4028](https://github.com/openhab/openhab-webui/pull/4028) | item-persistence-detail: Fix error when no persistence config is defined for a service |
|  |  | [4029](https://github.com/openhab/openhab-webui/pull/4029) | connection-health-mixin: Adjust to hey-api usage |
|  |  | [4031](https://github.com/openhab/openhab-webui/pull/4031) | Prevent widget popups accessing .slots from crashing |
|  |  | [4032](https://github.com/openhab/openhab-webui/pull/4032) | Link edit: Fix link profile dirty issue |
|  |  | [4034](https://github.com/openhab/openhab-webui/pull/4034) | Model: Fix channel link edit navigation broken |
|  |  | [4036](https://github.com/openhab/openhab-webui/pull/4036) | list navigation: Fix middle-mouse button navigation |
|  |  | [4037](https://github.com/openhab/openhab-webui/pull/4037) | Widgets: Transform prop parameter default value to parameter type |
|  |  | [4038](https://github.com/openhab/openhab-webui/pull/4038) | Pages: Fix variables on (overview) page not working |
|  |  | [4047](https://github.com/openhab/openhab-webui/pull/4047) | Config sheet: Fix defaultValues for multiple options parameter not applied |
|  |  | [4054](https://github.com/openhab/openhab-webui/pull/4054) | oh-gauge-card: Fix sizing issue when action is set |
|  |  | [4057](https://github.com/openhab/openhab-webui/pull/4057) |  Fix incorrect `use wrapper` directive |
|  |  | [4058](https://github.com/openhab/openhab-webui/pull/4058) | Chart designer: Fix series list overflow |
|  |  | [4060](https://github.com/openhab/openhab-webui/pull/4060) | Blocks: Fix links in block-list |
|  |  | [4061](https://github.com/openhab/openhab-webui/pull/4061) | useWidgetContext: Fix not (fully) reactive to `context` input |
|  |  | [4073](https://github.com/openhab/openhab-webui/pull/4073) | Analyzer: Fix axis split applying incorrect values |
|  |  | [4074](https://github.com/openhab/openhab-webui/pull/4074) | Widget config: Fix multiple options param with no selected opts not set |
|  |  | [4106](https://github.com/openhab/openhab-webui/pull/4106) | Revert "list navigation: Fix middle-mouse button navigation (#4036)" |
|  |  | [4109](https://github.com/openhab/openhab-webui/pull/4109) | list-navigation: Fix middle-mouse navigation |
|  |  | [4112](https://github.com/openhab/openhab-webui/pull/4112) | useStatesStore: Reactivity fixes |
|  |  | [4121](https://github.com/openhab/openhab-webui/pull/4121) | Code editor: Fix vim save |
|  |  | [4122](https://github.com/openhab/openhab-webui/pull/4122) | oh-input: Fix parts of value appended as unit for complex formatted states |
|  |  | [4123](https://github.com/openhab/openhab-webui/pull/4123) | Model page: Fix subnavbar icon color for filled theme |
|  |  | [4128](https://github.com/openhab/openhab-webui/pull/4128) | Setup Wizard: Fix add-on search in description |
|  |  | [4131](https://github.com/openhab/openhab-webui/pull/4131) | Add-on store: Make back link return to Thing details / choose binding |
|  |  | [4133](https://github.com/openhab/openhab-webui/pull/4133) | Fix rule module reordering bug |
|  |  | [4134](https://github.com/openhab/openhab-webui/pull/4134) | Widget edit: Don't cache expressions in edit mode & throttle rerender on input |
|  |  | [4140](https://github.com/openhab/openhab-webui/pull/4140) | API explorer: Line up the response code, description, details & links |
|  |  | [4160](https://github.com/openhab/openhab-webui/pull/4160) | useThrottleFn: Configure useThrottleFn to guarantee function is executed |
|  |  | [4163](https://github.com/openhab/openhab-webui/pull/4163) | Charts: Fix inconsistencies with `week`/`weekday` fixed to start on Sunday vs. depending on locale |
|  |  | [4165](https://github.com/openhab/openhab-webui/pull/4165) | Fix token auth on SSE reconnection |
|  |  | [4167](https://github.com/openhab/openhab-webui/pull/4167) | item-form: Allow copying of fields in list-input in model-detail-pane when disabled |
|  |  | [4170](https://github.com/openhab/openhab-webui/pull/4170) | WebSocket util: Unify close/cleanup logic |
|  |  | [4175](https://github.com/openhab/openhab-webui/pull/4175) | Items list: Fix virtual-list rendering on hard refresh |
|  |  | [4184](https://github.com/openhab/openhab-webui/pull/4184) | Disable UPPERCASE capitalization of f7-button text |
|  |  | [4194](https://github.com/openhab/openhab-webui/pull/4194) | Fix log dock obscuring the unpinned side menu |
|  |  | [4195](https://github.com/openhab/openhab-webui/pull/4195) | Fix app drawer when dev sidebar is open |
|  |  | [4210](https://github.com/openhab/openhab-webui/pull/4210) | Sitemap edit: Various fixes |
|  |  | [4229](https://github.com/openhab/openhab-webui/pull/4229) | Log viewer: Fix dock y-overflow when window height is reduced |
|  |  | [4230](https://github.com/openhab/openhab-webui/pull/4230) | Log viewer: Fix details popup looses data on buffer overflow |
|  |  | [4233](https://github.com/openhab/openhab-webui/pull/4233) | Code editor: Add `input` to globals for JS linter |
|  |  | [4256](https://github.com/openhab/openhab-webui/pull/4256) | Widget edit: Fix defineVars not working |
|  |  | [4259](https://github.com/openhab/openhab-webui/pull/4259) | Code tabs: Fix incorrect heights & Cleanup v-codemirror styling |
|  |  | [4260](https://github.com/openhab/openhab-webui/pull/4260) | Fixes for navbar on mobile |
|  |  | [4262](https://github.com/openhab/openhab-webui/pull/4262) | Charts: Handle Day.js localized formatting errors |
|  |  | [4263](https://github.com/openhab/openhab-webui/pull/4263) | Analyzer: Fix diff_last/diff_first aggregations selection & Update ChartType.week label  |
|  |  | [4266](https://github.com/openhab/openhab-webui/pull/4266) | Semantic tag editor: Fix missing copy & revert buttons on narrow screens |
|  |  | [4269](https://github.com/openhab/openhab-webui/pull/4269) | Sitemap editor: Minor fixes |
|  |  | [4279](https://github.com/openhab/openhab-webui/pull/4279) | Properly support read-only block libraries |
|  |  | [4280](https://github.com/openhab/openhab-webui/pull/4280) | Sitemap Editor: Allow empty values in rules and mappings |
|  |  | [4292](https://github.com/openhab/openhab-webui/pull/4292) | Fix scrolling of "Copy File Definition" popup on narrow screens & Fix DSL "but only if" syntax highlighting |
|  |  | [4296](https://github.com/openhab/openhab-webui/pull/4296) | Rules list: Resurrect RUNNING status |
|  |  | [4297](https://github.com/openhab/openhab-webui/pull/4297) | Developer sidebar: Fix duplicate keys in events list v-for |
|  |  | [4299](https://github.com/openhab/openhab-webui/pull/4299) | Fix tabbed page navigation issues |
|  |  | [4300](https://github.com/openhab/openhab-webui/pull/4300) | Rule edit: Update rule code when the source changes |
|  |  | [4306](https://github.com/openhab/openhab-webui/pull/4306) | Log viewer: Fix log-viewer-card class style not applied |
|  |  | [4308](https://github.com/openhab/openhab-webui/pull/4308) | Block library editor: Fix blocks not refreshed on code change |
|  |  | [4309](https://github.com/openhab/openhab-webui/pull/4309) | Various safe area fixes |
|  |  | [4313](https://github.com/openhab/openhab-webui/pull/4313) | Setup wizard: Fix persistence strategy selection showing invalid translations |
|  |  | [4314](https://github.com/openhab/openhab-webui/pull/4314) | oh-nav-content: Fallback to localised backLink label |
|  |  | [4316](https://github.com/openhab/openhab-webui/pull/4316) | Add-ons store: Fix sections tab bar not displaying current tab |
|  |  | [4322](https://github.com/openhab/openhab-webui/pull/4322) | Fix oh-context variables no longer defined or scoped |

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

<a name="openhabian-compatibility">

#### check for compatibility</a>
openHABian will refuse to install or upgrade to openHAB 5.2 when it detects a 32 bit operating system.
This is because openHAB needs Java 21 but as of today, there is no JVM 21 package available known to work on 32 bit ARM platforms.
Note: this is not about the processor type but about 32/64 bitness of the operating system.
There have been both types of openHABian images for Raspberries and many of you users will still be on the 32 bit OS.
Check the output of `getconf LONG_BIT` to see what you're on.

If you are on 64 bit, proceed to

<a name="openhabian-upgrade">

#### upgrade</a>
1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If on Raspberry, it's optional but recommended to create an image copy of your SD card using menu option 54.
1. Switching to openHAB 5.2.0 release depends on what version you’re upgrading from:<br>
   a) If you have been running a 4.x or 5.x release version, select menu entry 03 “Install or upgrade to latest openHAB” option.<br>
   b) If you have been running a snapshot or milestone release of 5.x, select the first entry in menu option 41 (“Release”).

If you are still on 32 bit OS, you can stay with your current openHAB 4 setup or do the upgrade to 64 bit as described in the [openHAB 5.0.0 Release Notes](https://github.com/openhab/openhab-distro/releases/tag/5.0.0).

<a name="package-based-installations">

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install 5.2.0 and its optional add-ons with:

```sh
sudo apt-get install openhab=5.2.0-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=5.2.0-1
```

<a name="rpm">

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install 5.2.0 and its optional add-ons with:

```sh
sudo yum install openhab-5.2.0-1

## optional add-ons for offline installation ##
sudo yum install openhab-addons-5.2.0-1
```

<a name="manual-installations">

### Manual Installations

Official update scripts are available that let you update your 5.x installation to version 5.2:

#### Linux/macOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update 5.2.0
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion 5.2.0
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade">

### Breaking Changes that Require Manual Interaction after the Upgrade

#### Changes in Core

- Persistence extensions with QuantityType as input now return results in the item unit or logically derived unit instead of the system unit. This may require changes to rules if you relied on the return values to be in the system unit.

#### Changes in Main UI

- oh-canvas-items now use 100% of the height their bounding box and center vertically in that bounding box. While this fixes incorrect behaviour, it might change the appearance of your oh-canvas-layout pages. In that case, you need to adjust the bounding boxes through their resize handles.
- oh-category-axis startOnSunday parameter has been removed. For chartType = week, the chart will either start on Sunday or on Monday depending on your locale. For chartType = isoWeek, the chart will always start on Monday. 

#### Changes in Add-ons

##### AhaWasteCollection Binding
- A typo was corrected in the lightweight channel id, you may need to correct your configuration.

##### AirParif Binding
- Due to API evolutions pollens related information have been removed. They are now provided by Atmo France Binding.

##### Corona Stats Binding
- Due to EOL of the website, this add-on has been removed.

##### Matter Binding
- Contact sensors have now a contact-statevalue (mapping to Contact items) instead of the previous booleanstate-statevalue (mapping to Switch items).

##### Xiaomi Wifi devices (Mi IO) Binding
- Cloud login details have been depreciated at binding level. Add a new Cloud Connector Thing to to login with QR or userId.

##### MongoDB Persistence
- Support for database 3.6.x has been dropped. The add-on requires database version 4.0 or later.

##### MyBMW Binding
- Due to BMW security changes, this add-on does not work anymore and has been removed.

##### Piper TTS Voice
- Voice UIDs now contain the model quality. You need to setup your default voice again and adjust your rules & scripts for the changed voice UIDs.

##### Teleinfo Binding
- This binding has been rewritten to support the D2L ERL dongle. As a result, channels and channel types have changed, so you may need to recreate your Things and update your configuration.
