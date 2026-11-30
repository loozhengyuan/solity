---
title: 0xDA - Info Response
weight: 26
---

This packet is exclusively emitted by the Door Lock in response to the [`0x5A`](../0x5A) packet.

Byte 3 is the double-lock mode set with [`0x26`](../0x26) and byte 5 the volume set with [`0x27`](../0x27), in the same encodings. In a capture of the real Door Lock, byte 5 followed all four volume changes, and byte 3 read `0x01` after the mode was set to `0x01` and `0x00` after it was set back to `0x00`. Bytes 2, 4, 6 and 7 did not change in any capture.

## Specification

| Byte | Description      | Values                                                     |
| ---- | ---------------- | ---------------------------------------------------------- |
| 1    | Command ID       | `0xDA`                                                     |
| 2    | Unknown          | `0x02`                                                     |
| 3    | Double-Lock Mode | `0x00` - Off<br>`0x01` - Double-lock from inside           |
| 4    | Unknown          | `0x00`                                                     |
| 5    | Volume Level     | App level + 1, e.g. `0x02` = level 1, `0x07` = level 6     |
| 6    | Unknown          | `0x02`                                                     |
| 7    | Unknown          | `0x00`                                                     |

## Examples

### Volume Level 6, Double-Lock Off

```
FF 48 07 DA 02 00 00 07 02 00 EC
```

### Volume Level 1, Double-Lock from Inside

```
FF 48 07 DA 02 01 00 02 02 00 E8
```
