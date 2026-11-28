---
title: 0xDC - Visitor PIN Slots Response
weight: 42
---

This packet is exclusively emitted by the Door Lock in response to the [`0x5C`](../0x5C) packet.

Byte 2 is a slot-occupancy bitmap: bit `(slot - 1)` is set for each stored visitor PIN ([`0x29`](../0x29)), mirroring the user-PIN nibble in the [`0xD1`](../0xD1) status flags. With slots 1, 2 and 3 occupied it read `0x07`. Deleting them one at a time in a later capture stepped it to `0x06` (2, 3), `0x04` (3) and `0x00`, where a plain count would have read 2, 1 and 0. Byte 3 stayed `0x00` throughout and may be the high byte of a wider bitmap, but this is unconfirmed.

## Specification

| Byte | Description | Values                                                                                          |
| ---- | ----------- | ----------------------------------------------------------------------------------------------- |
| 1    | Command ID  | `0xDC`                                                                                          |
| 2    | Slot bitmap | Bit `(slot - 1)` per occupied visitor-PIN slot; observed `0x00`, `0x01`, `0x04`, `0x06`, `0x07` |
| 3    | Unknown     | `0x00` (possibly bitmap high byte)                                                              |

## Examples

### Slots 1, 2, 3 occupied

```
FF 48 03 DC 07 00 E6
```

### Slot 1 occupied

```
FF 48 03 DC 01 00 E0
```

### None occupied

```
FF 48 03 DC 00 00 DF
```
