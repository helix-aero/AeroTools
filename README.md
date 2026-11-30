<p align="center">
  <a href="https://helix.aero"><img alt="HELIX AERO" src="docs/images/brand/helix-aero-logotype-O.png" width="96"></a>
</p>

<h1 align="center">AeroTools</h1>

<p align="center">
  <b>Tools for Agisoft Metashape, made by HELIX AERO. Each one is installed on its own.</b>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue"></a>&nbsp;&nbsp;&nbsp;
  <img alt="Metashape Pro 2.x" src="https://img.shields.io/badge/Metashape%20Pro-2.x-green">&nbsp;&nbsp;&nbsp;
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows-lightgrey">
</p>

<table align="center" width="800">
  <tr>
    <td align="left"><a href="https://github.com/helix-aero/AeroTools/archive/refs/heads/main.zip"><img alt="Download latest stable version" src="https://img.shields.io/badge/%E2%AC%87%20Download-latest%20stable%20version-1eca59?style=for-the-badge&labelColor=06241a" width="380"></a></td>
    <td align="right"><a href="https://github.com/helix-aero/AeroTools/archive/refs/heads/dev.zip"><img alt="Download latest dev version" src="https://img.shields.io/badge/%F0%9F%A7%AA%20Download-latest%20dev%20version-ff4fa3?style=for-the-badge&labelColor=3a0a24" width="355"></a></td>
  </tr>
</table>

<p align="center">
  <sub>Dev = the newest changes, still being tested. Stable = the validated version.</sub>
</p>

<p align="center">
  <a href="mailto:info@helix.aero?subject=AeroTools%20commercial%20use"><img alt="Commercial use: contact us" src="https://img.shields.io/badge/%E2%9C%89%20Commercial%20use%3F-Contact%20us-f5a623?style=for-the-badge&labelColor=3d2a07" width="380"></a>
</p>

<p align="center">
  <a href="#tools">Tools</a> · <a href="#install">Install</a> · <a href="#requirements">Requirements</a> · <a href="#commercial-use">Commercial use</a> · <a href="#community-and-support">Community</a> · <a href="docs/DEVELOPMENT.md">Development</a> · <a href="CONTRIBUTING.md">Contributing</a> · <a href="THIRD_PARTY.md">Third-party notices</a>
</p>

We map with drones and we use Metashape every day. AeroTools is the part of our own tooling that we share. It adds an **Aero**
menu to Metashape, with one entry per tool.

![The Aero-GCP panel docked in Metashape](docs/images/aero-gcp/02-panel-overview.png)

<p align="center">
  <a href="https://www.youtube.com/watch?v=0VZGlWiIFQA"><img alt="Watch the Aero-GCP demo video (4 min)" src="docs/images/aero-gcp/08-demo-video.png" width="800"></a>
</p>

## Tools

| Tool | What it does | Documentation |
|---|---|---|
| **Aero-GCP** | Mark ground control points by hand, or let an AI propose the marks and review them. Check the marking, choose the control markers, export a PDF report. | [Aero-GCP guide](docs/tools/aero-gcp.md) |
| **Aero-Space** | Scan a drive for old Metashape projects, then lighten or delete them to free disk space. | [Aero-Space guide](docs/tools/aero-space.md) |
| **Aero-Exports** | Export the orthomosaic and the DEM with short file names, in several formats, pixel sizes and coordinate systems. | [Aero-Exports guide](docs/tools/aero-exports.md) |
| **Aero-L3** | Turn the photos of a DJI Zenmuse L3 into a Metashape chunk ready to align: both lenses, positions with their accuracy, and a starting orientation that keeps the pictures from coming out flipped. | [Aero-L3 guide](docs/tools/aero-l3.md) |
| **Aero-PPK** | Compute precise (PPK) positions for the photos of a DJI Mavic 3 Enterprise flight from a public base station or your own base, see how reliable they are, write them into the chunk (with an Undo) and export a PDF report. | [Aero-PPK guide](docs/tools/aero-ppk.md) |

