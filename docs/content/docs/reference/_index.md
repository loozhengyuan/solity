# Packet Reference

## Communication Parameters

The Door Lock and Module communicates over UART using the following parameters:

- **Baud Rate**: 9600
- **Data Bits**: 8
- **Parity**: None
- **Stop Bits**: 1
- **Flow Control**: None

## Frame Format

Each UART transmission follows a specified frame format:

```
SYNC | START | LEN | CMD | PAYLOAD | CHECKSUM
```

Both Door Lock and Module use the same frame format but with a **different SYNC value**.

| Field    | Description                                     |
| -------- | ----------------------------------------------- |
| SYNC     | Module - `0xFF 0xFF 0xFF`<br>Door Lock - `0xFF` |
| START    | Constant - `0x48`                               |
| LEN      | Length of `CMD` + `PAYLOAD`                     |
| CMD      | Command ID                                      |
| PAYLOAD  | Command-specific data                           |
| CHECKSUM | `(LEN + CMD + PAYLOAD) & 0xFF`                  |

## Command Convention

A response or acknowledgement is formed by setting the high bit of the
originating command, i.e. `response = request | 0x80` (e.g. `0x51` → `0xD1`,
`0x53` → `0xD3`, `0x28` → `0xA8`).

The power-up init handshake is the exception: [`0x05`](0x05) is answered by
[`0x09`](0x09) (not `0x85`), which is in turn acknowledged by [`0x89`](0x89).
