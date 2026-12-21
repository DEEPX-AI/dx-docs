---
title: Benchmark and tune
description: Measure a compiled model with dxrun, read the profiler, find the best buffer count and learn the three rules before you quote an FPS.
---

# Benchmark and tune

This page shows you how to measure a compiled model with `dxrun` and find the buffer count that gives the best FPS, before you write any code.

## Before you start

* A compiled `.dxnn` model on the device. The commands below use `model.dxnn`, the YOLO26n model from [Your first model](quickstart.md). No model yet? Download a precompiled one: see the note in its [Before you start](quickstart.md#before-you-start).
* DX-RT is [installed](install.md) on the device and `dxrun` is on your `PATH`. `dxrun -h` prints the options.

## Step 1. Measure with dxrun

<span class="dx-pill dx-pill--easy">Easy path</span>

```bash
dxrun -m model.dxnn -t 10 -w 20 -v # (1)!
```

1. `-w 20` does 20 warm up runs before measuring, `-t 10` then runs for 10 seconds on all 3 cores, and `-v` prints the timing lines with the FPS. This is the NPU only FPS: add `--use-ort` before you quote it ([Step 4](#step-4-check-the-three-rules)).

Other questions `dxrun` can answer:

| Question | Command | What it answers |
|---|---|---|
| Does it run at all? | `dxrun -m model.dxnn` | Runs 30 inferences (the `-l` default) and prints the FPS. A number means the driver, the firmware, DX-RT and the model all work. |
| With the CPU part of the model included? | `dxrun -m model.dxnn -t 10 -w 20 --use-ort` | The run above, with the CPU task at the end of the model included, as in your application. |
| Where does the time go? | `dxrun -m model.dxnn --profiler -v` | Timing metrics on the console and a `profiler.json` timeline of every step. |
| What is the best buffer count? | `dxrun -m model.dxnn --max-throughput` | Measures one buffer count after another and recommends the best one. |
| At my application's frame rate? | `dxrun -m model.dxnn -f 30 -t 10 -v` | Sends 30 images per second for 10 seconds and shows the latency at that rate. |
| On one core only? | `dxrun -m model.dxnn -n 1 -t 10` | Binds the run to `NPU_0`, one of the 3 cores: the FPS one core gives while the other two serve other models. |

By default `dxrun` prints only the FPS. Add `-v` to any command to also print the timing metrics. Every option is listed in [Command line tools](../runtime/cli.md#dxrun).

### Read the numbers

With `-v`, `dxrun` prints five averages at the end of the run (see [dxrun output](../runtime/cli.md#output)). The last column reads the same number in Python:

| Metric | What it is | Python |
|---|---|---|
| NPU Processing Time | Time the NPU cores compute for one request | `get_npu_inference_time_mean()` |
| Queue Wait Time | Time a request waits in the NPU and CPU task queues | Not in Python. C++ `GetQueueWaitTime()` |
| E2E Response Time | From the request to the result, with waits and transfers | `get_e2e_response_time_mean()` |
| Latency | E2E response time without the buffer wait and the queue wait | `get_core_latency_mean()` |
| FPS | Completed inputs per second | `run_benchmark(num_loops, input_data=None)` |

The getters return microseconds. Each one also has `_list()`, `_std()` and `_count()` variants.

In benchmark mode the queue stays full, so the queue wait and the E2E response time grow with the buffer count. Latency shows the per request processing time, so compare buffer counts on Latency and FPS.

??? note "`get_latency()` is the E2E response time"
    Since DX-RT 3.5.0, `get_latency()` returns the E2E response time, not the Latency row above. For the Latency row use `get_core_latency()`.

## Step 2. See where the time goes

```bash
dxrun -m model.dxnn --profiler -v # (1)!
```

1. Runs 30 inferences, prints the metrics and writes `profiler.json` in the working directory.

The profiler records every step of one image's trip, from your request to the result:

```mermaid
flowchart LR
    subgraph T["NPU task"]
        direction LR
        B["NPU Input<br>Format Handler"] --> C["PCIe Write"] --> D["NPU Core"] --> E["PCIe Read"] --> F["NPU Output<br>Format Handler"]
    end
    A["Buffer Wait"] --> B
    F --> G["CPU Task<br>Queue Wait"] --> H["cpu_N"]
```

The CPU events appear only with `--use-ort`. Every event is listed in [Profiler events](../runtime/configuration.md#profiler-events).

| Event | What happens | If it is the bottleneck |
|---|---|---|
| Buffer Wait | The request waits for a free inference buffer | Raise the buffer count (Step 3), or set `DXRT_DYNAMIC_CPU_THREAD=ON` |
| NPU Input Format Handler, NPU Output Format Handler | Padding and layout conversion on the CPU of the device | [Format conversion acceleration](../runtime/configuration.md#acceleration), in accelerated builds only |
| PCIe Write, PCIe Read | The image travels to the NPU and the result comes back | Hide it with more buffers, so a core always has the next image ready |
| NPU Core | The 3 cores compute | The hardware ceiling |
| CPU Task Queue Wait, `cpu_N` | The CPU part of the model waits in the CPU task queue, then runs in ONNX Runtime on thread N | [CPU op acceleration](../runtime/configuration.md#acceleration), in accelerated builds only, or set `DXRT_DYNAMIC_CPU_THREAD=ON` |

What the timeline tells you about YOLO26n on a DX-M1:

* The DX-M1 has 3 NPU cores. Each one needs about 8.5 ms per image, so the chip tops out at about 350 FPS.
* Most of an image's trip is moving data, so a core sits idle unless the next image is already ready. More buffers fix that (Step 3).

??? info "How to plot profiler.json"
    Install the plot dependencies, then draw `profiler.json`:

    ```bash
    pip install -r tool/profiler/requirements.txt
    pip install matplotlib
    python3 tool/profiler/plot.py -i profiler.json # (1)!
    python3 tool/profiler/plot_html.py -i profiler.json -o result.html # (2)!
    ```

    1. Writes one PNG timeline per NPU, such as `profiler_Device_0.png`. Add `-a` to pick 200 jobs from the stable middle of the run and `-t` to print the durations on the bars.
    2. Writes one interactive HTML file. Needs `pandas` and `plotly`.

    All options are in [Plot the timeline](../runtime/configuration.md#plot-the-timeline).

## Step 3. Find the best buffer count

A buffer holds one request in flight: one image that DX-RT has accepted and not yet returned. The default is 6, so up to 6 images travel through the pipeline at the same time. More buffers keep the cores fed, up to a point, and `dxrun` can find that point for you.

```bash
dxrun -m model.dxnn --max-throughput # (1)!
```

1. Searches buffer counts from 3 up to 100 and prints the recommended count. Add `--buffer-count 3-16` to measure every value in a range instead.

??? info "How the search works"
    It measures each buffer count 3 times for 2 seconds, averages the FPS and recommends the smallest count within 1% of the peak. The stop rules and the options are in [Find the best buffer count](../runtime/cli.md#find-the-best-buffer-count).

Measured with YOLO26n on a DX-M1:

| Buffer count | FPS |
|---|---|
| 3 | 92.02 |
| 4 | 131.31 |
| 5 | 194.73 |
| **6** | **228.42** (default) |
| 7 | 251.24 |
| 8 | 278.25 |
| 9 | 305.55 |
| 10 | 316.48 |
| 11 | 319.97 |
| 12 | 319.50 |
| **13** | **324.44** (best) |
| 14 | 320.62 |
| 15 | 323.96 |
| 16 | 321.85 |

From 3 to 10 buffers the FPS more than triples. After 11 it levels off around 320 FPS, and the search recommends 13. A 10 second run confirms it: 327 FPS with 13 buffers, against 226 with the default 6.

Use the result:

```bash
dxrun -m model.dxnn -t 10 --buffer-count 13 # (1)!
```

1. A 10 second benchmark with 13 requests in flight. Add `-v` to see how the queue wait changed.

In your own code, set `buffer_count` on the `InferenceOption` before you create the engine:

```python
from dx_engine import InferenceEngine, InferenceOption

option = InferenceOption()
option.buffer_count = 13  # (1)!
ie = InferenceEngine("model.dxnn", option)
```

1. Requests in flight, 1 to 100. The default is 6.

The extra buffers pay off with `run_async` and batch calls, which keep several requests in flight. A plain `run` sends one request at a time. [Build your application](build-your-app.md) shows the full option set and the async loop.

??? info "Why more buffers are faster"
    * A core sits idle unless the next image is already ready (Step 2). With enough buffers the cores never wait for data.
    * More buffers do not make one image faster: see [Read the numbers](#read-the-numbers).

??? info "What it costs"
    * Each buffer takes NPU memory, and memory on the device too. For YOLO26n, `dxparse -m model.dxnn -v` shows the model at 3.26 MB and the 6 default buffers at 114.54 MB: the buffers, not the weights, use the memory.
    * An NPU memory overflow ends `dxrun` at once, and the search gives no recommendation. If that happens at large counts, lower the upper bound: `dxrun -m model.dxnn --max-throughput --buffer-count 3-16`.
    * `dxtop` shows the NPU memory in use while you test.

## Step 4. Check the three rules

1. **Run long enough.** A 30 image run with the profiler gave 169 FPS for YOLO26n. The same model with the same 6 buffers gave 226 FPS over 10 seconds. Use `-t 10 -w 20`.
2. **Include the CPU step.** By default `dxrun` runs only the NPU task and skips the CPU task at the end of the model. Your application does not skip it. Add `--use-ort`.
3. **Count your own code.** Your application also resizes frames and draws boxes, so the end to end FPS is lower than the `dxrun` number. Run `dxrun` at your target rate with `-f 30`, check that the metrics hold, then measure the whole application.

## Other tools

| Tool | Use it for | Read more |
|---|---|---|
| `dxtop` | Live core use, temperature, clock and NPU memory for every NPU, like `top` | [dxtop](../runtime/cli.md#dxtop) |
| `dxbenchmark` | Every model in a folder in one go, with an HTML report of FPS, latency and stability charts | [dxbenchmark](../runtime/cli.md#dxbenchmark) |
| DX-Fit | A search over DX-RT runtime settings for the best FPS on your system | [DX-Fit](../runtime/dx-fit.md) |
| DX-Benchmark | One standard YOLO26 procedure, so results compare across machines and SDK releases | [DX-Benchmark](../tools/benchmark.md) |
| Profiler in code | Turn the profiler on from Python or C++ and read the timing of each job | [Profiler](../runtime/configuration.md#profiler) |

## Next steps

* [Build your application](build-your-app.md): inference options, async inference and three models in parallel.
* [Command line tools](../runtime/cli.md): every `dxrun` option, validation message and exit code.
* [Configuration](../runtime/configuration.md): the profiler, acceleration and global settings.
