Also see the top level [[FAQ]] for more information.

There is also the [[Troubleshooting FAQ]] for other issues.


## Are there any other Forsaken related sites ?

* http://fly.thruhere.net/fsplanet - Old site kept alive since it contains information and downloads for the original Forsaken
* https://en.wikipedia.org/wiki/Forsaken_(video_game) - Information on wikipedia about original Forsaken.
* http://www.webincredibles.com/forsaken/ - A site built by one of the Forsaken players.
* http://www.thc-clan.de - A clan that use to play Forsaken and may still have some info up.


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

