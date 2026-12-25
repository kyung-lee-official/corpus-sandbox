# Introduction

CHITUBOX is a free 3D printing software (slicer) that slices and converts 3D mesh files into printable files. It aims to make 3D printing easier and more efficient, by simplifying the entire 3D printing process, allowing users to quickly and easily convert 3D models into 3D printed parts. The software supports a variety of 3D printing machines and profiles and offers a rich set of options for optimizing 3d print models.

## Interface Overview

### Main Interface

In **Settings > Layout**, you can switch between different interface layouts based on your preference.

Three layout options are available:

- **Dual-panel layout**
- **Single-panel (merge to right)**
- **Single-panel (merge to left)**

The single-panel layout provides a larger workspace for viewing and editing models.

In **Settings > Features**, you can switch graphics cards for computers with multiple GPUs.

### Slice Settings

## Supported File Formats

### Project File

| File Type                  | File Name Extensions | Description                                                               |
| -------------------------- | -------------------- | ------------------------------------------------------------------------- |
| CHITUBOX Project File 2023 | \*.ctp               | Contains more model info (position, rotation, etc., and larger file size) |
| CHITUBOX Project File      | \*.chitubox          | Legacy project file format, contains basic model data and support data    |

For project files larger than 2 GB, it is recommended to save them in the .ctp format to avoid issues with opening .chitubox files.

### Printable Sliced Files

### 3D Mesh / Model Files

| Supported Operations | File Name Extensions |
| -------------------- | -------------------- |
| Import & Export      | \*.stl               |
| Import & Export      | \*.obj               |
| Import               | \*.3mf               |

### Configuration Files

| File Type           | File Name Extensions | Description                                                                      |
| ------------------- | -------------------- | -------------------------------------------------------------------------------- |
| Configuration Files | \*.cfgx              | Contains more configurable parameters, such as custom shortcut information       |
| Configuration Files | \*.cfg               | Contains printer configuration information and support configuration information |
