# Troubleshooting and frame captures

## The launcher exits at startup

Run the launcher from PowerShell so you can read the error. If
`blackbebe_core.dll` failed to load, check that both build outputs are in the same
folder. The Windows error in the console can also point to a missing dependency
or a DLL built for a different architecture.

If both build outputs are present and Windows reports error 126, check that the
[x64 DXC directory is on PATH](build-and-run.md#run). If the window is hidden, launch with
`BLACKBEBE_WINDOW=1`.

## Gameplay is black

The final fullscreen pass writes black because the shader translator is missing
some built-in pixel shader inputs, including pixel position. Frame captures show
parts of the scene in intermediate buffers. Around 19,400 of 28,139 shader
pipelines translated in the published test run. Draws and compute jobs are
skipped when shaders fail to translate or resources fail to bind, so some
geometry and effects are missing.

That run managed single-digit to low double-digit frame rates.
The renderer can still lose the graphics device or hang.

## Frame notes and PIX

Frame notes record draws, compute dispatches and texture copies, including which
ones were skipped. They can include sampled pixel values from the textures used
by the frame.

| Variable | What it controls |
| --- | --- |
| `BLACKBEBE_FRAME_NOTES` | Frame note interval. The default is 1,800 frames, with extra notes around busy scenes. Use `0` to disable notes. |
| `BLACKBEBE_PROBE` | Use `0` to turn off pixel samples. |
| `BLACKBEBE_RUNS_DIR` | Output directory. Defaults to `%LOCALAPPDATA%\Blackbebe\runs`. |
| `BLACKBEBE_PIX` | Use `1` with PIX for Windows installed to write a `frame-*.wpix` capture after a scene starts. |

A PIX capture can briefly stall the title.
