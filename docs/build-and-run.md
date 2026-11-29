# Build and run

## Requirements

- Windows 11, x64, and a Direct3D 12 GPU with Shader Model 6.6 and mesh shaders.
- Rust for `x86_64-pc-windows-msvc`, the MSVC C++ build tools, and CMake on your
  `PATH`. The build compiles Opus from source with CMake.
- The Windows SDK's x64 DXC files (`dxcompiler.dll` and `dxil.dll`) for shader
  translation.
- Your own copy of the title and the `xg_xs.dll` and `BCPack.dll` files from
  your own SDK installation.

## Build

From the repository root in PowerShell:

```powershell
cargo build --release --locked
```

Keep `blackbebe.exe` and `blackbebe_core.dll` together in `target/release`.

## Run

Point the launcher at your own files. Replace the example paths before running
these commands.

```powershell
$env:BLACKBEBE_DXC_DIR = 'C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64'
$env:Path = "$env:BLACKBEBE_DXC_DIR;$env:Path"
$env:BLACKBEBE_XG_DLL = 'C:\path\to\xg_xs.dll'
$env:BLACKBEBE_BCPACK_DLL = 'C:\path\to\BCPack.dll'
$env:BLACKBEBE_WINDOW = '1'
.\target\release\blackbebe.exe 'C:\path\to\title.exe'
```

The title window is hidden by default. `BLACKBEBE_WINDOW=1` shows it, and the
close button or **Alt+F4** ends the process. Gameplay is expected to show a
[black screen](troubleshooting.md#gameplay-is-black).

Use the x64 tools directory from your installed Windows SDK. The launcher needs
`dxcompiler.dll` on `PATH` to load the core DLL. The renderer reads
`BLACKBEBE_DXC_DIR` to find both DXC DLLs.

## Keyboard controls

Set `BLACKBEBE_PAD_KEYS=1` before launch to use the keyboard as a virtual Xbox
controller. Keep the title window focused. Set the variable to `0` to turn
keyboard input off.

| Keys | Controller input |
| --- | --- |
| Arrow keys | D-pad |
| W, A, S, D | Left stick |
| Enter or Space | A |
| Esc or Backspace | B |
| X, Y | X, Y |
| Q, E | Left and right shoulder buttons |
| Shift, Ctrl | Left and right triggers |
| Tab, Z | Menu and View |

For repeatable input, set `BLACKBEBE_PAD` to a schedule such as `A@2.5,B@5`.
The times are in seconds after the virtual controller starts.
