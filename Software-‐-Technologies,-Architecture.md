## Tech Stack

### Static Web App
* PWA app (Firefox doesn't support PWA)
* Javascript
* HTML
* CSS
* custom logging solution

### Docker
Pre-bundle with Nginx in a docker image for one step deploy

### Electron
Potential for creating a electron version - not currently in scope
 
## Architecture

```mermaid

---
title: Modules/Classes
---
classDiagram
 
    class WebInterface
    WebInterface : File Uploader
    WebInterface : Tag Editor
    WebInterface : Downloader

    class Uploader
    Uploader : File

    class Downloader
    Downloader : File
    
    class dicomParser.js
    dicomParser.js : External Dependency 

    class Editor
    Editor : Editor

    class Logger
    Logger : LogMessage

    class TagDictionary
    TagDictionary: TagNames

    TagDictionary .. Editor
 
    WebInterface .. Uploader
    WebInterface .. Editor
    Uploader .. Editor
    dicomParser.js .. Editor
    Downloader .. Editor
    WebInterface .. Downloader

    WebInterface .. Logger
    Uploader .. Logger
    Downloader .. Logger
    Editor .. Logger

```

```mermaid
---
title: Layers
---

flowchart TD

  UI --> Connector --> Loader
  Loader --> Editor

  Connector --> Logger

  Connector --> Saver
  Editor --> Saver

  UI --> PWA

```