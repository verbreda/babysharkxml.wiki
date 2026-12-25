# Configuration

BabySharkXML uses two kinds of XML configuration:

1. **Parser and view definitions** loaded from the config directories.
2. An **appearance file** (themes and selected theme), loaded from the command
   line path or `$HOME/babyshark.xml` by default.

## Config directories

At startup, and when **L** is pressed, every `.xml` file in these directories
is loaded in sorted path order:

1. `/usr/share/babysharkxml/configs` (installed location)
2. `./configs` relative to the current working directory (source tree)

Format files contain one or more `<format>` top-level elements. View files
contain a `<tables>` document. Other XML files in the same directory are
ignored by the parser/view loaders.

Pressing **L** stages a complete replacement parser configuration, validated
view tables, and theme/appearance data, then swaps them in atomically after
clearing streams and logs. A failed reload leaves the live configuration
unchanged. Table pages are rebuilt from the new view definitions, so layout
changes take effect without restarting.

## Parser format XML

A format has a `<format name="...">` element containing `<field>` and
`<decision>` children in parse order. A format name ending in `[]` marks an
array format that can be entered repeatedly (for example `mpls[]`). Fields are
named `format.field`.

```xml
<format name="eth">
  <field name="dst-mac" type="mac-address" lengthBytes="6" hash="true" />
  <field name="src-mac" type="mac-address" lengthBytes="6" hash="true" />
  <field name="typelen" type="unsigned" format="hex" lengthBytes="2"
         next="eth.IsIpv4" hash="true" />
  <decision name="IsIpv4" compareField="eth.typelen"
            compareValue="0x0800" trueNext="ipv4" />
  <field name="payload" type="bytearray" format="hex" next="DONE" />
</format>
```

### Field attributes

| Attribute | Meaning |
| --- | --- |
| `name` | Field name (required) |
| `type` | `unsigned`, `signed`/`integer`, `mac-address`, `ipv4-address`, `ipv6-address`, or `bytearray` (required) |
| `format` | `dec`, `hex`, `hidden`, `mpls-label`, `ptp-correction`, `igmpv3-records`; defaults by type |
| `lengthBytes` / `lengthBits` | Fixed field width |
| `lengthField` | Dynamic width from an earlier unsigned field (bytearray only) |
| `next` | Explicit next field/format/decision name or `DONE` |
| `hash` | `true` to include the field in stream identity |
| `default` | Value used by the packet builder (tests) |
| `color` | Optional field color name |

Validation rules:

* `mac-address` must be 48 bits, `ipv4-address` 32 bits, and `ipv6-address`
  128 bits.
* `signed`/`integer` fields must be 1–32 bits; `unsigned` fields 1–64 bits.
* Non-bytearray fields require an explicit fixed width and cannot use
  `lengthField`.
* A `bytearray` without a length consumes the remaining packet bytes.
* The parser contains built-in adjustments for `ipv4.ihl` (IPv4 options after
  the 5-word base header) and `udp.length` (UDP payload after the 8-byte
  header).

### Decisions

```xml
<decision name="IsUdp" compareField="ipv4.protocol"
          compareValue="17" trueNext="udp" />
```

`compareField` must name an earlier unsigned field whose value can be parsed
with the referenced field's format. `trueNext` and `falseNext` name fields,
formats, or decisions; `DONE` ends parsing. If a branch is omitted, the next
sibling field/decision in the format is used implicitly.

The parse start entry is currently the `eth.dst-mac` field.

## View table XML

A view file defines one or more tables:

```xml
<tables>
  <table name="L2">
    <column width="17">
      <field label="Dst MAC" label-align="center"
             data="eth.dst-mac" data-align="left" />
      <field label="Src MAC" label-align="center"
             data="eth.src-mac" data-align="left" />
    </column>
  </table>
</tables>
```

* A column with two `<field>` elements displays two rows per record; a column
  with one field displays one row and uses default colors.
* `width` must be greater than zero.
* Field attributes: `label`, `label-align`, `data`, `data-align`,
  `label-color-fg`, `label-color-bg`, `data-color-fg`, `data-color-bg`.
* Alignment values are `left`, `center`, or `right` (default `center`).
* Missing color attributes use the selected theme's defaults.
* `data` may be `index`, `src-port-idx`, a `stats.*` name, a parser field name,
  or a regular expression matched against field names.
* View regular expressions are validated and compiled once while the config
  loads; invalid patterns are rejected and malformed cached patterns never
  match. Matching resolves in field insertion order so results are
  deterministic.
* Installed example views are `view_l2.xml` and `view_l3.xml`.

## Appearance file

The appearance file stores theme definitions and the selected theme. It is
loaded from the optional command-line path, or `$HOME/babyshark.xml` when no
path is given (or `./babyshark.xml` if `HOME` is unset).

```xml
<themes>
  <theme name="dark"
    PRIMARY_BG="0"
    MENU_FG="0" MENU_BG="7"
    STATUS_ENABLE_FG="2" STATUS_DISABLE_FG="1"
    MENU_SELECTED_FG="0" MENU_SELECTED_BG="6"
    SELECTED_FG="0" SELECTED_BG="6"
    STATUS_FG="0" STATUS_BG="7"
    HEADER_FG="7"
    NORMAL_FG="15"
    ERROR_FG="9"
    OLD_FG="7"
    HIGHLIGHTED_FG="11"
    ACTIVE_FG="10"
    INACTIVE_FG="9" />
</themes>

<appearance selectedTheme="dark" />
```

Color values are ncurses color indices (0–15). Built-in themes are
`modearcroot`, `midnightcommander`, and `dark`; a custom theme with the same
name replaces the built-in one. Missing theme color attributes default to 0.

Pressing **S** rewrites the appearance file with all themes and the selected
theme. Parser/view XML files are not rewritten by **S**. Parser/view errors are
recorded on the **Log** page rather than printed as blocking dialogs.
