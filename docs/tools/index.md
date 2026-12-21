---
title: Tools
description: The DEEPX SDK tools you build applications with (DX-APP, DX-Stream, DX-ModelZoo, DX AI Studio) and the tools that measure, deploy and automate on the DEEPX NPU.
---

# Tools

This section lets you pick the tool for your job. Each tool works with [DX-COM](../compiler/index.md), the compiler, [DX-RT](../runtime/index.md), the runtime, or both.

## Which tool when

| I want | Use |
|---|---|
| To see a model work on my hardware | [DX-APP](app/index.md) |
| To run inference on video streams | [DX-Stream](stream/index.md) |
| A ready model, not my own | [DX-ModelZoo](model-zoo/index.md) |
| To use the SDK tools from one browser workspace | [DX AI Studio](ai-studio/index.md) |
| Standard YOLO26 numbers that compare across machines and SDK releases | [DX-Benchmark](benchmark.md) |
| To compile on AWS and install the runtime on devices over the air | [DX-Edge](dx-edge.md) |
| To schedule DX-M1 NPUs in a Kubernetes cluster | [Kubernetes](kubernetes.md) |

For the FPS of your own model, use `dxrun`: see [Benchmark and tune](../get-started/benchmark.md).

## Build with

<div class="grid cards" markdown>

- :material-application: **DX-APP**

    ---

    Ready to run C++ and Python example applications across 29 AI tasks. Run one as it is, or copy it as the start of your own app.

    [:octicons-arrow-right-24: DX-APP](app/index.md)

- :material-video-input-component: **DX-Stream**

    ---

    NPU inference for GStreamer, the open source multimedia pipeline framework. Build real time, multi stream pipelines from the command line, Python or C++.

    [:octicons-arrow-right-24: DX-Stream](stream/index.md)

- :material-database: **DX-ModelZoo**

    ---

    Browse, evaluate and compile 497 ready made models with the `dxmz` command line tool. Precompiled `.dxnn` files need no compile step.

    [:octicons-arrow-right-24: DX-ModelZoo](model-zoo/index.md)

- :material-monitor-dashboard: **DX AI Studio**

    ---

    <span class="dx-pill dx-pill--optional">Beta</span>

    Browser workspace that puts DX-ModelZoo, the compiler, apps, streams, benchmarks and NPU monitoring in one hub. You start it with `./launcher.sh` and open one address in the browser.

    [:octicons-arrow-right-24: DX AI Studio](ai-studio/index.md)

</div>

## Measure, deploy, automate

<div class="grid cards" markdown>

- :material-speedometer: **DX-Benchmark**

    ---

    <span class="dx-pill dx-pill--optional">Beta</span>

    Reproducible YOLO26 numbers on your own machine and DEEPX NPU: latency, throughput, video pipeline FPS and how many streams it handles. Builds reports and a dashboard.

    [:octicons-arrow-right-24: DX-Benchmark](benchmark.md)

- :material-cloud-outline: **DX-Edge**

    ---

    Compile models on AWS and install the NPU driver, firmware and runtime on your devices remotely with AWS IoT Greengrass. Both come as AWS Marketplace products.

    [:octicons-arrow-right-24: DX-Edge](dx-edge.md) · [:octicons-arrow-right-24: Greengrass devices](dx-edge-devices.md)

- :material-kubernetes: **Kubernetes device plugin**

    ---

    Schedule DX-M1 NPUs in a Kubernetes cluster. A pod requests `deepx.ai/dx-m1` and lands on a node with a free card. Installed with the `dx-npu` Helm chart.

    [:octicons-arrow-right-24: Kubernetes](kubernetes.md)

- :material-robot-outline: **Agent driven development**

    ---

    <span class="dx-pill dx-pill--optional">Beta</span>

    Describe an NPU app or a model task in plain words and let an AI coding agent build it with the SDK knowledge base.

    [:octicons-arrow-right-24: Agent driven development](agent-driven-development.md) · [:octicons-arrow-right-24: Agent showcases](agent-showcases.md)

</div>

## In other sections

Two tools live next to the product they belong to:

* **DX-Fit** searches DX-RT runtime settings for the best FPS. It is part of DX-RT: see [DX-Fit](../runtime/dx-fit.md).
* The **compilation summary report** (`dxcom --export_html`) shows which parts of a compiled model run on the NPU and which run on the CPU: see [Summary report](../compiler/summary-report.md). It replaces DX-TRON, removed in SDK 2.5.0.
