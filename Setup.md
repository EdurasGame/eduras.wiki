Getting started
===============

This quick start guide explaints how to install and play Eduras?.

## Requirements
- Windows or Linux
- Java 7 or newer

> In order to play, a running *Server* is required. In order to start and setup a server, see below.

## GameClient

### Starting the client

#### Using an executable
> Note: By default, the client and server version must be identical to be able to connect. To skip version checking, add the commandline parameter `debug=true`.

Download the eduras installer `eduras-setup.jar` from the launcher repo. The installer will download and prepare the latest Eduras?-version from GitHub.
You can select a directory where to install Eduras? to.

In the install directory, you will find a bash/commandline script that starts the eduras client.

#### From eclipse
You have to copy the `data`-folder of `eduras-res` repository into the `bin/` folder where compiled classes are stored, otherwise the client will refuse to start.

Run `de.illonis.eduras.gameclient.EdurasClient`.

### Connecting to a game server

You should now see a form asking you for your credentials. Choose a username and connect Make sure you have a working Internet connection. If you have put in the correct data you will get to the server browser window. Below the Eduras? icon pick your username that will be shown as your name when you have connected to the server. You can choose whether you want to be player or spectator by selecting the respective option next to the username textfield. In the window below that it shows you the available Online and LAN servers. Select the server you want to connect to and press 'Connect' or double click that server.

### Controls

[![What is what](images/controls.png)](images/controls.png)
A typical game frame

If everything worked out OK, you should see a lot of colors now. You are the circle in the middle. In the top, it tells you what game mode you are playing, in the bottom left you can see a yellow health bar and your items, in the bottom right you can see the match chat. You can look around by moving your mouse pointer to the position you want to look towards. By pressing WASD you can move up, left, down and right respectivly. The grey areas are usually spots you cannot go, black areas are accessible. Circles that have a different color than blue or red (which are other players) are items. Touch such an item to pick it up. Once you pick it up, it appears in the item inventory in the bottom left corner. You can use the item by pressing the respective number that is said above your item's inventory slot. For example, if you picked your first item, it will appear in the slot \#1. So press '1' to use it. Most items make use of what you look at. So make sure you point towards the right direction when using items!

## Server

### Starting the server
> Note: By default, the server searches for a version file in the `bin/` location. For developing from eclipse add the commandline parameter `debug=true`.

#### Using an executable
Download `eduras-server.jar` from releases and execute it:
```
java -jar eduras-server.jar
```

#### From eclipse
Run `de.illonis.eduras.EdurasServer`.

### Start parameters
You can pass additional start parameters to the server by adding values in the form `param1=value1 param2=value2 ...` where paramX is one of the following:

| parameter | description |
|-----------|-------------|
|port | Port of the Eduras? server.|
| name| Name of Eduras? server|
|    serverhostaddress| The address under which the server shall register itself at the metaserver. |
|    registeratmetaserver| Tells whether the server shall register at the metaserver. Values: true/false. |
|    loglimit | Set the loglimit for all outputs.|
|    localconsole | Tells whether the local console shall be run or not. Values: true/false.|
|    remoteconsoleport | Sets the port of the remoteconsole.|
|    remoteconsole | Determines whether a remoteconsole shall be run or not. See [ServerConsole Usage](/EdurasGame/eduras/wiki/ServerConsole Usage)|
|    remoteconsolepassword | Sets the password of the remoteconsole.|
|    startmap | Sets the map the server is started with.|
|    startgamemode | Sets the gamemode the server is started with.|
|    startconfig | Path to config file to be loaded initially.|
