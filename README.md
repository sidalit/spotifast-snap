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

Playback needs Spotify Premium. Register Spotifast in the [Spotify developer dashboard](https://developer.spotify.com/dashboard) with the redirect URI `http://127.0.0.1:8989/login` and **Web API** ticked, paste the Client ID into Spotifast and sign in through your browser. Upstream's [getting started guide](https://spotifast.rocks/getting-started/) has the steps.

Control the running app from a terminal, for example `spotifast play-pause`, `spotifast next` or `spotifast now-playing`. See `spotifast --help` for all commands.

## Configure

Manage your account, playback, appearance and start at login in the app. There are no `snap set` options.

| Data | Location |
| --- | --- |
| Settings, skins, themes and MilkDrop presets | `~/snap/spotifast/current/.config/spotifast/` |
| Session, history, logs and Soloist | `~/snap/spotifast/common/.local/state/spotifast/` |
| Audio, artwork and lyrics caches | `~/snap/spotifast/common/.cache/spotifast/` |

Spotify sign-ins, a proxy password and a Soloist key are kept in your desktop keyring through the `password-manager-service` connection.

| Optional access | Command |
| --- | --- |
| Local music files on removable storage | `sudo snap connect spotifast:removable-media` |

## Limitations

- Without a desktop keyring and the `password-manager-service` connection, sign-ins last for the current session only.
- Audio uses the desktop's PulseAudio service, including PipeWire's PulseAudio compatibility service, with the cookie in `~/.config/pulse/cookie`.
- Spotifast's equalizer and visualizers cannot follow Spotify's optional Soloist player: that route needs direct PipeWire access, which this snap does not request.
- Local files in hidden folders directly under your home directory are not accessible.
- Following the Omarchy desktop theme is unavailable. Settings from a native installation are not imported automatically.
- Updates come through `snap refresh spotifast`; the upstream updater recognizes Snap installations. Turn off **Automatic update checks** in the app to stop its daily GitHub check.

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
