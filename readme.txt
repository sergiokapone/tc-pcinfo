PCInfo 1.0 - your computer's hardware in Total Commander (file system plugin, 32 and 64 bit)
===========================================================================================

PCInfo shows the hardware of this computer as a virtual folder in Network Neighborhood
("PC Info"): processor, memory modules, video cards and monitors, disks with their health,
network adapters, audio, PCI/USB devices and the battery. Every device is a small text
file (F3 to view, F5 to save); the whole report can be saved as TXT, Markdown, HTML or
JSON. Live sensors (temperatures, voltages, fans, clocks, power) come from HWiNFO.
No driver and no administrator rights are needed.

INSTALLATION
  Open PCInfo-1.0.zip in Total Commander and confirm. Then: Network Neighborhood
  (\\\ in the command line) -> "PC Info".

FOLDERS
  ≡ Summary     the whole computer on one page
  Report        the full report as .txt / .md / .html / .json (F5 saves it)
  System        OS, computer, motherboard and slots, BIOS/UEFI, TPM, Secure Boot, virtualization
  Processor     model, CPUID signature, microcode, cores/threads (P/E), clocks, caches,
                instruction sets, x86-64 level
  Memory        overview and every module (size, type, speed, ranks, voltage, part number)
  Video         video cards (memory, PCIe link, driver) and monitors from their EDID
  Storage       disks: model, interface, firmware, TRIM, volumes; NVMe health or SMART
  Network       adapters, addresses, Wi-Fi details; virtual adapters are marked
  Audio         sound devices and active endpoints
  Devices       all PCI devices (with PCIe link) and USB devices (VID:PID)
  Battery       (laptops) design / full capacity, wear, cycles, state
  Sensors       live readings from HWiNFO (see below)
  Every folder starts with "≡ <section>" = all of its devices in one file.

SENSORS (HWiNFO)
  1. Start HWiNFO64, Settings -> check "Shared Memory Support".
  2. Open the Sensors window (it may be minimized to the tray).
  3. PC Info -> Sensors; Ctrl+R refreshes the values.
  Every sensor is a folder, every reading a file with the columns Value, Min, Max, Average.
  Without HWiNFO the folder holds "⚠ Sensors not available" with these steps; Enter on it
  starts HWiNFO when it is found. In the free HWiNFO the shared memory stays on 12 hours.

KEYS
  Enter / F3    view the file (.html, .md, .json open in their programs)
  F5            save the file to the other panel
  Ctrl+R        read again (hardware in the root and sections, HWiNFO in Sensors)
  The plugin is read-only.

SETTINGS (PCInfo.ini next to the plugin; see PCInfo.ini.example)
  Language=auto            auto (as Total Commander) | en | uk | ru
  ItemFormat=txt           per-device files: txt | md | html | json
  ReportFormats=txt,md,html,json
  HideSerials=0            1 = hide serials, UUID, MAC, IP, Wi-Fi name, computer name
  HWiNFO=                  path to HWiNFO64.exe when it is not found by itself
  SensorNames=auto         auto | hwinfo | english
  DefaultColumns=1         0 = no own column set

PRIVACY
  PCInfo only reads and makes no network connections. Reports contain serial numbers,
  MAC/IP addresses and your Wi-Fi name: set HideSerials=1 before posting a report.

LIMITS
  - Sensors need HWiNFO with Shared Memory Support.
  - SMART of SATA disks is read where the disk driver allows it without admin rights.
  - Names of network connections and some devices come from Windows in its language.
  - Total Commander shows ꞉ instead of : and ∕ instead of / in names.

Freeware, see LICENSE.txt. Bugs and ideas: https://github.com/sergiokapone/tc-pcinfo
