# System Level Overview

## Project Stack
* Front end (client): React (javascript)
* Back end (server): None
* Database: Firebase

## Module Interaction

This project does not follow the standard client-server-database flow, because I have no idea what I'm doing.

### Limitations
* Google AppEngine does not support Server-Sent Events or WebSockets (for free, anyway).
* GitHub Pages does not support any server side scripting.

### Design
* Client connects directly to Firebase to listen for real-time updates.
* Client connects directly to Firebase to indicate presence.
* Client directly pushes data (drawings, settings, etc.) to Firebase.
* Client listens to presence to progress through stages.
* Firebase Cloud functions listen to presence to clean up unused resources.

There is no authentication anywhere in this process.