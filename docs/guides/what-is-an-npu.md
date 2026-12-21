---
title: What is an NPU?
description: A plain language explanation of the neural processing unit, what makes it fast on little power, and the technical details behind it.
---

# What is an NPU?

This article explains what a neural processing unit is, starting from zero and ending at the silicon.
{ .dx-lead }

You can read it top to bottom without any background in computing. Each section has a closed box with the technical details: open the ones you are curious about.

## The 30 second answer

An NPU is a chip built for one job: running AI models. Because it does only that job, it does it fast and with very little power.

Think of three kitchens:

<div class="dx-compare dx-compare--3" markdown>
<div markdown>
**CPU: the master chef**

One brilliant cook who can make any dish. Works through the orders one after another.
</div>
<div markdown>
**GPU: the brigade**

Hundreds of cooks who all do the same step at once. Powerful, flexible, and hungry for energy.
</div>
<div markdown>
**NPU: the pizza line**

A kitchen built around one menu. Every station is in the right place, so nothing is wasted.
</div>
</div>

A CPU, a GPU and an NPU can all run an AI model. The difference is how much time and energy each one spends doing it.

??? info "Technical details: what each chip is built for"

    | Chip | Built for | How it runs a model |
    |---|---|---|
    | CPU | Any program, with complex branching logic | A few powerful cores execute general instructions one after another |
    | GPU | Graphics, and any math that repeats over large arrays | Thousands of small programmable cores run the same operation in parallel |
    | NPU | The operations of neural networks | Fixed circuits for those operations, fed by a data path designed around them |

    A CPU and a GPU are programmable: every step is an instruction that the chip must fetch and decode before it does any work. An NPU gives up most of that flexibility. The operations a neural network needs are laid out as circuits, so the chip spends its energy on the math and little else.

## What the work looks like

An AI model is a very long list of numbers and a fixed recipe of operations on them. To understand one camera frame, the chip multiplies and adds those numbers millions of times.

Nothing in that work is complicated. It is the same simple step, repeated at enormous scale. That is exactly the kind of work you can build a dedicated machine for.

<ol class="dx-flow" markdown>
<li markdown><strong>A frame comes in</strong><span>The image is just a grid of numbers: one per pixel and color</span></li>
<li markdown><strong>Layer after layer</strong><span>Each layer multiplies and adds, and passes its result to the next one</span></li>
<li markdown><strong>An answer comes out</strong><span>For example: a person here, a car there, with a confidence score</span></li>
</ol>

??? info "Technical details: counting the operations"

    Most of the work in a vision model is convolution. One convolution slides a small filter over the image and, at every position, multiplies the values under it by the filter weights and adds them up. Engineers call one multiply plus one add a MAC, for multiply and accumulate.

    A single layer shows the scale. Take a 3 × 3 convolution with 64 input channels and 64 output channels on a 160 × 160 feature map:

    ```text
    160 × 160 positions × 64 outputs × 64 inputs × 9 filter values = 943,718,400 MACs
    ```

    That is close to a billion operations for one layer of one frame. A model has dozens of layers, and a camera delivers 30 frames every second.

## Three ideas that make an NPU efficient

### 1. Build the operations into the chip

A general chip reads an instruction, works out what it means, and then does it. An NPU skips the reading. The operations of a neural network are already there as circuits, side by side, ready to run in parallel.

??? info "Technical details: fixed data paths"

    In a programmable processor, a large share of the energy goes into control: fetching instructions, decoding them, predicting branches, moving values between registers. A neural network needs almost none of that. Its sequence of operations is known before the first frame arrives.

    An NPU uses this. It arranges many multiply and accumulate units in arrays and wires them for the patterns that networks use, such as convolution. The compiler decides in advance which unit does what. At run time the chip follows that plan.

    The price is flexibility. An operation that the hardware does not have must run somewhere else. With DEEPX, DX-COM splits the model for you: the parts the NPU supports run on the NPU, the rest run on the CPU. See [Supported ONNX operators](../compiler/onnx-operators.md).

### 2. Use small numbers

Models are trained with very precise numbers. To recognize a cat, you do not need that precision. An NPU works with small whole numbers instead, which need far smaller circuits and far less memory.

Turning the precise numbers into small ones is called quantization. It happens once, before the model ever reaches the chip.

??? info "Technical details: FP32, INT8 and calibration"

    Training uses 32 bit floating point numbers (FP32). A DEEPX NPU computes with 8 bit integers (INT8). An 8 bit value takes a quarter of the memory of a 32 bit one, and an 8 bit multiplier is a much smaller circuit than a floating point one.

    Quantization maps each range of real values onto the 256 values an 8 bit integer can hold:

    ```text
    real value ≈ scale × (integer value − zero point)
    ```

    To choose a good `scale`, the compiler must know which values really occur inside the model. DX-COM finds out by running about 100 sample images through it. This step is called calibration. When the INT8 model is not accurate enough, DX-COM has further tools to improve it. See [Quantization](../compiler/quantization.md).

