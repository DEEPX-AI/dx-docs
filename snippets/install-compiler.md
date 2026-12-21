<!-- Single source of truth for the compiler install.
     Included in docs/get-started/install.md and docs/compiler/index.md.
     Edit only here. No "#" page title: only "##" and lower headings.
     Links start with ../get-started/, which resolves from every include site. -->

## Install the compiler

The three steps below are the easy path. The one line script, the repository script, Docker and local wheels are at the end of this section.

??? info "Supported hosts"

    * **OS**: Linux only, no Windows. Ubuntu 20.04 to 26.04, Debian 11 or later, Fedora 42 to 45, RHEL 9 and 10, CentOS Stream 9 and 10, with glibc 2.31 or later
    * **Architecture**: x86_64 only, no aarch64
    * **Python**: 3.8 to 3.14
    * **NPU**: not needed

### Step 1. Install the system libraries

DX-COM bundles OpenCV, which needs the OpenGL and GLib libraries of the system.

=== "Ubuntu and Debian"

    ```bash
    sudo apt-get update
    sudo apt-get install -y --no-install-recommends libgl1 libglib2.0-0 make python3-venv # (1)!
    ```

    1. `libgl1` and `libglib2.0-0` are needed by the OpenCV inside DX-COM, `make` by some build steps and `python3-venv` by Step 2. Older guides install `libgl1-mesa-glx`: see [Troubleshooting](../get-started/troubleshooting.md#package-libgl1-mesa-glx-has-no-installation-candidate).

=== "Fedora"

    ```bash
    sudo dnf install -y mesa-libGL glib2 make # (1)!
    ```

    1. `mesa-libGL` and `glib2` are needed by the OpenCV inside DX-COM, `make` by some build steps.

=== "RHEL and CentOS Stream"

    ```bash
    sudo dnf install -y dnf-plugins-core
    sudo dnf config-manager --set-enabled crb # (1)!
    sudo dnf install -y mesa-libGL glib2 make
    ```

    1. On RHEL 9 and 10 and CentOS Stream 9 and 10, `mesa-libGL` lives in the CodeReady Builder (CRB) repository. Enable it first.

### Step 2. Install DX-COM

```bash
python3 -m venv ~/dx-com-venv # (1)!
source ~/dx-com-venv/bin/activate # (2)!
pip install dx-com # (3)!
```

1. Creates an isolated Python environment at `~/dx-com-venv`. Any path works. DX-COM pulls in `torch`, `onnxruntime` and OpenCV, so its own environment keeps your system Python clean and is easy to remove later.
2. Activates it. Run this line again in every new terminal before you use `dxcom`.
3. Installs DX-COM from PyPI. The first install downloads several GB. `pip install dx-com==2.5.0` pins this release. With [uv](https://docs.astral.sh/uv/) the install is faster: `uv pip install dx-com`.

### Step 3. Verify the compiler

```bash
dxcom -v # (1)!
python3 -c "import dx_com; print(dx_com.__version__)" # (2)!
```

1. Prints the version of the `dxcom` command line tool.
2. Checks that the `dx_com` Python module imports and prints its version. An `ImportError` about `libGL.so.1` means Step 1 is missing.

If a command fails, see [Troubleshooting](../get-started/troubleshooting.md#install-errors).

??? note "Other ways to install the compiler"

    | You want | Route |
    |---|---|
    | `dxcom` on your `PATH` without a clone, on Debian or Ubuntu | One line script |
    | The sample models and calibration data as well | Install script in the repository |
    | An isolated setup or CI | Docker |
    | A wheel file instead of PyPI | Local wheel |

    === "One line script"

        Creates a virtual environment, installs `dx-com` from PyPI into it and links the `dxcom` launcher into your `PATH`. Debian and Ubuntu only: it installs `libgl1-mesa-dev` and `libglib2.0-0` with `apt`, so it needs root or `sudo`.

        ```bash
        curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-compiler/main/oneline-install.sh | sh # (1)!
        dxcom --help
        ```

        1. The environment lands in `~/deepx/venv-dx-compiler` and the launcher in `~/.local/bin`. No repository clone. It does not download the sample models; clone the repository for those.

        | Variable | Meaning | Default |
        |---|---|---|
        | `DX_VERSION` | `dx-com` release to install | Newest on PyPI |
        | `DX_INSTALL_DIR` | Install root; the environment is `$DX_INSTALL_DIR/venv-dx-compiler` | `~/deepx` |
        | `DX_BIN_DIR` | Where the `dxcom` launcher is linked | `~/.local/bin` |
        | `DX_NO_UV` | Set to `1` to install with pip instead of uv | unset |
        | `UV_PIN` | uv release to bootstrap | pinned in the script |

        System wide install on a shared machine:

        ```bash
        curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-compiler/main/oneline-install.sh | sudo DX_INSTALL_DIR=/opt/deepx DX_BIN_DIR=/usr/local/bin sh
        ```

    === "Install script in the repository"

        Use this route when you want the sample models and calibration data, or when you work in the full suite clone (the folder is `dx-all-suite/dx-compiler`).

        ```bash
        git clone https://github.com/DEEPX-AI/dx-compiler.git
        cd dx-compiler
        ./install.sh # (1)!
        source ./venv-dx-compiler/bin/activate # (2)!
        dxcom -v
        ```

        1. Installs the system packages, creates `venv-dx-compiler` and installs DX-COM 2.5.0 (the version in `compiler.properties`). It uses uv when uv is installed and pip otherwise. Without `--python_version` it uses the OS default `python3`.
        2. Activates the environment the script created.

        | Option | Effect |
        |---|---|
        | `--target=<module>` | Module to install: `dx_com` or `all` (default `all`) |
        | `--python_version=<version>` | Python version to use, for example `3.12` |
        | `--venv_path=<path>` | Environment path (default `venv-dx-compiler` in the repository) |
        | `--venv_symlink_target_path=<dir>` | Create the environment there and link to it |
        | `--system-site-packages` | Create the environment with access to system packages |
        | `-f`, `--venv-force-remove` | Remove and recreate the environment (default on) |
        | `-r`, `--venv-reuse` | Reuse an existing valid environment |
        | `--uv=true`, `--uv=false` | `true` installs uv if missing and uses it; `false` forces pip |
        | `--force=true`, `--force=false` | Reinstall even if already installed (default `true`) |
        | `--archive_mode=y` | Download wheels for offline use with pip (default `n`) |
        | `--docker_volume_path=<path>` | Docker volume path (container builds only) |
        | `--verbose` | Verbose logging |

        DX-TRON is no longer part of the SDK: `--target=dx_tron` fails with a migration message. To inspect a compiled model, run `dxcom` with `--export_html` and open the generated `<model>_summary.html`.

    === "Docker"

        The compiler image runs on `linux/amd64` only and needs no NPU. Command and image tags: [Docker](../get-started/install.md#docker).

    === "Local wheel"

        Download the wheel for your Python version from the [S/W Download](https://developer.deepx.ai/sw-download/) page and install it into your environment:

        ```bash
        pip install dx_com-<VERSION>-cp312-cp312-manylinux_2_31_x86_64.whl # (1)!
        ```

        1. Replace `cp312` with your Python tag, for example `cp310` for Python 3.10. The wheels are tagged `manylinux_2_31_x86_64` and need glibc 2.31 or later (`ldd --version`).

    !!! note "Older DX-COM versions"
        `dx-com` 2.4.0 and 2.3.0 were removed from PyPI and cannot be installed with pip. Use 2.4.1 or later, or get the wheel from the [S/W Download](https://developer.deepx.ai/sw-download/) page.

??? note "Uninstall the compiler"

    Installed with pip (Step 2):

    ```bash
    pip uninstall dx-com # (1)!
    ```

    1. Or delete the whole environment: `rm -rf ~/dx-com-venv`.

    Installed with the one line script:

    ```bash
    curl -fsSL https://raw.githubusercontent.com/DEEPX-AI/dx-compiler/main/oneline-uninstall.sh | sh # (1)!
    ```

    1. Removes the environment and the `dxcom` launcher. Pass the same `DX_INSTALL_DIR` and `DX_BIN_DIR` you installed with, for example `sudo DX_INSTALL_DIR=/opt/deepx DX_BIN_DIR=/usr/local/bin sh` for the system wide install.

    Installed with the repository script: run `./uninstall.sh` in the `dx-compiler` repository.