<table>
  <tr>
    <td width="50%"><a href="docs/tools/aero-space.md"><img alt="Aero-Space lists the heaviest Metashape projects on a drive" src="docs/images/aero-space/01-scan.png"></a></td>
    <td width="50%"><a href="docs/tools/aero-exports.md"><img alt="Aero-Exports writes the ortho and the DEM, including an AutoCAD drawing" src="docs/images/aero-exports/01-window.png"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/tools/aero-l3.md"><img alt="Aero-L3 reads the flights of a DJI Zenmuse L3 mission" src="docs/images/aero-l3/02-flights.png"></a></td>
    <td width="50%"><a href="docs/tools/aero-l3.md"><img alt="Aero-L3 checks the photos before it creates the chunk" src="docs/images/aero-l3/03-checks.png"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/tools/aero-ppk.md"><img alt="Aero-PPK picks a base station near the flight" src="docs/images/aero-ppk/05-base.png"></a></td>
    <td width="50%"><a href="docs/tools/aero-ppk.md"><img alt="Aero-PPK tells how reliable the photo positions are" src="docs/images/aero-ppk/06-result-good.png"></a></td>
  </tr>
</table>

## Install

You need Metashape Pro 2.x on Windows.

1. Click **Download latest stable version** at the top of this page (or **Download latest dev version** to try the newest changes, or clone this repository), and unzip it anywhere you like.
2. Double-click **`CLICK HERE TO INSTALL.bat`** (at the root of the unzipped folder). It installs the **Aero** menu and the code the tools share, and nothing else (a few seconds, about 27 MB).
3. Restart Metashape and open **Aero > Install plugins...**: every tool is listed with an **Install** button. Pick the ones you need; each one downloads only its own files
   (a tool that needs another one brings it, and says so). **Aero-GCP** asks which AI detection you want first (none, light, precise or both).
   Tools can be updated or removed from the same window.

Later, **Aero > Check for updates...** brings the latest version of the installed tools from GitHub (with the list of changes and their size).

