<p align="center">
  <img src="https://repository-images.githubusercontent.com/3925242/a4566200-912a-11ea-984f-c387546a3126" alt="Shift rendering library" />
</p>

# Shift

<p align="center">
  **A cross-platform, graphics API-agnostic rendering library.**
  <br />
  Built for applications and engines that bring their own framework.
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#rendering-backends">Rendering backends</a> ·
  <a href="#supported-platforms">Platforms</a> ·
  <a href="#supported-compilers">Compilers</a> ·
  <a href="#language-bindings">Language bindings</a> ·
  <a href="#building">Building</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <a href="https://github.com/NathenGitDev/Shift/actions"><img src="https://img.shields.io/github/actions/workflow/status/NathenGitDev/Shift/main.yml?branch=master&label=build" alt="Build status" /></a>
  <a href="https://github.com/NathenGitDev/Shift"><img src="https://img.shields.io/github/stars/NathenGitDev/Shift?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/NathenGitDev/Shift/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-BSD--2--Clause-blue.svg" alt="BSD 2-Clause license" /></a>
</p>

---

## Overview

Shift is a cross-platform rendering library designed to provide a consistent graphics interface across multiple rendering APIs. It is graphics API-agnostic and follows a **bring-your-own-engine/framework** approach, allowing developers to integrate rendering into their own applications, tools, and game engines.

Rather than requiring an application to use a particular engine or framework, Shift provides the rendering layer while leaving application architecture and higher-level systems to the developer.

## Rendering backends

Shift supports the following rendering backends:

- Direct3D 11
- Direct3D 12
- GNM (available only to licensed PlayStation 4 developers)
- Metal
- OpenGL 4.3+
- OpenGL ES 3.0+
- Vulkan
- WebGL 2.0
- WebGPU (Dawn Native only)

Backend availability depends on the target platform and build configuration.

## Supported platforms

The upstream platform support represented by this codebase includes:

- Android (4.0+, API 14 or later)
- iOS, iPadOS, and tvOS (16.0+)
- Linux
- macOS (13.0+)
- PlayStation 4
- Raspberry Pi
- UWP (Universal Windows Platform, Xbox One)
- WebAssembly (Wasm/Emscripten)
- Windows (7+)

Actual availability may vary by backend, toolchain, SDK, and configuration.

## Supported compilers

- Clang 11 and newer
- GCC 11 and newer
- Visual Studio 2022 and newer
- Apple Clang 12 and newer

## Language bindings

The codebase and its ecosystem include bindings and integrations for several languages:

- [C and C++ API documentation](https://bkaradzic.github.io/bgfx/bgfx.html)
- [Beef bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/bf)
- [C# bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/cs)
- [C3 bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/c3)
- [Python bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/py)
- [D bindings](https://github.com/BindBC/bindbc-bgfx)
- [Go bindings](https://github.com/james4k/go-bgfx)
- [Haskell bindings](https://github.com/haskell-game/bgfx)
- [Java bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/java)
- [Lightweight Java Game Library 3](https://github.com/LWJGL/lwjgl3)
- [Lua bindings](https://github.com/cloudwu/lua-bgfx)
- [Nim bindings](https://github.com/puffball1567/bgfxim)
- [Pascal bindings](https://github.com/Akira13641/PasBGFX)
- [Rust bindings](https://github.com/emoon/bgfx-rs)
- [Swift bindings](https://github.com/stuartcarnie/SwiftBGFX)
- [Zig bindings](https://github.com/bkaradzic/bgfx/tree/master/bindings/zig)

These links describe integrations from the broader bgfx ecosystem. They are not necessarily maintained as part of Shift.

## Building

Build requirements and platform-specific instructions depend on the target platform and selected rendering backend.

For the existing build configuration and project files, start with the repository:

- [Shift source code](https://github.com/NathenGitDev/Shift)
- [Shift build and CI workflows](https://github.com/NathenGitDev/Shift/actions)

For background on the rendering architecture and build concepts inherited from bgfx, see the [bgfx documentation](https://bkaradzic.github.io/bgfx/).

## Documentation and references

Shift's source code is the primary reference for the implementation. The following upstream documentation may also be useful when working with inherited APIs and concepts:

- [bgfx overview](https://bkaradzic.github.io/bgfx/overview.html)
- [bgfx API reference](https://bkaradzic.github.io/bgfx/bgfx.html)
- [bgfx build guide](https://bkaradzic.github.io/bgfx/build.html)
- [bgfx tools](https://bkaradzic.github.io/bgfx/tools.html)

These are upstream bgfx resources, not Shift-specific documentation.

## Project status

Shift is an actively maintained project in the NathenGitDev repository. Features, supported configurations, and project-specific changes should be verified against the current source tree and commit history.

- [Repository](https://github.com/NathenGitDev/Shift)
- [Issues](https://github.com/NathenGitDev/Shift/issues)
- [Commit history](https://github.com/NathenGitDev/Shift/commits/master)

## License

Shift retains the BSD 2-Clause license and the original copyright and license notices from the upstream project. See the repository's [LICENSE](LICENSE) file for the complete terms.

The upstream license notice is reproduced here for reference:

Copyright 2010-2026 Branimir Karadzic

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
