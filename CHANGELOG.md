# Changelog

## Unreleased
- Added a README describing the notebook workflow, runtime requirements, external training inputs, Dropbox configuration, and security considerations.
- Removed the hard-coded Dropbox access token from the training notebook.
- Read Dropbox credentials from an environment variable or Google Colab secret.
- Ensure the model file is closed after upload.
