# N64 recompilation ports on Nintendo Switch

An evidence-led engineering guide for adapting N64Recomp projects to Nintendo Switch homebrew.

Humans, AI-assisted developers and autonomous coding agents are welcome. Contributions must disclose how they were produced, cite primary sources, and state exactly what was tested on real hardware. See [CONTRIBUTING.md](CONTRIBUTING.md).

This repository contains no ROMs, extracted game assets, generated game code, proprietary SDK material or compiled ports.

## Why this guide exists

Switch ports built with N64Recomp repeatedly solve the same Horizon/libnx problems in separate game repositories. The useful knowledge is currently scattered across projects such as [DK64Recomp-NX](https://github.com/Trinalord777/DK64Recomp-NX), [BM64Switch](https://github.com/paulodiasred/BM64Switch) and [MegaMan64Recomp-NX](https://github.com/adumah/MegaMan64Recomp-NX).

Start with [N64Recomp](https://github.com/N64Recomp/N64Recomp) for static recompilation and [N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) for the libultra-facing runtime. This guide consolidates Switch-specific practices without claiming that one renderer or runtime fits every game.

## 1. Record the architecture

Before writing platform code, record:

- The supported game revision and a cryptographic hash. Never commit or distribute ROM images, extracted proprietary assets or personal save data.
- Exact N64Recomp, N64ModernRuntime, game/decomp, renderer and patch commits. Pin submodules and patch order.
- Renderer choice. [N64ModernRuntime recommends RT64](https://github.com/N64Recomp/N64ModernRuntime/blob/main/README.md#ultramodern) on desktop; current Switch ports use alternatives including GLideN64/OpenGL, libultraship/OpenGL and game-specific deko3d backends.
- Runtime ownership for controllers, audio, saves, overlays, threads, timing and RSP tasks. List every forked component.
- Launch mode and measured memory requirement. Large ports commonly need a forwarder/application or Homebrew Menu title override. Verify this per port rather than assuming it.

Treat existing ports as evidence and prior art, not interchangeable donor code. Preserve their authorship and licences.

## 2. Make builds reproducible

A release record should contain:

- Source/dependency commits, patches and final clean/dirty status.
- An immutable devkitA64 container digest and package versions for GCC, binutils, newlib, libnx, switch-tools and renderer dependencies.
- Host-tool versions for N64Recomp, RSPRecomp, CMake, Ninja, Python and symbol generation.
- Compiler/linker flags, build type, title ID, NRO hash and, where possible, ELF hash.
- A rebuild comparison. Byte-identical output is ideal; otherwise explain every varying section.

Do not use an unpinned tag such as `latest` for a release build. Toolchain changes alter generated machine code; rebuild every affected artifact and rerun representative hardware tests.

## 3. Switch runtime checklist

- Keep test input, memory readers, remote control and diagnostic servers compile-time gated and absent from release artifacts.
- Use measured thread stacks and verified TLS/thread cleanup. Test repeated launch, suspend/resume and forced close.
- Preserve saves on upgrade. Test fresh save, save/load, missing or corrupt save, and rollback. Never seed over a personal save.
- Verify physical controller ports, disconnect/reconnect, accessories, rumble, button labels and menu/quit chords.
- Keep the matching ELF. Resolve Atmosphère module-relative crash offsets using `aarch64-none-elf-addr2line`; [BM64Switch documents an example](https://github.com/paulodiasred/BM64Switch/blob/main/README.md#debugging).

Never expose an unauthenticated device-control service in a public build.

## 4. Graphics and performance

### nvdrv transfer memory

libnx defines a [weak 8 MiB `__nx_nv_transfermem_size`](https://github.com/switchbrew/libnx/blob/846b36ed45ee65afaafc683edc77cb115b58c689/nx/source/services/nv.c#L11). Texture-heavy GLideN64 sessions can exhaust that allocation while CPU-side caches still look healthy. [DK64Recomp-NX documented](https://github.com/Trinalord777/DK64Recomp-NX/blob/c8d12fe20ff1ab2f1136948b36f0a9a197feb3a9/README.md#2026-10-11-v112) `GL_OUT_OF_MEMORY` after roughly 5,000 live textures and fixed long-session black/noisy textures with 32 MiB.

For a port that reproduces this failure mode, link a strong value that nvdrv reads during initialisation:

```cpp
#include <switch/types.h>

extern "C" {
u32 __nx_nv_transfermem_size = 32u * 1024u * 1024u;
}
```

This is not a universal default. It reserves an additional 24 MiB. Confirm application memory headroom and successful nvdrv initialisation in every supported launch mode.

Verify the final ELF contains one strong four-byte data symbol with value `0x02000000`. Instrument GL errors, successful/failed uploads, live textures, total created textures and accepted transfer-memory size. Test beyond the old failure threshold.

### Report frame rate honestly

Report separately:

- Game/simulation updates per second.
- Distinct advancing rendered frames per second.
- Presentation or buffer-swap calls per second.
- Repeated/interpolated frames, percentiles and worst stalls.

Sixty presentations per second is not proof of sixty distinct game frames. Run warm- and cold-shader-cache tests. If clocks change, scope the request, restore it on exit, and report temperature and power conditions.

## 5. Hardware validation

Run every hardware-dependent release gate on real hardware. Host-only checks prove only their host path.

1. For regression claims, record the identical route on the last released build using the same device and configuration.
2. Use deterministic routes through menus, gameplay, scene changes, saves, audio and physical controllers.
3. Add a long texture-churn soak, fixed-cadence screenshots, counters and crash-report collection.
4. Compare matching baseline and candidate frames. Brightness thresholds miss missing geometry, palette changes and partial black scenes.
5. On shared devices, restore the agreed baseline artifact and settings, verify hashes, return HOME and release the reservation.

Classify evidence precisely: real pass, regression proven against baseline, pre-existing failure, missing evidence, botched route or host-only test. A capture gap is not a game failure. A route that never reached gameplay is not gameplay evidence.

## Licensing boundaries

- Check every donor component and the combined binary, not only the top-level repository.
- DK64Recomp-NX and MegaMan64Recomp-NX flag a GPL-2.0-only GLideN64 versus GPL-3.0 combined-binary incompatibility. Treat it as unresolved distribution risk and seek qualified advice before publishing that combination.
- No repository licence was visible for ReCollect64 or SwitchPorts when checked on 20 December 2026. Link to them; do not copy their text or tables without permission or a compatible licence.
- Respect each upstream contribution policy. N64ModernRuntime currently rejects AI-generated code contributions; do not use this repository to route around that policy.

## Licence

Original prose is available under [CC BY 4.0](LICENSE.md). Independently written reusable code snippets are available under the MIT terms in the same file. Adapted material retains its original licence.

## AI transparency

The initial guide was assembled with AI-agent assistance, then checked against linked primary sources and real-hardware evidence. AI use is welcome here; unverified claims are not. Every contributor remains accountable for what they submit.
