---
title: DX-COM
description: What DX-COM does, what it needs and produces, how to install it, and where to find each compiler topic.
---

# DX-COM

DX-COM is our compiler: it turns a trained ONNX model into a `.dxnn` file that runs on a DEEPX NPU.
{ .dx-lead }

Current version: DX-COM 2.5.0 (DEEPX SDK 2.5.0).

## How it works

DX-COM quantizes the model to INT8 with your calibration images, optimizes the graph, splits it between NPU and CPU, and writes one `.dxnn` file, named after your ONNX file (`model.onnx` gives `model.dxnn`).

??? info "What are quantization and calibration?"

    Quantization converts the model's numbers from 32 bit floats to 8 bit integers (INT8) so the NPU can run it. Calibration runs your sample images through the model and records the value range of each activation, and DX-COM uses these ranges to map FP32 values to INT8.

    More in [NPU basics](../get-started/npu-basics.md#int8-and-quantization-in-one-minute).

```mermaid
flowchart LR
    A[ONNX model] --> D[DX-COM]
    B[JSON config] --> D
    C[Calibration images] --> D
    D --> E[model.dxnn]
    D --> F[compiler.log<br>optional]
    D --> G[model_summary.html<br>optional]
    E --> H[DX-RT 3.5.0 or later<br>on the device]
```

| Item | What it is |
|---|---|
| In: ONNX model | Your trained model: opset 11 to 21, batch size 1, static input shape. See [Prepare an ONNX model](onnx-models.md). |
| In: JSON config | Input name and shape, calibration settings and the preprocessing chain. See [Config file reference](config-reference.md). |
| In: calibration data | About 100 representative images, or a PyTorch `DataLoader` from Python. DX-COM uses them to measure value ranges for INT8. |
| Out: `.dxnn` | The compiled INT8 model, file format v9. It needs DX-RT 3.5.0 or later. |
| Out: `compiler.log` | Full log, written with `--gen_log`. |
| Out: `<model>_summary.html` | HTML report, written with `--export_html`. See [Summary report](summary-report.md). |

Good to know:

* You do not need an NPU, its driver or DX-RT to compile. DX-COM runs on any supported x86_64 Linux host.
* DX-COM has a CLI (`dxcom`) and a Python API (`dx_com`). There is no C++ compiler API. To run the `.dxnn` file from Python or C++, use [DX-RT](../runtime/index.md).
* A GPU is optional: it speeds up quantization. [Q-Master](q-master.md) training needs a CUDA GPU.

??? info "System requirements"

    Supported OS, architecture and Python versions: see **Supported hosts** in [Install the compiler](#install-the-compiler). The host also needs:

    | Item | Requirement |
    |---|---|
    | glibc | 2.31 or newer (the wheels are tagged `manylinux_2_31_x86_64`). Check with `ldd --version`. |
    | RAM | 16 GB or more |
    | Disk | 8 GB or more free |
    | System libraries | OpenGL and GLib runtime: `libgl1` and `libglib2.0-0` (Debian, Ubuntu) or `mesa-libGL` and `glib2` (Fedora, RHEL, CentOS). Without them DX-COM raises `RequiredLibraryError`. |
    | GPU (optional) | NVIDIA GPU with CUDA and a CUDA build of PyTorch (`torch.cuda.is_available()` returns `True`). |

    !!! note
        Compiled results can vary slightly with the host environment (CPU architecture, OS and other hardware factors). Use `--float64_calibration` when you need the same result on different CPUs.

<!-- EDITING NOTE
  The install block below comes from snippets/install-compiler.md. Edit that file, not this page.
  The same snippet is also included in docs/get-started/install.md.
-->
--8<-- "snippets/install-compiler.md"

## Where to go

Pick the page by what you want to do.

### Start

<div class="grid cards" markdown>

- :material-play: **Compile a model**

    ---

    Run `dxcom` on your ONNX model and config, with every CLI option and our sample models.

    [:octicons-arrow-right-24: Compile a model](compile-a-model.md)

- :material-code-braces: **Config file reference**

    ---

    Every JSON key, every preprocessing operation and a complete working example.

    [:octicons-arrow-right-24: Config file reference](config-reference.md)

- :material-vector-triangle: **Prepare an ONNX model**

    ---

    Export from PyTorch with a static shape and batch size 1, then check the exported file.

    [:octicons-arrow-right-24: Prepare an ONNX model](onnx-models.md)

- :material-layers-triple: **Use cases**

    ---

    Copy ready examples: classification, multi input, non image data, edge devices and YOLO post processing.

    [:octicons-arrow-right-24: Use cases](use-cases.md)

</div>

### Accuracy

<div class="grid cards" markdown>

- :material-tune: **Quantization**

    ---

    Improve INT8 accuracy: pick a calibration method, then diagnose and re-quantize without a full recompile.

    [:octicons-arrow-right-24: Quantization](quantization.md)

- :material-school: **Q-Master (QAT)**

    ---

    Quantization aware training inside DX-COM, for when post training quantization is not accurate enough.

    [:octicons-arrow-right-24: Q-Master](q-master.md)

</div>

### Detection post processing

<div class="grid cards" markdown>

- :material-filter: **PPU for YOLO models**

    ---

    Move confidence filtering and class prediction onto the NPU Post Processing Unit, so the device CPU does less work.

    [:octicons-arrow-right-24: PPU](ppu.md)

- :material-flash: **Pre Optimize API**

    ---

    Speed up YOLO and RTMDet post processing on the CPU with `dx_com.pre_optimize()`.

    [:octicons-arrow-right-24: Pre Optimize](pre-optimize.md)

</div>

### Inspect and fix

<div class="grid cards" markdown>

- :material-file-document-outline: **Summary report**

    ---

    The HTML report of a compile: inputs, outputs, settings and which parts of the graph run on the NPU or the CPU.

    [:octicons-arrow-right-24: Summary report](summary-report.md)

- :material-lifebuoy: **Troubleshooting**

    ---

    DX-COM error types, the most common compile problems and how to fix them.

    [:octicons-arrow-right-24: Troubleshooting](troubleshooting.md)

</div>

### Reference

<div class="grid cards" markdown>

- :material-language-python: **Python API**

    ---

    `dx_com.compile()` parameters, calibration with a PyTorch `DataLoader`, `PPUConfig` and `QMasterConfig`.

    [:octicons-arrow-right-24: Python API](python-api.md)

- :material-format-list-checks: **Supported ONNX operators**

    ---

    The operators DX-COM compiles for the NPU, with the shape and attribute limits for each.

    [:octicons-arrow-right-24: Supported ONNX operators](onnx-operators.md)

- :material-folder-outline: **File structure**

    ---

    The sample model, calibration data and output folders of a `dx-compiler` repository install.

    [:octicons-arrow-right-24: File structure](file-structure.md)

- :material-robot: **Agent driven development**

    ---

    Compile with an AI coding agent that uses the DX-COM skills in the `dx-compiler` repository. Beta.

    [:octicons-arrow-right-24: Agent driven development](agent-driven-development.md)

</div>

## Next steps

* [Your first model](../get-started/quickstart.md): compile one model and run it on the NPU, end to end.
