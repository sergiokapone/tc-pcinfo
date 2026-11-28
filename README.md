# PCInfo — your computer's hardware in Total Commander

**PCInfo** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows the hardware of your computer as a virtual folder, a little like HWiNFO's summary: processor, memory modules, video cards and monitors, disks with their health, network adapters, audio, PCI/USB devices and the battery. Every device is a small text file you can view with F3, and the whole report can be saved as **TXT, Markdown, HTML or JSON**. Live **sensors** (temperatures, voltages, fans, clocks, power) come from [HWiNFO](https://www.hwinfo.com/) when it runs.

- **No driver, no administrator rights.** Everything is read with Windows' own interfaces (SMBIOS, CPUID, SetupAPI, DXGI, EDID, storage queries, IP Helper, WLAN API, battery queries).
- **Fast.** The whole computer is read in about 0.1 second.
- **Columns** with a one-line summary of every section and device; for sensors: Value, Min, Max, Average.
- **Reports** for a forum post or a support request, with `HideSerials=1` to hide serial numbers, MAC and IP addresses, the Wi-Fi name and the computer name.
- **Own icons** for every kind of device and reading.
- 32-bit and 64-bit, English / Ukrainian / Russian (follows Total Commander), only system DLLs.

Freeware. Version **1.0**. [Download](https://github.com/sergiokapone/tc-pcinfo/releases/latest) · [Forum thread](https://www.ghisler.ch/board/viewtopic.php?t=88292)

[![Support the author](https://img.shields.io/badge/Support-monobank%20jar-ffcc00?logo=buymeacoffee&logoColor=black)](https://send.monobank.ua/jar/7EiyaxfeWZ) — PCInfo is free; if it is useful to you, a small donation helps to keep it going.

![The root of PC Info with a summary of every section, and the Storage folder](screenshots/1-root.png)

---

## Contents

- [Installation](#installation)
- [What you see](#what-you-see)
- [Sensors (HWiNFO)](#sensors-hwinfo)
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

1. Download `PCInfo-1.0.zip` from the [releases page](https://github.com/sergiokapone/tc-pcinfo/releases/latest).
2. Open the zip in Total Commander (Enter on it) and confirm the installation. Total Commander copies the plugin to `plugins\wfx\PCInfo` and registers it.
3. Open **Network Neighborhood** (the "Network" button of the drive bar, or type `\\\` in the command line) and enter **PC Info**.

Manual installation: copy `PCInfo.wfx` and `PCInfo.wfx64` into one folder and add it under *Configuration › Options › Plugins › File system plugins (.WFX) › Add*.

**Requirements:** Total Commander (tested with 11.58, 64-bit; the 32-bit build is included), Windows 10 or 11. Optional: [HWiNFO](https://www.hwinfo.com/) for sensors.

## What you see

| Folder | Contents |
|---|---|
| **≡ Summary** | the whole computer on one page |
| **Report** | the full report as `.txt`, `.md`, `.html`, `.json` (F5 saves it) |
| **System** | operating system (version, build, install date, uptime), computer (maker, model, chassis), motherboard with its expansion slots, BIOS / UEFI, security and virtualization (TPM, Secure Boot, hardware virtualization, hypervisor, VBS) |
| **Processor** | model, CPUID signature, socket, microcode, cores / threads (performance and efficient cores on hybrid CPUs), clocks, caches, instruction sets, x86-64 level |
| **Memory** | overview (installed, used, page file, kernel pools, slots, maximum) and every module: size, type, speed (rated / configured), ranks, voltage, maker, part number |
| **Video** | every video card (video memory, PCIe link now and maximum, driver version and date, video BIOS) and every monitor from its EDID (model, size in inches, native resolution, frequency range, input, HDR, current mode) |
| **Storage** | every disk: model, capacity, SSD / HDD, interface, firmware, TRIM, partition style, volumes; **NVMe health** (temperature, percentage used, data read / written, power-on hours, unsafe shutdowns, media errors) or **SMART** attributes of SATA disks |
| **Network** | every adapter: state, speed, MAC, IPv4 / IPv6, gateway, DNS, DHCP; Wi-Fi network, standard, signal, channel, security; virtual adapters are marked |
| **Audio** | sound devices with their drivers, active playback and recording endpoints |
| **Devices** | all PCI devices (vendor, class, PCIe link) and USB devices (VID:PID) |
| **Battery** | (laptops) design and full-charge capacity, wear, cycle count, charge, voltage, state |
| **Sensors** | live readings from HWiNFO, see below |

Every folder starts with **≡ &lt;section&gt;**, all of its devices in one file. F3 (or Enter) shows a file in the Lister, Ctrl+Q in the other panel, F5 copies it out.

![F3 on a disk: NVMe health, volumes](screenshots/2-disk-lister.png)

![A memory module in Quick View (Ctrl+Q)](screenshots/4-memory-quickview.png)

![A monitor: everything from its EDID and the current mode](screenshots/5-monitor-quickview.png)

## Sensors (HWiNFO)

Temperatures, voltages, fan speeds, clocks, power and load need a kernel driver to read. PCInfo has none on purpose; it shows what **HWiNFO** publishes through its shared memory:

1. Start HWiNFO (64-bit), open **Settings** and check **Shared Memory Support**.
2. Open the **Sensors** window (it may be minimized to the tray).
3. In Total Commander open **PC Info › Sensors** (Ctrl+R refreshes the values).

Every HWiNFO sensor is a folder, every reading a file with the columns **Value, Min, Max, Average** and an icon for its kind. When HWiNFO is not running or its shared memory is off, the folder holds one file, **⚠ Sensors not available**, that says what to do; Enter on it starts HWiNFO when it is found (the running HWiNFO, `%COMMANDER_PATH%\Utility\HWiNFO64`, Program Files, `PATH`, or `HWiNFO=` in the ini).

In the free version of HWiNFO the shared memory stays on for 12 hours, then it has to be switched on again.

![Sensors: one folder per HWiNFO sensor; readings with Value, Min, Max and Average](screenshots/3-sensors.png)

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
| Ctrl+R | read again: the root and the sections re-read the hardware, Sensors re-read HWiNFO |
| Enter on **⚠ Sensors not available** | start HWiNFO |

The plugin is read-only: nothing can be deleted, moved or changed.

## Settings

`PCInfo.ini` next to the plugin (copy `PCInfo.ini.example`; all keys are optional):

```ini
[PCInfo]
Language=auto            ; auto (as Total Commander) | en | uk | ru
ItemFormat=txt           ; per-device files: txt | md | html | json
ReportFormats=txt,md,html,json
HideSerials=0            ; 1 = hide serial numbers, UUID, MAC, IP, Wi-Fi name, computer name
HWiNFO=                  ; path to HWiNFO64.exe when it is not found by itself
SensorNames=auto         ; auto | hwinfo | english (HWiNFO's original English names)
DefaultColumns=1
```

## Privacy

- PCInfo only reads; it never writes to the system and makes **no network connections**. No telemetry, no update checks.
- Reports contain serial numbers, MAC and IP addresses and the name of your Wi-Fi network. Before you post a report, set `HideSerials=1`: these values become `••••••••`, the computer name becomes "PC", and the serial number that HWiNFO puts into disk sensor names is hidden too.

## Limits

- Sensors need HWiNFO with Shared Memory Support; without it there are no temperatures except those of NVMe disks (and SATA disks when SMART can be read).
- SMART of SATA disks is read without administrator rights where the disk driver allows it; otherwise the disk says so.
- Memory timings, chipset and GPU core details beyond what Windows reports need a driver and are not shown (HWiNFO's sensors show the timings).
- Names of network connections and some audio devices come from Windows in the language of your Windows.
- Total Commander shows `꞉` (U+A789) instead of `:` and `∕` instead of `/` in names.
- The values are read when you open the plugin; press Ctrl+R to read them again.

## Changelog

### 1.0 (2026-11-28)
First public version.

## License

Freeware: free for private and commercial use; you may share the unchanged zip. The source code is not published. See [LICENSE](LICENSE).

Bugs and ideas: [issues](https://github.com/sergiokapone/tc-pcinfo/issues).

## Support

PCInfo is free and has no ads or paid version. If it is useful to you, you can support its development:

- **[monobank jar](https://send.monobank.ua/jar/7EiyaxfeWZ)** (cards of any bank, Apple Pay / Google Pay),
- or the **Sponsor** button at the top of this repository.

A star on GitHub and a word on the Total Commander forum help too. Thank you!
