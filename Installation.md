# Installation

BabySharkXML runs on Linux and needs raw packet capture access. The Debian
package is the recommended installation method; building from source is also
supported.

## Requirements

| Requirement | Notes |
| --- | --- |
| Linux | Tested on Debian and Ubuntu |
| A terminal with ncurses | Local console, serial console, or SSH |
| `libpcap` >= 1.5 | Packet capture (`pcap_set_immediate_mode`) |
| `libncurses` >= 6.0 | Terminal user interface |
| Capture privileges | `CAP_NET_RAW` and `CAP_NET_ADMIN`, or root |

Build prerequisites are larger; see
[Building and Testing](Building-and-Testing).

## Install the Debian package

Download the latest package from the
[releases page](https://github.com/verbreda/babysharkxml/releases), then run:

```bash
sudo dpkg -i babysharkxml_<version>_amd64.deb
```

If dependency resolution is needed:

```bash
sudo apt-get install -f
```

The package installs:

* `/usr/sbin/babysharkxml` — the executable
* `/usr/share/babysharkxml/configs` — parser format and view table XML files
* `/usr/share/doc/babysharkxml` — README and license

### Capture capabilities

The package's `postinst` grants the two capabilities needed for capture:

```bash
sudo getcap /usr/sbin/babysharkxml
# /usr/sbin/babysharkxml cap_net_admin,cap_net_raw=eip
```

`libcap2-bin` is a package dependency so `setcap` and `getcap` are available.
If you build a package with `-DBABYSHARK_DEB_SETCAP=OFF`, apply the capabilities
manually:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/babysharkxml
```

Without capabilities, start the program as root:

```bash
sudo babysharkxml
```

A plain `cmake --install` does **not** run the Debian postinst and does not
change capabilities.

## Build and install from source

```bash
git clone --recurse-submodules https://github.com/verbreda/babysharkxml.git
cd babysharkxml
./build_all.sh
sudo dpkg -i build/release/babysharkxml_*.deb
```

The `pcap_iface_mgr` dependency is included as a git submodule. For manual
CMake commands, test builds, and options, see
[Building and Testing](Building-and-Testing).

## Run without installing

From the source tree:

```bash
./build/release/babysharkxml
```

The source-tree run finds parser/view XMLs in `./babyshark_cfgs`. Add
capabilities to that binary if you do not want to use `sudo`:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip build/release/babysharkxml
```

## Uninstall

```bash
sudo dpkg -r babysharkxml
```

Custom appearance files in `$HOME/babyshark.xml` are not removed automatically.
