## Tech Stack

* Javascript
* HTML
* CSS
 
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