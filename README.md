<p align="center"><img src="logo.png" width="160" alt="AMNETPRO"></p>

# AMNETPRO RSLogixScan

Allen-Bradley ControlLogix / CompactLogix tag scanner. RSLogixScan finds Logix controllers on the
network, uploads their tag lists and data types (UDTs), reads every value and makes a tag list. It also
listens passively on a mirror port, to show which tags the existing HMI or SCADA reads and writes.
RSLogixScan only reads: writing to a controller is disabled in the program.

## Download

Get the latest **AMNETPRO-RSLogixScan-Setup.exe** from the [Releases](../../releases/latest) page and run it.

Requirements:
- Windows 10 or 11, 64-bit.
- Optional, for passive listening on a mirror port: [Wireshark](https://www.wireshark.org/download.html) with Npcap.
  Take the Windows x64 Installer, run it as administrator and tick "Install Npcap".

## Features

- ListIdentity discovery of EtherNet/IP devices; add a controller by IP.
- Chassis browse (modules in every slot); the controller slot is found automatically.
- Controller name, catalog number, firmware revision, serial number and mode.
- Full tag list (controller and program scope) and all data types, with every value: structures member
  by member, arrays element by element.
- Polling with change highlighting, change counts and min / max.
- Passive: mirror-port capture and capture files; HMI tags tab of what the HMI / SCADA reads and writes.
- Site projects, notes, branded Excel / PDF tag lists, CSV / JSON. Built-in demo controller.

## License

Copyright © 2026 AMNETPRO. All rights reserved.
This repository only hosts the installer. The software is proprietary; using it means you accept the
license shown during installation (LICENSE.txt in the installation folder). The source code is not published.

Allen-Bradley, ControlLogix, CompactLogix, RSLogix and Studio 5000 are trademarks of Rockwell Automation.
RSLogixScan is not made or endorsed by Rockwell Automation.
