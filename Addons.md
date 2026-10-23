This section will cover actual addon development, focused primarily on the C ABI, and also briefly cover how C ABI bindings for other languages should be constructed.

# Intro
Our addon system relies on the C ABI (Application Binary Interface), which is most commonly used for dynamically-linked libraries (e.g. `.dll`, `.so`), which allows us to interface with any compatible, external code, independent of its source language.

All addons need to link to `addon_api.h` or an equivalent implementation.

# Addon Development
A bare-bones, basic addon that just prints when its loaded and unloaded could look like this.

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

The `addon_api.h` file serves as the primary source of documentation of what each part does, and what functions or events exist for an addon to use.

# Addon Bindings

Bindings are equivalent implementations of `addon_api.h` made for other languages, such as Rust.

```c
// Example C binding code
typedef struct {
  double x;
  double y;
  double z;
} bp_vec3;

struct {
  void (*sendMessage)(bp_player* player, const char* message);
} player;

typedef struct {
  bp_player* player;
  const char* message;
  bool cancel;
} bp_player_chat_event;
```

```rust
// Equivalent example Rust binding code
#[repr(C)]
pub struct bp_vec3 {
  pub x: f64,
  pub y: f64,
  pub z: f64
}

pub struct bp_api_player {
    pub sendMessage: Option<unsafe extern "C" fn(player: *mut bp_player, message: *const c_char)>,
}

#[repr(C)]
pub struct bp_player_chat_event {
    pub player: *mut bp_player,
    pub message: *const c_char,
    pub cancel: bool,
}
```