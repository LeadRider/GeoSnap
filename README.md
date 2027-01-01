🚀 GeoSnap

<p align="center">
  <img src="banner.png" alt="GeoSnap Banner" width="100%">
</p><h3 align="center">Geolocation · Device Insights · Camera Capture</h3><p align="center">
  <strong>A cross-platform geolocation and device diagnostics toolkit for Linux and Termux.</strong>
</p><p align="center">
  <a href="https://github.com/LeadRider/GeoSnap">
    <img src="https://img.shields.io/badge/version-1.0.0-8B7CFF?style=for-the-badge" alt="Version">
  </a>
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Termux-55C7E8?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/python-3.6%2B-blue?style=for-the-badge" alt="Python">
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-8B7CFF?style=for-the-badge" alt="License">
  </a>
</p><p align="center">
  <i>Lightweight. Interactive. Cross-platform.</i>
</p>---

📖 About

GeoSnap is an interactive geolocation and device diagnostics toolkit designed for Linux and Android (Termux).

The project combines geolocation lookup, browser information analysis, camera capture with explicit user permission, and external tunnel support into one unified command-line interface.

GeoSnap brings together ideas inspired by several open-source projects:

- Seeker — geolocation functionality.
- SayCheese — browser camera integration.
- IP-Tracer — IP-based geolocation.

The result is a unified toolkit with multiple interface themes, an interactive CLI, database storage, and cross-platform support.

✨ Features

Feature| Description
📍 GPS Location| Obtain GPS coordinates with browser permission
🌐 IP Geolocation| Retrieve approximate location using an IP address
📸 Camera Capture| Browser camera access with explicit consent
💻 Device Insights| Collect browser, OS, platform and device information
🆔 Browser Identification| Optional session identification
📋 Header Analysis| Inspect HTTP headers and browser metadata
🎭 Multiple Themes| Five customizable interface themes
🔗 Tunnel Support| Ngrok, Serveo, Bore and Cloudflare Tunnel
🗄️ Database| SQLite-based storage
🖥️ Cross-Platform| Linux and Android via Termux
🔄 Port Management| Automatic port cleanup on shutdown
⚡ Interactive CLI| Simple terminal-based configuration

🎭 Interface Themes

GeoSnap includes five interface themes.

#| Theme| Interface
01| Dating| Vibe — location-based demo
02| GPS Tracker| Find My Device — location interface
03| Weather| WeatherNow — local weather interface
04| Social| Social Login — demonstration interface
05| Delivery| TrackParcel — parcel tracking interface

All themes are designed for demonstration and authorized testing. They do not impersonate services to collect real account credentials.

📊 Data & Diagnostics

GeoSnap can collect the following information during an authorized session.

📍 Browser Geolocation

With explicit browser permission:

- Latitude and longitude
- Location accuracy
- Geolocation availability

🌐 IP Information

Using IP geolocation services:

- Country
- City and region
- Approximate coordinates
- ISP and organization
- ASN information
- Timezone
- VPN, proxy and hosting indicators (where supported)

IP-based location is approximate and should not be treated as an exact physical address.

💻 Device Information

- Operating system
- Browser name and version
- Device platform
- User-Agent
- Browser language
- Screen dimensions
- Available browser capabilities

📸 Camera Capture

Camera functionality uses the browser's native permission system.

- Explicit camera permission
- Front and rear camera selection (where supported)
- Image preview
- User-initiated photo capture

GeoSnap does not silently activate cameras or collect images without the visitor's knowledge.

🖥️ Supported Platforms

<details>
<summary><strong>🐧 Linux</strong></summary>Supported distributions include:

- Debian
- Ubuntu
- Kali Linux
- Arch Linux
- Other compatible distributions

</details><details>
<summary><strong>📱 Android / Termux</strong></summary>GeoSnap can run directly on Android through Termux.

Recommended packages:

