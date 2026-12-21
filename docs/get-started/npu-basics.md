---
title: NPU basics
description: What an AI model is, why edge devices need an NPU, how INT8 works, and what DX-M1 offers.
---

# NPU basics

An NPU (neural processing unit) is a chip built to run AI models with little power. A GPU (graphics processing unit) is a general purpose chip, built for graphics, that also runs AI models. We design NPUs for the edge, that is devices such as robots and cameras that run AI themselves instead of sending data to a server.

This page gives you the few concepts you need before you compile and run a model on a DEEPX NPU: what a model is, why the edge needs its own chip, how an NPU differs from a GPU, what INT8 means, and what DX-M1 is.

## What an AI model is

An AI model is a large set of numbers plus a fixed sequence of operations on them. For one camera frame, those operations repeat billions of times.

??? info "Weights, activations and layers"

    * **Weights** are the numbers the model learned during training. They do not change when you run it.
    * **Activations** are the numbers the model produces while it works on one input. They change with every frame.
    * **Layers** are the operations, in order. Each layer takes the activations of the one before it and produces new ones.

    A frame goes in at the first layer and through every layer to the last. The output is what your application needs: boxes around objects, a class label for the image, or a mask that marks each pixel.

## Why the edge needs its own chip

Take a pick and place robot. The objects are always different, and so are their positions. It is the simplest task in robotics, and it still needs one model after another:

<ol class="dx-flow" markdown>
<li markdown><strong>See and find</strong><span>Detection and segmentation. Models running: 1</span></li>
<li markdown><strong>Grab it</strong><span>Grasp pose estimation. Models running: 2</span></li>
<li markdown><strong>Plan path</strong><span>Motion planning and collision avoidance. Models running: 3</span></li>
<li markdown><strong>Hold it</strong><span>Force and tactile control. Models running: 4</span></li>
<li markdown><strong>Supervise</strong><span>An agent that retries, replans or stops. Models running: 5 or more</span></li>
</ol>

Every model keeps running until the job is done. One simple task means five or more models at the same time. A humanoid, with two arms, two hands, legs to balance, several cameras and a supervisor over all of it, needs eight or more models in parallel, in real time, on a battery.

The chip that runs the models sits inside the robot or the camera, and it works under four constraints:

<div class="grid cards" markdown>

- :material-timer-outline: **Real time**

    ---

    No cloud round trips. The answer must be ready before the next frame arrives.

- :material-shield-lock-outline: **On device**

    ---

    Data stays local. Frames never leave the robot or the camera.

- :material-battery-50: **On a battery**

    ---

    Every watt matters. Power is a budget, not a given.

- :material-fan-off: **No fan**

    ---

    Sealed enclosure. Heat has nowhere to go, so the chip must stay cool on its own.

</div>

## GPU vs NPU

A GPU and an NPU both run AI models. They differ in what the silicon is built for.

<div class="dx-compare" markdown>
<div markdown>
**GPU**

* **Compute:** general purpose parallel cores, built for graphics and any kind of math.
* **Memory:** more trips to DRAM between operations, so more energy goes into moving data.
</div>
<div markdown>
**NPU**

* **Compute:** the AI specific operations are carved into silicon. The chip is smaller and uses less power.
* **Memory:** fewer trips to DRAM.
</div>
</div>

??? info "Why moving data costs more than computing"

    A multiply or an add happens inside the chip, right next to the data it needs. Reading a value from DRAM means driving a signal off the chip, across the board and back again. That trip takes far more energy than the arithmetic it feeds.

    A model performs billions of operations per frame, so the data path matters as much as the math. An NPU is laid out to make fewer of these trips, so less energy goes into moving data.

## INT8 and quantization in one minute

Quantization converts the model's numbers from 32 bit floats to 8 bit integers so the NPU can run it. DX-COM does it for you.

<ol class="dx-flow" markdown>
<li markdown><strong>Trained in FP32</strong><span>Your model leaves training with 32 bit floating point numbers.</span></li>
<li markdown><strong>Converted by DX-COM</strong><span>100 calibration images (the `calibration_num` default) set the value ranges. DX-COM maps each range to 8 bit integers.</span></li>
<li markdown><strong>Computed in INT8</strong><span>The NPU runs the model with 8 bit integers: less memory, less data to move, less power.</span></li>
</ol>

When the INT8 result is not accurate enough, DX-COM has tools to improve it: other calibration settings, the Q-PRO enhancement schemes and Q-Master training. See [Quantization](../compiler/quantization.md). Use calibration images that look like your real input: see [Calibration](../compiler/quantization.md#calibration).

## DX-M1 in numbers

DX-M1 is our NPU chip.

<div class="dx-stats" markdown>
<div class="dx-stat"><span class="dx-stat__value">25 TOPS</span><span class="dx-stat__label">INT8 compute: 25 trillion operations per second</span></div>
<div class="dx-stat"><span class="dx-stat__value">3 W</span><span class="dx-stat__label">typical power, 5 W maximum</span></div>
<div class="dx-stat"><span class="dx-stat__value">3</span><span class="dx-stat__label">NPU cores</span></div>
<div class="dx-stat"><span class="dx-stat__value">6,000+</span><span class="dx-stat__label">frames per second per watt on YOLOv6n</span></div>
</div>

## The product range

One chip, four form factors. They all run the same SDK and the same compiled `.dxnn` models.

| Product | Compute | Power | Form factor |
|---|---|---|---|
| DX-M1 | 25 TOPS | 5 W | M.2 and PCIe |
| DX-M1M | 25 TOPS | 3 W | Compact M.2 |
| DX-AIBOX | 25 TOPS | 5 W | Ready to deploy box |
| DX-H1 Quattro | 100 TOPS | 20 W | PCIe card for edge servers |

For the PCI device IDs and firmware folders of DX-M1, DX-M1M and DX-H1 Quattro, see [NPU products](compatibility.md#npu-products).

??? info "About DEEPX"

    * Founded in 2018 in Pangyo, Korea.
    * More than 600 patents worldwide.
    * Fabless: we design the chips in house, and Samsung makes them.
    * We design for a power envelope under 5 W.

## What this means for your code

* **Compile once per model and input size.** A `.dxnn` file is built for one fixed input shape. A new size means a new compile. See [Your first model](quickstart.md).
* **Feed uint8 HWC images.** Your code resizes the image and converts the color order from BGR to RGB, then sends it as uint8 HWC. The NPU does the divide by 255 and the layout change when DX-COM can move them, and `compiler.log` tells you which steps moved. See [Your first model](quickstart.md) and [Preprocessing that moves to the NPU](../compiler/config-reference.md#preprocessing-that-moves-to-the-npu).
* **Three cores pay off with async and parallel inference.** A synchronous call sends one request at a time, so not all cores stay busy. Asynchronous calls, which send several requests at once, and one model per core keep all three working: see [Build your application](build-your-app.md) and [Bound option](../runtime/configuration.md#bound-option).

## Next steps

* [Install](install.md): set up the device and the host.
* [Your first model](quickstart.md): compile YOLO26n and run it on the NPU.
* [Glossary](../reference/glossary.md): every term and abbreviation in one place.
