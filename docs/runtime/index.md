---
title: DX-RT
description: What DX-RT does, how one inference travels from your application to the NPU and back, how to install the runtime, and where each runtime topic lives.
---

# DX-RT

DX-RT is our runtime. It loads a compiled `.dxnn` model and runs it on a DEEPX NPU. You call it from Python (`dx_engine`) or C++ (`libdxrt`).

It runs on the device, the machine that holds the NPU card.

Current version: DX-RT 3.5.0 (DEEPX SDK 2.5.0).

## How it works

One inference, step by step:

1. Your application loads `model.dxnn` through the Python or C++ API.
1. DX-RT sends the weights to the NPU memory.
1. For each frame, your application sends the input. The NPU driver moves it to the NPU over PCIe.
1. The NPU cores run the network. Any CPU task of the model runs on the CPU of the device with ONNX Runtime (on by default in the API, `--use-ort` in `dxrun`).
1. The results come back to your application as output tensors.

```mermaid
flowchart TD
    app["Your application"] --> lib["dx_engine (Python) or libdxrt (C++)"]
    lib --> ort["ONNX Runtime<br>CPU tasks"]
    lib --> svc["dxrtd service"]
    svc --> drv["NPU driver"]
    lib -.->|without service| drv
    drv -->|PCIe| fw["Firmware<br>on the NPU"]
```

??? info "The four layers"

    Your application calls the library. The library talks to the NPU through the `dxrtd` service and the kernel driver. The firmware runs on the NPU itself.

    | Layer | What it is | What it does |
    |---|---|---|
    | Library | `libdxrt.so` (`dxrt.dll` on Windows), `dx_engine` | Loads the model and its NPU and CPU tasks, manages buffers, runs inference |
    | Service | `dxrtd`, run by systemd as `dxrt.service` | Shares NPUs between processes and schedules requests from several applications |
    | NPU driver | `dxrt_driver` and `dx_dma` kernel modules | Exposes `/dev/dxrt*`, moves data over PCIe with DMA, handles reset and recovery |
    | Firmware | `fw.bin` on the device | Runs the NPU cores, reports status and temperature, controls throttling |

    The service is on by default (`USE_SERVICE=ON` at build time). You need it when more than one process uses the NPU. See [Build from source](build-from-source.md#build-options) to change this, and [NPU driver and firmware](driver-firmware.md) for the driver and the firmware.

??? info "Key concepts"

    * **Model file**: one `.dxnn` file made by DX-COM. DX-RT 3.5.0 reads file format versions 6 to 9. A model may hold several NPU tasks and CPU tasks.
    * **Inference engine**: `InferenceEngine` owns one loaded model. Create it once and reuse it: loading a model is slow compared to one inference.
    * **Inference option**: `InferenceOption` picks the devices, the NPU cores, the buffer count (requests in flight) and whether CPU tasks run with ONNX Runtime. See [Inference option](configuration.md#inference-option).
    * **Data layout**: DX-RT uses NHWC tensors, so you feed HWC images. See [Data layout](run-inference.md#data-layout).

<!-- EDITING NOTE
  The install block below comes from snippets/install-runtime.md. Edit that file, not this page.
  The same snippet is also included in docs/get-started/install.md.
-->
--8<-- "snippets/install-runtime.md"

DX-COM, the compiler, installs on the host: see [Install the compiler](../get-started/install.md#install-the-compiler).

## Where to go

### Guides

<div class="grid cards" markdown>

- :material-rocket-launch: **Your first model**

    ---

    Compile a model and run it on the NPU.

    [:octicons-arrow-right-24: Your first model](../get-started/quickstart.md)

- :material-timer-outline: **Benchmark and tune**

    ---

    Measure FPS and latency with `dxrun`, read the profiler and find the best buffer count.

    [:octicons-arrow-right-24: Benchmark and tune](../get-started/benchmark.md)

- :material-application: **Build your application**

    ---

    Set inference options, go from sync to async and run three models in parallel.

    [:octicons-arrow-right-24: Build your application](../get-started/build-your-app.md)

</div>

### Use

<div class="grid cards" markdown>

- :material-play: **Run inference**

    ---

    Sync, async, batch and multi input inference in Python and C++.

    [:octicons-arrow-right-24: Run inference](run-inference.md)

- :material-cog: **Configuration**

    ---

    `InferenceOption`, global settings, device status and the profiler.

    [:octicons-arrow-right-24: Configuration](configuration.md)

- :material-console: **Command line tools**

    ---

    `dxcli`, `dxrun`, `dxparse`, `dxtop` and `dxbenchmark`: check, inspect and benchmark without code.

    [:octicons-arrow-right-24: Command line tools](cli.md)

- :material-book-open-variant: **DX-RT examples**

    ---

    Complete example programs, from a first inference to multi model pipelines.

    [:octicons-arrow-right-24: DX-RT examples](tutorials.md)

- :material-speedometer: **DX-Fit**

    ---

    Searches the runtime parameters for the best FPS on your system.

    [:octicons-arrow-right-24: DX-Fit](dx-fit.md)

</div>

### Reference

<div class="grid cards" markdown>

- :material-language-python: **Python API**

    ---

    `dx_engine`: every public class and method.

    [:octicons-arrow-right-24: Python API](python-api.md)

- :material-language-cpp: **C++ API**

    ---

    `dxrt_cxx_api.h`: every public class and method.

    [:octicons-arrow-right-24: C++ API](cpp-api.md)

- :material-language-csharp: **C# through the C API**

    ---

    Call DX-RT from C# with P/Invoke on the stable C API.

    [:octicons-arrow-right-24: C#](csharp.md)

</div>

### System

<div class="grid cards" markdown>

- :material-chip: **NPU driver and firmware**

    ---

    Versions, updates, module parameters and the Yocto layer.

    [:octicons-arrow-right-24: Driver and firmware](driver-firmware.md)

- :material-hammer-wrench: **Build from source**

    ---

    Build options, CMake settings and cross compilation.

    [:octicons-arrow-right-24: Build from source](build-from-source.md)

- :material-lifebuoy: **Troubleshooting**

    ---

    Common DX-RT, driver and firmware errors and how to fix them.

    [:octicons-arrow-right-24: Troubleshooting](troubleshooting.md)

</div>
