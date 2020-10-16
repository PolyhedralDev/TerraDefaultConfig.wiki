# Introduction

We will guide you through the process of creating your own world!
This guide assumes that you have a running minecraft server with Terra installed and working (i.e. no errors during server startup).

# Preparations

This section explains how you create your own configuration set that you then can edit to change the way your world looks like. More detail can be found here [[Config Packs]].

* find the `/plugins/terra/packs/default` folder in your minecraft folder directory.
* make a copy of that `default` folder with a name of your choice, e.g. `gaia`, such as `/plugins/terra/packs/gaia`. Please note that `gaia` is just the name of the generator, not the world. This name will not be visible to your players.
* in your new `gaia` folder, find the `pack.yml` and open it in a text editor
* the first line, where it says `id: DEFAULT`, change it to `id: GAIA`
## Changing your main world
If you want this generator to change your default world, find the `bukkit.yml` file in your minecraft folder root and open it in a text editor. Then change the lines below `worlds` to this here:
```yaml
     worlds:
        world:
          generator: Terra:GAIA
```
## Adding another world
If you want to add a new world on top of your existing worlds, you can also use multiverse to add a new world with this new generator:
Go to your server console and enter this line:
```
mv create newworld NORMAL -g TERRA:GAIA
```
Change the `newworld` to whatever your new world is supposed to be called in-game.




