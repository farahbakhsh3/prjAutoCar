# prjAutoCar

A Google Colab notebook for launching the AutoCar model-training workflow and uploading generated artifacts to Dropbox.

## What is included

This repository currently contains a single workflow notebook, `train.ipynb`. It:

1. Downloads the training archives referenced by the notebook.
2. Installs the `unrar` system utility and extracts the archives.
3. Runs `python3 train.py` from the extracted project files.
4. Uploads the generated `AutoCar.h5` model and a TensorBoard event file to Dropbox.

**Important:** The training implementation (`train.py`), datasets, and archive contents are not stored in this repository. They are fetched from external Dropbox links by the notebook. Their contents and availability are outside this repository's control.

## Requirements

- A Google Colab runtime (the notebook requests a GPU accelerator).
- Access to the external archive URLs embedded in `train.ipynb`.
- A Python environment with the Dropbox Python SDK available when the upload cell runs.
- A Dropbox access token with permission to upload files.

The notebook does not currently pin Python package versions or install the Dropbox SDK itself. Configure the runtime with a compatible SDK before running the Dropbox upload cell.

## Running the notebook

1. Open [train.ipynb](train.ipynb) in Google Colab.
2. Select a GPU runtime if one is available.
3. Review the external archive sources and inspect their contents before executing them. The notebook executes `train.py` obtained from an external archive; do not run it unless you trust and have verified that source.
4. Run the archive download/extraction cell, then the training cell.
5. Configure the Dropbox credential as described below before running the upload cell.

The notebook uses shell commands intended for a Linux-based Colab runtime; it is not a documented native Windows workflow.

## Dropbox credentials

Do not commit access tokens to the notebook or repository.

The upload cell looks for the credential in this order:

1. The `DROPBOX_ACCESS_TOKEN` environment variable.
2. A Google Colab secret named `DROPBOX_ACCESS_TOKEN`.

In Colab, add that secret through the notebook's Secrets panel and grant the notebook access to it. Outside Colab, set the environment variable in the runtime before executing the upload cell.

The upload cell writes `AutoCar.h5` to the Dropbox root. A later cell uploads a TensorBoard event file from the relative path shown in that cell.

## Repository layout

```text
.
├── train.ipynb
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Tests

There is no standalone automated test suite in this repository. The notebook is an orchestration workflow and depends on external archives, a Colab runtime, GPU availability, and Dropbox credentials. A successful notebook execution has not been validated as part of this documentation change.

## Security notes

- Treat downloaded archives and extracted Python code as untrusted until independently verified.
- Keep Dropbox credentials in environment variables or Colab Secrets; never place them in notebook source or output.
- Review notebook outputs before committing them, because outputs can contain operational metadata.

## License

This project is distributed under the [MIT License](LICENSE).
