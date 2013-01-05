# Debug Info

Add -debug to the command line.

Use DebugPrintf( format, ... ) to print to stderr

Use Msg( format, ... ) to create a pop up window for errors that the player should be alerted to before the game bails out.

> Note, that Msg is mapped to DebugPrintf since we need to think about a cross platform way to pop up a window.  Supposedly a common technique is to embed a basic low res font into the source it self since most likely you'll still be able to get that basic font rendered to the screen.  If not then something so bad happened that the system should provide an alert to the user that the program had an issue running.