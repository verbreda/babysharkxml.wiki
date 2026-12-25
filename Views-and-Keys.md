# Views and Keys

BabySharkXML's top bar switches between the interface view, the configured
table views, and the built-in utility views. Use the left and right arrow keys,
or click a menu item with the mouse. A full key reference is in
[Usage](Usage).

| View | Purpose |
| --- | --- |
| **IF** | Interfaces, capture control, capture filter, per-interface counters |
| **L2 / L3 / …** | Stream tables generated from `view_*.xml` definitions |
| **RAW** | Selected stream packet with hex, decoded, and bandwidth graph views |
| **Lst** | Rolling packet list with hex/decode detail view |
| **Log** | Application diagnostics by time, severity, and module |
| **STAT** | Per-interface receive counters and bandwidth |
| **OPTS** | Color theme selection |
| **HELP** | Built-in key reference |

The table views are not hard-coded: each `view_*.xml` file found in the config
directories adds a table page. The installed examples define **L2** and **L3**
pages.

## IF — Interfaces

Shows every interface discovered by libpcap with its identifier, name, MAC
address, IPv4 address, and capture status. The input row shows receive totals,
bandwidth, oversized frames, and parser-rejected frame counts for the selected
interface.

* **space** opens or closes the selected interface for receive capture.
* **F** sets the libpcap capture filter. Invalid filters are reported and the
  previous filter is kept.
* **R** re-queries interfaces, useful after an address change.
* Arrow keys, Home/End, and Page Up/Page Down select an interface.
* Clicking or double-clicking a row selects/toggles an interface.

## L2 / L3 — XML-configured stream tables

Each table page is defined by a `<table>` in a view XML file. Columns select
values from the parsed packet fields (`eth.dst-mac`, `ipv4.src-address`, …),
special fields (`index`, `src-port-idx`), stream statistics (`stats.packet-count`,
`stats.data-bytes`, `stats.data-bw-bps`, `stats.peak-data-bw-bps`), or regex
patterns matching field names.

Common table keys:

* **B** sorts by bandwidth.
* **M** sorts by destination MAC address.
* **S** clears stream statistics.
* **C** clears all stream data.
* **F** locks/unlocks the selected stream so it is not aged out.
* Arrow keys, Home/End, and Page Up/Page Down move the selection.

## RAW — Raw packet view

Shows the selected stream's information and packet contents.

* **TAB** cycles between the hex view, decoded field view, and a bandwidth
  history graph.
* **+** and **-** zoom the graph time window in and out.
* Page Up / Page Down scroll the packet contents one line; Ctrl+Home / Ctrl+End
  jump to the start or end.
* **F** locks/unlocks the selected stream so it is not aged out.
* Up/Down select a stream.

## Lst — Packet list

A rolling list of recent packets with timestamp, interface, source,
destination, protocol, and length. Selecting a row shows the packet below the
table.

* **TAB** toggles hex and decoded views.
* **C** clears the list.
* Ctrl+Up / Ctrl+Down scroll one line; Ctrl+Page Up / Ctrl+Page Down scroll a
  page; Ctrl+Home / Ctrl+End jump to the start or end.
* Arrow keys, Home/End, and Page Up/Page Down move the selection.

## Log — Application log

A scrolling log of application diagnostics (config/parser errors, interface
and capture events) with time, severity, module, and message columns. **C**
clears the log; arrow keys, Home/End, and Page Up / Page Down scroll it.

## STAT — Interface statistics

Per-interface receive totals, packet counts, bandwidth, oversize frames, and
parser-rejected counts. **W** toggles the byte columns between **Wire** and
**Data** size. Transmit counters are not shown because packet transmission is
intentionally not supported.

## OPTS — Options

Selects the color theme with the up and down arrows. The choice is stored in
the appearance file when **S** is pressed.

## HELP — Help

The built-in key reference, generated from `help.txt`.
