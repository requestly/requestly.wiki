# Overview
Cross-platform build created using Electron, which is available on all platforms: MacOS, Windows, and Linux.

<img width="975" height="429" alt="image" src="https://github.com/user-attachments/assets/80bb6e77-4ff8-4b8b-bbb9-78b2d8416622" />

## Process
### **Main Process**
> Primary process which spins up all the other process

### **UI Renderer Process**
> Responsible for rendering React WebApp Dashboard (https://app.requestly.io) and responsible for communication with it using IPC

### **Background Renderer Process**
> Houses Proxy and rest of the execution part of Requestly
