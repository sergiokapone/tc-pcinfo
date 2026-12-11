PCInfo 1.8.4 - your computer's hardware in Total Commander (file system plugin, 32 and 64 bit)
============================================================================================

PCInfo shows the hardware of this computer as a virtual folder in Network Neighborhood
("PC Info"): processor, memory modules, video cards and monitors, disks with their health,
network adapters and Bluetooth, audio, PCI/USB devices and the battery. Every device is a small text
file (F3 to view, F5 to save); the whole report can be saved as TXT, Markdown, HTML or
JSON. Live sensors (GPU, drives, memory, battery, network, CPU load) are read by the
plugin itself. Works out of the box: no driver of its own, no administrator rights,
nothing else to install. Optional: CPU temperature and power come from the free PawnIO
driver when it is installed and Total Commander runs as administrator.
Requires Windows 7 or later (tested on Windows 10).

INSTALLATION
  Open PCInfo-1.8.4.zip in Total Commander and confirm. Then: Network Neighborhood
  (\\\ in the command line) -> "PC Info".

FOLDERS
  Summary       the whole computer on one page
  Check-up      problems (⚠) and tips (ℹ) found in the hardware data, and what is fine (✓)
  → Report      the full report as .txt / .md / .html / .json (F5 saves it)
  → History     configuration changes; drive and battery health over the days; sensor logs (CSV)
  System        OS (with user), computer, motherboard and slots, BIOS/UEFI, TPM, Secure Boot, virtualization
  Processor     model, CPUID signature, microcode, cores/threads (P/E), clocks, caches,
                instruction sets, x86-64 level
  Memory        overview and every module (size, type, speed, ranks, voltage, part number)
  Video         video cards (memory, PCIe link, driver) and monitors from their EDID
  Storage       disks: model, interface, firmware, TRIM, volumes (used %); NVMe health or SMART;
                "Disk N - SMART": the whole NVMe health, error and self-test logs /
                full SMART table
  Network       adapters, addresses, Wi-Fi details; virtual adapters are marked;
                Bluetooth: version, chip maker, driver, paired devices
  Audio         sound devices and active endpoints
  Devices       all PCI devices (with PCIe link) and USB devices (VID:PID)
  Battery       (laptops) design / full capacity, wear, cycles, state
  Diagnostics   Crash log (blue screens with the likely cause, power losses, hardware,
                disk and video driver errors from the event log, 90 days), Upgrade
                (memory / M.2 slots, maximum), Used PC check (age, drive hours, unsafe
                shutdowns, battery), Windows 11 readiness
  Device Manager  devices with errors (Enter = properties of the device), disabled
                devices, scan for hardware changes
  Drivers       drivers with date and age, the maker's driver page, SAVE THE DRIVERS to
                a folder / RESTORE THEM (progress window, restore.cmd; needs
                administrator rights, Windows 10 1607+)
  Sensors       live readings (see below)
  Every folder holds a file named like the folder (e.g. "Memory") = all of its devices in one file.

SENSORS
  Every sensor is a folder, every reading a file with the columns Value, Min, Max, Average
  (since Total Commander loaded the plugin); Ctrl+R reads them again.
  Without administrator rights:
    CPU      total load, average clock
    GPU      temperature, fan, power, core / memory clock, voltage, load, memory
             (what the display driver reports, as in Task Manager)
    ACPI     thermal zones of the firmware
    Memory   load, used, available, committed
    Drives   temperature (NVMe / SMART), activity, read / write rate
    Battery  charge, capacity, voltage, charge / discharge power, wear
    Network  download / upload rate of every connected adapter
  With PawnIO (https://pawnio.eu) and Total Commander running as administrator:
    CPU      package and core temperatures, power (package, cores, graphics, DRAM),
             effective clock of every core (Intel Core; AMD Ryzen / EPYC: Tctl/Tdie,
             CCD temperatures, power)
    Fans     every connected fan of a desktop board (Nuvoton NCT6779D and later,
             ITE) or the fan of a ThinkPad; read only
  Without PawnIO the folder holds "CPU temperature" that says what is missing, and
  the column / Summary show the ACPI thermal zone, labelled "not the CPU sensor": a
  firmware value, often near the CPU, that can differ from the cores by 10 °C or more.
  When HWiNFO is found, "Open HWiNFO" starts it (Enter).

KEYS
  Enter / F3    view the file (.html, .md, .json open in their programs)
  F5            save the file to the other panel
  Ctrl+R        read again (hardware in the root and sections, sensors in Sensors)
  Enter on "Record to CSV" (Sensors): record the sensors into History until Enter again
  F8 in History deletes a sensor log; otherwise the plugin is read-only.

SETTINGS (PCInfo.ini next to the plugin; see PCInfo.ini.example)
  Language=auto            auto (as Total Commander) | en | uk | ru
  ItemFormat=txt           per-device files: txt | md | html | json
  ReportFormats=txt,md,html,json
  HideSerials=0            1 = hide serials, UUID, product keys, MAC, IP, Wi-Fi name, computer/user name
  HWiNFO=                  path to HWiNFO64.exe for "Open HWiNFO" when it is not found
  SensorNames=auto         auto (plugin language) | english
  DefaultColumns=1         0 = no own column set
  HistoryDir=              folder of the history (empty = History next to the plugin)
  DiskHistory=1            0 = no daily drive health rows
  ConfigHistory=1          0 = no log of configuration changes
  BatteryHistory=1         0 = no daily battery rows
  SensorLogInterval=2      seconds between two rows of a sensor log
  SettingsEntry=1          0 = no row "Settings" in the root (it opens a window with all of this)
  Theme=auto               theme of the settings window: auto | light | dark
  DeviceManager=1          0 = no folders "Device Manager" and "Drivers"
  DriverAgeYears=3         a driver older than this is marked as possibly outdated
  DriversDir=              folder for the saved drivers (empty = Drivers next to the plugin)
  [DriverSites]            maker=address of the driver page ({model} {name} {vendor})

PRIVACY
  PCInfo reads the hardware and makes no network connections; it writes only its own
  History folder. Reports contain serial numbers, MAC/IP addresses, your Wi-Fi and
  user name: set HideSerials=1 before posting a report.

LIMITS
  - CPU temperature and power and the fans need PawnIO and Total Commander as
    administrator (64-bit). Fans of laptops other than ThinkPads are not read.
  - SMART of SATA disks is read where the disk driver allows it without admin rights;
    thresholds need admin rights; error / self-test logs are read for NVMe only.
  - The crash log needs the Windows Event Log service.
  - Names of network connections and some devices come from Windows in its language.
  - No public IP address: only a server on the internet knows it.
  - Total Commander shows ꞉ instead of : and ∕ instead of / in names.

Freeware, see LICENSE.txt. The PawnIO modules inside are LGPL-2.1, see
PawnIO-modules-LGPL-2.1.txt. Bugs and ideas: https://github.com/sergiokapone/tc-pcinfo
