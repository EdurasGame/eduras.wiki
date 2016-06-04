What's this about?
==================

This document describes the eventing mechanism and lists the available events.

Eventing mechanism
==================

For any network communication that passes information of what is going on at game logic level, we use so called 'events'. The game logic's only input are events, but it also generates events to be passed via network (the server sided logic) or to the gui (the client sided logic). Since the server calculates the effective state of the game, it must be able to throw events telling the client the state of the game or its changes. Thus we need to distinguish between events that are triggered by the server and events triggered by the client.

*Furthermore, every event has got a unique id. The id must be unique looking at all events and not only for the same event type.* Every event has got an id. Two distinct events shall have the same id if and only if they are treated equally by the game logic on the receivers side. The convention is that server events shall have ids from 101 to 199, client events from 1 to 99.

We have decided to introduce a third type of events, the so called NetworkEvents. Those are events which are not concerned with the actual game, but with the whole networking mechanisms behind. For example, there will be an event when a client connects or disconnected. NetworkEvents have ids between 200 and 299. GUI or Server implementers have to implement a 'NetworkEventListener' and set it on the GUI or Server.

To send the events via network, they must be serialized in some way. We decided to serialize them into a string starting with a '\#\#'. What follows *always* is the id of the event. If there is additional info, see the table below to recognize how it is serialized. The components of the additional information are seperated by '\#'.

Due to bad performance when playing on the Internet, we had to increase the speed by using UDP transmission when appropiate. That is, every event will either be transmitted via TCP or UDP. The NetworkPolicy interface contains a function that determines whether an event shall use TCP or UDP. So, whenever you think of a new event, make sure you assign it the right type of transmission. As a general rule, since UDP provides only unreliable (but faster) transmission, events that are transmitted frequently and where a single event is negligible such as the SET\_POS event, that is sent every 30ms to update your position, should use UDP. Events like OBJECT\_CREATE, that are mandatory to be received by the client must use TCP.

Creating a new event
====================

-   Create class extending GameEvent (or OwnerGameEvent or ObjectEvent) OR use setBoolean...

-   implement case in EventParser

-   depending on event, implement case in ClientLogic and/or ServerLogic

-   maybe add a new method in GameEventListener and write method in implementations

-   maybe create an new method in EventTriggerer and implement it in ServerEventTrigger.

Event list
==========

