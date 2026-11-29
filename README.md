# PCInfo — your computer's hardware in Total Commander

**PCInfo** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows the hardware of your computer as a virtual folder, a little like HWiNFO's summary: processor, memory modules, video cards and monitors, disks with their health, network adapters and Bluetooth, audio, PCI/USB devices and the battery. Every device is a small text file you can view with F3, and the whole report can be saved as **TXT, Markdown, HTML or JSON**. Live **sensors** are read by the plugin itself: GPU temperature, clocks and load, drive temperatures and activity, memory, battery, network, CPU load and clock, and, with the free [PawnIO](https://pawnio.eu) driver, CPU core temperatures, power and core clocks.

- **Works out of the box:** no driver of its own, no administrator rights, nothing else to install. Everything is read with Windows' own interfaces (SMBIOS, CPUID, SetupAPI, DXGI, D3DKMT, EDID, storage queries, performance counters, IP Helper, WLAN API, battery queries).
- **Optional:** CPU temperature and power need a kernel driver. If [PawnIO](https://pawnio.eu) is installed (signed, open source, also used by LibreHardwareMonitor and FanControl) and Total Commander runs as administrator, PCInfo uses it; otherwise everything else works and the Sensors folder says what is missing.
- **Fast.** The whole computer is read in about 0.1 second.
- **Columns** with a one-line summary of every section and device; for sensors: Value, Min, Max, Average.
- **Reports** for a forum post or a support request, with `HideSerials=1` to hide serial numbers, MAC and IP addresses, the Wi-Fi name, the computer and user name.
- **Own icons** for every kind of device and reading.
- 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs.

Freeware. Version **1.3.1**. [Download](https://github.com/sergiokapone/tc-pcinfo/releases/latest) · [Forum thread](https://www.ghisler.ch/board/viewtopic.php?t=88292)

[![Support the author](https://img.shields.io/badge/Support-monobank%20jar-ffcc00?logo=buymeacoffee&logoColor=black)](https://send.monobank.ua/jar/7EiyaxfeWZ) — PCInfo is free; if it is useful to you, a small donation helps to keep it going.

![The root of PC Info with a summary of every section, and the Storage folder](screenshots/1-root.png)

---

## Contents

- [Installation](#installation)
- [What you see](#what-you-see)
- [Sensors](#sensors)
- [Reports](#reports)
- [Columns and keys](#columns-and-keys)
- [Settings](#settings)
- [Privacy](#privacy)
- [Limits](#limits)
- [Changelog](#changelog)
- [License](#license)
- [Support](#support)

---

## Installation

1. Download `PCInfo-1.3.1.zip` from the [releases page](https://github.com/sergiokapone/tc-pcinfo/releases/latest).
2. Open the zip in Total Commander (Enter on it) and confirm the installation. Total Commander copies the plugin to `plugins\wfx\PCInfo` and registers it.
3. Open **Network Neighborhood** (the "Network" button of the drive bar, or type `\\\` in the command line) and enter **PC Info**.

Manual installation: copy `PCInfo.wfx` and `PCInfo.wfx64` into one folder and add it under *Configuration › Options › Plugins › File system plugins (.WFX) › Add*.

**Requirements:** Total Commander (tested with 11.58, 64-bit; the 32-bit build is included), Windows 7 or later (tested on Windows 10). Optional: [PawnIO](https://pawnio.eu) for CPU temperature and power.

## What you see

| Folder | Contents |
|---|---|
| **≡ Summary** | the whole computer on one page |
| **Report** | the full report as `.txt`, `.md`, `.html`, `.json` (F5 saves it) |
| **System** | operating system (version, build, install date, uptime, user), computer (maker, model, chassis), motherboard with its expansion slots, BIOS / UEFI, security and virtualization (TPM, Secure Boot, hardware virtualization, hypervisor, VBS) |
| **Processor** | model, CPUID signature, socket, microcode, cores / threads (performance and efficient cores on hybrid CPUs), clocks, caches, instruction sets, x86-64 level |
| **Memory** | overview (installed, used, page file, kernel pools, slots, maximum) and every module: size, type, speed (rated / configured), ranks, voltage, maker, part number |
| **Video** | every video card (video memory, PCIe link now and maximum, driver version and date, video BIOS) and every monitor from its EDID (model, size in inches, native resolution, frequency range, input, HDR, current mode) |
| **Storage** | every disk: model, capacity, SSD / HDD, interface, firmware, TRIM, partition style, volumes (used / total, %); **NVMe health** (temperature, percentage used, data read / written, power-on hours, unsafe shutdowns, media errors) or **SMART** attributes of SATA disks |
| **Network** | every adapter: state, speed, MAC, IPv4 / IPv6, gateway, DNS, DHCP; Wi-Fi network, standard, signal, channel, security; virtual adapters are marked; **Bluetooth** adapter: version (5.x), chip maker, driver, paired devices |
| **Audio** | sound devices with their drivers, active playback and recording endpoints |
| **Devices** | all PCI devices (vendor, class, PCIe link) and USB devices (VID:PID) |
| **Battery** | (laptops) design and full-charge capacity, wear, cycle count, charge, voltage, state |
| **Sensors** | live readings, see below |

Every folder starts with **≡ &lt;section&gt;**, all of its devices in one file. F3 (or Enter) shows a file in the Lister, Ctrl+Q in the other panel, F5 copies it out.

![F3 on a disk: NVMe health, volumes](screenshots/2-disk-lister.png)

![A memory module in Quick View (Ctrl+Q)](screenshots/4-memory-quickview.png)

![A monitor: everything from its EDID and the current mode](screenshots/5-monitor-quickview.png)

## Sensors

Every sensor is a folder, every reading a file with the columns **Value, Min, Max, Average** (since Total Commander loaded the plugin) and an icon for its kind. Ctrl+R reads them again.

| Sensor | Readings | Needs |
|---|---|---|
| **CPU** | total load, average clock | nothing |
| | package and per-core temperatures (P- and E-cores on hybrid Intel CPUs), core max / average; package, IA-core, graphics and DRAM power (RAPL); effective clock of every core. AMD Ryzen / EPYC: Tctl/Tdie, CCD temperatures, package and core power | [PawnIO](https://pawnio.eu) and Total Commander running as administrator |
| **GPU** (every video card) | temperature, fan, power (of the limit), core and memory clock, core voltage, load, dedicated and shared memory, as far as the driver reports them (as in Task Manager) | nothing |
| **ACPI thermal zones** | the temperatures the firmware reports (on laptops often close to the CPU) | nothing |
| **Memory** | load, used, available, committed | nothing |
| **Drives** | temperature (NVMe with all its sensors, SATA from SMART), activity, read and write rate | nothing |
| **Battery** | charge level, remaining capacity, voltage, charge / discharge power, wear | nothing |
| **Network** (every connected physical adapter) | download and upload rate, totals | nothing |

![Sensors: one folder per sensor; the CPU with core temperatures, power and clocks (PawnIO), with Value, Min, Max and Average](screenshots/3-sensors.png)

![A video card (D3DKMT: temperature, clocks, load, memory) and an NVMe drive (all its temperature sensors, activity, read and write rate)](screenshots/7-sensors-gpu-drive.png)

**CPU temperature and power.** Windows does not give the core temperatures, power and core clocks to ordinary programs; only a kernel driver can read them. PCInfo has no driver of its own: it uses **PawnIO**, an open-source, signed driver that LibreHardwareMonitor and FanControl use too, with its signed modules *IntelMSR* and *AMDFamily17* that PCInfo carries inside. PawnIO admits administrator processes only, so Total Commander has to run as administrator. Without it, the Sensors folder holds **⚠ CPU temperature**, a file that says what is missing; all other sensors work anyway.

**Without PawnIO** the Sensors column and the Summary show the hottest **ACPI thermal zone** instead, labelled "ACPI 52 °C (not the CPU sensor)". Windows gives this value without a driver, but it is not the CPU's own sensor: the firmware (BIOS / embedded controller) publishes it for its fan control, measured wherever the board maker decided and updated every few seconds. It can differ from the core temperatures by 10 °C or more; a dummy 27.8 °C (common on desktop boards) is ignored.

![Total Commander without administrator rights: the CPU shows load and clock only, "⚠ CPU temperature" says what is missing (Quick View on the right)](screenshots/8-cpu-temperature-help.png)

**HWiNFO** is not needed. When it is found (running, in `%COMMANDER_PATH%\Utility\HWiNFO64`, in Program Files, on the `PATH`, or at `HWiNFO=` in the ini), the Sensors folder has **↗ Open HWiNFO**: Enter starts it or brings it to the front.

## Reports

The **Report** folder has the whole computer in four formats; F5 saves the one you need:

- **TXT**: aligned plain text, UTF-8;
- **Markdown**: tables, ready for GitHub or a forum that understands Markdown;
- **HTML**: one self-contained page with a table of contents and collapsible sections, light and dark (follows the browser);
- **JSON**: sections, devices and properties, plus all sensor readings with numeric values, for scripts.

![The HTML report](screenshots/6-report-html.png)

The format of the per-device files is `ItemFormat=` (txt by default), the formats in the Report folder are `ReportFormats=`.

## Columns and keys

PCInfo offers its own column set: **Value** (the summary of a section or device, or the current value of a reading), **Min**, **Max**, **Average** (readings only). They are also available as fields `PC Info.Value` etc. for your own column sets. `DefaultColumns=0` in the ini turns the default column set off.

| Key | Action |
|---|---|
| Enter, F3 | show the file in the Lister (`.html`, `.md`, `.json` open in their programs) |
| F5 | save the file (report, device, readings) to the other panel |
| Ctrl+R | read again: the root and the sections re-read the hardware, Sensors re-read the sensors |
| Enter on **↗ Open HWiNFO** | start HWiNFO or bring it to the front |

The plugin is read-only: nothing can be deleted, moved or changed.

**No Value / Min / Max columns, only sizes and dates?** Total Commander asks the plugin for its columns when you *enter* PC Info (from `\\\` or from another folder). It also remembers the view of every panel and tab: when a panel was in another view (for example *Full*) as you closed Total Commander and opens inside PC Info at the next start, it keeps that view, and the Size column then shows the size of the small text files, not the readings. Go up to `\\\` and enter **PC Info** again: the plugin's columns appear, and from then on Total Commander restores them at the next start too.

## Settings

`PCInfo.ini` next to the plugin (copy `PCInfo.ini.example`; all keys are optional):

```ini
[PCInfo]
Language=auto            ; auto (as Total Commander) | en | uk | ru
ItemFormat=txt           ; per-device files: txt | md | html | json
ReportFormats=txt,md,html,json
HideSerials=0            ; 1 = hide serial numbers, UUID, MAC, IP, Wi-Fi name, computer and user name, Bluetooth names
HWiNFO=                  ; path to HWiNFO64.exe for "Open HWiNFO" when it is not found by itself
SensorNames=auto         ; auto (plugin language) | english
DefaultColumns=1
```

## Privacy

- PCInfo only reads; it never writes to the system and makes **no network connections**. No telemetry, no update checks.
- Reports contain serial numbers, MAC and IP addresses, the name of your Wi-Fi network, your user name and the names of paired Bluetooth devices. Before you post a report, set `HideSerials=1`: these values become `••••••••` and the computer name becomes "PC".

## Limits

- CPU temperature and power need PawnIO and Total Commander running as administrator (64-bit Total Commander; Intel Core and AMD Ryzen / EPYC). Without them the CPU sensor shows load and average clock, and the ACPI thermal zone stands in as a rough value.
- Total Commander shows a tooltip only for truncated file names, not for long values in the columns; the full text is in the file (F3 or Ctrl+Q).
- GPU readings are what the display driver reports to Windows: some integrated GPUs report only the clock, a sleeping discrete GPU may report its last values.
- Fans and voltages of the motherboard are not read (they would need a driver for every monitoring chip).
- SMART of SATA disks is read without administrator rights where the disk driver allows it; otherwise the disk says so.
- Memory timings and chipset details beyond what Windows reports are not shown.
- Names of network connections and some audio devices come from Windows in the language of your Windows.
- Total Commander shows `꞉` (U+A789) instead of `:` and `∕` instead of `/` in names.
- The public (external) IP address is not shown: only a server on the internet can tell it, and PCInfo makes no network connections.
- The hardware is read when you open the plugin; press Ctrl+R to read it again.

## Changelog

### 1.3.1 (2026-11-29)
- Loads on Windows 7 and 8.1 again: the plugin no longer requires a function that exists only since Windows 8. Thanks, petermad!

### 1.3 (2026-11-29)
- Without PawnIO, the Sensors column and the Summary show the hottest ACPI thermal zone, labelled "not the CPU sensor"; "⚠ CPU temperature" explains what this value is.
- Short values in the columns ("PawnIO needed"); the full explanation stays in the file.
- A wider Value column in the plugin's own column set.
- Thanks, beb!

### 1.2 (2026-11-29)
- **Bluetooth**: adapter, Bluetooth version (from the LMP version of the radio), chip maker, address, driver, paired and connected devices; also in the Network line of the summary.
- The user name in System › Operating system.
- Volumes show used space and percentage: `NTFS, used 45.1 GB of 183 GB (25 %), free 138 GB`.
- Thanks, KozakMak, for the comparison with fastfetch!

### 1.1 (2026-11-29)
- Sensors are read by the plugin itself; HWiNFO is no longer needed (when it is found, **↗ Open HWiNFO** starts it).
- New sensors without administrator rights: GPU (temperature, fan, clocks, voltage, load, memory), ACPI thermal zones, drive temperatures and activity, memory, battery, network throughput, CPU load and clock.
- CPU core and package temperatures, power (RAPL) and effective core clocks through the PawnIO driver (Intel Core, AMD Ryzen / EPYC), when Total Commander runs as administrator.

### 1.0 (2026-11-28)
First public version.

## License

Freeware: free for private and commercial use; you may share the unchanged zip. The source code is not published. See [LICENSE](LICENSE).

PCInfo carries the signed PawnIO modules *IntelMSR* and *AMDFamily17* by namazso ([PawnIO.Modules](https://github.com/namazso/PawnIO.Modules), LGPL-2.1-or-later, text in `PawnIO-modules-LGPL-2.1.txt` in the zip). They are separate works: you may extract them, and a file `IntelMSR.bin` or `AMDFamily17.bin` next to the plugin is used instead of the built-in one. PawnIO itself is not included; it is installed from [pawnio.eu](https://pawnio.eu).

Bugs and ideas: [issues](https://github.com/sergiokapone/tc-pcinfo/issues).

## Support

PCInfo is free and has no ads or paid version. If it is useful to you, you can support its development:

- **[monobank jar](https://send.monobank.ua/jar/7EiyaxfeWZ)** (cards of any bank, Apple Pay / Google Pay),
- or the **Sponsor** button at the top of this repository.

A star on GitHub and a word on the Total Commander forum help too. Thank you!
