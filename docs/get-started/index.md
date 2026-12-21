---
title: Get started
description: What the DEEPX SDK is, how a model goes from ONNX to the NPU, what the host and the device each do, and which page to read next.
---

# Get started

This section shows you what the DEEPX SDK contains and takes you from an empty machine to your first model running on a DEEPX NPU.
{ .dx-lead }

## Install in two commands

--8<-- "snippets/install-quick.md"

The runtime also needs its Python package and a restart: the [Install](install.md) page has every step.

[Install, step by step](install.md){ .md-button .md-button--primary } [Your first model](quickstart.md){ .md-button }

## Read in order

New here? Read these pages in order:

1. [NPU basics](npu-basics.md): the concepts, no code.
2. [Install](install.md): the device and the host.
3. [Your first model](quickstart.md): YOLO26n end to end.
4. [Benchmark and tune](benchmark.md): measure and raise FPS.
5. [Build your application](build-your-app.md): inference from your code.

## What the SDK is

The DEEPX SDK is the set of tools that take a trained AI model and run it on a DEEPX NPU. We release and test the components together. You compile on a [host](#two-machines) (any x86_64 Linux PC, no NPU needed) and run on a [device](#two-machines) (the machine with the NPU).

| Component | Runs on | What it does |
|---|---|---|
| [DX-COM](../compiler/index.md) | Host (x86_64 only) | Converts an ONNX model into a `.dxnn` file the NPU can run. |
| [DX-RT](../runtime/index.md) | Device | Loads `.dxnn` files and runs the model (inference) on the NPU. |
| [NPU driver](../runtime/driver-firmware.md) | Device | The Linux driver that lets the system talk to the NPU. |
| [Firmware](../runtime/driver-firmware.md) | Device (on the NPU) | Code that runs on the NPU card itself. |
| [DX-APP](../tools/app/index.md) | Device | Ready to run C++ and Python example applications for vision tasks. |
| [DX-Stream](../tools/stream/index.md) | Device | Building blocks for video pipelines that run on the NPU (GStreamer). |
| [DX-ModelZoo](../tools/model-zoo/index.md) | Host or device | Pretrained models with configs and precompiled `.dxnn` files, plus the `dxmz` CLI to evaluate and compile them. |
| [DX AI Studio](../tools/ai-studio/index.md) | Host or device | Browser workspace that puts DX-ModelZoo, the compiler, apps, streams, benchmarks and NPU monitoring in one place. |

Current release: DEEPX SDK 2.5.0. For the version of each component, see the [version matrix](compatibility.md#version-matrix).

## How a model reaches the NPU

Every model takes the same three steps, whatever framework it comes from and whatever DEEPX product it runs on.

<ol class="dx-flow" markdown>
<li markdown><strong>Model</strong><span>Export your trained model to ONNX, or pick a precompiled one from DX-ModelZoo</span></li>
<li markdown><strong>Compile</strong><span>On the host, DX-COM quantizes it to INT8 and writes one `.dxnn` file</span></li>
<li markdown><strong>Run</strong><span>On the device, DX-RT loads the `.dxnn` file and runs it on the NPU from Python or C++</span></li>
</ol>

Only want to try the NPU? Skip the compile step: download a precompiled `.dxnn` file as shown in [Your first model](quickstart.md#before-you-start).

??? info "What is a `.dxnn` file?"

    A `.dxnn` file is the compiled model: one binary that DX-COM writes and DX-RT loads.

    * It holds the quantized model as one or more NPU tasks, plus any CPU tasks for the parts the NPU does not run.
    * The same file runs on every DEEPX product: DX-M1, DX-M1M and DX-H1 Quattro.
    * It records the DX-COM version that made it, and DX-RT only loads formats it knows.
    * `dxparse -m model.dxnn -v` prints its inputs, outputs, memory use and which task runs on the NPU or the CPU.

    See [Model files and DX-RT](compatibility.md#model-files-and-dx-rt) for every format version.

??? info "Why does the model need compiling?"

    The NPU does not run ONNX. DX-COM turns the trained model into what the NPU executes:

    * **INT8 quantization**: models are trained in FP32, the NPU computes in INT8. DX-COM runs about 100 of your images through the model (calibration) to find the value ranges and maps them to 8 bits. You do not retrain anything.
    * **Graph optimization and split**: operators the NPU supports become NPU tasks. The rest, for example the last steps of a detector's post processing, stays as a CPU task that DX-RT runs with ONNX Runtime.
    * **One binary**: the result is one `.dxnn` file with everything DX-RT needs. You compile once on the host and copy the file to any device.

    You do not need an NPU to compile. See [INT8 and quantization in one minute](npu-basics.md#int8-and-quantization-in-one-minute), [DX-COM](../compiler/index.md) and [Quantization](../compiler/quantization.md).

??? info "What happens during one inference?"

    Your app loads the `.dxnn` file, sends each frame to the NPU and gets the results back. The CPU parts of the model run on the device's CPU with ONNX Runtime.

    See [How DX-RT works](../runtime/index.md#how-it-works).

## Two machines

The only thing that travels between the host and the device is the `.dxnn` file.

<div class="dx-compare" markdown>
<div markdown>
**Host: where you compile**

* **Architecture**: x86_64 (Intel or AMD PC) only.
* **What it needs**: Linux, 16 GB RAM, Python 3.8 to 3.14. No NPU needed.
* **What runs there**: DX-COM (`dxcom`, `dx_com`), the ONNX export of your model, DX-ModelZoo compiles.
</div>
<div markdown>
**Device: where you run**

* **Architecture**: x86_64 or aarch64 (64 bit Arm board).
* **What it needs**: A DEEPX NPU in a PCIe or M.2 slot. Ubuntu, Debian or Windows. 8 GB RAM. A physical machine, not a virtual machine.
* **What runs there**: NPU driver, firmware, DX-RT (`dx_engine`, `libdxrt`, `dxcli`, `dxrun`), DX-APP, DX-Stream.
</div>
</div>

Full tables: [Supported environments](compatibility.md#supported-environments).

??? info "Can one machine be both?"

    Yes. An x86_64 PC with a DX-M1 M.2 module compiles and runs on the same machine: install DX-COM and the runtime side by side, and you do not need to copy the `.dxnn` file anywhere.

    An aarch64 board cannot compile, because DX-COM is x86_64 only. Pair it with an x86_64 host, or download a precompiled `.dxnn` file ([Your first model](quickstart.md#before-you-start)) and skip the compile step.

## Pick your path

<div class="grid cards" markdown>

- :material-book-open-variant: **I know nothing about NPUs**

    ---

    What an AI model is and why small devices need their own AI chip. No code.

    [:octicons-arrow-right-24: NPU basics](npu-basics.md)

- :material-rocket-launch: **I have an NPU and want to see it work**

    ---

    <span class="dx-pill dx-pill--easy">Easy path</span> Install the SDK, then compile YOLO26n and run it on the NPU.

    [:octicons-arrow-right-24: Install](install.md) · [:octicons-arrow-right-24: Your first model](quickstart.md)

- :material-vector-triangle: **I have my own model**

    ---

    Export it to ONNX, then compile and run it like the example model.

    [:octicons-arrow-right-24: Prepare an ONNX model](../compiler/onnx-models.md) · [:octicons-arrow-right-24: Your first model](quickstart.md)

- :material-application: **I want ready made demos**

    ---

    C++ and Python examples for 497 models across 29 vision tasks. Run one as it is or copy it as the start of your app.

    [:octicons-arrow-right-24: DX-APP](../tools/app/index.md)

- :material-video-input-component: **I want video pipelines**

    ---

    GStreamer elements for real time, multi stream inference on the NPU.

    [:octicons-arrow-right-24: DX-Stream](../tools/stream/index.md)

- :material-speedometer: **I want to evaluate the hardware**

    ---

    Measure FPS and latency with `dxrun`, then compare ready made models with DX-ModelZoo.

    [:octicons-arrow-right-24: Benchmark and tune](benchmark.md) · [:octicons-arrow-right-24: DX-ModelZoo](../tools/model-zoo/index.md)

</div>

Keep two pages at hand while you work: [Compatibility](compatibility.md) for the version matrix and supported environments, and [Troubleshooting](troubleshooting.md) for install and device errors. For words and old product names you meet in our material, see the [Glossary](../reference/glossary.md).
