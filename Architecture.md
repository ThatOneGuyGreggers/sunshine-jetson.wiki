# Architecture

## Why Desktop NVENC Fails

Unmodified Sunshine prefers FFmpeg's desktop `h264_nvenc` and `hevc_nvenc`
encoders. Those encoders use `libnvidia-encode.so.1` and NVIDIA's desktop NVENC
SDK. Jetson does not expose the encoder through that interface.

Jetson provides hardware encoding through its Multimedia API and the
`/dev/v4l2-nvenc` device. GStreamer exposes the same hardware as
`nvv4l2h264enc` and `nvv4l2h265enc`.

## Patched Data Path

```text
Sunshine capture
  -> FFmpeg software frame in YUV420P
  -> h264_nvmpi or hevc_nvmpi
  -> libnvmpi
  -> Jetson Multimedia API / V4L2
  -> /dev/v4l2-nvenc
  -> H.264 or HEVC stream for Moonlight
```

The current patch does not implement zero-copy capture. Sunshine supplies
`AV_PIX_FMT_YUV420P` frames to nvmpi, which uploads them into the Jetson encoder.
The goal of this repository is correct hardware encoding first; a future
DMA-BUF path could reduce memory copies.

## Sunshine Changes

The ARM64-only `jetson` descriptor:

- Is tested before desktop NVENC during automatic encoder selection.
- Uses `h264_nvmpi` for H.264 High profile.
- Uses `hevc_nvmpi` for 8-bit HEVC Main.
- Enables nvmpi's maximum-performance preset.
- Requires a single slice and allows parallel encoding.
- Does not advertise AV1 or 10-bit input formats.

## FFmpeg Changes

Sunshine uses a small static FFmpeg build. The build-deps patch enables nvmpi
and includes only `h264_nvmpi` and `hevc_nvmpi` encoders.

The upstream nvmpi FFmpeg patch loads libnvmpi at runtime with `dlopen`. JetPack
7's JPEG Multimedia API is incompatible with the tested nvmpi JPEG wrappers,
so this project builds libnvmpi without JPEG and removes JPEG symbols from the
mandatory runtime loader set. Video encode symbols remain mandatory.
