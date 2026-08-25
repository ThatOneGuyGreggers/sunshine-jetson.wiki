# Troubleshooting

## Missing `/dev/v4l2-nvenc`

The Jetson encoder device is absent. Confirm the NVIDIA Jetson kernel, device
tree, and JetPack installation. This project cannot emulate the missing device.

## Missing Multimedia API

If `/usr/src/jetson_multimedia_api` is absent, install the JetPack Multimedia
API development content for the running Jetson Linux release.

## `Cannot load libnvmpi.so`

Run:

```bash
sudo ldconfig
ldconfig -p | grep libnvmpi
```

The installer places the library in `/usr/local/lib`. For an uninstalled build,
use `scripts/probe.sh`, which supplies the build directory through
`LD_LIBRARY_PATH`.

## `Cannot load libnvidia-encode.so.1`

Sunshine selected desktop NVENC instead of the Jetson backend. Confirm the
patched binary is running and set the encoder to `jetson`.

## Node.js `crypto.hash is not a function`

Sunshine's web UI requires Node.js 20 or newer. Use `scripts/build.sh`; it
automatically uses an isolated Node.js 22 binary when Ubuntu provides Node 18.

## Linker Cannot Find `-lva`

Install `libva-dev`. Sunshine's prepared FFmpeg metadata includes VA platform
libraries at final link time even when Sunshine's VA-API encoder is disabled.

## `cap_set_flag` or `libcap` Link Error

Install `libcap-dev` and build with DRM enabled. Sunshine's common Linux code
uses capability APIs, while its CMake configuration adds libcap with the DRM
backend.

## No Display Detected

Run the probe from the active graphical session and check:

```bash
printf 'DISPLAY=%s\nXAUTHORITY=%s\n' "$DISPLAY" "$XAUTHORITY"
```

The tested configuration used X11 capture. Wayland, KWin, and portal capture
are disabled in this repository's minimal build.

## Input Does Not Work

Confirm `/dev/uinput` exists and is writable by the Sunshine session. JetPack 7
systems missing the module can use
[jetson-uinput-module](https://github.com/ThatOneGuyGreggers/jetson-uinput-module).
