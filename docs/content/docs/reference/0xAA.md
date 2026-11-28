---
title: 0xAA - Delete Visitor PIN Response
weight: 40
---

This packet is exclusively emitted by the Door Lock in response to the [`0x2A`](../0x2A) packet.

## Specification

| Byte | Description | Values            |
| ---- | ----------- | ----------------- |
| 1    | Command ID  | `0xAA`            |
| 2    | Status      | `0x00` - Success? |

## Examples

```
FF 48 02 AA 00 AC
```
