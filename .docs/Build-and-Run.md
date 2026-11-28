# Build and run

## Run a release

Download the archive for your system from [GitHub Releases](https://github.com/AlpaarX/Opentone/releases).

- **macOS 14 or newer.** Choose Apple silicon (`arm64`) or Intel (`x86_64`). Extract the ZIP, move `Opentone.app` to Applications, and open it. The release is ad hoc signed and distributed without notarization, so macOS may require approval through **System Settings → Privacy & Security**.
- **Ubuntu 24.04 (x86-64).** Extract the tarball and run `./Opentone` from the extracted directory. Opentone uses X11 or XWayland and ALSA. If runtime libraries are missing, install them with:

  ```sh
  sudo apt install libasound2t64 libatomic1 libfontconfig1 libfreetype6 \
    libx11-6 libxext6 libxinerama1 libxrandr2 libxcursor1 libgl1
  ```

## Build from source

Install CMake 3.22+, Ninja, and a C++17 compiler. The first configure downloads dependencies.

- **macOS.** Install Xcode or its command-line tools (`xcode-select --install`).
- **Ubuntu 24.04.** Install the build dependencies:

  ```sh
  sudo apt install build-essential cmake git ninja-build libasound2-dev \
    libx11-dev libxext-dev libxinerama-dev libxrandr-dev libxcursor-dev \
    libfreetype6-dev libfontconfig1-dev libgl1-mesa-dev
  ```

```sh
cmake --preset release
cmake --build --preset release --target Opentone --parallel 2
```

On macOS, run `open build/release/Opentone_artefacts/Release/Opentone.app`.
On Linux, run `./build/release/Opentone_artefacts/Release/Opentone`.
The macOS build signs the app locally for microphone permission.

## Publish a release

Create and push a `v*` tag from the commit you want to release. The release
workflow builds Opentone on macOS and Ubuntu, packages the app and its
third-party notices, and publishes the archives on GitHub Releases.
