## Download / Installation / Latest Version / Textures ?

Currently the most updated version + textures can be found here: http://fly.thruhere.net/~silence/latest.html

## Request a Feature or Submit a Bug ?

Bugs and Feature Requests are in the [issue tracker](https://github.com/ForsakenX/forsaken/issues).


## General list of Players ?

A semi updated list is here: [[Players]]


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

## Router / Port Forwarding

You must have your UDP port 2300 (by default) forwarded and that's it...

You can change which port is used but the external to internal mapping must be 1 to 1 meaning 2300 -> 2300 or 2301 -> 2301 etc...

## Hosting Games

See above...

## Joining Games

See above...

There is an exception when joining as the first player in which case you'll get in even without your port forwarded.

This is a great feature for those who are behind firewalls they don't control like at a campus or hotel.

This works because of the same reason your allowed to visit any web page (the host has their port open and you connected to them)...

## My game doesn't show up in the list

Is your port 2300 open ?  You can find out by joining the chat (for chat info see main wiki page) and typing !test at which point FsknBot will let test to see if it can join your game (this means you must be hosting a game obviously)...

In network settings do you have "send tracker updates" enabled ?

## List of key names for using in the pilots file

[[Pilot KeyMaps]]

## Wide Screen

You may need to pass -aspect:x:y on the command line to stop stretching.

## Caps Lock Button

Set SDL_DISABLE_LOCK_KEYS=1 in your environment to make it act like a normal button.

## Keyboard Shortcuts

Check out [[Keyboard Shortcuts]] page for a list.

## Command Line Switches

Check out [[Command Line]] for more information.

## Platforms

Forsaken is currently used and tested by players on Linux, Mac, and Windows/Wine.

* Linux - See the [[Linux FAQ]] for more information.
* Mac OSX - READ the information on this page: http://fly.thruhere.net/download/versions/mac/