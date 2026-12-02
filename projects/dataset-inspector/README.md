# Dataset Inspector

A small browser-based utility for checking JSON annotation datasets before analysis.

## What it does

- Parses a JSON array of records.
- Checks required fields for missing, null, or empty values.
- Flags duplicate values in a configurable identifier field.
- Validates configured primitive and structural field types.
- Reports valid record counts and individual issues.
- Exports a validation report and the valid records as JSON.

## Run it

Open `index.html` in a modern browser. Paste a JSON array or load the built-in sample. No file upload, dependencies, API key, or server is required.

## Limitations

This is structural validation only. It does not determine whether an annotation is factually correct, whether a response is safe, or whether the dataset is representative. Those checks require separate review.

## Technology

HTML, CSS, and vanilla JavaScript.
