# Architecture

This page maps the source layout and the path a captured packet takes through
BabySharkXML.

## Source layout

```text
src/            Core application code
  main.cpp         Command line, signal handling, process lifetime
  data.cpp         Interface sessions, parser config, streams/log, capture callback
  config.cpp       Appearance/themes and view table XML loading
  table_cfg.*      Table configuration/field definitions
  pkt_parser_cfg*  XML parser graph (formats, fields, decisions)
  pkt_parser.*     Walks the parser graph and builds a PktData packet record
  pkt_data.*       Ordered field map plus shared raw packet buffer
  pkt_data_value.* Field values, formatting, conversion, and hashing
  pkt_builder.*    Packet serialization helper used by tests
  streamlist.*     Fixed-size stream table
  streamitem.*     Per-stream packet data and PktStats
  pktlist.*        Rolling packet list
  logstore.*       Bounded application log store
  pktstats.*       Stats wrapper and SI formatting
  ipv4_address.*   IPv4 address helpers
  ipv6_address.*   IPv6 address helpers (inet_pton/inet_ntop)
  mac_address.*    MAC address helpers
  mpls_label.*     MPLS label helpers
  theme(s).*       ncurses color themes
  tinyxml2.*       Vendored XML parser

pages/src/      NCurses UI
  pages.cpp        Event loop, mode bar, status bar, signal checks, view switching
  page_base.cpp    Common page behavior, packet hex/decode drawing, notices
  page_ifaces.cpp  IF view
  page_view.cpp    XML table views (L2/L3/...)
  page_raw.cpp     RAW packet/hex/decode/graph view
  page_list.cpp    Lst rolling packet list/detail view
  page_log.cpp     Log application-diagnostics view
  page_stats.cpp   STAT per-interface view
  page_options.cpp OPTS theme selection
  page_help.cpp    HELP view
  table.cpp        Table drawing helpers
  chart.cpp        Bandwidth chart with auto-scaling Y axis
  draw_common.cpp  Colors, input helpers

configs/        XML parser/view configs installed at runtime
tests/          Standalone CTest regression tests
scripts/        gen_help_cpp.sh, postinst, run_cppcheck.sh, verify_deb.sh
third_party/    Vendored pcap_iface_mgr submodule
```

## Packet flow

1. `pcap_iface_mgr` capture thread calls the `Data::captureCallback()` wrapper.
2. The callback checks pause state, resolves the interface index, and calls
   `Data::ProcessCapturedPacket()` using the atomically published
   `PktParserCfg` snapshot.
3. `PktParser::ParsePkt()` walks the active `PktParserCfg` graph:
   * formats enter their first field/decision;
   * fields read a bit range from the shared raw frame, using configured fixed
     widths or dynamic length fields;
   * decisions compare previously parsed values and select a branch.
4. The resulting `PktData` is stored in the rolling `PktList` and matched or
   inserted into the fixed-size `StreamList` using the hash of fields marked
   `hash="true"`.
5. Failed parses increment the per-interface parser-rejected counter.
6. Per-interface RX counters and bandwidth are maintained in
   `pcap_iface_mgr::PacketStats`; the GUI updates stream bandwidth statistics
   on its tick.

The raw frame bytes are shared between the `PktData` and its `PktDataValue`
entries through a `shared_ptr<const vector<uint8_t>>`, so copying a packet does
not copy the frame.

## Threading and locks

* Each open interface has a capture thread in `pcap_iface_mgr`.
* The GUI runs a single thread with a 20 Hz redraw/update loop.
* The active parser is published as an atomic `shared_ptr<const PktParserCfg>`,
  so capture threads parse concurrently and reloads swap the schema without a
  global parser mutex.
* `StreamList` and `PktList` use recursive mutexes and snapshot/scoped
  accessors; accessors can call one another while a page holds the list lock.
* `Data::m_ifaceMutex` is recursive for interface queries/table draws.
* `InterfaceManager` owns sessions through `shared_ptr`, so a page or the stats
  thread holding a session keeps it alive across interface refreshes.
* `PktData` field maps and `PacketStats` use their own synchronization where
  needed.

## Configuration reload

`Data::LoadConfig()` discovers all `.xml` files in the config directories and
stages a complete candidate: a fresh `PktParserCfg` (`LoadFile()` +
`ProcessConfig()`), validated view tables, and theme/appearance data. If any
step fails, the live configuration is left unchanged. On success the parser
and `ConfigData` are swapped atomically, streams and logs are cleared, and the
UI rebuilds its table pages from the new layouts.

The user appearance file is optional, so an absent `~/babyshark.xml` does not
prevent parser/view definitions from loading. View table pages are rebuilt from
`Config.Tables` after a reload as well as at startup, so layout changes applied
with **L** do not require a restart.

## Shutdown and signals

`SIGTERM`, `SIGHUP`, and `SIGINT` handlers only record the signal and write one
byte to a nonblocking self-pipe. The GUI loop consumes the byte, stops capture,
and lets the normal shutdown path restore the terminal. `ShutdownTerminationSignalHandlers()`
restores the previous signal dispositions after the GUI thread joins. The
process returns `128 + signal` when terminated by a signal.

`std::terminate` has a handler that restores the terminal before aborting.

## Extending the parser

1. Prefer adding a new XML format/decision definition using existing field
   types/formats.
2. For a new field type or display format, update `src/pkt_data_value.*` and
   `pkt_parser_cfg.cpp` validation.
3. Add or extend a view XML table definition.
4. Add regression coverage in `tests/packet_tests.cpp` (and UI geometry
   coverage in `tests/ui_geometry_tests.cpp` when layout/scaling changes).
5. Update `TODO.txt` and the wiki when behavior changes.

Packet transmission is intentionally out of scope; the runtime has no transmit
config loading or transmit UI.
