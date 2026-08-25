# Sunshine for NVIDIA Jetson

This Wiki documents the Jetson hardware encoder patch for Sunshine. The patch
adds an ARM64-only `jetson` backend using FFmpeg's `h264_nvmpi` and
`hevc_nvmpi` encoders.

## Status

- H.264 High 8-bit: working
- HEVC Main 8-bit: working
- HEVC Main10 10-bit: unsupported
- AV1: unsupported by nvmpi
- Sunshine startup encoder probe: passed
- Standalone 1080p60 encoding: passed for H.264 and HEVC
- Full Moonlight gameplay session: not yet documented

## Pages

- [Architecture](Architecture)
- [Tested Hardware](Tested-Hardware)
- [Build and Install](Build-and-Install)
- [Verification](Verification)
- [Troubleshooting](Troubleshooting)
- [Rollback](Rollback)

The main repository is
[ThatOneGuyGreggers/sunshine-jetson](https://github.com/ThatOneGuyGreggers/sunshine-jetson).
