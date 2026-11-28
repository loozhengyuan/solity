---
title: 0xAB - Set Manual Locking Response
weight: 52
---

This packet is exclusively emitted by the Door Lock in response to the [`0x2B`](../0x2B) packet. It is a bare acknowledgement: the same value is returned for both enable and disable, so it does not echo the new state.

## Specification

| Byte | Description | Values            |
| ---- | ----------- | ----------------- |
| 1    | Command ID  | `0xAB`            |
| 2    | Status      | `0x00` - Success? |

## Examples

```
FF 48 02 AB 00 AD
```
