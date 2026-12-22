<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="Encaje icon">
</p>
<h1 align="center">Encaje</h1>
<p align="center">Your Mac windows, in the zones you draw.</p>
<p align="center"><strong>English</strong> &nbsp; <a href="README.es.md">Español</a></p>
<p align="center">
  <a href="https://github.com/StevenACZ/Encaje/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/Encaje?label=release&color=2563eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 or later">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="MIT license"></a>
  <a href="https://github.com/StevenACZ/Encaje"><img src="https://img.shields.io/github/stars/StevenACZ/Encaje?label=stars&color=f59e0b" alt="GitHub stars"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/Encaje/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac"></a>
  <a href="https://encaje.stevenacz.com/"><img src="https://img.shields.io/badge/Website-4b5563?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="760" alt="Four windows moving into their zones with Encaje shortcuts">
</p>

## Features

- **Draw your zones:** drag on a grid to choose where each window goes, or set exact cells.
- **Your shortcuts:** combine Command, Option, Control and Shift with any key.
- **Several displays:** repeat a shortcut and the window continues on the next display.
- **Workspaces:** save where your windows are and put the open ones back in place.
- **Smooth movement:** windows glide into place in about a fifth of a second. You can turn it off.
- **Pause or exclude apps** when you need those keys for something else.
- **English and Spanish:** follows your system language, or pick one in Preferences.

### Default shortcuts

| Shortcut | Zone |
| --- | --- |
| `Shift + Q`, `W`, `E` | Upper left, upper area, upper right |
| `Shift + A`, `S`, `D` | Left, maximize, right |
| `Shift + Z`, `X`, `C` | Lower left, lower area, lower right |

> [!IMPORTANT]
> While Encaje is on, these shortcuts replace the matching capital letters: Shift + Q moves a window instead of typing Q. Change them, pause Encaje or exclude the apps where you need those keys.

## Install

You need an Apple Silicon Mac (M1 or later) with macOS 14 or later.

**Download:** get the DMG from the [latest release](https://github.com/StevenACZ/Encaje/releases/latest), open it and drag Encaje to Applications. It is signed and notarized.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask encaje
```

Encaje looks for new versions on GitHub every 30 minutes and when your Mac wakes. You install them with one click, and you can turn the check off in Preferences.

## Permissions

- **Accessibility:** to move windows and listen to your shortcuts. A guide takes you there the first time.
- It never asks for Screen Recording, Microphone, Full Disk Access or Automation.

## Privacy

No analytics and no account. Your zones, names and settings stay on your Mac. The only connection is the update check on GitHub.

## Build from source

You need Swift 6.

```sh
git clone https://github.com/StevenACZ/Encaje.git
cd Encaje
swift test
swift build -c release --product Encaje
```

`make install-dev` installs a signed copy in `/Applications` and needs an Apple Development identity.

## Learn more

- [Zones, displays and workspaces](docs/guide.md)
- [Development guide](docs/development.md)
- [Validation](docs/validation.md)
- [Release checklist](docs/releasing.md)
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## License

[MIT](LICENSE)

See [third-party notices](THIRD_PARTY_NOTICES.md) for Sparkle and the adapted update driver.
