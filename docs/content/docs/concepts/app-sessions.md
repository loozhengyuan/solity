---
title: App Sessions
weight: 3
---

While the App is connected to the Module, the Module polls the Door Lock for its status and fetches whatever the App's screens need. When the App goes away, the polling stops.

## Connecting and Disconnecting

The Module announces each change of App connection with [`0x64`](../../reference/0x64), stamped with its clock and never acknowledged. Byte 9 is `0x01` when the App connects and `0x00` when it disconnects. From a capture of the real Door Lock:

```
TX  FF FF FF 48 0C 64 EA 07 07 12 0A 2C 39 01 00 00 00 EA      0x64  App connected
      ~1 s later
TX  FF FF FF 48 01 51 52                                       0x51  Status request
RX  FF 48 0A D1 01 01 4C 03 03 00 00 00 01 30                  0xD1  Status response
      ... three more pairs of polls, 70 s ...
TX  FF FF FF 48 0C 64 EA 07 07 12 0A 2E 08 00 00 00 00 BA      0x64  App disconnected
```

The first poll followed the connection by 0.2 s to 1.0 s. When the App was closed, `0x64` reported `0x00` and the polling stopped.

Byte 9 alone does not show whether the App is active. `0x64` is also sent with byte 9 set to `0x00` and byte 10 set to `0x01`, for example when the App logged in and a few seconds after pairing. Every time, polls or App requests followed within 0.25 s. What byte 10 means is unknown.

## Status Polling

With the App idle on its home screen, the Module sends [`0x51`](../../reference/0x51) in pairs, 0.4 s apart, about every 20 s. It polls more often while the App is doing something else. Each request is answered with [`0xD1`](../../reference/0xD1), which carries the Door Lock's live state:

```
TX  FF FF FF 48 01 51 52                                       0x51  Status request
RX  FF 48 0A D1 01 01 4F 03 03 00 00 00 01 33                  0xD1  Armed, closed, 59%, user PINs in slots 1 and 2
```

| Byte | Field     | Value  | Meaning                                                   |
| ---- | --------- | ------ | --------------------------------------------------------- |
| 2    | Lock      | `0x01` | Armed. The App's padlock icon follows this byte.          |
| 3    | Door      | `0x01` | Closed                                                    |
| 4    | Battery   | `0x4F` | Displayed by the App as 59%                               |
| 5    | Flags     | `0x03` | User PINs in slots 1 and 2, no OTP                        |
| 6-10 | Unknown   |        | `03 00 00 00 01` in every capture, except that byte 6 was `0x02` after an RFID card was deleted, until it was enrolled again |

The App does not display the battery byte as a plain percentage. The offset it subtracts depends on the range:

| Raw values checked                                                     | App display |
| ---------------------------------------------------------------------- | ----------- |
| `0x0F`, `0x1E`, `0x21`                                                 | Raw - 25    |
| `0x3D`, `0x3F`, `0x4B`, `0x4D`, `0x4E`, `0x4F`, `0x50`, `0x54`, `0x57`, `0x59` | Raw - 20 |
| `0x5A`, `0x5F`, `0x61`                                                 | Raw - 10    |
| `0xFF`                                                                 | 100%        |

Where the offset changes, between `0x21` and `0x3D` and between `0x59` and `0x5A`, is unknown. Low values are not clamped: `0x0F` was displayed as -10%.

The flags byte tracks [user PINs and the OTP](../credentials), so the App sees credentials appear and disappear through polling as well as through the responses to its own requests.

## Screens That Fetch Data

Some App screens send requests of their own when they open:

| App action                | Requests                                                                            |
| ------------------------- | ----------------------------------------------------------------------------------- |
| Open the settings         | [`0x5A`](../../reference/0x5A), answered by [`0xDA`](../../reference/0xDA)           |
| Open the list of keys     | [`0x30`](../../reference/0x30) for bank `0x00` and bank `0x01`, answered by [`0xB0`](../../reference/0xB0) |
| Open a user PIN or the OTP | [`0x52`](../../reference/0x52), answered by [`0xD2`](../../reference/0xD2)          |
| Open the visitor PIN list | [`0x5C`](../../reference/0x5C), answered by [`0xDC`](../../reference/0xDC)           |
| Open a visitor PIN        | [`0x5B`](../../reference/0x5B), answered by [`0xDB`](../../reference/0xDB)           |

The App also re-sends `0x5C` after adding or deleting a visitor PIN or an OTP, and re-reads both `0x30` banks after adding or deleting a credential. It does not always fetch: opening a PIN it had just added sent no `0x52` or `0x5B`.

Opening the settings and the list of keys, from two captures of the real Door Lock:

```
TX  FF FF FF 48 01 5A 5B                                       0x5A  Device info request
RX  FF 48 07 DA 02 00 00 07 02 00 EC                           0xDA  Device info (fields unknown)
TX  FF FF FF 48 02 30 00 32                                    0x30  Read keys, bank 0
RX  FF 48 0F B0 00 07 00 00 00 00 00 00 00 00 00 00 00 00 C6   0xB0  Bank 0
TX  FF FF FF 48 02 30 01 33                                    0x30  Read keys, bank 1
RX  FF 48 0F B0 01 3F 00 00 00 00 00 00 00 00 00 00 00 00 FF   0xB0  Bank 1
```

The `0xB0` responses do not contain the credentials themselves, only a bitmap of the numbers in use: RFID cards in bank 0 and fingerprints in bank 1 (see [Fingerprints and RFID Cards](../credentials#fingerprints-and-rfid-cards)).
