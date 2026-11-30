---
title: Settings
weight: 7
---

Lock settings are stored in the Door Lock and changed with one request each. [`0x5A`](../../reference/0x5A), sent whenever the settings screen opens, reads two of them back: its [`0xDA`](../../reference/0xDA) response carries the double-lock mode in byte 3 and the volume in byte 5. Whether it carries the manual locking setting is untested. Settings that only concern the App never reach the UART link.

## Volume

[`0x27`](../../reference/0x27) sets the sound volume to the App's level plus one: `0x01` is muted and `0x02`-`0x07` are levels 1 to 6. The Door Lock answers with [`0xA7`](../../reference/0xA7). From a capture of the real Door Lock, abridged:

```
TX  FF FF FF 48 03 27 00 07 31           0x27  Volume level 6
RX  FF 48 02 A7 00 A9                    0xA7  Status 0x00
      ... levels 5 to 1 ...
TX  FF FF FF 48 03 27 00 01 2B           0x27  Muted
RX  FF 48 02 A7 00 A9                    0xA7  Status 0x00
```

The Door Lock beeped when the volume was changed. In a later capture of the real Door Lock, `0xDA` byte 5 read back the level just set all four times:

```
TX  FF FF FF 48 03 27 00 07 31           0x27  Volume level 6
RX  FF 48 02 A7 00 A9                    0xA7  Status 0x00
TX  FF FF FF 48 01 5A 5B                 0x5A  Info request
RX  FF 48 07 DA 02 00 00 07 02 00 EC     0xDA  Byte 5 = 0x07 (level 6)
```

## Double-Lock

[`0x26`](../../reference/0x26) sets the double-lock mode: `0x00` off, `0x01` from inside or `0x02` from outside. The App shows the two modes as separate toggles, but only one mode is sent: turning a toggle off sends `0x00`, and turning one on while the other is on sends only the new mode. The Door Lock answers with [`0xA6`](../../reference/0xA6), and `0xDA` byte 3 reads the mode back.

With the real Door Lock armed and the door closed, `0x00` and `0x01` were accepted every time (twice each), and the App reported "inside force locking enabled" and "inside force locking disabled". `0x02` was refused with status `0x01` all four times, and the App reported "Failed to set door lock". Whether the Door Lock accepts `0x02` while disarmed is untested. From the capture, abridged:

```
TX  FF FF FF 48 02 26 01 29              0x26  Double-lock from inside
RX  FF 48 02 A6 00 A8                    0xA6  Status 0x00
TX  FF FF FF 48 01 5A 5B                 0x5A  Info request
RX  FF 48 07 DA 02 01 00 02 02 00 E8     0xDA  Byte 3 = 0x01 (from inside)
TX  FF FF FF 48 02 26 00 28              0x26  Off
RX  FF 48 02 A6 00 A8                    0xA6  Status 0x00
TX  FF FF FF 48 01 5A 5B                 0x5A  Info request
RX  FF 48 07 DA 02 00 00 02 02 00 E7     0xDA  Byte 3 = 0x00 (off)
TX  FF FF FF 48 02 26 02 2A              0x26  Double-lock from outside
RX  FF 48 02 A6 01 A9                    0xA6  Status 0x01 (refused)
```

The emulated Door Lock answered `0xA6 0x00` to all three modes, and the App accepted it.

## Manual Locking

[`0x2B`](../../reference/0x2B) turns the App's "Manual locking" setting on (`0x01`) or off (`0x00`), and the Door Lock answers with [`0xAB`](../../reference/0xAB). From a capture of the real Door Lock:

```
TX  FF FF FF 48 02 2B 01 2E              0x2B  Manual locking on
RX  FF 48 02 AB 00 AD                    0xAB  Status 0x00
TX  FF FF FF 48 02 2B 00 2D              0x2B  Manual locking off
RX  FF 48 02 AB 00 AD                    0xAB  Status 0x00
```

## App-Only Settings

Renaming the lock in the App sends nothing to the Door Lock. Deleting the lock from the App sends no request either: the Door Lock only sees the Module's `0x64` as the App disconnects, and the Module stays paired afterwards (see [Pairing](../pairing)).
