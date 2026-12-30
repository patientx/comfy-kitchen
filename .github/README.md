## Build this fork for your AMD RDNA2 (and select RDNA1) GPU (Windows)

This builds a comfy-kitchen wheel with the HIP backend on your own PC, for your own GPU, and installs it into your Python environment. All commands are for **cmd.exe** (not PowerShell). Run them in one window, in order.

*Only gfx1011 and gfx1012 are supported from the RDNA1 family.*

### 1. Find your GPU target

| GPU | Target |
|---|---|
| **RDNA1** | |
| Radeon Pro 5600M, Pro V520, BC-160 | `gfx1011` |
| RX 5300 / 5500 / 5500 XT, Pro W5500 (untested) | `gfx1012` |
| **RDNA2** | |
| RX 6800 / 6800 XT / 6900 XT / 6950 XT, PRO W6800 | `gfx1030` |
| RX 6700 / 6700 XT / 6750 XT | `gfx1031` |
| RX 6600 / 6600 XT / 6650 XT, PRO W6600 | `gfx1032` |
| Steam Deck (Van Gogh) | `gfx1033` |
| RX 6300 / 6400 / 6500 XT | `gfx1034` |
| Radeon 660M / 680M (integrated) | `gfx1035` |
| Radeon 610M and other RDNA2 basic iGPUs | `gfx1036` |

### 2. Install the tools

- **AMD graphics driver** (current Adrenalin)
- **Git**: https://git-scm.com/download/win
- **Visual Studio 2022 Build Tools**: https://aka.ms/vs/17/release/vs_BuildTools.exe  
  Select **Desktop development with C++** and keep the **MSVC v143** toolset and a **Windows SDK** checked. Newer MSVC toolsets are not yet reliable with ROCm.
- **Python 3.12, 3.13 or 3.14** (64-bit, not the free-threaded build): https://www.python.org/downloads/windows/ (not needed if you use a portable environment such as comfyui-rocm's)

You do not need the AMD HIP SDK. The ROCm compiler comes from the Python packages in step 4. CMake and Ninja are installed there too.

### 3. Clone this fork

```bat
cd /d D:\
git clone https://github.com/patientx/comfy-kitchen
cd comfy-kitchen
```

Any folder works. A short path without spaces is safest.

### 4. Point to a Python environment with ROCm

Pick **one** of these.

**A) You already have [comfyui-rocm](https://github.com/patientx-cfz/comfyui-rocm) (portable)**

Change the path to where yours is:

```bat
set "PY=D:\comfyui-rocm\python_env\python.exe"
set "SCRIPTS=D:\comfyui-rocm\python_env\Scripts"
```

**B) You already have your own venv with ROCm PyTorch**

```bat
set "PY=D:\path\to\venv\Scripts\python.exe"
set "SCRIPTS=D:\path\to\venv\Scripts"
```

**C) You have neither: create a venv**

Replace `gfx1030` with your target in both places. If you installed Python 3.13 or 3.14, change `-3.12` to match.

```bat
py -3.12 -m venv venv
set "PY=%CD%\venv\Scripts\python.exe"
set "SCRIPTS=%CD%\venv\Scripts"
"%PY%" -m pip install --upgrade pip
"%PY%" -m pip install "torch[device-gfx1030]" "torchvision[device-gfx1030]" torchaudio rocm-sdk-devel --pre --index-url https://stable.repo.amd.com/rocm/whl-next/
```

**Then, for A, B and C**, add the build tools and unpack the ROCm SDK:

```bat
set "PATH=%SCRIPTS%;%PATH%"
"%PY%" -m pip install rocm-sdk-devel --pre --index-url https://stable.repo.amd.com/rocm/whl-next/
"%PY%" -m pip install "nanobind>=2.0.0" "cmake>=3.26" ninja wheel setuptools
rocm-sdk init
```

If `rocm-sdk-devel` is already installed, pip just says so.

A portable Python made from the "embeddable" zip has no headers or libs and cannot build extensions. comfyui-rocm's `install.bat` already adds them.

### 5. Build for your GPU

Replace `gfx1030` with your target.

```bat
if exist build rmdir /s /q build
if exist dist rmdir /s /q dist
set "COMFY_KITCHEN_BUILD_HIP=1"
set "COMFY_HIP_ARCHS=gfx1030"
"%PY%" setup.py bdist_wheel --no-cuda
```

The wheel is written to `dist\`.

**Building for all supported RDNA1/RDNA2 GPUs** is also possible (useful if you want to share the wheel). It takes longer. Use this line instead:

```bat
set "COMFY_HIP_ARCHS=gfx1011;gfx1012;gfx1030;gfx1031;gfx1032;gfx1033;gfx1034;gfx1035;gfx1036"
```

### 6. Install and check

Close ComfyUI first.

```bat
for %f in (dist\comfy_kitchen-*.whl) do "%PY%" -m pip install --force-reinstall --no-deps "%f"
"%PY%" -I -c "import comfy_kitchen as ck; print('int8_linear' in ck.list_backends()['hip']['capabilities'])"
```

`True` means the HIP INT8 kernels are active. (In a `.bat` file, write `%%f` instead of `%f`.)

Updating ComfyUI or running `pip install -r requirements.txt` can replace your wheel with the official one. If that happens, run the first command of this step again.

To go back to the official build:

```bat
"%PY%" -m pip install --force-reinstall --no-deps comfy-kitchen
```

### Rebuilding with newer code

To get new commits from this fork:

```bat
git pull
```

If this fork is no longer updated, you can merge the official project into your local copy (merge conflicts are possible):

```bat
git remote add upstream https://github.com/Comfy-Org/comfy-kitchen
git fetch upstream
git merge upstream/main
```

`git remote add` is only needed the first time. Then open a new cmd window and repeat step 4 (the `set` lines for your environment and `PATH`), then steps 5 and 6.

### Common problems

| Problem | Fix |
|---|---|
| `no ROCm compiler was found` | `rocm-sdk init` has not run, or `%PY%` points to the wrong environment. |
| Wrong ROCm version gets used | An old SDK variable is set. Run `set "ROCM_HOME="` and `set "ROCM_PATH="`, then rebuild. |
| `CMake must be installed` | The `set "PATH=%SCRIPTS%;%PATH%"` line was skipped. |
| Compiler or linker errors about Windows headers or libs | Check the Build Tools workload, MSVC v143 and the Windows SDK. |
| Check prints `False` or fails with `KeyError: 'hip'` | The official wheel is still installed, or the build did not include HIP. Repeat steps 5 and 6. |
