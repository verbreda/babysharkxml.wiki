<p align="center">
  <img src="babyshark-banner.jpg" alt="BabySharkXML" width="100%">
</p>

# BabySharkXML Wiki

**BabySharkXML** is a text-based, ncurses network monitoring and packet-debugging
tool driven by XML parser and view definitions. It targets embedded Linux
systems, serial consoles, and SSH sessions where a display manager is
unavailable or X11 forwarding is unwanted. It captures and displays packets
only; packet transmission is intentionally not supported.

The primary goal is to monitor specific packet **streams** — packets that share
the same source and destination MAC, IP, port, VLAN, and PCP values — and to
show live per-stream totals and bandwidth.

## Features

* XML-defined packet formats, decision chains, and view table layouts
* Interface discovery and libpcap capture through the vendored
  `pcap_iface_mgr` library
* Per-interface and per-stream byte, packet, and bandwidth statistics
* RAW packet view with hex, decoded, and bandwidth-graph modes
* Lst page with a rolling packet list and hex/decode detail view
* Log page with time-stamped application diagnostics by severity and module
* Bandwidth history graph with adjustable zoom window and auto-scaling axis
* Non-blocking status/error notices in the input line
* Configurable ncurses themes (built-in defaults plus XML-defined themes)
* Example format definitions for Ethernet, VLAN/QinQ, IPv4, IPv6, ARP, MPLS,
  PTP (L2 1588v2), AVTP, ICMP, IGMP, TCP, UDP, and BPDU
* Debian package that installs the parser/view configs and grants capture
  capabilities through its `postinst`

## Quick start

Install the Debian package from the
[releases page](https://github.com/verbreda/babysharkxml/releases):

```bash
sudo dpkg -i babysharkxml_<version>_amd64.deb
babysharkxml
```

The package installs the binary to `/usr/sbin/babysharkxml`, configuration
files to `/usr/share/babysharkxml/configs`, and documentation to
`/usr/share/doc/babysharkxml`. The `postinst` grants `cap_net_raw` and
`cap_net_admin` so capture works without running the whole program as root.

## Documentation

| Page | Contents |
| --- | --- |
| [Installation](Installation) | Packages, prerequisites, capabilities, uninstalling |
| [Usage](Usage) | Command line, capture workflow, keyboard reference |
| [Views and Keys](Views-and-Keys) | What each screen shows |
| [Configuration](Configuration) | Parser/view XML files, themes, appearance |
| [Supported Protocols](Supported-Protocols) | Built-in XML formats and limitations |
| [Building and Testing](Building-and-Testing) | CMake builds, tests, cppcheck, sanitizers |
| [CI and Releases](CI-and-Releases) | GitHub Actions, GitLab CI, release process |
| [Architecture](Architecture) | Source layout, packet flow, threading |
| [Troubleshooting](Troubleshooting) | Permissions, configs, filters, terminal issues |

## Project links

* Repository: <https://github.com/verbreda/babysharkxml>
* Releases: <https://github.com/verbreda/babysharkxml/releases>
* Issues: <https://github.com/verbreda/babysharkxml/issues>
* CI status: <https://github.com/verbreda/babysharkxml/actions/workflows/ci.yml>
* License: [MIT](https://github.com/verbreda/babysharkxml/blob/main/LICENSE)
