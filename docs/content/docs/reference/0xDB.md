---
title: 0xDB - Read Visitor PIN Response
weight: 38
---

This packet is exclusively emitted by the Door Lock in response to the [`0x5B`](../0x5B) packet. It returns the stored visitor PIN entry, laid out as the [`0x29`](../0x29) add request, except that byte 2 has been `0x01` instead of `0x00` and the requested slot is inserted as byte 3.

## Specification

| Byte  | Description        | Values                                              |
| ----- | ------------------ | --------------------------------------------------- |
| 1     | Command ID         | `0xDB`                                              |
| 2     | Unknown            | `0x01`                                              |
| 3     | Slot               | Echo of the request, e.g. `0x01`                    |
| 4     | Start Year         | `YEAR - 2000`, e.g. `0x1A` = 2026                   |
| 5     | Start Month        | Month number, e.g. `0x06` = June                    |
| 6     | Start Date         | Day of month, e.g. `0x16` = 22                      |
| 7     | End Year           | `YEAR - 2000`, e.g. `0x1A` = 2026                   |
| 8     | End Month          | Month number, e.g. `0x06` = June                    |
| 9     | End Date           | Day of month, e.g. `0x17` = 23                      |
| 10    | Days of Week       | As byte 9 of [`0x29`](../0x29)                      |
| 11    | Start Hour         | Hour (24h), e.g. `0x08` = 08:00                     |
| 12    | End Hour           | Hour (24h), e.g. `0x09` = 09:00                     |
| 13-18 | PIN (ASCII digits) | `0x30 + DIGIT`, e.g. `31 32 33 34 35 36` = `123456` |

## Examples

### PIN `123456`, valid 2026-06-22 08:00 to 2026-06-23 09:00

```
FF 48 12 DB 01 01 1A 06 16 1A 06 17 00 08 09 31 32 33 34 35 36 A2
```

### PIN `123456` in slot 2, valid 2026-01-01 to 2026-01-31, 08:00 to 18:00, Sundays Only

```
FF 48 12 DB 01 02 1A 01 01 1A 01 1F 01 08 12 31 32 33 34 35 36 96
```
