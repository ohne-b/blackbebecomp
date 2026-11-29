# Troubleshooting and frame captures

## The launcher exits at startup

Run the launcher from PowerShell so you can read the error. If
`blackbebe_core.dll` failed to load, check that both build outputs are in the same
folder. The Windows error in the console can also point to a missing dependency
or a DLL built for a different architecture.

If both build outputs are present and Windows reports error 126, check that the
[x64 DXC directory is on PATH](build-and-run.md#run). If the window is hidden, launch with
`BLACKBEBE_WINDOW=1`.

## The 3D picture is broken

The frame is cut along the diagonal because a rectangle pass draws a single
triangle. Brightness is wrong, and much of the geometry and shading is missing.

In the third snapshot, 20,050 of 28,139 shader pipelines translated. The renderer
skips draws and compute jobs when a shader fails to translate or a resource
fails to bind. A translated pipeline still needs verification.

The scene ran at 3 to 14 FPS. Uploading the title's buffers to the GPU is the
main bottleneck. The renderer can also lose the graphics device or hang.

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

Press **F9** to take another capture while PIX is active. A capture can stall
the title.
