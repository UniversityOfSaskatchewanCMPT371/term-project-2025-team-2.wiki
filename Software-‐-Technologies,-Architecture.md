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
title: DICOM Tag Editor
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
    Logger : log
 
    WebInterface .. Uploader
    Uploader .. Editor
    dicomParser.js .. Editor
    Downloader .. Editor
    WebInterface .. Downloader


```