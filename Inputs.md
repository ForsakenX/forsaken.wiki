## Files

See config.* controls.* and input* files.

Also see title.c for information on menu handling.

## SDL

### Keyboard

See input* for more information.

SDL has two main modes of using the keyboard:

* unicode/text-input mode during typing areas such as text messaging.

* key state - here we're treating the keyboard more as a raw controller and just looking for key press info.

At game startup we enumerate the list of keys from SDL to build up vkey_maps structure holding keys -> names.

Old directx supported a buffered keyboard handle which would buffer keystrokes so you wouldn't miss any while the player is typing a text message etc.. We simulate this in input_sdl*.

## Joysticks

See input_sdl.* and input.h for more information.

Most support that we had in DirectX exists.

See [[FAQ]] for information on button name mappings.

## Configs

See configs.* and pilots folder.