- Python
- Git
- OpenSSH (optional)

</details>📦 Installation

Linux

sudo apt update
sudo apt install python3 python3-pip git

git clone https://github.com/LeadRider/GeoSnap.git

cd GeoSnap

pip install -r requirements.txt

Android / Termux

pkg update && pkg upgrade

pkg install python git openssh

git clone https://github.com/LeadRider/GeoSnap.git

cd GeoSnap

pip install -r requirements.txt

📋 Requirements

Required:

- Python 3.6+
- Flask
- Werkzeug
- Requests
- Psutil

Optional:

Dependency| Purpose
Ngrok| External tunnel
Cloudflared| Cloudflare Tunnel
Bore| TCP tunneling
OpenSSH| Serveo connection

🚀 Usage

Basic Startup

python3 geosnap.py

Specify Port

python3 geosnap.py -p 8080

Select Theme

python3 geosnap.py --theme dating

Start with Tunnel

python3 geosnap.py --tunnel ngrok --token YOUR_TOKEN

Display Version

python3 geosnap.py -v

⚙️ Command-Line Arguments

Argument| Description| Default
"-p, --port"| Web server port| "5000"
"-v, --version"| Display version| —
"--tunnel"| Select tunnel provider| —
"--token"| Tunnel authentication token| —
"--subdomain"| Bore subdomain| —
"--theme"| Select interface theme| Interactive

Available Theme Options

dating
gps
weather
social
delivery

🔗 Tunnel Configuration

GeoSnap supports several tunneling solutions.

Ngrok

ngrok config add-authtoken YOUR_TOKEN

ngrok http 5000

Cloudflare Tunnel

cloudflared tunnel --url http://localhost:5000

Bore

bore local 5000 --to bore.pub

Serveo

ssh -R 80:localhost:5000 serveo.net

Tunnel availability depends on the provider, network configuration and authentication requirements.

📁 Project Structure

GeoSnap/
│
├── geosnap.py
├── requirements.txt
├── README.md
├── LICENSE
│
├── templates/
│   ├── index.html
│   ├── dating.html
│   ├── gps.html
│   ├── weather.html
│   ├── social.html
│   ├── delivery.html
│   ├── login.html
│   ├── register.html
│   └── profile.html
│
├── captures/
│
└── geosnap.db

🛡️ Privacy & Security

GeoSnap is intended for educational demonstrations, personal diagnostics and authorized security testing.

Important principles:

- GPS access requires explicit browser permission.
- Camera access requires explicit browser permission.
- Visitors should be informed about collected information.
- IP geolocation is approximate.
- Sensitive credentials must not be collected.
- Data should be stored securely and retained only when necessary.
- Public tunnels should only expose authorized test environments.

📚 Credits & Inspiration

GeoSnap was inspired by these open-source projects:

Project| Contribution
"Seeker" (https://github.com/thewhiteh4t/seeker)| Geolocation concepts
"SayCheese" (https://github.com/hangetzzu/saycheese)| Camera interface concepts
"IP-Tracer" (https://github.com/rajkumardusad/IP-Tracer)| IP information lookup

All original projects retain their respective licenses and copyrights.

🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a Pull Request.

📝 License

GeoSnap is distributed under the MIT License.

See "LICENSE" (LICENSE) for details.

⭐ Support

If you find GeoSnap useful:

- ⭐ Star this repository.
- 🐛 Report bugs through Issues.
- 💡 Suggest new features.
- 🔧 Contribute improvements.

📬 Contact

Author: LeadRider

Project: GeoSnap

Repository: "github.com/LeadRider/GeoSnap" (https://github.com/LeadRider/GeoSnap)

---

<p align="center">
  <strong>GeoSnap</strong>
  <br>
  <sub>Geolocation · Device Insights · Camera Capture</sub>
  <br><br>
  Made with 💜 by <a href="https://github.com/LeadRider">LeadRider</a>
</p>
