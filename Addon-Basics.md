Our addon system relies on the C ABI (Application Binary Interface), which is most commonly used for dynamically-linked libraries (e.g. `.dll`, `.so`), which allows us to interface with any compatible, external code, independent of its source language.

All addons need to link to `addon_api.h` or an equivalent implementation.

A bare-bones, basic addon that does nothing could look like this.
```c
#define ADDON_API_IMPLEMENTATION
#include "addon_api.h"

void OnLoad(const bp_api* api, const bp_addon_load* ev) {
	api->log.info(api, "Addon loaded!");
}
void OnUnload(const bp_api* api, const bp_addon_unload* ev) {
	api->log.info(api, "Addon shutting down...");
}

bp_addon_info bp_addon(const bp_api* api) {
	return (bp_addon_info){
		.id = "new_addon",
		.name = "New Addon",
		.version = "1.0.0",
		.events = {
			.addonLoad = OnLoad,
			.addonUnload = OnUnload,
		},
	};
}
```