| Event                 | Protocol | Id=arg0 | Description                                                                    | arg1             | arg2            | arg3                |
|-----------------------|----------|---------|--------------------------------------------------------------------------------|------------------|-----------------|---------------------|
| SET\_POS\_UDP         | UDP      | 101     | Sets the position of an object to the given new values of x- and y-position.   | objectId         | newX            | newY                |
| SET\_OWNER            | TCP      | 102     | Sets the owner of an object to the given new owner.                            | objectId         | ownerId         |
| SET\_VISIBLE          | TCP      | 103     | Sets the visible attribute of a gameobject.                                    | objectId         | true || false   | -                   |
| SET\_COLLIDABLE       | TCP      | 104     | Sets the collidable attribute of a gameobject.                                 | objectId         | true || false   | -                   |
| SET\_POLYGON\_DATA    | TCP      | 105     | Sets polygon data of a dynamic polygon block.                                  | objectId         | first x         | first y (and so on) |
| SET\_POS\_TCP         | TCP      | 106     | Sets the position of an object to the given new values of x- and y-position.   | objectId         | newX            | newY                |
| SET\_VISION\_ANGLE    | TCP      | 107     | Sets vision angle of a gameobject                                              | objectId         | angle in degree |
| SET\_VISION\_RANGE    | TCP      | 108     | Sets vision range of a gameobject                                              | objectId         | radius          |
| SET\_VISION\_BLOCKING | TCP      | 109     | Sets whether a gameobject is visionblocking.                                   | objectId         | true/false      |
| SET\_MAP              | TCP      | 110     | Tells the client that the map has changed.                                     | Name of new map  |
| SET\_SIZE             | TCP      | 111     | Sets the size of a trigger area (mostly bases).                                | id of the base   | new width       | new height          |
| SET\_RENDER\_INFO     | TCP      | 112     | Sets the color and texture of an object.                                       | id of the object | new color       | new texture         |
| OBJECT\_CREATE        | TCP      | 120     | Tells that an object has been created.                                         | objectId         | ownerId         | typeId              |
| OBJECT\_REMOVE        | TCP      | 121     | Tells that an object has been removed.                                         | objectId         | -               | -                   |
| SET\_ITEM\_SLOT       | TCP      | 122     | Sets the item 'slotNum' in player 'ownerID's inventory to new item 'objectId'. | ownerID          | objectId        | slotNum             |
| ITEM\_CD\_START       | TCP      | 123     | Indicates that an item cooldown has started.                                   | objectId         |
| ITEM\_CD\_FINISHED    | TCP      | 124     | Indicates that an item cooldown has finished.                                  | objectId         |
| SET\_AMMU             | TCP      | 125     | Sets ammunition of a weapon                                                    | objectId         | newValue        |
| BUFF\_APPLIED         | TCP      | 126     | Notifies that a buff has been applied to a unit                                | objectId of unit | bufftype        |
| BUFF\_REMOVED         | TCP      | 127     | Notifies that a buff has been removed from a unit                              | objectId of unit | bufftype        |
| DEATH                 | TCP      | 131     | Indicates that a gameobject is dead.                                           | objectId         |
| SET\_HEALTH           | TCP      | 132     | Sets health of a gameobject to new value.                                      | objectId         | newHealth       |
| SET\_MAXHEALTH        | TCP      | 133     | Sets maximum health of a gameobject to new value.                              | objectId         | newMaxHealth    |
| SET\_TEAM\_RESOURCE   | TCP      | 134     | Sets resource amount for a team.                                               | teamId           | newAmount       |
| SET\_GAMEMODE         | TCP      | 140     | Sets game mode to a new mode.                                                  | newMode          |
| SET\_INTERACTMODE     | TCP      | 141     | Sets interact mode of a player.                                                | ownerId          | newMode         |
| BASE\_CONQUERED       | TCP      | 142     | Denotes that a neutral area was conquered by a team.                           | baseId           | teamId          |
| SET\_KILLS            | TCP      | 150     | Sets the kill count of a player.                                               | ownerId          | newCount        |
| SET\_DEATHS           | TCP      | 151     | Sets the death count of a player.                                              | ownerId          | newCount        |
| SET\_STATS            | TCP      | 152     | Sets the count of a property of a player.                                      | property         | ownerId         | newCount            |
| PLAYER\_BLINKED       | TCP      | 170     | Notifies client that a player used blink                                       | player-ownerId   |
| SET\_REMAININGTIME    | TCP      | 180     | Sets the remaininig time.                                                      | remainingTime    |
| MATCH\_END            | TCP      | 190     | Tells that the match ended and that the winner has got the passed id.          | winnerId         |
| SET\_TEAMS            | TCP      | 191     | Tells client which teams are playing.                                          | name\#1          | color\#1        | name\#2...          |
| ADD\_PLAYER\_TO\_TEAM | TCP      | 192     | Adds a player to a team.                                                       | ownerId          | teamcolor       |

