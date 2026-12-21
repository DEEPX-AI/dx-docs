---
title: Build your application
description: Go from the first YOLO26n inference to a real application with DX-RT, with inference options, synchronous variants, asynchronous inference and three models in parallel on the three NPU cores.
---

# Build your application

This page takes you from the first inference to a real application: you set the inference options, run synchronously or asynchronously, and run three models at once, one per NPU core.

## Before you start

* YOLO26n is compiled to `model.dxnn` and you ran it once from Python. See [Your first model](quickstart.md).
* You know the best buffer count for your model. For YOLO26n on a DX-M1 it is 13. See [Benchmark and tune](benchmark.md).

In the snippets below, `ie` is the engine, `buf` is the letterboxed 640 x 640 RGB `uint8` buffer that `preprocess()` returns in [Your first model](quickstart.md), and `bufs` and `frames` are lists of such buffers. In C++, `ie` is a `dxrt::InferenceEngine` and `input` is a `std::vector<uint8_t>` of `GetInputSize()` bytes.

## The pattern

Every DX-RT application repeats the same four steps.

```mermaid
flowchart LR
    A["Create the engine<br>once"] --> B["Preprocess<br>a frame"]
    B --> C["run() or<br>run_async()"]
    C --> D["Postprocess<br>the outputs"]
    D -->|next frame| B
```

* Create the engine once and reuse it. Loading a model is slow compared to one inference.
* Feed HWC buffers in the model's input type, `get_input_size()` bytes long. For YOLO26n that is `uint8`, 640 x 640 x 3 = 1,228,800 bytes: the letterboxed RGB image, with no divide by 255 and no transpose, because DX-COM moved those two steps into the model in [Step 4](quickstart.md#step-4-compile).
* The outputs are NumPy arrays. For YOLO26n, `outputs[0]` has shape `[1, 300, 6]`: 300 rows of `x1 y1 x2 y2 score class`.

## Run synchronously

<span class="dx-pill dx-pill--easy">Easy path</span>

`run()` waits until the outputs are ready. It runs one image at a time, so it tells you the latency: how long one image takes.

=== "Python"

    ```python
    outputs = ie.run([buf])
    ```

=== "C++"

    ```cpp
    auto outputs = ie.Run(input.data());
    ```

??? note "More ways to run synchronously"

    === "Python"

        ```python
        import numpy as np

        # Your own output buffer: no allocation per call
        out = np.empty(ie.get_output_size(), np.uint8)
        outputs = ie.run([buf], output_buffers=[out])

        # A batch: one inner list and one buffer per image
        inputs = [[b] for b in bufs]
        outs = [[np.empty(ie.get_output_size(), np.uint8)] for _ in bufs]
        results = ie.run(inputs, output_buffers=outs)

        # Built in benchmark: returns FPS
        fps = ie.run_benchmark(200, [buf])

        # Timing in microseconds, over every run so far
        print(ie.get_e2e_response_time_mean())
        print(ie.get_npu_inference_time_mean())
        ```

    === "C++"

        ```cpp
        // Your own output buffer: no allocation per call
        std::vector<uint8_t> output(ie.GetOutputSize());
        auto outputs = ie.Run(input.data(), nullptr, output.data());

        // A batch: one input buffer and one output buffer per image
        const int batch = 8;
        std::vector<std::vector<uint8_t>> in(batch, std::vector<uint8_t>(ie.GetInputSize()));
        std::vector<std::vector<uint8_t>> out(batch, std::vector<uint8_t>(ie.GetOutputSize()));
        std::vector<void*> inputBuffers, outputBuffers;
        for (int i = 0; i < batch; ++i) {
            inputBuffers.push_back(in[i].data());
            outputBuffers.push_back(out[i].data());
        }
        std::vector<dxrt::TensorPtrs> results = ie.Run(inputBuffers, outputBuffers);

        // Built in benchmark: returns FPS
        float fps = ie.RunBenchmark(200, input.data());

        // Timing in microseconds, over every run so far
        std::cout << ie.GetE2EResponseTimeMean() << " " << ie.GetNpuInferenceTimeMean() << "\n";
        ```

    * **Own output buffer**: the returned tensors point into it, so keep it alive while you use them. It must hold at least `get_output_size()` bytes.
    * **Batch**: DX-RT runs the images in parallel inside and returns when all are done. You must give one output buffer per image.
    * **Benchmark**: a quick FPS number without writing a loop.
    * **Timing**: end to end includes the wait for a buffer and in the queue. NPU time is the math alone.

