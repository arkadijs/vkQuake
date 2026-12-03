## For Small & Integrated Devices

From 20 to 100+ fps at 720p on RK3588 (Mali-G610 / PanVK): this fork optimizes vkQuake for ARM64 SBCs, handhelds, and integrated/mobile Vulkan GPUs while remaining compatible with desktop GPUs.

1. **Much faster startup and settings changes**: Compiled shaders (Vulkan pipelines) are now cached on disk, eliminating long "Creating pipelines" pauses on launch and whenever changing resolution or video options.
2. **Tuned defaults on integrated GPUs** (all remain manually toggleable in the console or config):
   * `r_oit 0` — Uses standard alpha-sorted transparency instead of Order-Independent Transparency (extra multi-layer blending passes for water/glass), cutting pass overhead on integrated GPUs.
   * `r_ssao 0` — Disables Screen-Space Ambient Occlusion (contact shadows around models and corners) by default on integrated GPUs, as it is heavy on mobile GPUs.
   * `r_warpsize 256` — New setting controlling animated water/lava/slime texture resolution (`128`, `256`, or `512`; defaults to `256` on integrated GPUs, `512` on discrete GPUs, resizable live in the console).
3. **Smoother frame pacing & higher FPS**: Reduces GPU memory bandwidth overhead, speeds up liquid/world rendering, avoids unnecessary window/swapchain resets on Linux Wayland, and automatically schedules game threads on fast CPU cores on hybrid (big.LITTLE) ARM CPUs.
4. **Benchmark timing breakdown**: Running `timedemo` with `scr_speeds 1` or `2` now prints average `cpu`, `gpu`, and `wait` milliseconds at completion.

### Technical
1. **Pipeline cache storage**: Saved per device (`pipeline_cache_<vendor>_<device>.bin`) in the OS cache directory—`$XDG_CACHE_HOME/vkQuake` or `~/.cache/vkQuake` (Linux), `~/Library/Caches/vkQuake` (macOS), or `%LOCALAPPDATA%\vkQuake` (Windows)—and retained across video restarts.
2. **Vulkan TBDR & sync**: Sets `VK_ATTACHMENT_STORE_OP_DONT_CARE` on final scene depth and resolved MSAA color, marks scratch attachments `TRANSIENT_ATTACHMENT` / `LAZILY_ALLOCATED`, narrows swapchain acquire semaphore waits to `COLOR_ATTACHMENT_OUTPUT_BIT`, scopes pipeline barriers off `ALL_COMMANDS_BIT`, and ignores `VK_SUBOPTIMAL_KHR` / no-op Wayland resize restarts.
3. **Compute & batching**: Generates all 5 liquid warp mip levels in a single LDS-backed compute dispatch (`cs_tex_warp.comp`) instead of per-mip `vkCmdBlitImage` passes; sorts and coalesces `multiDrawIndirect` runs; prunes unused secondary command buffers.
4. **ARM64 & build**: Detects heterogeneous `cpu_capacity` / max-frequency topologies on Linux to pin main and worker threads to performance cores, uses ARM64 `yield` in spin-waits, and enables Release LTO (`b_lto=true`, `debug=false`).
5. **Frame pointers**: `-fno-omit-frame-pointer` is gated on debug builds, saving a register (`rbp`) and prologue/epilogue overhead on x86-64 release builds; on Linux AArch64, AAPCS64 keeps `x29` in non-leaf frames and omits it in leaf functions regardless.

---

# 🌋 vkQuake

vkQuake is a port of id Software's [Quake](https://en.wikipedia.org/wiki/Quake_(video_game)) using Vulkan instead of OpenGL for rendering. It is based on the popular [QuakeSpasm](http://quakespasm.sourceforge.net/) and [QuakeSpasm-Spiked](https://triptohell.info/moodles/qss/) ports and runs all mods compatible with QuakeSpasm like [Arcane Dimensions](http://www.moddb.com/mods/arcane-dimensions).

