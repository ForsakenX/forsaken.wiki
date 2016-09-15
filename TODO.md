# documentation

- Use source code documentation format?
  - doxygen?
  - markdown?
- Document exactly how Forsaken 3d math / movement works?





# compiling

- compile without warnings and/or `-Werror`
- replace lua network with libcurl to simplify deps?
  - https://curl.haxx.se/libcurl/c/libcurl-tutorial.html
- try using brew gcc on osx for building?
  - https://gist.github.com/zenkay/3237860
- osx
  - build multi platform (32/64bit) bundles
  - create nice repo for easily bundling Forsaken
- mingw
  - support d3d9?




# Bot Mode

- Build forsaken as a shared library and headers so anyone could FFI bind to it?




# github

- make the wiki nicer?
  - TOC: https://github.com/hybridgroup/GitHub-Wikifier




# rendering

- FishEye?
  - http://www.strlen.com/gfxengine/fisheyequake/



# networking

- Send forsaken p2p related events to the server for debugging syncing issues?



# presentation

- New forsaken intro video
  - Mathias Gorf started to build one but we never got mp4 supported added into forsaken.



# inputs

- New types of mouse sensitivity profiles?
  - exponential curve for slow/fast controls?
    - This way you could move slower for mouse control and then move faster to do a full 360 etc..
