<div align="center">

<img src="snap/gui/spotifast.png" alt="Spotifast logo" width="128" />

# Spotifast

**Spotify, native and fast, with Spotify Connect and local playback.**

[![spotifast](https://snapcraft.io/spotifast/badge.svg)](https://snapcraft.io/spotifast)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Spotifast](https://github.com/crmne/spotifast), a lightweight Spotify client with lyrics, a Winamp mini player and MilkDrop visuals.

</div>

---

## Getting Started

<a href="https://snapcraft.io/spotifast"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install spotifast
sudo snap connect spotifast:password-manager-service
spotifast
```

Playback needs Spotify Premium. Follow upstream's [getting started guide](https://spotifast.rocks/getting-started/) to register a Client ID and sign in.

## Configure

There are no `snap set` options; everything is set in the app.
Settings live in `~/snap/spotifast/current/.config/spotifast`, and the session and caches in `~/snap/spotifast/common`.

The `password-manager-service` connection keeps your Spotify sign-in in the desktop keyring. For local music on removable storage:

```bash
sudo snap connect spotifast:removable-media
```

## Limitations

- Without the keyring connection, you sign in again after each session.
- Local files in hidden folders directly under your home directory are not accessible.

## Build

```bash
git clone https://github.com/sidalit/spotifast-snap.git
cd spotifast-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/spotifast-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/crmne/spotifast/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/spotifast-snap/blob/main/LICENSE).
