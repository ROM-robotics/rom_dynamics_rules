- repo_root/dependencies.yaml တည်ဆောက်ပြီး သက်ဆိုင်ရာ software, lib, modules များကို မှတ်တမ်းတင်ထားရမည်။
နမူနာ
```yaml
version: 1

app:
  name: rom_dynamics_multi_robots_gui
  cmake_target: rom_dynamics_multi_robots_gui
  cmake_project_version: "0.1"
  desktop_entry_version: "1.0"

build:
  cmake_minimum: "3.16"
  cxx_standard: "17"
  generator: Ninja
  build_type: Release
  cmake_observed_local: "3.22.1"
  compilers:
    linux_docker: "Ubuntu build-essential default (unpinned)"
    local_build_cache: "clang-14 / clang++-14"
    windows_ci: "MSVC 2019 / Visual Studio 16 2019"

qt:
  version: "6.8.3"
  lts_line: "6.8"
  ci_workflows_version: "6.8.2"
  aqtinstall: "3.3.0"
  archive_note: "aqtinstall.log references qt6_682 from a failed attempt; not an active dependency pin"
  modules:
    required:
      - Core
      - Gui
      - Widgets
      - Charts
      - Network
      - WebSockets
      - Multimedia
      - TextToSpeech
    aqt_install_modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    transitive:
      - OpenGL
      - OpenGLWidgets
      - DBus
  platforms:
    linux:
      arch: linux_gcc_64
    android:
      arch: android_arm64_v8a
      host_arch: linux_gcc_64
    windows:
      arch: win64_msvc2019_64
    ios:
      arch: ios
      host_arch: clang_64
  optional:
    qt6keychain:
      cmake_package: Qt6Keychain
      target: Qt6Keychain::Qt6Keychain
      fallback: QSettings

libraries:
  qtkeychain:
    version: "v0.14.0"
    optional: true
    use: "Store STT API keys in OS secure credential store"
    linux_build_packages:
      - libsecret-1-dev
      - extra-cmake-modules
    ci_linux_package: qtkeychain-qt6-dev (unpinned)
    android_bundled: false
    fallback: "QSettings plain-text fallback when Qt6Keychain is unavailable"

  whisper_cpp:
    version: "v1.7.6"
    ci_version: "unpinned (default branch clone)"
    binary: whisper-cli
    model: ggml-base.en.bin
    model_name: base.en
    bundled_paths:
      binary: whisper/bin/whisper-cli
      model: whisper/models/ggml-base.en.bin
    android_bundled: false

  openssl:
    version: null
    pinning: "Ubuntu distro runtime package (unpinned)"
    runtime_packages:
      ubuntu22: libssl3
      ubuntu24: libssl3t64
    minimum_tls: "1.2"
    usage: "Qt Network QSslSocket with QSsl::TlsV1_2OrLater"

  libsecret:
    version: null
    pinning: "Ubuntu distro package (unpinned)"
    build_package: libsecret-1-dev
    runtime: "GNOME Keyring / KWallet / Secret Service (D-Bus)"

  speech:
    version: null
    pinning: "Ubuntu distro packages (unpinned)"
    packages:
      - libspeechd-dev
      - speech-dispatcher
    usage: "Qt TextToSpeech backend"

  audio:
    version: null
    pinning: "Ubuntu distro packages (unpinned)"
    packages:
      ubuntu22:
        - libasound2
        - libpulse0
      ubuntu24:
        - libasound2t64
        - libpulse0
    usage: "Qt Multimedia audio input/output"

  linux_gui_runtime:
    version: null
    pinning: "Ubuntu distro packages (unpinned)"
    packages:
      - libgl1-mesa-dev
      - libegl1
      - libxkbcommon-x11-0
      - libxcb-cursor0
      - libxcb-icccm4
      - libxcb-image0
      - libxcb-keysyms1
      - libxcb-randr0
      - libxcb-render-util0
      - libxcb-shape0
      - libxcb-xinerama0
      - libxcb-xkb1
      - libxcb-xinput0
      - libxcb-sync1
      - libxcb-util1
      - libxcb-xfixes0
      - libxrandr2
      - libwayland-cursor0
      - libwayland-egl1
      - libdbus-1-3
      - libfontconfig1
      - libgtk-3-0 | libgtk-3-0t64
      - libcups2 | libcups2t64
      - libglib2.0-0 | libglib2.0-0t64

  qt_sql_runtime:
    version: null
    pinning: "Ubuntu distro packages (unpinned)"
    packages:
      - libpq5
      - libodbc2
      - libmysqlclient21

  legacy_unlinked:
    mpv:
      version: null
      header: "<mpv/client.h>"
      source_files:
        - src/ssl_server.h
        - src/ssl_server.cpp
      status: "not referenced by CMakeLists.txt; legacy/uncompiled"
    wifi_manager:
      version: null
      header: wifi_manager.h
      source_files:
        - src/ssl_server.h
        - src/ssl_server.cpp
      status: "missing source/header and not referenced by CMakeLists.txt"
    ffmpeg:
      version: null
      status: "removed from current code; docs/legacy flow only"

  fonts:
    embedded:
      - SF-Pro-Text-Black.otf
      - SF-Pro-Text-BlackItalic.otf
      - SF-Pro-Text-Light.otf
      - SF-Pro-Text-LightItalic.otf
      - SF-Pro-Text-Medium.otf
      - SF-Pro-Text-MediumItalic.otf
      - SF-Pro-Text-Regular.otf
      - SF-Pro-Text-Semibold.otf
      - SF-Pro-Text-SemiboldItalic.otf
    version: null

android:
  base_os: ubuntu-22.04
  jdk: "17"
  jdk_package: openjdk-17-jdk-headless
  ci_java_distribution: temurin-17
  gradle_plugin: "8.8.0"
  androidx_core: "1.16.0"
  sdk:
    cmdline_tools: "11076708"
    platform: "android-34"
    min_platform: "android-24"
    build_tools: "34.0.0"
    ndk: "26.1.10909125"
  abi: arm64-v8a
  stl: c++_static
  java_source_compatibility: "1.8"
  java_target_compatibility: "1.8"
  qt_for_android:
    version: "6.8.3"
    arch: android_arm64_v8a
    host_arch: linux_gcc_64
    modules:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
  qtkeychain_bundled: false
  whisper_cpp_bundled: false
  gradle_distribution: null # unpinned; downloaded by androiddeployqt --gradle

external_services:
  ros2:
    distro: Humble
    repo_branch: arc-humble-release
  rosbridge:
    package: rosbridge_server
    version: null
    endpoints:
      websocket: "ws://<robot-ip>:9090"
      ssl_tls_tcp: "port 8765 (TLS over TCP, QSslSocket)"
  gemini:
    model_in_code: gemini-2.5-flash
    model_in_docs_and_test: gemini-2.0-flash
    endpoint: "https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent"
  openai:
    endpoint: "https://api.openai.com/v1/audio/transcriptions"
    model: whisper-1
  rom_server_stt:
    default_endpoint: "http://localhost:8080/api/stt"
    content_type: audio/wav
  groot:
    version: "1.0.0"
    artifact: Groot-1.0.0-x86_64.AppImage
    optional: true
    launch_path: "~/data/app/Groot-1.0.0-x86_64.AppImage"
  python_test_script:
    interpreter: python3
    packages:
      - requests
    pinning: "requirements file / version pin not present"

packaging:
  linux:
    linuxdeployqt: continuous
    appimagetool: "extracted from linuxdeployqt (unpinned)"
    appimage_type2_runtime: "continuous (type2-runtime-x86_64)"
    appimage_runtime_artifact: docker/.dl/type2-runtime-x86_64
    host_requirement: libfuse2 (unpinned)
  windows:
    deploy_tool: windeployqt
    packager: cpack
    installer: "NSIS via jakejarvis/setup-nsis@v1"
  android:
    deploy_tool: androiddeployqt
    packager: gradle
  ipados:
    packager: xcode_archive_ipa
    tools:
      - Xcode (unpinned)
      - macOS runner (unpinned)

ci:
  runners:
    linux: ubuntu-22.04
    android: ubuntu-22.04
    windows: windows-latest
  qt_version: "6.8.2"
  actions:
    actions/checkout: v4
    jurplel/install-qt-action: v3
    jakejarvis/setup-nsis: v1
    actions/setup-java: v4
    android-actions/setup-android: v3
    actions/upload-artifact: v4
    softprops/action-gh-release: v1
  workflows:
    linux: .github/workflows/linux_release.yml
    windows: .github/workflows/window_release.yml
    android: .github/workflows/android_release.yml
  qt_modules:
    linux:
      - qtcharts
      - qtwebsockets
      - qtmultimedia
      - qtspeech
    windows:
      - qtcharts
      - qtwebsockets
    android:
      - qtcharts
      - qtwebsockets

distro_packages:
  ubuntu22:
    base_image: ubuntu:22.04
    pinning: "distro-default (unpinned)"
    apt:
      - ca-certificates
      - curl
      - wget
      - git
      - python3
      - python3-pip
      - build-essential
      - cmake
      - ninja-build
      - pkg-config
      - extra-cmake-modules
      - libsecret-1-dev
      - libgl1-mesa-dev
      - libegl1
      - libxkbcommon-x11-0
      - libxcb-cursor0
      - libxcb-icccm4
      - libxcb-image0
      - libxcb-keysyms1
      - libxcb-randr0
      - libxcb-render-util0
      - libxcb-shape0
      - libxcb-xinerama0
      - libxcb-xkb1
      - libxcb-xinput0
      - libxcb-sync1
      - libxcb-util1
      - libxcb-xfixes0
      - libdbus-1-3
      - libfontconfig1
      - libglib2.0-0
      - libssl3
      - libasound2
      - libpulse0
      - libspeechd-dev
      - speech-dispatcher
      - libxrandr2
      - libgtk-3-0
      - libcups2
      - libwayland-cursor0
      - libwayland-egl1
      - libpq5
      - libodbc2
      - libmysqlclient21
      - file

  ubuntu24:
    base_image: ubuntu:24.04
    pinning: "distro-default (unpinned)"
    apt:
      - ca-certificates
      - curl
      - wget
      - git
      - file
      - unzip
      - python3
      - python3-pip
      - build-essential
      - cmake
      - ninja-build
      - pkg-config
      - extra-cmake-modules
      - libsecret-1-dev
      - libgl1-mesa-dev
      - libegl1
      - libxkbcommon-x11-0
      - libxcb-cursor0
      - libxcb-icccm4
      - libxcb-image0
      - libxcb-keysyms1
      - libxcb-randr0
      - libxcb-render-util0
      - libxcb-shape0
      - libxcb-xinerama0
      - libxcb-xkb1
      - libxcb-xinput0
      - libxcb-sync1
      - libxcb-util1
      - libxcb-xfixes0
      - libdbus-1-3
      - libfontconfig1
      - libglib2.0-0t64
      - libssl3t64
      - libasound2t64
      - libpulse0
      - libspeechd-dev
      - speech-dispatcher
      - libxrandr2
      - libgtk-3-0t64
      - libcups2t64
      - libwayland-cursor0
      - libwayland-egl1
      - libpq5
      - libodbc2
      - libmysqlclient21

  android:
    base_image: ubuntu:22.04
    pinning: "distro-default (unpinned)"
    apt:
      - ca-certificates
      - curl
      - wget
      - git
      - unzip
      - python3
      - python3-pip
      - build-essential
      - cmake
      - ninja-build
      - pkg-config
      - openjdk-17-jdk-headless

known_discrepancies:
  - item: Qt version
    canonical: "6.8.3"
    values:
      docker_and_readme: "6.8.3"
      github_workflows: "6.8.2"
      aqtinstall_log_failed_attempt: "6.8.2"
  - item: CI Qt modules
    detail: "Linux workflow installs qtcharts qtwebsockets qtmultimedia qtspeech; Windows and Android workflows install only qtcharts qtwebsockets while CMake requires Multimedia and TextToSpeech"
  - item: whisper.cpp CI version
    detail: "Docker pins v1.7.6; Linux workflow clones the default branch without a pin"
  - item: QtKeychain CI version
    detail: "Docker builds v0.14.0 from source; Linux workflow uses unpinned apt qtkeychain-qt6-dev"
  - item: Gemini model
    detail: "mainwindow.cpp uses gemini-2.5-flash; docs and test_gemini_api.py use gemini-2.0-flash"
  - item: Android minimum platform
    detail: "SDK compile platform is android-34; CMake/docs use ANDROID_PLATFORM=android-24; build.gradle gets minSdkVersion from Qt variables"
  - item: legacy audio/wifi code
    detail: "mpv and wifi_manager are referenced by src/ssl_server.* but ssl_server.cpp is not in the CMake target; FFmpeg remains only in legacy docs"
```