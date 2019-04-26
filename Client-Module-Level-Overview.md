Individual components with their responsibilities and children.

# App.js

Main component of the React App.

## Responsibilities

* Create or join rooms in Firebase, and hold a reference to the Firebase room.
* Establishes user's presence in Firebase.
* Establishes listener for game settings to start game.
* Renders one of its direct children based on current state.

## Direct Children

* [Entry.js](#entryjs)
* [RoomComponent.js](#roomcomponentjs)
* [GameComponent.js](#gamecomponentjs)

# Entry.js

## Responsibilities

* Renders GUI for user inputted room name and nickname.

# RoomComponent.js

Waiting lobby.

## Responsibilities

* Renders GUI for users with presence in room.
* Renders GUI for shared game settings.
* Writes game settings to trigger game start in [App.js](#appjs).

# GameComponent.js