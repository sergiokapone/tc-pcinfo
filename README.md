# PCInfo — your computer's hardware in Total Commander

**PCInfo** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows the hardware of your computer as a virtual folder, a little like HWiNFO's summary: processor, memory modules, video cards and monitors, disks with their health, network adapters and Bluetooth, audio, PCI/USB devices and the battery. Every device is a small text file you can view with F3, and the whole report can be saved as **TXT, Markdown, HTML or JSON**. Live **sensors** are read by the plugin itself: GPU temperature, clocks and load, drive temperatures and activity, memory, battery, network, CPU load and clock, and, with the free [PawnIO](https://pawnio.eu) driver, CPU core temperatures, power and core clocks and the fan speeds.

- **Works out of the box:** no driver of its own, no administrator rights, nothing else to install. Everything is read with Windows' own interfaces (SMBIOS, CPUID, SetupAPI, DXGI, D3DKMT, EDID, storage queries, performance counters, IP Helper, WLAN API, battery queries).
- **Optional:** CPU temperature and power and the fans need a kernel driver. If [PawnIO](https://pawnio.eu) is installed (signed, open source, also used by LibreHardwareMonitor and FanControl) and Total Commander runs as administrator, PCInfo uses it; otherwise everything else works and the Sensors folder says what is missing.
- **Fast.** The whole computer is read in about 0.1 second.
- **Columns** with a one-line summary of every section and device; for sensors: Value, Min, Max, Average.
- **Check-up:** what is wrong with this computer or could be better: memory below its rated speed or in single-channel mode, a narrowed PCIe link, a missing or old video driver, drive warnings and wear, little free space, a worn battery, an old BIOS, Secure Boot / TPM, devices with errors in Device Manager, overheating.
- **Diagnostics** for whoever repairs or buys the computer: a crash log from the Windows event log (blue screens with the likely cause, sudden power losses, hardware, disk and video driver errors), what can be upgraded (free memory and M.2 slots, the board's maximum), a used-PC check (age, drive hours and unsafe shutdowns, battery) and Windows 11 readiness requirement by requirement.
- **Device Manager** and **Drivers** folders: devices with errors (Enter opens the properties of the device), drivers with their age, the maker's driver page, and **saving all drivers to a folder and restoring them** after a reinstall of Windows, with a progress bar.
- **Settings window** (the row **Settings** in the root): every setting by check box, field or list, no ini editing.
- **History:** what changed in the configuration and when (BIOS, Windows updates, video driver, memory, drives, …), drive and battery health once a day with the trend, and the sensors recorded into CSV files for Excel.
- **Reports** for a forum post or a support request, with `HideSerials=1` to hide serial numbers, MAC and IP addresses, the Wi-Fi name, the computer and user name.
- **Own icons** for every kind of device and reading.
- 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs.

Freeware. Version **1.8.6**. [Download](https://github.com/sergiokapone/tc-pcinfo/releases/latest) · [Forum thread](https://www.ghisler.ch/board/viewtopic.php?t=88292)

[![Support the author](https://img.shields.io/badge/Support-monobank%20jar-ffcc00?logo=buymeacoffee&logoColor=black)](https://send.monobank.ua/jar/7EiyaxfeWZ) — PCInfo is free; if it is useful to you, a small donation helps to keep it going.

![The root of PC Info with a summary of every section, and the Storage folder](screenshots/1-root.png)

---

## Contents

- [Installation](#installation)
- [What you see](#what-you-see)
- [Sensors](#sensors)
- [Reports](#reports)
- [Check-up](#check-up)
- [Diagnostics](#diagnostics)
- [Device Manager](#device-manager)
- [Drivers](#drivers)
- [History](#history)
- [Columns and keys](#columns-and-keys)
- [Settings](#settings)
- [Privacy](#privacy)
- [Limits](#limits)
- [Changelog](#changelog)
- [License](#license)
- [Support](#support)

---

## Installation

1. Download `PCInfo-1.8.6.zip` from the [releases page](https://github.com/sergiokapone/tc-pcinfo/releases/latest).
2. Open the zip in Total Commander (Enter on it) and confirm the installation. Total Commander copies the plugin to `plugins\wfx\PCInfo` and registers it.
3. Open **Network Neighborhood** (the "Network" button of the drive bar, or type `\\\` in the command line) and enter **PC Info**.

Manual installation: copy `PCInfo.wfx` and `PCInfo.wfx64` into one folder and add it under *Configuration › Options › Plugins › File system plugins (.WFX) › Add*.

**Requirements:** Total Commander (tested with 11.58, 64-bit; the 32-bit build is included), Windows 7 or later (tested on Windows 10). Optional: [PawnIO](https://pawnio.eu) for CPU temperature and power and the fans.

## What you see

| Folder | Contents |
|---|---|
| **Summary** | the whole computer on one page |
| **Report** | the full report as `.txt`, `.md`, `.html`, `.json` (F5 saves it) |
| **System** | operating system (version, build, install date, uptime, user, product key and the OEM key in the firmware), computer (maker, model, chassis), motherboard with its expansion slots, BIOS / UEFI, security and virtualization (TPM, Secure Boot, hardware virtualization, hypervisor, VBS) |
| **Processor** | model, CPUID signature, socket, microcode, cores / threads (performance and efficient cores on hybrid CPUs), clocks, caches, instruction sets, x86-64 level |
| **Memory** | overview (installed, used, page file, kernel pools, slots, maximum) and every module: size, type, speed (rated / configured), ranks, voltage, maker, part number |
| **Video** | every video card (video memory, PCIe link now and maximum, driver version and date, video BIOS) and every monitor from its EDID (model, size in inches, native resolution, frequency range, input, HDR, current mode) |
| **Storage** | every disk: model, capacity, SSD / HDD, interface, firmware, TRIM, partition style, volumes (used / total, %); **NVMe health** (temperature, percentage used, data read / written, power-on hours, unsafe shutdowns, media errors) or **SMART** attributes of SATA disks; **Disk N — SMART**: the whole NVMe health log with the **error log** and the **self-test log**, or the full SMART attribute table (value, worst, threshold, raw, status), like CrystalDiskInfo |
| **Network** | every adapter: state, speed, MAC, IPv4 / IPv6, gateway, DNS, DHCP; Wi-Fi network, standard, signal, channel, security; virtual adapters are marked; **Bluetooth** adapter: version (5.x), chip maker, driver, paired devices |
| **Audio** | sound devices with their drivers, active playback and recording endpoints |
| **Devices** | all PCI devices (vendor, class, PCIe link) and USB devices (VID:PID) |
| **Battery** | (laptops) design and full-charge capacity, wear, cycle count, charge, voltage, state |
| **Diagnostics** | crash log, upgrade, used-PC check, Windows 11 readiness, see below |
| **Device Manager** | devices with errors, disabled devices, scan for hardware changes, see below |
| **Drivers** | driver age, the maker's driver page, saving and restoring the drivers, see below |
| **Sensors** | live readings, see below |

Every folder holds a file named like the folder (for example **Memory.txt**): all of its devices in one file, with its own icon. F3 (or Enter) shows a file in the Lister, Ctrl+Q in the other panel, F5 copies it out.

![F3 on a disk: NVMe health, volumes](screenshots/2-disk-lister.png)

![A memory module in Quick View (Ctrl+Q)](screenshots/4-memory-quickview.png)

![A monitor: everything from its EDID and the current mode](screenshots/5-monitor-quickview.png)

## Sensors

Every sensor is a folder, every reading a file with the columns **Value, Min, Max, Average** (since Total Commander loaded the plugin) and an icon for its kind. Ctrl+R reads them again.

| Sensor | Readings | Needs |
|---|---|---|
| **CPU** | total load, average clock | nothing |
| | package and per-core temperatures (P- and E-cores on hybrid Intel CPUs), core max / average; package, IA-core, graphics and DRAM power (RAPL); effective clock of every core. AMD Ryzen / EPYC: Tctl/Tdie, CCD temperatures, package and core power | [PawnIO](https://pawnio.eu) and Total Commander running as administrator |
| **Fans** | speed of every connected fan of a desktop board (Super I/O chips Nuvoton NCT6779D and later, ITE IT86xx / IT87xx) or of a ThinkPad (embedded controller) | [PawnIO](https://pawnio.eu) and Total Commander running as administrator |
| **GPU** (every video card) | temperature, fan, power (of the limit), core and memory clock, core voltage, load, dedicated and shared memory, as far as the driver reports them (as in Task Manager) | nothing |
| **ACPI thermal zones** | the temperatures the firmware reports (on laptops often close to the CPU) | nothing |
| **Memory** | load, used, available, committed | nothing |
| **Drives** | temperature (NVMe with all its sensors, SATA from SMART), activity, read and write rate | nothing |
| **Battery** | charge level, remaining capacity, voltage, charge / discharge power, wear | nothing |
| **Network** (every connected physical adapter) | download and upload rate, totals | nothing |

![Sensors: one folder per sensor; the CPU with core temperatures, power and clocks (PawnIO), with Value, Min, Max and Average](screenshots/3-sensors.png)

![A video card (D3DKMT: temperature, clocks, load, memory) and an NVMe drive (all its temperature sensors, activity, read and write rate)](screenshots/7-sensors-gpu-drive.png)

**CPU temperature and power.** Windows does not give the core temperatures, power and core clocks to ordinary programs; only a kernel driver can read them. PCInfo has no driver of its own: it uses **PawnIO**, an open-source, signed driver that LibreHardwareMonitor and FanControl use too, with its signed modules *IntelMSR* and *AMDFamily17* that PCInfo carries inside. The same way PCInfo reads the **fan speeds** with the modules *LpcIO* (the Super I/O chip of a desktop board) and *LpcThinkpadEC* (the embedded controller of a ThinkPad, through its second interface, the one TPFanControl uses); it only reads, it never sets a fan. Laptops of other makers keep the fan in a model-specific place of their embedded controller and are not read. PawnIO admits administrator processes only, so Total Commander has to run as administrator. Without it, the Sensors folder holds **CPU temperature**, a file that says what is missing; all other sensors work anyway.

**Without PawnIO** the Sensors column and the Summary show the hottest **ACPI thermal zone** instead, labelled "ACPI 52 °C (not the CPU sensor)". Windows gives this value without a driver, but it is not the CPU's own sensor: the firmware (BIOS / embedded controller) publishes it for its fan control, measured wherever the board maker decided and updated every few seconds. It can differ from the core temperatures by 10 °C or more; a dummy 27.8 °C (common on desktop boards) is ignored.

![Total Commander without administrator rights: the CPU shows load and clock only, "CPU temperature" says what is missing (Quick View on the right)](screenshots/8-cpu-temperature-help.png)

**HWiNFO** is not needed. When it is found (running, in `%COMMANDER_PATH%\Utility\HWiNFO64`, in Program Files, on the `PATH`, or at `HWiNFO=` in the ini), the Sensors folder has **Open HWiNFO**: Enter starts it or brings it to the front.

## Reports

The **Report** folder has the whole computer in four formats; F5 saves the one you need:

- **TXT**: aligned plain text, UTF-8;
- **Markdown**: tables, ready for GitHub or a forum that understands Markdown;
- **HTML**: one self-contained page with a table of contents and collapsible sections, light and dark (follows the browser);
- **JSON**: sections, devices and properties, plus all sensor readings with numeric values, for scripts.

![The HTML report](screenshots/6-report-html.png)

The format of the per-device files is `ItemFormat=` (txt by default), the formats in the Report folder are `ReportFormats=`.

## Check-up

**Check-up** in the root (its icon is ✓, ℹ or ⚠) looks through what PCInfo has read and lists **problems** (⚠), **tips** (ℹ) and what was **checked and fine** (✓). The mark in front of the name and the Value column show the result at a glance ("tips: 2"); the summary and every report contain it too.

![The root with the Check-up and the History folder](screenshots/9-root-checkup-history.png)

![The Check-up of a laptop: one memory module in two slots, a dock that needs a restart](screenshots/10-checkup.png)

| Area | Checked |
|---|---|
| Firmware | BIOS older than 3 years, legacy BIOS boot, Secure Boot off, no TPM or TPM 1.2, virtualization off, TRIM off in Windows |
| Memory | running below the rated speed (XMP / EXPO off), one module in a board with more slots (single channel), modules of different size |
| Video | no driver (Microsoft basic display adapter), a driver older than 2 years, a desktop card on a narrower PCIe link than it supports |
| Drives | NVMe critical warnings, media errors, wear ≥ 80 % / 100 %; SMART failure prediction, reallocated / pending / uncorrectable sectors, cable (CRC) errors; less than 10 % free on a volume; Windows on a hard disk |
| Battery | wear ≥ 30 % (tip) / 50 % (problem) |
| Devices | every device with an error code in Device Manager (devices you disabled yourself are left out) |
| Temperatures | CPU ≥ 95 °C, GPU ≥ 90 °C, drives ≥ 70 °C (the maximum since PCInfo was loaded; drives after the Sensors folder has been opened) |

The texts say what the finding means and what to do. Laptops are not told about the PCIe width, since the maker wires it.

## Diagnostics

The **Diagnostics** folder answers the questions of a repair shop or a buyer of a used computer. Its findings also go into the Check-up.

| File | Contents |
|---|---|
| **Crash log** | the last 90 days of the Windows System event log: **blue screens** with the stop code, its name and the likely cause (hardware, memory, video, disk or a driver), **sudden power losses** and power-offs with the button (hangs), **WHEA** hardware errors, **disk errors** and controller resets, **video driver restarts** (TDR), **file system corruption**; every event with its date; minidumps and the full memory dump. When the Windows Event Log service has been turned off (some "tweaking" tools do it), the file says so and shows what is known anyway (the system drive's own count of unsafe shutdowns). |
| **Upgrade** | memory: modules, used and free slots, the board's maximum, soldered memory, what to add (an identical module for dual channel); drives, free M.2 and PCIe slots as far as the BIOS lists them, a hard disk to replace with an SSD; the socket (laptops: soldered CPU); a worn battery |
| **Used PC check** | Windows install date, BIOS date, the serial number to compare with the label, whether a Windows license is in the firmware; for every drive power-on hours (also as months at 8 h a day), power cycles, unsafe shutdowns, data written, wear; battery wear and cycles; crash counts; the Check-up totals; and a list of things to check by hand (screen, keys, ports, case, a run under load) |
| **Windows 11** | every requirement with ✓ / ✗: CPU on Microsoft's list (by its generation), 2 cores and 1 GHz, POPCNT (without it 24H2 does not start at all), 4 GB memory, a 64 GB system drive, UEFI, Secure Boot, TPM 2.0, and the verdict |

![Diagnostics: Upgrade and Windows 11 of a laptop](screenshots/11-diagnostics.png)

No administrator rights are needed; the event log is only read.

## Device Manager

The **→ Device Manager** folder shows what Device Manager shows, collected on one page. Reading needs no administrator rights.

| Entry | What it is |
|---|---|
| **Devices with errors** | every device with a yellow mark: the error code and what it means, class, maker, driver (version, date, provider), hardware ID, location and what to do about it. Every such device also has its own **row** (a warning icon): F3 shows the text, **Enter opens the properties window** of that device |
| **Disabled devices** | the devices switched off by hand |
| **Open Device Manager** | the real one (`devmgmt.msc`) |
| **Scan for hardware changes** | asks Windows to look for new hardware and tells what changed (devices and errors before and after); without administrator rights Windows asks for permission |

## Drivers

The **→ Drivers** folder is everything about the drivers: how old they are, where to get new ones, and keeping them across a reinstall of Windows.

| Entry | What it is |
|---|---|
| **Installed drivers** | every non-Microsoft driver with version, date, provider and age. Video, network, audio, Bluetooth, camera, firmware and storage drivers older than `DriverAgeYears` (3) are listed first as possibly outdated; the rest (chipset, HID, services) follows, oldest first. Placeholder dates (a driver dated before 2000) are not counted |
| **Manufacturer's driver page** | the support page of the maker of your PC (the name comes from the BIOS: Lenovo, Dell, HP, ASUS, Acer, MSI, Gigabyte, Samsung, Huawei, ASRock, Toshiba / Dynabook, Fujitsu, Surface); for any other maker a web search "maker model drivers". The address can be changed or added in the `[DriverSites]` section of the ini |
| **Save the drivers** | asks for a folder and saves all third-party drivers from the Windows driver store into `<folder>\<computer name>\<date>`, together with a `restore.cmd` that puts them back without the plugin or Total Commander. A window with a progress bar shows the packages one by one; Windows asks for administrator rights |
| **Restore the saved drivers** | asks for the folder (the folder with the copies, then the newest one is taken, or one copy itself), shows the path, and after your confirmation installs every driver with a progress bar. Handy after reinstalling Windows |

Saving and restoring use `pnputil` (Windows 10 version 1607 and later). Drivers that a program installs together with itself (control panels of NVIDIA, Realtek, Dolby, Lenovo Vantage) and firmware are not part of a driver store copy.

## History

The tool folders **→ Diagnostics**, **→ Device Manager**, **→ Drivers**, **→ History** and **→ Report** start with an arrow, so they stay together above the hardware sections. The **→ History** folder keeps what a single look cannot show:

- **Configuration changes**: every time PCInfo reads the hardware it compares the configuration with the last time and writes what changed into `changes.csv`, with the date: BIOS version, Windows version and update, firmware type, Secure Boot, TPM, processor and its microcode, every memory module, video cards and their drivers, internal drives (size, firmware), batteries. "+" marks something added, "−" something removed. Below the log, the configuration as it is now. A failed read of one kind of part (no SMBIOS this time, for example) is not taken for a removal. `ConfigHistory=0` turns it off.
- **Battery health**: once a day a row per battery in `battery.csv` (full charge capacity, wear, charge cycles); the file shows the trend, the wear per month and, after a month, when the wear would reach 50 %. `BatteryHistory=0` turns it off.
- **Disk health**: once a day, when PCInfo reads the hardware, it adds a row per drive with health data (NVMe or SMART) to `disks.csv`: data written, percentage used, power-on hours, errors. The file shows the history of every drive, how much it writes a day and a month, and after a month an estimate of when the wear reaches 100 %. `DiskHistory=0` turns it off.
- **Sensor logs**: Enter on **Record to CSV** in the Sensors folder records all readings every 2 seconds (`SensorLogInterval=`) into `Sensors <date> <time>.csv` until Enter again (**Stop recording**) or until Total Commander closes. The files use the list separator and decimal sign of your Windows, so Excel opens them directly; Enter opens a log, F5 copies it, F8 deletes it.
- **Open the folder** jumps to the real folder (`History` next to the plugin, or `HistoryDir=`).

## Columns and keys

PCInfo offers its own column set: **Value** (the summary of a section or device, or the current value of a reading), **Min**, **Max**, **Average** (readings only). They are also available as fields `PC Info.Value` etc. for your own column sets. `DefaultColumns=0` in the ini turns the default column set off.

| Key | Action |
|---|---|
| Enter, F3 | show the file in the Lister (`.html`, `.md`, `.json` open in their programs) |
| F5 | save the file (report, device, readings) to the other panel |
| Ctrl+R | read again: the root and the sections re-read the hardware, Sensors re-read the sensors |
| Enter on **Open HWiNFO** | start HWiNFO or bring it to the front |
| Enter on **Record to CSV** / **Stop recording** | start / stop the sensor log |
| F8 in History | delete a sensor log |

Apart from the logs in History, nothing can be deleted, moved or changed.

**No Value / Min / Max columns, only sizes and dates?** Total Commander asks the plugin for its columns when you *enter* PC Info (from `\\\` or from another folder). It also remembers the view of every panel and tab: when a panel was in another view (for example *Full*) as you closed Total Commander and opens inside PC Info at the next start, it keeps that view, and the Size column then shows the size of the small text files, not the readings. Go up to `\\\` and enter **PC Info** again: the plugin's columns appear, and from then on Total Commander restores them at the next start too.

## Settings

The row **Settings** in the root opens a window with all of these settings (four tabs; check boxes, fields, lists; **OK** writes only what you changed). The same in a file: `PCInfo.ini` next to the plugin (copy `PCInfo.ini.example`; all keys are optional):

```ini
[PCInfo]
Language=auto            ; auto (as Total Commander) | en | uk | ru
ItemFormat=txt           ; per-device files: txt | md | html | json
ReportFormats=txt,md,html,json
HideSerials=0            ; 1 = hide serial numbers, UUID, product keys, MAC, IP, Wi-Fi name, computer and user name, Bluetooth names
HWiNFO=                  ; path to HWiNFO64.exe for "Open HWiNFO" when it is not found by itself
SensorNames=auto         ; auto (plugin language) | english
DefaultColumns=1
HistoryDir=              ; folder of the history; empty = "History" next to the plugin
DiskHistory=1            ; 0 = no daily drive health rows
ConfigHistory=1          ; 0 = no log of configuration changes
BatteryHistory=1         ; 0 = no daily battery rows
SensorLogInterval=2      ; seconds between two rows of a sensor log
SettingsEntry=1          ; 0 = no row "Settings" in the root
Theme=auto               ; theme of the settings window: auto (as Total Commander) | light | dark
DeviceManager=1          ; 0 = no folders "→ Device Manager" and "→ Drivers"
DriverAgeYears=3         ; a driver older than this is marked as possibly outdated
DriversDir=              ; where the folder dialog of "Save the drivers" starts; empty = "Drivers" next to the plugin

[DriverSites]            ; optional: maker=address of the driver page; {model} {name} {vendor} are filled in
;lenovo=https://pcsupport.lenovo.com/us/en/search?query={model}
```

## Privacy

- PCInfo only reads the hardware and makes **no network connections**. No telemetry, no update checks. The only files it writes are its own history in the `History` folder (a row per drive and battery and day, the configuration and its changes, and the sensor logs you start yourself). The configuration file holds no serial numbers: drives and batteries are told apart by a hash.
- Reports contain serial numbers, Windows product keys, MAC and IP addresses, the name of your Wi-Fi network, your user name and the names of paired Bluetooth devices. Before you post a report, set `HideSerials=1`: these values become `••••••••` and the computer name becomes "PC".

## Limits

- CPU temperature and power need PawnIO and Total Commander running as administrator (64-bit Total Commander; Intel Core and AMD Ryzen / EPYC). Without them the CPU sensor shows load and average clock, and the ACPI thermal zone stands in as a rough value.
- Total Commander shows a tooltip only for truncated file names, not for long values in the columns; the full text is in the file (F3 or Ctrl+Q).
- GPU readings are what the display driver reports to Windows: some integrated GPUs report only the clock, a sleeping discrete GPU may report its last values.
- Fans: desktop boards with a Nuvoton NCT6779D or later or an ITE chip, and ThinkPads (one fan); not older Nuvoton, Fintek or the ASUS embedded controller, not laptops of other makers. Only fans that turn are listed on a desktop board. The voltages of the board are not read.
- SMART of SATA disks is read without administrator rights where the disk driver allows it; otherwise the disk says so. The SMART thresholds need administrator rights. The error and self-test logs are read for NVMe drives only; reading those of SATA disks needs administrator rights.
- The crash log needs the Windows Event Log service; the Windows 11 CPU check goes by the processor's name and says so when it cannot tell.
- Memory timings and chipset details beyond what Windows reports are not shown.
- Names of network connections and some audio devices come from Windows in the language of your Windows.
- Total Commander shows `꞉` (U+A789) instead of `:` and `∕` instead of `/` in names.
- The public (external) IP address is not shown: only a server on the internet can tell it, and PCInfo makes no network connections.
- The hardware is read when you open the plugin; press Ctrl+R to read it again.

## Changelog

### 1.8.6 (2026-12-15)

#### Added
- **Smooth controls**: the check boxes and buttons of the settings window and the Cancel / Close button of the driver window are drawn rounded and anti-aliased (GDI+), in the dark and the light theme.
- **Message boxes in the Total Commander theme**: the plugin's questions and answers (for example after "Scan for hardware changes") no longer appear as a light system box in a dark TC.

#### Fixed
- **The driver save / restore window opens centred over Total Commander** (on its monitor), not in the middle of the screen.

### 1.8.5 (2026-12-14)

#### Fixed
- **Three or more devices with the same name got the same file name.** The third and later copies were all called "Name (2)", so only the first of them could be opened. Now they are "Name (2)", "Name (3)", ... (the same for sensors and readings).
- **"Scan for hardware changes" no longer freezes Total Commander** for the seconds the scan takes: it runs in the background and reports when done.
- **Scan for hardware changes on Windows 7 / 8.1 / older Windows 10** without administrator rights: those systems do not have `pnputil /scan-devices`, so Device Manager is now opened as administrator instead of a request that did nothing.

#### Notes
- The first reading of the hardware no longer blocks the icons and columns of other panels while it runs.
- Small robustness fixes for listings made by Total Commander from background threads and for the 32-bit column view.

### 1.8.4 (2026-12-11)

#### Added
- **Right click on the plugin folder > Properties opens the PCInfo settings window** (the same as the `Settings` row).

#### Notes
- The menu theme of Total Commander itself no longer flips to light after a plugin menu: the plugin restores the menu theme mode it changed (fixed in the build since 2026-12-11, listed here for completeness).

### 1.8.3 (2026-12-06)
- **Sensors open fast.** Entering **Sensors** (and a sensor folder) no longer stalls: the model and temperature of the drives are kept for 60 s, because one SATA drive needed up to 2 s to answer the temperature query on every entry. The activity and the read / write rates stay live.

### 1.8.2 (2026-12-06)
- **→ Drivers** is a folder of its own now: driver age, the maker's driver page, save and restore; **→ Device Manager** keeps the devices with errors, disabled devices and the scan. The tool folders stand together in the root, **Settings** is the last row.
- **Memory**: the second file is named **Usage** (it was **Overview**, next to the file named like the folder). **Audio**: the value says how the device is connected (Bluetooth, USB, HD Audio) instead of "Microsoft". **Network**: connected adapters first, then disconnected, then virtual ones.

### 1.8.1 (2026-12-05)
- **Tidier names**: buttons have no marks and no extension (the icon says what it is), the settings row has its own gear icon, and no row shows its icon twice.
- **Save / Restore the drivers**: the folder dialog of Total Commander itself, a progress window instead of the console, and a message after "Scan for hardware changes".
- The manufacturer's driver page replaces the Windows Update search; the table of makers is the `[DriverSites]` section of the ini.

### 1.8 (2026-12-05)
- **Settings**: a window with all settings (row in the root, like in GitRepos), light and dark.
- **→ Device Manager**: devices with errors (each with a row that opens its properties), disabled devices, drivers with date and age, the maker's driver page, scan for hardware changes.
- **Save the drivers / Restore the saved drivers**: all third-party drivers to a folder of your choice and back, for a reinstall of Windows; a progress window, a `restore.cmd` next to the copy.

### 1.7 (2026-12-03)
- **Fans** in Sensors, through PawnIO: every connected fan of a desktop board (Nuvoton NCT6779D and later, ITE) and the fan of a ThinkPad. Thanks, Hurdet, for the question!
- Enter on a report or CSV file of a type that has no program in Windows (often .md and .json) gave "Error executing program (31)"; the Lister shows it now. Thanks, sarisan!
- A PawnIO module file next to the plugin was not picked up instead of the built-in one; fixed.

### 1.6 (2026-12-01)
- **→ History\Configuration changes**: what changed and when — BIOS, Windows version and updates, Secure Boot, TPM, processor and microcode, memory modules, video cards and drivers, internal drives, batteries.
- **→ History\Battery health**: full charge capacity, wear and cycles once a day, the wear per month and an estimate.
- **Disk N — SMART** of NVMe drives: the error information log and the self-test log (type, result, power-on hours, failing LBA); a failed last self-test goes into the Check-up.
- The tool folders start with "→" (→ Diagnostics, → History, → Report), so they stay together above the hardware. Thanks, KozakMak, for the idea!
- The 32-bit plugin read the wrong Windows edition (the 32-bit view of the registry); fixed.

### 1.5 (2026-11-30)
- **Diagnostics** folder: **Crash log** (blue screens with the stop code and the likely cause, sudden power losses, hangs, WHEA hardware errors, disk errors, video driver restarts, file system corruption from the last 90 days of the event log; dumps), **Upgrade** (memory slots and maximum, M.2 / PCIe slots, socket), **Used PC check** (age, drive hours, power cycles and unsafe shutdowns, battery, crashes, a list of things to check by hand), **Windows 11** readiness.
- **Disk N — SMART**: the whole NVMe health log or the full SMART attribute table of a SATA disk with value, worst, threshold (as administrator), raw value and status. Thanks, KozakMak, for the question!
- The Windows product key and the OEM key in the firmware (hidden by `HideSerials=1`).
- The 32-bit plugin shows the Windows install date too.

### 1.4 (2026-11-30)
- Check-up: problems and tips found in the hardware data (memory below its rated speed or in single-channel mode, a narrowed PCIe link, a missing or old video driver, NVMe / SMART warnings and wear, little free space, a worn battery, an old BIOS, Secure Boot / TPM, devices with errors in Device Manager, overheating). History: drive health once a day with the trend and an estimate; the sensors recorded into CSV files.

### 1.3.1 (2026-11-29)
- Loads on Windows 7 and 8.1: the plugin no longer requires a function that exists only since Windows 8. Thanks, petermad!

### 1.3 (2026-11-29)
- Without PawnIO, the Sensors column and the Summary show the hottest ACPI thermal zone, labelled "not the CPU sensor"; "CPU temperature" explains what this value is.
- Short values in the columns ("PawnIO needed"); the full explanation stays in the file.
- A wider Value column in the plugin's own column set.
- Thanks, beb!

### 1.2 (2026-11-29)
- **Bluetooth**: adapter, Bluetooth version (from the LMP version of the radio), chip maker, address, driver, paired and connected devices; also in the Network line of the summary.
- The user name in System › Operating system.
- Volumes show used space and percentage: `NTFS, used 45.1 GB of 183 GB (25 %), free 138 GB`.
- Thanks, KozakMak, for the comparison with fastfetch!

### 1.1 (2026-11-29)
- Sensors are read by the plugin itself; HWiNFO is no longer needed (when it is found, **Open HWiNFO** starts it).
- New sensors without administrator rights: GPU (temperature, fan, clocks, voltage, load, memory), ACPI thermal zones, drive temperatures and activity, memory, battery, network throughput, CPU load and clock.
- CPU core and package temperatures, power (RAPL) and effective core clocks through the PawnIO driver (Intel Core, AMD Ryzen / EPYC), when Total Commander runs as administrator.

### 1.0 (2026-11-28)
First public version.

## License

Freeware: free for private and commercial use; you may share the unchanged zip. The source code is not published. See [LICENSE](LICENSE).

PCInfo carries the signed PawnIO modules *IntelMSR*, *AMDFamily17* and *LpcIO* by namazso and *LpcThinkpadEC* by mews-se ([PawnIO.Modules](https://github.com/namazso/PawnIO.Modules), LGPL-2.1-or-later, text in `PawnIO-modules-LGPL-2.1.txt` in the zip). They are separate works: you may extract them, and a file of the same name (`IntelMSR.bin`, `AMDFamily17.bin`, `LpcIO.bin`, `LpcThinkpadEC.bin`) next to the plugin is used instead of the built-in one. PawnIO itself is not included; it is installed from [pawnio.eu](https://pawnio.eu).

Bugs and ideas: [issues](https://github.com/sergiokapone/tc-pcinfo/issues).

## Support

PCInfo is free and has no ads or paid version. If it is useful to you, you can support its development:

- **[monobank jar](https://send.monobank.ua/jar/7EiyaxfeWZ)** (cards of any bank, Apple Pay / Google Pay),
- or the **Sponsor** button at the top of this repository.

A star on GitHub and a word on the Total Commander forum help too. Thank you!
