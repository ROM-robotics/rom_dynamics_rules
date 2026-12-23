- target အမျိုးမျိုးဖန်တီးလိုပါက repo_root/build-matrix.yaml ဖြင့် ရေးသားရမည်။ အောက်ပါနမူနာကို ကြည့်နိုင်သည်။
```yaml
version: 1
app:
  name: rom_dynamics_multi_robots_gui
  cmake_target: rom_dynamics_multi_robots_gui
  dependencies_file: dependencies_versions.yml
  cmake_minimum: "3.16"
  cxx_standard: "17"

defaults:
  qt_version: "6.8.3"
  aqt_version: "3.3.0"
  qt_modules:
    - qtcharts
    - qtwebsockets
    - qtmultimedia
    - qtspeech
  qtkeychain: "v0.14.0"
  whisper_cpp: "v1.7.6"
  whisper_model: "ggml-base.en.bin"
  generator: Ninja
  build_type: Release

targets:
  - id: ubuntu22-appimage
    os: ubuntu-22.04
    arch: x86_64
    qt_version: "6.8.3"
    qt_arch: linux_gcc_64
    qt_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    aqt_version: "3.3.0"
    toolchain: gcc
    generator: Ninja
    build_type: Release
    qtkeychain: "v0.14.0"
    whisper_cpp: "v1.7.6"
    whisper_model: "ggml-base.en.bin"
    linuxdeployqt: continuous
    appimage_runtime: "type2-runtime-x86_64 (continuous)"
    packager: appimage
    script: scripts/package_linux.sh
    ci_workflow: .github/workflows/linux_release.yml
    ci_qt_version: "6.8.2"

  - id: ubuntu26-appimage
    os: ubuntu-26.04
    arch: x86_64
    qt_version: "6.11.1"
    qt_arch: linux_gcc_64
    qt_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    aqt_version: "3.3.0"
    toolchain: gcc
    generator: Ninja
    build_type: Release
    qtkeychain: "v0.14.0"
    whisper_cpp: "v1.7.6"
    whisper_model: "ggml-base.en.bin"
    linuxdeployqt: continuous
    appimage_runtime: "type2-runtime-x86_64 (continuous)"
    packager: appimage
    script: scripts/package_linux.sh

  - id: win11-exe
    os: windows-2025
    arch: x86_64
    qt_version: "6.8.3"
    qt_arch: win64_msvc2019_64
    qt_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    toolchain: msvc # or mingw
    msvc_toolset: "2019"
    generator: Ninja
    build_type: Release
    qtkeychain: optional
    whisper_cpp: "v1.7.6"
    whisper_model: "ggml-base.en.bin"
    deploy_tool: windeployqt
    packager: windeployqt_zip
    installer: "CPack + NSIS"
    script: scripts/package_windows.ps1
    ci_workflow: .github/workflows/window_release.yml
    ci_qt_version: "6.8.2"

  - id: android-apk
    os: ubuntu-22.04
    arch: arm64-v8a
    qt_version: "6.8.3"
    qt_arch: android_arm64_v8a
    host_qt_arch: linux_gcc_64
    qt_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    aqt_version: "3.3.0"
    toolchain: gcc
    generator: Ninja
    build_type: Release
    jdk: "17"
    android_cmdline_tools: "11076708"
    android_sdk_platform: "android-34"
    android_min_platform: "android-24"
    android_build_tools: "34.0.0"
    android_ndk: "26.1.10909125"
    gradle_plugin: "8.8.0"
    androidx_core: "1.16.0"
    qtkeychain: null
    whisper_cpp: null
    packager: androiddeployqt_gradle
    ci_workflow: .github/workflows/android_release.yml
    ci_qt_version: "6.8.2"

  - id: ipados-ipa
    os: macos-15
    arch: arm64
    sdk: iphoneos
    deployment_target: "17.0"
    device_family: "2" # iPad
    qt_version: "6.8.3"
    qt_arch: ios
    host_qt_version: "6.8.3"
    host_qt_arch: clang_64
    qt_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    toolchain: xcode
    xcode_version: null # unpinned
    build_type: Release
    qtkeychain: optional
    whisper_cpp: optional
    packager: xcode_archive_ipa
    script: scripts/package_ipados.sh
```

- ကုန်ကျစရိတ် သက်သာစေရန် သာမာန်အားဖြင့် github workflow ကို အသုံးမပြုရပါ။