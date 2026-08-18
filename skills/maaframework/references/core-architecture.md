---
name: core-architecture
description: MaaFramework architecture, core concepts, and key terminology for building automation workflows
---

# MaaFramework Core Architecture

MaaFramework (MaaFW) is a framework for building automated task pipelines for mobile and desktop applications. It provides image recognition, text recognition, and input simulation across multiple platforms.

A MaaFW-based project typically consists of four parts: the **MaaFramework core** (executes tasks), the **project resource** (defines the concrete logic), an optional **agent** (extends with custom logic), and a **UI** (reads resources via the ProjectInterface protocol and drives the core). Most development time is spent writing project resources; with a correct `interface.json`, community general-purpose UIs can run the project directly. Community skills, pipelines, and modules are shared on [MaaHub](https://hub.maafw.com).

## Key Concepts

- **Node**: A single unit in a pipeline — a JSON object conforming to the Pipeline protocol. Contains recognition algorithm, action, and next-node references.
- **Task**: A logical sequence of Nodes connected in order, representing a complete workflow from entry to completion.
- **Entry**: The first Node in a Task.
- **Pipeline**: All Nodes defined in a `pipeline/` folder.
- **Bundle**: A resource folder containing `pipeline/`, `model/`, `image/` subfolders.
- **Resource**: A collection of Bundles loaded in order. Later bundles override earlier ones with the same node names.
- **PI (ProjectInterface)**: A standardized `interface.json` that declares project structure for general UI tools.
- **Agent**: A separate process for CustomRecognition/CustomAction, enabling cross-language logic (e.g., C# GUI + Python custom logic). The **AgentServer** hosts your custom code; the **AgentClient** (part of the UI) forwards custom-node calls to it and returns results to the main flow. In community usage, "Agent" usually means the AgentServer.
- **UI**: The visualization/interaction layer. Builds its configuration from `interface.json` and passes resources to the MaaFW core as needed.

## Resource Structure

```
my_resource/
├── image/                  # Template images (scaled to 720p, lossless source)
├── model/
│   └── ocr/               # OCR models (det.onnx, rec.onnx, keys.txt)
│   └── classify/          # Classification models
│   └── detect/            # Detection models (YOLOv8/v11 ONNX)
└── pipeline/              # Task pipeline JSON files
    └── *.json
```

## General Terms

- **Binding**: Glue code converting MaaFW's C API to other languages.
- **ROI**: Region of Interest — image recognition boundary.
- **OCR**: Optical Character Recognition for text detection in screenshots.

## Multi-Language Support

| Language | Status | Package |
|----------|--------|---------|
| C++ | Native | source headers |
| Python | Official, latest | `MaaFw` on PyPI |
| NodeJS | Official, latest | `@maaxyz/maa-node` on npm |
| C# | Official, latest | `Maa.Framework` on NuGet |
| Go | Official, latest | `maa-framework-go` |
| Rust | Official, latest | `maa-framework` on crates.io |

<!--
Source references:
- https://github.com/MaaXYZ/MaaFramework
-->