### 3. Keep the data close

Computing is only half of the cost. The other half is carrying numbers back and forth between the processor and the memory. An NPU is laid out so that the data travels as little as possible.

??? info "Technical details: why moving data matters"

    Every layer reads its inputs and weights from memory and writes its outputs back. On a general chip, much of that traffic goes to memory outside the processor (DRAM), and each trip costs time and energy.

    Our NPUs are designed to make fewer of those trips, so less energy goes into moving data. This is also why INT8 helps twice: smaller numbers mean less to compute and less to carry.

## How to read the numbers

Four numbers describe an NPU. They answer four different questions.

| Number | The question it answers |
|---|---|
| TOPS | How much math can the chip do each second? |
| Watts | How much power does it draw while doing it? |
| FPS | How many camera frames does one model get through each second? |
| FPS per watt | How much useful work do you get for the energy you spend? |

For DX-M1, our NPU chip:

<div class="dx-stats" markdown>
<div class="dx-stat"><span class="dx-stat__value">25 TOPS</span><span class="dx-stat__label">25 trillion INT8 operations per second</span></div>
<div class="dx-stat"><span class="dx-stat__value">3 W</span><span class="dx-stat__label">typical power, 5 W maximum</span></div>
<div class="dx-stat"><span class="dx-stat__value">3</span><span class="dx-stat__label">NPU cores that work in parallel</span></div>
</div>

??? info "Technical details: why TOPS is not FPS"

    TOPS tells you the size of the engine, not the speed of your trip. The FPS you get depends on your model, on how fast data reaches the chip, and on how you send your requests.

    Our own measurement with YOLO26n on a DX-M1 shows it. The same chip and the same model gave 226 FPS with the default settings and 327 FPS after one setting was tuned, because the three cores stopped waiting for data. [Benchmark and tune](../get-started/benchmark.md) shows how to measure and tune your own model.

## Where NPUs live

NPUs sit inside the machine that needs the answer: a robot, a camera, a vehicle. This is called the edge, as opposed to a data center far away.

A robot arm that picks objects from a bin shows why. It needs one model to see the objects, another to plan the grasp, another to plan the path, and more to hold and to supervise. They all run at the same time, inside the robot.

| The constraint | What it means |
|---|---|
| Real time | The answer must be ready before the next frame. No time for a round trip to the cloud. |
| On device | The data stays in the machine. |
| On a battery | Every watt counts. |
| No fan | The enclosure is sealed, so the chip must stay cool by itself. |

A chip that does a lot of math on a few watts fits all four. That is the reason NPUs exist.

## What an NPU does not do

An honest picture includes the limits:

* **It runs models, it does not train them.** You train on a PC or in the cloud, then bring the finished model to the NPU.
* **The model must be prepared first.** A compiler converts it into the form the chip runs. With DEEPX this is DX-COM, and the result is a `.dxnn` file.
* **The input size is fixed.** A compiled model expects one image size. A new size means a new compile.
* **Not every operation runs on the NPU.** The ones the hardware does not have run on the CPU of the same machine.

??? info "Technical details: the path of a model at DEEPX"

    ```mermaid
    flowchart LR
        A["Trained model<br>ONNX, FP32"] --> B["DX-COM<br>quantize and compile"]
        B --> C[".dxnn<br>INT8"]
        C --> D["DX-RT<br>on the device"]
        D --> E["NPU cores"]
        D --> F["CPU<br>unsupported parts"]
    ```

    * DX-COM runs on an x86_64 Linux PC and needs no NPU.
    * The `.dxnn` file runs on every DEEPX product: DX-M1, DX-M1M and DX-H1 Quattro.
    * DX-RT loads the file and gives you a Python and a C++ API.

    [Your first model](../get-started/quickstart.md) walks through all of it with a real detection model.

## Check yourself

??? question "Why not simply use a faster CPU?"

    A CPU spends much of its energy on being able to run any program. For the repeated multiply and add of a neural network, that ability is overhead. A robot on a battery cannot afford it.

??? question "Does a model lose accuracy on an NPU?"

    Quantization to INT8 changes the numbers slightly, so the results can differ a little from the original model. Calibration keeps that difference small, and DX-COM has tools for the cases where it is not small enough.

??? question "Can I run several models at once?"

    Yes. DX-M1 has three NPU cores, so you can give each model its own core. See [Build your application](../get-started/build-your-app.md#run-three-models-in-parallel).

## Next steps

* [NPU basics](../get-started/npu-basics.md): the short version, with the DEEPX product range.
* [Install](../get-started/install.md): set up the compiler and the runtime.
* [Your first model](../get-started/quickstart.md): compile a model and run it on the NPU.
* [Glossary](../reference/glossary.md): every term in one place.
