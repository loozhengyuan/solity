---
title: 0xAE - Start Enrolment Response
weight: 57
---

This packet is exclusively emitted by the Door Lock in response to the [`0x2E`](../0x2E) packet.

## Specification

| Byte | Description | Values            |
| ---- | ----------- | ----------------- |
| 1    | Command ID  | `0xAE`            |
| 2    | Status      | `0x00` - Success? |

## Examples

```
FF 48 02 AE 00 B0
```
