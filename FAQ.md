## CD Audio / Music

This was removed a long time ago because it used a Microsoft specific cd api which would not work for other systems.

We also moved away from using the old CD in general since we've updated textures, folder layouts, and various other things.

We may one day add ability to play music in game back through other means.

## Wrong Joystick Button Name

SDL moved to the newer Microsoft controller api.

This controller api broke conventions with previous api's causing button mappings to drift from the standard.

Hence older controller may report incorrect button names.

There isn't much we can do about this short of making hard coded fixes for every single type of controller affected which we currently have no plans to do.