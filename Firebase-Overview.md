## /rooms/{roomName}

Contains all data associated with a given room.

#### Children

* [users](#roomsroomnameusers)
* [game](#roomsroomnamegame)

## /rooms/{roomName}/users

Contains presence of all users in the [room](#roomsroomname), regardless of whether or not they're in game.

#### Data

* User ID and nickname of all users.

#### Listeners

* onDelete
  * Cloud Function Trigger to delete the parent [room](#roomsroomname).
* 'value'
  * Client listener to update [lobby](Client-Module-Level-Overview#roomcomponentjs).

## /rooms/{roomName}/game

Contains information associated with an active game. Games cannot start if this node already exists.

#### Children

* [activePlayers](#roomsroomnamegameactiveplayers)
* [chains](#roomsroomnamegamechains)
* [notReady](#roomsroomnamegamenotready)
* [settings](#roomsroomnamegamesettings)

## /rooms/{roomName}/game/activePlayers

Contains presence of all users in game.

#### Listeners

* onDelete
  * Cloud Function Trigger to delete the parent [game](#roomsroomnamegame).

## /rooms/{roomName}/game/chains

## /rooms/{roomName}/game/notReady

## /rooms/{roomName}/game/settings
