<!-- Single source of truth for the runtime install.
     Included in docs/get-started/install.md and docs/runtime/index.md.
     Edit only here. No "#" page title: only "##" and lower headings.
     Links start with ../get-started/ or ../runtime/, which resolve from every include site. -->

## Install the runtime

The five steps below are the easy path. APT, the suite clone, Docker, Windows and source builds are at the end of this section.

??? info "Supported systems"

    * **OS**: Ubuntu 20.04 to 26.04, Debian 12 and 13
    * **Architecture**: x86_64 and aarch64
    * **Hardware**: a DX-M1, DX-M1M or DX-H1 Quattro in a PCIe or M.2 slot

### Step 1. Check that the NPU is seen

```bash
lspci -d 1ff4: # (1)!
```

1. `1ff4` is the DEEPX PCI vendor ID, so this lists every DEEPX NPU on the PCIe bus. If it prints nothing, the card is not detected: check the slot and the BIOS settings before you install anything.

### Step 2. Install the driver, DX-RT and firmware

```bash
curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-runtime/main/oneline-install.sh | sh # (1)!
```

1. Downloads and runs our install script. It needs `curl`, `dpkg` and `sudo`.

| The script | |
|---|---|
| Installs | The NPU driver (`dxrt-driver-dkms`) and DX-RT (`libdxrt-bin`: the library, `dxcli`, `dxrun`, `dxparse`, `dxtop`, `dxbenchmark` and the `dxrtd` service). It flashes the firmware of every DX-M1, DX-M1M and DX-H1 Quattro it finds. |
| Does not install | DX-APP, DX-Stream or the Python package |
| Detects no NPU | It skips the firmware step: run the same command again after the restart |

