## How do I get ProjectX ?

See: [[Download and Installation]]


## How do I request a feature or submit a bug ?

Bugs and Feature Requests are in the [issue tracker](https://github.com/ForsakenX/forsaken/issues).


## How many people still play ?

A semi updated list is here: [[Players]]


## What is forsaken game play like ?

Forsaken is generally considered a [six degrees of freedom](https://en.wikipedia.org/wiki/Six_degrees_of_freedom) / 360 shooter.  It was originally a clone of the Descent series with a different story line and emphasis on balanced weapons, fast arcade like feel, state of the art rendering (in it's day), tripple cording for faster flying.


## What games are similar to forsaken ?

Forsaken is not really considered a space sim because:

* Letting go of the throttle brings you to a halt almost instantly
* All the levels are *inside* space stations most even on earth
* Your not flying a ship but something more like a hover bike

With that established Forsaken is most closely (in fact a clone) related to Descent.

Descent 3 was released after Forsaken and is probably the most similar since it includes tripple cording.

See: [[Descent Info]]


## Are there any other Forsaken related sites ?

* http://fly.thruhere.net/fsplanet - Old site kept alive since it contains information and downloads for the original Forsaken
* https://en.wikipedia.org/wiki/Forsaken_(video_game) - Information on wikipedia about original Forsaken.
* http://www.webincredibles.com/forsaken/ - A site built by one of the Forsaken players.
* http://www.thc-clan.de - A clan that use to play Forsaken and may still have some info up.



## How do I play music in the game ?

This was removed a long time ago because it used a Microsoft specific cd api which would not work for other systems.

We also moved away from using the old CD in general since we've updated textures, folder layouts, and various other things.

We may one day add ability to play music in game back through other means.


## Why are my joystick button names are wrong ?

SDL moved to the newer Microsoft controller api.

This controller api broke conventions with previous api's causing button mappings to drift from the standard.

Hence older controller may report incorrect button names.

There isn't much we can do about this short of making hard coded fixes for every single type of controller affected which we currently have no plans to do.


## How do I play lan games ?

Generally just try it out first and see if you have issues.

The built in game list only supports internet (external) ip's so if you try to use it to join lan game then it will only work if your router is smart enough to loop the packets from internal <> external <> internal again...

If you want to play with others on the internet as well then generally have your local players join first and it should just work fine.  Again you can try to have them join your private address if joining the external doesn't work.

If you want players to join later then they need to have their ports forwarded properly to each pc.  Port mappings must use the same number externally/internally hence 2300 -> 2300 , 2301 -> 2301 etc...


## How do I setup my router / port forward ?

You must have your UDP port 2300 (by default) forwarded and that's it...

You can change which port is used but the external to internal mapping must be 1 to 1 meaning 2300 -> 2300 or 2301 -> 2301 etc...

You can confirm the port is setup correctly by joining the chat (see main wiki page) and typing !test at which point FsknBot will let test to see if it can join your game (this means you must be hosting a game obviously)...


## How do I host a game ?

Death Match -> Host

Also see above for information on setting up port forward...

In network make sure you have "send tracker updates" other wise someone would need to know your ip/hostname to join your game.


## How do I join a game ?

First see above for information on setting up port forward...


## How come I can get in as the first player only ?

There is an exception when joining as the first player in which case you'll get in even without your port forwarded.

This is a great feature for those who are behind firewalls they don't control like at a campus or hotel.

This works because of the same reason your allowed to visit any web page (the host has their port open and you connected to them)...


## What key-names can I use in the pilots file ?

[[Pilot KeyMaps]]



## My wide screen monitor/tv seems stretched out ?

You may need to pass -aspect:x:y on the command line to stop stretching.



## My caps lock button doesn't work ?

Set SDL_DISABLE_LOCK_KEYS=1 in your environment to make it act like a normal button.



## Where is the keyboard shortcuts documented ?

Check out [[Keyboard Shortcuts]] page for a list.



## What command line switches are there ?

Check out [[Command Line]] for more information.



## What platforms does Forsaken/ProjectX run on?

Forsaken is currently used and tested by players on Linux, Mac, and Windows/Wine.

* Linux - See the [[Linux FAQ]] for more information.
* Mac OSX - READ the information on the mac download page: [[Download and Installation]]



## What changed from original Forsaken to this version ?

You can look at the [issue tracker](https://github.com/ForsakenX/forsaken/issues), [commit history](https://github.com/ForsakenX/forsaken/commits/master) and [Wiki](https://github.com/ForsakenX/forsaken/wiki) for detailed information.

There is also some a [[Changes]] list generated by hand.



## How long have we been working on Forsaken source ?

We received the source code August 22nd 2007.
