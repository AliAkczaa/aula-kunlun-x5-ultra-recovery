# AULA Kunlun X5 Ultra — firmware recovery

A field report and safety-first recovery guide for an AULA Kunlun X5 Ultra that enumerates in the vendor boot mode (`VID:PID 38A6:2F09`) after an interrupted mouse firmware update.

**This is a documented recovery path, not a standalone flasher.** The successful recovery used AULA's own WebHID Firmware Tool and its original HX SDK. No firmware binary or modified vendor application is distributed here.

## Quick links

- [Recovery guide (English)](RECOVERY.md#english)
- [Instrukcja odzyskiwania (polski)](RECOVERY.md#polski)
- [Technical findings and verification](RECOVERY.md#technical-findings)

## Verified on one X5 Ultra

- AULA HUB identified the wired boot device as `AULA-X5 Ultra`, `38A6:2F09`.
- The vendor BIN API returned package ID `415`, version `V0.1.26`, described as boot-mode flash-back firmware for the X5 mouse.
- The package was 272,810 bytes; SHA-256: `19eca03b1c0607c33317f8f7990120e0113b22195a9d1fa5b6cb8afd740eb131`.
- AULA's **Firmware Tool → L9 Ultra** flow accepted the X5 boot PID. Its original HX routine transferred the package in 4,547 data blocks; the final reply reported status `0`.
- The mouse re-enumerated as normal wired PID `38A6:2F08`; a readback reported `V0.1.26`. The owner later confirmed a normal USB-mode update also completed; its target version was not recorded.

These results apply to the tested unit and package, not every hardware revision or future AULA HUB build. The exact cause of the original interrupted update was not established.

## Important safety notes

- This path is for the **mouse**, not the receiver. The X5 receiver has separate USB IDs and separate firmware.
- Use direct USB-C, set the underside selector to the center **USB** position, and disconnect the receiver during mouse recovery.
- Confirm both the product name and `38A6:2F09` in the WebHID picker before authorizing or starting.
- Recheck the vendor package metadata and downloaded file hash before flashing. Stop if the listed device, PID, version, or checksum differs.
- Do not unplug during transfer. The inspected boot routine starts from the beginning; verified resume support was not found.
- Do not use firmware or protocol commands for other AULA products.

## What this repository does not contain

No firmware binaries, secrets, device serial numbers, browser profiles, local logs, host-specific paths, or custom HID write tool. See [RECOVERY.md](RECOVERY.md) for the evidence, limits, and source references.
