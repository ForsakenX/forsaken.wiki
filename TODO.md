# Dev Tooling

- Ability to reload textures from disk using hot key (for Dactil)
- Cleanup command line options. #98
  - Ability to specify level name on the command line. #136
- Crash detection and submission system #104
  - breakpad again?
- Clean up forsaken source #105
  - standard format
    - http://astyle.sourceforge.net/
  - naming
  - remove bjd notes
  - old comments
  - acclaim based info
```
astyle --style=allman --indent=force-tab --indent-classes --indent-switches --indent-namespaces --indent-labels --indent-preprocessor --indent-col1-comments --break-blocks --pad-oper --unpad-paren --align-pointer=name *.c *.h
```



# Bot

- Have game beacon include player scores?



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
- PhysFS?
- CI
  - Static Analysis?
  - https://github.com/ForsakenX/forsaken/issues/107




# Cleanup Engine

- Rewrite stats.c in lua ? #113
- Move hard coded info about characters/bosses/levels/missions into files?
- remove proprietary trademarks #222
- Get rid of battle files and just enumerate level directory for list ? #138
- Delete all scrolling-messages support ? #124
  - Seems to have been used for credits at end of game. But was never finished. And we probably don't care for it at this point.
- Clean out old un-used menu's #122
  - MENU_Start is some old menu system that was replaced follow the path adn delete it all



# Platforms

- Compile Forsaken to js using emscripten ? #110
  - Here is a cube2 demo: http://mozakai.blogspot.com/2012/07/bananabread-or-any-compiled-codebase.html
  - https://github.com/kripken/emscripten
  - http://mozakai.blogspot.com/2012/05/emscripten-opengl-webgl-conversion.html
  - https://dvcs.w3.org/hg/audio/raw-file/tip/webaudio/specification.html
  - Emscripten Forsaken w/ Web Based IDE ? #116
- Chrome Native API??
- Finish Pandora Port
- Crystal :] ?



# Testing

- Use sikuli to validate builds?
- Move towards a unit testing framework ? #227
  - Finish reading the C TDD Book?
  - http://throwtheswitch.org/white-papers/unity-intro.html




# Bot Mode

- Build forsaken as a shared library and headers so anyone could FFI bind to it?




# Wiki

- make the wiki nicer?
  - TOC: https://github.com/hybridgroup/GitHub-Wikifier
- google analytics?
  - http://githalytics.com/
- Add sections to wiki for using IDE's ? #115




# Installer

- Auto updating Forsaken installation. #114




# Rendering

- FishEye?
  - http://www.strlen.com/gfxengine/fisheyequake/
- Try out panoramic Forsaken view ? #214
  - http://strlen.com/gfxengine/panquake/
- Option to switch between rag doll (Tom Cruise) flying out of ship vs Guts on ship death
  - votes = silence
- Better explosions and other textures?
- Lighting
  - Per Pixel Lighting?
  - Deferred lighting https://github.com/ForsakenX/forsaken/issues/237
  - Shared Based? https://github.com/ForsakenX/forsaken/issues/64
- Try https://www.opengl.org/registry/specs/EXT/glx_swap_control_tear.txt
- Cube2 supposedly has osx bug fixes in it?
- Shared Memory? https://www.opengl.org/registry/specs/INTEL/map_texture.txt
- Shaders
  - Tessellation shader?
  - Tron like shader?
  - custom user shaders?
- Make CTF flags wave?
- Bump Mapping?
- Improved water surfaces like in cube2 at least?
- High beam like headlights?
  - https://picasaweb.google.com/108295825517655541338/Forsaken6dof#5789032231373185810
- Reflections and Shadows?
- Motion Blur Effect?
  - https://lh4.ggpht.com/_Lb8EsB49NSc/Suyn2GdXGnI/AAAAAAAAEMg/k9thYBu5QnM/s720/motion-blur.jpg






# Networking

- Authenticate players in game to validate they are who host says they are? #121
  - generate keys and challenge each other?
- Protect player names from being used by others in multiplayer games ? #120
  - create keys that lock down known player names?
- Allow blocked ip/name list ? #119
  - for host?
  - kick / ban?
- Lan game publishing ? #118
- Keep developing smasher.c to find new issues. #242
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



# Community

- Track active irc users and hosted games to show stats on server?
- Team based information in stats screen. #132
- Save single/multi player stats to server? #133
- Our own wikipedia page?


# GamePlay Ideas

- Ability to configure what weapons, shield, hull etc.. a player is spawned with? #134
- Random level select mode. #137
- Fix demo support?
- Portal Gun?
- Survival Mode? (like tekken survival mode)
- Racing Mode ? (mario cart)
- Unlimited Pickup Mode ?
- Everyone has Golden Mode ?
- flash grenade that can hurt on impact but mainly makes anyone looking at it blind?
- Would be nice if titan was smart enough not to back fire on your self...
- Forces extra players into watch mode instead of not letting them in?
- Option to make your own bullets/mines hurt you?
- Unlock enemy/boss weapons for use in multiplayer?
```
      spider mine
      fireball
      depth charge
      tentacles
      parasite mine
      smoke streamer
      plasma pack
      petro gel
      flares
      assassin missile
      goggles infer red
```



# Sound
- Port away from wav files for sound #247
  - http://nothings.org/stb_vorbis/
  - https://svn2.assembla.com/svn/AvP/trunk/3dc/vorbisPlayer.cpp


# Level Ideas

- Empty level with fog?
- outside levels?
- Port UT3 converted ship level w/ updates back to forsaken?
  - http://forums.epicgames.com/threads/639715-DM-Ship1998-and-DM-Ship2008
  - http://www.maps.forsakens.de/index.php/remository?func=startdown&id=20
- Extract new levels from N64 and PlayStation versions? #250


# Level Tools

- level editor?
  - blender work is already done
- Write a bsp generator?


# UI

- Weapon stats on how many kills you got with each weapon?
- Better UI system? (CEGUI?)


# Physics

- Use bullets physics engine for level collisions instead of BSP?
  - Once you have the mesh loaded into a BVH bullet tree then you can just do ray tests against it.
  - Forsaken currently does ray tests against BSP so the swap should be rather simple.
- Physics Cleanup #85
  - Move towards a centralized physics system that works more or less like pxr's and bullet.
  - Would be nice to remove the framelag tweak (multiplying by 71) out of the game.
  - Documenting exactly how physics is done and everywhere it's done.
  - Perhaps later we could even switch to something like Bullet which would give us ability to add things like soft bodies, destructible worlds etc but it would be quiet a bit of work.
  - I think everything should collide with everything including pickups against pickups and players against their own weapons or weapons against weapons etc.. But that's open for debate..



# Configs

- lua configs for everything?
- standard level formats?



# Accessibility

- Force all players to have different ships ? #96
- Built in ability to disable certain ships ? #97

