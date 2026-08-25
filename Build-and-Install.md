# Build and Install

## 1. Install Dependencies

```bash
sudo apt update
sudo apt install -y \
  build-essential cmake curl git make ninja-build pkg-config xz-utils \
  python3 python3-jinja2 python3-setuptools \
  libcap-dev libcurl4-openssl-dev libdrm-dev libevdev-dev \
  libglib2.0-dev libicu-dev libminiupnpc-dev libnuma-dev libopus-dev \
  libpulse-dev libssl-dev libsystemd-dev libudev-dev libva-dev \
  libx11-dev libxcb1-dev libxcb-shm0-dev libxcb-xfixes0-dev \
  libxfixes-dev libxrandr-dev libxtst-dev systemd udev
```

## 2. Confirm Jetson APIs

```bash
test -e /dev/v4l2-nvenc
test -d /usr/src/jetson_multimedia_api
```

Both commands must succeed.

## 3. Build

```bash
git clone https://github.com/ThatOneGuyGreggers/sunshine-jetson.git
cd sunshine-jetson
./scripts/build.sh
```

The script pins all tested commits. It downloads an isolated ARM64 Node.js 22
toolchain when the system Node.js is older than version 20.

To use another build location or job count:

```bash
WORK_DIR=/var/tmp/sunshine-jetson JOBS=8 ./scripts/build.sh
```

Use the same `WORK_DIR` for every following command.

## 4. Probe Before Installation

Run this from the graphical session so `DISPLAY` and `XAUTHORITY` are available:

```bash
./scripts/probe.sh
```

The script temporarily stops the installed Sunshine user service, starts the
new binary without retaining state, checks both encoder results, and restores
the previous service through an exit trap.

## 5. Install

```bash
./scripts/install.sh
```

The installer:

- Preserves the existing binary as `/usr/bin/sunshine.pre-jetson` once.
- Installs libnvmpi to `/usr/local/lib`.
- Installs Sunshine and its assets under `/usr`.
- Applies `cap_sys_admin,cap_sys_nice+p` to Sunshine.
- Reloads udev and restarts the user service.

User configuration and Moonlight pairing state are not removed.
