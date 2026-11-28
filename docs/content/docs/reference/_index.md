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

### Framing Rules

The following applies to frames received by the Module:

- The Module synchronises on `START`, so `SYNC` is optional.
- Frames with an invalid `START` or `CHECKSUM` are silently discarded.
- Gaps of up to 0.2 s between bytes are tolerated, but a gap of 0.5 s or more discards the frame.

## Timestamp

Several packets carry a 7-byte timestamp with the following encoding:

| Offset | Description          |
| ------ | -------------------- |
| 0-1    | Year (Little Endian) |
| 2      | Month                |
| 3      | Date                 |
| 4      | Hour                 |
| 5      | Minute               |
| 6      | Second               |

In [`0x05`](0x05), [`0x64`](0x64), [`0x89`](0x89) and [`0x8A`](0x8A), it is
the Module's clock at the time of sending. This clock is not necessarily real
time: after a reset it can be far from real time until the Module synchronises
it.

## Command Convention

A response or acknowledgement is formed by setting the high bit of the
originating command, i.e. `response = request | 0x80` (e.g. `0x51` → `0xD1`,
`0x53` → `0xD3`, `0x28` → `0xA8`).

The power-up init handshake is the exception: [`0x05`](0x05) is answered by
[`0x09`](0x09) (not `0x85`), which is in turn acknowledged by [`0x89`](0x89).

The Module acknowledges [`0x53`](0x53), [`0x54`](0x54) and [`0x63`](0x63)
regardless of their payload. Unsolicited responses produce no reply, except
[`0x09`](0x09), which is always acknowledged by [`0x89`](0x89).
