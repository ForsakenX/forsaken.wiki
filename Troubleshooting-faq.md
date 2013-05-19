FAQ's are broken up into the following sections:

* Main [[FAQ]]
* [[Technical FAQ]]
* [[Troubleshooting FAQ]]
* [[Networking FAQ]]




## How do I request a feature or submit a bug ?

Bugs and Feature Requests are in the [issue tracker](https://github.com/ForsakenX/forsaken/issues).



## How do I play music in the game ?

This was removed a long time ago because it used a Microsoft specific cd api which would not work for other systems.

We also moved away from using the old CD in general since we've updated textures, folder layouts, and various other things.

We may one day add ability to play music in game back through other means.


## I have two joysticks and buttons get assigned to the first one instead of the second one?

Only reported by one user so far: https://github.com/ForsakenX/forsaken/issues/275


## Why are my joystick button names are wrong ?

SDL moved to the newer Microsoft controller api.

This controller api broke conventions with previous api's causing button mappings to drift from the standard.

Hence older controller may report incorrect button names.

There isn't much we can do about this short of making hard coded fixes for every single type of controller affected which we currently have no plans to do.



## My wide screen monitor/tv seems stretched out ?

You may need to pass -aspect:x:y on the command line to stop stretching.



## My caps lock button doesn't work ?

Set SDL_DISABLE_LOCK_KEYS=1 in your environment to make it act like a normal button.