| Event                 | Protocol | Id=arg0 | Description                                                                                           | arg1                                    | arg2                                             | arg3                                 | arg4                                 | arg5               |
|-----------------------|----------|---------|-------------------------------------------------------------------------------------------------------|-----------------------------------------|--------------------------------------------------|--------------------------------------|--------------------------------------|--------------------|
| INFORMATION\_REQUEST  | TCP      | 1       | The client asks for all objects to build its game information.                                        | requester                               |
| CLIENT\_SETNAME       | TCP      | 2       | The user changed is username. Also used after connecting.                                             | ownerId                                 | newName                                          |
| MOVE\_LEFT\_PRESSED   | TCP      | 10      | The user triggered to move its character to the left.                                                 | ownerId                                 |
| MOVE\_RIGHT\_PRESSED  | TCP      | 11      | The user triggered to move its character to the right.                                                | ownerId                                 |
| MOVE\_UP\_PRESSED     | TCP      | 12      | The user triggered to move its character upwards.                                                     | ownerId                                 |
| MOVE\_DOWN\_PRESSED   | TCP      | 13      | The user triggered to move its character downwards.                                                   | ownerId                                 |
| MOVE\_LEFT\_RELEASED  | TCP      | 14      | The user triggered to stop moving its character to the left.                                          | ownerId                                 |
| MOVE\_RIGHT\_RELEASED | TCP      | 15      | The user triggered to stop moving its character to the right.                                         | ownerId                                 |
| MOVE\_UP\_RELEASED    | TCP      | 16      | The user triggered to stop moving its character upwards.                                              | ownerId                                 |
| MOVE\_DOWN\_RELEASED  | TCP      | 17      | The user triggered to stop moving its character downwards.                                            | ownerId                                 |
| SET\_SPEEDVECTOR      | TCP      | 18      | Sets the speed vector of a gameobject to a new value.                                                 | ownerId                                 | objectID                                         | newSpeedVectorX                      | newSpeedVectorY                      |
| SET\_SPEED            | TCP      | 19      | Sets absolute speed of a gameobject to a new value.                                                   | ownerId                                 | objectId                                         | newSpeed                             |
| QUICK\_JUMP           | TCP      | 20      | The user triggered to do a quick jump towards the given target.                                       | ownerId                                 | targetX                                          | targetY                              |
| ITEM\_USE             | TCP      | 30      | The user triggered to use the item in his inventory slot 'slotNum' at the position (targetX,targetY). | slotNum                                 | ownerID                                          | targetX                              | targetY                              |
| SWITCH\_INTERACTMODE  | TCP      | 40      | Indicates that player wants to change interaction mode.                                               | ownerId                                 | newMode                                          |
| SEND\_UNITS           | TCP      | 41      | Sends one or multiple units to a given location                                                       | ownerId (commander)                     | targetX                                          | targetY                              | unitId                               | (more unit ids...) |
| RESPAWN\_PLAYER       | TCP      | 42      | Indicates that a player in RTS mode wants to respawn a dead player at a certain base.                 | owner id of player executing the action | ownerId of player to respawn                     | object id of base                    |
| RESPAWN\_PLAYER       | TCP      | 43      | Indicates that a player in RTS mode wants to spawn an item at a certain position.                     | owner id of player executing the action | number of the objecttype to spawn (must be item) | x-coordinate of position to spawn at | y-coordinate of position to spawn at |
| HEAL\_ACTION          | TCP      | 44      | Indicates that a player in RTS mode wants to heal a unit.                                             | owner id of player executing the action | id of the unit to heal                           |
| CREATE\_UNIT          | TCP      | 45      | Indicates that a player in RTS mode wants to create a unit at a certain base.                         | owner id of player executing the action | number of the objecttype to spawn (must be unit) | id of the base to create the unit at |

| Event                   | Protocol | Id=arg0 | Description                                                                                                                                                                                               | arg1       | arg2       | arg3     |
|-------------------------|----------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|----------|
| CONNECTION\_ESTABLISHED | TCP      | 201     | This event is sent to the client by the server if the client connected successfully. The server assigns a clientId to the client and tells the client about it.                                           | clientId   |
| CONNECTION\_ABORTED     | TCP      | 202     | This event is sent to all clients if a client disconnected. The client id of the disconnected client will be given.                                                                                       | clientId   |
| INIT\_INFORMATION       | TCP      | 203     | This event must be sent by the client to pass information the server needs for connection initialization.                                                                                                 | clientRole | clientName | clientId |
| GAME\_READY             | TCP      | 204     | This event is triggered locally on client to notify that all data has been loaded.                                                                                                                        |
| CONNECTION\_QUIT        | TCP      | 205     | This event is sent from client when user closes client.                                                                                                                                                   | clientId   |
| UDP\_HI                 | UDP      | 206     | This event is sent from the client to the server to annouce the client's UDP socket's address. The client should stop sending this message as soon as it receives the UDP\_Ready message from the server. | clientId   |
| UDP\_READY              | TCP      | 207     | This event is sent from the server to the client when the server received the clients UDP\_Hi message for the first time after it had connected.                                                          | clientId   |


