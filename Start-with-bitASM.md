## Template:
To start a bitASM app you just should use a [boilerplate from repo](https://github.com/aturbidflow/bitasm). No backend needed. 

### BitASM template has following sections:
* Usual html `<head>` section, where you link your styles and scripts
* Commented mapping section is just a helper to find your addresses
* `<div class=”screen” id=”addr0x00000000”>` is a screen block – shows current screen. By default is contains loading screen.
* `<div class=”memory”>` - everything inside this block will be hidden.

### Restrictions
* Your app should contain at least one screen except 0x0 – it should have address 0x00000001 and will be shown after the media loaded.
* Every image and audio inside body will be preloaded. If you are using images for templates – use ximg tag instead (See [xImg](/aturbidflow/bitasm/wiki/API#ximg)). For audios just do not set preload attribute.
