---
title: Home
description: Compile AI models for DEEPX NPUs and run them on your device from Python, C++ or a GStreamer pipeline.
hide: [navigation, toc]
---

<div class="dx-hero" markdown>
<div class="dx-hero__text" markdown>

<p class="dx-hero__eyebrow">DEEPX SDK 2.5.0</p>

# Run your AI model on DEEPX NPU

Compile your model once, then run it on the device itself, in real time and with little power.
{ .dx-hero__lead }

[Get started](get-started/index.md){ .md-button .md-button--primary } [Your first model](get-started/quickstart.md){ .md-button }
{ .dx-hero__actions }

</div>
<div class="dx-hero__code" markdown>

<p class="dx-hero__label">Install the compiler · on your PC</p>

```bash
pip install dx-com
```

<p class="dx-hero__label">Install the runtime · on the machine with the NPU</p>

```bash
curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-runtime/main/oneline-install.sh | sh
```

</div>
</div>

<div class="dx-callout" markdown>
<div markdown>
**New to NPUs?** Start here, no background needed.
</div>
<div markdown>
[What is an NPU?](guides/what-is-an-npu.md){ .md-button .md-button--primary } [NPU basics](get-started/npu-basics.md){ .md-button } [All guides](guides/index.md){ .md-button }
</div>
</div>

## How it works

Your model becomes one compiled file, and that file runs on the NPU.
{ .dx-lead }

<div class="dx-pipeline" markdown>
<div class="dx-pipeline__stage" markdown>
![An AI model drawn as a graph of layers](assets/img/model.svg)

**Your model**

A trained model, exported to ONNX from PyTorch or another framework. No model yet? Take one from [DX-ModelZoo](tools/model-zoo/index.md).
</div>
<div class="dx-pipeline__link" markdown>
[DX-COM](compiler/index.md)
<span>compiles it on your PC</span>
</div>
<div class="dx-pipeline__stage" markdown>
![A compiled .dxnn file](assets/img/dxnn.svg)

**The `.dxnn` file**

The compiled model: converted to INT8 with your sample images, optimized and packed into one file for the NPU.
</div>
<div class="dx-pipeline__link" markdown>
[DX-RT](runtime/index.md)
<span>runs it on the device</span>
</div>
<div class="dx-pipeline__stage" markdown>
![A DEEPX NPU chip](assets/img/npu.svg)

**The NPU**

The chip runs the model. Your code sends images and reads results from Python, C++ or a GStreamer pipeline.
</div>
</div>

## Start here

Four stops take you from the idea to your own project.
{ .dx-lead }

<ol class="dx-journey" markdown>
<li markdown><strong>[Learn the NPU](get-started/npu-basics.md)</strong><span>What an NPU is, how it differs from a GPU and what INT8 means. No code.</span></li>
<li markdown><strong>[Compile with DX-COM](compiler/index.md)</strong><span>Turn your ONNX model into a `.dxnn` file on your PC.</span></li>
<li markdown><strong>[Run with DX-RT](runtime/index.md)</strong><span>Load the `.dxnn` file on the device and run it from Python or C++.</span></li>
<li markdown><strong>[Build with the tools](tools/index.md)</strong><span>Example apps, video pipelines, ready models and more for your project.</span></li>
</ol>

Want all of it in one walk through? [Your first model](get-started/quickstart.md) compiles YOLO26n and runs it on the NPU.

## Tools

<div class="grid cards" markdown>

- :material-cog: **DX-COM**

    ---

    The compiler: CLI, Python API and config reference.

    [:octicons-arrow-right-24: Open DX-COM](compiler/index.md)

- :material-lightning-bolt: **DX-RT**

    ---

    The runtime: Python and C++ APIs and command line tools.

    [:octicons-arrow-right-24: Open DX-RT](runtime/index.md)

- :material-application: **DX-APP**

    ---

    Ready to run example applications for hundreds of vision models.

    [:octicons-arrow-right-24: Open DX-APP](tools/app/index.md)

- :material-video-input-component: **DX-Stream**

    ---

    GStreamer elements for real time video inference pipelines on the NPU.

    [:octicons-arrow-right-24: Open DX-Stream](tools/stream/index.md)

- :material-database: **DX-ModelZoo**

    ---

    Ready made models you can browse, evaluate and compile with the `dxmz` CLI, plus precompiled `.dxnn` files.

    [:octicons-arrow-right-24: Browse DX-ModelZoo](tools/model-zoo/index.md)

- :material-monitor-dashboard: **DX AI Studio**

    ---

    A browser workspace that runs the whole workflow in one place.

    [:octicons-arrow-right-24: Open DX AI Studio](tools/ai-studio/index.md)

</div>

## Find your task

| Goal | Read |
|---|---|
| Compile your own model | [Compile a model](compiler/compile-a-model.md) |
| Run video streams | [DX-Stream pipelines](tools/stream/pipelines.md) |
| Evaluate the hardware | [Benchmark and tune](get-started/benchmark.md) |
| Fix an install error | [Install errors](get-started/troubleshooting.md#install-errors) |
| Check which versions go together | [Version matrix](get-started/compatibility.md#version-matrix) |

## Get help

Ask questions, share projects and connect with DEEPX engineers in the [DEEPX Developer Community](https://community.deepx.ai/).