!!! warning "Build input buffers with np.empty() and fill(), never np.zeros()"
    `np.zeros()` maps every page to one shared zero page. The PCIe DMA driver then sees duplicate physical pages and the transfer fails with `EFAULT`. Build buffers from real data, or with `np.empty()` followed by `fill()`.

## Set the options

Set an `InferenceOption` before you create the engine. Every option has a safe default, so start with the buffer count and add the rest when you need it.

=== "Python"

    ```python
    from dx_engine import InferenceEngine, InferenceOption

    option = InferenceOption()
    option.buffer_count = 13  # requests in flight
    ie = InferenceEngine("model.dxnn", option)
    ```

=== "C++"

    ```cpp
    dxrt::InferenceOption option;
    option.bufferCount = 13;  // requests in flight
    dxrt::InferenceEngine ie("model.dxnn", option);
    ```

??? note "All the options"

    | Option | Default | What it does |
    |---|---|---|
    | `devices` | `[]`: all cards | Which DX-M1 cards the engine may use, by device ID |
    | `bound_option` | `NPU_ALL` | Which of the 3 NPU cores the engine may use: `NPU_0`, `NPU_12` and so on |
    | `buffer_count` | 6 | Requests in flight, 1 to 100. Use the value from [Benchmark and tune](benchmark.md) |
    | `use_ort` | `True` when DX-RT is built with ONNX Runtime | Run the model's CPU task too: `cpu_0` in [Step 6](quickstart.md#step-6-inspect-it-with-dxparse). `False` skips it and returns the raw NPU tensors (6 for YOLO26n) |
    | `show_model_info` | `True` | Print a model summary when the engine loads. Prints only if you also enable the global `SHOW_MODEL_INFO` item, off by default: see [Global configuration](../runtime/configuration.md#global-configuration) |

    === "Python"

        ```python
        from dx_engine import InferenceEngine, InferenceOption

        option = InferenceOption()
        option.devices = [0]                                      # which DX-M1 card(s)
        option.bound_option = InferenceOption.BOUND_OPTION.NPU_0  # which NPU core(s)
        option.buffer_count = 13                                  # requests in flight
        option.use_ort = True                                     # run the CPU task too
        ie = InferenceEngine("model.dxnn", option)
        ```

    === "C++"

        ```cpp
        dxrt::InferenceOption option;
        option.devices = {0};                                            // which DX-M1 card(s)
        option.boundOption = dxrt::InferenceOption::BOUND_OPTION::NPU_0; // which NPU core(s)
        option.bufferCount = 13;                                         // requests in flight
        option.useORT = true;                                            // run the CPU task too
        dxrt::InferenceEngine ie("model.dxnn", option);
        ```

## Run asynchronously

<span class="dx-pill dx-pill--optional">Most images per second</span>

`run_async()` queues the request and returns at once, so all three cores stay busy. You need a pool of input buffers, a queue of free slots and a callback: a function DX-RT calls when a result is ready.

```python
import queue
import numpy as np
from dx_engine import InferenceEngine, InferenceOption

N = 13                                 # requests in flight
option = InferenceOption()
option.buffer_count = N

with InferenceEngine("model.dxnn", option) as ie:
    pool = [np.empty(ie.get_input_size(), np.uint8) for _ in range(N)]
    free_slots = queue.Queue()
    for slot in range(N):
        free_slots.put(slot)
    results = queue.Queue()

    def on_done(outputs, slot):        # runs on a DX-RT thread
        results.put([o.copy() for o in outputs])
        free_slots.put(slot)           # the buffer is free again
        return 0

    ie.register_callback(on_done)
    for frame in frames:               # your preprocessed uint8 HWC buffers
        slot = free_slots.get()        # wait for a free buffer
        pool[slot][:] = frame
        ie.run_async([pool[slot]], user_arg=slot)

    for _ in range(N):                 # every slot back means every job is done
        free_slots.get()
    print(results.qsize(), "frames done")
```

The same pattern in C++: [Tutorial 2](../runtime/tutorials.md#tutorial-2-from-sync-to-async).

Without a callback, collect each result with `wait()`. It blocks for that one job.

=== "Python"

    ```python
    job_id = ie.run_async([buf])
    outputs = ie.wait(job_id)
    ```

=== "C++"

    ```cpp
    int jobId = ie.RunAsync(input.data());
    auto outputs = ie.Wait(jobId);
    ```

The rules:

* `run_async()` queues the image and returns a job ID at once.
* `buffer_count` caps the requests in flight.
* Keep one input buffer per request and do not touch it until its job is done. The runtime may still be reading it.
* Keep the callback short: copy the outputs and do the heavy work in another thread. The callback runs on a DX-RT thread.
* `user_arg` comes back in the callback. Here it says which buffer is free again.
* `register_callback(None)` removes the callback.
* `run_async()` takes no batch. Call it once per image, or use `run()` for a batch.

## Run three models in parallel

<span class="dx-pill dx-pill--advanced">Advanced</span>

A DX-M1 has three NPU cores. Start one process per model and bind each one to its own core.

```python
import multiprocessing as mp
import numpy as np
from dx_engine import InferenceEngine, InferenceOption

def worker(core, model_path):
    option = InferenceOption()
    option.bound_option = getattr(InferenceOption.BOUND_OPTION, core)  # (1)!
    with InferenceEngine(model_path, option) as ie:
        buf = np.empty(ie.get_input_size(), np.uint8)
        buf.fill(128)
        for _ in range(100):  # (2)!
            outputs = ie.run([buf])
        print(core, "E2E us:", round(ie.get_e2e_response_time_mean()))

if __name__ == "__main__":
    ctx = mp.get_context("spawn")  # (3)!
    models = ["model.dxnn"] * 3  # (4)!
    cores = ["NPU_0", "NPU_1", "NPU_2"]
    procs = [ctx.Process(target=worker, args=(c, m)) for c, m in zip(cores, models)]
    for p in procs:
        p.start()
    for p in procs:
        p.join()
```

1. Turns the string `"NPU_0"` into the matching `BOUND_OPTION` value.
2. A simple loop to see it run. In your application, replace it with the async loop from [Run asynchronously](#run-asynchronously).
3. `spawn` starts each worker as a fresh Python process, so each one loads DX-RT and its own engine.
4. The same model three times, or three different ones.

* Each process creates its own engine. An engine cannot be shared between processes.
* Each process has its own Python, so pre and post processing run in parallel too.
* A slow or crashed model does not stop the other two.

??? info "Which core is which"

    `NPU_0`, `NPU_1` and `NPU_2` bind one core, `NPU_01`, `NPU_12` and `NPU_02` bind two, and `NPU_ALL`, the default, binds all three. An engine with `NPU_ALL` waits while other engines hold cores 0, 1 and 2, and starts when they release them. See [Bound option](../runtime/configuration.md#bound-option).

??? info "Several models in one process"

    Several engines in one process also work: create one engine per model, each with its own `bound_option`. The DX-RT examples show one engine per thread and engines created up front, see [Multi model pipelines](../runtime/tutorials.md#tutorial-3-multi-model-pipelines).

    Across processes, the `dxrtd` service shares the NPU and schedules the requests of every application. It is on by default. See [How DX-RT works](../runtime/index.md#how-it-works).

## Ready made building blocks

You do not have to write everything yourself.

<div class="grid cards" markdown>

- :material-application: **DX-APP**

    ---

    Ready to run example applications with post processing in C++ and Python. Copy one as the starting point for your own.

    [:octicons-arrow-right-24: DX-APP](../tools/app/index.md)

- :material-video-input-component: **DX-Stream**

    ---

    GStreamer elements that put NPU inference into a video pipeline, from camera to screen.

    [:octicons-arrow-right-24: DX-Stream](../tools/stream/index.md)

- :material-database: **DX-ModelZoo**

    ---

    Ready made models with configs and precompiled `.dxnn` files. Skip the compile step.

    [:octicons-arrow-right-24: DX-ModelZoo](../tools/model-zoo/index.md)

- :material-book-open-variant: **Tutorials**

    ---

    Step by step guides and complete demo applications: YOLO26, CLIP, OCR, hand landmarks and more.

    [:octicons-arrow-right-24: Tutorials](../tutorials/index.md)

</div>

## Next steps

* [Python API](../runtime/python-api.md): every class and method of `dx_engine`.
* [C++ API](../runtime/cpp-api.md): the same in C++.
* [Run inference](../runtime/run-inference.md): every run form in detail, with data layout.
* [Multi input models](../runtime/run-inference.md#multi-input-models): models with more than one input tensor.
* [Device status](../runtime/configuration.md#device-status) and [Runtime events](../runtime/configuration.md#runtime-events): watch temperature, load and errors from your code.
