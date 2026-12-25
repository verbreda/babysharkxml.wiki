# Troubleshooting

## Capture fails or no packets appear

BabySharkXML needs `CAP_NET_RAW` and `CAP_NET_ADMIN`, or root.

Check the installed binary:

```bash
getcap /usr/sbin/babysharkxml
```

Expected:

```text
/usr/sbin/babysharkxml cap_net_admin,cap_net_raw=eip
```

If the output is empty, apply the capabilities:

```bash
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/babysharkxml
```

`libcap2-bin` provides `getcap` and `setcap` and is a package dependency.
Without capabilities, run as root:

```bash
sudo babysharkxml
```

## Configuration is not being loaded

Parser and view XML files are searched in:

1. `/usr/share/babysharkxml/configs`
2. `./configs` (relative to the current working directory)

Check that the files are present and that the installed package includes them:

```bash
ls /usr/share/babysharkxml/configs
```

Parser and view errors are recorded on the **Log** page with time, severity,
and module; command-line errors are also written to stderr. The parser requires
a valid `eth.dst-mac` start field and valid type/length combinations:

* MAC fields 48 bits, IPv4 32 bits, IPv6 128 bits
* signed fields 1–32 bits, unsigned 1–64 bits
* non-bytearray fields need an explicit `lengthBytes` or `lengthBits`
* only bytearray fields may use `lengthField`

Press **L** to reload parser and view configs after editing them; completed
reloads rebuild the table pages, so layout changes take effect without a
restart. A failed reload leaves the previous parser and tables active.

## Appearance file is not being found

`$HOME/babyshark.xml` is the default appearance file (themes and selected
theme). Pass an explicit path if `sudo` changes `HOME`:

```bash
sudo babysharkxml /home/you/babyshark.xml
```

Pressing **S** saves the appearance file; it does not rewrite parser/view XMLs.

## The interface list is empty

* Confirm libpcap sees interfaces: `tcpdump -D` or `ip link`.
* Press **R** on the **IF** page to re-query interfaces after a link change.
* Wireless/Bluetooth interfaces must be up and may need driver support.

## The capture filter is rejected

Filters use libpcap syntax. See the
[pcap-filter manual](https://www.tcpdump.org/manpages/pcap-filter.7.html).
An invalid expression is shown as a brief input-line notice on the IF page and
the previous filter is kept.

## Colors look wrong or the display is garbled

* Set `TERM` correctly, for example `export TERM=xterm-256color`.
* Try `babysharkxml --no-color` (or `--no-colors`).
* Use a larger terminal; the table views need enough columns and rows.
* Press **U** to disable mouse support if escape sequences confuse the terminal.

## IPv6 packets are not decoded past the base header

Extension-header chains (Hop-by-Hop, Routing, Destination Options, Fragment)
are not traversed yet. The base IPv6 header and addresses are shown, but
upper-layer protocols behind an extension header are not decoded. This is a
known limitation tracked in `TODO.txt`.

## Debugging with gdb

Capture requires privileges, so gdb must run as root or with the same
capabilities. To avoid a password prompt each time, add a sudoers rule:

```bash
sudo visudo
```

```text
<username> ALL=(root) NOPASSWD:/usr/bin/gdb
```

## Reporting an issue

Include:

* BabySharkXML version (`babysharkxml --version`)
* Distribution and kernel version
* Interface type and the command line used
* Any stderr output
* Whether `getcap` shows the expected capabilities

Open issues at <https://github.com/verbreda/babysharkxml/issues>.
