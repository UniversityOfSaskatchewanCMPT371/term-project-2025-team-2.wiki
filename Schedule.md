## Gantt Chart

- To Be completed - dates/tasks incorrect

```mermaid
gantt
    title DICOM Tag Editor
    dateFormat YYYY-MM-DD
    section ID1
        Setup Repo          :a1, 2025-01-28, 1d
        Proto UI            :a2, after a1, 1d
        File Open           :a3, after a2, 1d
        Tag Loader          :after a3, 1d
        Logger Setup        :after a1, 2d
        CI/CD Pipeline      :after a1, 3d
    section ID2
        File Downloader     :b1, 2025-02-03, 2d
        Tag Editor          :after b1, 2d
        Logger Local Save   :after b1, 2d
        UI Testing          :after b1, 4d
    section ID3
        Batch Tag Updating       :c1, 2025-02-12, 1d
        Improved Testing         :after c1, 1d
    section ID4
        Auto Tag Anon   :d1, 2025-02-28, 5d
     section ID5
        Polish          :e1, 2025-03-5, 4d

```