## Core Idea 
- a #LeRobotDataset is a PyTorch *Dataset*. 
- a *frame* is single timestep of recording
- *frames* are grouped into *episodes*

## Files on Disk
- Three kinds of files

| Folder    | File type              | What it holds                                                                                  |
| --------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| `data/`   | `.parquet`             | The per-frame table: robot state, actions, timestamps, and frame, episode and task indices     |
| `videos/` | `.mp4`                 | Camera streams, one set per camera key, stored as video to save space                          |
| `meta/`   | `.json` and `.parquet` | Metadata describing the dataset: schema, statistics, task descriptions and episode information |
- Folder structure
```text
my_dataset/
├── data/
│   ├── chunk-000/
│   │   ├── file-000.parquet
│   │   └── ...
│   └── ...
├── videos/
│   └── observation.images.front/
│		├── chunk-000
│		│	├── file-000.mp4
│	    │	└── ...
│		└── ...
└── meta/
    ├── info.json
    ├── stats.json
    ├── tasks.parquet
    └── episodes/chunk-000/file-000.parquet
```


