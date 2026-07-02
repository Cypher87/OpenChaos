# Winlator (glibc) — Retroid Pocket 5

OpenChaos runs in Winlator as a 64-bit Windows/OpenGL application. Use the
**Windows x64** release; the Linux build is not used by Winlator.

## Files

1. Start with a legal Urban Chaos installation.
2. Copy `OpenChaos.exe` into that installation directory, next to the original
   game data. OpenChaos is statically linked on Windows, so no OpenChaos DLLs
   need to be installed in the container.
3. Put the complete directory somewhere exposed to Winlator, for example
   `Download/Urban Chaos` (`D:\Urban Chaos` inside the container).
4. Create a shortcut to `OpenChaos.exe` and set its working directory to the
   same game directory.

## Suggested Retroid Pocket 5 container

- Architecture: x86_64 / Box64
- Screen size: `1280x720` initially
- Graphics driver: Turnip (Adreno), with Zink for OpenGL
- Audio driver: PulseAudio
- Box64 preset: Compatibility for the first test; try Performance after the
  game is stable
- Windows version: Windows 10

The DX wrapper selection does not render OpenChaos: the game uses OpenGL 4.1,
not Direct3D. A recent Turnip/Zink combination is therefore more important
than the selected DXVK version.

Do not set `MESA_EXTENSION_MAX_YEAR=2003` for OpenChaos. That workaround is
intended for some old OpenGL games and can hide capabilities needed by the
modern OpenGL 4.1 renderer.

## Game settings

Start with fullscreen and VSync enabled. If GPU load is too high, edit
`OpenChaos.config.json` and set:

```json
{
  "video": {
    "fullscreen": true,
    "vsync": true,
    "fps_cap": 60,
    "render_scale": 0.75,
    "antialiasing": false,
    "crt_effect": false
  }
}
```

The config and crash log are stored in Wine's per-user application-data
directory, normally:

```text
C:\users\xuser\AppData\Roaming\OpenChaos\
```

`OpenChaos.crash_log.txt` is the first file to collect when startup fails.
The startup diagnostics include the OpenGL vendor, renderer and version; a
working Winlator configuration should report a Zink renderer and OpenGL 4.1
or newer.

## Input

Expose the Retroid controls to the shortcut as an XInput controller. OpenChaos
uses SDL3 and accepts Xbox-style gamepads. Direct DualSense HID features are
optional and are not required for the built-in Retroid controls.

## Winlator-specific behavior

The Windows build detects Wine at runtime. Under Wine/Winlator it uses SDL's
swap interval directly and skips the native-Windows DWM pacing and NVIDIA
fullscreen-width workarounds, neither of which applies to Android/Turnip.
