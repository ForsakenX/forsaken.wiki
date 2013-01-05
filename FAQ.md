## General list of Players ?

[[Players]]

## CD Audio / Music

This was removed a long time ago because it used a Microsoft specific cd api which would not work for other systems.

We also moved away from using the old CD in general since we've updated textures, folder layouts, and various other things.

We may one day add ability to play music in game back through other means.

## Wrong Joystick Button Name

SDL moved to the newer Microsoft controller api.

This controller api broke conventions with previous api's causing button mappings to drift from the standard.

Hence older controller may report incorrect button names.

There isn't much we can do about this short of making hard coded fixes for every single type of controller affected which we currently have no plans to do.

## Lan Games

Generally just try it out first and see if you have issues.

The built in game list only supports internet (external) ip's so if you try to use it to join lan game then it will only work if your router is smart enough to loop the packets from internal <> external <> internal again...

If you want to play with others on the internet as well then generally have your local players join first and it should just work fine.  Again you can try to have them join your private address if joining the external doesn't work.

If you want players to join later then they need to have their ports forwarded properly to each pc.  Port mappings must use the same number externally/internally hence 2300 -> 2300 , 2301 -> 2301 etc...