Improvements over QuakeSpasm include:
* Much better performance with multithreaded rendering and loading
* The game can run at higher frame rates than 72Hz without breaking physics
* A software Quake like underwater effect
* Support for Classic (original Quake) and Enhanced models (either MD5 format like the 2021 re-Release, or MD3 like Quake3)
* When both Classic and Enhanced versions of models exist, display one or other kind using the Models menu option.
* True color skins support (`.png`, `.tga`, `.jpg`) for MD3/MD5 models, including fullbrights (from QSS)
* Dynamic shadows (requires a GPU with ray tracing support)
* Dynamic lights, using 2021 rerelease `dynamiclight` entities (requires a GPU with ray tracing support and "Dynamic Shadows" set to medium or higher)
* Better color precision reducing banding in dark areas
* Native support for anti aliasing and anisotropic filtering
* 8-bit color emulation
* Scaling for pixelated look
* Mods menu with KEX and Q1Tools downloads, installed/available versions, and updates
* More modern protocol to avoid certain movement issues (from QSS)
* Support for custom mod HUDs (from QSS)
* Support for scriptable particles (from QSS)
* True color support for level textures and static models (`.png`, `.tga`, `.jpg`)
* External WAD support ([more info](https://github.com/Novum/vkQuake/pull/753))
* WAD3 format support, allowing per-texture palettes for more colorful levels ([more info](https://github.com/Novum/vkQuake/pull/753))

## Installation

Windows and Linux binaries can be found in [Releases](https://github.com/Novum/vkQuake/releases).
MacOS (both Apple Silicon and 64-bit Intel) binaries are at [Mac Source Ports](https://www.macsourceports.com/game/quake).

### Windows
It is recommended to use the installer on Windows. This sets up start menu entries for the classic and remastered Quake versions. The engine finds Steam, GOG and Epic Games Store installs automatically; otherwise it asks for the game folder once and remembers it. Save data and config files will be written to the user folder (`%APPDATA%\vkQuake`) instead of the Quake data folder.

Otherwise copy all files inside the `vkquake-<version>_windows_x64.zip` (Intel) or `vkquake-<version>_windows_arm64.zip` (Arm64) folder in the zip to the Quake base directory. Overwrite any existing files. Afterward to run the game just execute `vkQuake.exe`.

### Linux
Download the Linux AppImage from [Releases](https://github.com/Novum/vkQuake/releases). Make it executable and run it:

```sh
chmod +x vkQuake-*.AppImage
./vkQuake-*.AppImage
```

> **Note**\
> Make sure all data files are lowercase, e.g. "id1", not "ID1" and "pak0.pak", not "PAK0.PAK". Some distributions of the game have upper case file names, e.g. from GOG.com.

### OpenBSD

[OpenBSD](https://openbsd.org) includes vkQuake in the standard package repositories since version [6.6](https://www.openbsd.org/66.html).

If you're running `OpenBSD 6.6` or greater, you can install the package with:

```console
$ pkg_add vkquake
```

### FreeBSD

[FreeBSD](https://freebsd.org) includes vkQuake in the standard port/package repositories since version [11.3](https://www.freebsd.org/releases/11.3R/announce).

If you're running `FreeBSD 11.3` or greater, you can install the package with:

```console
# pkg install vkquake
```

Alternatively, you can build vkQuake with FreeBSD's port collection:
```console
$ cd /usr/ports/games/vkquake
# make install
```

### Quake '2021 re-release'

vkQuake has support for playing the 2021 re-release content. Follow installation instructions as above but copy the files into the rerelease folder.

## Vulkan
vkQuake shows basic usage of the API. For example it demonstrates render passes & sub passes, pipeline barriers & synchronization, compute shaders, push & specialization constants, CPU/GPU parallelism and memory pooling.

## Endianness
vkQuake only supports **little-endian** systems.
The reason is, all known existing Vulkan-capable systems in the wild are little-endian. Consequently, all big-endian support from QuakeSpasm has been effectively removed.
vkQuake wouldn't even start on an big-endian system, outputting a fatal error.

## Building
> **Note**\
> Windows and Linux Meson builds require Vulkan development files version 1.4.341 or newer. The Windows and Linux release builds use Vulkan SDK 1.4.341.1 or newer. Install the LunarG SDK if your distribution's development files or shader tools are too old.

### Windows

Clone the vkQuake repo from `https://github.com/Novum/vkQuake.git`

Prerequisites:

* [Git for Windows](https://github.com/git-for-windows/git/releases)
* A [Vulkan-capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility) with the appropriate drivers installed
* Install the latest [Vulkan SDK](https://vulkan.lunarg.com/sdk/home). Log out and back in after installation to make sure environment variables are set.

#### Visual Studio

* Install [Visual Studio Community](https://www.visualstudio.com/products/free-developer-offers-vs) with Visual C++ component.

The Visual Studio and Windows Make builds also enable XMP and UMX music playback. Meson builds support WAV, MP3, FLAC, Vorbis and Opus through their codec options.

The Windows builds include libcurl 8.23.0 (official Windows build 8.23.0_10).
Its DLL and license are copied alongside the executable automatically.

Open the Visual Studio solution, `Windows\VisualStudio\vkquake.sln`, select the desired configuration and platform, then
build the solution.

#### MinGW

Setup your [MinGW-w64](https://sourceforge.net/projects/mingw-w64/) environment, e.g. using [w64devkit](https://github.com/skeeto/w64devkit) or [MSYS2](https://www.msys2.org/).


Build 64 bit Intel vkQuake:

~~~
cd vkQuake/Quake
make -f Makefile.w64
~~~

Build 64 bit Arm vkQuake:

~~~
cd vkQuake/Quake
make -f Makefile.w64a
~~~

If you are on Linux and want to cross-compile for Windows, see the `build_cross_win??.sh` scripts.

#### Meson

With [Meson](https://mesonbuild.com/), [Ninja](https://ninja-build.org/) and a compiler installed (LLVM/Clang on PATH, or run `meson setup --vsenv build` for MSVC):

~~~
cd vkQuake
meson setup build && ninja -C build
~~~

### Linux

Make sure that both your GPU and your GPU driver support [Vulkan](https://en.wikipedia.org/wiki/Vulkan#Support_across_vendors).

To compile vkQuake, first install the build dependencies:

Ubuntu:
~~~
apt-get install git meson gcc glslang-tools spirv-tools libsdl3-dev libvulkan-dev libvorbis-dev libmpg123-dev libx11-xcb-dev libcurl4-openssl-dev
~~~

Arch Linux:
~~~
pacman -S git meson curl flac glibc libgl mpg123 libvorbis libx11 sdl3 vulkan-headers glslang spirv-tools
~~~

Fedora:
~~~
dnf install git meson libcurl-devel gcc glslang spirv-tools vulkan-loader-devel SDL3-devel mpg123-devel libvorbis-devel flac-devel opusfile-devel
~~~

Use an up-to-date libcurl package with the latest distribution security fixes. The AppImage uses Ubuntu's security-patched libcurl package.

On distributions that do not ship SDL3 yet, install the SDL2 development package instead (e.g. `libsdl2-dev`); the build falls back to SDL2 automatically.

Then clone the vkQuake repo:

~~~
git clone https://github.com/Novum/vkQuake.git
~~~

Now go to the Quake directory and compile the executable:

~~~
cd vkQuake
meson build -Ddebug=true -Dstrip=false && ninja -C build
~~~

Meson prefers SDL3 and falls back to SDL2 if it is not installed; add `-Duse_sdl3=disabled` to force SDL2 (or `enabled` to require SDL3).

On macOS the build links MoltenVK directly. Add `-Duse_vulkan_loader=enabled` to link the Vulkan loader instead, so the driver can be chosen with `VK_DRIVER_FILES`.

> **Note**\
> The Meson version needs to be 1.3.0 or newer. For older distributions you can use make:
> ~~~
> cd vkQuake/Quake
> make -j
> ~~~
> Meson is the preferred way to build vkQuake because it automatically checks for out of date file dependencies, is faster and has better error reporting for missing dependencies.

> **Note**\
> vkQuake requires **SDL3** or, as a fallback for older distributions, at least **SDL2 2.0.6 with enabled Vulkan support**.

### MacOS

To compile vkQuake, first install the build dependencies with Homebrew:

~~~
brew install curl molten-vk vulkan-headers glslang spirv-tools sdl3 libvorbis flac opus opusfile flac mpg123 meson pkgconfig
~~~

Then clone the vkQuake repo:

~~~
git clone https://github.com/Novum/vkQuake.git
~~~

Now go to the Quake directory and compile the executable:

~~~
cd vkQuake
export PKG_CONFIG_PATH="$(brew --prefix curl)/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
meson build -Ddebug=true -Dstrip=false && ninja -C build
~~~

Meson prefers SDL3 and falls back to SDL2 if it is not installed; add `-Duse_sdl3=disabled` to force SDL2 (or `enabled` to require SDL3).

> **Note**\
> The Meson version needs to be 1.3.0 or newer.

## Error reporting

`vkQuake` is not guaranteed to be free of runtime errors. In those rare cases, the game is either quit brutally with a `Quake Error` dialog,
or by an `Host_Error` console message that only terminates the currently played level.

In both cases some error context is provided that can be useful for developers. See [Error reporting](error_reporting_howto.md) for details.

## Optional - Music / Soundtrack

> **Note**\
> This section only applies to older releases. For the 2021 re-release music will work out of the box.

The original Quake had a great soundtrack by Nine Inch Nails. Unfortunately, the Steam version does not come with the soundtrack files. The GOG-provided files need to be converted before they are ready for use. In general, you'll just need to move a "music" folder to the correct location within your vkQuake installation (.e.g `/usr/share/quake/id1/music`). Most Quake engines play nicest with soundtracks placed in the `id1/music` subfolder vs. `sound\cdtracks`

QuakeSpasm, the engine vkQuake is derived from, supports OGG, MP3, FLAC, and WAV audio formats. The Linux version of QuakeSpasm/VkQuake requires external libraries: libogg or libvorbis for OGG support, libmad or libmpg123 for MP3, and libflac for FLAC. If you already have a setup that works for the engine you're currently using, then you don't necessarily have to change it.

Generally, the below setup works for multiple engines, including Quakespasm/vkQuake:

* The music files are loose files, NOT inside a pak or pk3 archive.
* The files are placed inside a "music" subfolder of the "id1" folder. For missionpack or mod soundtracks, the files are placed in a "music" subfolder of the appropriate game folder. So the original Quake soundtrack files go inside "id1\music", Mission Pack 1 soundtrack files go inside "hipnotic\music", and Mission Pack 2 soundtrack files go inside "rogue\music".
* The files are named in the pattern "tracknn", where "nn" is the CD track number that the file was ripped from. Since the soundtrack starts at the second CD track, MP3 soundtrack files are named "track02.mp3", "track03.mp3", etc. OGG soundtrack files are named "track02.ogg", "track03.ogg", etc. FLAC soundtrack files are named "track02.flac", "track03.flac", etc. WAV soundtrack files are named "track02.wav", "track03.wav", etc.

**See more:** [Quake Soundtrack Solutions (Steam Community)](http://steamcommunity.com/sharedfiles/filedetails/?id=119489135)
