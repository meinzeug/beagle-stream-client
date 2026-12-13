# BeagleStream Client Phase A Build

This fork keeps upstream Moonlight-Qt behavior when `/etc/beagle/enrollment.conf`
is missing. Beagle allocation, token-as-PIN pairing and WireGuard peer activation
are only used when enrollment config is present and valid.

## Ubuntu 24.04 build host

Install the build prerequisites used for the Phase A verification build:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential git qmake6-bin qt5-qmake qtbase5-dev qtbase5-dev-tools \
  qtdeclarative5-dev qtquickcontrols2-5-dev qml-module-qtquick2 \
  qml-module-qtquick-controls2 qml-module-qtquick-layouts \
  qml-module-qtquick-window2 qml-module-qtgraphicaleffects \
  libqt5svg5-dev libsdl2-dev libsdl2-ttf-dev libssl-dev libopus-dev \
  libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libavfilter-dev \
  libva-dev libvdpau-dev libdrm-dev libx11-dev libxrandr-dev libxss-dev \
  libegl1-mesa-dev libgl1-mesa-dev libwayland-dev wayland-protocols imagemagick
```

Initialize upstream submodules:

```bash
git submodule update --init --recursive
```

## Beagle build

```bash
mkdir -p build/beagle-check
cd build/beagle-check
qmake ../../moonlight-qt.pro
make -j"$(nproc)"
```

Runtime enrollment is read from `/etc/beagle/enrollment.conf`. The enrollment
token is sent only as the `X-Beagle-Token` HTTP header and must not be committed.

## Release AppImage

A push to `beagle/phase-a` builds the Linux AppImage. Beagle OS uses the
following download URL and the accompanying `SHA256SUMS` by default.

```text
https://github.com/meinzeug/beagle-stream-client/releases/latest/download/BeagleStream-latest-x86_64.AppImage
```

The release workflow targets the full build commit and verifies the remote
`beagle-v0.1.0-<short-sha>` tag. A pre-existing tag pointing elsewhere
stops publication before any assets are replaced. When auditing earlier
releases, compare the tag with the source commit in the build log and check
the downloaded asset against `SHA256SUMS`.
