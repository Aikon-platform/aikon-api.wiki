# Data folder and document management in AIKON API

This document describes how data is organised inside the API's `data/` folder.

---

## Tree

```
├── regions
│   └── models
├── similarity
│   ├── models
│   └── results
├── vectorization
│   ├── models
│   └── results
├── shared
│   ├── datasets
│   └── documents
│       ├── iiif
│       ├── pdf
│       ├── zip
│       └── url_list
└── yolotmp
```

---

## Task folders: `regions/`, `similarity/`, `vectorization/`

Those three folders store data on specific tasks. Each contains at least 2 subfolders:

- `models/` stores the model files for this task (`*.pt`)
- `results/` stores the result of experiments. Data structure can change depending on type of tasks. Typically, there is one folder or one JSON file per experiment, containing the results.

**NOTES**:
- there may be more (or less) task folders if your API implements more algorithms (i.e., DTI Clustering).
- the structure of each task folder can changwe, but they all contain at least the `models/` and `results/` folders.

---

## `shared/` folder

`shared/` contains data on the documents, not on the processings. Its 2 subfolders are:

- `datasets/`: describes collections of one or more Documents.
- `documents/`: describes single a document.

**Notes**:
- In the API, tasks are applied to datasets, not to documents. 
- Datasets contain 1+ document(s)
- A single Document may be present in several Datasets.
- See [./Task-workflow.md] for more info on how documents and datasets are created.

### `documents/`

The structure of the `documents/` folder is:

```
documents/<data-type>/<doc-uid>/
```

=> a `<data-type>` folder describing the type of the document (PDF, IIIF...), and a `<doc-id>` folder containing info on a single document.

The structure of each `<doc-id>/` folder is:

```
<data-type>
└── <doc-id>
    ├── annotations
    │   └── <annotation-id>.json
    ├── images
    │   └── <image-name>.jpg
    └── metadata.json

```

Where:
- `<doc-id>/annotations` contains JSON files with Regions annotations for a document. Those JSON files contain the result of a single region extraction.
- `images` contains all the image files

Metadata JSON files can also be included and vary with the `data-type`:

- `images/info.json` maps each image to its IIIF download URL, if images are downloaded using IIIF.
- `images.json` stores info on each image (path, ID, source URL, page number)
- `metadata.json` stores info on the document itself


|        | `metadata.json` | `images.json` | `images/info.json`|
|--------|-----------------|---------------|-------------------|
|ZIP     | ✅              | ❌            | ❌                |
|PDF     | ✅              | ❌            | ❌                |
|URL_LIST| ✅              | ✅            | ❌                |
|IIIF    | ✅              | ✅            | ✅                |

### `datasets/`

The structure of the `datasets/` folder is: 

```
datasets/
└── <dataset-uid>
    ├── info.json
    └── <other>.json
```

=> 1 folder per dataset, each folder containing an `info.json` with data on the dataset, and 0 or more `<other>.json` describing the results of tasks on the dataset.

The role of the `info.json` is to link several `documents` (in the `documents/` folder) together. Its structure is:

```js
{
    "uid": "e9ab34cf592ea5fdaa0ea7e80e331f0e678509da76b6d5028dcc4f65b239f2c1",
    "documents": [
        {
            "uid": <doc-id>,
            "type": "zip",
            "src": <download URL for the document>
        }
    ]
}
```
