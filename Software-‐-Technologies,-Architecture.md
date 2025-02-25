## Tech Stack

### Static Web App
* PWA app (Firefox doesn't support PWA)
* Typescript
* React + Vite
* Tailwind CSS + DaisyUI
* loglevel + loglevel-plugin-remote
* dicom-parser

### Docker
Dev container supplied, which maps project directory and port

Production container - builds project and starts nginx as static page server
 
## State / Components 

```mermaid
---
title: Component/State
---
classDiagram

    ErrorBoundary --> App
    ErrorBoundary --> GenErrorPage

    App --> SideBar
    App --> TopBar
    
    App --> FileUploader
    App --> DicomTable
    App --> FileNavigation
    App --> FileHeader
    App --> Footer
    App --> QuestionModal
    App --> Modal
    App --> tagUpdater
    App --> LoadingScreen
    App --> DownloadFuncs

    DicomTable --> TableHeader
    DicomTable --> TableControls
    DicomTable --> DicomTableBody

    DicomTableBody --> DicomTableRow
    DicomTableBody --> EmptyTableRow
    DicomTableBody --> rowUtils
    DicomTableBody --> Header
    DicomTableBody --> useFilteredRows

    FileUploader --> DicomParserUtils

    SideBar --> FileTable
    SideBar --> FileTableBody
    SideBar --> SettingsModal

    SettingsModal --> ThemeSelector
    SettingsModal --> SeriesControls
    SettingsModal --> HiddenTagsOption



    class App{
       +CustomFile[]: files, setFiles
       +any[]: dicomData, setDicomData
       +number: currentFileIndex, setCurrentFileIndex
       +boolean: loading, setLoading
       +boolean: showErrorModal, setShowErrorModal
       +boolean: sidebarVisible, setSidebarVisible
       +boolean: series, setSeries
       +boolean: seriesSwtichModal, SetSeriesSwitchModal
       +string: downloadOption, setDownloadOption
       +string: theme, setTheme
       +any[]: newTagVlaues: setNewTagValues
       +boolean: showHiddenTags, setShowHiddenTags
       +any: deferredPrompt, setDeferredPrompt
    }

    class DicomParserUtils{
       +string[]: hiddenTags
    }

    class DownloadFuncs{

    }

    class tagUpdater{

    }

    class DicomTable{
       +string: searchTerm, setSearchTerm
    }

    class DicomTableBody{

    }

    class DicomTableRow{
       +string: newValue, setNewValue
       +boolean: isEditing, setIsEditing
       +boolean: isExpanded, setIsExpanded
       +boolean: edited, setEdited
       +boolean: deleteTag, setDeleteTag
    }

    class EmptyTableRow{

    }

    class rowUtils{

    }

    class TableControls{

    }

    class TableHeader{

    }

    class ErrorBoundary{

    }

    class GenErrorPage{

    }

    class FileHeader{

    }

    class FileTable{
       +boolean: isModalOpen, setIsModalOpen
    }

    class FileTableBody{

    }

    class FileUploader{

    }

    class useFilteredRows{

    }

    class FileNavigation{

    }

    class Footer{

    }

    class Header{

    }

    class HiddenTagsOption{

    }

    class SeriesControls{

    }

    class SettingsModal{

    }

    class SideBar{
       +boolean: isModalOpen, setIsModalOpen
    }

    class ThemeSelector{

    }

    class TopBar{

    }

    class LoadingScreen{

    }

```

