# Xenoblade Chronicles X: Definitive Edition (`0100453019AA8000`)

Experimental Android profile for version **2.0.0** (`v196608`), SDK 19.3.2,
Monolith's engine, NVN and Wwise. This is the Switch 1 program, not the
Switch 2 program `0400453019AA8001`.

## Android status

On 2026-11-26, a separate test APK based on Banana Native
`v0.3.53-preview` (`7ba48a054a5b`) reached the 2.0.0 title screen and played
the opening movie on an HONOR HES-W00 tablet (Adreno 840, 16 GB RAM,
Android 17 / API 37). The title and movie were about 30 fps. The device
owner subsequently reported working early combat; combat frame rates
were not measured separately.

This profile is proposed as **experimental, early-game playable**. Mid-
and late-game progression, long sessions and save/load integrity have
not been systematically tested. Integration with the current `android`
branch still needs the maintainer's phone checks; the recorded runs used
the preview base named above.

| Driver | Observed result |
|---|---|
| Qualcomm system driver, Vulkan 1.4.295 | Title and opening movie render at about 30 fps; the owner reports flickering on the title's mech and ground |
| Mr. Purple Turnip T30, `26.3.0-T30-1.4.359`, Mesa commit `62ac221a33` | Reached the title at about 30 fps; early combat and repeated entries subsequently reported working |

An early T30 start produced `SIGSEGV` inside `vulkan.purple.so`
(`+0xd2a2e8`). A later captured run reached the title, and the owner reports
that repeated re-entry no longer reproduces the crash. No driver-crash
fix is included here. Whether T30 completely removes the reported texture
flicker remains unconfirmed.

## Exact build

| Module | NSO build ID, first 16 bytes |
|---|---|
| main | `ec4ed46bbc4a9ebbe7ce0af7a4a8ebbc` |
| subsdk0 | `99f9fc3860de320166ad07a6442a64f4` |
| sdk | `cff74470477c5fc65bb2538fd4a72441` |

The tested NUP contains this program in its `base` package, with a package
version field of 196608. The packer selects it as `base` / version 0; the
actual module build IDs match the registered 2.0.0 build. No version field
or program ID was changed to bypass validation.

## Memory adaptation

The profile reserves a 5 GiB guest block with a 4.375 GiB alias region.
The allocator rule in `patches.py` reduces Monolith's outer reservation
from 60 GiB to 4 GiB and its first arena to 512 MiB + 128 KiB.

The rule is atomic and function-matched: both complete unwind functions,
their direct callees and all six original instruction words must match.
On this main the six verified cut sites are `0xb9c070`, `0xb9c080`,
`0xb9c104`, `0xb9c10c`, `0xb9c11c` and `0x13e3fb0`. Another build receives
no guessed fixed-address writes. Later-game allocator capacity is unmeasured.
No 1.0.2 FPSLocker offsets or high-frame-rate patches are included.

The adaptation derives from
[nxnative b32d0bf3](https://github.com/seedds/nxnative/commit/b32d0bf3b5fa7ddc8e0d9d006f3bad82ac82bd5c)
and the function-gated rule in
[Peanuts Native 0766fc9](https://github.com/igawa6/peanuts-native/blob/0766fc9c4f54a872139485e88c1af2d4f4019f7d/dm/games/0100453019AA8000/patches.py).
Their prior-build evidence is preserved in the patch's comments.

## Shaders and preparation

The profile tables were generated from the tested 2.0.0 files:
22,838 keys (3 compute, 2 geometry, 15,190 pixel and 7,643 vertex), with
18,029 vertex/pixel variation pairs. The on-device targeted split matched
the desktop tables byte for byte.

Using the preview's chain `c87c663335cf`, Vulkan chain `35ab6d63d120`, all
22,838 shaders translated and all 23,505 generated Vulkan modules passed
SPIR-V validation. Those measurements describe that test build, not a
new chain version. Only profile metadata is contributed; no compiled
shader library or prewarm seed is included.

Prepare must build the shader library before Play: this Maxwell program
is outside the NVN2-only run-time shader layer.

## Contribution checks

The source-only integration starts at public `android` commit
`ba6094da4407`. Its single-game APK compiles with NDK 28.2.13676358.
Regenerating the five shader tables with this base's tools reproduces the
preview-tested tables byte for byte. The focused Python checks cover
function matching, patch registration, docs, default Android games,
profile options, recommendations, Monolith archives, settings and packing.
Native macOS host/gfx tests and a phone run of the integration-base APK
were not performed.
