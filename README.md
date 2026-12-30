<p align="center">
  <img src="assets/ultralog-banner.png" width="700" alt="G7WFC UltraLog">
</p>

**A free amateur radio logbook, created by a radio amateur for radio amateurs.**

Developed by **Richard Smith (G7WFC)**.

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-EBB600?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/RealTrueDeviL/UltraLog/releases/latest/download/UltraLog-Setup.exe)
![Windows Downloads](https://img.shields.io/github/downloads/RealTrueDeviL/UltraLog/latest/UltraLog-Setup.exe?style=for-the-badge&label=Windows%20Downloads&color=0078D4&displayAssetName=false)

**Public Beta · Freeware**

[📖 User Guide](USER_GUIDE.md)

[Latest release](https://github.com/RealTrueDeviL/UltraLog/releases/latest) · [Release notes](CHANGELOG.md) · [Report an issue or suggest a feature](https://github.com/RealTrueDeviL/UltraLog/issues) · [Discord community](https://discord.gg/FTeF6kZw)

---

## About

UltraLog is a dedicated amateur radio logbook designed for everyday operating, DXing and contest logging. It brings contact management, awards tracking, DX Cluster spots and useful station tools together in a modern, customisable application.

Use UltraLog with compatible external radio-control software or log contacts manually without a connected radio. UltraLog is completely free for personal and amateur radio club use, with no subscriptions, evaluation timer or paid features.

## Features

### QSO logging

![UltraLog Standard logging](assets/logbook-entry.png)

- Standard and compact Contest logging modes.
- Automatic UTC timestamps, keyboard-friendly entry and previous QSO lookup.
- Automatic callsign detail lookup from your selected logbook and configured online services.
- Multiple logbooks, optional operator profiles and station information.
- Contest presets, sent and received exchanges, and supported serial numbering.
- ADIF and CSV import/export, with backup and recovery tools.

### Log Viewer

![UltraLog Log Viewer](assets/log-viewer.png)

Search, sort, inspect and edit your contacts, with adjustable table sizes, rearrangeable columns and colour-coded DXCC status. A separate Last 10 window provides quick access to your most recent QSOs.

### Radio connectivity and digital modes

| Radio software | Compatibility |
|---|---|
| OmniRig 1.x | Two radio slots |
| OmniRig 2.x | Four radio slots |
| Ham Radio Deluxe Rig Control | Experimental integration |
| Manual | No radio-control software required |

- Read frequency and mode from compatible external radio-control software, with automatic band selection.
- Select radios using configurable names.
- Tune to supported DX Cluster and BandMap spots.
- Receive logged QSOs from WSJT-X and JTDX over UDP, with duplicate detection and a pending-contact inbox.

UltraLog is a logbook, not a CAT engine or digital-mode decoder. Configure physical radio connections in your chosen external software.

### DX Cluster

![UltraLog DX Cluster](assets/cluster.png)

- Connect to DXSpider-compatible clusters using included presets or custom servers.
- Filter spots by band, mode, callsign and DXCC status.
- Identify worked, unworked and confirmed entities through status colours.
- Select spots to tune your radio through supported external software.
- Submit spots manually or optionally after saving a QSO.

### Interactive BandMap

<table>
  <tr>
    <td width="30%" valign="top">
      <a href="assets/bandmap.png"><img src="assets/bandmap.png" width="245" alt="UltraLog interactive BandMap"></a>
    </td>
    <td valign="top">
      <p>View DX Cluster spots directly on a graphical frequency scale.</p>
      <ul>
        <li>Select a band or follow your selected radio's frequency.</li>
        <li>Click a spot to tune through compatible radio-control software.</li>
        <li>View spot comments and DXCC status colours.</li>
        <li>Filter by mode and callsign.</li>
        <li>Adjust frequency ranges, zoom and spot age.</li>
        <li>Choose between overlapping spots.</li>
      </ul>
      <p>Useful for DX hunting, monitoring band activity and identifying stations you have yet to work.</p>
    </td>
  </tr>
</table>

### Awards Centre and DXCC

![UltraLog Awards Centre](assets/award-centre.png)

Track your progress towards 23 awards and award variants, with worked, confirmed and credited progress shown separately.

| Award category | Supported trackers |
|---|---|
| DXCC | DXCC, Five-Band DXCC, DXCC Challenge |
| United States | WAS, Five-Band WAS, Triple Play WAS, US counties |
| Continents, zones and prefixes | WAC, WAZ, WPX |
| Grids and islands | VUCC, IOTA |
| Europe and Britain | WAE, WAB, RSGB Foundation HF, IARU Region 1 and 28 MHz variant |
| Parks and summits | POTA, SOTA, WWFF |
| Regional awards | DLD/DOK, JCC, JCG |

- Choose which awards to track and view contributing contacts and next targets.
- Filter progress by station, band and mode.
- Manage award references and supported downloads or manual imports.
- Record personal award achievements and grants.
- View DXCC entities and band/mode breakdowns, including worked and confirmed status.
- Import supported eQSL and QRZ confirmation data, or check confirmations with the QRZ Logbook API.

Award calculations are local progress aids, not official award credit or proof of eligibility.

### Callsign lookup and station tools

- QRZ.com, HamQTH and QRZCQ callsign lookup, subject to account and service availability.
- QRZCQ QSO uploads.
- Propagation monitoring with PSKReporter, band activity, solar and space weather information.
- MUF, D-region absorption and aurora imagery.
- Local weather, station maps and weather-based VHF/UHF tropo indications.
- Customisable external application launcher.
- Optional Discord Rich Presence.

### Personalisation and shared logging

- System, Dark and Light themes, with a custom theme editor.
- Resizable windows, remembered positions and window snapping.
- Optional operator profiles, separate operator settings and access permissions.
- Shared logbooks over a local network (Beta).
- Diagnostics and exportable support reports.

## System requirements

| Requirement | Details |
|---|---|
| Operating system | Windows 10 or 11, 64-bit |
| Python | Included with the packaged application |
| Internet | Required for online services, reference downloads, DX Cluster and weather/propagation feeds |
| Radio connectivity | Optional; separately installed OmniRig or HRD Rig Control |
| Digital-mode logging | Optional; separately configured WSJT-X or JTDX |

Basic manual logging works offline. Formal minimum CPU, memory and storage requirements have not yet been established.

## Download and install

1. [Download UltraLog-Setup.exe](https://github.com/RealTrueDeviL/UltraLog/releases/latest/download/UltraLog-Setup.exe).
2. Run the installer, review and accept the freeware licence, then follow the installation options.
3. Start **G7WFC UltraLog Public Beta** from the Start menu or desktop shortcut.

The default installation folder is `C:\Program Files\UltraLog`. Choose **Custom** to select another location. Installation, updates and removal may require administrator permission; normal logging does not.

The installer downloads and verifies the application package automatically. You do not need to download the ZIP, updater metadata or third-party source archives to install UltraLog.

> **Windows security notice:** The installer is currently unsigned, so Windows may display an unknown-publisher warning. Download only from this official repository. Investigate unexpected security detections rather than bypassing protection.

## Getting started

1. Create or select a logbook.
2. Enter your station information in Settings.
3. Select Manual or configure your preferred external radio-control software under Radio Connectivity.
4. Enter a callsign and contact details, then log your first QSO.

See the [User Guide](USER_GUIDE.md) for more information.

## Updates and data

Use the official installer/updater to obtain new versions. Your logbooks and settings are stored separately from the application at:

```text
%LOCALAPPDATA%\UltraLog\InstalledPT
```

Uninstalling UltraLog preserves user data. Always maintain independent backups of your important logbooks and settings before updates, imports or major changes.

## Public Beta

UltraLog is under active development. Feedback from real-world operating is welcomed.

- HRD live interoperability and shared network logbooks need further real-world testing.
- Specialist award calculations may require additional evidence or references and should be verified against issuer rules.
- Contest entry does not include full contest scoring or Cabrillo export.
- External services may require accounts, subscriptions or separate permissions.
- UltraLog does not decode FT8/FT4 or synchronise the Windows system clock.

## Support and feedback

Found a bug or have an idea for a new feature?

- [GitHub Issues](https://github.com/RealTrueDeviL/UltraLog/issues)
- [Discord community](https://discord.gg/FTeF6kZw)

Please include your UltraLog version, Windows version, a description of the problem, steps to reproduce it and relevant screenshots or error messages. Remove credentials, private logbook records and personal information before sharing.

## Support Development

UltraLog is completely free to download and use. If you enjoy using it and would like to support its continued development, voluntary contributions are always appreciated.

[![Support Development](https://img.shields.io/badge/Support%20Development-PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/truedevil)

Contributions are entirely optional and do not unlock paid features or entitlements to future updates.

## Licence

UltraLog is proprietary freeware, free for personal and amateur radio club use.

Read the [Public Beta Freeware Licence](LICENSE.txt) and [third-party notices](THIRD_PARTY_NOTICES). Corresponding Qt/PySide/Shiboken source archives are available with the release downloads. UltraLog's proprietary application source is not distributed.

Developed and published by **Richard Smith (G7WFC)**. Copyright © 2026 Richard Smith (G7WFC). All rights reserved.

[QRZ – G7WFC](https://www.qrz.com/db/G7WFC)

## Other software

[**TrueDeviL's Embed Maker**](https://github.com/RealTrueDeviL/Embed-Maker) – Create Discord messages, classic embeds and Components V2 announcements.