The installer copies the core to `%LOCALAPPDATA%\HELIX\AeroToolsApp` (the tools you install later go there too) and writes one small launcher
into `%LOCALAPPDATA%\Agisoft\Metashape Pro\scripts\`. Nothing else is touched.
**Aero > Uninstall Aero...** removes the launcher and the downloaded code (and, if you tick them, your settings and the AI environment);
`install\uninstall_aerotools.bat` removes the launcher without Metashape. A development copy (a folder with `.git`) is used where it is: nothing is copied.

## Requirements

- Windows, and Metashape Pro 2.x. We use it daily with Metashape 2.2.
- An internet connection to install the tools and to update them.
- Disk space: all the tools together take about 60 MB, without the optional AI engines below.
- Aero-GCP, optional AI detection: a separate light Python (ONNX Runtime), about 100 MB, no graphics card needed. A precise engine
  (PyTorch, about 3 GB) and retraining tools (about 3 GB) are optional. Hand marking works without any of them.
  See the [troubleshooting table](docs/tools/aero-gcp.md#troubleshooting) if the detection does not start.

## Commercial use

AeroTools is free for non-commercial use. To use it in a business, you need a commercial license from us, and **we are open to it**:
tell us what you do and what you need. We are also happy to talk about partnerships or about adapting a tool to your workflow.

**[info@helix.aero](mailto:info@helix.aero?subject=AeroTools%20commercial%20use)**

The AI detection models of Aero-GCP are derived from Ultralytics weights, and the Ultralytics terms apply to them
(see [Third-party notices](THIRD_PARTY.md)).

## Status

We use AeroTools on real projects, but only on a few setups so far. Metashape's photo view API is thinly documented, so expect a
few rough edges. The AI detection is recent: we measured it on our own projects, and it works best on the target types it was
trained on.

If something breaks, open an issue and paste the lines from the Log (Settings window). It makes fixing much faster.

## Community and support

<p align="center">
  <a href="https://www.facebook.com/groups/1852563252425052"><img alt="Community and support: HELIX Aero Tools Users (Metashape)" src="https://img.shields.io/badge/%F0%9F%92%AC%20Community%20%26%20Support-HELIX%20Aero%20Tools%20Users%20(Metashape)-1877F2?style=for-the-badge&labelColor=0b3d91" width="760"></a>
</p>

<p align="center">
  <b>Community &amp; Support:</b> chat with other users, ask for updates, report bugs and request features here.<br>
  <sub>Reporting a bug? Please include your Metashape version, your plugin version, the steps to reproduce it, and a screenshot or the log.</sub>
</p>

<p align="center">
  <b>Follow us</b>&nbsp;&nbsp;
  <a href="https://x.com/HELIXAERO"><img alt="X @HELIXAERO" src="https://img.shields.io/badge/X-@HELIXAERO-000000?style=flat-square&logo=x&logoColor=white"></a>
  <a href="https://www.facebook.com/profile.php?id=61595988377946"><img alt="Facebook HELIX AERO" src="https://img.shields.io/badge/Facebook-HELIX%20AERO-1877F2?style=flat-square&logo=facebook&logoColor=white"></a>
  <a href="https://www.instagram.com/helix_aero/"><img alt="Instagram @helix_aero" src="https://img.shields.io/badge/Instagram-@helix__aero-E4405F?style=flat-square&logo=instagram&logoColor=white"></a>
  <a href="https://www.linkedin.com/company/aero-flight-planner-and-fms"><img alt="LinkedIn HELIX AERO" src="https://img.shields.io/badge/LinkedIn-HELIX%20AERO-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://www.youtube.com/@HELIX-AERO"><img alt="YouTube @HELIX-AERO" src="https://img.shields.io/badge/YouTube-@HELIX--AERO-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>
  <a href="https://helix.aero"><img alt="helix.aero" src="https://img.shields.io/badge/Web-helix.aero-1eca59?style=flat-square"></a>
</p>

## Development

Issues, ideas and pull requests are welcome.

- Fork the repository, work on a branch, and open a pull request against `dev`.
- Code runs in Metashape's embedded Python 3.9 with PySide2, and also under PySide6. No extra dependency, please.
- Run the tests with `python -m pytest tests -q`. They do not need Metashape.
- By sending a pull request you agree that your contribution is released under the same license, and that HELIX AERO may also offer it under other terms, including commercial ones.
- More details in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Copyright 2026 HELIX AERO.

The code is open to read, and free to use, modify and share for any non-commercial purpose: personal use, study,
research, teaching, hobby projects, non-profit organizations. [Commercial use](#commercial-use) needs a separate license from us.
The base AI models (`models/checker.pt`, `models/spray.pt`, "Aero V1.0") are derived from Ultralytics weights: see
[Third-party notices](THIRD_PARTY.md).

---

<p align="center">
  <img alt="HELIX AERO drone" src="docs/images/brand/helix-aero-banner-drone.jpg" width="800">
</p>

<p align="center">
  <a href="https://helix.aero">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo/helix-aero-AERO-blanc-512px.png">
      <img alt="HELIX AERO" src="assets/logo/helix-aero-AERO-degrade-512px.png" width="260">
    </picture>
  </a>
</p>

<h3 align="center">Complex flights made easy</h3>

<p align="center">
  Flight planning for aerial mapping, with drones and crewed aircraft.<br>
  <a href="https://helix.aero"><b>Discover HELIX Flight Planner</b></a>&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;<a href="https://helix.aero"><b>Request a demo</b></a>
</p>

## About HELIX AERO

HELIX AERO is flight planning software for aerial mapping, built by surveyors and engineers in Corsica. We started it from our
own survey work: preparing missions, flying them, and checking the data they produce.

- **HELIX Flight Planner** is a desktop application that turns a polygon into an optimized LiDAR or photogrammetry mission,
  checked before the flight, for drones and crewed aircraft. It calculates on your computer's graphics card, works offline, and
  exports missions for DJI aircraft (MAVLink is coming). It is in early access.
- **HELIX FMS** guides the pilot of a crewed survey aircraft along the planned flight line, on an iPad. It is in beta.

AeroTools, below, is the part of our daily tooling that we share with the Metashape community.

[Discover HELIX Flight Planner →](https://helix.aero)

Contact: François Menassé - info@helix.corsica

---

---

<p align="center">
  <a href="https://helix.aero">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo/helix-aero-AERO-blanc-512px.png">
      <img alt="HELIX AERO" src="assets/logo/helix-aero-AERO-degrade-512px.png" width="200">
    </picture>
  </a>
</p>

<h3 align="center">You mark the control points. Let HELIX plan the flight.</h3>

<p align="center">
  Bring a survey area to a video demo and look at the plan together, or try HELIX Flight Planner free for seven days.<br><br><br>
  <a href="https://helix.aero"><b>Discover HELIX Flight Planner</b></a>&nbsp;&nbsp;&nbsp;&middot;&nbsp;&nbsp;&nbsp;<a href="https://helix.aero"><b>Request a demo</b></a>
</p>
