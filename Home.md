# Overview
Requestly Dashboard (https://app.requestly.io) is powered by [React WebApp](https://github.com/requestly/requestly/tree/master/app). For WebApp to apply rules or execute API request, it requires a client which contains the execution logic for HTTP Rules and API Client

## Clients (AppModes)
- Desktop App: https://github.com/requestly/requestly-desktop-app
- Extension: https://github.com/requestly/requestly/tree/master/browser-extension


# High Level Architecture
To talk to the different clients, the WebApp exposes a common interface which needs to be implemented for all the clients using the modes of communication
- Desktop App: Uses IPC for communication (https://github.com/requestly/requestly/blob/25a00237bd28aea11723ee567b318ee77f4f151c/app/src/services/clientStorageService/clients/desktop.ts#L4)
- Extension: Uses PSMH which abstract window.postMessage (https://github.com/requestly/requestly/blob/25a00237bd28aea11723ee567b318ee77f4f151c/app/src/services/clientStorageService/clients/extensions.ts#L5)

<img width="1057" height="501" alt="image" src="https://github.com/user-attachments/assets/bf1739e1-bb48-4e03-9095-95cf21c3ee27" />








