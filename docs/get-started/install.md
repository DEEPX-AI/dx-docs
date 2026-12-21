---
title: Install
description: Install the NPU driver, DX-RT and firmware on the device and DX-COM on the host, with one easy path for each machine and every other route after it.
---

# Install

This page installs the DEEPX SDK: the runtime on the machine with the NPU and the compiler on the machine that compiles models.
{ .dx-lead }

--8<-- "snippets/install-quick.md"

These two commands are the core of the install. To finish it:

* **Compiler**: install the [system libraries](#step-1-install-the-system-libraries) first, then [verify](#step-3-verify-the-compiler).
* **Runtime**: install the [Python package](#step-3-install-the-python-package), [restart](#step-4-restart) and [verify](#step-5-verify-the-runtime).

Everything below explains these steps and the other install routes.

## Which machine?

<div class="dx-compare" markdown>
<div markdown>
**Device: has the NPU**

* **You install**: NPU driver, DX-RT, firmware, `dx_engine`. Optional: DX-APP, DX-Stream, DX-ModelZoo
* **Architecture**: x86_64 or aarch64

[Install the runtime](#install-the-runtime)
</div>
<div markdown>
**Host: compiles models**

* **You install**: DX-COM
* **Architecture**: x86_64 only

[Install the compiler](#install-the-compiler)
</div>
</div>

One machine can be both, for example an x86_64 PC with a DX-M1 M.2 module: do both installs on it.

## Before you start

* `sudo` rights on the machine, `curl`, and `git` for the routes that clone a repository. On Ubuntu and Debian: `sudo apt install -y curl git`.
* Internet access to GitHub, PyPI and `apt.releases.deepx.ai`.
* Device: the NPU seated in a PCIe or M.2 slot of a bare metal machine. Virtual machines with PCI passthrough are not supported for the driver and firmware.
* Host: at least 16 GB RAM and 8 GB free disk space. A first DX-COM install downloads several GB (it pulls in `torch` and `onnxruntime`). It needs no NPU, so a VM or a container works.

Supported systems, in full: [Supported environments](compatibility.md#supported-environments).

<!-- EDITING NOTE
  The two install sections below come from shared snippet files. Edit these files, not this page:
    - snippets/install-runtime.md
    - snippets/install-compiler.md
  The same snippets are also included in docs/runtime/index.md and docs/compiler/index.md.
-->
--8<-- "snippets/install-runtime.md"

---

--8<-- "snippets/install-compiler.md"

---

## Full guide

Both verify steps pass? Continue with [Your first model](quickstart.md). The rest of this page covers the other install routes: firmware by hand, the suite clone, source builds, Windows, Docker, the sanity check and the remaining uninstall routes.
{ .dx-lead }

### Device: driver, runtime and firmware

#### Update the firmware

The one line script and the suite clone flash the firmware for you (`./dx-runtime/install.sh --target=dx_fw` flashes it alone). The APT repository does not ship firmware. To flash it by hand, get the firmware files and use `dxcli`:

```bash
git clone --depth 1 https://github.com/DEEPX-AI/dx_fw.git # (1)!
sudo systemctl stop dxrt.service # (2)!
dxcli -g ./dx_fw/m1/2.7.6/mdot2/fw.bin # (3)!
dxcli -u ./dx_fw/m1/2.7.6/mdot2/fw.bin # (4)!
sudo systemctl start dxrt.service
```

1. Clones the firmware repository, newest commit only.
2. Stops the DX-RT service while the firmware is written.
3. Shows the version in the file, so you can check it before you write anything.
4. Writes the firmware. Use the file for your product (table below); `dxcli -s` shows the type of each NPU.

| Product | Firmware file |
|---|---|
| DX-M1 M.2 module | `dx_fw/m1/<version>/mdot2/fw.bin` |
| DX-M1M M.2 module | `dx_fw/m1m/<version>/mdot2/fw.bin` |
| DX-H1 Quattro | `dx_fw/m1/<version>/h1/fw.bin` |

Use `2.7.6` for DEEPX SDK 2.5.0, or `latest` for the newest published firmware. Then do a cold boot as described in [Step 4](#step-4-restart). The `dxcli` messages during an update and the recovery steps are in [NPU driver and firmware](../runtime/driver-firmware.md#update-the-firmware).

!!! warning "Do not cut power during an update"
    Losing power while the firmware is written can leave the NPU unusable. Uninstalling the SDK does not revert firmware that is already on the NPU.

#### Full suite clone

The `dx-all-suite` repository holds the runtime stack (NPU driver, DX-RT, firmware, DX-APP and DX-Stream), DX-ModelZoo, the compiler repository and the getting started scripts in one tree, at versions tested together. Use it to run our demos and example apps. It replaces [Step 2](#step-2-install-the-driver-dx-rt-and-firmware) and [Step 3](#step-3-install-the-python-package) of the runtime easy path.

```bash
git clone --recurse-submodules https://github.com/DEEPX-AI/dx-all-suite.git # (1)!
cd dx-all-suite
./dx-runtime/install.sh --all # (2)!
```

1. Clones the suite with all its submodules.
2. Installs the driver (as a DKMS package), DX-RT (as the `libdxrt-bin` package), the firmware, DX-APP and DX-Stream. It also creates the Python environment `dx-runtime/venv-dx-runtime` with `dx_engine`: activate it with `source dx-runtime/venv-dx-runtime/bin/activate`.

Then restart as in [Step 4](#step-4-restart) and verify as in [Step 5](#step-5-verify-the-runtime). In Step 5, activate `dx-runtime/venv-dx-runtime` instead of `~/dx-venv`.

??? note "If dx-runtime/ or dx-compiler/ is empty"

    Fetch the submodules:

    ```bash
    git submodule update --init --recursive
    git submodule status
    ```

    Every line of `git submodule status` must start with a space or `+`, not with `-`.

??? note "dx-runtime/install.sh options"

    | Option | Effect |
    |---|---|
    | `--all` | Install all modules: `dx_rt_npu_linux_driver`, `dx_fw`, `dx_rt`, `dx_app`, `dx_stream` |
    | `--runtime-only` | Install only the driver, DX-RT and firmware |
    | `--target=<module>[,<module>]` | Install the named modules, for example `--target=dx_rt,dx_app` |
    | `--exclude-fw`, `--exclude-driver`, `--exclude-rt`, `--exclude-app`, `--exclude-stream` | Skip one module; works with `--all` or `--target` |
    | `--driver-source-build` | Build the NPU driver from source instead of the DKMS package |
    | `--rt-source-build` | Build DX-RT from source instead of the Debian package |
    | `--skip-uninstall` | Do not uninstall the modules before installing |
    | `--use-ort=y`, `--use-ort=n` | Build DX-RT with or without ONNX Runtime support (default `y`) |
    | `--sanity-check=y`, `--sanity-check=n` | Run the sanity check for DX-RT or skip it (default `y`) |
    | `--venv_path=<path>` | Python environment path (default `dx-runtime/venv-dx-runtime`) |
    | `-f`, `--venv-force-remove` | Remove and recreate the environment (default on) |
    | `-r`, `--venv-reuse` | Reuse an existing valid environment |
    | `-v`, `--verbose` | Verbose logging |

??? note "DX-ModelZoo and the runtime only clone"

    To use DX-ModelZoo, install it into the same runtime environment:

    ```bash
    ./getting-started/modelzoo-0_install_dx-modelzoo.sh
    ./getting-started/modelzoo-1_prepare_assets.sh
    ```

    More in [Install DX-ModelZoo](../tools/model-zoo/install.md). You can also clone only the runtime repository: `git clone --recurse-submodules https://github.com/DEEPX-AI/dx-runtime.git`, then run `./install.sh --all` inside it.

#### From source

Use this route for custom kernels or development. First remove a DKMS driver package if one is installed (`sudo dpkg -r dxrt-driver-dkms`), because a manual driver install conflicts with it.

??? note "Build and load the driver"

    ```bash
    sudo apt-get update
    sudo apt-get install -y git build-essential linux-headers-$(uname -r) pciutils # (1)!
    git clone https://github.com/DEEPX-AI/dx_rt_npu_linux_driver.git
    cd dx_rt_npu_linux_driver/modules
    ./build.sh # (2)!
    sudo ./build.sh -c install --reload # (3)!
    cd ..
    sudo ./sanity_check.sh # (4)!
    ```

    1. The build tools and the headers of your running kernel.
    2. Builds the `dx_dma` and `dxrt_driver` modules.
    3. Installs them. `--reload` stops related services, unloads the old modules and loads the new ones. Use it only when you can interrupt running applications.
    4. Runs the driver sanity check. It writes logs to `sanity/result/`.

    Driver details, module parameters and DKMS: [NPU driver and firmware](../runtime/driver-firmware.md).

??? note "Build DX-RT"

    ```bash
    git clone https://github.com/DEEPX-AI/dx_rt.git
    cd dx_rt
    ./install.sh --all
    ./build.sh --clean # (1)!
    ./build.sh --install /usr/local # (2)!
    sudo cp ./service/dxrt.service /etc/systemd/system # (3)!
    sudo systemctl start dxrt.service
    cd python_package
    pip install . # (4)!
    ```

    1. Clean build of the library, `dxrtd` and the tools.
    2. Installs DX-RT under `/usr/local`.
    3. Check the `ExecStart` path in `service/dxrt.service` before you copy it.
    4. Builds the `dx_engine` package. Use the same Python you will run it with: a mismatch can crash with `malloc(): corrupted top size` or similar messages, see [Troubleshooting](troubleshooting.md#crash-messages-after-building-dx_engine-yourself).

    Every build option, cross compiling and the CMake configuration: [Build from source](../runtime/build-from-source.md).

#### Windows

DX-RT runs on Windows 10 22H2 (build 19045) or later and Windows 11, x64 only. The NPU can sit in a PCIe slot, an M.2 slot, or behind USB4 or Thunderbolt with PCIe tunneling (plain USB 3.x does not work). DX-COM does not run on Windows; compile on a Linux host.

1. Seat the NPU.
1. Download the DEEPX SDK installer for your NPU from the [S/W Download](https://developer.deepx.ai/sw-download/) page.
1. Run the installer. In the UAC prompt, check that the publisher is **DEEPX Co., Ltd.** The installer then checks for Windows and the .NET Desktop Runtime 10 x64.
1. Select the components. **Driver** and **Runtime** are required; **C/C++ SDK**, **Python SDK** and **Examples** are optional.
1. Open a new terminal and check the device:

    ```bat
    dxcli -s
    tasklist | findstr dxrtd
    python -c "import dx_engine"
    ```

Run the installer again to upgrade, repair, modify or uninstall. Windows errors: [Troubleshooting](troubleshooting.md#windows-errors).

??? note "Build DX-RT from source on Windows"

    You need Visual Studio 2022 (not 2019, not 2026) with **Desktop development with C++**. In the `dx_rt` repository, `build.bat install` builds and installs to `out\install\x64-Release`, and `build.bat setup` (as Administrator) adds it to `PATH` and registers `dxrtd` as a service. `build.bat unsetup` removes it again.

### Docker

Our prebuilt images are based on Ubuntu 24.04. In this section, **the Docker machine** is the machine that runs the containers, outside any container: the device for a runtime container.

Containers share the kernel of the Docker machine, so **the NPU driver must be installed on the Docker machine** before a runtime container can see the NPU.

1. On the Docker machine, install the NPU driver with any device route (for example `sudo apt install dxrt-driver-dkms`, or `./dx-runtime/install.sh --target=dx_rt_npu_linux_driver` in a clone), then `sudo reboot`.
1. Only one `dxrtd` may run on the whole machine (the Docker machine plus all containers). If DX-RT also runs on the Docker machine, stop its service before you start a runtime container that runs its own `dxrtd`:

    ```bash
    systemctl is-active --quiet dxrt.service && sudo systemctl stop dxrt.service
    ```

#### Prebuilt images

| Image | Tags | Platforms |
|---|---|---|
| `ghcr.io/deepx-ai/dx-runtime` | `rt`, `rt-app`, `rt-stream`, `rt-app-stream`, `latest`; pinned `v<ver>-rt`, `v<ver>-rt-app`, `v<ver>-rt-stream`, `v<ver>-rt-app-stream`, `v<ver>` | `linux/amd64`, `linux/arm64` |
| `ghcr.io/deepx-ai/dx-compiler` | `latest`; pinned `v<ver>` | `linux/amd64` only |
| `ghcr.io/deepx-ai/dx-modelzoo` | `latest`; pinned `v<mz-ver>` | `linux/amd64` only |

* Write `deepx-ai` in lowercase: GHCR rejects uppercase names.
* Tags with a version number never change, so use them in production and CI. `latest` and the bare variant tags move to each new release.
* The three images have independent version numbers.

| `dx-runtime` variant | Contains |
|---|---|
| `rt` | DX-RT only (`dxrtd`, CLI tools, `dx_engine`) |
| `rt-app` | `rt` plus DX-APP |
| `rt-stream` | `rt` plus DX-Stream |
| `rt-app-stream` | `rt` plus DX-APP and DX-Stream (same as `latest`) |

=== "Runtime image"

    Pull and start the runtime image with NPU access:

    ```bash
    docker pull ghcr.io/deepx-ai/dx-runtime:rt-app-stream
    docker run --rm -it \
        --privileged --ipc=host --pid=host --network=host \
        -v /dev:/dev \
        --entrypoint bash \
        ghcr.io/deepx-ai/dx-runtime:rt-app-stream
    ```

    * The image entrypoint is `dxrtd`. With `--entrypoint bash` you get a shell instead, and the container uses the `dxrtd` of the Docker machine (through `--ipc=host --pid=host --network=host`).
    * If no `dxrtd` runs on the Docker machine, start one by hand in the container with `dxrtd &`.
    * Without `--network=host`, apps fail with `IPC_CONNECT_FAILED`.
    * Inside the container, `dx_engine` lives in `/venv-dxnn`. An interactive shell activates it, a non interactive command must run `source /venv-dxnn/bin/activate` first.

=== "Compiler image"

    Pass your user and group ID so the container does not change the owner of your files:

    ```bash
    docker pull ghcr.io/deepx-ai/dx-compiler:latest
    docker run --rm -it \
        --privileged --network=host \
        --shm-size=1g \
        -e HOST_UID="$(id -u)" -e HOST_GID="$(id -g)" \
        -v "$PWD/workspace:/deepx/workspace" \
        ghcr.io/deepx-ai/dx-compiler:latest bash # (1)!
    ```

    1. `--shm-size=1g` avoids `Insufficient shared memory` on large models.

    On an arm64 device, compile your models on an x86_64 host: there is no arm64 compiler image.

=== "DX-ModelZoo image"

    It reuses the `dxrtd` of the Docker machine or of a runtime container:

    ```bash
    docker pull ghcr.io/deepx-ai/dx-modelzoo:latest
    docker run --rm -it \
        --privileged --ipc=host --pid=host --network=host \
        -v /dev:/dev \
        -v "$PWD/workspace:/deepx/workspace" \
        --entrypoint bash \
        ghcr.io/deepx-ai/dx-modelzoo:latest
    ```

Docker errors (`dxrtd` conflicts, `IPC_CONNECT_FAILED`, shared memory, X11): [Troubleshooting](troubleshooting.md#docker-errors).

#### Build images locally

In the full suite clone (`dx-all-suite`), build and start the images with our scripts:

```bash
./docker_build.sh --all --ubuntu_version=24.04 # (1)!
./docker_run.sh --all --ubuntu_version=24.04 # (2)!
docker exec -it dx-runtime-ubuntu-24.04 bash # (3)!
```

1. Builds `dx-compiler`, `dx-runtime` and `dx-modelzoo` on an Ubuntu 24.04 base.
2. Starts the containers. They are named `dx-compiler-<os>-<version>`, `dx-runtime-<os>-<version>` and `dx-modelzoo-<os>-<version>`, for example `dx-compiler-ubuntu-24.04`. `docker ps --format '{{.Names}}'` lists them.
3. Opens a shell in the runtime container. Stop them all with `./docker_down.sh --all`.

??? note "docker_build.sh options"

    | Option | Effect |
    |---|---|
    | `--all` | Build `dx-compiler`, `dx-runtime` and `dx-modelzoo` |
    | `--target=<image>` | Build one image: `dx-compiler`, `dx-runtime` or `dx-modelzoo` |
    | `--ubuntu_version=<version>` | Ubuntu base for all images: `20.04`, `22.04`, `24.04` or `26.04` |
    | `--debian_version=12` | Debian base (`dx-runtime`, `dx-modelzoo`) |
    | `--fedora_version=<version>`, `--rhel_version=<version>`, `--centos_version=<version>` | Red Hat family base for `dx-compiler` only: Fedora `42` to `45`, RHEL `9` or `10`, CentOS `stream9` or `stream10` |
    | `--variant=<variant>` | `dx-runtime` variant: `rt`, `rt-app`, `rt-stream` or `rt-app-stream` (default) |
    | `--driver_update` | Also install the NPU driver on the Docker machine |
    | `--nvidia_gpu`, `--cuda_version=<ver>` | CUDA base image for `dx-compiler` and `dx-modelzoo` (default CUDA 12.8.1, Ubuntu only) |
    | `--intel_gpu_hw_acc` | Intel VA-API media acceleration for `dx-runtime` (DX-Stream pipelines only, Ubuntu only) |
    | `--no-cache` | Build without the Docker cache |
    | `--skip-archive` | Reuse the source archives from the previous build |

    `docker_run.sh` and `docker_down.sh` take the same `--all`, `--target`, OS version, `--nvidia_gpu`, `--cuda_version` and `--intel_gpu_hw_acc` options. `--nvidia_gpu` and `--intel_gpu_hw_acc` cannot be combined, and `--variant` cannot be combined with `--nvidia_gpu`.

!!! note "GPU images"
    * `--nvidia_gpu` needs the NVIDIA driver and the NVIDIA Container Toolkit on the Docker machine. The default CUDA 12.8.1 image needs driver R570 or newer.
    * In GPU images, do not upgrade `onnxruntime-gpu` inside the container.
    * `--intel_gpu_hw_acc` needs `/dev/dri/renderD*` on the Docker machine.

### Verify

[Step 5](#step-5-verify-the-runtime) checks the device and [Step 3](#step-3-verify-the-compiler) checks the host. For a full check of the device, run the sanity check in the suite clone (`dx-all-suite` folder), on the device itself, not inside a container:

```bash
./dx-runtime/scripts/sanity_check.sh # (1)!
```

1. `--dx_driver` checks only the driver, `--dx_rt` only DX-RT.

| You have | Run |
|---|---|
| No clone (one line script or APT) | `/usr/share/libdxrt-bin/SanityCheckForDebian.sh` |
| Only the driver repository | `sudo ./sanity_check.sh` in `dx_rt_npu_linux_driver` |

Every version command, and which versions belong together: [Compatibility](compatibility.md#check-your-versions).

### Uninstall

The collapsed **Uninstall the runtime** and **Uninstall the compiler** blocks above cover the easy paths. The other cases:

| Installed with | Remove with |
|---|---|
| A clone (`dx-runtime` or `dx-compiler`), including DX-APP and DX-Stream | `./uninstall.sh` in that repository |
| The Windows installer | Run the installer again and choose uninstall |

## Next steps

* [Your first model](quickstart.md): compile YOLO26n and run it on the NPU.
* [Compatibility](compatibility.md): the version matrix, supported systems and how to check what you have.
* [Troubleshooting](troubleshooting.md): fixes for install and environment errors.
* [NPU driver and firmware](../runtime/driver-firmware.md): module parameters, firmware files, the `dxrtd` service and the Yocto layer.
