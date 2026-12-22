# Supported Protocols

BabySharkXML's protocol support is defined by the XML format files in
`babyshark_cfgs/`. The installed examples decode:

| Layer | Format definition | Decoded fields |
| --- | --- | --- |
| L2 | `format_ethernet.xml` | Ethernet destination/source MAC, type/length, 802.1Q C-tag, provider S-tag, R-tag reserved/sequence number |
| L2 | `format_bpdu.xml` | BPDU protocol ID, flags, root/bridge IDs, path cost, timers |
| L2 | `format_l2_1588_v2.xml` | PTP over L2 (1588v2) header, signed 48.16 correction field, timestamp |
| L2 | `format_avtp.xml` | AVTP subtype/version/length/payload |
| L3 | `format_arp.xml` | ARP hardware/protocol fields, MAC/IPv4 addresses |
| L3 | `format_ipv4.xml` | IPv4 header, options, and UDP/TCP/ICMP/IGMP dispatch |
| L3 | `format_ipv6.xml` | IPv6 base header and addresses |
| L3 | `format_mpls.xml` | MPLS label stack (`mpls[]`) until bottom-of-stack |
| L4 | `format_udp.xml` | UDP ports, length, checksum, payload |
| L4 | `format_tcp.xml` | TCP ports, sequence/ack, flags, window, checksum, payload |
| L4 | `format_icmp.xml` | Type/code/checksum and rest of header |
| L4 | `format_igmp.xml` | IGMP type/checksum, IGMPv3 report group records and aux data |

## Details

* **Ethernet/VLAN** — C-tag, S-tag, and R-tag formats chain back to the inner
  EtherType decision logic. Repeated tags are stored with indexed keys.
* **IPv4** — Source/destination addresses, protocol, DSCP/ECN, flags, fragment
  offset, and dynamic options are decoded. UDP/TCP/ICMP/IGMP are selected by
  protocol value.
* **IPv6** — Base header fields are decoded and formatted with standard
  `inet_ntop()` RFC 5952 text. Extension-header chain traversal is not
  implemented yet, so transport headers behind Hop-by-Hop, Routing, Destination
  Options, or Fragment headers are not decoded.
* **IGMP** — IGMPv3 group records are formatted with source lists and
  auxiliary data lengths (in 32-bit words).
* **MPLS** — The `mpls[]` array format repeats until the bottom-of-stack bit
  then dispatches to IPv4.
* **PTP** — The L2 1588v2 correction field is displayed as a signed 48.16
  nanosecond fixed-point value.
* **TCP** — The fixed header is decoded; TCP options are not yet split out from
  the payload field.
* **Fragments** — IPv4 fragments are decoded as far as the format definitions
  allow; transport decoding for non-first fragments is not suppressed yet.

Because protocol definitions are XML files, adding a format does not require
recompiling the application as long as the needed field types and formats
already exist. New field types or special formats require changes in
`src/pkt_data_value.*` and tests.
