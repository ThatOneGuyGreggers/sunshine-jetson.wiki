# Tested Hardware

## Validated System

- Board: Seeed Studio NVIDIA Jetson AGX Orin 32GB H01
- Board documentation: https://wiki.seeedstudio.com/Jetson_AGX_Orin_32GB_H01_Flash_Jetpack/
- Architecture: ARM64
- JetPack: 7.2.1-b49
- Jetson Linux: 39.2.1
- Ubuntu: 24.04
- Kernel: 6.8.12-1021-tegra
- Sunshine: v2026.516.143833
- libnvmpi: v3.10.0

## Hardware Checks

The tested device exposes:

```text
/dev/v4l2-nvenc
nvv4l2h264enc
nvv4l2h265enc
```

The repository's build script requires `/dev/v4l2-nvenc` and
`/usr/src/jetson_multimedia_api` before starting.

## Completed Validation

- 120-frame 1920x1080 60 FPS H.264 hardware encode
- 120-frame 1920x1080 60 FPS HEVC hardware encode
- Forced keyframe behavior
- Sunshine H.264 encoder probe on a live X11 display
- Sunshine HEVC encoder probe on a live X11 display
- 50 repeated encoder reopen cycles in standalone FFmpeg validation
- Clean repository build from pinned source revisions
- Staged install of Sunshine, assets, service, udev rules, and libnvmpi

## Scope

Other Jetson boards and JetPack releases are not yet validated. JetPack changes
can alter CUDA paths, Multimedia API headers, V4L2 behavior, and kernel device
availability. Open an issue with the exact board, JetPack, Jetson Linux, kernel,
and probe log when reporting another configuration.
