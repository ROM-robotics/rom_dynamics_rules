# AGENTS.md

## Project Overview
- **Name:** `example_app`
- **Primary Languages:** C++20, CMake, Python 3
- **Scope:** Core library + CLI/GUI client

## Python Dependencies & Stack
- **Python Version:** 3.10+ (match target Ubuntu/venv environment)
- **Environment Policy:** Always use the project virtualenv (`.venv`); do not run `pip install` into global/system Python.

### Approved Modules & Frameworks
- **Core / Data:** `dataclasses`, `pydantic`, `numpy`
- **CLI:** `argparse` or `typer`
- **GUI (Desktop):** `PyQt6` (only inside `apps/gui/`, never imported by `src/core/`)
- **Async / Networking:** `asyncio`, `httpx`
- **Testing:** `pytest`

### Disallowed / Avoid
- Do not introduce heavy web frameworks (e.g., `django`, `fastapi`) for small local CLI tools.
- Do not add unpinned packages without noting why they are required.
- Do not import GUI/ROS/hardware-specific packages inside core library modules.

## OS & Environment Matrix
- **Development OS:** Ubuntu 26.04 LTS (`x86_64`, Wayland / VS Code / CLI)
- **Build OS:** Ubuntu 26.04 LTS (`x86_64`) — native build & cross-compile host
- **Target OS (Primary):** Ubuntu 26.04 / 24.04 LTS (`x86_64`, `.deb` / AppImage)
- **Target OS (Secondary / Embedded):** Embedded Linux (`aarch64`, Yocto/SDK sysroot)
- **Target OS (Optional Desktop):** Windows 11 (`x86_64`, MinGW/MSVC only when explicitly requested)

## Toolchain & Build Rules
- Use **CMake** (`CMakeLists.txt`) as the single source of truth; do not introduce `qmake` (`.pro`) or parallel build scripts unless asked.
- Respect toolchain/sysroot variables (`CMAKE_TOOLCHAIN_FILE`, `PKG_CONFIG_PATH`, `SYSROOT`) instead of hardcoding `/usr/local` paths.
- Keep C/C++ ABI and `glibc` compatibility in mind for target artifacts.

## Coding & Architecture Guardrails
- Separate OS-specific code behind thin platform adapters (`src/platform/linux`, `src/platform/win`, `src/platform/embedded`).
- Do not change existing C entrypoints (`main.c`) or public headers without explicit approval.
- Keep dependencies minimal and offline-friendly; avoid adding heavy runtime frameworks for small utilities.

## Verification Commands
Run checks matching the requested target before finishing:
- **Host build & tests:**
  ```bash
  cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
  cmake --build build -j
  ctest --test-dir build --output-on-failure

## AI Compute & Device Policy (CPU + GPU)
- **Supported Backends:** CPU (`cpu`) and GPU (`cuda` when available; opt-in `onnxruntime` / `tensorrt` only when requested).
- **Device Selection:** Always resolve device via a single config/flag (`--device auto|cpu|cuda` or env `DEVICE=auto`), never hardcode `.cuda()` or `device="cuda"`.
- **Layer Separation:**
  - `src/core/` (preprocessing, postprocessing, schemas, CPU-safe math): no hard GPU/driver imports.
  - `src/runtime/` (inference adapters): wrap backend selection with explicit CPU fallback and clear logging.
  - `src/training/` (optional/dev): isolated from runtime/edge packaging.
- **Dependencies & Extras:** Keep CPU-only inference dependencies separate from GPU/training extras in `pyproject.toml` (`[project.optional-dependencies]`).
- **Precision & Memory:** Support explicit dtype/batch controls (`fp32`, `fp16`/`bf16` only on capable GPUs, `int8`/quantized CPU paths where applicable) and handle OOM gracefully.

---

### ထည့်ရေးတဲ့အခါ သတိပြုသင့်တဲ့ အချက် (၃) ခု

1. **Host vs. Target ကို ခွဲရေးပါ:** Agent တော်တော်များများက `uname -m` နဲ့ `lsb_release` ကိုပဲ ကြည့်ပြီး target ပါ အတူတူပဲလို့ ယူဆတတ်ပါတယ်။
2. **Forbidden list ထည့်ပါ:** ဥပမာ *“Windows-only API မသုံးရ”*၊ *“root privilege လိုတဲ့ post-install script မထည့်ရ”* ဆိုတာမျိုးကို explicit ထည့်ထားရင် diff ပိုသန့်ပါတယ်။
3. **Verification honesty:** Build tool မရှိတဲ့ OS target အတွက် “compile tested” လို့ မရေးဘဲ “syntax/logic review only” လို့ ပြန်အစီရင်ခံစေဖို့ rule ထည့်ထားပါ။

## Custom Rules
- rom_dynamics_rules/.rom_dynamics_rules/rules ထဲက  markdown rules များကို လိုက်နာပါ။
