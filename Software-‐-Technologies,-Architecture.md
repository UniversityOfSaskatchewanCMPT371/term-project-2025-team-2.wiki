## Tech Stack

### Static Web App
* PWA app (Firefox doesn't support PWA)
* Javascript
* HTML
* CSS

### Docker
May provide pre-bundle with Nginx in a docker image for one step deploy

### Electron
Potential for creating a electron version - not currently in scope
 
## Architecture

```mermaid

---
title: DICOM Tag Editor
---
classDiagram
 
    class UserInterface
    UserInterface : File Uploader
    UserInterface : Tag Editor
    UserInterface : Downloader

    class Uploader
    Uploader : +File name

    class DownLoader
    DownLoader : +File name
    
    class dicomParser.js
    dicomParser.js : External Dependency 

    class Editor
    Editor : Editor
 
    UserInterface ..> Uploader
    Uploader ..> Editor
    dicomParser.js .. Editor
    DownLoader ..> Editor
    UserInterface ..> DownLoader


```