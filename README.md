# GeoSnap

**Advanced Geolocation, Device Information & Camera Capture Tool**

<p align="center">
  <img src="banner.png" alt="GeoSnap Banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-green?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Termux-blue?style=flat-square" alt="Linux and Termux">
  <img src="https://img.shields.io/badge/license-MIT-red?style=flat-square" alt="MIT License">
</p>

---

## Contents

- [About](#about)
- [Features](#features)
- [Credits & Inspiration](#credits--inspiration)
- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#usage)
- [Available Themes](#available-themes)
- [Data Collection](#data-collection)
- [Tunnel Setup](#tunnel-setup)
- [Project Structure](#project-structure)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)
- [Quick Start](#quick-start)

---

## About

GeoSnap is a geolocation and device information toolkit for Linux and Android (Termux).

It combines geolocation lookup, device information analysis, browser fingerprinting and camera functionality in one application with an interactive CLI interface.

GeoSnap is inspired by three open-source projects:

- [Seeker](https://github.com/thewhiteh4t/seeker) — geolocation gathering and interactive CLI.
- [SayCheese](https://github.com/hangetzzu/saycheese) — browser camera integration.
- [IP-Tracer](https://github.com/rajkumardusad/IP-Tracer) — IP geolocation and device information.

The project extends these concepts with additional functionality:

- Multiple interface themes.
- Browser fingerprinting.
- SQLite database storage.
- Automatic port cleanup.
- Cross-platform compatibility.
- Interactive configuration menu.
- External tunnel support.

## Features

### Geolocation

- GPS coordinates through the browser Geolocation API (with user permission).
- IP-based geolocation fallback.
- Location accuracy information.
- Country, city and region detection.

### Camera Capture

- Browser-based camera interface.
- Camera preview and image capture.
- Overlay interface.
- User permission handling.

### Device Information

- Operating system detection.
- Browser and platform identification.
- Device type detection.
- User-Agent analysis.
- HTTP header inspection.
- Browser language information.

### Browser Fingerprinting

- FingerprintJS integration.
- Unique visitor identification.
- Browser environment analysis.

### Interface & Management

- 5 interface themes.
- Interactive CLI menu.
- SQLite database.
- Automatic dependency detection.
- Automatic port cleanup on exit.

### Tunnel Support

- Ngrok
- Serveo
- Bore
- Cloudflare Tunnel

### Platform Support

- Linux
- Android (Termux)

## Credits & Inspiration

GeoSnap is inspired by the following open-source projects:

| Project | Description |
| --- | --- |
| [Seeker](https://github.com/thewhiteh4t/seeker) | Geolocation gathering and interactive CLI |
| [SayCheese](https://github.com/hangetzzu/saycheese) | Camera capture technique and interface |
| [IP-Tracer](https://github.com/rajkumardusad/IP-Tracer) | IP geolocation and device information |

GeoSnap combines and extends these ideas with additional functionality, including multiple themes, browser fingerprinting, database storage, port management and cross-platform support.

## Installation

### Linux

**1. Update packages and install dependencies**

```bash
sudo apt update
sudo apt install python3 python3-pip git
```

**2. Clone the repository**

```bash
git clone https://github.com/LeadRider/GeoSnap.git
cd GeoSnap
```

**3. Install Python dependencies**

```bash
pip install -r requirements.txt
```

### Android / Termux

**1. Update packages**

```bash
pkg update && pkg upgrade
```

**2. Install required packages**

```bash
pkg install python git
```

**3. Clone the repository**

```bash
git clone https://github.com/LeadRider/GeoSnap.git
cd GeoSnap
```

**4. Install Python dependencies**

```bash
pip install -r requirements.txt
```

## Requirements

### Python Dependencies

| Package | Purpose |
| --- | --- |
| Python 3.6+ | Runtime |
| Flask | Web server |
| Werkzeug | Web application utilities |
| Requests | HTTP requests |
| Psutil | Process management |

### Optional Dependencies

| Package | Purpose |
| --- | --- |
| Ngrok | External tunneling |
| Cloudflared | Cloudflare Tunnel |
| Bore | TCP tunneling |
| OpenSSH | Serveo connection |

## Usage

### Basic Usage

Start GeoSnap with the default configuration:

```bash
python3 geosnap.py -p 5000
```

### Command Examples

**Specify a custom port**

```bash
python3 geosnap.py -p 8080
```

**Start with Ngrok**

```bash
python3 geosnap.py --tunnel ngrok --token YOUR_TOKEN
```

**Select a theme**

```bash
python3 geosnap.py --theme dating
```

**Display version**

```bash
python3 geosnap.py -v
```

### Command-Line Arguments

| Argument | Description |
| --- | --- |
| `-p`, `--port` | Web server port (default: `5000`) |
| `-v`, `--version` | Display version and exit |
| `--tunnel` | Select tunnel provider |
| `--token` | Authentication token for supported providers |
| `--subdomain` | Subdomain for Bore |
| `--theme` | Select interface theme |

Supported tunnel providers:

- `ngrok`
- `serveo`
- `bore`
- `cloudflare`

### Interactive Menu

When GeoSnap starts without additional arguments, the interactive menu allows you to configure:

1. Theme selection.
2. Tunnel selection.
3. Server configuration.

## Available Themes

GeoSnap includes five interface themes:

1. **Dating Site — Vibe** — Location-based dating interface.
2. **GPS Tracker — Find My Device** — Device location interface.
3. **Weather Forecast — WeatherNow** — Local weather interface.
4. **Social Login** — Social-style demonstration interface.
5. **Delivery Service — TrackParcel** — Parcel tracking interface.

## Data Collection

GeoSnap processes several categories of information during an authorized session.

### Browser API

Information available through browser APIs:

- GPS coordinates (latitude and longitude).
- Location accuracy.
- Browser fingerprint.
- User-Agent.
- Browser and operating system.
- Device platform.
- HTTP headers.
- Accept-Language.
- Sec-CH-UA.

### IP Address

Information available through IP geolocation:

- Country.
- City and region.
- Approximate latitude and longitude.
- ISP and organization.
- Autonomous System (AS).
- Timezone.
- Mobile, proxy and hosting indicators (where supported).

### User Input

For consent-based demonstrations and test data:

- Name.
- Username.
- Email.
- Date of birth.
- Profile information.
- Profile photo.

Do not collect real account passwords or sensitive credentials.

## Tunnel Setup

GeoSnap supports several tunneling providers.

### Ngrok

Get an authentication token from [ngrok.com](https://ngrok.com).

Configure the token:

```bash
ngrok config add-authtoken YOUR_TOKEN
```

Start the tunnel:

```bash
ngrok http 5000
```

### Serveo

```bash
ssh -R 80:localhost:5000 serveo.net
```

### Bore

```bash
bore local 5000 --to bore.pub
```

### Cloudflare Tunnel

```bash
cloudflared tunnel --url http://localhost:5000
```

## Project Structure

```text
GeoSnap/
├── geosnap.py
├── requirements.txt
├── README.md
├── templates/
│   ├── dating.html
│   ├── gps.html
│   ├── weather.html
│   ├── social.html
│   ├── delivery.html
│   ├── login.html
│   ├── register.html
│   ├── profile.html
│   └── index.html
├── captures/
├── geosnap.db
└── LICENSE
```

### Main Components

- `geosnap.py` — main application.
- `requirements.txt` — Python dependencies.
- `templates/` — HTML interface templates.
- `captures/` — capture storage.
- `geosnap.db` — SQLite database.
- `README.md` — project documentation.

## Disclaimer

GeoSnap is intended for educational purposes, personal diagnostics and authorized security testing.

- Use the application only with appropriate authorization.
- GPS access requires explicit browser permission.
- Camera access requires explicit browser permission.
- Visitors must be informed about data collection.
- Do not collect real passwords or sensitive credentials.
- Protect stored information against unauthorized access.

The author is not responsible for misuse of this software.

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a Pull Request.

## License

GeoSnap is distributed under the MIT License.

See the [LICENSE](LICENSE) file for details.

## Contact

- **Author:** LeadRider
- **Project:** GeoSnap
- **GitHub:** [LeadRider/GeoSnap](https://github.com/LeadRider/GeoSnap)

## Quick Start

Clone the repository and install dependencies:

```bash
git clone https://github.com/LeadRider/GeoSnap.git
cd GeoSnap
pip install -r requirements.txt
```

Start GeoSnap:

```bash
python3 geosnap.py -p 5000
```

---

<p align="center">
  <strong>GeoSnap</strong><br>
  Advanced Geolocation &amp; Device Insights<br><br>
  Developed by <a href="https://github.com/LeadRider">LeadRider</a>
</p>
