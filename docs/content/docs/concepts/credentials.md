---
title: Credentials
weight: 6
---

The Door Lock stores the credentials that unlock it. The App manages PINs and OTPs by sending requests through the Module, and starts fingerprint and RFID enrolment, which then completes at the door. PIN and OTP digits always travel as ASCII bytes (`0x30 + digit`), so PIN `3333` is sent as `33 33 33 33`.

| Credential                         | Validity   | Slots           | Occupancy reported in                                  | Unlock source |
| ---------------------------------- | ---------- | --------------- | ------------------------------------------------------ | ------------- |
| [User PIN](#user-pins)             | Permanent  | 4               | [`0xD1`](../../reference/0xD1) byte 5, bits 0-3         | `0x01`        |
| [Visitor OTP](#visitor-otps)       | Time-bound | Only `0x06` seen | [`0xD1`](../../reference/0xD1) byte 5, bit 5            | `0x03`        |
| [Visitor PIN](#visitor-pins)       | Time-bound | At least 3      | [`0xDC`](../../reference/0xDC) bitmap                   | `0x0A`        |
| [Fingerprint](#fingerprints-and-rfid-cards) | Permanent | Numbered by the Door Lock | Not reported                          | `0x08`        |
| [RFID card](#fingerprints-and-rfid-cards) | Unknown | Unknown | Unknown | Unknown |

## User PINs

A user PIN is added with [`0x23`](../../reference/0x23). The Door Lock picks the slot and returns it in [`0xA3`](../../reference/0xA3). The PIN is read back with [`0x52`](../../reference/0x52) and deleted with [`0x24`](../../reference/0x24), both addressed by type `0x01` and the slot. PINs of 4, 5, 8 and 12 digits have been added.

Each occupied slot sets bit `slot - 1` of the [`0xD1`](../../reference/0xD1) flags byte. With all 4 slots occupied, `0xA3` returns status `0x02` and slot `0x00`. From a capture of the real Door Lock, abridged:

```
TX  FF FF FF 48 07 23 01 00 33 33 33 33 F7                         0x23  Add "3333"
RX  FF 48 04 A3 01 03 00 AB                                        0xA3  Slot 3
      → 0xD1 flags 0x07 (slots 1-3)
TX  FF FF FF 48 07 23 01 00 34 34 34 34 FB                         0x23  Add "4444"
RX  FF 48 04 A3 01 04 00 AC                                        0xA3  Slot 4
      → 0xD1 flags 0x0F (slots 1-4)
TX  FF FF FF 48 07 23 01 00 35 35 35 35 FF                         0x23  Add "5555"
RX  FF 48 04 A3 01 00 02 AA                                        0xA3  Rejected, status 0x02
TX  FF FF FF 48 03 52 01 03 59                                     0x52  Read slot 3
RX  FF 48 10 D2 01 03 01 33 33 33 33 00 00 00 00 00 00 00 00 B3    0xD2  "3333"
TX  FF FF FF 48 03 24 01 03 2B                                     0x24  Delete slot 3
RX  FF 48 04 A4 01 03 00 AC                                        0xA4  Status 0x00
      → 0xD1 flags 0x0B (slots 1, 2, 4)
TX  FF FF FF 48 03 24 01 04 2C                                     0x24  Delete slot 4
RX  FF 48 04 A4 01 04 00 AD                                        0xA4  Status 0x00
      → 0xD1 flags 0x03 (slots 1, 2)
```

The App learns of the change both from the responses and from the next status poll.

No request was captured while a user PIN or a visitor PIN was being edited in the App, so how an edit reaches the Door Lock is unknown.

## Visitor OTPs

An OTP is added with [`0x28`](../../reference/0x28), which carries its validity window and code. [`0xA8`](../../reference/0xA8) returns only a status, with no slot. The OTP is read back with [`0x52`](../../reference/0x52) and deleted with [`0x24`](../../reference/0x24), addressed by type `0x03` and slot `0x06`, the only slot it has been seen at. While an OTP is stored, bit 5 (`0x20`) of the [`0xD1`](../../reference/0xD1) flags byte is set.

From a capture of the real Door Lock:

```
TX  FF FF FF 48 0F 28 1A 06 16 08 1A 06 17 09 36 35 34 33 32 31 EA        0x28  Add "654321", 2026-06-22 08:00 to 2026-06-23 09:00
RX  FF 48 02 A8 00 AA                                                     0xA8  Status 0x00
TX  FF FF FF 48 03 52 03 06 5E                                            0x52  Read the OTP
RX  FF 48 12 D2 03 06 01 1A 06 16 08 1A 06 17 09 36 35 34 33 32 31 A1     0xD2  "654321", same window
TX  FF FF FF 48 03 24 03 06 30                                            0x24  Delete the OTP
RX  FF 48 04 A4 03 06 00 B1                                               0xA4  Status 0x00
```

The dates use a 2-digit year (`0x1A` = 2026), unlike the 16-bit year of the Module's [Timestamp](../../reference/#timestamp). A second `0x28` sent while an OTP was stored was also answered with status `0x00`; whether it replaced the first is unknown.

Unlocking with the OTP produces `0x53` with source `0x03`.

## Visitor PINs

A visitor PIN is added with [`0x29`](../../reference/0x29), which carries its validity window and PIN. [`0xA9`](../../reference/0xA9) returns the slot the Door Lock picked. To list visitor PINs, the App sends [`0x5C`](../../reference/0x5C), whose [`0xDC`](../../reference/0xDC) response sets bit `slot - 1` for each occupied slot, and then reads a slot with [`0x5B`](../../reference/0x5B). A visitor PIN is deleted with [`0x2A`](../../reference/0x2A). Visitor PINs do not appear in the `0xD1` flags. Combined from several captures of the real Door Lock:

```
TX  FF FF FF 48 11 29 00 1A 06 17 1A 06 17 00 11 12 32 32 32 32 32 32 F7     0x29  Add "222222", 2026-06-23 17:00 to 18:00
RX  FF 48 03 A9 00 02 AE                                                    0xA9  Status 0x00, slot 2
TX  FF FF FF 48 01 5C 5D                                                    0x5C  Which slots are occupied?
RX  FF 48 03 DC 07 00 E6                                                    0xDC  Slots 1, 2 and 3
TX  FF FF FF 48 02 5B 02 5F                                                 0x5B  Read slot 2
RX  FF 48 12 DB 01 02 1A 06 17 1A 06 17 00 11 12 32 32 32 32 32 32 AD       0xDB  "222222", same window
TX  FF FF FF 48 12 2A 02 76 69 73 69 74 6F 72 70 61 73 73 77 6F 72 64 32 F3  0x2A  Delete slot 2
RX  FF 48 02 AA 00 AC                                                       0xAA  Status 0x00
```

The delete request carries the string `visitorpassword` followed by the slot digit. What the Door Lock does with it is unknown. Unlocking with a visitor PIN produces `0x53` with source `0x0A` and the number of the PIN.

## Fingerprints and RFID Cards

Enrolment starts either from the App or at the door, and finishes at the door.

From the App, the Module sends [`0x2E`](../../reference/0x2E), whose payload is a length byte followed by that many ASCII digits. It was `04 31 32 33 34` ("1234") for both a fingerprint and an RFID card on the same day, and twelve `0` digits in a later session. The Door Lock acknowledges it with [`0xAE`](../../reference/0xAE), then emits [`0x03`](../../reference/0x03) 10 ms later. Once a finger has been enrolled at the door, the Door Lock emits [`0x58`](../../reference/0x58) with the fingerprint's number, and the Module reads bank 1 of [`0x30`](../../reference/0x30) two or three times. From a capture of the real Door Lock:

```
TX  FF FF FF 48 06 2E 04 31 32 33 34 02                            0x2E  Start enrolment
RX  FF 48 02 AE 00 B0                                              0xAE  Status 0x00
RX  FF 48 01 03 04                                                 0x03  Registration
TX  FF FF FF 48 02 83 01 86                                        0x83  Paired
      ... finger placed on the reader ...
RX  FF 48 04 58 08 08 4F BB                                        0x58  Fingerprint 8 enrolled
TX  FF FF FF 48 01 D8 D9                                           0xD8  Acknowledgement
TX  FF FF FF 48 02 30 01 33                                        0x30  Read keys, bank 1 (repeated)
RX  FF 48 0F B0 01 FF 00 00 00 00 00 00 00 00 00 00 00 00 BF       0xB0  Bank 1
```

When enrolment starts at the door, the same `0x03` and `0x58` appear with no `0x2E` before them. In the one capture of an RFID card enrolment, which did not succeed, no `0x58` followed. Enrolled fingerprints are not reported in `0xD1`.
