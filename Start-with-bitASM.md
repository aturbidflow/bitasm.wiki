## Template:
To start a bitASM app you just should use [the boilerplate from the repo](https://github.com/aturbidflow/bitasm). No backend code is needed. 

### The BitASM app template has following sections:
* Usual html `<head>` section, where you are linking your styles and scripts
* Commented mapping section is just a helper to find your addresses
* `<div class=”screen” id=”addr0x00000000”>` is a screen block that shows current screen. By default is contains loading screen.
* `<div class=”memory”>` - everything inside this block will be hidden.

### Restrictions
* Your app should contain at least one screen besides 0x0 – it should have address 0x00000001 and will be shown after media content loading.
* Each image and audio inside the body will be preloaded. If you are using images for templates – use ximg tag instead (See [xImg](/aturbidflow/bitasm/wiki/API#ximg)). For audios just do not set preload attribute.