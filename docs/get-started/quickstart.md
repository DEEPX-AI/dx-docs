---
title: Your first model
description: Compile YOLO26n with DX-COM, inspect and benchmark it with the DX-RT tools, and run your first inference in Python.
---

# Your first model

This page takes you from an ONNX file to YOLO26n, a small object detection model, running on the NPU, and leaves you with a config and three scripts you can reuse for your own model.

<ol class="dx-flow dx-flow--compact" markdown>
<li markdown><strong>Get the model</strong></li>
<li markdown><strong>Collect calibration images</strong></li>
<li markdown><strong>Write `config.json`</strong></li>
<li markdown><strong>Compile</strong></li>
<li markdown><strong>Copy the model to the device</strong></li>
<li markdown><strong>Inspect it with `dxparse`</strong></li>
<li markdown><strong>Run it with `dxrun`</strong></li>
<li markdown><strong>Run your first inference in Python</strong></li>
<li markdown><strong>Run it on a real image</strong></li>
</ol>

Steps 1 to 5 run on the host (the PC that compiles), steps 6 to 9 on the device (the machine with the NPU). Host and device can be the same machine: see [Two machines](index.md#two-machines).

## Before you start

* The DEEPX SDK is installed: DX-COM on the host, the NPU driver, DX-RT and firmware on the device. See [Install](install.md).
* On the device, `dxcli -s` shows `Device 0`. See [Step 5. Verify the runtime](install.md#step-5-verify-the-runtime).
* On the device, `dx_engine` is in the Python environment you use: `python3 -c "import dx_engine; print(dx_engine.__version__)"` prints a version.
* `curl` and `git` on the host.

??? note "No host to compile on? Use a precompiled model"

    Download a precompiled MobileNetV2 (image classification) on the device and continue at [Step 6](#step-6-inspect-it-with-dxparse) with that file. Steps 6 to 8 work unchanged; step 9 is YOLO specific. Its shapes differ from YOLO26n: `dxparse` shows them.

    ```bash
    curl -fL -o model.dxnn https://sdk.deepx.ai/modelzoo/q-lite-dxnn/2_5_0/mobilenetv2_224x224.dxnn
    ```

    More precompiled models: [DX-ModelZoo](../tools/model-zoo/index.md).

??? note "Prefer the getting started scripts?"

    The full suite clone (`dx-all-suite`, see [Full suite clone](install.md#full-suite-clone)) has scripts that compile three sample models and run three DX-APP demos. Run them from the `dx-all-suite` folder in this order. If `runtime-0` installed the driver or firmware, restart as described in [Step 4. Restart](install.md#step-4-restart) and check `dxcli -s` before `runtime-1`.

    | Script | What it does |
    |---|---|
    | `./getting-started/compiler-0_install_dx-compiler.sh` | Installs DX-COM unless `dxcom -v` already works (`--force` reinstalls) |
    | `./getting-started/compiler-1_download_onnx.sh` | Downloads `YOLOV5S-1`, `YOLOV5S_Face-1` and `MobileNetV2-1` |
    | `./getting-started/compiler-2_setup_calibration_dataset.sh` | Downloads the calibration images |
    | `./getting-started/compiler-3_setup_output_path.sh` | Links `getting-started/dxnn` to the output folder |
    | `./getting-started/compiler-4_model_compile.sh` | Compiles the three models into `.dxnn` files |
    | `./getting-started/runtime-0_install_dx-runtime.sh` | Installs driver, firmware, DX-RT, DX-APP and DX-Stream unless the sanity check already passes (`--exclude-fw`, `--exclude-driver`, `--force`) |
    | `./getting-started/runtime-1_setup_input_path.sh` | Points the runtime examples at `getting-started/dxnn` |
    | `./getting-started/runtime-2_setup_assets.sh` | Downloads the DX-APP and DX-Stream demo assets |
    | `./getting-started/runtime-3_run_example_using_dxrt.sh` | Runs the three demos and prints FPS and latency (`--no-display` on headless machines) |

    All three models must compile in `compiler-4`, otherwise `runtime-3` stops with a file not found error. In Docker, run the scripts from `/deepx/getting-started` inside the containers.

## Step 1. Get the model

Make a working folder and download the test model into it:

```bash
mkdir -p yolo26n && cd yolo26n
curl -fL -o model.onnx https://sdk.deepx.ai/modelzoo/onnx/yolo26-n_640x640.onnx # (1)!
```

1. The input of YOLO26n is named `images` and has the shape `1x3x640x640`: one image, three color channels, 640 by 640 pixels.

??? note "Use your own model instead"

    Any source works: get the model to ONNX, then check it against the [rules for the ONNX file](../compiler/onnx-models.md#rules-for-the-onnx-file). Export a PyTorch checkpoint with `torch.onnx.export`:

    ```python
    import torch

    model = MyModel()  # (1)!
    model.load_state_dict(torch.load("model.pt", weights_only=True))  # (2)!
    model.eval()  # (3)!
    dummy_input = torch.randn(1, 3, 640, 640)  # (4)!
    torch.onnx.export(model, dummy_input, "model.onnx", opset_version=17, dynamo=False)  # (5)!
    ```

    1. `MyModel` is your own `torch.nn.Module` class: import or define it first.
    2. For a `.safetensors` checkpoint: `from safetensors.torch import load_file` and then `model.load_state_dict(load_file("model.safetensors"))`.
    3. Inference mode: Dropout and BatchNorm behave as at inference.
    4. The input shape the NPU will see. Batch size 1, static.
    5. `opset_version` 11 to 21 (22 and newer are not supported). `dynamo=False` selects the legacy exporter: without it, PyTorch 2.9 and later fail with `No module named 'onnxscript'`.

    Ultralytics YOLO models: use `model.export()` as shown in the [Ultralytics export guide for DEEPX](https://docs.ultralytics.com/integrations/deepx), not `torch.onnx.export`. A manual export can produce extra outputs.

??? info "Where to find models"

    Open model sources. Any of them works: get the model to ONNX, compile it, run it.

    | Source | What you find there |
    |---|---|
    | [Hugging Face](https://huggingface.co/models) | The largest open model hub |
    | [Ultralytics Platform](https://platform.ultralytics.com) | YOLO models, exports to DEEPX |
    | [Roboflow Universe](https://universe.roboflow.com) | Community vision models |
    | [LibreYOLO](https://libreyolo.com) | Open YOLO models |
    | [GitHub](https://github.com) | Research code and weights |
    | [PyTorch Hub](https://pytorch.org/hub) | Official PyTorch models |
    | [Hugging Face Trending Papers](https://huggingface.co/papers/trending) | Papers with code, formerly Papers With Code |

    Want to skip the compile? [DX-ModelZoo](../tools/model-zoo/index.md) has precompiled `.dxnn` files that run as they are.

??? info "Look inside the model with Netron"

    Open `model.onnx` in [Netron](https://netron.app):

    * The **input** name and shape go into `config.json` in step 3. For YOLO26n: `images`, `1x3x640x640`.
    * The boxes are the **nodes**. DX-COM options such as `--compile_input_nodes` take these node names, not the names of the lines between them (the tensors).

    Prefer a script? Print the input name and shape with Python: [Check the exported model](../compiler/onnx-models.md#check-the-exported-model).

## Step 2. Collect calibration images

DX-COM needs about 100 photos that look like the real input. Download the sample set from the `dx-compiler` repository and link it as `images` next to `model.onnx`:

```bash
git clone https://github.com/DEEPX-AI/dx-compiler.git
(cd dx-compiler && ./example/2-download_sample_calibration_dataset.sh)
ln -s dx-compiler/dx_com/calibration_dataset images # (1)!
ls images | wc -l # (2)!
```

1. Links the downloaded folder `dx-compiler/dx_com/calibration_dataset/` as `images`. You can copy the folder instead of linking it.
2. Counts the images: it should print about 100 or more. `ls images | head` shows their extensions, which go into `file_extensions` in step 3.

??? info "What is calibration?"

    The NPU computes with 8 bit integers (INT8), while the ONNX model stores 32 bit floats. To convert it, DX-COM must know the range of values that flows through each layer. Calibration runs your sample images through the model, records those ranges, and uses them to map the floats to INT8.

    * Use images that look like your real input. Do not use your test set.
    * Provide at least `calibration_num` images, 100 here. With fewer, DX-COM uses all of them and prints no warning.
    * Too few or unrepresentative images cost accuracy, not a compile error.

    More: [Quantization](../compiler/quantization.md#calibration).

??? note "Use your own photos"

    Put about 100 `.jpg` or `.png` photos that look like the real input in `images` instead. For YOLO26n: everyday scenes with people, cars and objects.

    ```bash
    mkdir -p images
    cp /path/to/photos/*.jpg images/ # (1)!
    ```

    1. Replace `/path/to/photos` with your folder. Subfolders of `images` are searched too.

## Step 3. Write `config.json`

Save this as `config.json` next to `model.onnx`. It tells DX-COM the model input, how to calibrate, and how to turn each calibration photo into exactly what the model expects:

```json
{
  "inputs": {"images": [1, 3, 640, 640]}, // (1)!
  "calibration_num": 100, // (2)!
  "calibration_method": "ema", // (3)!
  "default_loader": {
    "dataset_path": "images", // (4)!
    "file_extensions": ["jpeg", "jpg", "png", "JPEG"], // (5)!
    "preprocessings": [ // (6)!
      {"resize": {"mode": "pad", "size": 640, "pad_location": "edge", "pad_value": [114, 114, 114]}}, // (7)!
      {"div": {"x": 255}}, // (8)!
      {"convertColor": {"form": "BGR2RGB"}}, // (9)!
      {"transpose": {"axis": [2, 0, 1]}}, // (10)!
      {"expandDim": {"axis": 0}} // (11)!
    ]
  }
}
```

1. The ONNX input name and shape, exactly as Netron shows them. Batch size 1.
2. 100 calibration images set the INT8 ranges.
3. `ema`: a running average of the observed ranges. The default, and the right start for most models.
4. The folder from step 2. A relative path is resolved from the folder you compile in, not from the config file.
5. The extensions to read, case sensitive. Add any other extension that `ls images | head` shows.
6. The steps DX-COM applies to each photo, in this order. The loader reads every image as BGR (blue, green, red channel order), HWC, one byte per value (`uint8`).
7. Letterbox: keep the aspect ratio, fit the photo in 640x640 and fill the rest with grey (114) borders, like YOLO.
8. Pixels 0 to 255 become 0 to 1.
9. BGR to RGB: YOLO was trained on RGB images.
10. HWC to CHW: the layout PyTorch models expect.
11. Add the batch axis. The result is `1x3x640x640`, the shape in `inputs`.

??? info "Keys you may want to change"

    | Key | What to know |
    |---|---|
    | `calibration_num` | Try 1, 5, 10, 100 and 1000 and keep the most accurate. Default `100`. |
    | `calibration_method` | `ema` (running average, the default), `minmax` (extremes) or `iqr` (25th to 75th percentile, robust to outliers). Lowercase only. |
    | `div` | Can move to the NPU: check `compiler.log` in step 4. |
    | `convertColor` | Never moves to the NPU: your inference code must do it. |

    Every key, every operation and more examples: [Config file reference](../compiler/config-reference.md).

## Step 4. Compile

Your folder now holds `model.onnx`, `config.json` and `images/`. Compile from inside it, so that the relative `dataset_path` resolves, with the DX-COM environment active (`source ~/dx-com-venv/bin/activate` if you followed [Install](install.md#step-2-install-dx-com)):

=== "Python (recommended)"

    Save as `compile.py` next to the other files:

    ```python
    import dx_com

    dx_com.compile(
        model="model.onnx",       # (1)!
        config="config.json",     # (2)!
        output_dir="./compiled",  # (3)!
        gen_log=True,             # (4)!
        export_html=True,         # (5)!
    )
    ```

    1. The ONNX model to compile.
    2. The config from step 3.
    3. The output folder, created if it does not exist.
    4. Also write `compiler.log`.
    5. Also write an HTML summary.

    Run it:

    ```bash
    python3 compile.py
    ```

=== "CLI"

    ```bash
    dxcom -m model.onnx -c config.json -o compiled --gen_log --export_html
    ```

    `-m` model, `-c` config, `-o` output folder: the same arguments as the Python call. Every option: [Compile a model](../compiler/compile-a-model.md#cli-options).

Both write three files:

```text
compiled/
├── model.dxnn            # the compiled model for the NPU
├── compiler.log          # what ran where, and why
└── model_summary.html    # a report of the compiled graph
```

!!! warning "Read `compiler.log` before you write inference code"
    DX-COM moves preprocessing steps into the NPU graph when it can. Check which ones moved:

    ```bash
    grep "Added nodes" compiled/compiler.log
    ```

    ```text
    [INFO] - Added nodes: Div(x=255)
    ```

    Divide by 255 and the HWC to CHW transpose now run on the NPU, so your code feeds it plain `uint8` HWC images. The layout change is not listed in this line: confirm it with the `dxparse` input shape `[1, 640, 640, 3]` in step 6.

    Keep a step that moved and it runs twice: accuracy drops without an error.

    | Step from `config.json` | Who does it at inference |
    |---|---|
    | Letterbox resize to 640x640 | Your code |
    | BGR to RGB | Your code |
    | Divide by 255 | NPU |
    | HWC to CHW | NPU |
    | Batch axis | Not needed: you send one image per request |

??? info "What `model_summary.html` shows"

    Open `compiled/model_summary.html` in a browser. It is one self contained file with:

    * The model overview: parameter count and file sizes.
    * The input and output tensors.
    * The compile settings.
    * A pan and zoom graph viewer: which parts run on the NPU, which fall back to the CPU, and the reason for each fallback.

    See [Compilation summary report](../compiler/summary-report.md).

??? note "Compile takes a while or fails?"

    * Full optimization (`opt_level` 1, the default) takes longer. While you iterate, pass `opt_level=0` in Python or `--opt_level 0` on the CLI: fast compile with basic optimizations, NPU latency can be higher.
    * DX-COM quantizes on a CUDA GPU when it finds one, otherwise on the CPU.
    * An error you cannot read: add `verbose=True` (`--verbose`) to expand the message with its origin and direct cause.
    * The common errors and their fixes: [DX-COM troubleshooting](../compiler/troubleshooting.md). The first one, `DataLoaderError: Invalid JSON Configuration for input 'images': The config specifies (1, 640, 640, 3), but model requires (1, 3, 640, 640)`, means the `transpose` step is missing from `preprocessings`.

## Step 5. Copy the model to the device

Same machine? Run `cd compiled` and go to [Step 6](#step-6-inspect-it-with-dxparse).

```bash
scp compiled/model.dxnn user@device:~/ # (1)!
```

1. Replace `user@device` with your login and the address of the device.

!!! note "Use DX-COM and DX-RT from the same SDK release"
    A `.dxnn` file only loads in a DX-RT that knows its file format. Install both from the same row of the [version matrix](compatibility.md#version-matrix).

The remaining steps run on the device, in the folder that holds `model.dxnn`.

## Step 6. Inspect it with `dxparse`

`dxparse` reads the compiled model and prints what is inside, without running it:

```bash
dxparse -m model.dxnn -v # (1)!
```

1. `-v` adds the task dependencies and the memory use.

You should see something like:

```text
Model Memory Usage:
  - Total            : 117.80 MB
  - Buffers          : 114.54 MB
  - Buffer Pool Size : x6
Task Dependencies:
  npu_0 [NPU] (model input)
  npu_0 -> cpu_0 [CPU] (model output)
npu_0 [NPU]
  +- Model        :   3.26 MB
  +- Buffers (x6) : 114.54 MB
  +- Inputs:
     images {shape: [1, 640, 640, 3], uint8}
cpu_0 [CPU]
  +- Outputs:
     output0 {shape: [1, 300, 6], float32}
```

What it tells you:

* **Buffers, not weights, use the memory.** A buffer holds one request in flight: one image that DX-RT has accepted and not yet returned. The model is 3.26 MB; the 6 buffers take 114.5 MB. [Fewer buffers](benchmark.md#step-3-find-the-best-buffer-count) use less memory but may lower throughput.
* **Two tasks.** `npu_0` runs the network on the NPU; `cpu_0` runs the last steps of the model on the CPU of the device.
* **Input:** `uint8` images, 640x640x3, HWC. Exactly what `compiler.log` promised in step 4.
* **Output:** up to 300 detections, each with a box, a score and a class.

## Step 7. Run it with `dxrun`

`dxrun` runs the model and prints the throughput, so you can check the whole stack before you write any code:

```bash
dxrun -m model.dxnn -t 10 -v # (1)!
```

1. `-t 10` runs for 10 seconds. `-v` prints the timing lines too; without it you only get the FPS.

You should see these lines, with your own numbers:

```text
* Benchmark Result (N inputs)
  - NPU Processing Time Average : ... ms
  - Queue Wait Time Average     : ... ms
  - E2E Response Time Average   : ... ms
  - Latency Average             : ... ms
  - FPS                         : ...
```

FPS is the number to compare. The other lines: [dxrun output](../runtime/cli.md#output). Every option and the exit codes: [dxrun](../runtime/cli.md#dxrun).

The FPS is not fixed. With the default 6 buffers, YOLO26n on a DX-M1 gives about 226 FPS over 10 seconds; with 13 buffers, 327 FPS. How to find your best buffer count, and the three rules before you quote a number: [Benchmark and tune](benchmark.md).

## Step 8. Run your first inference in Python

Save this as `first_inference.py` in the folder with `model.dxnn`. It feeds the model one flat grey image, to check that everything loads and runs:

```python
import numpy as np
from dx_engine import InferenceEngine

with InferenceEngine("model.dxnn") as ie:  # (1)!
    print(ie.get_input_tensors_info())  # (2)!
    dummy = np.empty(ie.get_input_size(), np.uint8)  # (3)!
    dummy.fill(128)
    outputs = ie.run([dummy])  # (4)!
    for out in outputs:
        print(out.shape, out.dtype)
```

1. Loads the model onto the NPU. The `with` block releases it at the end.
2. The input name, shape and type, read from the `.dxnn` file.
3. One input buffer of the right size: 640 x 640 x 3 = 1,228,800 bytes, filled with mid grey.
4. One synchronous inference: blocks until the outputs are ready.

Run it in the environment that has `dx_engine` (`source ~/dx-venv/bin/activate` if you followed [Install](install.md#step-3-install-the-python-package)):

```bash
python3 first_inference.py
```

You should see the input info (`images`, `[1, 640, 640, 3]`, `uint8`) and then the shape and type of the output:

```text
(1, 300, 6) float32
```

!!! warning "Build input buffers with `np.empty()` and `fill()`, never `np.zeros()`"
    A buffer from `np.zeros()` can make the transfer to the NPU fail with `EFAULT`. Create it with `np.empty()` and fill it, as above. The reason: `np.zeros()` maps every page to one shared zero page, and the PCIe DMA driver then sees duplicate physical pages.

??? note "Prefer C++?"

    The same first inference in C++. Save as `main.cpp`:

    ```cpp
    #include "dxrt/dxrt_cxx_api.h"
    #include <cstdint>
    #include <iostream>
    #include <string>
    #include <vector>

    int main(int argc, char* argv[])
    {
        std::string model = argc > 1 ? argv[1] : "model.dxnn";
        try
        {
            dxrt::InferenceEngine ie(model);

            std::vector<uint8_t> input(ie.GetInputSize(), 128);
            auto outputs = ie.Run(input.data());

            for (auto& t : outputs)
            {
                std::cout << "output: " << t->name() << " shape:";
                for (auto d : t->shape()) std::cout << ' ' << d;
                std::cout << '\n';
            }
        }
        catch (const std::exception& e)
        {
            std::cerr << "error: " << e.what() << '\n';
            return 1;
        }
        return 0;
    }
    ```

    Save as `CMakeLists.txt` next to it. The `libdxrt-bin` package installs the CMake package under `/usr/local/lib/cmake/dxrt`:

    ```cmake
    cmake_minimum_required(VERSION 3.14)
    project(first_inference CXX)
    set(CMAKE_CXX_STANDARD 14)
    find_package(dxrt REQUIRED)
    add_executable(first_inference main.cpp)
    target_link_libraries(first_inference PRIVATE dxrt::dxrt)
    ```

    Build and run. You need CMake and a C++ compiler (`sudo apt install -y cmake build-essential`):

    ```bash
    cmake -S . -B build
    cmake --build build
    ./build/first_inference model.dxnn
    ```

    The full API: [C++ API](../runtime/cpp-api.md).

## Step 9. Run it on a real image

This script does the preprocessing that stayed in your code in step 4 (letterbox and BGR to RGB), runs the model, and prints the detections in the pixels of the original photo. It needs OpenCV, in the same environment:

```bash
pip install opencv-python
```

Save the script as `real_image.py` and put a photo named `street.jpg` next to it:

```python
import cv2
import numpy as np
from dx_engine import InferenceEngine


def preprocess(bgr, size=640):
    h, w = bgr.shape[:2]
    scale = min(size / w, size / h)  # (1)!
    nw, nh = round(w * scale), round(h * scale)
    canvas = np.full((size, size, 3), 114, np.uint8)  # (2)!
    canvas[:nh, :nw] = cv2.resize(bgr, (nw, nh))
    rgb = cv2.cvtColor(canvas, cv2.COLOR_BGR2RGB)  # (3)!
    return rgb.reshape(-1), scale  # (4)!


bgr = cv2.imread("street.jpg")
buf, scale = preprocess(bgr)
with InferenceEngine("model.dxnn") as ie:
    outputs = ie.run([buf])

for *xyxy, score, cls in outputs[0].reshape(-1, 6):  # (5)!
    if score > 0.25:
        box = [round(v / scale) for v in xyxy]  # (6)!
        print(int(cls), round(float(score), 2), box)
```

1. The scale that fits the photo inside 640x640 without distortion.
2. A grey (114) canvas: the same letterbox DX-COM used for calibration.
3. BGR to RGB in your code: this step did not move to the NPU.
4. One flat `uint8` buffer. No divide by 255, no transpose: the NPU does both.
5. 300 rows of `x1 y1 x2 y2 score class`.
6. Divide by `scale` to map the box back onto the original photo.

```bash
python3 real_image.py
```

It prints one line per detection above a score of 0.25: the class index, the score and the box as `[x1, y1, x2, y2]` in photo pixels.

Each of the 300 output rows is one detection:

| Column | Meaning |
|---|---|
| `x1`, `y1` | Top left corner of the box, in 640x640 input pixels |
| `x2`, `y2` | Bottom right corner |
| `score` | Confidence, 0 to 1 |
| `class` | Class index, `0` is person |

Load the engine once and reuse it for every frame: loading a model is slow compared to one inference. `run()` sends one request at a time, so not all 3 NPU cores of the DX-M1 stay busy. Async inference and several models in parallel: [Build your application](build-your-app.md).

## Next steps

<div class="grid cards" markdown>

- :material-speedometer: **Benchmark and tune**

    ---

    Find the best buffer count and the three rules before you quote an FPS.

    [:octicons-arrow-right-24: Benchmark and tune](benchmark.md)

- :material-application: **Build your application**

    ---

    Inference options, async inference and three models in parallel.

    [:octicons-arrow-right-24: Build your application](build-your-app.md)

- :material-cog: **Compiler**

    ---

    Every compiler option, the config file and how to get better INT8 accuracy.

    [:octicons-arrow-right-24: DX-COM](../compiler/index.md)

- :material-lightning-bolt: **Runtime**

    ---

    The runtime, its Python and C++ API and the command line tools.

    [:octicons-arrow-right-24: DX-RT](../runtime/index.md)

- :material-play: **DX-APP**

    ---

    Ready made demos for detection, segmentation and more.

    [:octicons-arrow-right-24: DX-APP](../tools/app/index.md)

</div>
