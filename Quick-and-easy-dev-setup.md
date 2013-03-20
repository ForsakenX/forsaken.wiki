This tiny walk through will get you boot strapped quickly but it's
no substitute for the [[Compiling]], [[Development]] and don't forget
the [[Contributing]] sections!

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
mkdir -f savegame logs configs pilots
```

# Compile all the required libraries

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

I generally make a few wrappers for make/run.sh that have
common shortcuts I might use which is really up to your
personal workflow.

Hell you don't even need to use them if you built the libs
your self or installed via system packages, your call...

# Using another game folder

In this setup you don't need to worry about -chdir since
your forsaken folder IS your game folder..

If you ever want to use another folder then just pass -chdir
as the last option pointing to your game folder..