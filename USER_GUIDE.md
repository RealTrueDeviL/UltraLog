<p align="center">
  <img src="assets/ultralog-banner.png" width="650" alt="G7WFC UltraLog">
</p>

# UltraLog User Guide

**Public Beta · Windows x64**

Developed by Richard Smith (G7WFC).

Welcome to UltraLog, a free amateur radio logbook for everyday operating, DXing and contest logging. This guide explains how to set up the application, log and manage contacts, connect supporting software and get the most out of its station tools.

[Return to the UltraLog project](README.md) · [Download UltraLog](https://github.com/RealTrueDeviL/UltraLog/releases/latest/download/UltraLog-Setup.exe) · [Release notes](CHANGELOG.md)

## Contents

1. [Installation and updates](#1-installation-and-updates)
2. [Initial setup](#2-initial-setup)
3. [Creating and managing logbooks](#3-creating-and-managing-logbooks)
4. [Standard QSO logging](#4-standard-qso-logging)
5. [Contest logging](#5-contest-logging)
6. [Radio connectivity](#6-radio-connectivity)
7. [WSJT-X and JTDX integration](#7-wsjt-x-and-jtdx-integration)
8. [Callsign lookup services](#8-callsign-lookup-services)
9. [Log Viewer and QSO editing](#9-log-viewer-and-qso-editing)
10. [DX Cluster and BandMap](#10-dx-cluster-and-bandmap)
11. [Awards Centre and reference data](#11-awards-centre-and-reference-data)
12. [DXCC and QSL confirmations](#12-dxcc-and-qsl-confirmations)
13. [Operator Profiles](#13-operator-profiles)
14. [Shared network logbooks](#14-shared-network-logbooks)
15. [Propagation and local weather](#15-propagation-and-local-weather)
16. [External applications and Discord](#16-external-applications-and-discord)
17. [Appearance and settings](#17-appearance-and-settings)
18. [Import, export and backups](#18-import-export-and-backups)
19. [Troubleshooting](#19-troubleshooting)
20. [Support and feedback](#20-support-and-feedback)

---

## 1. Installation and updates

### Requirements

- Windows 10 or Windows 11, 64-bit.
- Internet access for installation and online services.
- No separate Python installation is required.
- OmniRig, HRD and digital-mode applications are optional. UltraLog works manually without them.

### Installing UltraLog

1. Download [UltraLog-Setup.exe](https://github.com/RealTrueDeviL/UltraLog/releases/latest/download/UltraLog-Setup.exe) from the official GitHub repository.
2. Run the installer and choose **Install**.
3. Read the freeware licence and accept it if you agree.
4. Use the default location, `C:\Program Files\UltraLog`, or choose **Custom** to install elsewhere.
5. Complete the installation and open **G7WFC UltraLog Public Beta** from the Start menu or desktop shortcut.

The installer downloads and verifies the application package. You do not need to extract the release ZIP or download supporting licence and source archives to install UltraLog.

Administrator permission may be required for installation, updates or removal. Normal logging does not require elevated permissions.

> Only download UltraLog from its official repository. If Windows displays an unknown-publisher warning or your security software reports a detection, investigate before continuing. Do not disable security protection to install it.

### Updating and uninstalling

Use the same official installer/updater to check for a newer public version. Back up your logbooks before installing an update.

To remove UltraLog, use the installer's **Uninstall** option. User data is retained separately in:

```text
%LOCALAPPDATA%\UltraLog\InstalledPT
```

Uninstallation is not a backup. Keep independent copies of your important data.

## 2. Initial setup

You can be ready to log contacts in a few minutes.

1. Open UltraLog.
2. Open **Settings** from the UltraLog menu.
3. In **Station Info**, enter your Station Callsign, Name, Timezone and Grid / Locator. Enter your location and coordinates if known.
4. Click **Calculate** beside the locator to obtain approximate coordinates, then check the map. Use **What’s My Locator** if you need more accurate coordinates. Under Station Setup, use **Add Radio**, **Add Antenna** and **Add Band** as required. If your operator callsign is the same as the station callsign, leave the corresponding checkbox selected. Click **Save** or **Apply** to retain your settings.
5. Create or select a logbook.
6. Select **Manual** on the main logging window, or configure radio connectivity as described in [section 6](#6-radio-connectivity).

![Station Info settings](assets/settings-station.png)

### Keep your clock accurate

QSO times are recorded in UTC. UltraLog uses the Windows system clock and does not adjust it.

Make sure Windows has the correct date, time and time zone. Use Windows time synchronisation or a suitable external time-sync utility such as Dimension 4 if needed, especially when using time-sensitive digital modes. Check your clock before logging a session.

## 3. Creating and managing logbooks

UltraLog supports multiple independent logbooks. You might keep one general logbook, separate contest logs, or separate logs for different operating locations.

1. Open **Settings → Logbook**.
2. In **Logbook Database**, click **New Logbook** to create one or **Open Logbook** to select an existing compatible UltraLog logbook.
3. Give a new logbook a recognisable name and select its save location.
4. Use **Test** to check the connection to your chosen logbook, then save your settings.
5. Check the active callsign and logbook name on the main logging window before saving any contacts.

![Logbook database, backup and network settings](assets/logbook-management.png)

The example above uses a development installation. Your Public Beta logbook and backup paths will differ.

The selected logbook determines where normal QSOs are stored and which previous contacts are consulted for automatic callsign details. Awards and DXCC progress also depend on the selected logbook and applicable filters.

If you are moving from another logging application, export your contacts from that program as ADIF or CSV and follow [section 18](#18-import-export-and-backups). Do not attempt to open an arbitrary third-party database as an UltraLog logbook.

## 4. Standard QSO logging

![UltraLog contact entry](assets/logbook-entry.png)

### Entering a contact

1. Verify the active logbook and selected radio or **Manual** mode.
2. Enter the other station's callsign.
3. Enter or check the frequency, band and mode. With a compatible connected radio, frequency and mode can be read automatically.
4. Check the UTC start and end time. Use the clock controls beside the time fields when you need the current UTC time.
5. Enter the sent and received signal reports, if known.
6. Enter the station's name, QTH, locator, country, CQ and ITU zones, and any notes you wish to keep.
7. Review the details and click **Log QSO**.

Only enter details you know. UltraLog supports callsign-only logging when other details are unavailable, provided applicable validation is satisfied.

### Entry fields

| Field | Purpose |
|---|---|
| Callsign | The station contacted |
| Frequency / Band / Mode | Operating frequency, amateur band and contact mode |
| Start / End | Contact dates and times in UTC |
| RST Sent / Rcvd | Reports exchanged during the QSO |
| Name / QTH | Operator name and location |
| Grid / Locator | Maidenhead locator |
| Country / ITU / CQ | DXCC and zone information |
| Notes | Additional information about the contact |

### Automatic details and previous QSOs

Standard entry checks the selected logbook for previous contacts with the same callsign, then uses enabled online lookup services to fill missing details. Your manually entered or deliberately cleared values are preserved.

Check any automatically supplied information, particularly if the contacted station is portable or operating away from its registered address. A lookup result is not proof of the station's actual operating location.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Tab | Move to the next editable contact field |
| Shift + Tab | Move to the previous editable contact field |
| Enter | Submit a QSO, subject to validation; select an item instead when a dropdown is open |
| Shift + Enter | Insert a newline in Notes |

Use **Clear** to reset the entry. Use the small reset controls beside the callsign or frequency when only that field needs clearing.

Open **Last 10** from the main menu to check your most recently logged contacts.

## 5. Contest logging

Click **Contest** on the main window to switch to the compact contest layout. Click **Standard** to return to everyday logging.

![Compact contest logging](assets/contest-entry.png)

### Before the contest

1. Create or select the intended contest logbook.
2. Switch to Contest entry.
3. Select an available preset from the **Contest** dropdown, or select **Generic / Other Contest** and enter a custom contest name.
4. Check the exchange guidance and configure sent information, including serial numbering or locator details where supported.
5. Check the active radio, frequency, band and mode.

During the contest, enter the callsign, reports and sent/received exchanges, then submit the QSO. Verify serial numbers and reset them only when appropriate for the event.

UltraLog remembers separate window sizes for the two entry modes and stores contest information with the contacts.

**Public Beta limitation:** Contest presets assist QSO entry. They do not perform complete contest scoring or adjudication, and Cabrillo export is not currently available. Standard callsign enrichment is not part of the separate Contest entry form.

## 6. Radio connectivity

UltraLog reads radio information through separately installed radio-control software. It does not contain its own CAT engine, serial radio drivers, graphical transceiver or PTT/keying controls.

| Connection | Radio slots / behaviour |
|---|---|
| Manual | Enter frequency and mode yourself |
| OmniRig 1.x | Two independently configured radio slots |
| OmniRig 2.x | Four independently configured radio slots |
| Ham Radio Deluxe Rig Control | Experimental TCP integration; available radios depend on HRD |

![Radio Connectivity and radio button names](assets/settings-radio.png)

### OmniRig 1.x or 2.x

1. Install the intended OmniRig generation separately if it is not already installed.
2. Configure your radio model/definition, serial port and communication parameters in OmniRig. Use settings appropriate to your particular radio.
3. In UltraLog, open **Settings → General → Radio Connectivity**.
4. Tick **Enable CAT connectivity** and select the matching OmniRig version. If required, use **Download** to obtain the external software.
5. Click the settings cog next to the installed provider to access its configuration. Check the connection status and the number of online radios.
6. Enter recognisable aliases in **Radio button names**, then click **Save** or **Apply**.
7. Return to the main window and select the intended radio button.

A gold border identifies the selected radio. Check that the displayed frequency and mode agree with the actual radio. The band is determined from the reported frequency.

### Ham Radio Deluxe

1. Start HRD Rig Control and establish its connection to the radio.
2. Enable/configure its compatible TCP interface.
3. Select **Ham Radio Deluxe (HRD)** in UltraLog's Radio Connectivity settings.
4. Enter the HRD host address and port (normally 7809, unless configured differently).
5. Connect and check the discovered radios and frequency/mode readback.

HRD live interoperability is experimental in this Beta. UltraLog's HRD spot tuning requests a frequency change only; it does not change HRD's mode, VFO or receiver selection.

### Manual operation and radio switching

Select **Manual** whenever you want to enter radio information yourself. No external software or connected radio is required.

When switching radios, finish or carefully clear an unfinished contact first. UltraLog protects unfinished entries against disruptive changes. Always check the active radio and its current frequency before logging or requesting a spot tune.

> Do not configure multiple applications to open the same physical serial port independently. Let the selected external radio-control software manage the radio connection. UltraLog can use one selected connection provider at a time.

## 7. WSJT-X and JTDX integration

UltraLog can receive completed QSOs from WSJT-X and JTDX over their supported UDP logging protocol.

### Configuration

1. Open **Settings → External Apps** and locate the external logging configuration.
2. Enable WSJT-X/JTDX UDP reception in UltraLog.
3. Choose an available local UDP port and select the destination logbook.
4. In WSJT-X or JTDX, configure the UDP reporting destination to match UltraLog's listener. For applications on the same computer, use the localhost address, `127.0.0.1`, and the same port.
5. Make sure the external application is configured to send logged-QSO messages.
6. During normal operation, check that a completed QSO appears in the intended logbook.

When using multiple application instances, configure the available source-instance mappings carefully so contacts are routed to the correct destination.

UltraLog identifies saved, duplicate and pending contacts. Inspect the pending-contact inbox if a QSO cannot be saved automatically; correct the underlying problem, then retry it against its original destination. Do not manually enter a duplicate before checking the inbox.

Reception can be paused when necessary. UltraLog receives logged QSOs only: it does not decode FT8/FT4 or control the operation of WSJT-X or JTDX.

## 8. Callsign lookup services

### Supported services

| Provider | Use in UltraLog |
|---|---|
| QRZ.com | XML callsign lookup, browser links and separate QRZ Logbook confirmation checking/import |
| HamQTH | XML callsign lookup |
| QRZCQ | XML callsign lookup and supported QSO uploads |
| OpenStreetMap | Location links and maps |

### Setting up lookup

1. Open **Settings → Logbook** and find **External Logbooks**.
2. Choose your preferred callsign lookup source, then expand the providers you wish to use.
3. Enable callsign lookup for each desired provider. Supply your own account credentials and any required access permissions. Use the provider’s connection control to test the account where available.
4. Save the settings. UltraLog uses the preferred source first and available fallback services for missing information.
5. Open **Lookup** from the main menu and test a callsign.

Previous contacts in your current logbook are used first during Standard QSO entry. Enabled providers are then consulted for missing information. You can also use the separate Lookup window without starting a QSO.

Lookup results can include station name, QTH, country, locator, DXCC information, CQ/ITU zones, and distance/bearing when enough location data is available.

### Online uploads

Configure QRZCQ upload using its external logging/account options if required. Check the upload state and verify the result on your QRZCQ account.

Automatic QSO uploading to QRZ.com and HamQTH is not implemented in this Beta. QRZ confirmation checking is a separate feature, not QSO upload. The QRZCQ upload integration is not full two-way synchronisation.

Online providers may require their own subscriptions or account access. Keep credentials private; basic logging and local history remain available without an online account.

## 9. Log Viewer and QSO editing

![UltraLog Log Viewer](assets/log-viewer.png)

1. Open **Log Viewer** from the main menu.
2. Select the logbook you want to inspect.
3. Search for a callsign, name, QTH, locator or country.
4. Click column headings to sort the results. Rearrange columns by dragging their headings and use the table size controls to adjust readability.
5. Use the contact's detail control to inspect the full record.
6. Make required corrections using the QSO editor and save the changes.

The viewer displays contact information and colour-coded DXCC status. You can refresh the results and open a callsign on QRZ.com.

Deletion is permanent and requires confirmation. Back up your logbook before deleting contacts or making substantial changes. If a conflicting edit is reported, refresh and inspect the updated record before trying again.

## 10. DX Cluster and BandMap

### DX Cluster

![UltraLog DX Cluster](assets/cluster.png)

1. Open **Cluster** from the main menu.
2. Open its **Settings** (also accessible through **Settings → DXCC & Cluster**) and choose a **Server preset**. For a custom server, enter the Hostname and Port.
3. Enter the **Login callsign** and a password if the server requires one. Optionally enable **Connect when opening DX Cluster** and **Reconnect after connection loss**. Save the settings.
4. Select the relevant logbook and click **Connect**.
5. Use the band, mode, DXCC status and callsign filters to display relevant spots.

Each spot can show its UTC time, frequency, DX callsign, spotter, comment and DXCC status. Sort and rearrange the columns as needed.

Select a spot to request tuning through your connected external radio software where supported. Check that the correct radio is selected and is in receive before tuning.

![DXCC, Cluster and BandMap configuration](assets/settings-dxcc.png)

The **Spot** control on the logging window allows manual spotting. **Auto** enables automatic spotting after a successful QSO save. Only enable this if you intend to share spots with the cluster. A compatible connected session is required; offline submissions are not queued.

### BandMap

<table>
  <tr>
    <td width="30%" valign="top">
      <a href="assets/bandmap.png"><img src="assets/bandmap.png" width="245" alt="UltraLog BandMap"></a>
    </td>
    <td valign="top">
      <p>Open <strong>BandMap</strong> using the button on the main logging window.</p>
      <ol>
        <li>Connect to the DX Cluster to receive spots.</li>
        <li>Choose an amateur band in the BandMap, or enable <strong>Follow</strong> to follow the selected radio.</li>
        <li>Use the mouse wheel and scrolling controls to explore the frequency range.</li>
        <li>Hover over spots to inspect additional information.</li>
        <li>Click a spot to request tuning through supported radio-control software.</li>
      </ol>
      <p>Adjust the visible range, spot age, DXCC and Mode filters and Callsign contains field under **Settings → DXCC & Cluster → Bandmap**. The DXCC Colours controls let you customise status colours. If several spots overlap, choose the intended station.</p>
    </td>
  </tr>
</table>

BandMap can also be used as a visual spot display without a connected radio. Tuning requires a supported external radio connection.

## 11. Awards Centre and reference data

![UltraLog Awards Centre](assets/award-centre.png)

Open **Awards** from the main menu to track your progress towards supported amateur radio awards.

### Tracking an award

1. Open the **Award Catalogue** tab or choose **+ Add Award**.
2. Find the award you are interested in and enable tracking.
3. Return to **My Awards** to view its progress card.
4. Use the station, band and mode filters, and choose supported categories or endorsements as appropriate.
5. Select **View Details** to inspect the requirements and contributing QSOs.

| Progress | Meaning |
|---|---|
| Worked | Qualifying contacts recorded in the selected logbook |
| Confirmed | Matching confirmation evidence recorded in the logbook |
| Credited | Explicit programme credit recorded where supported |
| Granted | An award grant recorded by the operator |

These are separate measures. Working enough entities does not automatically mean an award is confirmed, credited or granted.

### Award reference data

Some awards need specialist reference lists, such as island groups, summits or parks.

1. Open **Reference Data**.
2. Select the required dataset and review its availability, source and update information.
3. Use the download/update action where supported, or import a compatible reference file from an authorised source.
4. Check the installed record count, last successful update and any validation messages.
5. Refresh the award progress after updating references or editing QSOs.

| Official-source download/update routes | Manual import also supported for |
|---|---|
| SOTA summits, WWFF directory, IOTA groups, DXCC-to-IOTA mapping, DARC Special DOKs, JCC and JCG | POTA parks, WAE countries, WAB references, IARU membership, US counties and standard DOKs |

Reference imports support the application's recognised formats. If an update fails validation, the existing usable data is retained; review the reported problem before retrying.

### Editing award information

Open the relevant QSO in the existing QSO editor and enter the correct award reference or other supporting information. Recheck the contributing QSOs in Awards Centre. Use **Achievements** to maintain your personal application and grant records.

**Important:** The 23 trackers provide local numerical progress, subject to the available evidence. They do not guarantee eligibility or accepted award credits. Check the issuer's current rules, particularly for specialist awards, historical contacts and operating locations. POTA, SOTA and WWFF progress in UltraLog is not evidence of accepted programme logs.

## 12. DXCC and QSL confirmations

DXCC tracking helps you inspect worked and confirmed entities and identify potential new ones.

![DXCC entity progress and confirmations](assets/dxcc.png)

1. Open the DXCC window using the application's award-related controls.
2. Select the applicable logbook and filter by band, mode or entity status.
3. Search for a country/entity or prefix.
4. Inspect its contacts and band/mode breakdown.
5. Select a contact and use **Correct entity...** to correct inaccurate DXCC information where required. Use **Record confirmation...** and **Record award credit...** only when you have the corresponding evidence.

UltraLog maintains separate confirmation information for paper QSLs, LoTW, eQSL, QRZ and email, as well as explicit award-credit records.

### Importing confirmations

1. Obtain a supported confirmation ADIF export from eQSL or QRZ.
2. Back up the destination logbook.
3. Open the DXCC window or **Settings → DXCC & Cluster → Confirmations**. Choose **Import eQSL Confirmations...** or **Import QRZ Confirmation ADIF...**, as appropriate.
4. Select the file and review the proposed matches.
5. Apply only the reviewed changes.
6. Refresh DXCC and Awards Centre to check the updated progress.

For QRZ Logbook API confirmation checking, configure the separate QRZ Logbook API key in **Settings → DXCC & Cluster → Confirmations** for the applicable logbook. Use **Check QRZ Confirmations** and review the matching results before applying them. Do not confuse this key with QRZ XML lookup credentials.

Direct LoTW account synchronisation and general automatic award-account synchronisation are not currently implemented.

## 13. Operator Profiles

Operator Profiles are optional. A single-user station can use UltraLog without enabling them.

They are particularly useful for clubs or shared stations, allowing different operators to use individual settings with appropriate access to logbooks.

### Configuring profiles

1. Open **Settings → General** and locate **Operator Profiles**.
2. Tick **Enable Operator Profiles** if needed and use **Set up / enable profiles...** to complete the Admin setup.
3. Store Admin credentials and recovery codes securely.
4. Create the required operators, enter their callsigns and assign appropriate logbook permissions.
5. Sign in as the intended operator and check the active account and selected logbook before logging.

Admin controls allow you to manage operators, reset PINs, disable accounts and review security events. Use profile backup and recovery tools separately from your normal logbook backups.

Before switching operators, finish the current unsaved contact. Check the newly selected operator's logbook and radio settings before continuing.

## 14. Shared network logbooks

UltraLog supports Local, Host and Client logbook modes. Network sharing is a Beta feature and should be tested with disposable data before a club uses it for important live logs.

### Typical local network setup

1. Choose the computer that will hold and host the shared logbook.
2. Back up that logbook. In **Settings → Logbook → Network Logbook**, choose **Host** in Database mode.
3. Set **Host port** and **Host address for clients**, then use **Start Hosting**. Click **Copy Editor Code** or **Copy Viewer Code**, depending on the intended permissions. Share the code privately.
4. On the other computer, choose **Client** mode and paste the code into **Client connection code**.
5. Use **Test Client Connection** and test the permissions with a disposable logbook or non-critical data.
6. Confirm that the correct station information, destination and permissions are in use before logging real contacts.

An Editor can change permitted QSOs; a Viewer can view, export and back up the shared logbook but cannot change QSOs. The host manages the shared logbook and station information. UltraLog uses a local HTTPS/TLS connection rather than direct shared-file SQLite access.

Keep the service on a trusted local network. If a firewall blocks the connection, investigate the applicable local network permission; do not disable the firewall or expose the logging service to the public internet. Keep routine backups on the host.

## 15. Propagation and local weather

### Propagation

Open **Propagation** from the main menu to view current conditions, band activity and supporting information.

- Check feed timestamps before relying on the displayed information.
- Use PSKReporter displays to see **Who's Hearing Me** and **What I'm Hearing**. Select the relevant band and direction and inspect reports on the map.
- Review current space weather, MUF imagery, D-region absorption and aurora imagery.
- Refresh the displays when you need newer information.

Reports depend on available data, active receiving stations and service availability. They are not a guarantee that a particular path will support a successful contact.

### Local Weather

Open **Local Weather** after checking the correct station location under Settings.

Use the weather display to review temperature, wind and gusts, pressure, humidity, precipitation and other supported conditions. The map uses your station location. Select the items you want to display and refresh as needed.

Tropo indications are weather-based estimates, not measured propagation. Thunderstorm and antenna-wind information is not a safety-warning service. A live lightning warning feed and METAR/TAF aviation-weather service are not implemented.

## 16. External applications and Discord

### External application launcher

1. Open **Settings → External Apps**.
2. Locate the external application launcher configuration.
3. Browse for the application's executable or add it using the available controls.
4. Save the configuration and return to the main window.
5. Open **Apps** and click the application's icon to launch it.

Adding an application to Apps only creates a shortcut. It does not automatically configure CAT, logging or any other integration with that program.

### Discord Rich Presence

Enable Discord Rich Presence in External Apps settings if you want to share your current activity. A running compatible Discord desktop client is required.

Depending on your settings and current radio information, Discord can show UltraLog, the selected radio's name and frequency, or Manual and the entered frequency. If reliable frequency information is unavailable, it falls back to UltraLog-only activity.

No personal Discord application, webhook or bot token is required. Disable the feature when you do not wish to share the information.

## 17. Appearance and settings

### Themes

![Appearance settings and Live Theme Editor](assets/theme-editor.png)

1. Open **Settings → Appearance**.
2. Select the System, Dark or Light theme.
3. To personalise the interface, use the **Live Theme Editor**. Click the colour swatches to change individual roles and preview the results.
4. Click **Save Theme** to create your own named theme or update an existing custom theme. The original built-in Dark and Light themes are protected.
5. Use **Undo**, **Revert** or **Defaults** to recover from unwanted changes.

Keep text and status colours readable. Changes are intended to follow the application's existing theme and scaling behaviour.

### Window layout

Resize the main window and supporting tools to suit your display. UltraLog remembers applicable window positions and sizes, and supports snapping between windows and screen edges.

Standard and Contest logging retain their own window sizes. The Log Viewer provides separate table size controls.

### Settings overview

| Settings tab | Purpose |
|---|---|
| General | General behaviour and radio connectivity |
| Appearance | Themes, custom colours and display preferences |
| Logbook | Logbook management and related options |
| Station Info | Callsign, operator, location and equipment |
| DXCC & Cluster | DXCC and cluster settings |
| External Apps | Application launcher, external logging and Rich Presence |
| Diagnostics | Logging, diagnostics and exportable support information |

Open the information icon to view About, Credits, Release Notes, Licence and Third-party Licences. Use **Copy Version Information** when reporting a problem.

## 18. Import, export and backups

### Importing contacts

1. Export your contacts from your previous logging application in ADIF or a supported CSV format.
2. In UltraLog, create or select the destination logbook.
3. Back up any existing records before importing.
4. Click **Import** on the main logging window and select the relevant file/format.
5. Follow the import controls and review the imported, duplicate and failed-record totals.
6. Inspect reported problems, original/interpreted values and affected QSOs.
7. Open Log Viewer and confirm that representative contacts have imported correctly.

Keep the original export file. Do not repeatedly import the same file to try to fix individual failures.

### Exporting contacts

1. Select the logbook containing the contacts you need.
2. Click **Export**.
3. Choose ADIF or CSV and select the destination.
4. Verify that the resulting file opens correctly and includes the expected contacts.

ADIF is generally useful for moving between amateur radio logbooks and retaining supported amateur radio fields. CSV can be useful for spreadsheets. Cabrillo export is not supported in this Beta.

### Backing up

Open **Settings → Logbook → Logbook Database** and click **Backup Now** to create a manual backup. Choose a **Backup Folder**, enable **Automatically backup on UltraLog close** if desired, and configure **Keep latest** and **Compress backups (.zip)**.

Store independent copies on another drive or suitable backup location. Back up before major edits, imports, restorations and software updates. Periodically verify that a backup is readable and can be restored.

Operator Profiles have separate backup/recovery controls. Also inspect pending external logging contacts before making major changes.

### Restoring

1. Identify the backup you intend to restore.
2. Open **Settings → Logbook** and use **Restore Backup...** to inspect and validate it.
3. Prefer restoring into a new logbook when you are unsure about the contents.
4. If intentionally replacing an existing eligible logbook, verify that it is the correct destination and that backup protection is available before confirming.
5. Open the restored logbook and check recent records, counts and important contacts.

## 19. Troubleshooting

| Problem | What to check |
|---|---|
| Installer does not complete | Internet connection, available storage, installation permissions and security alerts. Confirm you obtained the official installer. |
| Radio not detected or port busy | Correct provider generation, external software running/configured, radio model, COM port, baud rate and conflicting serial-port access. |
| Frequency or mode is missing or wrong | Check the selected radio button and actual readback in OmniRig or HRD. Confirm Manual mode is not selected unintentionally. |
| QSO is not saved | Check the callsign, time, logbook, active entry mode and any validation messages. |
| Incorrect QSO time | Check the Windows date, time, time zone and time synchronisation. UltraLog records UTC but does not correct the clock. |
| Online lookup fails | Check internet access, service availability, credentials, account entitlement and the enabled provider settings. |
| WSJT-X/JTDX contact missing | Check the matching UDP address and port, logging-message configuration, receiver enable/pause state, destination mapping and pending-contact inbox. |
| No cluster spots | Check connection state, credentials, server compatibility and active filters. |
| BandMap does not tune the radio | Check the selected radio, connection/readback, supported tuning capability and receive state. |
| Award progress is lower than expected | Check the selected station, band, mode, required reference data, confirmation status and applicable award rules. |
| Award reference update fails | Read the validation error and source details. Existing valid data should remain available. |
| Network logbook cannot connect | Verify host availability, address, port, connection code, local network permissions and certificate/connection status. |
| Window is too small or difficult to read | Check appearance preferences, display scaling, window size and the table size controls. |

If the problem persists, open **Settings → Diagnostics** and review the available support information. Do not share private data or credentials.

## 20. Support and feedback

UltraLog is a Public Beta. Real-world feedback helps identify issues that cannot be covered by development testing alone.

- [Report a bug or suggest a feature on GitHub](https://github.com/RealTrueDeviL/UltraLog/issues)
- [Join the Discord community](https://discord.gg/FTeF6kZw)
- [View the latest release](https://github.com/RealTrueDeviL/UltraLog/releases/latest)
- [Read the release notes](CHANGELOG.md)

When reporting a problem, include:

- UltraLog version (available in About).
- Windows version.
- Radio model and connection software, if relevant.
- A short description and steps to reproduce the problem.
- Relevant error messages or screenshots, with private information removed.

Never publish service credentials, logbook databases, API keys or unredacted diagnostic information.

UltraLog is completely free for personal and amateur radio club use. If you enjoy the software and would like to support continued development, contributions are entirely voluntary.

[![Support Development](https://img.shields.io/badge/Support%20Development-PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/truedevil)

Read the [Public Beta Freeware Licence](LICENSE.txt) for the applicable terms.

**73, Richard Smith (G7WFC)**

[Return to the UltraLog project](README.md)
