# PocketTux

PocketTux is a multiplatform container orchestrator. It creates isolated containers that run Windows (WinOS) or Linux desktops, displayed through X11.

## What's inside

- **Containers:** WinOS XP, 7, 8, 10 and Linux distributions
- **Backends:** Native (Bionic) and PRoot
- **SysGuard:** keeps each container isolated from the others and from the host
- **Display:** X11 (Termux:X11 on Android)

## How it works

1. Create a container: choose an OS, a backend, and a resolution.
2. Start it. PocketTux launches the OS inside its isolated container.
3. The desktop appears on screen through X11.

## Platforms

Android (Termux) and Linux.

## System requirements

- **Android:** 7.0 or newer
- **CPU:** ARM64 (64-bit)
- **RAM:** 3 GB minimum, 6 GB or more recommended
- **Storage:** 4 GB free or more
- **GPU:** OpenGL ES 3.0 or newer (Vulkan recommended)
- **Display:** 720p or higher
- **Apps:** Termux and Termux:X11
- **Input:** touch works, keyboard and mouse recommended

## Licensing

PocketTux contains no Microsoft code. To run original Windows programs, you provide your own Windows files from a license you own.
