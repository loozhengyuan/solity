---
title: Credentials
weight: 6
---

The Door Lock stores the credentials that unlock it. The App manages PINs and OTPs by sending requests through the Module, and starts fingerprint and RFID enrolment, which then completes at the door. PIN and OTP digits always travel as ASCII bytes (`0x30 + digit`), so PIN `3333` is sent as `33 33 33 33`.

| Credential                         | Validity   | Slots           | Occupancy reported in                                  | Unlock source |
| ---------------------------------- | ---------- | --------------- | ------------------------------------------------------ | ------------- |
| [User PIN](#user-pins)             | Permanent  | 4               | [`0xD1`](../../reference/0xD1) byte 5, bits 0-3         | `0x01`        |
| [Visitor OTP](#visitor-otps)       | Time-bound, single use (seen once) | 1, at `0x06` | [`0xD1`](../../reference/0xD1) byte 5, bit 5     | `0x03`        |
| [Visitor PIN](#visitor-pins)       | Time-bound | At least 3      | [`0xDC`](../../reference/0xDC) bitmap                   | `0x0A`        |
| [Fingerprint](#fingerprints-and-rfid-cards) | Permanent | At least 12, numbered by the Door Lock | [`0xB0`](../../reference/0xB0) bank 1 bitmap | `0x08` |
| [RFID card](#fingerprints-and-rfid-cards) | Unknown | At least 3, numbered by the Door Lock | [`0xB0`](../../reference/0xB0) bank 0 bitmap | `0x05` |

## User PINs

A user PIN is added with [`0x23`](../../reference/0x23). The Door Lock picks the slot and returns it in [`0xA3`](../../reference/0xA3). The PIN is read back with [`0x52`](../../reference/0x52) and deleted with [`0x24`](../../reference/0x24), both addressed by type `0x01` and the slot. PINs of 4, 5, 6, 8 and 12 digits have been added, and the lock's manual gives 4 to 12 digits. After slot 4 and then slot 3 were deleted, the next two PINs went to slot 3 and then slot 4. This fits the Door Lock taking the lowest free slot, but also the most recently freed one.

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

The App only lets the name of a visitor PIN be edited. Renaming both visitor PINs sent no request other than the reads the App makes when its screens open ([`0x5C`](../../reference/0x5C), [`0x5B`](../../reference/0x5B)), and neither [`0x29`](../../reference/0x29) nor [`0xDB`](../../reference/0xDB) carries a name, so the name appears to be kept by the App. No request was captured while a user PIN was being edited.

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

The dates use a 2-digit year (`0x1A` = 2026), unlike the 16-bit year of the Module's [Timestamp](../../reference/#timestamp). There is a single OTP. A second `0x28` sent while an OTP was stored was also answered with status `0x00` and replaced the first: `0x52` returned only the second OTP, the App listed only that one, and the first code was refused at the keypad.

In one capture of the real Door Lock:

- An OTP whose window started the next day was refused at the keypad.
- An OTP valid at the time unlocked the door, with `0x53` source `0x03` and byte 3 `0x01`. At the first poll after the unlock, 1.8 s later, the OTP bit in `0xD1` had cleared, and the App no longer listed the OTP.
- Entered again, the same code was refused.

Whether the end date and the hours are enforced was not tested. The refusals produced [`0x55`](../../reference/0x55) alert `0x09` (see [Events & Alerts](../events#alerts)).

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

The delete request carries the string `visitorpassword` followed by the slot digit. What the Door Lock does with it is unknown. Unlocking with a visitor PIN produces `0x53` with source `0x0A` and the number of the PIN. Visitor PINs and OTPs always have 6 digits, according to the lock's manual.

Byte 9 of `0x29` restricts the days of the week. It was `0x00` for PINs valid every day and `0x01` for one limited to Sundays in the App. On a Monday within its window, the Sunday-only PIN was refused with alert `0x09`, while a PIN valid every day unlocked the door twice. Only these two values have been seen, so whether the byte is a bitmap of days is unknown.

## Fingerprints and RFID Cards

Enrolment starts either from the App or at the door, and finishes at the door.

From the App, the user enters a PIN, and the Module sends it in [`0x2E`](../../reference/0x2E) as a length byte followed by that many ASCII digits. In one session, the PIN was that of a stored user PIN each time, for two fingerprints and an RFID card. The request does not show which kind of credential is being enrolled. The Door Lock acknowledges it with [`0xAE`](../../reference/0xAE), then emits [`0x03`](../../reference/0x03) 9 ms to 10 ms later (in all 3 enrolments of that session). A fingerprint then needs three good scans at the door, after which enrolment finishes without a key press. The Door Lock emits [`0x58`](../../reference/0x58) with the credential's type and number, and the Module reads the [`0x30`](../../reference/0x30) banks: bank 1 two or three times in earlier sessions (three times in the one earlier capture of the real Door Lock), and both banks, four reads in all, after each enrolment in a later one. From a capture of the real Door Lock:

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

When enrolment starts at the door, the same `0x03` and `0x58` appear with no `0x2E` before them. In the first capture of an RFID card enrolment, which did not succeed, no `0x58` followed. A later one succeeded, and its `0x58` carried the card type `0x05`, the same code as the card source of `0x53`. Enrolled fingerprints and cards are not reported in the `0xD1` flags.

[`0xB0`](../../reference/0xB0) reports which numbers are in use as a bitmap starting at byte 3, with bit `n - 1` set for number `n`: bank 0 for RFID cards and bank 1 for fingerprints. In one capture, enrolling fingerprints 11 and 12 changed bank 1 from `FF 03` to `FF 07` and then `FF 0F`. Deleting card 3 changed bank 0 from `07` to `03`, and enrolling the card again gave it number 3, the lowest free number, and changed bank 0 back to `07`.

An RFID card is deleted with [`0x31`](../../reference/0x31), which carries a bitmap with the card's bit set. The Door Lock answers with [`0xB1`](../../reference/0xB1), which carries the bitmap of the cards that remain. Afterwards the card was refused at the door with no frame on the UART link, unlike a wrong PIN. From a capture of the real Door Lock:

```
TX  FF FF FF 48 11 31 00 00 04 00 00 00 00 00 00 00 00 00 00 00 00 00 46   0x31  Delete card 3
RX  FF 48 10 B1 00 00 03 00 00 00 00 00 00 00 00 00 00 00 00 C4             0xB1  Cards 1 and 2 remain
TX  FF FF FF 48 02 30 00 32                                                 0x30  Read keys, bank 0
RX  FF 48 0F B0 00 03 00 00 00 00 00 00 00 00 00 00 00 00 C2                0xB0  Cards 1 and 2
      ... card 3 enrolled again from the App ...
RX  FF 48 04 58 05 03 4D B1                                                 0x58  Card 3 enrolled
```

In the same capture, `0xD1` byte 6 dropped from `0x03` to `0x02` when card 3 was deleted and returned to `0x03` when it was enrolled again. It did not change when fingerprints were enrolled, so it may count RFID cards. Deleting a fingerprint has not been captured.
