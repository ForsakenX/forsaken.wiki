# Documentation

- Use source code documentation format?
  - doxygen?
  - markdown?
- Document exactly how Forsaken 3d math / movement works?
- Write up detailed documentation on the engine?





# Compiling

- compile without warnings and/or `-Werror`
- replace lua network with libcurl to simplify deps?
  - https://curl.haxx.se/libcurl/c/libcurl-tutorial.html
- try using brew gcc on osx for building?
  - https://gist.github.com/zenkay/3237860
- osx
  - build multi platform (32/64bit) bundles
    - https://github.com/ForsakenX/forsaken/issues/56
  - create nice repo for easily bundling Forsaken
- mingw
  - support d3d9?
  - 64bit versions for windows?
- SDL
  - targets?
    - ps4 / xbox
      - http://code.google.com/p/libsdl360x/
    - android



# Platforms

- Emscripten
- Chrome Native API??
- Finish Pandora Port
- Crystal :] ?



# Testing

- Use sikuli to validate builds?



# Bot Mode

- Build forsaken as a shared library and headers so anyone could FFI bind to it?




# Wiki

- make the wiki nicer?
  - TOC: https://github.com/hybridgroup/GitHub-Wikifier




# Rendering

- FishEye?
  - http://www.strlen.com/gfxengine/fisheyequake/
- Option to switch between rag doll (Tom Cruise) flying out of ship vs Guts on ship death
  - votes = silence
- Better explosions and other textures?



# Networking

- Send forsaken p2p related events to the server for debugging syncing issues?
- Nat
  - Wait for ipv6?
  - Fix nat punch through implementation?
  - Support UPNP (lion has some code for this)
  - PWNAT
    - Add pwnat like support to forsaken
    - http://samy.pl/pwnat


# Presentation

- New forsaken intro video
  - Mathias Gorf started to build one but we never got mp4 supported added into forsaken.



# Inputs

- New types of mouse sensitivity profiles?
  - exponential curve for slow/fast controls?
    - This way you could move slower for mouse control and then move faster to do a full 360 etc..
