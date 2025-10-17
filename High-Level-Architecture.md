# Components
- WebApp - React: https://github.com/requestly/requestly/tree/master/app
- Desktop App: https://github.com/requestly/requestly-desktop-app
- Extension: https://github.com/requestly/requestly/tree/master/browser-extension

# Overview
Requestly Dashboard is powered by WebApp, which is shared between the Desktop App and the Extension. WebApp provides a common interface through ClientStorageService and MessagingService, utilized by both the Desktop App and the Extension, with specific implementations for each.

- Desktop App: IPC for underlying communication
- Extension: Post Messaging via PSMH (Page Script Message Handler) https://github.com/requestly/requestly/blob/master/app/src/config/PageScriptMessageHandler.js







