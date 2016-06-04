What is this?
=============

The server console is a simple tool that lets hosts modify server and game configuration at runtime. This includes kicking players, changing game mode, etc.

You can access it remotely via the simple command line-like GUI 'eduras-remoteclient'. When you open it, you are asked to specify the IP and port the RemoteConsoleClient runs on. The default port is 8888. After clicking 'OK', the client tries to connect. If it succeeds, it's going to display 'Connection Established' and you are asked to provide a password. When the authentication succeeded you can start using the commands listed in the table below. The format is like this: 'commandname arg1 arg2 arg3'. If there are less arguments than three, just leave them blank.

Available commands
==================

| Command        | Description                             | arg1                                                       | arg2           | arg3 |
|----------------|-----------------------------------------|------------------------------------------------------------|----------------|------|
| help           | Prints a list of all available commands | -                                                          | -              | -    |
| kick           | Kicks a player                          | playerId                                                   | -              | -    |
| map            | Changes map to given map                | map's name                                                 | -              | -    |
| mode           | Changes game mode                       | game mode's name ('deathmatch', 'teamdeathmatch', 'edura') | -              | -    |
| players        | Lists all players online                | -                                                          | -              | -    |
| respawn        | Lets target player respawn              | playerId                                                   | -              | -    |
| restartround   | Restarts the the current map            | -                                                          | -              | -    |
| shutdown       | shuts down server                       | -                                                          | -              | -    |
| load\_settings | Loads all settings specified in a file. | Path to file to load settings from                         | -              | -    |
| set            | Sets a single setting property.         | property name                                              | property value | -    |


