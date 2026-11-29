<div align="center">

# VulkanRelay

**Experimental Linux compatibility and renderer optimization fork of VIctory**

[![Linux](https://img.shields.io/badge/Platform-Linux-1793D1?style=flat-square&logo=linux&logoColor=white)](https://www.kernel.org/)
[![Rust](https://img.shields.io/badge/Language-Rust-CE422B?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![AMD](https://img.shields.io/badge/Tested-RX%209070%20XT-ED1C24?style=flat-square&logo=amd&logoColor=white)](#reference-system)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-238636?style=flat-square)](LICENSE)
[![Frame generation](https://img.shields.io/badge/FSR%203-Frame%20Generation%20Tested-238636?style=flat-square)](#frame-generation)
[![Status](https://img.shields.io/badge/Status-Experimental-D29922?style=flat-square)](#project-status)

[Performance](#performance) · [Build](#build-and-setup) · [Frame generation](#frame-generation) · [Controls](#camera-controls) · [Known issues](#known-issues) · [Roadmap](#roadmap) · [Credits](#credits)

</div>

> [!IMPORTANT]
> Research preview, not a native PC port or a production-ready release. This project is intended to distribute independently developed, appropriately licensed compatibility-layer source only. It does not supply commercial title files, proprietary assets, keys or third-party runtime binaries. Use only software and test content you are authorized to use. No affiliation with any game developer, console manufacturer or publisher is implied.

## Overview

VulkanRelay builds on [FiveNine/victory-proton](https://github.com/FiveNine/victory-proton) and the wider VIctory project. The focus is reducing CPU-side rendering and memory-management overhead in the Wine/Proton environment, with particular attention to AMD RDNA 4 graphics hardware.

The goal is sustained **30+ rendered FPS** in demanding scenes, without intentionally omitting required rendering work to increase frame rate. That goal has not yet been achieved.

## Performance

> **44 FPS with FSR 3 frame generation** — maintainer-confirmed on the reference RX 9070 XT system, November 29, 2026. Approximately 22 FPS are rendered by the game; the additional frames are interpolated.

| Development stage | Observed FPS |
| :--- | ---: |
| Initial Linux setup | ~9 |
| Patched Wine and subsequent tuning | ~16–21 |
| Guard/journal and refresh optimization build | ~21–22 |
| FSR 3 frame generation enabled (latest runtime) | ~44 displayed |

The frame-generation log records successful upscaling, depth and motion inputs, and three generated frames for three rendered frames (six presents). The 44 FPS figure is a maintainer observation, not a controlled benchmark or a guaranteed sustained rate.

The initial and most recent observed runs differ in scene, cache state and configuration. The observed rendered gameplay rate (~22 FPS) is approximately 2.4× the initial rate, but this is **not a controlled benchmark** or a guaranteed improvement for other machines. The tested configuration used 1920×1080 output with 0.75 internal render scale in the later runs. No claim of stable open-world 30 FPS is made.

## Project status

| Component | Status |
| :--- | :--- |
| Wine memory-view tree patch (upstream) | Used in the reference runtime |
| vkd3d-proton master (3.2.0 development build) | Used in the reference runtime |
| Shared memory guards / sharded journal | Existing experimental paths enabled |
| Parallel refresh planning | Existing experimental path enabled |
| Refresh-accounting allocation | Removed in local source |
| Guarded memory protection batching | Local logic tests passed; latest runtime exercised with FG, isolated speedup unmeasured |
| Dependency-range scanning | Optimized; experimental gate remains disabled |
| Keyboard / mouse input | IJKL camera controls restored; experimental mouse look retained |
| FSR 3 upscaling | Successful host dispatch logged |
| FSR 3 frame generation | Maintainer-tested; ~44 displayed FPS observed |
| FSR 4 / ML frame generation | Not validated by this fork |
| Native relative mouse camera | Not implemented |
| Complete rendering correctness | Not verified |

## Reference system

| Component | Tested configuration |
| :--- | :--- |
| Operating system | Linux Mint 22.3 (Ubuntu 24.04 base) |
| CPU | AMD Ryzen 7 9800X3D, 8 cores / 16 threads |
| GPU | AMD Radeon RX 9070 XT, 16 GB VRAM (RDNA 4) |
| System memory | 93 GiB usable |
| Graphics driver | Mesa RADV 26.2.3 |
| Kernel | 7.2.6-070206-generic |
| Compatibility runtime | GE-Proton10-34 with patched wineserver |
| Graphics translation | vkd3d-proton master, 3.2.0 development build |
| Display configuration | 1920×1080 output; later runs at 0.75 render scale |

These are the reference test specifications, **not minimum requirements**. Other AMD, NVIDIA and Intel GPUs, operating systems and memory configurations have not been validated by this fork.

## Build and setup

### 1. Obtain the source

Clone the alpha branch:

```bash
git clone --branch vulkanrelay-alpha https://github.com/ZFG222/VulkanRelay.git
cd VulkanRelay
```

Install Rust and the `cargo-xwin` cross-compilation tooling according to their official documentation. The current development build is a Windows-targeted executable running under Wine, not a native Linux binary.

From the cloned source directory:

```bash
cargo xwin build --locked --target x86_64-pc-windows-msvc \
  --profile diag -p victory --features diagnostics --bins
```

### 2. Prepare the compatibility runtime

Refer to the [upstream Linux setup guide](https://github.com/FiveNine/victory-proton/blob/main/linux/README.md) and the corresponding `linux/` documentation in this checkout for the runtime layout and prerequisites.

The reference machine uses a separately configured GE-Proton10-34 installation with the upstream memory-view tree patch, a locally built vkd3d-proton runtime, and a legitimately obtained compatible Microsoft shader compiler. Obtain third-party components through their authorized distribution channels. Keep runtime directories, user data and caches outside the source repository.

### 3. Run and validate

For a supported, authorized local test environment, use the documented upstream Linux launcher after completing its prerequisites. The maintainer's existing isolated runtime is started with `~/Victory-Runtime/START-VICTORY.sh`; this is a **local path**, not an installer or a file supplied by a clean clone. Its custom launcher and exact runtime dependency revisions must be reviewed and documented before a portable setup is released.

The repository includes `linux/vulkanrelay-env.sh`, an optional environment preset (not an installer). Source it before starting the configured upstream launcher. The reference configuration enables the existing `VICTORY_PORT_GUARD`, `VICTORY_PORT_GUARD_PLAN`, `VICTORY_PORT_JOURNAL` and `VICTORY_LIGHT_REFRESH` paths. `CARD_STEPS_GATE` is deliberately left disabled because of a known synchronization race. Do not treat experimental settings as universally safe.

A clean-machine installation has not yet been verified. Build success alone does not establish runtime stability.

## Frame generation

The reference machine successfully exercised FiveNine's upstream FidelityFX integration with the AMD FidelityFX SDK 2.4 package. The runtime reported upscaler provider 3.1.6 and proxy swap-chain provider 3.1.7. This is an existing upstream implementation, not a new frame-generation algorithm developed by VulkanRelay.

### Optional FSR 3 preset

First establish the working compatibility runtime described above. Obtain compatible signed DirectX 12 DLLs from the [official AMD FidelityFX SDK releases](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/releases). The reference installation used the `v2.4.0` source archive and its `signedbin` DX12 DLLs. Place the required authorized runtime components in a private local directory (the reference path is `~/Victory-Runtime/fidelityfx`). At minimum, the tested setup used:

- `amd_fidelityfx_upscaler_dx12.dll`
- `amd_fidelityfx_framegeneration_dx12.dll`

Do not commit SDK DLLs, title files or caches to this repository. Follow the SDK's own license and distribution terms.

From the VulkanRelay checkout, with the maintainer's configured runtime available:

```bash
source linux/vulkanrelay-fg-env.sh
bash ~/Victory-Runtime/START-VICTORY.sh
```

The optional preset selects frame-generation mode 1, upscaler 7, 0.75 render scale (1440×810 internally) and 1920×1080 output. It uses `~/Victory-Runtime/fidelityfx` by default; set `VULKANRELAY_FFX_DIR` before sourcing to select another directory. A clean checkout does not provide the local launcher or install its dependencies.

### Verify operation

The reference runtime's log is at `~/Victory-Runtime/victory-data/view-tree-trial/victory-data/last-run.log`.

```bash
grep -Ei 'first successful host upscale|generated frames|presents since the last report' \
  "$HOME/Victory-Runtime/victory-data/view-tree-trial/victory-data/last-run.log" | tail -20
```

Nonzero generated-frame counts establish that the generation path is active; they do not independently establish the physical display rate. The tested run also reported a resolution-patch warning despite successful 1440×810 to 1920×1080 upscaling. Interpolation can introduce artifacts and latency at low rendered frame rates. Keep real and generated FPS separate when reporting results.

## Camera controls

Keyboard camera controls are restored in the latest input hotfix. The original mouse behavior is retained, including its 45 ms smoothing. Mouse look remains controller-stick emulation, not native PC mouse input.

| Input | Action |
| :--- | :--- |
| `I` | Look up |
| `J` | Look left |
| `K` | Look down |
| `L` | Look right |
| Mouse movement | Experimental camera look |
| `F2` | Toggle mouse capture |

The renderer, guard/journal and memory-protection changes are retained. The restored input build has not been independently gameplay-validated in this documentation.

## Known issues

- CPU-side submission and memory-protection overhead still constrain frame rate.
- Some rendering passes or geometry can be incorrect or unavailable.
- Mouse look still uses analog-stick translation; native PC-style camera movement is unresolved.
- Asset streaming and shader compilation may cause stutter.
- Frame-generation artifacts, latency, frame pacing and compatibility across scenes remain to be characterized. FSR 4 has not been validated.
- No reliable minimum hardware requirements, compatibility matrix or stable release are available yet.

## Roadmap

- [x] Establish a functioning Linux development runtime
- [x] Enable and test existing memory guard/journal optimization paths
- [x] Remove unnecessary refresh-accounting allocation
- [x] Implement guarded protection batching with local logic tests
- [x] Validate FSR 3 upscaling and frame-generation activation on the reference machine
- [ ] Benchmark the latest optimizations in matched gameplay scenes
- [ ] Evaluate FSR 4 and interpolation quality
- [ ] Reduce CPU submission overhead while preserving synchronization
- [ ] Validate visual correctness and improve frame pacing
- [x] Restore original IJKL camera bindings
- [ ] Investigate supported native relative mouse input
- [ ] Produce reproducible, source-only setup documentation
- [ ] Reach and validate sustained 30+ rendered FPS

## Reporting issues

Include the exact source revision, CPU, GPU, RAM, Linux distribution, kernel, Mesa/driver version, Wine and vkd3d versions, render configuration, reproduction steps and relevant diagnostic excerpts. Compare the same scenes and cache conditions where possible. Remove personal paths, credentials, proprietary content and other sensitive information before sharing logs.

## Development team & contributors

| Contributor | Role |
| :--- | :--- |
| [ZFG222](https://github.com/ZFG222) | Maintainer, development, gameplay testing and hardware validation |
| GPT-6.2 | AI-assisted performance analysis, debugging, optimization design and documentation |
| Astra GPT (OpenAI Codex) | AI-assisted source engineering, GPU optimization, memory synchronization and local build validation |

## Credits

- VIctory and its contributors (see the immediate upstream for original project links)
- [FiveNine/victory-proton](https://github.com/FiveNine/victory-proton), the immediate upstream
- [avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX) and all credited upstream contributors
- [AMD GPUOpen / FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) and FiveNine for the upstream FidelityFX integration
- [Wine](https://www.winehq.org/), [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom), [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) and [Mesa](https://www.mesa3d.org/) developers

Preserve the original upstream copyright and attribution notices. Upstream work is not claimed as original to this fork.

## License

GPL-3.0-or-later, subject to the original [LICENSE](LICENSE) and applicable third-party notices. Modified source is provided under the applicable upstream license. Third-party dependencies retain their own licenses.
