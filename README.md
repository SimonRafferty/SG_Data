# SG_Data

Speed-limit overlay for a private speed-limit gauge. It is published automatically every night
by a harvester (council traffic orders, The Gazette, Public Notice Portal, D-TRO). The gauge
downloads it over WiFi and uses it only to **lower** the limit its own map shows for a road.

## Files

- `latest.txt`: the current overlay (`format`, `version`, `file`, `count`, `bytes`, `sha256`;
  one `key=value` per line).
- `overlay-<version>.bin`: the overlay. The last three versions are kept.
- `STATUS.md`: the last run (model, counts, changes, or why it was not published).

## Overlay format 1 (little-endian)

| Offset | Field |
|---|---|
| 0 | magic `SLGO` |
| 4 | format, u16 = 1 |
| 6 | flags, u16 = 0 |
| 8 | count, u32 |
| 12 | built, u32 (yyyymmdd) |
| 16 | count x { OSM way id u64, mph u8, source u8 (1 notice, 2 D-TRO), pad u16 = 0 } |
| 16 + 12 x count | CRC-32 (IEEE / zlib) of all the bytes before it, u32 |

Way ids are strictly ascending. Limits are 20, 30, 40, 50 or 60 mph. The file is the complete
current set, not a list of changes.

## Sources and licences

- The Gazette and the Department for Transport D-TRO service: Open Government Licence v3.0.
- Council traffic regulation orders and their published notices (statutory public notices).
- Public Notice Portal notices.
- Way ids refer to OpenStreetMap (© OpenStreetMap contributors, ODbL).

Not for navigation or enforcement: always obey the signs.
