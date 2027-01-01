🚀 GeoSnap

Advanced Geolocation, Device Information & Camera Capture Tool

<p align="center">
  <img src="banner.png" alt="GeoSnap Banner" width="100%">
</p><p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-8B7CFF?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Termux-55C7E8?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/python-3.6%2B-blue?style=flat-square" alt="Python">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
</p>---

📖 Table of Contents

- "About" (#about)
- "Features" (#features)
- "Interface Themes" (#interface-themes)
- "Data Collection" (#data-collection)
- "Supported Platforms" (#supported-platforms)
- "Requirements" (#requirements)
- "Installation" (#installation)
- "Usage" (#usage)
- "Command-Line Arguments" (#command-line-arguments)
- "Tunnel Configuration" (#tunnel-configuration)
- "Project Structure" (#project-structure)
- "Privacy & Security" (#privacy--security)
- "Credits" (#credits)
- "Contributing" (#contributing)
- "License" (#license)

---

About

GeoSnap is a cross-platform geolocation and device diagnostics toolkit designed for Linux and Android (Termux).

The project combines geolocation lookup, device information analysis, browser fingerprinting, camera capture and tunneling capabilities into a unified command-line interface.

GeoSnap brings together concepts inspired by several existing open-source projects:

- Seeker — geolocation functionality and interactive CLI.
- SayCheese — browser camera integration.
- IP-Tracer — IP-based geolocation and network information.

The goal is to provide a single toolkit with multiple interface themes, database storage, automated configuration and support for different operating environments.

---

Features

Geolocation

- GPS coordinates through the browser Geolocation API.
- Location accuracy information.
- IP-based geolocation fallback.
- Country, city and region information.
- ISP, organization and ASN information.
- Timezone detection.

Device Information

- Operating system detection.
- Browser and platform identification.
- User-Agent analysis.
- Browser language information.
- HTTP header inspection.
- Device and session information.

Browser Fingerprinting

- Optional browser identification.
- Unique visitor session identifiers.
- Browser environment analysis.
- FingerprintJS integration.

Camera Capture

- Browser-based camera interface.
- Camera permission handling.
- Front and rear camera selection (where supported).
- Image preview and user-initiated capture.

Interface & Management

- Five predefined interface themes.
- Interactive command-line menu.
- SQLite database storage.
- Automatic dependency detection.
- Port cleanup on shutdown.
- External tunnel integration.

Tunnel Support

Supported providers:

- Ngrok
- Serveo
- Bore
- Cloudflare Tunnel

---

Interface Themes

GeoSnap provides five interface themes for different demonstration scenarios.

#| Theme| Interface Name| Description
01| Dating| Vibe| Location-based dating interface
02| GPS Tracker| Find My Device| Device location interface
03| Weather| WeatherNow| Local weather interface
04| Social| Social Login| Demonstration login interface
05| Delivery| TrackParcel| Parcel tracking interface

Themes customize the appearance of the browser interface while retaining the same core functionality.

---

Data Collection

GeoSnap can process several categories of information during an authorized session.

Browser Geolocation

Obtained through the browser Geolocation API after the visitor grants permission:

- Latitude
- Longitude
- Location accuracy
- Geolocation availability

IP Geolocation

Obtained through the configured IP geolocation provider:

- Country
- City
- Region
- Approximate coordinates
- ISP
- Organization
- Autonomous System Number (ASN)
- Timezone
- VPN, proxy and hosting indicators (where supported)

Note: IP-based geolocation provides approximate location information and cannot reliably determine an exact physical address.

Browser & Device Information

- User-Agent
- Browser name and version
- Operating system
- Device platform
- Browser language
- HTTP headers
- Screen dimensions
- Browser capabilities

Camera Information

Camera functionality uses the browser's native permission system.

- Camera availability
- Camera selection
- Image preview
- User-initiated photo capture

Camera access requires explicit permission from the visitor.

---

Supported Platforms

Linux

GeoSnap is designed to work on common Linux distributions:

- Debian
- Ubuntu
- Kali Linux
- Arch Linux
- Other compatible distributions

Android / Termux

GeoSnap can also run directly on Android using Termux.

Required packages can be installed through the Termux package manager.

---

Requirements

Required Dependencies

Dependency| Description
Python 3.6+| Runtime environment
Flask| Web server framework
Werkzeug| Web application utilities
Requests| HTTP requests
Psutil| Process and system information

Optional Dependencies

Dependency| Purpose
Ngrok| External tunneling
Cloudflared| Cloudflare Tunnel
Bore| TCP tunneling
OpenSSH| Serveo connection

---

Installation

Linux

Update the package manager and install the required dependencies:

sudo apt update
sudo apt install python3 python3-pip git

Clone the repository:

git clone https://github.com/LeadRider/GeoSnap.git
cd GeoSnap

Install Python dependencies:

pip install -r requirements.txt

Android / Termux

Update Termux packages:

pkg update && pkg upgrade

Install the required packages:

pkg install python git openssh

Clone the repository:

git clone https://github.com/LeadRider/GeoSnap.git
cd GeoSnap

Install Python dependencies:

pip install -r requirements.txt

---

Usage

Start GeoSnap

Launch the application using the default configuration:

python3 geosnap.py

When started without arguments, the interactive menu allows you to configure:

1. Interface theme.
2. Tunnel provider.
3. Server configuration.

Specify a Port

python3 geosnap.py -p 8080

Select a Theme

python3 geosnap.py --theme dating

Available themes:

dating
gps
weather
social
delivery

Start with Ngrok

python3 geosnap.py --tunnel ngrok --token YOUR_TOKEN

Display Version

python3 geosnap.py -v

---

Command-Line Arguments

Argument| Description
"-p, --port"| Specify the web server port
"-v, --version"| Display application version
"--tunnel"| Select a tunnel provider
"--token"| Authentication token for supported providers
"--subdomain"| Specify a Bore subdomain
"--theme"| Select an interface theme

Default port: "5000"

Supported tunnel providers:

ngrok
serveo
bore
cloudflare

---

Tunnel Configuration

GeoSnap supports several external tunneling solutions.

Ngrok

Install Ngrok and configure your authentication token:

ngrok config add-authtoken YOUR_TOKEN

Start the tunnel:

ngrok http 5000

Cloudflare Tunnel

cloudflared tunnel --url http://localhost:5000

Bore

bore local 5000 --to bore.pub

Serveo

ssh -R 80:localhost:5000 serveo.net

Tunnel availability depends on the provider, network configuration and authentication requirements.

---

Project Structure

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

Main Components

Component| Description
"geosnap.py"| Main application entry point
"requirements.txt"| Python dependencies
"templates/"| Browser interface templates
"captures/"| Storage directory for authorized captures
"geosnap.db"| SQLite database
"LICENSE"| Project license

---

Privacy & Security

GeoSnap is intended for educational demonstrations, personal diagnostics and authorized security testing.

The following principles apply:

- Geolocation access requires explicit browser permission.
- Camera access requires explicit browser permission.
- Visitors must be informed about information collection.
- IP-based location is approximate.
- Sensitive credentials must not be collected.
- Stored information should be protected from unauthorized access.
- Data should only be retained for legitimate purposes.
- External tunnels should only expose authorized test environments.

Do not use GeoSnap against systems or individuals without appropriate authorization and consent.

---

Credits

GeoSnap was inspired by the following open-source projects:

Project| Author| Inspiration
"Seeker" (https://github.com/thewhiteh4t/seeker)| thewhiteh4t| Geolocation functionality
"SayCheese" (https://github.com/hangetzzu/saycheese)| hangetzzu| Camera interface
"IP-Tracer" (https://github.com/rajkumardusad/IP-Tracer)| rajkumardusad| IP geolocation

The original projects retain their respective copyrights and licenses.

---

Contributing

Contributions, suggestions and bug reports are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a Pull Request.

For bug reports and feature requests, use the GitHub Issues section.

---

License

GeoSnap is distributed under the MIT License.

See the "LICENSE" (LICENSE) file for the full license text.

---

Author

LeadRider

- GitHub: "@LeadRider" (https://github.com/LeadRider)
- Repository: "GeoSnap" (https://github.com/LeadRider/GeoSnap)

---

<p align="center">
  <strong>GeoSnap</strong>
  <br>
  <sub>Geolocation · Device Insights · Camera Capture</sub>
  <br><br>
  Made with 💜 by <a href="https://github.com/LeadRider">LeadRider</a>
</p>
