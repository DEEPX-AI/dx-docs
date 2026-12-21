---
title: Guides
description: Concept articles, hands on tutorials and complete demo applications for DEEPX NPUs.
---

# Guides

These guides explain the ideas behind an NPU, teach you the DEEPX SDK step by step and let you run complete demo applications on our NPU. Each page lists what you need, the exact commands and the result you should see.

## Understand

<div class="grid cards" markdown>

- :material-chip: **What is an NPU?**

    ---

    A plain language tour of the chip: what it does, why it is fast on little power, and the technical details for those who want them.

    <span class="dx-pill dx-pill--easy">For everyone</span>

    [:octicons-arrow-right-24: Read the article](what-is-an-npu.md)

</div>

## Pick your path

* New to NPUs: read [What is an NPU?](what-is-an-npu.md), then run [Your first model](../get-started/quickstart.md).
* New to the SDK: start with [Set up the tutorials](setup.md), then [Run the DX-APP examples](dx-app.md).
* Want to see a complete application: pick a [demo](#demos) that matches your hardware.
* Want a ready made model: [DX-ModelZoo](../tools/model-zoo/index.md).
* On a Raspberry Pi 5, an Orange Pi 5 Plus or a PC with an Intel GPU: read [Platform notes](platform-notes.md) before you run the tutorials.
* Want the reference behind the tutorials: [DX-COM](../compiler/index.md), [DX-RT](../runtime/index.md), [DX-APP](../tools/app/index.md), [DX-Stream](../tools/stream/index.md).

## Learn the SDK

These are JupyterLab notebooks from the [dx-tutorials](https://github.com/DEEPX-AI/dx-tutorials) repository. Do the setup first: you clone the repository there, and it installs the SDK for you or points the notebooks at a [`dx-all-suite` clone](../get-started/install.md#full-suite-clone) you already installed. After that, pick any tutorial by level.
{ .dx-lead }

Codes such as `T02` are the prefix of the tutorial folder under `notebooks/` in dx-tutorials, for example `notebooks/T02-DX-APP`.

<div class="grid cards" markdown>

- :material-play: **Set up the tutorials**

    ---

    Start JupyterLab, point the notebooks at the SDK, install and verify the SDK (T00, T01).

    <span class="dx-pill dx-pill--easy">Start here</span> <span class="dx-pill dx-pill--easy">Beginner</span> Needs an x86_64 PC or an aarch64 (Arm) board with a DEEPX NPU

    [:octicons-arrow-right-24: Set up](setup.md)

- :material-application: **Run the DX-APP examples**

    ---

    Run the ready made examples for classification, detection, pose and segmentation, then reuse one for your own model (T02).

    <span class="dx-pill dx-pill--easy">Beginner</span> Needs a DEEPX NPU

    [:octicons-arrow-right-24: Run the examples](dx-app.md)

- :material-layers-triple: **Deploy a custom model**

    ---

    Compile your own trained YOLOv7 detector and run it with DX-APP (T03).

    <span class="dx-pill dx-pill--optional">Intermediate</span> Needs a DEEPX NPU, and an NVIDIA GPU only for optional training

    [:octicons-arrow-right-24: Deploy](custom-model.md)

- :material-video-input-component: **Build a DX-Stream pipeline**

    ---

    Build video analytics pipelines with our plugins for GStreamer, an open source multimedia framework (T04).

    <span class="dx-pill dx-pill--optional">Intermediate</span> Needs a DEEPX NPU and a display

    [:octicons-arrow-right-24: Build](dx-stream.md)

- :material-cog: **Compile models with DX-COM**

    ---

    Turn an ONNX model into a `.dxnn` file the NPU can run, from a first compile to accuracy recovery (T05).

    <span class="dx-pill dx-pill--advanced">Beginner to advanced</span> Needs an x86_64 PC with 16 GB RAM, and a DEEPX NPU to run the compiled models

    [:octicons-arrow-right-24: Compile](compiler.md)

- :material-lightning-bolt: **Run models with DX-RT**

    ---

    Run compiled models, first with the CLI tools, then from your own Python or C++ code (T06).

    <span class="dx-pill dx-pill--advanced">Beginner to advanced</span> Needs a DEEPX NPU

    [:octicons-arrow-right-24: Run](runtime.md)

</div>

## Demos

Each demo needs DX-RT installed, see [Install](../get-started/install.md). PP-OCRv6 camera OCR also needs [Set up the tutorials](setup.md).
{ .dx-lead }

| Demo | What it shows | Level | Hardware needed | Source |
|---|---|---|---|---|
| [PP-OCR web demo](ocr-web-demo.md) | OCR on images and PDFs in a browser, served by a PaddleOCR server on the NPU | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU | [`PaddleOCR-deepx`](https://github.com/DEEPX-AI/PaddleOCR-deepx), [`PP-OCR_Online_demo-deepx`](https://github.com/DEEPX-AI/PP-OCR_Online_demo-deepx) |
| [PP-OCRv6 camera OCR](ocr-camera.md) | Compile six OCR models and read text from a camera in Python | <span class="dx-pill dx-pill--optional">Intermediate</span> | x86_64 PC for the compile, DEEPX NPU, camera, display | `T10` |
| [YOLO multi channel](yolo-multi-channel.md) | One detection model on up to 100 video channels in C++ | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | `T20`, [`dx_demo`](https://github.com/DEEPX-AI/dx_demo) |
| [YOLO26 four tasks](yolo26-four-tasks.md) | Detection, pose, segmentation and depth on one stream in a Qt app | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | `T21` |
| [YOLO26 C++ applications](yolo26-apps.md) | Eight small YOLO26 C++ apps, including pre optimized models | <span class="dx-pill dx-pill--optional">Intermediate</span> | DEEPX NPU | [`dx_yolo26`](https://github.com/DEEPX-AI/dx_yolo26) |
| [YOLO26 four channel on RK3588](yolo26-rk3588.md) | Four channel detection or segmentation built on DX-Stream with RK3588 hardware decode | <span class="dx-pill dx-pill--optional">Intermediate</span> | RK3588 board with a DEEPX NPU, display | [`dx_demo`](https://github.com/DEEPX-AI/dx_demo) |
| [CLIP in C++](clip-cpp.md) | Zero shot text and image matching on a camera or video | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | `T22` |
| [CLIP in Python](clip-python.md) | CLIP text encoder on the CPU, image encoder on the NPU, camera matching scripts | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, camera for the live scripts | [`dx-clip-starter`](https://github.com/DEEPX-AI/dx-clip-starter) |
| [CLIP multi channel demo](clip-multi-channel.md) | Text and video matching on up to 16 channels with a PyQt or OpenCV GUI | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | [`dx_clip_demo`](https://github.com/DEEPX-AI/dx_clip_demo) |
| [Hand landmarks](hand-landmarks.md) | Palm detection and 21 point hand landmarks in C++ | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | `T23` |
| [PIDNet segmentation](pidnet.md) | Cityscapes semantic segmentation with a live post processing control | <span class="dx-pill dx-pill--easy">Beginner</span> | DEEPX NPU, display | `T24` |
| [RapidDoc document parsing](rapiddoc.md) | Parse PDFs into text, tables and formulas with layout and OCR models on the NPU | <span class="dx-pill dx-pill--optional">Intermediate</span> | One or more DEEPX NPUs | [`RapidDoc`](https://github.com/DEEPX-AI/RapidDoc) |
