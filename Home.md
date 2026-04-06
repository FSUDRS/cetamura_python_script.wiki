# Cetamura Batch Ingest Tool Wiki

Welcome to the project wiki for the Cetamura Batch Ingest Tool.

The current application supports two ingest workflows:

- `Photo`: package image assets with XML metadata and `manifest.ini`
- `Patent`: package PDF files with XML metadata and a shared `manifest.ini`

The system is now workflow-aware and non-mutating. Staging and production runs do not modify the selected source folders. Generated ZIP files, reports, and scratch work are written only to `staging_output/` or `output/`.

## Start Here

- [Getting Started](Getting-Started)
- [User Manual](User-Manual)
- [Troubleshooting](Troubleshooting)

## Technical Documentation

- [System Architecture](System-Architecture)
- [Validation System](Validation-System)
- [Time Complexity Analysis](Time-Complexity-Analysis)

## Development

- [Development Setup](Development-Setup)
- [Testing Guide](Testing-Guide)

## Quick Links

- [Main Repository](https://github.com/FSUDRS/cetamura_python_script)
- [Latest Release](https://github.com/FSUDRS/cetamura_python_script/releases/latest)
- [Issue Tracker](https://github.com/FSUDRS/cetamura_python_script/issues)
- [Local Docs Directory](https://github.com/FSUDRS/cetamura_python_script/tree/main/docs)

## Current Status

The current wiki reflects the active application behavior:

- photo and patent workflows
- output-only staging and production behavior
- dry-run preview mode
- post-processing validation and reconciliation
- refreshed workflow-first GUI

Last updated: April 6, 2026
