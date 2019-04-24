# System Level Overview

## Project Stack
* Front end (client): React (javascript)
* Back end (server): Flask (python)
  * Note: I apologize for the state of the server. It was a mistake.
* Database: Firebase

## Module Interaction

This project does not follow the standard client-server-database flow, because I have no idea what I'm doing.

### Limitations
* Google AppEngine does not support Server-Sent Events or WebSockets (for free, anyway).

### Design
* Client connects directly to Firebase to listen for real-time updates.
* Client directly pushes data (drawings, images, etc.) to Firebase.
* Client POSTs to server to indicate readiness and progress through the phases.
* Server writes to Firebase to update client state.
  * Note: This functionality should be achievable with Firebase Cloud Functions, with some data restructuring.

There is no authentication anywhere in this process.