??? note "Install the exact DEEPX SDK 2.5.0 versions"

    By default the script installs the newest build of each component from its `main` branch, and the downloads are not checksum verified. To install the exact DEEPX SDK 2.5.0 set, pin all three versions:

    ```bash
    curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-runtime/main/oneline-install.sh | DX_RT_VERSION=3.5.0 DX_DRIVER_VERSION=2.7.0 DX_FW_VERSION=2.7.6 sh # (1)!
    ```

    1. The three variables go in front of `sh`, so the script sees them.

    | Variable | Pins | DEEPX SDK 2.5.0 |
    |---|---|---|
    | `DX_RT_VERSION` | DX-RT (`libdxrt-bin`) | `3.5.0` |
    | `DX_DRIVER_VERSION` | NPU driver (`dxrt-driver-dkms`) | `2.7.0` |
    | `DX_FW_VERSION` | Firmware for DX-M1, DX-M1M and DX-H1 Quattro (one firmware set) | `2.7.6` |

    The versions of every release are in the [version matrix](../get-started/compatibility.md#version-matrix).

### Step 3. Install the Python package

The script does not install `dx_engine`, the Python package of DX-RT. `libdxrt-bin` ships one wheel per Python version (3.8 to 3.14) in `/usr/share/libdxrt-bin/python`. Install the one that matches your Python into a virtual environment:

```bash
sudo apt install python3-venv # (1)!
python3 -m venv ~/dx-venv # (2)!
source ~/dx-venv/bin/activate # (3)!
PYTAG=cp$(python -c 'import sys; print(f"{sys.version_info[0]}{sys.version_info[1]}")') # (4)!
pip install /usr/share/libdxrt-bin/python/dx_engine-*-${PYTAG}-${PYTAG}-*.whl # (5)!
```

1. Installs the `venv` module if your system does not have it.
2. Creates an isolated Python environment at `~/dx-venv`. Any path works.
3. Activates it. Run this line again in every new terminal before you use `dx_engine`.
4. Builds the CPython tag of your interpreter, for example `cp312` for Python 3.12, so that the next line picks the matching wheel. `ls /usr/share/libdxrt-bin/python` lists all the wheels.
5. Installs the `dx_engine` wheel that matches your Python version.

C++ only? Skip this step: `libdxrt-bin` already installed the library, the headers and the CMake package under `/usr/local`.

!!! warning "Do not use `pip install dx-engine`"
    The only `dx-engine` release on PyPI (3.4.0) is yanked and does not match DX-RT 3.5.0. `import dx_engine` raises `RuntimeError` when the Python package and `libdxrt.so` have different major.minor versions. Always install the wheel that comes with your `libdxrt-bin`, and install it again after every DX-RT upgrade.

### Step 4. Restart

Restart once, at the end of the install. The script flashed the firmware, so do a cold boot:

1. Shut the machine down.
1. Remove power for 10 to 30 seconds.
1. Power it on.

A plain `sudo reboot` may not reset the NPU. One cold boot covers the firmware and the driver: you never need a cold boot followed by a reboot.

??? note "Only the driver or DX-RT changed, or a remote machine"

    ```bash
    sudo reboot # (1)!
    ```

    1. Loads the new NPU driver. It is enough when the firmware did not change. On a remote machine where you cannot remove power, use it after a firmware update too: in most cases it is enough.

### Step 5. Verify the runtime

```bash
dxcli -s # (1)!
```

1. Prints each NPU, the driver versions and the firmware version. You must see `Device 0`, real version numbers and no error such as `Other instance of dxrtd is running`.

```text
DXRT v3.5.0
=======================================================
 * Device 0: M1, Accelerator type
---------------------   Version   ---------------------
 * RT Driver version   : v2.7.0
 * PCIe Driver version : v2.7.0
-------------------------------------------------------
 * FW version          : v2.7.6
-------------------------------------------------------
```

Then check the Python package:

```bash
source ~/dx-venv/bin/activate # (1)!
python3 -c "import dx_engine; print(dx_engine.__version__)" # (2)!
```

1. Activates the environment from Step 3 again.
2. Prints the version of the Python package. It must have the same major.minor as the `DXRT` line above.

If a command fails, see [Troubleshooting](../get-started/troubleshooting.md#device-and-driver-errors).

??? note "Other ways to install the runtime"

    === "APT repository"

        The NPU driver and DX-RT are Debian packages for Ubuntu and Debian on `amd64` and `arm64`. Use this route when you want upgrades through `apt`.

        ```bash
        wget -O deepx-archive-keyring.asc https://apt.releases.deepx.ai/gpg # (1)!
        gpg --show-keys deepx-archive-keyring.asc # (2)!
        ```

        1. Downloads our signing key.
        2. Shows the fingerprint of the key. Compare it with the block below before you continue.

        The output must contain exactly this fingerprint:

        ```text
        pub   rsa4096 2026-08-11 [SCEA]
              3A20CC853C64AE328D0F58CFD816AAC6689DBDEA
        ```

        !!! warning "Stop if the fingerprint differs"
            If the fingerprint is not `3A20CC853C64AE328D0F58CFD816AAC6689DBDEA`, do not install the key. Delete `deepx-archive-keyring.asc` and report it in the [DEEPX Developer Community](https://community.deepx.ai/).

        ```bash
        sudo gpg --dearmor -o /usr/share/keyrings/deepx-archive-keyring.gpg deepx-archive-keyring.asc # (1)!
        rm deepx-archive-keyring.asc # (2)!
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/deepx-archive-keyring.gpg] https://apt.releases.deepx.ai $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") main" | sudo tee /etc/apt/sources.list.d/deepx.list # (3)!
        sudo apt update # (4)!
        sudo apt install dxrt-driver-dkms libdxrt-bin # (5)!
        ```

        1. Converts the key to binary and puts it in the system keyring.
        2. Removes the downloaded key file; it is now in the keyring.
        3. Adds our repository for your release (`UBUNTU_CODENAME` or `VERSION_CODENAME` from `/etc/os-release`) and your architecture.
        4. Refreshes the package list with the new repository.
        5. Installs the driver and the runtime.

        | Package | Contents |
        |---|---|
        | `dxrt-driver-dkms` | NPU kernel driver. DKMS builds it for your running kernel and rebuilds it on every kernel update. Pulls in `dkms` and `build-essential`. |
        | `libdxrt-bin` | Prebuilt DX-RT library (`/usr/local/lib/libdxrt.so`), headers (`/usr/local/include/dxrt`), CMake package (`/usr/local/lib/cmake/dxrt`), the tools `dxcli`, `dxrun`, `dxparse`, `dxtop`, `dxbenchmark`, and the `dxrt` service (`dxrtd`), which it enables and starts. |

        The APT repository does not ship firmware: flash it as described in [Update the firmware](../get-started/install.md#update-the-firmware). Then continue with Step 3, Step 4 and Step 5 above. Later releases arrive with `sudo apt update && sudo apt upgrade`; after an upgrade, install the matching `dx_engine` wheel again.

    === "Suite clone"

        The `dx-all-suite` repository installs the whole runtime stack (NPU driver, DX-RT, firmware, DX-APP and DX-Stream) at versions tested together, and replaces Step 2 and Step 3. Commands and options: [Full suite clone](../get-started/install.md#full-suite-clone).

    === "Docker"

        A runtime container needs the NPU driver on the device itself, outside the container. Images, commands and the `dxrtd` rule: [Docker](../get-started/install.md#docker).

    === "Windows"

        DX-RT runs on Windows 10 22H2 (build 19045) or later and Windows 11, x64 only, from the DEEPX SDK installer. DX-COM does not run on Windows: compile on a Linux host. Steps: [Windows](../get-started/install.md#windows).

    === "From source"

        For custom kernels, cross compiling and development, build the driver and DX-RT yourself: [From source](../get-started/install.md#from-source). Every build option is in [Build from source](../runtime/build-from-source.md).

??? note "Uninstall the runtime"

    ```bash
    curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-runtime/main/oneline-uninstall.sh | sh # (1)!
    ```

    1. Removes DX-RT and the NPU driver. Works for every Linux route. With `apt`: `sudo apt purge libdxrt-bin dxrt-driver-dkms`.

    The `dx_engine` wheel and the firmware on the NPU stay in place. Remove the wheel with `pip uninstall dx-engine` in its environment; uninstalling never reverts firmware. Clone installs and Windows: [Uninstall](../get-started/install.md#uninstall).
