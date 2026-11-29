# Source layout

BBL is the Windows launcher. It loads `blackbebe_core.dll` beside the executable.
BBC maps the title executable, resolves its imports and calls its entry point.
The graphics layer forwards work to Direct3D 12 on the PC. Console shader code
goes through the shader translator to HLSL and is compiled by DXC.

| Path | Role |
| --- | --- |
| [`apps/blackbebe`](../apps/blackbebe) | Launcher, runtime library and host integration |
| [`crates/bb-pe`](../crates/bb-pe) | Parses the title's PE executable |
| [`crates/bb-loader`](../crates/bb-loader) | Maps executable images and resolves imports |
| [`crates/bb-xmem`](../crates/bb-xmem) | Console memory APIs on Windows |
| [`crates/bb-d3d12`](../crates/bb-d3d12) | Console graphics calls, Direct3D 12 rendering and frame diagnostics |
| [`crates/bb-shader`](../crates/bb-shader) | RDNA 2 shader decoding and HLSL translation |
| [`crates/bb-dstorage`](../crates/bb-dstorage) | Console storage interfaces |
| [`crates/bb-acp`](../crates/bb-acp) | Console audio interfaces |

Some comments were removed from the public snapshot because they referred to
licensed material.

See [launcher startup tests](../apps/blackbebe/host/tests/README.md) for the
standalone checks of launcher errors and DLL loading.
