# Verification

## Automated Probe

```bash
./scripts/probe.sh
```

A successful probe ends with:

```text
Found H.264 encoder: h264_nvmpi [jetson]
Found HEVC encoder: hevc_nvmpi [jetson]
Jetson H.264 and HEVC encoder probes passed.
```

Jetson's driver should print `NvVideo: NVENC` for both codec probes.

## Expected Main10 Error

Sunshine probes 10-bit HEVC after 8-bit HEVC. nvmpi does not provide the input
format required by this integration, so this message is expected:

```text
Invalid video pixel format: -1
Could not open codec [hevc_nvmpi]: Invalid argument
```

This does not invalidate the earlier 8-bit HEVC probe. Sunshine prints these
messages before its notice that encoder-test errors may be ignored.

## Installed Service

```bash
systemctl --user status app-dev.lizardbyte.app.Sunshine.service
journalctl --user -u app-dev.lizardbyte.app.Sunshine.service -b
```

Set Sunshine's encoder to `jetson` for explicit selection, or leave it on
automatic selection. The patch places `jetson` before desktop NVENC on ARM64.

## Moonlight Validation

Pair Moonlight normally and test H.264 first, then HEVC Main. Do not enable HDR
or HEVC Main10. Record the Sunshine log, client resolution, FPS, bitrate, and
latency when reporting results.
