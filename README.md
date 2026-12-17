# Scorched Earth — Windows Edition

A native Windows x64 port of the Scorched Earth reimplementation. The project is written in C++17 and uses SDL2 for its desktop window, input, and audio.

## Windows 10 x64

### Ready-to-run build

Download the **Scorched-Earth-Windows-x64** artifact from the latest successful run of the **Windows x64 CI** workflow. Extract the ZIP and run `scorched-earth.exe`. Keep `SDL2.dll` and the `assets` directory beside the executable.

### Build from source

Requirements:
- Windows 10/11 x64
- Visual Studio 2022 (C++ desktop development workload)
- CMake 3.20 or newer
- Git
- vcpkg

The repository includes a vcpkg manifest for SDL2.

```powershell
git clone https://github.com/mikenilsonforeva-ux/Scorched-Earth-Windows.git
cd Scorched-Earth-Windows
$env:VCPKG_ROOT = "C:\\vcpkg"
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Run `build\\Release\\scorched-earth.exe` from the repository root so the game can locate `assets`, or place the `assets` directory next to the executable.

## Configuration and assets

- Game assets are stored in `assets/`.
- On Windows, settings are stored under `%APPDATA%\\Scorched Earth\\config.cfg`.
- Set `SCORCHED_ASSETS` to override the asset directory.

## Continuous integration

The **Windows x64 CI** workflow builds with MSVC on a Windows runner, runs the headless test suite, and packages the executable, SDL2 runtime DLL, and assets as a ZIP artifact.

The Linux implementation and its development branch remain in the separate [Scorched-Earth-linux](https://github.com/mikenilsonforeva-ux/Scorched-Earth-linux) repository.
