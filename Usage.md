# Usage

## Starting BabySharkXML

```text
Usage: babysharkxml [options] [config-file]

Options:
  -h, --help        show this help and exit
  -v, --version     show the version and exit
      --no-color    disable terminal colors
  config-file       optional XML file for themes/appearance (default: ~/babyshark.xml)
```

Parser and view XML files are loaded from:

1. `/usr/share/babysharkxml/configs` (installed location)
2. `./configs` relative to the current working directory (source tree)

All `.xml` files found in those directories are loaded. The file passed on the
command line, or `~/babyshark.xml` by default, stores the selected theme and
theme colors. Press **S** to save it.

BabySharkXML captures and displays packets only. Packet transmission is not
supported by design.

The program needs capture privileges. See [Installation](Installation) for the
capability setup.

## Typical capture workflow

1. Open the **IF** view. Select an interface with the arrow keys.
2. Optionally press **F** to set a libpcap capture filter. The filter uses
   [pcap-filter syntax](https://www.tcpdump.org/manpages/pcap-filter.7.html).
3. Press **space** to start or stop receive capture on the selected interface.
4. Use the arrow keys or the top menu bar to move between views.
5. Use **p** to pause or resume capture processing and statistics updates.
6. Press **q** or **Ctrl-C** to quit.

Captured packets are parsed by the active XML format graph and classified into
streams using the fields marked `hash="true"` in the parser definitions. Each
stream shows packet/byte/bandwidth statistics.

## Global keys

| Key | Action |
| --- | --- |
| Left / Right arrow | Change view |
| Up / Down arrow | Move selection (or scroll where supported) |
| Page Up / Page Down | Move selection by ten entries (page-scroll on Help) |
| Home / End | Jump to first/last entry |
| `?` | Open the Help view |
| `U` | Toggle mouse support |
| `p` | Pause or resume capture processing and statistics |
| `L` | (Re)load parser/view XML configs |
| `S` | Save themes/appearance to the config file |
| `Ctrl-C`, `q`, `Q` | Quit |

## Page-specific keys

| Key | Action | Pages |
| --- | --- | --- |
| `space` | Toggle receive capture on/off | IF |
| `R` | Reload interfaces after an address change | IF |
| `F` | Set capture filter | IF |
| `F` | Lock/unlock stream (prevent age-out) | L2, L3, Raw |
| `C` | Clear stream/list data or log messages | L2, L3, Lst, Log |
| `S` | Clear stream statistics | L2, L3 |
| `B` | Sort streams by bandwidth | L2, L3 |
| `M` | Sort streams by destination MAC | L2, L3 |
| `TAB` | Toggle hex/decode (and graph on Raw) | Raw, Lst |
| `+` / `-` / `=` | Zoom bandwidth graph window in/out | Raw |
| Page Up / Page Down | Scroll packet view one line | Raw |
| Ctrl+Up / Ctrl+Down | Scroll packet view one line | Log |
| Ctrl+Page Up / Ctrl+Page Down | Scroll packet view one page | Log |
| Ctrl+Home / Ctrl+End | Scroll packet view to start/end | Raw, Log |
| `W` | Toggle Wire/Data byte columns | Stat |
| Up / Down | Select theme | Opts |
| Up / Down / PgUp / PgDn / Home / End | Scroll help text | Help |

## Mouse

Mouse support is enabled by default and can be toggled with **U**. Click the top
menu to change views or select rows in list views.

## Notes

* Pressing **L** reloads parser and view XML files, rebuilds streams/logs from
  the new parser definitions, and rebuilds the table pages so layout changes
  take effect without restarting.
* Errors and status notices appear briefly in the input line at the bottom of
  the screen. They do not block capture, statistics, or keyboard input.
* Pressing **S** writes the selected theme and all theme colors to the
  appearance config path; parser/view XML files are not rewritten.
* If capture privileges are missing, the interface list may still appear but
  opening an interface fails. Check [Troubleshooting](Troubleshooting).
