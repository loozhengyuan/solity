# Captures

Captures of the UART link between the Door Lock and the BL-100 Module, stored in the [Byte Stream Capture format](../docs/content/docs/byte-stream-capture.md) (`BSC/1`). They are the evidence behind the protocol documentation and can be replayed as test input.

## Conventions

### Naming

Files are named `YYYY-MM-DD_<slug>.bsc`:

- The date is the local date the capture started.
- The slug is lowercase kebab-case (`[a-z0-9-]+`) and says what was done, starting with who did it where that helps (`app-`, `door-`, `manual-`, `module-`).
- A repeated name on the same day takes a `-2` suffix.

A capture can be a short scenario or a long observation session. Mark actions inside a session with `* note <slug>` events.

### Headers

Each file states, in comments after the signature:

- the link and its settings
- what `L` and `M` are, and whether each was real or emulated
- the capture tool and its duration
- the time source and the point a timestamp marks
- the split threshold
- `notes:` with the capture notes, if any
- `source: <file> <start>-<end>` if the file is a slice of a longer capture

### Sources

| Source | Party       | Transmits on       |
| ------ | ----------- | ------------------ |
| `L`    | Door Lock   | Door Lock TX line  |
| `M`    | Module      | Module TX line     |

## Setups

| Setup          | Used on    | Description                                                                                                  |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------ |
| Logic analyzer | 2026-06-22, 2026-06-23, 2026-07-18 | Saleae Logic at 1 MHz, channel 0 on the Door Lock TX line and channel 1 on the Module TX line. Bytes are decoded from the recorded edges and timed at the start bit. |
| Serial sniffer | 2026-11-30 | One USB serial adapter per line, opened read-only. Timestamps mark when the host saw the data, after the start bit. |
| Lock emulator  | 2026-11-30 | An emulated Door Lock on one USB serial adapter, connected to the real Module. Only whole frames were logged. |

The 2026-07-18 captures follow a firmware update (see `2026-07-18_post-fw-update-init`).

## Index

| Capture | Door Lock | Setup | Duration | What happens |
| --- | --- | --- | --- | --- |
| `2026-06-22_app-add-delete-otp` | Real | Logic analyzer | 25 s | Add an OTP in the App, load keys, view and delete it |
| `2026-06-22_app-add-delete-user-pin` | Real | Logic analyzer | 35 s | Add a designated-period visitor PIN, view, rename and delete the user |
| `2026-06-22_app-idle` | Real | Logic analyzer | 78 s | App connected and idle |
| `2026-06-22_app-load-keys` | Real | Logic analyzer | 14 s | Load PINs, cards and fingerprints in the App |
| `2026-06-22_app-lock-settings` | Real | Logic analyzer (frames only) | Unknown | Lock settings in the App |
| `2026-06-22_app-login` | Real | Logic analyzer | 18 s | Log in to the App |
| `2026-06-22_app-set-volume` | Real | Logic analyzer (frames only) | Unknown | Set the volume in the App |
| `2026-06-23_app-idle` | Real | Logic analyzer | 57 s | App connected and idle |
| `2026-06-23_app-login` | Real | Logic analyzer | 13 s | Log in to the App |
| `2026-06-23_app-set-volume` | Real | Logic analyzer | 27 s | Set the volume from L6 to L0 |
| `2026-06-23_app-show-keys` | Real | Logic analyzer | 23 s | Show PINs, cards and fingerprints, three times |
| `2026-06-23_app-show-settings` | Real | Logic analyzer | 7 s | Open the settings in the App |
| `2026-06-23_app-unlock-visitor-delete` | Real | Logic analyzer | 15 s | Load keys and delete a visitor OTP |
| `2026-06-23_app-user-pin-create-get-edit-delete` | Real | Logic analyzer | 98 s | Add user PINs until the slots are full, view, rename and delete them |
| `2026-06-23_app-visitor-otp-create` | Real | Logic analyzer | 47 s | Create two visitor OTPs |
| `2026-06-23_app-visitor-otp-view` | Real | Logic analyzer | 13 s | View a visitor OTP |
| `2026-06-23_app-visitor-pin-create` | Real | Logic analyzer | 48 s | Create two visitor PINs |
| `2026-06-23_app-visitor-pin-delete` | Real | Logic analyzer | 37 s | Remove three visitor PINs |
| `2026-06-23_app-visitor-pin-edit` | Real | Logic analyzer | 43 s | Rename three visitors |
| `2026-06-23_app-visitor-pin-view` | Real | Logic analyzer | 59 s | View members and three visitors' details |
| `2026-06-23_door-open-close` | Real | Logic analyzer | 15 s | Close and open the door three times |
| `2026-06-23_lock-jammed` | Real | Logic analyzer | 19 s | Lock jammed |
| `2026-06-23_lock-unlock-fingerprint` | Real | Logic analyzer | 19 s | Lock and unlock with a fingerprint |
| `2026-06-23_lock-unlock-manual` | Real | Logic analyzer | 12 s | Lock and unlock by hand |
| `2026-06-23_lock-unlock-pin` | Real | Logic analyzer | 23 s | Lock and unlock with a PIN |
| `2026-06-23_module-power-up` | Real | Logic analyzer | 17 s | Both lines held low (break) for the first 6.1 s, then Module power-up and startup handshake |
| `2026-06-23_unlock-visitor-otp` | Real | Logic analyzer | 31 s | Unlock with a visitor OTP, then try it again |
| `2026-06-23_unlock-visitor-pin` | Real | Logic analyzer | 42 s | Unlock with three different user PINs |
| `2026-07-18_add-user-pins-long` | Real | Logic analyzer | 101 s | Add user PINs of 5, 8 and 12 digits until the slots are full, delete one and add again |
| `2026-07-18_app-lock-unlock-without-auto-relock` | Real | Logic analyzer | 38 s | Unlock in the App, open and close the door, lock in the App |
| `2026-07-18_app-login-and-return-home-screen` | Real | Logic analyzer | 180 s | Log in to the App and return to the phone's home screen |
| `2026-07-18_app-register-fingerprint` | Real | Logic analyzer | 25 s | Enrol a fingerprint from the App |
| `2026-07-18_app-register-rfid-no-success` | Real | Logic analyzer | 31 s | Start an RFID card enrolment from the App, without completing it |
| `2026-07-18_manual-register-fingerprint` | Real | Logic analyzer | 38 s | Enrol a fingerprint at the door |
| `2026-07-18_manual-unlock-enabled-disabled` | Real | Logic analyzer | 27 s | Enable and disable manual unlocking |
| `2026-07-18_post-fw-update-init` | Real | Logic analyzer | 17 s | Startup after a firmware update |
| `2026-11-30_emulated-lock-pairing` | Emulated | Lock emulator | 72 s | Pairing, App connection, status polls, unlock and lock |
| `2026-11-30_module-init-no-reply` | Real, silent | Serial sniffer | 115 s | The Module retries its startup handshake 12 times without a reply |
| `2026-11-30_sniff-real-lock` | Real | Serial sniffer | 77 min | Long session: startups, App use, credential reads and additions, enrolments |
