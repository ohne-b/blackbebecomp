<h1 align="center">blackbebecomp</h1>

<p align="center">An Xbox Series X translation layer for Windows, written in Rust.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-7C68D3?style=flat-square" alt="License: GPL-3.0-only"></a>
  <a href="#status"><img src="https://img.shields.io/badge/status-WIP-C17A32?style=flat-square" alt="Status: work in progress"></a>
</p>

![blackbebecomp terminal banner](.github/assets/banner.webp)

blackbebecomp (BBC) loads a single Xbox Series X title on a Windows PC. It
provides the system calls the title expects and translates console shaders for
Direct3D 12. The launcher, blackbebelauncher (BBL), builds as `blackbebe.exe`.

## Status

The splash screens, menus, intro video, loading screen and UI render. Autosaves
and settings work. **Gameplay is still unplayable.** The 3D scene reaches the
screen with major rendering errors. Audio is partial and ray tracing is
unavailable. Testing so far covers one Windows PC with an NVIDIA card.

## Get started

Windows 11, x64. See [Build and run](docs/build-and-run.md) for the source build.
[Documentation](docs/README.md) also covers frame captures and the source layout.

## Contributing

For a bug report, include the commit, GPU and driver version, and the relevant
console output. [Open an issue](https://github.com/fxceless/blackbebecomp/issues).

Launcher tests use their own DLL fixtures. See the
[launcher startup tests](apps/blackbebe/host/tests/README.md).

## License and credits

[GPL-3.0-only](LICENSE). The MIT notice and credits for earlier contributions
are in [NOTICE](NOTICE). Bring your own copy of the title and platform DLLs.

Keyboard input and the original window-close handling were contributed by
[@aidenhrld](https://github.com/fxceless/blackbebecomp/pull/1).
@NoobDeveloper2021 contributed the [executable reader bounds checks](https://github.com/fxceless/blackbebecomp/pull/2)
and [launcher startup diagnostics and tests](https://github.com/fxceless/blackbebecomp/pull/3).
