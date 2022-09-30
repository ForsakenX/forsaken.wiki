Quickly bootstrap a local development setup.

Also see:
- [[Compiling]]
- [[Development]]
- [[Contributing]]



# Pick a place to put it

```shell
cd ~
```


# Clone Forsaken

An obvious note here is you most likely want to change this url
to clone your own fork of Forsaken if you want to make changes
and send us pull requests.  But you can always do that later
while still having ability to commit locally..

```shell
git clone https://github.com/ForsakenX/forsaken.git
```



# Use it as your game folder too

```shell
cd forsaken
git clone https://github.com/ForsakenX/forsaken-data.git data
git clone https://github.com/ForsakenX/forsaken-libs.git libs
mkdir -p savegame logs configs pilots
```



# Compile all the required 3rd party libraries

Pay attention to any errors.  These will mostly be missing
system packages needed for building.  An example is you will
need `mercurial` and `cmake` installed.

```shell
./libs/src/build.sh
```



# Compile Forsaken

```shell
./libs/make.sh
```



# Run Forsaken

```shell
./libs/run.sh
```



# Notes on Scripts

I generally make a few wrappers around `make.sh` and `run.sh`
that have common shortcuts for my workflow.



# Using another game folder

If you ever want to point to another asset folder for testing
then just pass `-chdir` as the last option pointing to your game
folder.

You don't need to do that here since in this case we treat this
folder as the game folder.